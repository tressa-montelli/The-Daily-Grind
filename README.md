# The Daily Grind

**A notebook-inspired iPhone planner with personalized briefings for planning, discovery, and reflection.**

The Daily Grind brings priorities, tasks, routines, and notes into a daily worksheet. The Morning Briefing helps the user decide where to start. The Night Briefing helps them reflect on what moved forward and decide what to carry into tomorrow. Optional Morning Extras add selected news, interests, and learning topics to the daily routine.

## Why I built it

I started with a to-do list on my refrigerator while I was in graduate school. The list kept growing, and it was hard to see what mattered that day or what I should pick up the next morning. I divided the list into sections for priorities, routine tasks, and notes, then turned that worksheet into a paper workbook. The iPhone app keeps the daily page at the center and adds the ability to revisit past days and get a briefing based on the user’s plans.

I independently took the product from the paper workflow to a native iOS app and a deployed briefing service. I defined the workflows, designed the interface, developed the iOS and cloud components with AI assistance, tested them on-device, deployed the service, and iterated on what I found in testing.

## A day in the app

[Watch the 82-second product walkthrough](assets/daily-grind-walkthrough.mp4). The video includes generated Morning and Night podcast excerpts.

The screenshots were captured on an iPhone 12 mini using the app’s existing screens. Avery Chen is a fictional demo profile. The worksheets, routines, and appointment in the briefing are synthetic. The app displays AI-written example briefings loaded locally for the walkthrough. The calendar, Gmail follow-up, and news examples are fictional. Audio excerpts come from generated synthetic episodes.

<table>
  <tr>
    <th scope="col">Daily worksheet</th>
    <th scope="col">Morning Briefing</th>
  </tr>
  <tr>
    <td><img width="300" src="assets/02-daily-worksheet.png" alt="Daily worksheet with three starred workshop tasks, including one marked complete"></td>
    <td><img width="300" src="assets/03-morning-briefing.png" alt="Morning Briefing that recommends sending a workshop outline before a 2 p.m. poster review"></td>
  </tr>
  <tr>
    <td>Mark priorities and track the work that moves the day forward.</td>
    <td>Get a suggested first move that takes the day’s commitments into account.</td>
  </tr>
</table>

<table>
  <tr>
    <th scope="col">Worksheet calendar</th>
    <th scope="col">Night Briefing</th>
  </tr>
  <tr>
    <td><img width="300" src="assets/04-worksheet-calendar.png" alt="Monthly calendar marking days with completed worksheets"></td>
    <td><img width="300" src="assets/05-night-briefing.png" alt="Night Briefing summarizing completed workshop preparations and suggesting a test sign for tomorrow"></td>
  </tr>
  <tr>
    <td>Revisit prior daily worksheets and see which days are complete.</td>
    <td>Review what moved forward and consider a concrete next step.</td>
  </tr>
</table>

<details>
<summary>See the notebook cover, Scratch Paper, and recurring routines</summary>

<table>
  <tr>
    <th scope="col">Notebook cover</th>
    <th scope="col">Scratch Paper</th>
  </tr>
  <tr>
    <td><img width="300" src="assets/01-notebook-cover.png" alt="Daily Grind notebook cover labeled with the fictional name Avery Chen"></td>
    <td><img width="300" src="assets/08-scratch-paper.png" alt="Lined Scratch Paper with typed planning notes for a community printmaking workshop"></td>
  </tr>
</table>

<table>
  <tr>
    <th scope="col">Routines and goals</th>
    <th scope="col">Routine editor</th>
  </tr>
  <tr>
    <td><img width="300" src="assets/06-routines-and-goals.png" alt="Scheduled self-care and tidy-up routines with a daily water goal"></td>
    <td><img width="300" src="assets/07-routine-editor.png" alt="Editor for a self-care routine scheduled on Monday, Wednesday, and Friday"></td>
  </tr>
</table>

</details>

## Connected and personalized briefings

With permission, Google Calendar gives the briefing relevant commitments through a read-only connection. In the Gmail development preview, a Night Briefing can surface an email follow-up for the user to review and add to tomorrow’s worksheet.

Morning Preferences let users choose news subjects, personal interests, and learning topics. The podcast development preview turns a finished Morning or Night Briefing into spoken audio and supports local playback.

<details>
<summary>Explore the integration, podcast, and Morning Extras screens</summary>

