# 02 - Business Requirements: Pace Club (Mobile Sensors)

## 1. Document Purpose & Scope
This document defines the complete business, functional, data, and governance requirements for **MotionX Pace Club**, a mobile fitness tracking and social challenge application. It translates the State Diagram, Swimlane workflow rules, and Entity-Relationship Diagram (ERD) into actionable specifications for engineering, design, and quality assurance.

---

## 2. User Roles & Permissions
* **Admin:** Manages club creation, assigns club member roles (`admin`, `athlete`, `moderator`), and configures system-wide sensor `threshold_policies`.
* **Moderator:** Reviews flagged activity submissions, clears valid workouts, upholds policy violations, and adjudicates athlete appeals.
* **Athlete:** Joins clubs and challenges, manages mobile sensor permissions, records and submits physical activities (`run`, `walk`, `hike`, `cycle`), controls personal activity history opt-in, earns badges, and interacts with the club social feed.

---

## 3. Core Functional Requirements

### FR-1: Club & Challenge Lifecycle
* **Club & Roster Management:** Clubs (`clubs`) host challenges and maintain a member roster (`club_members`) with explicit roles (`admin`, `athlete`, `moderator`).
* **Challenge Creation:** Creators configure challenges (`challenges`) defining the host `club_id`, `created_by`, `name`, target `activity_type` (`run`, `walk`, `hike`, `cycle`), numeric `goal`, `start_date`, and `end_date`.
* **Challenge Enrollment:** Athletes browse active challenges, accept a challenge (`athlete accepts challenge`), and are recorded in `challenge_participants` with a `joined_at` timestamp.

### FR-2: Sensor Permissions & App-Use Routing
* **First App Use Only (`app_use_count == 0`):**
  * When an athlete initiates their first activity, the system checks permission status and app-use count, then prompts for mobile location and/or motion sensor permissions (`location_granted`, `motion_granted`).
  * **Access Granted:** Transitions to sensor selection (`Select sensors; direct access from second use`) and increments `app_use_count`.
  * **Access Not Granted (Denied):** Transitions to `No recording; sensors off`. No sensor telemetry is recorded, and the session terminates cleanly.
* **Second & Subsequent Uses (`app_use_count >= 1`):**
  * The system **never** re-prompts for sensor permissions. It bypasses the permission dialog and routes directly to available sensor access.

### FR-3: Activity-Specific Sensor Selection & Recording
* **Activity-to-Sensor Mapping:**
  * **Run, Walk, Hike:** Activates all available location and motion sensors (GPS, accelerometer, step counter).
  * **Cycle:** Automatically excludes the step counter sensor to prevent inaccurate cadence/distance readings; uses GPS/location and motion sensors only.
  * **Unavailable Hardware:** Any missing or unavailable device sensor is gracefully skipped without interrupting workout setup.
* **Batch Recording & Real-Time Threshold Monitoring:**
  * During an active session (`Record selected sensors`), the client periodically logs batches of `sensor_readings` (`sensor_type`, `recorded_at`, `reading`, `is_fallback`).
  * Each sensor batch is evaluated against `threshold_policies` (`min_value`, `max_value`, `max_gap_sec`):
    * **Within Policy:** Normal recording continues uninterrupted.
    * **Gap or Out-of-Range Detected:** The system attempts to switch to a secondary/fallback sensor source (`Fallback to available sensor source`, `is_fallback = true`).
      * *Alternate Source Works:** Recording resumes using the substitute sensor source.
      * *No Reliable Substitute:** The workout is flagged as degraded (`is_degraded = true`) and continues recording partial supported metrics (`Continue with partial supported data`) until the athlete selects **Stop and submit activity**.

### FR-4: Automated Validation, Moderation & Appeals
* **Automated Activity Validation:** Upon submission (`Stop and submit activity`), the system executes `validation_checks` (`policy_id`, `check_name`, `passed`, `details`) against `threshold_policies`:
  * **Pass:** Activity status updates directly to `Verified activity`.
  * **Flag:** Activity is routed to the moderation queue (`reviews`).
* **Moderator Review (`reviews`):**
  * A moderator evaluates the flagged result and records a `decision` (`cleared` or `upheld`), `reason`, `moderator_id`, and `reviewed_at` timestamp.
  * **Flag Cleared (`cleared`):** Activity transitions to `Verified activity`.
  * **Rejection Upheld (`upheld`):** Activity transitions to `Rejected; appeal possible`.
