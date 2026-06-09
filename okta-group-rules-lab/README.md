# Okta Group Rules Automation Lab

## Goal
Automate application access using Okta group rules so users receive the right access automatically based on their profile attributes — no manual assignment required.

---

## Scenario
Users in the Sales department should automatically receive access to Sales applications. When a user's department attribute is set to "Sales," they are added to the Sales group and provisioned access immediately — no admin intervention needed.

---

## Implementation

- Created department-based groups in Okta (Engineering, Sales, IT, HR, Finance) to serve as the access control layer
- Built group rules using profile attribute conditions — e.g. `user.department == "Sales"` auto-assigns users to the Sales group
- Added the Bookmark App (Reddit) to simulate a real SaaS application and assigned it to the Sales group
- Confirmed that users with `department = Sales` automatically received app access upon group rule evaluation
- Tested rule behavior by changing a user's department attribute — confirmed they were removed from Sales and added to the correct new group automatically
- Verified access revocation: user removed from group = app tile removed from dashboard on next refresh

---

## Skills Demonstrated

- Okta group rules and attribute-based access control
- RBAC (Role-Based Access Control) — access tied to role/department, not individual users
- Automated JML (Joiner-Mover-Leaver) — access updates automatically when attributes change
- Application access management via group membership

---

## Key Takeaway
Group rules turn a manual access management process into an automated one. When someone joins Sales, they get Sales tools. When they move to Engineering, Sales access is revoked and Engineering access is granted — all from a single attribute change. No tickets, no spreadsheets, no human error.

---

## Part of a Larger IAM Portfolio
This is one of 18 hands-on labs I'm building across Okta covering JML lifecycle, SCIM provisioning, MFA policy layering, RBAC, and Okta Workflows automation.

Full portfolio: [github.com/aldavid91](https://github.com/aldavid91)

---

## Status
Complete ✓
