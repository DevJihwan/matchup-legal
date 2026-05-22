# MatchUp Privacy Policy

> **Effective date**: 2026-06-01
> **Last updated**: 2026-05-16
> Contact: privacy@matchup.app *(to be set up)*

This is a starter Privacy Policy draft. **Have a lawyer review it** before
publishing — local laws (Korea PIPA, EU GDPR, California CCPA, Apple App
Store) impose specific disclosure requirements this draft only partially
addresses.

---

## 1. Who we are

MatchUp ("the app", "we") is a mobile sports prediction game for
iOS published by **[OPERATING ENTITY NAME — fill in]** (the "Operator").

## 2. What we collect

We collect the **minimum** data needed for the app to work. No real-money
transactions, no advertising network SDKs, no third-party trackers in v0.1.

| Category | Examples | Why |
|----------|----------|-----|
| Account identifiers | Apple Sign-in user ID, anonymous user ID | Save your predictions, tier, streak across devices |
| Predictions & game state | Picks, XP, tier, streak, badges | Operate the game |
| Friend group membership | Group ID, your nickname inside the group | Friends leaderboard |
| Device diagnostics | Crash logs, basic performance metrics | Bug fixes, stability |
| Subscription status | Apple In-App Purchase receipt | Unlock Pro features |

We do **not** collect:
- Real name, address, phone number, email (Apple Sign-in obscures email via private relay by default).
- Location, contacts, photos, microphone.
- Browsing history outside the app.
- Bank account, credit card, payment method (Apple handles all payment data — we never see it).
- Bookmaker accounts, betting history, or any gambling-related data.

## 3. How we use it

- To operate the game (process predictions, calculate XP, update leaderboards).
- To restore your account across devices.
- To fix bugs (crash logs are aggregated, not linked to your identity).
- To enforce Apple App Store subscription rules.

We do **not** sell or share personal data with advertisers, data brokers,
or any third party for marketing purposes.

## 4. Third-party services

| Service | Purpose | Data shared |
|---------|---------|-------------|
| Apple Sign-in / IAP | Authentication + payments | Per Apple's own privacy policy |
| Supabase (or equivalent backend) | Database + auth | Encrypted in transit & at rest |
| Apple Push Notifications | Match alerts | Device push token only |
| API-Football (read-only data provider) | Match fixtures, scores | We send nothing user-identifying |

If we add analytics or crash reporting later (e.g., TelemetryDeck), we
will update this policy and provide an opt-out.

## 5. Children

MatchUp is rated 12+ and is **not** directed at children under 13. We
do not knowingly collect data from children under 13. If you believe
a child under 13 has provided personal data, contact us and we will
delete it.

## 6. Your rights

You can:
- **See your data** — request an export by emailing privacy@matchup.app.
- **Delete your data** — Settings → Account → Delete Account (planned),
  or email privacy@matchup.app. Deletion is permanent and removes
  predictions, tier, streak, friend group membership.
- **Withdraw consent** — uninstall the app at any time.

Korean residents have additional rights under the Personal Information
Protection Act (PIPA). EU residents have GDPR rights including access,
rectification, erasure, restriction, portability, and objection.

## 7. Data retention

- Active accounts: retained while the account exists.
- Deleted accounts: removed within 30 days. Anonymised aggregate
  statistics may remain (e.g., "how many users predicted Korea wins")
  but cannot be linked back to you.
- Crash logs: 90 days.

## 8. International transfers

If our backend is hosted outside your country (e.g., AWS US regions
via Supabase), your data crosses borders. Where required (GDPR), we
use Standard Contractual Clauses or equivalent mechanisms.

## 9. Security

- All data in transit is HTTPS (TLS 1.2+).
- Database access is restricted to authenticated requests via
  Supabase Row Level Security.
- We have no access to your Apple ID, password, or payment methods.

## 10. Changes

If we materially change this policy, we will post the new version
here and notify active users via push notification.

## 11. Contact

Questions about this policy:
**privacy@matchup.app** (to be set up before launch)

For Korean PIPA matters, the data protection officer is
**[name + contact — fill in]**.
