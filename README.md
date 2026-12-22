# RxTidy

**Less clutter. More clarity.**

RxTidy is a patient-facing SMART on FHIR application that helps patients review and organize their documented medication orders and prepare a portable medication summary.

- **App:** [https://kellyfilan.github.io/FHIRapp1/](https://kellyfilan.github.io/FHIRapp1/)
- **Repository:** [https://github.com/kellyfilan/FHIRapp1](https://github.com/kellyfilan/FHIRapp1)
- **Tech stack:** HTML, CSS, JavaScript, SMART on FHIR JavaScript client (fhirclient 3.0.1), and GitHub Pages.
- Data: Synthetic patient records from the SMART Health IT R4 sandbox. Educational demonstration only; not intended for clinical use.

## Launch instructions

No local server, installation, account registration, client secret or manual configuration is needed for the deployed sandbox demonstration.

| Setting | Configuration |
| --- | --- |
| Starting URL | [https://kellyfilan.github.io/FHIRapp1/](https://kellyfilan.github.io/FHIRapp1/) |
| Sandbox | SMART Health IT R4 sandbox ([https://launch.smarthealthit.org/](https://launch.smarthealthit.org/)) |
| Launch mode | Patient standalone |
| Settings to enter | None. All required configuration is built into the application. |
| Expected result | My Dashboard, showing the selected synthetic patient's profile and available medication orders |

1. Open the application URL above in a browser.
2. Click **Sign in**. RxTidy opens its root `launch.html` and redirects to the sandbox's Patient Login page.
3. Select a synthetic patient from the available dropdown. The sandbox controls this list; availability and records may vary. No particular patient ID is hardcoded or required.
4. Complete the sandbox login and approve the requested permissions.
5. The browser returns to RxTidy. My Dashboard displays the authorized patient's demographics and medication order groups. Choose a patient with active orders to try all of the review features.
6. Review medication names, order status, date ordered and available prescribing instructions. Expand Historical Medication Orders to view prior orders when available.
7. On active orders, select Taking, Not taking or Unsure. These answers are temporary and do not change the source clinical record.
8. Click **Print Medication Summary**. In the browser print dialog, print or choose Save as PDF. The summary includes only active orders and their current review responses, including “Not reviewed” when unanswered.
9. Click **Sign out** to clear the local SMART session and responses. To review another synthetic patient, sign in again.

If sign-in or a FHIR request fails, follow the app's retry or sign-in message. If a selected patient has no active medication orders, the app indicates that no active orders were found; choose another synthetic patient to demonstrate the review controls.

## Requirement 1: Working app and clear purpose

**Intended user:** Patients who want a clearer view of documented medications for everyday reference, appointments or travel.

**Problem:** Medication information may be difficult to navigate when current and historical orders, prescribing instructions and patient-reported use are mixed together. RxTidy makes documented orders easier to review and discuss with a healthcare professional.

**Changes from the starter app:** I replaced the starter's recent Observation results view with a medication dashboard, redesigned the user interface, grouped medication orders by FHIR status, and added prescribing instructions, temporary medication review and printing. I removed the unused Observation request and corresponding scope and simplified the application to one primary standalone launch path.

Current features:

- Patient profile with name, gender, birth date and calculated age.
- Active, historical (stopped, completed, cancelled) and other medication order groups. Historical orders can be expanded when needed.
- Readable documented prescribing instructions, including dose, frequency, administration times, route and as-needed use when available.
- Patient-reported Taking / Not taking / Unsure responses on active orders. Responses are initially unselected and separate from prescription status.
- A print-only active medication summary, including name, date of birth, summary date, available order details and current patient-reported responses. It can be printed or saved as a PDF.

RxTidy uses a responsive interface with status labels and clear text. It does not claim to reconcile medications or recommend treatment.

## Requirement 2: FHIR data retrieval and use

RxTidy connects to the SMART Health IT R4 sandbox ([https://launch.smarthealthit.org/](https://launch.smarthealthit.org/)) through an authorized FHIR client. The complete FHIR server base URL is documented under Requirement 3. It uses the patient ID supplied by the SMART session to request records for the selected patient rather than hardcoding a patient.

| Resource | Example request or relationship | Use in RxTidy |
| --- | --- | --- |
| Patient | `GET Patient/{patientId}` via `client.patient.read()` | Name, gender, birth date; age calculated locally. |
| MedicationRequest | `GET MedicationRequest?patient={patientId}&_include=MedicationRequest:medication` | Medication identity, order status, `authoredOn` and available dosage instructions. |
| Medication | Requested through the `_include` parameter when an order references a Medication; the response may also contain or reference medication identity in the order itself. | Medication name and coded identity when available. |

Each MedicationRequest is linked to a patient through its `subject` reference. Medication information can be documented directly in the order or obtained from an associated Medication resource included in the search results.

In `index.html`, `loadRecord()` retrieves the Patient resource, and `loadMedications(client)` uses the authorized patient's ID to request their medication orders. The application retrieves all available pages of results, identifies medication names, organizes orders by status and formats documented prescribing instructions for display.

Patient-reported medication review and the printable summary use the retrieved orders and the patient's temporary responses. Neither feature requires additional FHIR requests or changes the source record.

## Requirement 3: SMART workflow and settings

RxTidy uses the SMART on FHIR JavaScript client library, version 3.0.1, loaded from jsDelivr in the HTML head before the app uses its functions. The library handles SMART discovery, OAuth 2.0 authorization, authorization-code exchange and authenticated FHIR requests.

### Configuration

| Mandatory component | Implementation |
| --- | --- |
| Launch type | Patient standalone (sandbox launch type `3`). Users open RxTidy directly, outside an EHR, and select a synthetic patient in the sandbox. The sandbox provides the patient context during authorization. |
| FHIR server base URL (`iss`) | The SMART Health IT R4 sandbox URL is generated in `launch.html`: `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. The encoded launch options contain public simulation settings, not credentials. The SMART library uses `.well-known/smart-configuration` to discover the authorization and token endpoints. |
| Client ID | `my_web_app` identifies this public browser client in the sandbox. It is not a secret or an access token. The sandbox does not require a client secret for this demonstration. |
| Scopes | Six space-separated scopes listed below; clinical access requested is read-only and limited to the patient context. |
| Redirect URI | `index.html`, resolved for the deployed application as [https://kellyfilan.github.io/FHIRapp1/index.html](https://kellyfilan.github.io/FHIRapp1/index.html). It must be accepted by the authorization server and match the return URL used in the authorization-code exchange. |
| Starting authorization | `FHIR.oauth2.authorize()` in `launch.html` uses these settings to start the workflow and redirect the browser. |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html` handles the return, exchanges the authorization code when needed and returns an authorized client, which prepares FHIR requests with the access token. |

### Requested scopes

| Scope | Purpose |
| --- | --- |
| `launch/patient` | Requests patient context during standalone launch. |
| `openid` | Requests OpenID Connect identity information. |
| `fhirUser` | Requests the authenticated FHIR user's identity; retained with `openid` from the starter configuration. |
| `patient/Patient.read` | Read the authorized patient's demographic record. |
| `patient/MedicationRequest.read` | Read/search the authorized patient's medication orders and prescribing instructions. |
| `patient/Medication.read` | Read associated Medication resources when available and authorized. |

Requested scopes represent the access and context the application asks for, while granted scopes reflect what the authorization server permits. During testing, all six requested scopes were granted. RxTidy requests read-only access to the three FHIR resource types it uses. The `Observation` scope was removed because it is no longer needed.

### Authorization workflow

1. The patient clicks **Sign in**. The `launch.html` file calls `FHIR.oauth2.authorize()` with the configured client ID, scopes, redirect URI and FHIR server base URL (`iss`).
2. The SMART library discovers the server's authorization endpoints and redirects the user to the sandbox to select a patient and approve access.
3. After approval, the authorization server redirects the browser to `index.html` with an authorization code. The OAuth `state` parameter connects the response to the original authorization request.
4. In `loadRecord()`, `FHIR.oauth2.ready()` handles the authorization-code exchange with the token endpoint and returns an authorized FHIR client with an access token and patient context.
5. The library attaches the access token to FHIR requests as a `Bearer` credential. RxTidy uses `client.patient.read()` and `client.request()` to retrieve and display the selected patient's demographics and medication information.

### PKCE and verification

Proof Key for Code Exchange (PKCE) helps protect the authorization-code exchange. The SMART library generates a random code verifier, sends a hashed challenge during authorization, and submits the original verifier when exchanging the authorization code for an access token. The server verifies that the two correspond.

Testing confirmed the use of the `S256` challenge method, successful authorization-code exchange, and authenticated FHIR data retrieval using the access token. The deployed application was also tested successfully.

## Requirement 4: Accurate and understandable information

RxTidy presents documented medication information in a readable format while distinguishing medication order status from patient-reported use.

- **Order status and dates:** Medication orders are grouped by their recorded FHIR status. **Date ordered** uses `MedicationRequest.authoredOn` rather than assuming a medication start date.
- **Missing information:** Unavailable demographics or medication names display **Not recorded**. Missing prescribing fields are omitted, undocumented dose units are identified, and orders without usable instructions display **No prescribing instructions available**.
- **Prescribing instructions:** Documented information is formatted for readability, such as displaying one occurrence per day as **Once daily**. The app does not infer doses, routes, administration times, or as-needed use from incomplete data.
- **Empty results and errors:** The app distinguishes a successful request that returns no orders from a failed request. Authorization errors prompt the user to sign in again.
- **Patient-reported use:** Taking, Not taking, and Unsure are separate from the recorded medication order status. Responses are held temporarily in memory during the current page session and can be included in the printable summary. No FHIR write requests are made, and the original medication records remain unchanged. Unanswered orders appear as **Not reviewed** in the printable summary.

Sandbox records may contain incomplete instructions, outdated orders, or multiple orders for the same medication. RxTidy does not assume that a newer order replaces an earlier one. The printable summary reflects available active orders and patient-reported responses, not a clinically reconciled medication list or treatment recommendation.

## Requirement 5: Responsible development

**Synthetic data:** All clinical data comes from the public SMART Health IT R4 sandbox. RxTidy is an educational prototype and is not intended for real patient data or clinical decision-making.

**Secret protection:** This application uses a public client identifier and does not embed a client secret. The SMART on FHIR JavaScript client library uses browser session storage for authorization state; access tokens, authorization codes, passwords, and PKCE verifier values are treated as sensitive and are excluded from repository content, documentation, and recordings. Signing out clears the application's locally stored SMART authorization session. 

**Read-only access and patient review:** The clinical requests are reads/searches only. Patient-reported answers are kept in a JavaScript `Map` in page memory, not written to FHIR or sent to providers. Answers reset on refresh, sign-out, or patient change. Signing out clears answers and print data. The summary is generated from the currently authorized patient's retrieved data and review choices. Saving or sharing a copy is controlled by the user.

**Limitations:** The sandbox may return incomplete or inconsistent records. The application does not perform medication reconciliation, provide dosing recommendations, save patient review responses between sessions, deliver a daily administration schedule, detect medication changes or send a patient's summary to a provider. Print/PDF output is a point-in-time reference and may become outdated. Real-world use would require appropriate privacy, security, clinical, and interoperability validation.

## Requirement 6: Not applicable

RxTidy includes a printable medication summary that patients can bring to healthcare appointments to help reduce repeated manual information entry. However, the current version does not implement an interoperable sharing workflow such as an International Patient Summary (IPS), SMART Health Link, or QR-based sharing.

## Files

| File | Role |
| --- | --- |
| `launch.html` | SMART launch/configuration |
| `index.html` | Authorization callback and application UI/data processing |
| `styles.css` | Shared responsive RxTidy styling and prescribing instruction styles |
| `.nojekyll` | Static GitHub Pages hosting marker |
| `.gitattributes` | Git text line-ending normalization |
| `health.html` | Static-hosting check |
| `README.md` | Reviewer instructions and explanations |

## Future Improvements

The following are possible future improvements, not capabilities of the current app:

- SMART Health Link / QR-based sharing.
- Detailed daily medication schedule visualization and medication change detection/comparison (deferred after data profiling).
- Secure persistence of patient-reported medication use (future only; no FHIR writes in current version).

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [SMART on FHIR JavaScript client documentation](https://docs.smarthealthit.org/client-js/)
