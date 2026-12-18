# Changelog

## 0.5.1

- **Main face of a person**: in an open occurrence, **⭐ Use as main face**
  makes that face the person's picture in the People list, the statistics
  and their page. It is marked with ⭐ among the occurrences, is kept when the
  older faces are deleted, and **Back to automatic choice** undoes it.
  Without a choice the clearest face is used, as before

## 0.5.0

- **Categories of people**: each person can be put in a category, and the
  People view (and Statistics) filters by category, with how many people each
  one holds. People without a category are listed as **Unknown**
- The categories are chosen by the user: **⚙** in the People view
  (administrators) adds, renames, reorders and deletes them. The first ones
  are Family, Friends, Acquaintances and Neighbours (in Portuguese when Home
  Assistant is in Portuguese)
- The `ezviz_nvr_face_detected` event carries `category` and `category_name`,
  so automations can, for example, only announce unknown people
- The "Named" filter is replaced by the category filter

## 0.4.7

- **↕ Reorder** button in the card (administrators) to choose the order of
  the cameras in the grid, NVR channels and cloud cameras mixed. The order is
  saved in Home Assistant and shared by every browser and phone
- Cloud cameras with a local stream get **Live / Events** buttons in the card.
  The first view is set with `cloud_view` (`events` or `live`) or per camera
  (`cloud_cameras: [{entity: camera.x, view: live}]`), and the last choice is
  remembered in the browser. Cameras without a local stream (doorbells) only
  show their events, as before
- Cloud camera events with more than one page (over 50 events in a day) failed
  with "400 Bad Request", so the event list did not open and the face scan
  logged "Face scan failed" every 30 seconds. The next page is now asked with
  the time of the last event; if a later page still fails, the events already
  read are kept
- Event pictures of the cloud cameras showed as broken when the EZVIZ cloud
  refused to hand out the camera key (resultCode 10001). They are now
  decrypted with the password typed for the camera in the EZVIZ integration,
  and the cloud key is only asked when that fails (also for the face scan)
- The dashboard card was lost after removing the NVR and adding it again
  without restarting Home Assistant; it is now registered on every setup

## 0.4.6

- Zoom on the open pictures (events and face occurrences): pinch, mouse
  wheel or double-tap, then drag to move around; the face box follows the
  zoom. A ✕ button closes the picture

## 0.4.5

- Integration icon and logo (shown in HACS and in Devices & services)

## 0.4.4

- New events of the cloud cameras are read every 30 seconds instead of every
  2 minutes, so face notifications arrive sooner. Each scan reads only
  today's events; yesterday is read again every 10 minutes

## 0.4.3

- Fix: `ezviz_nvr_face_detected` was fired before the face picture was saved,
  so notifications that attach it (e.g. Pushover) could fail with "Failed to
  open attachment". The event is now fired once the pictures are on disk

## 0.4.2

- Fix: event times were one hour ahead in summer time. The EZVIZ cloud sends
  local time written as UTC in its epoch fields; the local time string is now
  used. Times already stored (faces, occurrences, statistics) are corrected
  once, automatically

## 0.4.1

- The card is registered as a dashboard resource (kept up to date by the
  integration) instead of being written into the page when it is served. It
  no longer goes missing ("Configuration error") in the companion apps when
  the page was opened while Home Assistant was starting
- The card can be loaded twice without an error
- The person page no longer breaks the card when the person was merged or deleted

## 0.4.0

- People statistics: visits per day, week or month for each person, in a
  new Statistics view (everyone, with a small chart per person) and on each
  person's page (chart, current period, total and average)
- Visits: sightings of a person less than 15 minutes apart count as one
  visit, so several doorbell events of the same visit count once
- Sightings (time, person, camera, without pictures) are kept for 3 years,
  after the faces themselves are deleted, so the statistics stay
- The People list shows visits instead of events

## 0.3.0

- People: optional face recognition in the events of the EZVIZ cloud cameras
  (doorbells, ...). Faces are grouped by person; the card lists who was seen,
  how often and when, with every occurrence, and lets you name each person
  (the same name merges two people), move a face to another person or delete it
- Runs in Home Assistant on numpy (YuNet and SFace models from the OpenCV Zoo);
  no add-on, no cloud service
- `ezviz_nvr_face_detected` event for automations
- Fix: the card was no longer loaded after the integration options were saved
  (until Home Assistant restarted)
- The card URL changes with the card file, so browsers do not keep an old card

## 0.2.0

- Events of EZVIZ cloud cameras (doorbells, battery cameras) in the card: the
  day's events with their pictures, time and alarm type, through the session
  of the Home Assistant EZVIZ integration
- `ezviz_nvr.get_events` action
- Event pictures are served (and decrypted when needed) by Home Assistant,
  only from the EZVIZ clouds, with signed URLs

## 0.1.1

- Responsive camera grid: `columns` is the maximum; tiles keep a usable size and wrap
  to fewer columns (one on phones) instead of shrinking

## 0.1.0

First release.

- Config flow for an EZVIZ / Hikvision NVR (local address, username and the
  device password), checked against the NVR
- Per channel: a live camera and a playback camera; the live stream (main or
  sub) is chosen automatically, or per channel in the options
- `ezviz_nvr.get_recordings` (recorded segments of a day) and
  `ezviz_nvr.play` (move the playback to a time)
- Disk free space and usage sensors
- Thumbnails grabbed from the video when the NVR does not serve pictures for
  IP channels
- EZVIZ NVR card, loaded automatically: camera grid, live / playback player
  and a 24 h timeline of the recordings
