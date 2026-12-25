# US A2P 10DLC Registration Fees (Post-August 2025), Error 30034 Fixes & Opt-In Templates

Verified pass-through fees from The Campaign Registry (TCR) after the August 1, 2025 fee increase, read directly from Twilio Help Center, Twilio Error 30034 docs, and Quo (OpenPhone) Carrier Registration docs on 2026-12-25.

Interactive fee estimator and customizable opt-in / Privacy Policy generator: [aireceptionists.cc/a2p-10dlc](https://aireceptionists.cc/a2p-10dlc). Compare missed-call text-back tools vs AI voice receptionists: [aireceptionists.cc/missed-call-text-back](https://aireceptionists.cc/missed-call-text-back).

## All 5 US carrier registration tracks

| Track | Brand fee | Vetting fee | Monthly fee | First-year total | Numbers covered | Approval window |
|---|---:|---:|---:|---:|---|---|
| Small business with EIN (< 6,000 texts/day) | $4.50 | $15 | $1.50/mo | $37.50 | Multiple local 10-digit numbers under one campaign | 24 to 48 hours typical; up to 20 days during manual carrier review |
| Sole proprietor without EIN | $4.50 | $15 | $2/mo | $43.50 | Strictly 1 local 10-digit phone number per registration | 5 to 7 business days typical; up to 20+ days if manually reviewed |
| High-volume business with EIN (> 6,000 texts/day) | $46 | $15 | $10/mo | $181 | Multiple local numbers and multiple use-case campaigns | 1 to 3 weeks (includes Secondary Vetting) |
| 501(c)(3) charity or nonprofit with EIN | $4.50 | $15 | $3/mo | $55.50 | Multiple local numbers under one Charity campaign | 1 to 3 weeks |
| Toll-free number (800, 888, 877, 866, 855, 844, 833) | $0 | $0 | $0/mo | $0 | 1 separate verification required per toll-free number | 2 to 3 weeks (mandatory since November 8, 2023) |

## Top 5 A2P 10DLC rejection reasons and fixes

### EIN / CP-575 mismatch: Legal business name or address does not match IRS Form CP-575

- **Why carriers reject it:** Automated EIN checks compare your exact punctuation, legal suffix (LLC, Inc., Corp.), and street/suite address against IRS records.
- **How to fix it:** Copy your business name and address character-for-character from IRS Form CP-575 or Letter 147C. Wait until a brand-new EIN is at least 30 days old before submitting.

### Missing opt-in near form: SMS opt-in language is buried in the footer instead of next to the phone field

- **Why carriers reject it:** Carrier reviewers open your website contact form. If the phone box has no nearby disclosure or uses a pre-checked box, they reject the campaign and keep the $15 vetting fee.
- **How to fix it:** Place an unchecked checkbox (or clear notice) directly above the submit button stating what texts the caller will receive, 'Message and data rates may apply', 'Reply STOP to opt out', and a link to your Privacy Policy.

### Privacy Policy gap: Privacy Policy does not ban sharing SMS consent with third parties

- **Why carriers reject it:** Carriers reject campaigns whose Privacy Policy allows sharing phone numbers or SMS opt-in data with affiliates or marketing partners.
- **How to fix it:** Add one explicit sentence to your Privacy Policy: 'No mobile information will be shared with third parties or affiliates for marketing or promotional purposes.'

### Error 30034: Outbound texts fail with Twilio Error 30034 (Unregistered Number)

- **Why carriers reject it:** The phone number sending the SMS is not attached to an approved A2P 10DLC Campaign Messaging Service, or you attached a second number to a Sole Proprietor campaign.
- **How to fix it:** Wait for campaign approval, add the +1 number to your approved Messaging Service sender pool, or keep only one number on a Sole Proprietor campaign.

### Prohibited S.H.A.F.T. / high-risk content: Website or sample texts touch carrier-blocked categories

- **Why carriers reject it:** US carriers block A2P 10DLC messaging for payday/short-term loans, third-party lead generation/affiliate blasts, debt collection, cannabis/CBD, gambling, firearms, alcohol, tobacco/vaping, and adult services.
- **How to fix it:** Ensure both your sample messages and your live website clearly reflect direct customer service (bookings, missed-call follow-up, appointment confirmations) rather than third-party lead brokering.

## Compliant website SMS opt-in and Privacy Policy clauses

### Website contact form opt-in (place above Submit, unchecked by default)

> By providing your phone number, you agree to receive customer service and appointment text messages from [Business Name]. Message frequency varies. Message and data rates may apply. Reply STOP to opt out or HELP for help. View our Privacy Policy and Terms of Service.

### Privacy Policy SMS non-sharing clause

> SMS Consent & Mobile Information: No mobile information will be shared with third parties or affiliates for marketing or promotional purposes. Information sharing to subcontractors in support services, such as customer service or messaging delivery, is permitted. All other use case categories exclude text messaging originator opt-in data and consent; this information will not be shared with any third parties.

License: CC BY 4.0, credit [AIreceptionists.cc](https://aireceptionists.cc) with a link.
