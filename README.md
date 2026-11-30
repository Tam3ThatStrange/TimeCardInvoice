# Shiftly

## Use as an installable web app

Serve this folder with a local web server, for example:

```powershell
npx serve .
```

Open the displayed URL in a browser and use the **Install app** button or the browser's install menu.

## Build a Windows desktop installer

```powershell
npm install
npm run dist
```

The installer is created in `dist/`.

## Build an Android app

```powershell
npm install
npx cap add android
npm run android:apk
```

The debug APK is created at `android/app/build/outputs/apk/debug/app-debug.apk`.
