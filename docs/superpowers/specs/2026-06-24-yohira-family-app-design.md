# Yohira Family App Design

## Overview

Yohira is an Android app for the contest theme "スマホ家族". The product creates a small home inside the phone where family members can move between "自分の部屋" and "リビング".

The main value is not a generic family SNS. The app should make family presence feel close on a smartphone by combining rooms, shared schedules, photos, lightweight reactions, and approved access to each family member's room.

## Context and Constraints

- Target platform: Android.
- Target quality: close to store-release quality.
- Expected development period: 1-2 months.
- Expected team size: 2 developers.
- Primary demo value: a smartphone-native feeling of moving between personal and shared family spaces.
- Primary audience: generic families, without fixing the demo to one specific family structure.

## Goals

- Let users switch between their own room and the family living room.
- Let each room contain calendar and photo entry points.
- Let users decide visibility per schedule item and photo.
- Show each member's short status to the family group.
- Let approved family members enter another person's room from the living room.
- Reflect visible schedule and photo updates in near real time.
- Keep the MVP focused enough to reach Android release quality.

## Non-Goals for MVP

- Google Calendar integration.
- Family direct messages.
- Voice or video calls.
- Chore lists or shopping lists.
- Public social networking outside a family group.
- Fine-grained visibility such as selecting individual family members per item.

## Product Experience

The home screen uses two main tabs:

- 自分の部屋
- リビング

The user's own room is a personal management space. It contains:

- The user's current short status.
- The user's calendar.
- The user's photos.

Each schedule item and photo can be marked as:

- `private`: visible only to the owner.
- `family`: visible to approved members of the same family group.

The short status is different from schedules and photos. It is always visible to all approved members of the same family group.

The living room is the shared family space. It contains:

- Upcoming shared schedules.
- Recent shared photos.
- Each family member's short status.
- Lightweight reactions.
- Entry points to approved family members' rooms.

Other people's rooms are entered from the living room. A user can enter another person's room only after invite, request, and approval are complete. Inside another person's room, the user sees that person's short status and the schedules/photos that person marked as `family`.

## MVP Feature Requirements

### Authentication and Family Setup

- Users sign in with Google.
- A user can create a family group.
- A family group supports invite links and QR codes.
- Invite links and QR codes start a join request.
- An existing approved family member approves or rejects the request.
- Only approved members can read family data.

### Room and Living Room

- The home screen provides tab switching between "自分の部屋" and "リビング".
- The user's room shows their short status, calendar entry point, and photo entry point.
- The living room shows shared family information and approved room entry points.
- The living room contains the family room list, not the user's own room tab.

### Short Status

- A user can update their short status.
- Short status is visible to every approved member of the same family group.
- Short status is not public outside the family group.

### Calendar

- A user can create, edit, and delete schedule items.
- A schedule item has owner, title, start/end time, visibility, and family ID.
- Schedule visibility is `private` or `family`.
- Calendar screens subscribe to visible items for the displayed period.
- Schedule items can have a thread.

### Photos

- A user can add a photo from camera or device media.
- The actual photo file is stored in the owner's Google Drive, not Firebase Storage.
- Firestore stores only photo metadata and the Google Drive file reference.
- Photo taken date is used automatically when available.
- Location sharing is confirmed during photo posting.
- If location sharing is on, the exact location is stored and can appear on the map.
- If location sharing is off, the photo does not appear on the map.
- Photo visibility is `private` or `family`.
- When visibility changes to `family`, the app grants Google Drive read access to approved family members.
- When visibility changes to `private`, the app revokes family Drive permissions.
- Photo calendar screens show photos by date.
- Photo map screens show only photos with location sharing on.
- Photo screens subscribe to visible items for the displayed range.
- Photos can have a thread.

### Threads and Reactions

- Schedule items and photos support threads.
- Thread replies can trigger notifications if enabled by the recipient.
- Living room communication is reaction-centered.
- Reactions do not trigger MVP notifications.

### Notifications

- Notification settings are configurable per user.
- MVP notification categories:
  - Schedule reminders.
  - Thread replies.
