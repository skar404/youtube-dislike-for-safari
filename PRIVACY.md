# Privacy

Zorro shows estimated dislike counts on supported video pages in Safari. The
estimates come from an independent, open third-party service ("the service"),
reached at `returnyoutubedislikeapi.com`. Zorro is not affiliated with the
service or with any video website.

## Data sent

For statistics, the extension sends the ID of the video you open to the service.

Vote submission is enabled by default and can be disabled in the Safari extension options page.
It sends a cryptographically random installation identifier, video ID, vote
(like, dislike or withdrawal), and proof-of-work challenge data to the same service.
Registration occurs only when the first new vote is submitted. An authentication
failure may replace the random identifier during one re-registration attempt.

All requests omit cookies and the HTTP referrer. Your name, video site
account, password, video title, comments and browsing history outside the current
video IDs are not sent by this extension. The server necessarily sees the
connection IP address and ordinary HTTP connection metadata. The service is
responsible for its own server-side processing and retention; consult the
[data source](https://returnyoutubedislike.com/).

## Local data and controls

`browser.storage.local` holds the random ID and registration status, submission
preference, pending votes, retry metadata, and the most recent delivery/failure
status (including its video ID and timestamp). This data is not synced by the
extension. Pending votes are limited to 100 video IDs and 24 hours; expired votes
are reported as undelivered when the background next wakes. Delivery/failure
summaries remain until replaced; a later successful vote for the same video
clears its previous failure summary.

Disabling submission clears the pending queue, stops new submissions and attempts
to abort in-flight requests. It does not withdraw a vote already accepted by the
service. Statistics still load when submission is off. Disable the extension in
Safari to stop its requests altogether. Uninstalling/removing extension data clears
local storage subject to Safari's data-management behavior; it does not guarantee
deletion of data already retained by the service.

The extension requests `storage`, `alarms`, `activeTab`, access to the service, and
access to the supported video website. Safari lists the exact website addresses
when it asks for your permission. There is no analytics SDK, ad SDK, native
messaging bridge, remote executable code, or extension-operated backend.

Opening the toolbar popup reads the active tab URL to identify a supported video
and show its likes and estimated dislikes. Other sites are ignored; their URLs
are not sent anywhere. This lookup does not submit a vote.

## iOS share sheet

The Share Extension accepts a video link explicitly shared by you. It
sends only the extracted video ID to the statistics endpoint using an
ephemeral session without cookies or referrer. The service also sees the IP address.
It does not send the accompanying text, register an installation, submit votes,
or persist the shared link or result. Closing the sheet cancels pending work.

## Feedback

Send feedback opens a draft in your mail app addressed to `denis@malina.page`.
The draft includes the app/extension version and platform label, but no video
link, installation ID, or voting history. Nothing is emailed automatically;
you can edit or discard the draft.