* **Athlete Appeal (`appeals`):**
  * For upheld rejections, the athlete may submit a formal appeal (`reason`) tied to the `review_id`.
  * **Appeal Overturned (`overturned`):** Activity transitions to `Verified activity`.
  * **Final Rejection (`final_rejection`):** Activity remains permanently rejected, bypasses history persistence and badge rewards, and routes directly to the final summary screen.

### FR-5: Personal Activity History Opt-In
* **Consent-Driven Storage:** Once an activity reaches `Verified activity`, the system evaluates the athlete's `personal_activity_opt_in` setting:
  * **Athlete Opts In (`true`):** Saves the workout to the athlete's persistent history (`Save activity history`, `activities.saved_to_history = true`).
  * **Athlete Opts Out (`false`):** Does not store long-term personal history (`activities.saved_to_history = false`) and proceeds directly to badge evaluation.

### FR-6: Badge Evaluation & Post-Activity Summary
* **Opt-In Independent Badge Engine:** Regardless of Personal Activity opt-in status, the system evaluates `badges` eligibility criteria and awards qualifying `user_badges` across three categories:
  1. **Activity Participation Badge (`activity`):** Awarded for completing qualifying individual activities.
  2. **Challenge Participation Badge (`challenge`):** Awarded for meeting challenge participation or goal milestones.
  3. **App-Use Badge (`app_use`):** Awarded for reaching eligible `app_usage_events` / `app_use_count` milestones.
* **Post-Activity Summary (`Show route, pace, rank, and badges`):** Displays the completed GPS route, total `distance_m`, `avg_pace`, challenge leaderboard rank, and any newly earned badges.

### FR-7: Social Feed & Notifications
* **Club Feed:** Verified activities can be shared as `feed_posts` (with optional `photo_url`), enabling club members to engage via `post_reactions` (`kudos` or `comment`).
* **Automated Notifications:** The system generates `notifications` (`user_id`, `activity_id`, `message`, `is_read`) for validation outcomes, moderation/appeal resolutions, badge awards, and social interactions.

---

## 4. Business Rules & Constraints

| Rule ID | Rule Name | Specification |
| :--- | :--- | :--- |
| **BR-01** | Single Permission Prompt | Location/motion sensor permission prompts are displayed **only** on the first app use. Second and subsequent uses go directly to sensor access without prompting. |
| **BR-02** | Cycling Step Exclusion | When `activity_type = 'cycle'`, the step counter sensor must be skipped. |
| **BR-03** | Graceful Sensor Degradation | Sensor dropouts or unavailable hardware must never abort an active workout; the system must fall back to an alternate sensor or continue with partial supported data (`is_degraded = true`). |
| **BR-04** | Configurable Threshold Cutoffs | Numeric sensor thresholds (`min_value`, `max_value`, `max_gap_sec`) remain configurable via `threshold_policies` rather than hardcoded constants. |
| **BR-05** | Independent Badge Eligibility | Earning badges (`user_badges`) does **not** require opting into Personal Activity history storage (`personal_activity_opt_in`). |
| **BR-06** | Single Appeal Limit | Each rejected review (`reviews.review_id`) allows at most one formal appeal (`appeals.review_id` enforces a `UNIQUE` constraint). |

---

## 5. Data Model Overview (ERD Alignment)
All business workflows map directly to the **17 relational tables** defined in the Pace Club ERD:
* **Identity & Access:** `users`, `clubs`, `club_members`, `app_usage_events`
* **Challenges & Telemetry:** `challenges`, `challenge_participants`, `activities`, `sensor_readings`
* **Validation & Governance:** `threshold_policies`, `validation_checks`, `reviews`, `appeals`
* **Gamification & Social:** `badges`, `user_badges`, `feed_posts`, `post_reactions`, `notifications`

---

## 6. Non-Functional Requirements
* **Offline Resilience & Local Batching:** Mobile clients must buffer `sensor_readings` locally during workouts and sync in batches so intermittent network loss does not discard telemetry.
* **Auditability & Traceability:** All automated checks (`validation_checks`), moderator reviews (`reviews`), and appeal decisions (`appeals`) must persist immutable actor IDs and UTC timestamps (`timestamptz`).
* **Privacy by Design:** Long-term personal workout history must only be stored when explicitly authorized by the user's `personal_activity_opt_in` preference.
