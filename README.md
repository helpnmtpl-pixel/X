# X — Android 16 + Gemini starter

This is an Android Kotlin starter branded as **X**, with a cloud APK build workflow.

## Build the APK from an Android phone (GitHub Actions)
1. Download and extract this ZIP.
2. Create a GitHub repository and upload the **contents** of this folder (including the hidden `.github` folder). On GitHub mobile, use the browser's desktop-site option if needed.
3. Open the repository's **Actions** tab and enable workflows if GitHub asks.
4. Select **Build X Android APK** → **Run workflow**. You can also trigger it by pushing to `main` or `master`.
5. When the run finishes successfully, open that run's **Artifacts** section and download **X-apk**.
6. Extract the downloaded artifact ZIP; it contains `X.apk`. Install it and allow installation from that source when Android asks.

The workflow builds a debug APK for testing. It is not a Play Store release-signed APK. GitHub account/repository setup and a successful Actions run are required; this ZIP itself is source code, not an already-built APK.

## Gemini backend setup
1. Deploy the `backend` folder to a Node.js host that supports HTTPS and Node 18+.
2. Run `npm install`.
3. Set `GEMINI_API_KEY` as a server-side environment secret. Optional: set `GEMINI_MODEL`.
4. Start with `npm start`, test `GET /health`, then enter your HTTPS `/chat` URL in the app.

Never put the Gemini API key in the APK, source code, GitHub repository, or app UI. If the credential previously pasted in chat was real, revoke/rotate it.

## App features
- Typed chat and speech recognition
- Bengali, English, and Hindi language selection
- Text-to-speech responses
- Calls your own HTTPS Gemini backend

## Limitations and safety
This is an integration starter, not a complete autonomous phone assistant. Wake-word/always-on listening and WhatsApp automation are not included. Calls, SMS, notification access, accessibility actions and UPI workflows need separate implementation and explicit user confirmation. Never collect or send UPI PINs, OTPs, passwords, or banking credentials to the assistant.
