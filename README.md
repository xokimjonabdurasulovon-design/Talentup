# TALENTUP Android project

Expo + React Native + TypeScript starter for the TALENTUP mobile app.

## Build an installable Android APK
1. Sign in or create an Expo account: https://expo.dev/signup
2. Open this project in a terminal (GitHub Codespaces can be used from a phone browser).
3. Run:
   ```bash
   npm install
   npm install --global eas-cli
   eas login
   eas build:configure
   eas build --platform android --profile preview
   ```
4. Expo EAS builds the APK in the cloud and provides a download link. Open that link on your Android phone to install.

## Test in Expo Go
```bash
npm install
npx expo start --tunnel
```

## Current limitations
This is a frontend prototype. It has no real user accounts, cloud database, image upload, moderation, or shared live leaderboard. Profile/projects are held in app memory and may reset after closing the app. Do not enter passwords, phone numbers, or home addresses.
