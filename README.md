# Jarvis Assistant

Jarvis Assistant is a voice assistant for Windows PCs. Say **"Hey Jarvis"**, then give a command. It opens apps and games, searches the web, opens Twitch streams, plays music, sends Discord messages, and answers questions with AI.

## Download

Get the newest installer from the **Releases** page (right side of this page):
**https://github.com/Jamescodfish/jarvis-assistant/releases/latest**

1. Download `JarvisAssistantSetup-<version>.exe`.
2. Run it. It installs for your user only and needs no admin rights.
3. Open **Jarvis Assistant** from the Desktop or the Start Menu.
4. Say **"Hey Jarvis"**, then for example:
   - "Open Chrome"
   - "Play Grand Theft Auto V"
   - "Search for beard oil"
   - "Open Brendan Bagwell's stream on Twitch"
   - "Play Counting Worms"
   - "Send Sam a Discord DM"
   - "Stop"

## Settings

Right-click the Jarvis icon in the system tray, next to the clock:

- **Type a command...**: type a command or question instead of speaking. Jarvis says the answer aloud.
- **Music player...**: the music window. It shows the song that is playing, seek, play / pause / stop, next / previous, Repeat, volume, and where to play from (YouTube, Spotify, SoundCloud, Apple Music, Amazon Music, Tidal, iHeartRadio, Pandora).
- **Settings...**: the microphone Jarvis listens to (with a live test bar), the orb on or off, your own pictures instead of the orb (one static picture and one for listening), the orb size, the pause before Jarvis answers, hold-to-talk keys (default Ctrl + Alt + Space), follow-up listening, the spoken "Yes, sir?" after the wake word, spoken replies, AI answers, your own **Google Gemini API key**, and **Look & feel**.
- **Look & feel** (in Settings): change the colours (window background, cards, text, accent), the text size (80% to 150%) and your own background picture. The Settings window, the music player and the Type a command box all use the same look. **Reset colours** puts the default colours back.
- **Quit Jarvis**.

The **Recently heard** card at the bottom of Settings shows the last 20 things Jarvis heard and what Jarvis said back to each.

No key is needed for basic commands. For AI answers, make a free key at
https://aistudio.google.com/app/apikey and paste it in Settings.

## How to use

See **How-to-use-Jarvis.html** on the Releases page, or the copy in the install folder (`%LOCALAPPDATA%\Jarvis`).

## Updates

Jarvis checks for a new version when it starts, and once a day. When a newer version is on the Releases page, it asks **"Update now?"**.
Your settings and AI key stay the same.

## Stream Deck (optional)

You do not need a Stream Deck. If Stream Deck is installed on the PC, the installer also adds the Jarvis plugin. Restart Stream Deck, then add the **Jarvis** key.

## Where things are

| Item | Location |
| --- | --- |
| Program files | `%LOCALAPPDATA%\Jarvis` |
| Settings and AI key | `%APPDATA%\StremioDeck\config.json` |
| Log | `%APPDATA%\StremioDeck\jarvis-app.log` |
