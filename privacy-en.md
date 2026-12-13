---
title: Privacy Policy
---

# Privacy Policy

Last updated: December 12, 2026

Spyke is a workout tracking app published by Vincent Duong (independent developer). This policy describes what data is collected when you use Spyke, why, and what your rights are. Questions: spyke.training@gmail.com.

## The short version

- Spyke is local-first: your training history, programs, photos and videos are stored on your phone. Your training videos can also be backed up online, and those you keep in the cloud then leave your phone (see below).
- An account is required to back up your progress online and restore it on another phone.
- No ads or selling of data. Spyke measures usage anonymously by default. You can turn it off in Settings. Account-linked measurement helps us with bugs you report. It is only for people aged 18 or older who consent.
- When the app runs into an error, a technical report is sent to help us fix it (details below).
- You can write to the team, attach photos or videos and answer questionnaires. The team uses Claude, an AI assistant, to read, translate and understand your messages.
- You can delete your account and your online backup at any time, directly in the app.

## Data we collect

When you create your account, depending on the sign-in service you choose:

- With Sign in with Apple (on iPhone): your email address (or the relay address provided by Apple if you choose "Hide My Email"), and your name if you choose to share it when signing in.
- With Google (on iPhone and Android): your email address, your name and the link to your Google profile picture, provided by Google when you sign in.
- In both cases, the account identifier provided by Apple or Google, which lets us recognize you each time you sign in.

When your online backup runs:

- The content of your Spyke database: training history, programs, notes, cardio data, and profile (sex and body weight, used to personalize the app). This database also contains your bar analysis results, whether that means a results sheet or a refusal. Spyke stores them in your phone's database and removes them from that database when you delete the associated video from the app. This database also contains technical information about your videos, such as version IDs, file references, and timestamps (video track start, cuts, and retained segments).
- Your app preferences (language, units, voice coach settings, video and storage preferences).
- Technical metadata: a random identifier tied to the installation (used to coordinate backups across your devices), your device's name as provided by the system (shown if your account is used on another device), the app version and the backup size.

Body weight and training history are wellness data. By creating your account, you consent to their inclusion in your online backup. You can withdraw this consent at any time by deleting your account.

When cloud video backup is active (enabled by default, can be turned off in Settings → Videos):

- The video files of your records (your best performances) and their thumbnails, uploaded automatically.
- The videos and clips you keep in the cloud, when sorting your videos or with the cloud button, and their thumbnails.
- The file name and size of each uploaded file.

100 GB are included with your account. A video kept in the cloud leaves your phone once uploaded, at the earliest when the sorting delay you choose ends (7 days by default, adjustable in Settings → Videos), or right away if you delete it from your phone only. It then exists only in the cloud, where it plays and downloads on demand, unless you choose to keep it on your phone.

When the app runs into an error (crash, display error or failed operation):

- A technical report: the error message and stack trace, the type of screen shown at that moment, whether the error closed the app, the app version, the operating system and device model, and the date and time of the error.
- The message and stack trace describe the code involved, but may contain technical details specific to your device, such as a file path or an internal identifier.
- Depending on the installed app version, reports are sent to Supabase after sign-in and linked to your account, or to Sentry when a network connection is available, even without a Spyke account. We do not add an account identifier, name, email address, or workout data to Sentry reports. Screen and session recording are disabled. Supabase reports already queued on the device continue to be sent after sign-in.

## Writing to the team and answering questionnaires

When you write to the team in the app, we link your messages, the photos and videos you choose to attach, the app version, the language, and your phone's model and operating system to your account. The team uses this information to respond to you and improve Spyke. To understand your request, it may also look at account information such as your subscription, your backup status and the amount of cloud storage used by your videos.

If you are one of Spyke's internal testers, the team may also message you first in this conversation, for example to explain what has changed in a test version.

If you answer a questionnaire, we save your choices, any optional free text, the language, the app version and the platform with your account. Any free text you add is also sent as a message in the conversation.