- Each category can be turned on or off.

### Realtime Behavior

Realtime updates are required for visible, currently displayed content:

- The living room subscribes to shared schedules, recent shared photos, short statuses, and thread/reaction updates.
- The user's room subscribes to the user's schedules and photos.
- Other people's rooms subscribe to that person's visible `family` schedules and photos.
- Calendar and photo screens subscribe only to the displayed period or range.
- The app must not subscribe to every historical item at all times.

## Technical Architecture

### Android Stack

- Language: Kotlin.
- UI: Jetpack Compose.
- State management: ViewModel + Kotlin Flow.
- Architecture boundary: Compose screens read UI state and dispatch intents; they do not call Firebase directly.

### Firebase Stack

- Firebase Authentication: Google sign-in.
- Cloud Firestore: users, families, memberships, room access, schedules, photo metadata, threads, reactions, notification settings.
- Firebase Cloud Messaging: schedule reminder and thread reply notifications.
- Firebase Crashlytics: crash reporting for release-quality operation.
- Firebase Security Rules: access control for family membership, room access, and item visibility.

### Google Drive Stack

- Google Drive API: actual photo file storage.
- Google sign-in remains the identity mechanism; Drive file operations require Drive OAuth consent.
- OAuth scope: use the least-privilege Drive scope that supports app-created photo files and per-file sharing, with `drive.file` as the target scope.
- Drive consent should be requested when the user first uses photo upload/sharing, not during basic onboarding if the platform flow allows it.
- The release process must account for Google OAuth consent screen configuration and any verification required for the selected Drive scope.
- App-created Drive folder: store uploaded Yohira photos in a predictable app folder in the owner's Drive.
- Drive permissions: grant `reader` access to approved family members when a photo is shared with the family.
- Drive permissions: revoke family access when a photo is made private or when a member loses access.
- Firestore remains the app database; Drive is only the photo file source of truth.

### Application Modules

- `auth`: Google sign-in and session state.
- `family`: family creation, invite links, QR invites, join requests, approval.
- `room`: own room and other member room access.
- `living`: shared living room summary and realtime subscriptions.
- `calendar`: schedule list, calendar views, schedule editor.
- `photo`: photo picker/camera flow, Drive upload, photo metadata, Drive sharing, photo calendar, photo map.
- `thread`: schedule/photo thread UI and message handling.
- `notification`: notification settings, FCM token handling, local reminder scheduling.

## Data Model

Firestore data is organized around family groups.

### `users`

- User ID.
- Display name.
- Profile image URL.
- Current short status.
- Created/updated timestamps.

### `families`

- Family ID.
- Display name.
- Created by.
- Invite settings.
- Created/updated timestamps.

### `familyMembers`

- Family ID.
- User ID.
- Role.
- Approval status.
- Joined/requested timestamps.

### `roomAccess`

- Family ID.
- Owner user ID.
- Viewer user ID.
- Approval status.
- Requested/approved timestamps.

### `events`

- Event ID.
- Family ID.
- Owner user ID.
- Title.
- Start/end time.
- Visibility: `private` or `family`.
- Created/updated timestamps.

### `photos`

- Photo ID.
- Family ID.
- Owner user ID.
- Google Drive file ID.
- Google Drive owner account ID.
- Google Drive folder ID.
- Google Drive MIME type.
- Google Drive file name.
- Google Drive permission IDs for family sharing.
- Taken date.
- Visibility: `private` or `family`.
- Location sharing enabled.
- Latitude/longitude when location sharing is enabled.
- Created/updated timestamps.

### `threads`

- Thread ID.
- Family ID.
- Target type: schedule or photo.
- Target ID.
- Created/updated timestamps.

### `threadMessages`

- Message ID.
- Thread ID.
- Sender user ID.
- Body.
- Created timestamp.

### `reactions`

- Reaction ID.
- Family ID.
- Target type.
- Target ID.
- Sender user ID.
- Reaction type.
- Created timestamp.

### `notificationSettings`

- User ID.
- Family ID.
- Schedule reminder enabled.
- Thread reply enabled.
- Updated timestamp.

