# Privacy Policy — Darscaner

**Effective Date:** December 28, 2026  
**Contact:** jazzd228@gmail.com

Darscaner is built with privacy first. Document scanning, edge detection, image enhancement, PDF creation, and ML Kit OCR text extraction run directly on your device.

## 1. Information We Process
- **Local Documents & Scans**: Stored privately in your device's internal application storage.
- **Offline OCR Text**: Extracted on-device with Google ML Kit Text Recognition and saved locally in Room Database.
- **Optional Google Sign-In**: When you choose to sign in with Google, Firebase Authentication stores your UID, display name, and email address strictly to authenticate your account.
- **Optional Cloud Sync**: When signed in, lightweight document metadata (title, page count, sync status, and short OCR preview) is stored under your isolated per-user Firestore path, and PDF backups are uploaded strictly to your personal Google Drive `"DocScan Pro"` folder using the least-privilege `DRIVE_FILE` scope.

## 2. Permissions
- `INTERNET` / `ACCESS_NETWORK_STATE`: Optional Google Sign-In, Firestore metadata sync, Google Drive backups, and read-only HTTPS release update checks.
- **Zero Broad Media Permissions**: Darscaner does **not** request `READ_MEDIA_IMAGES`, `READ_EXTERNAL_STORAGE`, or `REQUEST_INSTALL_PACKAGES`. Gallery imports use the zero-permission Android Photo Picker.

## 3. Data Sharing & Advertising
Darscaner contains no third-party advertising SDKs, does not sell personal information, and never shares your documents with advertisers or data brokers.

## 4. Account & Data Deletion
You can delete individual documents at any time or permanently delete your account, local scans, and Firestore metadata directly inside the app: **Settings → Legal & Privacy → Delete Account & Data**, or by emailing `jazzd228@gmail.com`.

Files you explicitly exported to your device Downloads folder or uploaded to your personal Google Drive remain under your control in those locations until you remove them there.

## 5. Updates Policy
Google Play builds update exclusively through Google Play In-App Updates. Public release notes hosted in `darscaner-release` are read over HTTPS for informational purposes only; Darscaner never sideloads APKs inside the app.
