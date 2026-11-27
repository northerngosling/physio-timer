# Physio Timer

A voice-controlled physio exercise timer for Safari on iPhone. You say **"go"** to start each rep and it talks you through the hold, the rest and the 3-2-1 countdown.

Everything is in one file, `index.html`, with no build step. Your routines and settings are saved in the browser's localStorage on your phone.

It loads these libraries from the jsDelivr CDN, with versions pinned:

- **React 18.3.1** (UMD build) with **htm 3.1.1**. htm gives JSX-like templates without compiling Babel in the browser, so it starts fast on a phone.
- **Tailwind CSS 4.3.5**, the browser build, which generates styles at runtime.

Because of this, **the phone needs an internet connection to load the page**. If the CDN can't be reached, the page tells you instead of showing a blank screen.

## Why it has to be hosted on HTTPS

Safari only lets a page use the microphone (speech recognition) when the page is served over **HTTPS**. Opening `index.html` as a local file, from Files or AirDrop, **won't work**. Both options below are free and give you an HTTPS address.

### Option A: Netlify Drop (quickest, no account needed to try)

1. On a computer, go to <https://app.netlify.com/drop>.
2. Drag the **folder** that contains `index.html` onto the page.
3. Netlify gives you an address like `https://random-name-123.netlify.app`. Open it in Safari on your iPhone.
4. Sites dropped without an account are deleted after about an hour. Sign up (free) and claim the site to keep it, or to rename it.

### Option B: GitHub Pages (permanent)

1. Create a free account at <https://github.com> and make a new **public** repository, e.g. `physio-timer`.
2. Click **Add file → Upload files**, upload `index.html` and commit.
3. Go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
4. After a minute or so, your timer is at `https://<your-username>.github.io/physio-timer/`.

To update it later, upload the new `index.html` again (Netlify: drag the folder onto your site's **Deploys** page).

## Using it on iPhone

- Open the address in a **Safari tab**. Don't use a Home Screen shortcut, because voice features are less reliable there.
- Keep **Siri** enabled (Settings → Siri). Safari's speech recognition depends on it.
- Turn off the **silent switch** and turn the volume up. Spoken call-outs are muted on silent.
- Tap **Begin session**, allow the microphone, and say "go" (or "start") when it shows *Listening… say GO*. The big **START** button always works too.
- Keep the page in front. If you switch apps or lock the phone, the session pauses, and you tap **RESUME** to carry on.
- Your routines live in this browser only. Clearing Safari's website data deletes them.
