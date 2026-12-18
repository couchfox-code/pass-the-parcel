# pass-the-parcel
A basic web app that plays songs for a random amount of time to support a "Pass the Parcel" game.

A one-page web app for a Christmas game of pass the parcel. It plays music, stops at a random
moment (6–24 s by default), and waits for a tap before it plays the next track. The playlist wraps
around, so the game can go on as long as you like.

Files: `index.html` (the whole app), `manifest.webmanifest`, `icon.svg` and `icon-512.png` (for "Add to Home screen").

## 1. Put it on GitHub Pages

1. Go to **Settings → Pages**, set *Source* to **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
2. After a minute the app is at `https://<your-github-username>.github.io/pass-the-parcel/`.

## 2. Install on the phone

Open that address in Chrome on the phone, then use **⋮ → Add to Home screen**.

## 3a. MP3 mode (no setup)

Copy some songs onto the phone (any folder). In the app, tap **Choose files…** or **Choose folder…**, then **Let's play!**
Each song is loaded before its turn, so the music starts the moment you tap.
Browsers can't remember the files you picked, so you'll need to pick them again each time you open the app.

## 3b. Spotify mode (Premium)

One-time setup:

1. Go to <https://developer.spotify.com/dashboard>, log in, and click **Create app**.
   - Name/description: anything (e.g. "Pass the parcel").
   - **Redirect URI:** `https://<your-github-username>.github.io/pass-the-parcel/`. Copy it exactly as the app's Spotify
     tab shows it, including the trailing `/`.
   - Under "Which API/SDKs", tick **Web API**. Accept the terms and Save.
2. Open the app's **Settings** and copy the **Client ID**. (You don't need the Client secret.)
3. If Spotify later says the user isn't registered, go to **User Management** and add your own Spotify account's email.

On the phone:

1. Open the **Spotify app**, play any song for a second, then pause it. This "wakes up" the phone as a Spotify device.
2. In Pass the Parcel, open the **Spotify** tab, paste the Client ID, then tap **Connect Spotify** and approve.
3. Choose your playlist and the device (this phone), then tap **Let's play!**

Notes:
- Use a playlist **you created**. Spotify no longer lets hobby apps read its own editorial playlists.
- Spotify takes about half a second to a second to start each song. The secret stop timer only starts once
  Spotify confirms the song is playing, so no turn is cut short.
- If Android puts Spotify to sleep during a long unwrap, you'll see "can't find the playback device".
  Open Spotify, then tap Resume again. In Android settings, setting Spotify's battery use to *Unrestricted* helps.

## Playing

- **START / RESUME**: plays the next track. The music stops by itself at a random moment, and the screen turns green.
- **Skip track**: while music plays, jumps to the next song (the secret timer keeps running).
  While stopped, it skips the song that would have played next.
- **Setup**: changes the timing (min/max seconds), shuffle, and "start each song part-way in", which skips quiet intros.
- The screen stays awake while the game is open.
