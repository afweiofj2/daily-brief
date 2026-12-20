# Daily brief

A phone web app that shows your day in one place: Gmail, Google Calendar, local weather, to-dos and an AI summary. Install it on your home screen and it opens like a normal app.

Everything runs in your browser. Your email and calendar go only between your phone and Google. If you turn on an AI summary, the day's data also goes to the AI you pick: PocketPal on your own phone, or Anthropic's Claude API.

## Features
- AI summary: a headline, an overview, timing advice, up to 5 priorities and the emails that need a reply
- Today's schedule on a time scale with a "now" marker, today's and tomorrow's events, and free time
- Inbox from the last 48 hours, with filters (unread, needs reply, primary, updates, promos)
- Reply drafts that are saved to Gmail drafts. Nothing is ever sent for you.
- Weather from your phone's location (or a city you choose), from Open-Meteo
- To-dos, saved on the device
- Read aloud
- Works offline from the last data it loaded

## AI summary options (Settings)
| Option | Works on | Cost |
|---|---|---|
| PocketPal local server | Android with Chrome. Needs PocketPal Plus: start its local API server, turn on **Allow web apps**, turn off **Auto Offload/Load**, and allow Chrome's local network prompt | Free, on your phone |
| PocketPal copy and paste | Any phone, iPhone too | Free, on your phone |
| Claude API key | Any phone | A few cents per brief |
| Simple summary | Any phone | Free |

## One-time Google setup (about 10 minutes)
1. Create a project at https://console.cloud.google.com
2. Enable the **Gmail API** and the **Google Calendar API**
3. OAuth consent screen: choose **External**, then add your own Gmail address as a **Test user**
4. Scopes: `gmail.readonly`, `gmail.compose`, `calendar.readonly`
5. Create an OAuth client ID of type **Web application**. Under Authorized JavaScript origins, add this site's address, for example `https://YOUR-NAME.github.io`
6. Open the app and paste in the client ID

Google signs you in again about once an hour when you open the app. That is one tap.
