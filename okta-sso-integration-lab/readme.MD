# Okta SSO Integration Lab — Salesforce

## Goal
Configure SAML 2.0 Single Sign-On between Okta (IdP) and Salesforce (SP), assign access via group membership, and validate both login and access revocation end to end.

---

## Implementation

- Added the Salesforce integration in Okta via the OIN app catalog
- Configured SAML 2.0 settings on both sides — ACS URL, Entity ID, and X.509 certificate exchange between Okta and Salesforce
- Assigned Salesforce access to an Okta group (not individual users) to keep access scalable and auditable
- Tested the full SSO login flow as an assigned user — confirmed dashboard access and authentication without a separate Salesforce login
- Removed the user from the group and confirmed the app tile disappeared from the dashboard on refresh — access revoked automatically, no manual deprovisioning required

---

## Skills Demonstrated

- SAML 2.0 app integration (ACS URL, Entity ID, X.509 certificate exchange)
- IdP-initiated SSO configuration
- Group-based access control and access revocation
- Identity federation between Okta and a third-party SaaS application

---

## Key Takeaway

Group-based access control means access lives with the group, not the user. Add someone to the group — they get access. Remove them — it's gone. No tickets, no manual steps, no spreadsheets. That's what a scalable access model looks like in practice.

---

## Part of a Larger IAM Portfolio

This is one of 18 hands-on labs I'm building across Okta covering JML lifecycle, SCIM provisioning, MFA policy layering, RBAC, and Okta Workflows automation.

Full portfolio: [github.com/aldavid91](https://github.com/aldavid91)

---

## Status
Complete ✓
