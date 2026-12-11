# 02 - Business Requirements: Pace Club (Mobile Sensors)

Traced to the final swimlane and state diagram in `01-workflow.md`.

## Workflow steps used

| ID | Step |
|----|------|
| W1 | Club admin creates a challenge |
| W2 | Athlete joins the challenge and leaderboard |
| W3 | Athlete chooses an activity (run, walk, hike, cycle) |
| W4 | Process An Activity |
| W5 | Permissions (first app use only) |
| W6 | Select sensors |
| W7 | Tap start, all selected sensors record together |
| W8 | Sensor fusion and live stats |
| W9 | Stop and submit |
| W10 | Validate |
| W11 | Verified: saved, rankings updated, posted to the feed, athlete notified |
| W12 | Personal Activity choice (optional) and badges |
| W13 | Finish: route, pace, rank, and badges |
| E1 | Failed validation: flagged and sent to the moderator |
| E2 | Moderator decision (wrong flag or upheld) |
| E3 | Rejected: athlete is told, one appeal, final rejection |
| FB | Fall back lane: fallback handling and threshold policy |

## Floor items (all Must)

- F1 Live GPS recording that survives weak signal
- F2 Feed with photos, kudos, and comments
- F3 Clubs, challenges, and a live leaderboard
- F4 Flag-and-appeal for suspicious activity
- F5 Analytics: pace, distance, personal bests

## Requirements

| ID | Requirement | Business rule | Priority | Step | Floor |
|----|-------------|---------------|----------|------|-------|
| BR-01 | Users can sign up and log in as athlete, club admin, or moderator. | Protected pages need login. Each role sees only what it is allowed to. | Must | - | - |
| BR-02 | A club admin creates a challenge with name, activity, goal, and dates. Athletes receive it. | Only a club admin can create a challenge. End date must be after start date. | Must | W1 | F3 |
| BR-03 | An athlete can accept a challenge and join its leaderboard. | One entry per athlete per challenge. Cannot join after the end date. | Must | W2 | F3 |
| BR-04 | An athlete chooses an activity: run, walk, hike, or cycle. | The activity decides which sensors are used. | Must | W3 | - |
| BR-05 | Process An Activity: the app creates an activity record for the chosen type and moves it through its states. | Each activity has one owner, one type, and one state at a time. | Must | W4 | - |
| BR-06 | The app asks for location and motion access on the first app use only. From the second use it goes straight to the sensors. | Never ask again. If access was not granted the first time, keep sensors off, do not record, and do not prompt again. | Must | W5 | F1 |
| BR-07 | The system selects sensors based on the activity. | Cycling skips the step counter. Barometer is mainly for hiking. Unavailable sensors are skipped and recording continues. | Must | W6 | F1 |
| BR-08 | When the athlete taps start, the app records the live GPS route, distance, and pace. | GPS is the primary scoring sensor for every activity. | Must | W7 | F1 |
| BR-09 | All selected sensors record at the same time: accelerometer, magnetometer, gyroscope, barometer, and step counter. | Sensor data is saved with the activity for validation. | Must | W7 | F1 |
| BR-10 | Recording keeps going on weak GPS signal and does not crash or lose data. | Fallback handling: use another available source to bridge short gaps. If no reliable substitute exists, continue with supported partial data and mark it degraded. | Must | FB | F1 |
| BR-11 | The system combines sensor data into position, heading, cadence, altitude, pace, distance, and route, and shows live stats while recording. | Sensor fusion uses all available sensors. | Must | W8 | F1 |
| BR-12 | A desk simulation mode lets the team test recording indoors. | Simulated activities are labelled and never count on the leaderboard. | Should | W7 | F1 |
| BR-13 | The athlete can stop and submit the run. All sensors stop and the data is sent. | A submitted run cannot be edited. | Must | W9 | - |
| BR-14 | The system validates each run: GPS speed against steps, compass, and gyroscope; route heading; barometer against GPS elevation; pace range; and data gaps. | Threshold policy: limits are configurable by activity and sensor, not hard-coded. Implausible values or prolonged gaps are flagged. | Must | W10 | F4 |
| BR-15 | A run that passes validation is marked Verified, saved, and the athlete is notified. | Only Verified runs count for rankings. | Must | W11 | F4 |
| BR-16 | The leaderboard updates when a run is Verified. | Only Verified runs inside the challenge dates count. | Must | W11 | F3 |
| BR-17 | A Verified activity is posted to the feed with a photo and its summary. | The athlete adds a photo. Flagged activities are hidden from the feed. | Must | W11 | F2 |
| BR-18 | Users can give kudos and comments on an activity. | One kudos per user per activity. Not on your own activity. Owner and moderator can delete a comment. | Must | W11 | F2 |
| BR-19 | A run that fails validation is flagged and sent to the moderator queue. | A flagged run is removed from the leaderboard while it is pending. | Must | E1 | F4 |
| BR-20 | A moderator reviews a flagged run and sees which sensor check failed. | Wrong flag: mark Verified. Flag upheld: mark Rejected. The decision is recorded. | Must | E2 | F4 |
| BR-21 | A Rejected athlete is told which check failed and can appeal once. | One appeal only. If overturned, the run is Verified. Otherwise the final rejection stands. | Must | E3 | F4 |
| BR-22 | A finish screen shows route, pace, rank, and earned badges. | Shown at the end of every run, including after a final rejection. | Must | W13 | F5 |
| BR-23 | The system awards badges for participation: an activity participation badge, a challenge participation badge, or an app-use badge. | Badge criteria are configurable. Badges do not require Personal Activity opt-in. No badge if none is earned. | Must | W12 | F5 |
| BR-24 | Personal Activity is optional: an athlete can opt in to save verified activity history and outcomes. | Only athletes who opt in have history saved. Opting out saves nothing there. | Should | W12 | F5 |
| BR-25 | Athletes see analytics for pace and distance over time, and their personal bests. | Uses Verified runs only. A personal best updates only from a Verified run. | Must | W13 | F5 |

