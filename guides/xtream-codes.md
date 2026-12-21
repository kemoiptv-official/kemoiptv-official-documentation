---
description: >-
  Xtream Codes explained: what the server URL, username and password do, and how
  to add them in TiviMate, Smarters and IBO Player in 6 steps. Free trial inside.
tagTitle: "How to Use Xtream Codes: 6-Step Setup Guide (2027)"
cover: ../.gitbook/assets/xtream-codes-cover.png
coverY: 0
---

# Xtream Codes Login: What It Is and How to Add It to Any IPTV Player

Xtream Codes is the most common way IPTV services hand you access today. Instead of one long playlist link, you get three short details: a server URL, a username and a password. Type them into a player app and it builds the whole experience for you: channel groups with logos, a TV guide, and separate movie and series sections. If you have ever wondered why the same service looks bare in one app and polished in another, the answer is usually Xtream Codes versus M3U.

This guide explains what Xtream Codes is, where each detail goes in TiviMate, IPTV Smarters Pro and IBO Player Pro, and how to fix the usual login errors. Examples use a [KemoIPTV](https://kemoiptvv.com/) login, but the steps work the same with any provider that issues Xtream details.

**In this guide**

* What the format is (and is not)
* How to add the login in TiviMate, Smarters and IBO Player
* Fixing login errors
* Frequently asked questions

## What Xtream Codes is (and is not)

"Xtream Codes" started as the name of a server panel many IPTV providers used. Today the phrase simply means the login format that panel made popular: an API that player apps understand. When you sign in with it, the app asks the server for categories, channels, TV guide data and the on-demand library, and lays them out properly.

### The three details

| Detail | Example format | What it does |
| --- | --- | --- |
| Server URL | http://example-server.com:8080 | Tells the app which server to ask |
| Username | a short code from your login email | Identifies your line |
| Password | another short code | Confirms it is you |

Your KemoIPTV login email holds all three, plus an M3U link and, if the app asks, an EPG link. Keep that email; you will need it after any app reset.

### Xtream Codes vs M3U

Both give you the same channels. The difference is what the app can do with them.

| Feature | Xtream login | M3U link |
| --- | --- | --- |
| Channel logos and groups | Automatic | Depends on the playlist |
| TV guide (EPG) | Loaded by the app | Often needs a separate EPG link |
| Movies and series sections | Separate, with posters | Mixed into one long list |
| Catch-up | Supported where the channel allows | Rarely |
| Best for | TiviMate, Smarters, IBO Player | VLC and simple players |

KemoIPTV's article on [M3U vs Xtream Codes](https://kemoiptvv.com/m3u-vs-xtream-codes/) goes deeper. In short: use the Xtream login whenever your app offers it.

### What it is not

It is not an app, a channel source or a "free code". Lists of free logins posted online are other people's logins or unauthorized lines; using them is unsafe and can expose your device. A real Xtream login comes from the provider you pay, or from its free trial.

## How to add Xtream Codes in TiviMate, Smarters and IBO Player

Menu names change slightly between app versions; if a label differs, look for the closest match.

### TiviMate (Firestick, Android TV)

1. Open TiviMate and choose **Add playlist**.
2. Select **Xtream Codes** from the list of playlist types.
3. Enter the **server URL** exactly as in your email, including http and the port number if there is one.
4. Enter the **username** and **password**. Type them on the remote rather than pasting.
5. Press **Next**, name the playlist (for example "KemoIPTV") and wait while channels and the TV guide load.
6. In **Settings > EPG**, set the update to once a day.

Step-by-step screenshots: KemoIPTV's [TiviMate setup guide](https://kemoiptvv.com/tivimate-iptv-setup/).

### IPTV Smarters Pro (most devices)

1. Open the app and choose **Add user** (sometimes **Login with Xtream Codes API**).
2. Type any name you like in **Any name**.
3. Enter the **username**, **password** and **URL**.
4. Tap **Add user**, then open the profile. Live TV, movies and series appear as separate tiles.
5. Open **Install EPG** if the guide does not load on its own.
6. Test one live channel and one movie.

Full walkthrough: [IPTV Smarters Pro setup for KemoIPTV](https://kemoiptvv.com/iptv-smarters-pro-setup/).

### IBO Player Pro (Samsung, LG)

IBO Player Pro works a little differently: the app shows a **device ID** and a **device key** on the TV. You either enter your Xtream details on the app's website using that ID, or send the ID and key to your provider so they can link the playlist for you. KemoIPTV support does this on request; see the [IBO Player Pro guide](https://kemoiptvv.com/ibo-player-pro-setup/).

### Devices that use a different login

MAG and Formuler boxes usually use a **portal address** linked to the box's MAC address instead of a username and password. Roku has no native player, so you cast from an Android device that has the login. Our [players guide for TiviMate, Smarters, M3U and Xtream Codes](kemoiptv-players-tivimate-iptv-smarters-m3u-and-xtream-codes.md) lists which method each device uses.

## What happens behind the scenes when you log in

When you press Next in a player, the app sends your username and password to the server URL and asks a series of questions: which live categories exist, which channels sit in each, which movies and series are available, and where the TV guide data lives. The server answers with lists, and the app draws them as menus. That is why the first load takes a minute and later loads are quick: the app caches the lists and only asks for changes.

This also explains two common puzzles. If the guide shows the wrong times, the server data is fine but the device or app time zone is off. If a new channel appears on one device but not another, the second app is still using its cached list; a playlist refresh fixes it. Neither problem means the line is broken.

Because the app talks to the server every time you open a channel, the quality you see depends on that server at that moment and on your home connection. A login can be perfectly correct and still stutter on weak Wi-Fi. Keep the two questions apart when troubleshooting: "does the login work?" and "is the stream smooth?" have different fixes.

## Fixing Xtream Codes login errors

Most failed logins come down to one typed character. Work through this table in order.

| Error message (varies by app) | Likely cause | Fix |
| --- | --- | --- |
| "Invalid username or password" | Typo, extra space, wrong case | Retype by hand; logins are case-sensitive |
| "Failed to connect" / "Server not reachable" | URL typo, missing http, wrong port | Copy the URL exactly, including the port |
| "Account expired" | Term or trial ended | Renew, or check the trial end time |
| "Max connections reached" | Another device is playing | Stop the stream elsewhere or upgrade screens |
| Channels load, guide empty | EPG not set | Refresh EPG or add the EPG link from your email |
| Works on phone, fails on TV | DNS or network on the TV | Restart the router; try another DNS on the device |

### A quick checklist before contacting support

* Is the term active? Trials stop after their time (36 hours for KemoIPTV).
* Did you type, not paste, the username and password?
* Does the URL start with http and include the port?
* Is a VPN on? Try once without it.
* Does the same login work in another app? If yes, the problem is the first app.

If everything checks out, send KemoIPTV support on [WhatsApp](https://kemoiptvv.com/contact-us/) your device, app and username (never the password in a public place). For more failure cases, our [buffering and not working checklist](kemoiptv-buffering-or-not-working-playback-checklist.md) goes step by step.

## Keeping your Xtream login safe

Your three Xtream details are effectively a key to your plan. Anyone who has them can use your connections, which can stop your own TVs.

* Do not post them in groups or comments.
* Crop or blur them in screenshots you send to support.
* Install apps only from official stores or the app maker's site.
* Change your password through support if you shared it by mistake.

General online safety advice from the FTC, such as its guide to [shopping online](https://consumer.ftc.gov/articles/online-shopping), applies here too: know who you are dealing with and keep records of what you paid for.

If you think someone else is using your line, a simple sign is a "max connections" message when nobody else in the house is watching. Ask support to reset the password; your apps will need the new one, but the server URL and username usually stay the same.

### Speed for a smooth Xtream stream

Once the login works, picture quality depends on your line. The FCC's [broadband speed guide](https://www.fcc.gov/consumers/guides/broadband-speed-guide) lists 5 to 8 Mbps for HD and 25 Mbps for 4K. KemoIPTV suggests about 10 Mbps for HD, 25 Mbps for Full HD and 50 Mbps or more for 4K per stream.

### When to switch to M3U instead

There are a few cases where the M3U link is the better choice: a very simple player such as VLC on a computer, a device whose app has no Xtream option, or a quick test on a phone. Your KemoIPTV email includes the M3U link for exactly these cases. Expect a plainer list, and add the EPG link by hand if you want a guide.

## Login method on popular devices: quick reference

| Device | App | Login method |
| --- | --- | --- |
| Firestick / Fire TV | TiviMate, Smarters | Xtream login |
| Android TV / Google TV | TiviMate, Smarters | Xtream login |
| Samsung / LG | IBO Player Pro | Device ID + key, linked to Xtream |
| iPhone / iPad / Apple TV | Smarters Player Lite | Xtream login |
| Windows / Mac | Smarters, VLC | Xtream login or M3U |
| MAG / Formuler | Built-in portal | Portal + MAC address |
| Roku | Cast from Android | Uses the Android app's login |

## Frequently asked questions

### What are Xtream Codes in IPTV?

Xtream Codes is a login format made of a server URL, a username and a password. Player apps use it to fetch channels, the TV guide and the movie and series library from your provider's server. It replaced long M3U links for most services because it loads logos, categories and the guide automatically. Your provider sends the three details after you order or start a trial.

### Are free Xtream codes safe to use?

No. Free codes shared online are usually other people's logins or lines without permission. They stop working without warning, can expose your device to unknown servers and may involve content without rights. Use a login from a provider you pay or from its official free trial. KemoIPTV's trial lasts 36 hours and needs no card.

### How do I add Xtream Codes to TiviMate?

Open TiviMate, choose Add playlist, then Xtream Codes. Enter the server URL exactly as written, including http and the port, then the username and password typed by hand. Name the playlist and wait a minute for channels and the guide to load. Set the EPG to update daily in Settings so the schedule stays current.

### Why do my Xtream Codes say invalid?

Most often it is a typo: an extra space from pasting, a wrong capital letter or a missing part of the URL. Retype everything by hand and check the port number. If it still fails, the line may have expired or you may have reached your screen limit. Test the same login in IPTV Smarters Pro to see whether the first app is the problem.

### Can I use one Xtream Codes login on several devices?

You can install the same login on many devices, but only as many can play at the same moment as your plan allows. KemoIPTV sells 1 to 5 connections. If a second TV stops the first one, you have reached the limit. Upgrade the plan or stop playback on the other device.

### Where do I find my KemoIPTV login details?

They are in the login email KemoIPTV sends after your order or trial request: username, password, server URL, M3U link and, where needed, an EPG link. Check your spam folder if it has not arrived within a few minutes. If you lost the email, message support with your order details and they will resend it.

## Bottom line

Xtream Codes turns three short details into a full TV experience with logos, a guide and a movie library, and it is the method to use in TiviMate, IPTV Smarters Pro and most modern players. If you want to try it with a real line, request the [KemoIPTV free trial](https://kemoiptvv.com/iptv-free-trial/), follow the [setup guide](https://kemoiptvv.com/iptv-setup-guide/) for your device, and check plans on the [subscription page](https://kemoiptvv.com/buy-iptv-subscription/).
