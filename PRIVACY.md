# Privacy policy: channel-analytics

Last updated: 1 January 2027

channel-analytics is a personal tool used by its owner to read the statistics of their own YouTube channels. It is not
offered as a service to other people.

## What it reads

With the permission of the signed-in Google account, and only for the channel chosen at sign-in:

- YouTube Analytics reports (`yt-analytics.readonly`), such as views, watch time, audience retention, traffic sources and
  countries. These are totals; they do not identify viewers.
- Basic channel and video details (`youtube.readonly`), such as names, titles, publish dates and public counts.

Access is read-only. The tool cannot upload, change or delete anything.

## Where the data goes

- **Sign-in data** (the Google refresh token) is stored in a file on the owner's computer. It is sent only to Google, to
  obtain short-lived access tokens.
- **Statistics** are requested from Google when needed. The tool itself does not save them.
- **Claude, by Anthropic:** the statistics returned by a request are passed to the AI assistant Claude, which the owner uses
  to analyse them. They become part of that conversation and are handled under
  [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy). Sign-in data is not part of these results.

The data is not sold, not used for advertising and not shared with anyone else.

## Google API Services

The use of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the
Limited Use requirements. The tool uses YouTube API Services; see the
[YouTube Terms of Service](https://www.youtube.com/t/terms) and the
[Google Privacy Policy](https://policies.google.com/privacy).

## Removing access

Access can be removed at any time at [Google Account connections](https://myaccount.google.com/connections). Deleting the
sign-in file from the computer removes the stored sign-in data.

## Contact

Open an [issue](https://github.com/ShadowStudioApps/channel-analytics/issues) in this repository.
