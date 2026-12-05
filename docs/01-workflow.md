# 01 - Workflow: Pace Club (Mobile Sensors)

## What and why

Pace Club is an activity tracker where athletes join club challenges, then record a run, walk, hike, or cycle using their phone's sensors (GPS, accelerometer, magnetometer, gyroscope, barometer, and step counter). The system combines the sensor data into pace, distance, and route, then checks the activity for cheating or bad data before it counts. Suspicious activities go to a moderator, and athletes get one appeal, so rankings stay fair and the data stays trustworthy.

## Workflow diagram

![Pace Club workflow](MOTIONX%20PACECLUB%20-%20Pace%20Club%20Swimlane%20Workflow.png)

## Users (lanes)

| Lane | Role |
|------|------|
| Club Admin | Creates challenges |
| Athlete | Joins, records, submits, and views results |
| Mobile Sensors | Collect motion and location data on the phone |
| System | Handles permissions, combines sensor data, validates, and posts results |
| Moderator | Reviews flagged activities and decides appeals |
| Fall Back | Rules for missing sensors and out-of-range data |

## Main steps

1. **Create challenge:** the club admin sets the name, activity, goal, and dates. Athletes receive it.
2. **Join:** the athlete accepts the challenge and joins the leaderboard.
3. **Choose activity:** run, walk, hike, or cycle. The activity decides which sensors are used.
4. **Permissions:** on first use, the app asks for location and motion access. Later it checks the saved permission. If access is denied, recording does not start.
5. **Select sensors:** run, walk, and hike use all available sensors. Cycling skips the step counter. Unavailable sensors are skipped and the run continues.
6. **Start:** the athlete taps Start and all selected sensors record at the same time.
7. **Sensor fusion:** the system combines GPS, steps, compass, gyroscope, and barometer to fill short GPS gaps and estimate position, heading, cadence, and altitude. It produces pace, distance, route, and live stats, which the athlete sees while recording.
8. **Stop and submit:** the athlete ends the run. All sensors stop and the recorded data is submitted.
9. **Validate:** the system checks GPS speed against steps, compass, and gyroscope; route heading; barometer against GPS elevation; and pace range and data gaps.
10. **Result:**
    - **Pass:** the run is marked **Verified**. It is saved, rankings update, it is posted to the feed, and the athlete is notified.
    - **Fail:** the run is **flagged** and goes to a moderator (see exception path).
11. **Finish:** the athlete sees route, pace, rank, and earned badges. Verified results are linked to the athlete's Personal Activity history (verified history, outcome, and badges).

## Exception path (flagged run and appeal)

1. Validation fails, so the run is flagged and sent to a **moderator**.
2. The moderator reviews it and sees which sensor check failed.
3. **Flag is wrong:** the moderator marks it **Verified**, and it follows the normal verified path (saved, ranked, posted, athlete notified).
4. **Flag is upheld:** the run is **Rejected**. The athlete is told which check failed.
5. The athlete gets **one appeal**.
   - **Overturned:** the run is marked **Verified**.
   - **Not overturned:** the rejection is **final**.

## Fall back rules

- **Fallback handling:** use other available sensors to fill short gaps. Skip unavailable sensors and continue with the metrics that are supported.
- **Threshold policy:** apply configurable limits by activity and sensor. Flag out-of-range readings or long data gaps for data-quality review. The numeric values are still to be set.

## States of an activity

| State | Meaning |
|-------|---------|
| Ready | Activity chosen, permissions granted, sensors selected |
| Recording | Sensors are running and live stats are shown |
| Submitted | Athlete stopped the run and data was sent |
| Validating | System is running the sensor checks |
| Verified | Passed validation, or flag was wrong, or appeal was overturned |
| Flagged | Failed validation and is waiting for moderator review |
| Rejected | Moderator upheld the flag; one appeal allowed |
| Rejected (final) | Appeal was not overturned |

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Recording: tap Start
    Recording --> Submitted: stop and submit
    Submitted --> Validating
    Validating --> Verified: pass
    Validating --> Flagged: fail
    Flagged --> Verified: wrong flag
    Flagged --> Rejected: upheld
    Rejected --> Verified: appeal overturned
    Rejected --> RejectedFinal: appeal not overturned
    Verified --> [*]
    RejectedFinal --> [*]
```
