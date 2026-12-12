# BilimClass School Hub

Android project scaffold: Kotlin, Jetpack Compose, Jetpack Glance widget, WorkManager.
Package: `kz.schoolhub.bilimclass`

## Included
- Glassmorphism-style Compose dashboard
- Homework, timetable, grades and calendar tabs
- Home-screen Glance widget
- Periodic WorkManager refresh scaffold
- Notification permission handling (Android 13+)
- Demo data so the app is usable before a verified BilimClass connection exists
- Integration boundary in `BilimClassDataSource.kt`

## Important integration note
BilimClass has no public third-party API contract verified in this project. Community API notes are unofficial and may describe reverse-engineered endpoints. The app therefore does **not** collect BilimClass credentials, scrape sessions, or silently call undocumented endpoints. The data-source interface is ready for an officially authorized integration or a verified supported sign-in flow.

Do not paste passwords, access tokens, cookies, or IIN into source code or chat. Before enabling live sync, confirm the permitted integration method with BilimClass support/school administration.

## Build an APK
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder in Android Studio.
3. Allow Gradle sync to finish.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

For a release APK: **Build > Generate Signed Bundle / APK > APK**, create and keep your signing key private.

## Add the widget
After installing the app, long-press an empty area on the Android home screen, open **Widgets**, find **BilimClass School Hub**, and drag the widget onto the screen.

## Refresh
WorkManager periodic jobs have a minimum interval of 15 minutes, and Android may delay execution due to battery optimization. The widget also refreshes when the app is opened. Android widgets cannot guarantee instant real-time updates.

## Next integration milestone
Implement `BilimClassDataSource` only after an authorized API or supported integration contract is available. Map the official response to `Homework`, `Lesson`, and `Grade`, then persist the result and call `SchoolHubWidget().updateAll(context)`.


## Easiest phone-only APK build (GitHub Actions)
1. Create a GitHub account if you do not already have one.
2. In GitHub, create a new repository.
3. Upload the contents of this project ZIP (the files inside the folder, not the ZIP itself).
4. Open the repository's **Actions** tab and select **Build Android APK**.
5. Tap **Run workflow** and wait for the build to finish.
6. Open the completed workflow run, find **Artifacts**, and download `BilimClass-School-Hub-debug-apk`.
7. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.

The included workflow builds a debug APK. It is suitable for testing and manual installation, not Play Store publication.
