# SSAG Call Preparation and Lead Tracker

A browser-side call-preparation page for manually calling from a device that supports the phone link. It can save simple lead notes in this browser and export CSV or JSON.

## Verified behavior

- The one-tap button opens the device's phone app with the entered number using a tel link. The user places and conducts the call.
- The page does not create AI voice calls, record calls, send SMS, connect to a telephony provider, sync a CRM, or trigger automated follow-up.
- Lead records are stored in browser local storage. This is not encrypted, backed up, or shared between devices.
- CSV exports quote fields and neutralize spreadsheet formula prefixes. CSV and JSON exports remain unencrypted files; store them carefully.
- Using the phone app may use the user's mobile plan or incur carrier charges.

## December 12, 2026 update

Corrected CSV escaping and formula injection risk in exported lead text. JavaScript syntax was checked. The application remains a local call-preparation tool; an AI calling system requires a real, configured telephony/voice provider and verified consent/compliance controls, none of which are connected here.
