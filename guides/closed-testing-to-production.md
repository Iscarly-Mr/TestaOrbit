# From a closed test to a Google Play production request

After two weeks, can you still describe the bug that changed your release? If the answer depends on scrolling through a group chat, start a simple change log before you invite anyone.

## Which requirement applies?

[Google Play’s requirements for newer personal accounts](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en) apply to personal developer accounts created after November 13, 2023. For those accounts the closed test needs at least 12 testers opted in continuously for at least 14 days. Check your own Play Console dashboard for eligibility and any additional steps.

A person who joins on day 10 starts their own period. A group’s headcount, a download counter and a set of short sessions do not prove continuous enrollment. Google decides whether to grant production access.

## Run the test as a small release

1. Choose a flow and a failure mode. “Can someone finish onboarding after denying location permission?” tells you what device state to prepare.
2. [Check one invitation end to end](./play-invite-not-working.md). Confirm the correct package, track, country and version before bringing in a group.
3. Collect feedback privately. Include one ordinary success, one interruption and one recovery case in the plan.
4. Reproduce any issue, record the build containing a fix and ask someone to repeat the original steps. Keep unresolved issues visible.
5. When the dashboard allows it, use your own results to explain recruitment, engagement, audience, feedback, changes and readiness.

| Example only | Notes |
| --- | --- |
| Build and flow | Build 8, account setup with location denied |
| Observation | Continue remained disabled after a return from settings |
| Change | Re-check permission on resume and offer manual location |
| Retest | Repeat on Android 11 and 14. Record the two actual results before closing. |

Keep one row per real finding. Do not paste an example as evidence. If an AI helps draft the production request, ask it to flag missing facts and leave the final submission to the account holder.

## Can a community help?

We build [TestersOrbit](https://testers.melhor.ia.br/en/?utm_campaign=github) to organize real checks, private feedback and follow-ups. Our own groups use 16 seats and a 16-day cycle. Those are Orbit’s scheduling choices. The Play Console remains the source for Google’s eligibility criteria.

[Join our Google Group](https://groups.google.com/g/testaorbit) · [Copy the production review prompt](https://testers.melhor.ia.br/en/?utm_campaign=github#task-4) · [Find testers](./find-android-testers.md)

TestersOrbit · Melhor.ia.br
