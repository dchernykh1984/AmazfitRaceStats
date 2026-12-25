---
name: store-submission
description: Publish a version of the app in the Zepp App Store - how to give the maintainer step-by-step instructions, how to write the update text and the listing texts, the image rules and what reviewers reject. Use when asked how to publish, submit, update or resubmit the app, or for store texts, screenshots or the store icon.
---

# Publishing in the Zepp App Store

Zepp has no publish API, so the maintainer fills in the form at <https://console.zepp.com/>
by hand. Your part is to give them instructions they can follow without looking anything
up, and to write the texts they ask for.

The app is **Live Race Stats**, appId **1120994**, in the store since 2026-08-01. Field
names here are the console's as of 2026-12-25, when 0.3.1 was submitted. If a screenshot
shows other names, go by the screenshot and correct this file. Zepp's own guide:
<https://docs.zepp.com/docs/distribute/>.

## Giving the instructions

Check these before you answer:

1. The GitHub release has its `.zab` attached. That is the file to upload, never a local
   build: `gh release view <tag> --json assets --jq '.assets[].url'`.
2. Which version is live in the store. Releases get skipped (0.2.2 was never submitted), so
   ask if you do not know.
3. The demo race answers with stats, because the reviewer opens the app with the default
   settings: `curl https://universalbicycle.team/api/v1/live-stats/259/1`.

Then answer in the chat, in the language the maintainer writes in, but with field and
button names in English, as the console shows them. One message has to hold everything:
the direct link to the `.zab`, the text to paste in a code block, and these steps:

1. Download the `.zab` from the link.
2. Open <https://console.zepp.com/>, go to **My Service > Application** and choose
   **Version Upgrade** for Live Race Stats.
3. **App Installation Package**: upload the file. **Supported Devices** and **App Version**
   fill in from it; the version must be the new one.
4. **New Version Introduction**: paste the text. It is the only text field that comes up
   empty.
5. Leave every other field alone: they are carried over and have already passed review.
   Name the exceptions if this release makes one of them untrue.
6. Press **Submit for Review** and send back a screenshot of the app list. The new version
   must read "Under Review(Can be Withdrawn)"; **Withdraw** is next to it.

Say what comes next as well: a review has taken 4 to 7 days so far, and the verdict comes by
e-mail.

## Writing the texts on request

**New Version Introduction** is needed for every submission: English, at most 200
characters.

1. Take every `CHANGELOG.md` entry since the version that is live in the store and read the
   commits behind them. A subject says what changed in the code; the text has to say what
   changed for the rider.
2. Write one or two plain sentences: what is new, or what went wrong before and what the
   watch does now. No metric keys, commit wording or issue numbers. Leave out what a rider
   cannot notice, such as dependencies and CI.
3. Count the characters: `printf %s "<text>" | wc -m`.

The ones submitted so far, for length and tone:

- 0.3.1: "Fixed: after you choose another race or bib number, the watch no longer keeps
  showing the previous standings. It shows -- until data for the new one arrives."
- 0.3.0: "Added time gaps and participant counts for the packs ahead and behind. Updated
  localized field labels."

**Any other field** changes only when the maintainer asks or when the release makes its text
untrue: a new feature, permission, SDK or kind of data.

1. Start from the current text below and change only what has to change.
2. Check every claim against the code: metrics in `lib/metrics.js`, field limits in
   `lib/layout.js`, permissions in `app.json`, what is sent and where in
   `app-side/index.js`.
3. Hand over the whole field, ready to paste over the old one, and say in one line what
   changed and why.
4. Update the copy below as well.

Give each text its own code block under the field's name, so that it can be copied as is.

## The listing as it stands

The console carries all of this over to the next version. It is kept here because an agent
cannot see the console. If the two differ, the console is right.

| Field                         | Value                                       |
| ----------------------------- | ------------------------------------------- |
| Pricing                       | Free                                        |
| Distribution Regions          | Global                                      |
| Service Category              | General                                     |
| App Classification            | Workout                                     |
| App Language                  | English only                                |
| App Name                      | Live Race Stats, the same as in the package |
| Short Description (up to 100) | Live race standing: place, gaps, laps       |
| App Permissions               | Connect to the network                      |
| Includes Third-Party SDKs     | No                                          |
| Plays Full Music Tracks       | No                                          |

The **Access Details** page shows the same fields under older names: App Introduction, App
Details, Call Permission, Update Guide. Its App Classification is the Service Category.

English is the only listing language even though the watch speaks 11: each added language
needs its own texts and its own screenshots in that language.

**Full Description** (the form shows no limit; it was 600 characters in August 2026):

> Live Race Stats turns your Amazfit watch into a live race data field for cyclists. During
> a race timed by the UniversalBicycleTeam system it shows, on your wrist, your place
> overall and in your group, the time gaps to the riders ahead, behind and to the leader,
> the per-lap change of each gap, and your lap count. Choose how many fields to show and
> which metric each shows in the phone settings; the layout adapts to round and square
> screens. Enter your competition ID and bib number and the watch refreshes about once a
> minute over your phone's connection. Feedback: (e-mail)

Keep the feedback line, reviewers ask for a contact e-mail. The address is not repeated here
because this repository is public: take it from the live listing.

**Privacy Statement**:

> Live Race Stats does not collect, store, or transmit any personal data. To show your
> standing, it requests public race-timing data from the UniversalBicycleTeam site using the
> competition ID and bib number you enter; these requests contain no personal information.
> Your settings are stored locally on the watch and are never uploaded. No analytics,
> tracking, or third-party SDKs are used.

When this field is next edited, replace "on the watch" with "by the Zepp app on your phone":
that is where `settingsStorage` keeps them.

**Review Notes** (for the reviewer):

> Live Race Stats shows a cyclist their live race standing on the watch: place overall and
> within their group, time gaps to the rider ahead, the rider behind and the race leader,
> how each of those gaps changed over the last lap, and the lap count. The rider chooses how
> many fields to show (up to 10) and which metric goes in each one. Network permission: the
> app requests public race-timing data over the internet from the UniversalBicycleTeam
> timing system. This is the only network use; no personal data is collected, stored or
> transmitted. How to test: no setup is needed - the app ships preconfigured with a live
> demo race, so the fields fill with real data shortly after launch. Settings (site URL,
> competition ID, bib number, field count and per-field metric) are in the app's settings
> screen in the Zepp phone app.

## Images

New ones are needed only when the screens look different.

- **Screenshots**: PNG, 360x360, transparent background, 1 to 10 for each screen shape, with
  the interface in English. Round: the screen is a disc that touches all four edges. Square:
  full height, centred, equal transparent margins left and right, never stretched.
- **Icon**: PNG, 240x240, a disc that touches the edges, transparent outside it, the same
  design as the icon in the package.
- Read the pixels instead of judging by eye: every corner must have alpha 0.
- The approved set is in the live listing and, on the maintainer's machine, in the
  git-ignored `tmp/store-preview/`. The `tmp/store-screenshot-*.png` files are the rejected
  ones.

## When a review fails

Ask for the reviewer's text. If only the listing is at fault, the same `.zab` stays: choose
**Edit**, replace the field and submit again.

A developer has six submissions a week, reset on Monday at 0:00, and a resubmission spends
one too. The number left is shown next to the submit button.

Rejections so far:

- 0.2.1: "Please upload the square and circular preview images correctly". The simulator's
  grey background was left in the corners, and the square shot was stretched.
- Sibling apps: "Please remove the four corners of the preview image", and no contact e-mail
  in the description.
