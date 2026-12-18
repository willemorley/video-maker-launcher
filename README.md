# Wake Video Maker (phone launcher)

A one-page app for your phone's home screen. It wakes the Codespace that runs the Video Maker, waits for it, then opens the Video Maker.

It is plain static files (`index.html`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`), so any static host can serve them. The PNG icons are rendered from `icon.svg`; Android Chrome needs PNGs at 192 and 512 px to offer a full install, not just a shortcut. The intended host is GitHub Pages on a small **public** repository. The main repository stays private.

## Privacy and safety
- **No secrets in the files:** there is no token, user name or Codespace name in them. You type those on the phone, and they are kept only in that browser's `localStorage`. **Settings** changes them and **Reset** forgets them.
- **It only talks to `https://api.github.com`:** it never fetches the Codespace's own `*.app.github.dev` address. That address sits behind GitHub's sign-in, which scripts can't reach from another site, so the launcher just navigates to it once the Codespace is `Available`.
- **Use a token that can do nothing else:** a fine-grained personal access token with only the account permission **Codespaces: Read and write**, or a classic token with only the `codespace` scope.

## First-time setup (on the phone)
1. Open the Pages address and paste the token.
2. Tap **Find my Codespaces**, then tap the one that runs the Video Maker. The launcher fills in its name and its `https://<name>-8765.app.github.dev` address.
3. Tap **Save**, then use the browser's *Add to Home Screen*.
4. Open the Video Maker once with its `?key=` sign-in link. The app then remembers this phone for a year.

## Using it
- **Wake & Open Video Maker**
  - If the Codespace is already `Available`, it opens straight away.
  - Otherwise it starts the Codespace and checks every 3 seconds, showing *Waking…*, then *Waiting for port 8765…* (a 3-second buffer), then *Opening Video Maker…*.
  - It gives up after 90 seconds with a message. Tap again to keep waiting.
- **Paste story link while waking:** the link goes to the Video Maker as `?url=…`. The app opens **Your own story** with the link filled in. Nothing is spent until you tap *Check & categorise*.
- **Sleep Codespace now:** stops the Codespace after you confirm. Any video still being made there stops too. The timer shows how long it has been awake this session, counted from when this phone first saw it awake.
- **Error messages:** a bad token (401/403), a missing Codespace (404), being offline and a slow boot each get a plain message.

## Idle timeout
GitHub stops an idle Codespace after its idle timeout. This account's is 30 minutes, and you can change it in *github.com → Settings → Codespaces → Default idle timeout*.

Requests from a phone browser to a forwarded port may not count as activity. Opening the app and starting a video straight away is fine, since the longest renders take about 10 minutes. If you often browse topics for a while first, raise the timeout to 60 minutes.

## Tests
`tests/test_launcher_browser.py` drives the page at 390×844 with the GitHub API mocked.
