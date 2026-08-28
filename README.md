# FarmDirect Android App

Ready for an online Android build service / GitHub Actions.

## Features
- Customer marketplace
- Same-product farmer price comparison
- Best-price badge
- Sort by price, distance, rating
- Farmer dashboard / add product
- Cart and demo checkout
- LocalStorage persistence
- Mobile-first Android UI

## Build online
Upload this folder to a GitHub repository. Open **Actions → Build FarmDirect APK → Run workflow**. The generated APK is available under the workflow's **Artifacts** as `FarmDirect-debug-apk`.

The app is self-contained for demo purposes; it does not require a backend server to run. Production deployment should replace the local data layer with Firebase or an API.
