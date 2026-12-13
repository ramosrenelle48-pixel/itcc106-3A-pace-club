# 01 - System Workflow: Pace Club (Mobile Sensors)

## 1. End-to-End State & Swimlane Overview

The **MotionX Pace Club** workflow coordinates three primary actors—**Athlete**, **Mobile App / System**, and **Moderator**—from challenge enrollment through mobile sensor initialization, batch recording, threshold validation, moderation/appeals, optional history persistence, and badge distribution.

---

## 2. Step-by-Step Workflow Stages

### Stage 1: Challenge Enrollment & Activity Setup
1. **Challenge Created:** An admin or authorized creator sets up a challenge (`challenges`) under a club (`clubs`) with a target `activity_type`, numeric `goal`, `start_date`, and `end_date`.
2. **Athlete Joins Challenge:** An athlete accepts the challenge (`athlete accepts challenge`), creating an enrollment record in `challenge_participants`.
3. **Choose Activity Type:** The athlete selects `run`, `walk`, `hike`, or `cycle`.

### Stage 2: Permission Check & Sensor Initialization
4. **Check Permission & App-Use Count:** The system inspects `users.app_use_count`, `users.location_granted`, and `users.motion_granted`.
   * **First App Use Only (`app_use_count == 0`):**
     * Prompt the athlete for location and/or motion sensor permissions.
     * **Access Granted:** Proceed to sensor selection (`Select sensors; direct access from second use`) and increment `app_use_count`.
     * **Access Not Granted (Denied):** Transition to **No recording; sensors off**. No sensor telemetry is recorded, and the workflow terminates.
   * **Second & Later Uses (`app_use_count >= 1`):**
     * Bypass the permission prompt completely and proceed directly to available sensor access without showing a permission dialog.
5. **Select Sensors:**
   * **Run, Walk, Hike:** Bind all available location and motion sensors (GPS, accelerometer, step counter).
   * **Cycle:** Automatically skip the step counter sensor; bind GPS/location and motion sensors only.
   * **Unavailable Sensors:** Skip missing hardware sensors gracefully without interrupting setup.

### Stage 3: Active Recording & Real-Time Threshold Monitoring
6. **Start & Record Selected Sensors:** The athlete begins the session (`activities.started_at`). Selected sensors capture readings in buffered batches (`sensor_readings`).
7. **Check Activity & Sensor Thresholds:**
   * Each sensor batch is evaluated against active `threshold_policies` (`min_value`, `max_value`, `max_gap_sec`).
   * **Within Policy:** Continue normal sensor recording.
   * **Gap or Out-of-Range Detected:** Trigger **Fallback to available sensor source** (`sensor_readings.is_fallback = true`):
     * **Alternate Source Works:** Resume recording using the substitute sensor source.
     * **No Reliable Substitute:** Flag the activity as degraded (`activities.is_degraded = true`) and **Continue with partial supported data** until the athlete stops the workout.
8. **Stop and Submit Activity:** The athlete finishes the session (`activities.submitted_at`) and submits the activity for validation.

### Stage 4: Automated Validation, Moderation & Appeals
9. **Validate Activity Result:** The system executes `validation_checks` against `threshold_policies`:
   * **Pass:** Activity transitions directly to **Verified activity**.
   * **Flag:** Activity is routed to **Moderator reviews flagged result** (`reviews`).
10. **Moderator Review:**
    * **Flag Cleared (`cleared`):** Activity transitions to **Verified activity**.
    * **Rejection Upheld (`upheld`):** Activity transitions to **Rejected; appeal possible**.
11. **Athlete Appeal (If Rejected):**
    * The athlete may submit a single formal appeal (`appeals`) tied to the rejected review:
      * **Appeal Overturned (`overturned`):** Activity transitions to **Verified activity**.
      * **Final Rejection (`final_rejection`):** Bypass personal history storage and badge evaluation; route directly to the final summary view.

### Stage 5: Privacy Opt-In, Gamification & Summary
12. **Personal Activity Opt-In Choice:**
    * **Athlete Opts In (`personal_activity_opt_in = true`):** Save the workout to persistent history (**Save activity history**, `activities.saved_to_history = true`).
    * **Athlete Opts Out (`personal_activity_opt_in = false`):** Do not store long-term personal history (`activities.saved_to_history = false`); proceed directly to badge evaluation.
13. **Evaluate Participation & App Use:**
    * Independently of Personal Activity opt-in, evaluate eligibility across three badge paths:
      * **Activity Participation Badge** (`activity`)
      * **Challenge Participation Badge** (`challenge`)
      * **App-Use Badge** (`app_use`)
      * **No Badge Earned**
14. **Show Route, Pace, Rank, and Badges:** Display the completed route, average pace, leaderboard rank, and newly awarded badges, then terminate the workflow.