When your phone registers with our server for notifications, the Expo notification service receives your phone's native push token (APNs on iPhone, FCM on Android) and an installation identifier. We store the token returned by Expo, linked to your account, together with the platform, language and app version. For notifications about replies or messages sent to a group of internal testers, Expo receives that token, the team member's displayed signature and the beginning of the message. Expo forwards the notification to Apple's or Google's service, depending on your phone. You can withdraw permission in your phone settings. The app revokes the registration with our server once it detects this change and can contact the server. If Expo Notifications' automatic registration is already active, it can still send the native push token (APNs on iPhone, FCM on Android) and installation identifier to Expo during a refresh after you withdraw permission.

To read, translate and understand your messages, the team uses Claude, an artificial intelligence assistant made by Anthropic. We send it the text of your messages and their translations, your photos, a few images taken from your videos, your questionnaire answers and a summary of your account and activity in the app, but never your email address. It never replies in your place: a team member reviews and sends each reply. Exchanges with the assistant are deleted from the team's computers 30 days after they were last used; photos and videos downloaded for the assistant are deleted after use, within 24 hours at the latest.

The account email address is removed from the context. Masking of detected email addresses applies to the text we send. An address visible in a screenshot, an attached photo or a frame taken from a video may therefore reach the assistant.

The team can resume an analysis from the local Claude Code history. Temporary downloads include attachments opened from the terminal. Files are cleaned up after use and by a sweep that runs every 30 minutes on the team's Macs and resumes when a Mac wakes from sleep. Each sweep targets files that have passed the age threshold by the time it runs. Claude Code cleans up its history at launch based on when the session was last used.

## What stays on your device

- Your session photos stay on your phone unless you choose to attach them to a message to the team. The database backup contains their file names.
- Your edited clips are backed up to the cloud only if you keep them there (when sorting your videos or with the cloud button). They are never uploaded automatically. You can also choose to attach them to a message to the team.
- Your training videos are uploaded as part of the cloud backup described above or if you choose to attach them to a message to the team. You can remove a cloud copy file by file or turn off backup in Settings → Videos. Copies already in the cloud stay there until you remove them or delete your account.
- When you start a bar analysis, Spyke runs it on your phone without sending the video or any frames extracted from it. If the video is only in the cloud, Spyke first downloads it to your phone through the cloud backup service described above.
- Spyke embeds no advertising SDK and sets no cookies.

## Anonymous measurement

Spyke measures app use without asking for consent once you can access Settings. Anonymous measurement is off on the sign-in, subscription and initial setup screens. We only use aggregate statistics to see what is useful and what is going wrong. In France, this audience measurement falls under the consent exemption in Article 82 of the French Data Protection Act (Loi Informatique et Libertés). We process the data on the basis of our legitimate interest under the GDPR.

Spyke creates a random identifier on your device and limits its lifetime to 12 months from creation. If measurement continues, Spyke creates a new one. This identifier is separate from your account ID, and PostHog does not create a profile from it. PostHog receives the time of each action, the app version, the operating system (iOS or Android) and usage categories, such as screens viewed, workouts started or completed, programs, camera use, video sorting, backups and import and export outcomes. Bar analysis data is limited to categories such as movement family, entry screen, stage, outcome, refusal or failure codes, and duration ranges. This stream sends no account, workout, program, media or attempt identifiers, phone model, video characteristics or questionnaire data.

You can object at any time in Settings → App → Anonymous measurement → Turn off anonymous measurement. This stops anonymous measurement on your device, clears pending anonymous events and deletes the local identifier. Events already received follow the retention rules below. Your choice stays on this device.

## Account-linked measurement with your consent

With your consent, the team can see what happened when you report a bug. We also use this data to improve Spyke. We offer this choice when you open the app, after sign-in and, for a new account, before profile setup. If you declined the old prompt, the new one appears once on this device. If you accepted, we keep your consent. To accept, you declare that you are at least 18 and give your explicit consent. You can use every feature without accepting.

Account-linked measurement starts after our server confirms your consent. It takes over from anonymous measurement regardless of your choice for that setting, without linking any anonymous events already received to your account. The two types of measurement never run at the same time on your device.

