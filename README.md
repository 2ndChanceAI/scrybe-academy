# Scrybe Academy

A credit-building and coaching platform for nonprofits, built by Richard (RJ) Jones of [Scrybe Solutions](https://www.scrybesolutions.com) on top of the open-source [ClassroomIO](https://github.com/classroomio/classroomio) learning platform. I designed every feature with Claude Code.

The idea came from my own life. I came home from incarceration with a 495 credit score and rebuilt it to 749. Scrybe Academy gives nonprofits the tools to help their participants do the same: learn, set goals, fix their credit reports and get coached, while the organization tracks outcomes for funders.

![Scrybe Academy home](screenshots/05-after-scrybe-academy-home.jpg)

## What I built (20 patches)

| Feature | What it does |
|---|---|
| **Credit Journey** | Each participant logs credit milestones and scores, with a progress tracker and score trend |
| **Credit Tracker** | Admins see one row per participant: steps done, first and latest score, change |
| **Dispute Helper** | Guided questions match a situation to the right CFPB complaint category and FCRA or FDCPA section, then create fill-in dispute letters per bureau or lender with follow-up dates. Nothing is uploaded, and SSNs and full account numbers are never stored |
| **Credit privacy choice** | Each participant decides what staff can see: nothing, progress only, or progress and scores |
| **My Goals** | Secured card graduation, loan payoff and savings goals, with sub-goals and monthly check-ins |
| **Coaching** | Admins assign coaches; coaches log sessions; participants see their coach and next follow-up |
| **Grant reports** | Anonymous CSV exports (participant codes, never names) for funder reporting |
| **Impact dashboard** | People reached, enrollments, completion rate, certificates and credit outcomes |
| **AAN Directory** | Members and partner organizations of the Advocacy and Access Network |
| **Wix intake and Wix Sync** | Website sign-ups enroll people; academy activity flows back to Wix automations |
| **Inkra link** | Connects learners to their case record in [Inkra](https://github.com/2ndChanceAI/inkra-showcase) over signed requests, with consent at every step. Learners are asked whether they are in a program that uses Inkra; only a yes, or an invite their case manager sent with their agreement, connects them. Courses linked to an Inkra program are invite-only. Results from linked and assigned courses go to the case record automatically; other courses only if the learner chooses. Credit data follows the learner's choice unless their program's grant requires it (they see a notice), and stopping sharing removes what was sent. Only learners who confirmed their email are sent; goal titles, credit notes and dollar amounts never are |

## Screenshots

**Dispute Helper: find your dispute**
![Identity theft match](screenshots/61-finder-idtheft.jpg)

**Fill-in letters, one per bureau, with follow-up dates**
![Letters and follow-up](screenshots/71-letters-and-followup.jpg)

**Credit Journey and privacy choice**
![Credit Journey](screenshots/35-student-credit-journey.jpg)
![Privacy choice](screenshots/80-privacy-choice.jpg)

**My Goals: loan payoff and secured card**
![Loan dashboard](screenshots/goal-2-loan-dashboard.jpg)
![Secured card dashboard](screenshots/goal-3-card-dashboard.jpg)

**Coaching and grant reports**
![Coach view](screenshots/coach-2-tutor-participant.jpg)
![Grant reports](screenshots/coach-4-grant-reports.jpg)

**Impact dashboard**
![Impact](screenshots/30-admin-impact.jpg)

More in [screenshots/](screenshots/). All names and numbers shown are test data.

## Privacy and security

- The Dispute Helper never stores names, addresses, SSNs or full account numbers. Fields that contain them are blocked in the browser and on the server.
- Participants choose who sees their credit information, and nothing is shared until they choose. The one exception is a program whose grant requires sharing credit progress with case records; participants in that program see a notice saying so on their privacy choice.
- A pre-launch security review (Semgrep, Gitleaks, ZAP and a hand review) found six issues in my code, all fixed in patch 0007. See [SECURITY-REVIEW.md](SECURITY-REVIEW.md).

## Status

Built and tested on a local copy of ClassroomIO in November 2026, and moved onto ClassroomIO `c94def65` (December 2026). Not yet deployed. To try it, apply the patches to that ClassroomIO commit in order:

```
git checkout c94def65
git am patches/*.patch
pnpm install
```

## License

ClassroomIO is AGPL-3.0, so these patches are shared under AGPL-3.0 as well. See [LICENSE](LICENSE).
