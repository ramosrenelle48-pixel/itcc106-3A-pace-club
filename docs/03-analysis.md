# 03 - System & Data Analysis: Pace Club (Mobile Sensors)

## 1. Architectural & Database Schema Analysis
The **MotionX Pace Club** relational schema consists of **17 normalized tables** engineered to support multi-club challenge management, batched mobile sensor telemetry, configurable threshold validation, human moderation with appeals, and privacy-first gamification.

### Entity-Relationship Summary

| Domain | Table Name | Primary Key | Key Attributes & Constraints |
| :--- | :--- | :--- | :--- |
| **Users & Auth** | `users` | `user_id` (`uuid`) | `email` (`UNIQUE`), `app_use_count` (`int NOT NULL`), `location_granted` (`bool`), `motion_granted` (`bool`), `personal_activity_opt_in` (`bool NOT NULL`) |
| **Users & Auth** | `app_usage_events` | `usage_event_id` (`uuid`) | `user_id` (`FK`), `event_type` (`text`), `occurred_at` (`timestamptz NOT NULL`) |
| **Clubs** | `clubs` | `club_id` (`uuid`) | `name` (`text`), `created_at` (`timestamptz NOT NULL`) |
| **Clubs** | `club_members` | `(club_id, user_id)` | Composite PK; `role` (`admin` / `athlete` / `moderator`) |
| **Challenges** | `challenges` | `challenge_id` (`uuid`) | `club_id` (`FK`), `created_by` (`FK`), `activity_type` (`run`/`walk`/`hike`/`cycle`), `goal` (`numeric`), `start_date`, `end_date` |
| **Challenges** | `challenge_participants` | `(challenge_id, user_id)` | Composite PK; `joined_at` (`timestamptz NOT NULL`) |
| **Activities** | `activities` | `activity_id` (`uuid`) | `challenge_id` (`FK`), `user_id` (`FK`), `activity_type`, `status`, `started_at`, `submitted_at`, `distance_m`, `avg_pace`, `is_degraded` (`bool`), `is_simulated` (`bool`), `saved_to_history` (`bool`) |
| **Telemetry** | `sensor_readings` | `reading_id` (`bigint`) | `activity_id` (`FK`), `sensor_type` (`text`), `recorded_at` (`timestamptz`), `reading` (`jsonb`), `is_fallback` (`bool`) |
| **Validation** | `threshold_policies` | `policy_id` (`uuid`) | `activity_type` (`text`), `sensor_type` (`text`), `min_value` (`numeric`), `max_value` (`numeric`), `max_gap_sec` (`int`) |
| **Validation** | `validation_checks` | `check_id` (`uuid`) | `activity_id` (`FK`), `policy_id` (`FK`), `check_name` (`text`), `passed` (`bool`), `details` (`text`) |
| **Moderation** | `reviews` | `review_id` (`uuid`) | `activity_id` (`FK`), `moderator_id` (`FK`), `decision` (`cleared` / `upheld`), `reviewed_at` (`timestamptz`), `reason` (`text`) |
| **Moderation** | `appeals` | `appeal_id` (`uuid`) | `review_id` (`FK`, `UNIQUE`), `decided_by` (`FK`), `reason` (`text`), `outcome` (`overturned` / `final_rejection`), `decided_at` (`timestamptz`) |
| **Gamification** | `badges` | `badge_id` (`uuid`) | `name` (`text`), `category` (`activity` / `challenge` / `app_use`), `criteria` (`jsonb`) |
| **Gamification** | `user_badges` | `user_badge_id` (`uuid`) | `user_id` (`FK`), `badge_id` (`FK`), `activity_id` (`FK`), `awarded_at` (`timestamptz NOT NULL`) |
| **Social** | `feed_posts` | `post_id` (`uuid`) | `activity_id` (`FK`), `photo_url` (`text`), `posted_at` (`timestamptz`) |
| **Social** | `post_reactions` | `reaction_id` (`uuid`) | `post_id` (`FK`), `user_id` (`FK`), `type` (`kudos` / `comment`), `body` (`text`), `created_at` (`timestamptz`) |
| **Notifications** | `notifications` | `notification_id` (`uuid`) | `user_id` (`FK`), `activity_id` (`FK`), `message` (`text`), `is_read` (`bool`), `created_at` (`timestamptz`) |

---

## 2. State Machine & Edge-Case Analysis

### State Transition Integrity
Every branch in the state diagram terminates cleanly at an end state (`No recording; sensors off` or `Show route, pace, rank, and badges`), preventing orphaned or stuck activity records:
* **Permission Denied Path:** `Request sensor permission on first use only` -> `No recording; sensors off` -> `End`.
* **Direct Pass Path:** `Validate activity result` (`pass`) -> `Verified activity` -> `Personal Activity opt-in choice` -> `Evaluate participation and app use` -> `Show route, pace, rank, and badges` -> `End`.
* **Flagged & Cleared/Overturned Path:** `Validate activity result` (`flag`) -> `Moderator reviews flagged result` (`flag cleared` OR `rejection upheld` -> `appeal overturned`) -> `Verified activity`.
* **Final Rejection Path:** `Rejected; appeal possible` (`final rejection`) -> `Show route, pace, rank, and badges` -> `End` (skips personal history saving and badge awards).

### Key Technical & Edge-Case Design Decisions
1. **Hardware Variability & Sensor Fallbacks:**
   * Mobile devices vary in available hardware (e.g., missing step counters or barometers). Unavailable sensors are skipped on startup, while mid-workout signal gaps trigger `sensor_readings.is_fallback = true` or `activities.is_degraded = true` so valid partial workouts are preserved rather than lost.
2. **Activity-Specific Sensor Filtering:**
   * Excluding the step counter during `cycle` activities prevents inflated step/cadence anomalies caused by road vibration while cycling.
3. **Configurable Threshold Cutoffs (`threshold_policies`):**
   * Numeric sensor cutoffs (`min_value`, `max_value`, `max_gap_sec`) are decoupled from application code and stored per `(activity_type, sensor_type)` so product rules can evolve without client redeployment.
4. **JSONB Extensibility:**
   * `sensor_readings.reading` (`jsonb`) stores diverse telemetry formats (GPS lat/lng, accelerometer vectors, step deltas) in a single `bigint`-indexed table.
   * `badges.criteria` (`jsonb`) supports flexible rule definitions across `activity`, `challenge`, and `app_use` badge categories.
5. **Privacy & Gamification Decoupling:**
   * `activities.saved_to_history` is governed strictly by `users.personal_activity_opt_in`, whereas `user_badges` evaluates independently—ensuring privacy-conscious athletes still earn challenge and app-use rewards.
