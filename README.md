<div align="center">

# Aboud Khalaf

### Mobile Software Engineer · Flutter & Native Android

I build offline-first, real-time mobile products, from the Compose or Flutter UI<br/>
down to the Postgres schema behind it.

Damascus, Syria · Open to mobile engineering roles and collaboration

[![Portfolio](https://img.shields.io/badge/Portfolio-2F81F7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://aboud-khalaf.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/aboud-khalaf-526675388)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@aboud-khalaf)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aboud.khalaf.eng@gmail.com)

</div>

## Highlights

- **Moatmat, a multi-app EdTech platform:** redesigned the database and migrated it with zero data loss, then built event-driven notifications, live parental monitoring and offline content sync.
- **Wamd, a news app on Google Play:** built in Flutter, with breaking-news push alerts and 1K+ downloads.
- **Tracker, an open-source Android app:** Kotlin and Compose, 90+ test files, static analysis in CI and signed APK releases.

## Featured open source: Tracker

**An offline-first Android app for workouts, body stats and progress photos.** No account and no internet permission: all data stays on the device.

| Area | How it is built |
| :-- | :-- |
| **Architecture** | MVVM with unidirectional data flow: Compose → ViewModels (`StateFlow`) → repositories → Room |
| **Resilience** | Every set is saved as it is logged, so a workout survives process death and reboots without a foreground service |
| **Quality** | JUnit, Robolectric and Compose UI tests, device tests for database migrations, lint and detekt in CI |
| **Performance** | Baseline Profile and startup benchmarks |
| **Platform** | Health Connect, CameraX, Glance widget, PDF and Excel export, English and Arabic |

[**Source code**](https://github.com/Aboud-KHalaf/Android-Tracker) · [**Website**](https://aboud-khalaf.github.io/Android-Tracker/) · [**Download APK**](https://github.com/Aboud-KHalaf/Android-Tracker/releases/latest)

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://aboud-khalaf.github.io/projects/moatmat/"><img src="https://aboud-khalaf.github.io/assets/projects/moatmat.webp" width="100%" alt="Moatmat app screens" /></a>
      <h3>Moatmat</h3>
      <sub><b>Mobile Architect · Professional</b></sub>
      <p>Learning platform for students, parents, teachers and admins, with exams graded by computer vision.</p>
      <p><code>Flutter</code> <code>Supabase</code> <code>Edge Functions</code> <code>FCM</code> <code>OpenCV</code></p>
      <a href="https://aboud-khalaf.github.io/projects/moatmat/"><b>Case study</b></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://aboud-khalaf.github.io/projects/tatbeeqi/"><img src="https://aboud-khalaf.github.io/assets/projects/tatbeeqi.webp" width="100%" alt="Tatbeeqi app screens" /></a>
      <h3>Tatbeeqi</h3>
      <sub><b>Software Engineer · Personal</b></sub>
      <p>University app where students teach each other through micro-lessons, with a Gemini assistant and row-level security.</p>
      <p><code>Flutter</code> <code>BLoC</code> <code>PostgreSQL</code> <code>Gemini</code> <code>SQLite</code></p>
      <a href="https://aboud-khalaf.github.io/projects/tatbeeqi/"><b>Case study</b></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://aboud-khalaf.github.io/projects/wamd/"><img src="https://aboud-khalaf.github.io/assets/projects/wamd.webp" width="100%" alt="Wamd app screens" /></a>
      <h3>Wamd</h3>
      <sub><b>Flutter Developer · Professional</b></sub>
      <p>News app with nested categories, bookmarks, personalization and real-time breaking-news alerts.</p>
      <p><code>Flutter</code> <code>REST APIs</code> <code>FCM</code></p>
      <a href="https://play.google.com/store/apps/details?id=com.wamdsy.app"><b>Google Play</b></a> · <a href="https://aboud-khalaf.github.io/projects/wamd/"><b>Case study</b></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://aboud-khalaf.github.io/projects/prognosis/"><img src="https://aboud-khalaf.github.io/assets/projects/prognosis.webp" width="100%" alt="Prognosis app screens" /></a>
      <h3>Prognosis</h3>
      <sub><b>Mobile Architect · Professional</b></sub>
      <p>The Moatmat platform adapted for medical faculties, with a reworked UI and workflows for lecturers and students.</p>
      <p><code>Flutter</code> <code>Supabase</code> <code>Firebase</code> <code>FCM</code></p>
      <a href="https://aboud-khalaf.github.io/projects/prognosis/"><b>Case study</b></a>
    </td>
  </tr>
</table>

**More on GitHub:** [Mine Detection System](https://github.com/Aboud-KHalaf/Mine-Detection-System---Syria), for reporting explosive remnants of war in Syria · [Ketabk](https://github.com/Aboud-KHalaf/Ketabk), a book discovery app · [ETC Store](https://github.com/Aboud-KHalaf/ETC-Store), e-commerce on Firebase

## Tech stack

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=kotlin,dart,flutter,androidstudio,supabase,firebase,postgres,sqlite,gradle,git,figma,cpp&theme=dark" />
    <img src="https://skillicons.dev/icons?i=kotlin,dart,flutter,androidstudio,supabase,firebase,postgres,sqlite,gradle,git,figma,cpp&theme=light" alt="Kotlin, Dart, Flutter, Android Studio, Supabase, Firebase, PostgreSQL, SQLite, Gradle, Git, Figma, C++" />
  </picture>
</div>

| Area | Tools and practices |
| :-- | :-- |
| **Native Android** | Kotlin, Jetpack Compose, Material 3, Coroutines and Flow, Room, Hilt, Retrofit |
| **Flutter** | Dart, Bloc / Cubit, Dio, GetIt, Hive |
| **Backend and data** | Supabase (Edge Functions, Realtime, RLS), Firebase, PostgreSQL, SQLite, REST APIs |
| **Architecture** | Clean Architecture, MVVM, unidirectional data flow, modularization, offline-first |
| **Testing and CI** | JUnit, MockK, Robolectric, Compose UI tests, flutter_test, detekt, GitHub Actions |

## Writing

- [Building Scalable Notifications, Part 1: database design](https://medium.com/@aboud-khalaf/building-scalable-notifications-a-journey-to-the-perfect-database-design-part-1-a7818edad0ba) and [Part 2: bringing the database to life](https://medium.com/@aboud-khalaf/building-scalable-notifications-bringing-the-database-to-life-part-2-60a6503c254a)
- [The Midnight Migration: safer production pushes with Supabase Branching](https://medium.com/@aboud-khalaf/the-midnight-migration-how-i-stopped-fearing-the-push-to-prod-with-supabase-branching-5c3bf03f006d)
- [Dart Performance: StringBuffer vs string concatenation](https://medium.com/@aboud-khalaf/dart-performance-why-stringbuffer-is-100x-faster-than-string-concatenation-99064c9c573e)

## Problem solving

I practice algorithms and data structures on [LeetCode](https://leetcode.com/u/_ABOUD/), [Codeforces](https://codeforces.com/profile/_ABOUD) and [HackerRank](https://www.hackerrank.com/profile/aboudkalaf10).

---

<div align="center">

**Have a mobile product in mind, or a role on your team?** [Send me an email](mailto:aboud.khalaf.eng@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/aboud-khalaf-526675388).

</div>
