# Worklog Privacy Policy

Effective date: 2026-07-05
App name: Worklog
Package name: `com.idencosmos.worklog`
Operator: `Gurumii`
Contact: `id@senterie.com`

## Overview

Worklog is a local-first Android app that helps users record time, people, quantity, photos, and performance for repeated work such as packing and sorting.

Worklog does not provide account signup, server sync, advertising, analytics SDKs, or location tracking. Main record data is stored on the user's device.

## Information handled

Worklog may process work titles, descriptions, tags, units, target quantities, completed quantities, start and end times, break, pause, and resume times, quantity entries, notes, worker display names, anonymous headcount, representative photos, photo URIs, and CSV/JSON files created by the user.

Worklog does not use government identifiers, health data, financial data, location data, contacts, calendar, microphone, or advertising ID.

## Purpose

Data is used to create work items, record work sessions, record headcount changes, calculate quantity, productive time, person-hours, and throughput, search by series and tags, export CSV/JSON, import JSON, provide active-work notifications, and reconcile session state after device restart.

## Retention and deletion

Records are stored on the user's device until the user deletes app data or uninstalls the app. Exported CSV/JSON files are managed by the user in the location they selected.

Users can delete device-stored app data through Android system settings or by uninstalling the app.

## Sharing, processing by third parties, and international transfer

Worklog does not transmit app records, worker display names, photos, or CSV/JSON files to an operator server or third party. Worklog does not currently outsource personal data processing or transfer personal data internationally.

If a user shares exported files through Android sharing, file managers, cloud storage, or messaging apps, the selected external service's terms and privacy policy apply.

## Permissions

Notification permission is used to show active-work status and break, pause, and resume actions. Boot-completed access is used to reconcile active session state and restore necessary notifications after a device restart.

Photo capture is delegated to the system camera app. Worklog does not directly request camera permission.

## Security

Data is stored in device-local app storage. Captured photos are saved in app-owned internal file paths. When a photo path is provided to another app, Worklog uses a `FileProvider` `content://` URI. App data is excluded from Android automatic cloud backup and device-to-device app-data transfer. CSV/JSON files are created only when the user explicitly exports them.

## Children, automated decisions, and tracking

Worklog is not directed to children. Performance, badge, throughput, and ranking displays are reference calculations based on user-entered work data and are not designed for automated payroll, evaluation, employment, or contract decisions. Worklog does not use cookies, web beacons, advertising ID, or behavioral tracking tools.

## Contact

Privacy and data processing inquiries can be sent to `id@senterie.com`.

Privacy policy URL: `https://idencosmos.github.io/worklog-privacy/`