Events measure app and screen-category openings, onboarding steps after consent, workout starts, resumptions and endings, program creation and changes, use of Journey, exercise-detail tabs and the coach, editor entries, video or photo saves and imports, clip and recap export outcomes, opening the share sheet and saving to your photo library, backup and restore outcomes, video sorting and openings from notifications. During onboarding, we measure the response to the notification permission request, whether you save a performance with or without a video (without collecting its values), and whether you finish or skip the tab tour. They also measure successful cloud downloads and requests to play cloud media, pin media or remove it from your phone. A playback or removal request does not guarantee completion. Events include technical workout, video, program or attempt identifiers, screen, action, media and outcome categories, whether the coach is enabled, and a few counts. Events are linked to your Spyke account identifier, action time, app version and operating system (iOS or Android). They are not anonymous. Even without performance details, workout events may reveal information about your physical activity.

If you have consented to account-linked measurement, Spyke tells PostHog when disc selection opens and how it ends, and when bar analysis starts and how it ends. It sends the phone model, movement family, entry screen and whether the video already had a saved result or refusal. For disc selection, it also sends the stage reached, time spent, number of discs suggested on the last image, whether the chosen disc was suggested or added, and counts of image changes and taps that found no disc. It also sends any refusal, failure or unavailability codes, the level of the result shown, the percentage difference between the disc scale and the scale derived from gravity, computation time, whether computation paused, and the video's duration, frame rate and height in pixels. These events contain no video, video identifier or path, exercise name, load, error message, bar speed, force, power, bar height or repetition count.

If you have consented to account-linked measurement, delivering a questionnaire triggers the sending of its identifier to PostHog, even if you do not answer it. If you answer, PostHog also receives the selected choices and an indication of whether free text was added. PostHog does not receive any message content or free text from questionnaires.

Your consent is saved per account on this device and does not come back with a backup. You can withdraw it in Settings → App → Help with bugs → Withdraw my consent. Withdrawal immediately stops account-linked measurement on this device, clears its pending events and is sent to our server as soon as possible. Your other devices check your consent online when the app starts, returns to the foreground or gets back online. After withdrawal, sign-out or a change of account, anonymous measurement uses a new identifier if it resumes. Withdrawal does not erase events already received.

When you write to us from the app and have consented to account-linked measurement, the team can view your last 30 days of account-linked activity to understand your request (completed workouts, videos filmed, clips exported, last app opening and app version). The team can see this for one person at a time in the support tool, with no list or export. A request to erase your PostHog data blocks this access. Your choice stays the same and this access triggers no additional collection.

## PostHog rules for both types of measurement

No names, email addresses, weights, loads, reps, exercise names, notes, media, file paths or error messages are sent to PostHog. For both types of measurement, we disable screen recordings, automatic interaction capture, IP-based geolocation, advertising and cross-app tracking. Your IP address is used to establish the network connection. PostHog does not keep it in measurement data. It may appear temporarily in PostHog's technical logs.

PostHog processes both types of events on our behalf on its Cloud Europe plan. PostHog and its subprocessors may have operations outside your country, including in the United States. Applicable transfers must be covered by contractual safeguards, including standard contractual clauses where required. We view aggregate reports about activity, retention, feature use and reliability, including through the official PostHog connector for our analysis assistant. Those reports cover the activity we measure.

## Why we process this data

- Creating and managing your account, backing up and restoring your progress: these operations are necessary to provide the service you request (performance of a contract).
- Including your wellness data (body weight, training history) in the backup relies on your consent.
- Backing up your videos online (your records and the videos you choose): this processing is necessary to provide the backup service you use (performance of a contract). You can turn it off at any time in Settings → Videos.
- Detecting and fixing app errors through technical reports: this processing relies on our legitimate interest in providing you with an app that works.
- Measuring Spyke's use and reliability anonymously relies on our legitimate interest in operating and improving the app. You can object in Settings.
- Helping with bugs and improving Spyke using events linked to your account relies on your explicit consent, including for information those events reveal about your physical activity. You can withdraw consent without losing access to the app.
- Processing your messages and attachments to answer your support request is necessary to provide the service you request (performance of a contract).
- Using support feedback and questionnaire answers to improve Spyke, and communicating with internal testers, relies on our legitimate interest in improving the app and its test versions. Answering questionnaires is optional.
- We register your phone and send support reply notifications based on our legitimate interest in informing you of replies to your requests. Allowing notifications in your phone settings is a technical requirement to receive them.
- Using Claude to translate and understand your messages relies on our legitimate interest in handling support requests in users' languages. Looking at PostHog activity in this context remains subject to your consent to account-linked measurement.

