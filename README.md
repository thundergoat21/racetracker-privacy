# RaceTracker Privacy Policy

**Last updated:** December 30, 2026

RaceTracker ("the app") is an Android app for keeping track of races you plan to run, have signed
up for, or have finished. It is published by **Chris Pansing** ("we", "us").

**The short version:** your races stay on your phone. We have no accounts and
collect no data about you. The app contacts two services, a small weather relay of ours for
forecasts and a free map service for the map behind an imported route, and its address search for
a packet pickup place uses your phone's own address lookup, and the optional RaceTracker Pro upgrade is
bought through Google Play. The website, racetracker.run, counts visits without cookies. The details are below.

## What the app stores on your device

Everything you enter is saved in the app's private storage on your phone:

- Race details: names, dates, start times, distances, places, websites and notes.
- Results: finish times, pace, bib numbers and finishing places.
- Packet pickup details.
- Activities you add to a race: if you import a GPX file (a recorded run from a watch or phone app), or share
  one to RaceTracker from another app and choose its race, the app keeps a summary of it, not the file itself: the route as a simplified list of GPS coordinates, the
  distance, times, elevation, heart-rate summary and split times. A route can show where you start and
  finish, which may be near your home, so treat a backup file or a shared screenshot like any other
  personal data. You can remove an activity from its race at any time.
- Past races you import: if you paste a list of races or choose a CSV file, the app reads it on your phone and shows
  you the races before anything is saved. It keeps the races you add, not the list or the file. It reads your
  clipboard only when you tap Paste. You can also choose a file from Garmin Connect: your activity list, or the zip of
  your account that Garmin sends you. The app reads it on your phone, without signing in to Garmin. From a zip, it uses
  only the activity lists and skips everything else. It uses each run's name, type, date, distance, time and place, and
  whether you marked it as a race, to suggest which were races. It also uses step rate and stride
  length, only to tell miles from kilometers. It keeps only the races you add, not the file, your other
  runs, or health details such as heart rate.
- Pace plans: your goal time for a race and, if you add a course file, a summary of it: its name, length and
  heights along the way, not the file or the map positions in it. You can remove a plan at any time.
- Your settings, such as theme, units and reminder preferences.

The app also looks at your phone's region setting, on the phone, to start the calendar's week on the
usual day for where you live and, until you pick miles or kilometers yourself, to choose the units. The
region is not stored or sent anywhere.

The Calendar tab and the home-screen widgets (the next-race countdown and the month calendar) are drawn
from this same stored information on your phone; they send nothing anywhere. A widget you place shows race
details, such as names, dates, places and your goal time, on your home screen, where anyone who can see
your screen can read them.

We never receive this information, with one exception: to show weather, the app sends our weather relay a race's
approximate place and its date, with nothing that says whose race it is (see the next section). You can edit or delete any race inside the app. Uninstalling the
app removes it from your device.

## Outside service 1: our weather relay and Visual Crossing (weather)