## Out of scope (not in Build 1 or this term)

- Smartwatch or wearable sync.
- Turn-by-turn navigation and map routing.
- Real money, payments, or prizes (the course uses simulated money only).
- Automatic machine-learning cheat detection. Build 1 uses configurable threshold rules plus moderator review.
- Recording on the web. Recording is mobile-only. Web is for history, clubs, challenges, analytics, and moderation.
- Later (Could): hide start and end location of an activity; export history as GPX; AI explanation of flagged runs (proposed, not decided).

## Assumptions

- Athletes use a phone with GPS and motion sensors. Not every phone has a barometer, so it is skipped when missing.
- Threshold numbers and badge criteria are not set yet and will be tuned during testing.
- Moderators are a separate role.
- Test data only. No real personal location data.
- One appeal per rejected run.

## Top five risks and how to check each early

| # | Risk | Early check |
|---|------|-------------|
| 1 | GPS drops indoors or in weak signal | Test with desk simulation mode and one outdoor run |
| 2 | Permission is not granted on first use and the app never asks again | Test the denied path: sensors stay off and the app shows a clear message |
| 3 | Wrong thresholds cause false flags | Run test activities, tune the limits, and rely on moderator review and one appeal |
| 4 | Battery drain from running all sensors | Test a 20 to 30 minute run and note the drain |
| 5 | Location privacy | Use test data only and keep hide-location as a Could |

## Open questions

- Where will the AI feature go? The course requires one, and the final diagrams do not show it yet. One idea: an AI-written explanation of why a run was flagged, for the moderator and the athlete, with a standard message as the fallback.
- If an athlete did not grant access on first use, how do they turn it on later (for example through the phone settings)?
- What are the numeric threshold values for each activity and sensor?
- What exact criteria earn each badge?

## Build 1 demo map

| Demo topic | Where it lives | Status |
|------------|----------------|--------|
| Environment Setup | README checklist, Gate 1 screenshots, two members run starters live | To do |
| Workflow | `docs/01-workflow.md` | Done, in review |
| Architecture | Architecture diagram (Expo app and Next.js web, Supabase, Docker and GitHub Actions) in `docs/03-analysis.md` | To do |
| Database Design | `docs/04-database.md` (tables and which workflow steps use them) | To do |
| Software Development Tools | Tools list in the README (VS Code, Git and GitHub, Node.js, Docker, Expo Go, Figma, Supabase, Lucid) | To do |

## Traceability check

- Every workflow step (W1-W13, E1-E3, FB) has at least one requirement.
- All five floor items (F1-F5) are covered by requirements, and each floor item has at least one Must.
- Total: 25 (Must 23, Should 2). This is within the 15 to 25 range.
- Step 9: create one GitHub issue per Must requirement with the ID in the title, labelled with its floor item.
