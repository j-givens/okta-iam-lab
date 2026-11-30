# 03 MFA / Access Policy

## Starting Point
![App sign-in policies before my changes](../screenshots/policies-before.png)

Before adding a new policy, Okta's default sign-in policy requires any two factors, which apply to all apps.

## Changes
Due to the finance department having access to sensitive information, I decided to create a policy called "Strict Finance" that only applies to dept-finance. Then, I attached the new policy to their app so it doesn't use the default one.

## Strict Finance Rule
- **Applies to:** dept-finance
- **Requires:** Knowledge/Biometric Factor Types, such as password, passkey (FIDO2 WebAuthn), or Okta Verify
- **Re-authentication:** Every sign-in
- **Catch-all rule:** Requires any two factors, re-authentication every sign-in

After these changes, this is what the policy screen looks like.
![App sign-in policies after](../screenshots/policies-after.png)

## Why?
As stated previously, finance get stricter rules due to the sensitive information that they're able to access. They have access to payment & bankroll data, and potentially personal identity data, making their accounts a bigger target. Their default rules didn't include the strongest options, so I ensured that re-authentication takes place on every sign-in. 

## Testing
When Kelsey Clark signs in, she was asked to use a saved passkey from Windows Hello, or via phone or tablet. If she were to use a phone or tablet, she then scans a QR code with her phone, and is granted authorization through a biometric face scan. 
![Second-factor prompt](../screenshots/finance-auth.png)


If Kelsey Clark were to fail authentication, she isn't permitted access.
![Clark Failing Authentication](../screenshots/clark-denied.png)

Lastly, here is what it looks like within logs.
![Clark Success/Fail](../screenshots/policy-success-fail.png)

## What I'd change
In a real setting, I would create even stricter policies by implementing ABAC + adaptive authentication to ensure that this private information can only be accessed during company hours, on company devices, by the finance department only. 