To show weather, the app asks a small relay of ours at weather.racetracker.run, which runs on
[Cloudflare](https://www.cloudflare.com/). The relay asks [Visual Crossing](https://www.visualcrossing.com/), a
third-party weather service, and passes the answer back. A request contains only what is needed to look up the weather:
the coordinates of a race's place, rounded to about 1 km, and the race date.

Like any internet request, it also reveals your device's IP address to Cloudflare, which handles it under its own
[privacy policy](https://www.cloudflare.com/privacypolicy/). The relay doesn't store your IP address or pass it on to
Visual Crossing. It does keep the weather it was given for a place and day, so that it can answer the next request for
the same place and day itself; nothing in that says who asked. Visual Crossing sees requests from the relay, not from you.

The app does **not** send race names, notes, results, bib numbers, your settings, or any identifier for you or your
device. The weather shown on the Calendar tab comes from these same forecasts; it does not make extra requests. The app
never reads your phone's location; the coordinates come from the race place you chose, not from where you are.

**Finding a place:** when you type a race's location, the app suggests places using your phone's own address lookup, the
same one as for packet pickup addresses (see below). With RaceTracker Pro, it also looks up the place of a saved race
this way when you didn't pick a suggestion, including races you imported, to get its weather. If you import races from
Garmin, the place can be the town Garmin gave the run.

App versions before 1.12.0 used [Open-Meteo](https://open-meteo.com/en/terms) for weather and for finding places, and
contacted it directly. All requests are sent over an encrypted (HTTPS) connection.

## Outside service 2: OpenFreeMap (map pictures)

When you open a race that has an imported activity, the app shows its route on a street map. The map
comes from [OpenFreeMap](https://openfreemap.org/), which serves map data from [OpenStreetMap](https://www.openstreetmap.org/copyright).
The app asks it for the map tiles covering the route's area, so OpenFreeMap can tell which part of the
world was requested, which for a route near your home may be near your home. It also sees your device's IP address, as with any
internet request. The app does **not** send the route itself, the race, or any identifier for you or your device. Map
requests are sent over HTTPS, and recently viewed map pieces are cached on your device so they load faster. If you are offline, or the
map can't load, the app shows the route on a plain background instead, and nothing is sent. OpenFreeMap's terms and
privacy information are at <https://openfreemap.org/>. Races without an imported activity never contact it.

## Your phone's address lookup (packet pickup address)

When you type in a race's packet pickup address field, the app asks Android's built-in address lookup
(its "geocoder") to suggest matching street addresses. The app has no server of its own for this: the
text you typed is handed to the location service your phone uses, which on most phones is Google's, under
that service's own terms and your Google account's settings. Only the text typed in that field is sent,
after a short pause and once it is at least three characters long, and the app adds no name, race detail
or identifier. If your phone has no such service, or you are offline, no suggestions appear and the address
stays as you typed it. Picking a suggestion saves its coordinates on your device. The Navigate button hands
the address, or those coordinates, to the maps app you choose, and what that app does with it is governed
by its own policy.

## RaceTracker Pro purchases (Google Play)

The app is free to download. RaceTracker Pro, an optional upgrade for weather, full pace plans and GPX import, is bought
through Google Play, either as a yearly subscription or as a one-time purchase. Google handles the
payment, your payment details, receipts, renewals and refunds, under Google's own terms and privacy
policy. We never see your card or payment details, and we run no server or account system for purchases.
The app asks Google Play only whether you own Pro and keeps that answer, and the date you started the
free 14-day trial, on your device. The trial is tracked on your phone alone, without Google or us.
Google's billing library, which is part of the app, also sends Google technical logs about how it is
working, such as whether a request succeeded or a connection failed; we don't receive them.
You can manage or cancel a subscription in Google Play (Play Store > profile > Payments & subscriptions).

## Reviews (Google Play)

After you save a finish time, the app may occasionally ask Google Play to show its own review card.
Leaving a review is optional. If you do, your rating and anything you write go to Google and appear
publicly on Google Play, under Google's own terms and privacy policy; the app can't see them, or whether
you left a review. The app keeps only the number of times it has asked and the date it last asked, on
your device, so that it doesn't ask too often.

## Backups and sharing, which you control

- **Android backup.** If you have backup turned on in your phone's settings, Android may include the
  app's data (your races, imported activities and settings) in your Google account backup, so it can be restored on a new
  phone. This is handled by Google under your Google account settings, not by us. You can manage or
  delete it in your Google account.
- **Backup files.** The app can save your races, with their imported activities, to a file whenever you choose, in a place you pick,
  and restore from a file you choose. You can also share a backup through Android's share sheet to an app you pick (for example Google Drive or
  email); the app keeps a temporary copy in its private cache until the next time you share one. We never see these files, and what the app you
  pick does with one is governed by that app's own policy.
- **Sharing and calendar.** When you share a result image or add a race to your calendar, the app
  hands it to the app you pick (a messaging app, your calendar). What that app does with it is
  governed by that app's own policy.

## Permissions

- **Notifications:** to remind you about upcoming races, packet pickup and race morning. You can
  decline this and everything else still works.
- **Internet:** to reach our weather relay for weather, OpenFreeMap for the route map, and your phone's address lookup for pickup addresses.
- **Billing (Google Play):** to let you buy or restore RaceTracker Pro through Google Play.
- **Run at startup, keep the device awake briefly, network state:** used by Android's scheduler to
  deliver your reminders on time, including after the phone restarts, and to refresh the widgets each day.
- **Wi-Fi state:** the map library checks whether you are connected before loading map pictures. It does
  not scan for networks or use them to find where you are.

The app does not request access to your location, contacts, photos, files, camera, microphone or
calendar data. (The app's own Calendar tab shows only the races you saved in RaceTracker; it never reads
your phone's calendar.) When you import an activity, you either pick the file with Android's own file picker or share
or open a file with RaceTracker from another app (for example your files app or Garmin Connect). Either way, Android
hands the app only that one file, and the app keeps the summary described above, not the file itself. When you import
past races from a CSV or Garmin file, you pick it with the same file picker, and Android hands the app only the files you
pick.

## The website

The RaceTracker website, racetracker.run, counts visits with [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/).
When you open a page, your browser loads a small script from Cloudflare that reports the page you viewed, the page that
linked to it, your browser and type of device, how long the page took to load, and the country your IP address is in.
It sets no cookies, doesn't fingerprint your browser or follow you to other sites, and we see only totals, never who
visited. Cloudflare handles this under its own privacy policy: <https://www.cloudflare.com/privacypolicy/>. A content
or tracker blocker can stop the script, and the site works the same without it. The app doesn't use it; Cloudflare only runs the weather relay described above.

From January 7, 2027, the home page also shows a [Product Hunt](https://www.producthunt.com/) badge with its live vote count.
Your browser loads the badge's picture from Product Hunt when it comes into view, which reveals to Product Hunt your IP address, your browser and
device type, and that you came from racetracker.run. Product Hunt handles this under its own privacy policy, and may set
a cookie: <https://www.producthunt.com/legal#privacy>.

## What we do not do

- No ads, and no advertising ID.
- No analytics, tracking or crash-reporting services of our own in the app. Google's billing library sends
  Google the technical logs described above.
- No accounts or sign-in.
- We do not sell your data. All we receive is a race's approximate place and date for the weather, which the relay passes
  to Visual Crossing as described above.

## Keeping and deleting your data

Your data lives on your device until you delete it. Delete a race in the app to remove it, or
uninstall the app to remove everything. Copies in a Google account backup or in files you saved
yourself are separate; you can delete those where you stored them.

## Children

RaceTracker is not directed at children under 13, and we do not knowingly collect information from
anyone.

## Changes to this policy

If we change how the app handles data, we will update this page and the date at the top. If a
change is significant, we will say so in the app's release notes.

## Contact

Questions about this policy: **<racetracker03@gmail.com>**
