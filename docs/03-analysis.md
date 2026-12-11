# 03 - Analysis

## System architecture

```
Athlete's phone (Expo mobile app)
  GPS, accelerometer, magnetometer, gyroscope, barometer, step counter
  Records the run and sends the data
        |
        v
Supabase (backend)
  Auth: login and roles (athlete, club admin, moderator)
  Database: activities, challenges, flags, appeals, badges
  Storage: activity photos
  Realtime: live leaderboard
  Edge Functions: validation checks and AI explanation
        ^
        |
Web app (Next.js)
  Club admin, moderator queue, history, analytics

Docker and GitHub Actions
  Package the app and run tests on every push
```

- **Mobile app:** records activities with the phone sensors. Recording is mobile-only.
- **Web app:** challenges, moderation, history, and analytics.
- **Backend:** Supabase holds the data, runs validation, and calls the AI.
- **Delivery:** Docker packages the app and GitHub Actions tests it.
