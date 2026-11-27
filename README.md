# Physio Timer

A voice-controlled physio exercise timer for iPhone, built to run as a full-screen Home Screen web app. You say **"go"** to start each rep and it talks you through the hold, the rest and the 3-2-1 countdown.

Live at **<https://northerngosling.github.io/physio-timer/>**.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: React UI, timer, speech and mic handling. There's no build step. |
| `sw.js` | Service worker. Caches the app and its libraries so it opens offline. |
| `manifest.webmanifest` | Home Screen app name, icon and full-screen display mode. |
| `icons/` | App icons (PNG). `icon-source.svg` is the editable original. |

The app loads these libraries from the jsDelivr CDN, with versions pinned:

- **React 18.3.1** (UMD build) with **htm 3.1.1**. htm gives JSX-like templates without compiling Babel in the browser.
- **Tailwind CSS 4.3.5**, the browser build, which generates styles at runtime.

The first visit needs an internet connection. After that, the service worker keeps a copy, so the app opens without signal.

## Updating the live app

The folder is a git repo linked to GitHub, and GitHub Pages serves the `main` branch. To publish a change:

```bash
git add -A
git commit -m "Describe the change"
git push
```

GitHub Pages updates within a minute or two. The service worker always tries the network first for app files, so the next launch picks up the new version. If the Home Screen app was already open in the background, a **"A new version is available — Update"** banner appears when you return to it. There's also a **Reload app** link at the bottom of the home screen.

## Installing on iPhone

1. Open the address above in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. Launch it from the **Physio** icon. It runs full screen, with no Safari bars.

Routines are stored on the phone, and **Safari and the Home Screen app keep separate storage**. Routines you created in a Safari tab won't appear in the Home Screen app, so recreate them there. Home Screen app data is also kept longer: Safari can clear a website's data after a few weeks without visits.

## Tips

- Keep **Siri** enabled (Settings → Siri). iPhone speech recognition depends on it.
- Turn off the **silent switch** and turn the volume up. Spoken call-outs are muted on silent.
- Tap **Begin session**, allow the microphone, and say "go" (or "start") when it shows *Listening… say GO*. The big **START** button always works too.
- **Voice commands** during a session: say **"pause"**, **"skip"** (or "next") and **"stop"**. While paused, say **"resume"** (or "continue"/"go"). To make sure a stray word can't end your session, **"stop" pauses first and asks for confirmation**: say "stop" again within 10 seconds to end, or "resume" to carry on. The mic switches off while the app is talking, so it can't hear itself. You can turn this off with **Voice commands** in settings, which keeps the mic off during holds and rests.
- iPhone asks for microphone permission when you tap **Begin session**. **Keep mic open during sessions** (on by default) holds the mic open for the whole session. Without it, iOS stops passing sound to speech recognition once the app has spoken. If call-outs sound quieter with it on, try turning it off. **Show mic diagnostics** adds a small status line for troubleshooting.
- Call-outs mix the time with an **encouragement phrase**. There are 100 built in, shared by all exercises and shuffled so none repeats until every one has been used. To edit, add, delete, preview or restore them, go to **Voice & session settings → Encouragement phrases**.
- Keep the app in front. If you switch apps or lock the phone, the session pauses, and you tap **RESUME** to carry on.
- Keeping the screen on during a session needs iOS 18.4+ in a Home Screen app (iOS 16.4+ in Safari). On older versions, set Auto-Lock to "Never" while exercising.

## Hosting elsewhere

The app needs **HTTPS** for the microphone and the service worker, so opening `index.html` as a local file won't work. Any static HTTPS host works. For example, with [Netlify Drop](https://app.netlify.com/drop) you drag the whole folder onto the page.
