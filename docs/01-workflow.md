# 01 - Workflow: Pace Club (Mobile Sensors)
 
## What and why
 
Pace Club is an activity tracker where athletes join club challenges, then record a run, walk, hike, or cycle using their phone's sensors (GPS, accelerometer, magnetometer, gyroscope, barometer, and step counter). The system combines the sensor data into pace, distance, and route, then checks the activity before it counts. Suspicious activities go to a moderator, and athletes get one appeal, so rankings stay fair. Athletes earn participation badges, and can optionally save their verified history in Personal Activity.
 
## Swimlane diagram
 
![Pace Club swimlane workflow](https://github.com/ramosrenelle48-pixel/itcc106-3A-pace-club/blob/docs/workflow-1/docs/MOTIONX%20PACECLUB%20-%20Pace%20Club%20Swimlane.png?raw=true)
 
## State diagram
 
![Pace Club state diagram](https://github.com/ramosrenelle48-pixel/itcc106-3A-pace-club/blob/docs/workflow-1/docs/MOTIONX%20PACECLUB%20-%20Pace%20Club%20State%20Diagram.png?raw=true)
 
## Users (lanes)
 
| Lane | Role |
|------|------|
| Club Admin | Creates challenges |
| Athlete | Joins, chooses an activity, taps start, stops and submits, and sees the result |
| Personal Activity | Optional. Saves verified history for athletes who opt in |
| Fall Back | Fallback handling and the threshold policy for sensors |
| Mobile Sensors | Permissions, sensor selection, and the six sensors that record together |
| System | Sensor fusion, validation, and posting verified results |
| Moderator | Reviews flagged activities and decides appeals |
 
## Main steps
 
1. **Create challenge:** the club admin sets the name, activity, goal, and dates. Athletes receive it.
2. **Join:** the athlete accepts the challenge and joins the leaderboard.
3. **Choose activity:** run, walk, hike, or cycle. The activity decides which sensors are used.
4. **Process An Activity:** the chosen activity is the one processed through permissions, sensors, recording, and validation.
5. **Permissions:** the app asks for location and motion access on the **first app use only**. From the second use onward it goes straight to the sensors and never asks again.
6. **Select sensors:** run, walk, and hike use the available sensors. Cycling skips the step counter. Unavailable sensors are skipped and recording continues.
7. **Tap start:** all selected sensors record at the same time.
8. **Sensor fusion:** the system combines GPS, steps, compass, gyroscope, and barometer to fill short GPS gaps. It produces position, heading, cadence, altitude, pace, distance, route, and live stats.
9. **Stop and submit:** the athlete ends the run. All sensors stop and the recorded data is submitted.
10. **Validate:** the system checks GPS speed against steps, compass, and gyroscope; route heading; barometer against GPS elevation; and pace range and data gaps.
11. **Verified (pass):** the run is saved, rankings are updated, it is posted to the feed, and the athlete is notified.
12. **Personal Activity choice:** if the athlete opted in, the verified activity history and outcome are saved. If not, nothing is saved there.
13. **Badges:** the system evaluates participation and app use. It awards an activity participation badge, a challenge participation badge, or an app-use badge, or no badge if none is earned. Badges do not require Personal Activity opt-in.
14. **Finish:** the athlete sees route, pace, rank, and earned badges.
 
## Exception paths
 
### Permission not granted on first use
 
1. The athlete does not grant location or motion access the first time.
2. Recording does not start and the sensors stay off.
3. The app does not prompt again.
 
### Weak signal or out-of-range data
 
1. While recording, the system checks readings against the threshold policy.
2. Within policy: recording continues.
3. A gap or out-of-range reading: fallback uses another available sensor source. If it works, recording continues.
4. No reliable substitute: the run continues with partial supported data and is marked degraded.
 
### Flagged run and appeal
 
1. Validation fails, so the run is flagged and sent to a moderator.
2. The moderator reviews it and sees which sensor check failed.
3. **Wrong flag:** the moderator marks the run Verified, and it follows the normal verified path.
4. **Flag upheld:** the run is Rejected and the athlete is told which check failed.
5. The athlete gets **one appeal**. If it is **overturned**, the run is Verified. Otherwise the **final rejection** stands, and the athlete still sees route, pace, rank, and badges.
 
## Fall back lane
 
- **Fallback handling:** when a sensor fails or data drops out, use another available source to bridge short gaps. Skip unavailable sensors. If no reliable substitute exists, continue with supported partial data and mark it degraded.
- **Threshold policy:** check readings and gaps against activity-specific limits. Flag implausible values or prolonged gaps for validation and moderator review. The exact limits are still to be set.
 
## States of an activity
 
Recording, Submitted, Validating, Verified, Flagged (moderator review), Rejected (appeal possible), Rejected (final). The full flow is in the state diagram above.
 
## Emerging tech and AI
 
- **Mobile sensors (emerging tech):** six phone sensors record together and are combined and cross-checked, so a run is measured and verified, not just taken from GPS alone.
- **AI:** not on the diagram yet. The team still has to decide where it fits (see the open questions in `02-requirements.md`).
 
## Where users could get stuck
 
| Where | What can go wrong | What the app does |
|-------|-------------------|-------------------|
| Permissions | Athlete does not grant access on first use | Sensors stay off, no recording, no prompt again |
| Recording | GPS signal is weak or lost | Fallback uses another source. If none, continue with partial data marked degraded |
| Sensors | Phone has no barometer, or cycling has no step counter | Unavailable sensors are skipped and the run continues |
| Validation | A real run is flagged by mistake | Moderator reviews it. A wrong flag becomes Verified |
| Rejection | Athlete thinks the rejection is unfair | One appeal. If overturned, the run is Verified |
 
## How this differs from today's way
 
| Today | With Pace Club |
|-------|----------------|
| Athletes track runs by hand or with a basic app and trust the numbers | Six phone sensors record together and are cross-checked |
| Anyone can claim a fake time or distance | Every run is validated and suspicious runs go to a moderator |
| A wrongly flagged athlete has no way to respond | The athlete is told which check failed and gets one appeal |
| Challenges and rankings are managed outside the app | The club admin creates challenges and the leaderboard updates from verified runs |
| Progress and rewards are scattered | Badges reward participation, and Personal Activity is an optional history |
 
## Floor coverage
 
| Floor item | Where it happens |
|------------|------------------|
| F1 Live GPS recording that survives weak signal | Tap start, sensor fusion, fallback handling |
| F2 Feed with photos, kudos, and comments | Verified step posts to the feed. Photos, kudos, and comments are in requirements BR-17 and BR-18 |
| F3 Clubs, challenges, and a live leaderboard | Create challenge, Join, rankings updated at Verified |
| F4 Flag-and-appeal for suspicious activity | Validate, moderator review, Rejected, one appeal |
| F5 Analytics: pace, distance, personal bests | Finish and Personal Activity. Analytics detail is in requirements BR-25 |
