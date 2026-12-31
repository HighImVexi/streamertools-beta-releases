# High Potential Streamertools - Beta

> English version below: [English](#english)

Eine App für Streamer, die alles an einem Ort bündelt: Alerts, Songrequests, Channelpoint Rewards, Discord und noch einiges mehr.

[Website](https://vexi.world/streamertools) | [Twitch](https://twitch.tv/highimvexi) | [Discord](https://discord.gg/mJzNJgdbc2)

[![VirusTotal Scan v1.1.0: 0 von 64 Treffern](https://img.shields.io/badge/VirusTotal_Scan_v1.1.0-0_%2F_64-2ea44f?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/d0a977dc86d9221b594ebd08ca06dc77900bdd7ea53abf43f161e68b50805e75)

## Funktionen

**Twitch**
- Alerts für Follows, Subs, Bits, Raids, Hype Trains, Watch Streaks, Mod Anniversary und mehr
- Alle Kanalpunkte-Belohnungen an einem Ort verwalten. Mit Reward Flows schalten sie sich je nach OBS-Szene oder Spielkategorie an oder aus
- Kanalpunkte-Module: Vote Kick, Lootchests, Collectibles und Daily Check-in, mit dem deine Viewer Streaks sammeln und Level aufsteigen
- Clip Queue: Deine Viewer reichen Clips von Twitch, YouTube, TikTok und Instagram ein, ihr schaut sie gemeinsam im Stream
- Stream Schedule: Deinen Twitch-Streamplan direkt in der App bearbeiten und als Post oder Events in deinen Discord bringen
- Ad Manager: Twitch-Werbung per Klick starten und sehen, wie lange keine Pre-Roll-Werbung läuft, mit Overlay und Countdown für deine Viewer
- Umfragen und Vorhersagen erstellen und steuern, im Dashboard oder direkt in OBS
- Chat Commands, Timer, Giveaways und Play with Viewers
- Subathon-Timer mit Goals und Animationen, wenn Zeit dazukommt
- Dashboard mit frei anordenbaren Kacheln und eigenem Activity Feed für alle Events

**OBS**
- Alle Overlays als Browserquelle, per 1-Klick in OBS angelegt
- Eigene Docks für OBS
- Mein Chat Overlay mit 3rd-Party-Emotes, 7TV-Namepaints und Themes für jede Jahreszeit, direkt in der App konfigurierbar, mit allen Funktionen wie in der [Webversion](https://vexi.world/chat-overlay-builder/)

**Musik**
- Songrequests über Spotify oder YouTube Music, per Command oder Kanalpunkte
- Bei YouTube Music reihen sich Requests direkt in deine laufende Playlist ein
- Player-Overlay in mehreren Designs, oder du baust dir mit eigenem HTML, CSS und JS dein eigenes

**Discord**
- Twitch-Chat im Discord-Kanal: Deine Viewer können direkt aus Discord am Stream teilhaben, Sync in beide Richtungen möglich
- Discord-Announcement, wenn der Stream live geht und neue Clips erstellt werden. Nach dem Stream zeigt der Post auf Wunsch den nächsten Stream, der geplant ist
- Stream Alerts, wenn neue Mitglieder deinem Discord-Server beitreten
- Giveaways im Discord: Wer auf die Giveaway-Nachricht reagiert, bekommt ein Extra-Ticket

**Virtual Deck**
- Buttons mit Triggern wie Chat-Befehl, Kanalpunkte, Twitch-Events (Subs etc.) oder einfach per Hotkey
- Aktionsketten aus OBS-Szenen, Filtern, Chat-Nachrichten, Clips und Sounds
- Ein extra Soundboard, falls du nur Sounds hinzufügen möchtest
- Plugin für das Elgato Stream Deck

**Und mehr**
- Spiele: World of Warcraft mit Raider.io- und PvP-Werten, Dead by Daylight mit Streaks, Match History und Randomizer
- Bingo-Overlay für Reaction-Streams und Game Nights
- Die App gibt es auf Deutsch und Englisch, in drei Designs
- Dir fehlt eine Funktion? Wünsche gern auf meinem [Discord](https://discord.gg/mJzNJgdbc2)

## Installation

1. **Herunterladen.** Auf der [Download-Seite](https://github.com/HighImVexi/streamertools-beta-releases/releases/latest) unter "Assets" die Datei `High-Potential-Streamertools-…-Setup.exe` laden.
2. **Setup starten.** Windows meldet "Der Computer wurde durch Windows geschützt", weil die Setup-Datei nicht signiert ist. Klick auf "Weitere Informationen" und dann auf "Trotzdem ausführen".
3. **Installieren.** Lizenz annehmen, wählen, ob nur für dich oder für alle Benutzer, Ordner bestätigen. Danach startet die App.
4. **Twitch verbinden.** Oben auf "Services", bei Twitch auf "Login" und im Browser auf "Authorize". Optional verbindest du über "Bot Login" einen zweiten Account als Chatbot.
5. **OBS verbinden.** In OBS unter Tools, WebSocket Server Settings den Server einschalten, Port 4455 lassen und über "Show Connect Info" das Passwort kopieren. In der App unter Services bei OBS Studio einfügen und auf "Connect to OBS" klicken.
6. **Erstes Overlay.** Auf der Seite eines Moduls bei der Browserquelle auf "Add to OBS" klicken, die App legt Szene und Quelle selbst an. Alle Overlay-Adressen findest du auch unter "Overlay Server".
7. **Weitere Dienste.** Spotify, YouTube Music, Discord, StreamElements und Fourthwall verbindest du ebenfalls unter Services, jeweils mit einer kurzen Anleitung direkt in der App.

Updates bietet die App beim Start an und lädt nichts ohne dein OK.

## Gut zu wissen

- **Kostenlos.** Kein Abo und keine Funktion hinter einer Bezahlschranke. Ich habe die App nicht entwickelt, um damit Geld zu verdienen, sondern in erster Linie aus Spaß am Projekt. Wenn du die App oder mich trotzdem unterstützen möchtest, findest du alles in der App unter dem Button "Support the Dev", oder schau einfach im Stream vorbei.
- **Läuft lokal bei dir.** Die App spricht direkt mit Twitch, OBS und den Diensten, die du verbindest. Secrets, Passwörter und Token werden lokal verschlüsselt, über dein Windows-Konto.
- **Nutzungszählung.** Alle paar Stunden schickt die App einen anonymen Zählimpuls an vexi.world: eine gehashte Kennung, die Version und den Release-Kanal. Solange sie läuft, meldet sie außerdem alle 5 Minuten den Twitch-Namen deines Streamer-Kontos. Der Name wird nicht dauerhaft gespeichert und kurz nach dem Beenden der App automatisch gelöscht. Mehr dazu in der [Datenschutzerklärung](https://vexi.world/datenschutzerklaerung/).
- **Nur Windows.** Eine Version für macOS oder Linux ist nicht geplant.
- **Verträgt sich mit deinem Bot.** Du kannst vieles ersetzen, ein zweiter Bot kann aber weiterlaufen, wenn du das willst.
- **Noch eine Beta.** Es kann hier und da noch Bugs geben. Ich teste so gut es geht, aber dass mal etwas nicht so funktioniert wie gedacht, kann passieren. Bug Reports kannst du auf meinem [Discord-Server](https://discord.gg/mJzNJgdbc2) einreichen, ich versuche sie dann mit dem nächsten Update zu beheben.

## Fragen, Ideen, Bugs

Gern auf meinem [Discord-Server](https://discord.gg/mJzNJgdbc2).

---

<a id="english"></a>

# English

An app for streamers that brings everything together in one place: alerts, song requests, channel point rewards, Discord and quite a bit more.

[Website](https://vexi.world/streamertools) | [Twitch](https://twitch.tv/highimvexi) | [Discord](https://discord.gg/mJzNJgdbc2)

[![VirusTotal scan v1.1.0: 0 of 64 detections](https://img.shields.io/badge/VirusTotal_Scan_v1.1.0-0_%2F_64-2ea44f?logo=virustotal&logoColor=white)](https://www.virustotal.com/gui/file/d0a977dc86d9221b594ebd08ca06dc77900bdd7ea53abf43f161e68b50805e75)

## Features

**Twitch**
- Alerts for follows, subs, bits, raids, hype trains, watch streaks, mod anniversaries and more
- Manage all your channel point rewards in one place. With Reward Flows they turn on or off depending on your OBS scene or game category
- Channel point modules: Vote Kick, Lootchests, Collectibles and Daily Check-in, which lets your viewers build streaks and level up
- Clip Queue: your viewers submit clips from Twitch, YouTube, TikTok and Instagram and you watch them together on stream
- Stream Schedule: edit your Twitch schedule right in the app and bring it to your Discord as a post or as events
- Ad Manager: start Twitch ads with one click and see how long you stay free of pre-roll ads, with an overlay and countdown for your viewers
- Create and control polls and predictions on the dashboard or right in OBS
- Chat commands, timers, giveaways and Play with Viewers
- Subathon timer with goals and animations when time is added
- Dashboard with freely arrangeable tiles and its own activity feed for all events

**OBS**
- Every overlay as a browser source, added to OBS in one click
- Custom docks for OBS
- My chat overlay with 3rd-party emotes, 7TV name paints and themes for every season, configurable right inside the app, with every feature of the [web version](https://vexi.world/chat-overlay-builder/)

**Music**
- Song requests via Spotify or YouTube Music, by command or channel points
- With YouTube Music, requests go straight into your running playlist
- Player overlay in several designs, or build your own with custom HTML, CSS and JS

**Discord**
- Twitch chat in a Discord channel: your viewers can join the stream right from Discord, with sync in both directions
- Discord announcements when the stream goes live and when new clips are created. After the stream, the post can show the next stream you have planned
- Stream alerts when new members join your Discord server
- Discord giveaways: reacting to the giveaway post earns an extra ticket

**Virtual Deck**
- Buttons with triggers like chat commands, channel points, Twitch events (subs etc.) or simply a hotkey
- Action chains of OBS scenes, filters, chat messages, clips and sounds
- An extra soundboard if you only want to add sounds
- Plugin for the Elgato Stream Deck

**And more**
- Games: World of Warcraft with Raider.io and PvP stats, Dead by Daylight with streaks, match history and a randomizer
- Bingo overlay for reaction streams and game nights
- The app is available in German and English, in three designs
- Missing a feature? Send your wishes on my [Discord](https://discord.gg/mJzNJgdbc2)

## Installation

1. **Download.** On the [download page](https://github.com/HighImVexi/streamertools-beta-releases/releases/latest), get `High-Potential-Streamertools-…-Setup.exe` under "Assets".
2. **Run the setup.** Windows shows "Windows protected your PC" because the setup file is not signed. Click "More info" and then "Run anyway".
3. **Install.** Accept the license, choose whether to install for just you or for all users, confirm the folder. The app starts afterwards.
4. **Connect Twitch.** Click "Services" at the top, then "Login" for Twitch and "Authorize" in the browser. Optionally connect a second account as a chatbot via "Bot Login".
5. **Connect OBS.** In OBS, open Tools, WebSocket Server Settings, enable the server, keep port 4455 and copy the password via "Show Connect Info". Paste it in the app under Services at OBS Studio and click "Connect to OBS".
6. **First overlay.** On a module's page, click "Add to OBS" at the browser source and the app creates the scene and source for you. You'll also find every overlay address under "Overlay Server".
7. **More services.** Spotify, YouTube Music, Discord, StreamElements and Fourthwall are connected under Services as well, each with a short guide right in the app.

The app offers updates on startup and never downloads anything without your OK.

## Good to know

- **Free.** No subscription and no feature behind a paywall. I didn't build the app to make money but mainly for the fun of the project. If you'd still like to support the app or me, you'll find everything in the app under the "Support the Dev" button, or just drop by the stream.
- **Runs locally on your PC.** The app talks directly to Twitch, OBS and the services you connect. Secrets, passwords and tokens are encrypted locally through your Windows account.
- **Usage count.** Every few hours the app sends an anonymous ping to vexi.world: a hashed ID, the version and the release channel. While it runs, it also reports the Twitch name of your streamer account every 5 minutes. The name is never stored long term and is deleted automatically shortly after you close the app. More in the [privacy policy](https://vexi.world/datenschutzerklaerung/).
- **Windows only.** A version for macOS or Linux is not planned.
- **Plays nice with your bot.** You can replace a lot, but a second bot can keep running if you want.
- **Still a beta.** There may be bugs here and there. I test as well as I can, but something not working as intended can happen. You can submit bug reports on my [Discord server](https://discord.gg/mJzNJgdbc2) and I'll try to fix them with the next update.

## Questions, ideas, bugs

Feel free to reach out on my [Discord server](https://discord.gg/mJzNJgdbc2).