<table>
  <tr>
    <th scope="col">Google Calendar in a briefing</th>
    <th scope="col">Gmail follow-up in Night Briefing</th>
  </tr>
  <tr>
    <td><img width="300" src="assets/09-calendar-context.png" alt="Connected calendar status and a fictional 2 p.m. poster review factored into the Morning Briefing"></td>
    <td><img width="300" src="assets/10-email-follow-up.png" alt="Gmail preview showing a suggested follow-up and an Add to Tomorrow button"></td>
  </tr>
</table>

<table>
  <tr>
    <th scope="col">Podcast playback</th>
    <th scope="col">Selected news</th>
  </tr>
  <tr>
    <td><img width="300" src="assets/11-podcast-playback.png" alt="Morning Briefing podcast playing with playback speed and seek controls"></td>
    <td><img width="300" src="assets/12-personalized-news.png" alt="Fictional local news and science stories with short summaries and sample source labels"></td>
  </tr>
</table>

<table>
  <tr>
    <th scope="col">Interest preferences</th>
    <th scope="col">Interest updates in the briefing</th>
  </tr>
  <tr>
    <td><img width="300" src="assets/13-interest-preferences.png" alt="Books &amp; Literature and Art &amp; Creative Hobbies selected in Your Interests"></td>
    <td><img width="300" src="assets/14-interest-updates.png" alt="Sample printmaking and maker-book updates for the selected interests"></td>
  </tr>
</table>

</details>

The worksheet also supports timed focus sessions and saving barcode lookup results to a Food Log. A Friends development preview lets two people choose a cooperative goal and view each person’s progress.

## How it works

| Layer | Technology | Role |
| --- | --- | --- |
| iPhone app | Swift, SwiftUI, SwiftData | Presents the worksheet, calendar, scratch paper, and briefings. Persists editable daily plans on-device. |
| Accounts and cloud data | Firebase Authentication, Cloud Firestore | Authenticates accounts and supports account-scoped worksheet sync. |
| Briefing service | Node.js, Google Cloud Run, OpenAI and Anthropic APIs | Handles authenticated briefing requests and returns structured results for the iOS app to display. |
| Connected accounts | Google Calendar API, Gmail API, OAuth 2.0 | Supports optional read-only calendar context and previewed Gmail follow-up suggestions. |
| Spoken briefing preview | On-device speech synthesis and playback | Turns a finished written briefing into a listenable episode. |
| Food lookup | iPhone barcode detection, Open Food Facts | Looks up packaged foods for review before the user saves a meal or snack. |
| Development and beta preparation | Xcode, Firebase Emulator Suite, Apple TestFlight | Supports regression testing, signed device checks, and preparation for beta distribution. |

The user starts a briefing from the app. The service returns a structured result, which the app checks before displaying and saving it. Users review suggested next steps before adding them to the worksheet. Focus sessions, challenge progress, and food lookup use their own app workflows.

## Engineering challenges

| Challenge | What I did |
| --- | --- |
| Keep generated briefings tied to the actual day | Tested against synthetic worksheets and schedules, including incomplete tasks, completed work, and sparse days. Added checks at the service and client boundaries so the app could handle unusable responses. |
| Keep the previous briefing available when generation fails | Preserved the last successful result and tested the app’s error and retry paths separately. |
| Keep each account’s worksheet data separate | Tested account switching and cross-account access with disposable identities and Firebase emulators. Verified access restrictions as part of the beta release checks. |
| Turn a paper habit into a repeatable digital workflow | Built schedules for recurring worksheet actions and added carry-forward behavior. Tested how those features behave when users revisit earlier days or leave yesterday’s work unfinished. |

## Testing and beta preparation

I paired Swift and backend regression tests with synthetic-data checks in the Firebase Emulator Suite. I used logs and targeted reproductions to distinguish service failures from decoding, presentation, and sync issues. I checked release-signed builds on a physical iPhone and compared Debug and Release behavior for briefing requests and saved responses.

I prepared a TestFlight pilot and validated the signed build and cloud service using disposable test accounts. Those checks covered signup, email verification, access controls, and Morning Briefing generation. Beta readiness was evaluated through these checks and the in-app feedback workflow.

## Intellectual property

© 2026 Tressa Montelli. All rights reserved. This repository is provided for portfolio review and demonstration. The Daily Grind application, source code, and underlying implementation remain proprietary. No open-source license is granted. See the [copyright and permissions notice](NOTICE.md).
