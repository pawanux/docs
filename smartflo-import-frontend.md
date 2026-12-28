# Smartflo (Tata Tele) – Import Numbers: Frontend Changes

Ticket: EN-3058 · Backend: already merged and deployed on dev (`unleashx_apis`, `dev`).
Frontend repo: `foundation`. Only one screen needs changes: `src/app/voice-ai/PhoneNumbers.jsx` (+ icon in `src/constants/Config.js`).

## What is new
A new telephony provider **Smartflo** in *Voice AI → Phone Numbers → Add Number → Import*. User enters the email and password of their Tata Smartflo account. No other provider fields.

## Changes (follow the Vobiz/Telnyx pattern already in the file)

### 1. Icon – `src/constants/Config.js`
```js
export const SMARTFLO_ICON = "/images/providers/smartflo.png";
```
Add the logo file at `public/images/providers/smartflo.png` (design to provide).
Import `SMARTFLO_ICON` in `PhoneNumbers.jsx` (line ~23 import from `@/constants/Config`).

### 2. Provider card – `providerCardList`
```js
{ key: "smartflo", name: "Smartflo", description: "Connect using your Tata Smartflo account email and password.", image: SMARTFLO_ICON, disabled: false },
```

### 3. Form fields – `providerFields`
```js
smartflo: [
  { key: "email", label: "Email", placeholder: "Enter Smartflo account email" },
  { key: "password", label: "Password", placeholder: "Enter password", type: "password" },
],
```

### 4. Import-only lists
```js
const IMPORT_PROVIDERS = [..., "smartflo"];
const HIDDEN_IN_PURCHASE_FLOW = [..., "smartflo"];   // import only, no Buy Number
```

### 5. Creds mapping – `buildProviderCreds`
```js
case "smartflo":
  return { email: (f.email || "").trim(), password: f.password || "" };
```
Same creds object is used for both calls below (no extra import-only fields). No `region` and no `flow_type` needed.

## API contract (no frontend code change needed in the calls themselves)
Existing calls already in `PhoneNumbers.jsx` work as is:

1. **List account numbers** – `POST /api/verification/list-account-phone-numbers`
   ```json
   { "provider": "smartflo", "creds": { "email": "...", "password": "..." } }
   ```
   Response: `data.phoneNumbers[] = { phone_number, label_name, sid, capabilities, provider_data }`, `data.total`.
2. **Import** – `POST /api/verification/import-phone-number`
   ```json
   { "provider": "smartflo", "creds": { "email": "...", "password": "..." },
     "phoneNumbers": [ { "phoneNumber": "+91...", "labelName": "..." } ] }
   ```

## Errors shown to the user (come from backend `message`)
- Wrong email/password → "Invalid Smartflo credentials. Please check your email and password and try again"
- Number not in account → "Phone number not found in Smartflo account"
- Rate limit → "Smartflo rate limit exceeded..."

## Notes
- `ImportNumberSidebar.js` is not used for this flow; no change there.
- Password must be a masked field and never logged.
- Smartflo calling (voice gateway) is not built yet; this ticket is import only.

## Test checklist
- Smartflo card shows in Import, not in Buy Number.
- Valid creds → account numbers list loads; select and import → number appears in table.
- Invalid creds → error toast, no list.
- Already imported number → "already exists" error.