## Hosting and recipients

Account data, backups, the online copies of your videos, and the error reports sent to it are hosted by Supabase in the European Union (AWS Frankfurt region, eu-central-1). Error reports sent to Sentry are processed in its Germany region. Data is encrypted in transit (TLS) and at rest. These services act as processors and do not use your data for their own purposes. As with any online service, technical logs (including IP addresses) are processed temporarily for security and proper operation.

Supabase also hosts your conversation with the team, its attachments and translations, questionnaire answers, internal tester status and notification registrations in the same Frankfurt region.

Anthropic receives the data sent to Claude under the consumer plan used by the team. This data may be processed in the United States and other countries outside the European Economic Area.

Subscription management relies on RevenueCat, which also acts as a processor. It processes your Spyke account identifier and your subscription status (plan, start and end dates, ongoing trial, promotional code if any). No workout data, no video, no photo and no wellness data is sent to it. Your payment method is never accessible: payment is handled solely by the app store you subscribe through.

## Data retention

Your account data, backups, the online copies of your videos, and Supabase error reports are kept as long as your account is active. A video copy you remove is deleted immediately. When you delete your account (Settings → Account & backup → Delete account), this data and reports linked to your account are permanently deleted. Locally stored data remains on your device, under your control; videos that only exist in the cloud are permanently lost.

Support messages, their translations and attachments, and questionnaire answers stay in Supabase while your account exists. When you delete your account, these data, your internal tester status and your notification registration are deleted from Supabase.

Sentry reports are not linked to your Spyke account, so deleting your account does not automatically remove them. On the free plan, reports can be viewed for 30 days. To request deletion of an identifiable report before then, email spyke.training@gmail.com with the date and circumstances of the error.

On PostHog's free plan, events from both types of measurement expire after 1 year. PostHog then deletes them in batches without guaranteeing a deletion date. PostHog profiles for account-linked measurement are kept until deleted. To request erasure of PostHog data linked to your account, write to spyke.training@gmail.com or delete your account. An erasure request or account deletion does not affect anonymous events, which are separate from your account. They expire under the same rule.

Consent receipts are kept while your account exists. Deleting your account also triggers erasure of account-linked PostHog data. This runs in the background and retries after outages. Only the references needed to process and verify the erasure stay in a tracking queue. After your account is deleted, a daily cleanup removes the request from the queue once its erasure has been verified for more than 90 days. If you request erasure without deleting your account, a marker stays while your account exists to prevent account-linked collection from restarting by accident.

## Your rights

Under the GDPR, you have the right to access, rectify, erase, port, restrict and object to the processing of your data, as well as the right to withdraw your consent at any time.

- Deleting your account and backups can be done directly in the app.
- For any other request, write to spyke.training@gmail.com.
- You may also lodge a complaint with your local supervisory authority (in France: CNIL, cnil.fr).
- If you live in another country, additional rights provided by its laws remain applicable and you may contact the competent data protection authority.

## Children

Age and parental authorization requirements for creating an account depend on your country. France's age threshold of 15 is not a worldwide rule. Only account-linked measurement is restricted to people who declare that they are at least 18. You can turn off anonymous measurement at any age. Your measurement choices do not change app features or the rules for creating an account.

## Changes

This policy may evolve along with the app (for instance if new online features are added). The last update date appears at the top of this document, and notable changes will be announced in the app.

## Contact

Vincent Duong, spyke.training@gmail.com
