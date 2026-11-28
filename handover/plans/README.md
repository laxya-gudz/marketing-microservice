# Feature plans

The planning documents written before each later feature, kept as an example of the working
method ([08-how-we-worked.md](../08-how-we-worked.md)) and as the reasoning behind the code.
They are historical: the code and [`docs/`](../../docs/) are the current truth, and some details
changed during implementation (each feature's commit message and its docs say what shipped).

| Plan                                                                           | Feature                                                          | Shipped as                           |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------- | ------------------------------------ |
| [marketing-app-frontend-revamp-plan.md](marketing-app-frontend-revamp-plan.md) | "Gudz Marketing" redesign of the whole app, 13 phases            | f7e041f … 261f446 (2026-11-04 to 07) |
| [inbox-kinso-revamp-plan.md](inbox-kinso-revamp-plan.md)                       | Colour channel logos and the Kinso-style inbox                   | d105101, 95dbf44, 4756983, fa06b50   |
| [inbox-locked-composer-plan.md](inbox-locked-composer-plan.md)                 | Locked reply box when the 24-hour window is closed               | 0776775                              |
| [org-reporting-currency-plan.md](org-reporting-currency-plan.md)               | INR / India time defaults and the Reporting settings             | 4e89adf                              |
| [organic-analytics-plan.md](organic-analytics-plan.md)                         | Instagram organic for Unified Login, YouTube per-video analytics | cbe05e1, a31ff0f                     |
| [demo-video-plan.md](demo-video-plan.md)                                       | The demo video (outside the repo)                                | `out/demo-video/` on the old PC      |

Plans for the earlier phases (0–10, Google Ads, Meta Ads, WhatsApp, YouTube, Instagram DMs) were
written into the architecture decision records instead: [`docs/adr/`](../../docs/adr/).
