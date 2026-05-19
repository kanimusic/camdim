# Phone Install Guide

## Best Free Method: GitHub Pages

This prototype can run as a small web app. You do not need the Google Play Store for the first test.

### 1. Create a free GitHub account

Go to https://github.com and create a free account.

### 2. Create a public repository

Recommended repository name:

```text
cameredim
```

GitHub Pages is available for public repositories on GitHub Free.

### 3. Upload these files

Upload the whole project folder contents:

```text
index.html
prototype.html
manifest.webmanifest
service-worker.js
icons/icon-192.png
icons/icon-512.png
CAMERA_MEASURE_APP_PLAN.md
PHONE_INSTALL_GUIDE.md
```

The important app files are:

```text
index.html
prototype.html
manifest.webmanifest
service-worker.js
icons/
```

### 4. Turn on GitHub Pages

In the repository:

1. Open Settings.
2. Open Pages.
3. Under Build and deployment, choose Deploy from a branch.
4. Select the main branch and root folder.
5. Save.

After a few minutes, GitHub will show a public link similar to:

```text
https://yourname.github.io/cameredim/
```

### 5. Open on Android phone

1. Open the GitHub Pages link in Chrome on your phone.
2. Tap the menu button.
3. Tap Install app or Add to Home screen.
4. Open it from the phone home screen.

The app will still be a web app, not a Play Store APK. For field testing, this is the fastest free method.

## Important Notes

- `http://127.0.0.1:5500/prototype.html` works only on this PC.
- Your phone needs a public HTTPS link, such as GitHub Pages, Netlify, or Vercel.
- Existing photo upload works inside the browser.
- Real camera capture from the web version can be added later.
- A real Android APK can be built later with Kotlin/CameraX/ARCore after this prototype workflow is approved.

