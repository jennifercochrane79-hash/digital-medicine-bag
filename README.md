# Digital Medicine Bag

*My information. My identity. My care.*

[Launch the patient app](https://jennifercochrane79-hash.github.io/digital-medicine-bag/launch.html) · [Source code](https://github.com/jennifercochrane79-hash/digital-medicine-bag) · [App version demonstrated](https://github.com/jennifercochrane79-hash/digital-medicine-bag/tree/7ed2605e159caa8020993663db0f44a5f9a9e567)

**HL7 Break the Code · Fall 2026 · Jennifer Cochrane**  
Educational prototype. Use synthetic patients and invented answers only. Anyone with a generated link or QR code can read the shared contents.

## Launch and try it

1. Open [launch.html](https://jennifercochrane79-hash.github.io/digital-medicine-bag/launch.html) in a current browser. It starts **patient standalone** mode on the SMART Health IT R4 sandbox. No separate launcher, installation, GitHub account or settings are required.
2. In **Patient Login**, select **Mr. Abdul Koepp** if available. Click **Login**, then **Approve** on the sandbox permission screen. Do not enter a real password. The patient list and records can change.
3. Look for **Digital Medicine Bag**, the selected patient's name and birth date, and **My summary**. Confirm the name before continuing. If the record is sparse, use **Sign out**, reopen the launch link and choose another demo patient with conditions or medication orders.
4. Expand **Health conditions** or **Medication orders**. Choose **May need updating** beside one entry. Open **My questions** and check that the entry appears as a question. This confirms the review workflow works.
5. Under **Identity & care**, leave self-identification blank and select **Elders**. Under **Share**, check only **Cultural care and support preferences**. The preview should show Elders without adding the identity answer or review. Select **My record review and feedback** to include the review too.
6. Review **Full shared data (FHIR)**. With fictional data only, click **Create health link**, then **Open recipient view** or scan the QR code. Confirm the selected items appear separately above the clinical summary. Return to the original tab and choose **Clinical record only** to compare. Creating another link does not revoke the first.

## Requirement 1 — Working app and clear purpose

A First Nations patient travelling from a community nursing station to a regional clinic may have to repeat their history, explain a medication discrepancy and ask for cultural support during a short appointment. Digital Medicine Bag helps them prepare one conversation and decide which additional details to share.

The [starter app](https://github.com/samoanGuy7/Smart-App) provided patient login, a clinical summary and encrypted QR sharing. This fork adds optional record review, a discussion list, multiple community connections, care preferences, five independent disclosure choices, a preview and a recipient view. Someone can request an Elder without answering the identity question.

**Why fireweed and a bee?** In my design, pollen represents information and the bee represents the infrastructure carrying it. Pollination gives something back. That raises a question for every exchange of health information. How will it benefit the people and communities it came from?

## Requirement 2 — FHIR data retrieval and use

[loadSummary](index.html#L401-L424) takes the patient ID from the authorized SMART client. The patient read and five [patient-scoped searches](index.html#L184-L190) run in parallel. Requests below are relative to the R4 base URL. Replace `{id}` with the authorized patient ID. The reader turns search Bundle entries into section lists.

| Request | How the response is used |
|---|---|
| `GET Patient/{id}` via `client.patient.read()` | Name and birth date identify the selected record. |
| `GET Condition?patient={id}&_count=20` | Condition and clinical status for review. |
| `GET AllergyIntolerance?patient={id}&_count=20` | Recorded allergy, status and available reactions. |
| `GET MedicationRequest?patient={id}&_count=20` | Medication order, status and available dosage text. An order alone does not establish current use. |
| `GET Immunization?patient={id}&_count=20` | Vaccine, status and recorded date for discussion. |
| `GET Observation?patient={id}&_count=20` | Results, units, dates and statuses where supported. |

The app [assembles a document Bundle](index.html#L482-L525) in the browser. A Composition identifies the patient and references the section entries. [makeDocument](index.html#L291-L307) adds a QuestionnaireResponse only when selected answers exist. Its subject and source refer to the patient. The app creates these resources locally and never writes them to the sandbox.

## Requirement 3 — SMART workflow and settings

[Launch configuration and authorize()](launch.html#L22-L43) · [Return and ready()](index.html#L257-L262) · [Patient context](index.html#L401-L410)

| Setting | This deployment |
|---|---|
| Launch | Patient standalone. The page builds the sandbox URL from simulator options. The patient is chosen at sandbox login. No EHR launch token is required. |
| FHIR base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/WzMsIiIsIiIsIkFVVE8iLDAsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0/fhir` |
| Public client ID | `my_web_app` identifies the browser app. It grants no access by itself. No client secret is embedded. |
| Redirect URI | `index.html` resolves to `https://jennifercochrane79-hash.github.io/digital-medicine-bag/index.html`. The server must accept this exact callback so the code returns to the intended app. |
| Library | SMART JS client (`fhirclient` 3.0.1). |

### Requested scopes

| Scope | Purpose |
|---|---|
| `launch/patient` | Request the selected patient context. |
| `openid` | Request OpenID Connect authentication and an ID token. |
| `fhirUser` | Request the signed-in user's FHIR identity claim. The app uses patient context to select records. |
| `patient/Patient.read` | Read patient demographics. |
| `patient/Condition.read` | Read conditions. |
| `patient/AllergyIntolerance.read` | Read allergies and intolerances. |
| `patient/MedicationRequest.read` | Read medication orders. |
| `patient/Immunization.read` | Read immunizations. |
| `patient/Observation.read` | Read results and measurements. |

The server can grant fewer permissions than requested. The access token authorizes only granted access. The ID token serves a different purpose, identifying the authenticated user.

1. `FHIR.oauth2.authorize()` starts discovery using the FHIR base and SMART configuration at `.well-known/smart-configuration`. The library locates authorization and token endpoints and redirects the browser for login and approval.
2. The sandbox launch uses PKCE with S256. The library sends a challenge and retains the verifier. After approval the browser returns with a short-lived authorization code and state.
3. `FHIR.oauth2.ready()` resumes the flow, associates the response with the saved launch and exchanges the code and verifier for an access token when needed. The library supplies the authorized client and selected patient context.
4. The client attaches the bearer token to FHIR requests. No token needs to be copied into code, the README or the QR code.

## Requirement 4 — Accurate and understandable information

- The first page of each search is displayed, requesting 20 entries. This may omit records. Results are not guaranteed to be the most recent.
- **No entries returned** means the search returned no matching entries. It does not establish that the patient has no allergies. **Unavailable** indicates a failed section request and pauses sharing. A patient-read failure prevents the summary from loading.
- Patients can describe whether conditions, allergies and orders match their understanding. Results and immunizations invite questions without asking patients to verify clinical accuracy.
- Review flags do not amend the chart. The recipient sees voluntary statements labelled **Patient-reported information**. The app cannot verify them, reconcile records across systems or interpret every FHIR value type.

## Requirement 5 — Responsible development

Use synthetic SMART Health IT data only. AI assisted with development, testing and documentation. The repository contains public configuration. Keep credentials, authorization codes, tokens, private links, QR images and browser storage out of commits and recordings. Use fictional examples and obscure the QR and link when recording.

The care form and review are temporary. Refreshing or signing out clears those inputs. The SMART library manages authorization state separately. Generated links remain usable independently of the session. The app does not offer recipient authentication, guaranteed expiry or revocation. It is unsuitable for real health data.

The choices control **additional patient-entered information**. Underlying FHIR resources may already contain identity information or details beyond the visible summary. Free text may disclose other categories. Inspect the full preview before sharing.

This prototype collects no permission for secondary use. Individual disclosure choices cannot establish collective authorization. Real deployment would require First Nations leadership and community-specific governance, privacy and security review, accessibility testing and clinical validation.

## Requirement 6 — Kill the Clipboard

[Prepare the document](index.html#L291-L307) · [Encrypt and upload](index.html#L426-L481) · [Open a shared link](index.html#L371-L397)

The patient can bring a reusable snapshot to another provider instead of rewriting their history. Five additions start unchecked for each new selection: review feedback, questions, First Nations self-identification, community connections and support preferences. The preview uses the document prepared for encryption.

The browser encrypts the IPS-style document with a fresh AES-256-GCM key using JOSE. It uploads the encrypted file to the public demo service at `api.vaxx.link`. The SMART Health Link contains the manifest address and decryption key. The QR code encodes a recipient URL with that link in the fragment. Anyone who receives it can read the document.

The app's recipient view requests the manifest, retrieves and decrypts the file in the browser, and presents patient-reported and clinical sections. It does not import data into an EHR. Full IPS conformance and rendering of supplemental answers by third-party viewers have not been independently validated.

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) · [FHIR R4 QuestionnaireResponse](https://hl7.org/fhir/R4/questionnaireresponse.html)