## Access Control and Privacy

Authentication is required for all app data.

Approved family membership is required to read family-level data. Join requests from invite links or QR codes do not grant access until approval.

Schedule and photo visibility is enforced by Firebase Security Rules:

- `private` items are readable only by the owner.
- `family` items are readable by approved members of the same family group.
- Other people's rooms require approved `roomAccess`.
- Short statuses are readable by approved members of the same family group.

`family` visibility controls whether an item can appear in shared family surfaces such as the living room. `roomAccess` controls whether a viewer can open another member's room surface. `roomAccess` never exposes `private` items.

Photo file access is enforced in both Firestore metadata and Google Drive permissions. A `family` photo must not be marked as shared until Drive `reader` permissions have been granted to the approved family members who should be able to view it. A `private` photo must not retain family Drive permissions.

The UI must clearly show visibility before posting or editing a schedule/photo.

Photo location sharing requires explicit confirmation during posting. If the user denies location permission or turns location sharing off, the photo is not shown on the map.

## Error Handling

The app should show user-readable error states for:

- Google sign-in failure.
- Expired or invalid invite.
- Join request pending approval.
- Join request rejected.
- Google Drive authorization denied.
- Photo upload failure.
- Google Drive permission grant or revoke failure.
- Google Drive file no longer available.
- Location permission denied.
- Notification permission denied.
- Network unavailable or slow.
- Realtime sync failure.

Detailed technical errors should be recorded through logging and Crashlytics where appropriate. User-facing messages should not expose sensitive implementation details.

## Testing and Quality

### Unit Tests

- Visibility decisions for `private` and `family`.
- Room access checks.
- Notification setting decisions.
- Date conversion for calendar/photo views.
- Location sharing decisions.

### ViewModel Tests

- Own room UI state.
- Living room UI state.
- Other member room UI state.
- Calendar range subscription state.
- Photo list/map state.
- Error state rendering.

### Repository/Data Tests

- Firestore query construction for visible items.
- Google Drive upload metadata flow.
- Google Drive permission grant/revoke behavior through a fake Drive client.
- Fake or Firebase Emulator-backed repository behavior.

### Security Rules Tests

- Unauthenticated users cannot read app data.
- Pending members cannot read family data.
- Approved members can read shared family items.
- Non-owners cannot read private items.
- Users cannot enter another person's room without approved `roomAccess`.
- Firestore photo metadata visibility matches expected Drive permission state.

### UI and Manual QA

- Google sign-in.
- Family creation.
- Invite link and QR join flow.
- Approval flow.
- Schedule creation and visibility switching.
- Photo creation, Drive upload, location confirmation, and visibility switching.
- Drive permission behavior for shared/private photos.
- Realtime reflection of visible schedules/photos.
- Other member room access after approval.
- Notification category on/off settings.
- Real-device checks for camera, location, QR reading, and notifications.

## Acceptance Criteria

- A user can sign in with Google and create a family group.
- Another user can request to join by invite link or QR code and gain access only after approval.
- The home screen switches between "自分の部屋" and "リビング".
- A user can create schedules and photos with `private` or `family` visibility.
- Photo files are stored in the owner's Google Drive, while Firestore stores metadata and Drive file references.
- Family-visible schedules/photos appear in the living room and relevant member rooms.
- Private schedules/photos are not visible to other family members.
- Short statuses are visible to all approved family members.
- The living room contains the family room list.
- Users can enter only approved family member rooms.
- Visible schedules/photos update in near real time in the displayed screen/range.
- Photo location is shown on the map only when the user explicitly enables location sharing.
- Schedule reminder and thread reply notifications can be individually enabled or disabled.
- Security Rules and Drive permissions prevent unauthorized reads and writes for membership, room access, item visibility, and photo files.

## Deferred Future Work

- Google Calendar import/export or sync.
- Per-person visibility beyond `private` and `family`.
- Family direct messages.
- Voice and video calls.
- Chore and shopping list modules.
- More advanced memory timeline or automatic album generation.
