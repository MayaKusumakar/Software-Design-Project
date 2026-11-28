# App Store listing: Maybe Calendar 1.0

Everything to paste into App Store Connect, field by field. Character limits are Apple's, and every field here fits.

## App information

| Field | Value |
| --- | --- |
| Name (30) | Maybe Calendar |
| Backup names if it's taken | Maybe Calendar: Free Time · Maybe Calendar – Plan Maybes |
| Subtitle (30) | Make time for what you want |
| Bundle ID | com.mayakusumakar.maybecalendar |
| SKU (any unique text) | maybecalendar-ios |
| Primary category | Productivity |
| Secondary category | Lifestyle |
| Price | Free |
| Copyright | 2026 Maya Kusumakar |
| Privacy Policy URL | Link to `AppStore/privacy-policy.md` on GitHub (repo must be public) |
| Support URL | https://github.com/MayaKusumakar/Software-Design-Project |

## Promotional text (170)
Your free time, filled with things you actually want to do. Save ideas without a date, and Maybe Calendar suggests them when a gap in your day opens up.

## Description (4000)
Maybe Calendar is a calendar for the plans you've committed to and the ones you might do. It also helps you make time for the things you keep meaning to get to.

FREE TIME, FILLED FOR YOU
Save ideas with no date attached: try the new ramen place, practice guitar, hike that trail. Maybe Calendar finds the open gaps in your day and suggests ideas that fit, right on the timeline. Tap + to add one, or tap it to see every option for that free time.

PLANS AND MAYBES
Confirmed plans are solid. Maybes are see-through with a dashed border, so you can see what's set and what's still open. Commit to a maybe with one tap. Hide all maybes when you only want to see what's certain.

SUGGESTIONS THAT MAKE SENSE
• Only real free time between 8 AM and 10 PM, never time that has already passed
• Only ideas that fit the gap and the time of day you set for them
• Your own ideas come first
• Learns the free-time things you do often, like an evening walk, and never suggests classes, work or meetings
• A few new ideas related to what you like, such as other outdoor activities if you save a hike
• Say "Not now" and it waits before suggesting that again

EASY TO CHANGE
• Press and hold a plan to drag it to a new time
• Drag its bottom edge to make it longer or shorter
• Drag an idea from the tray onto the day
• Undo a one-tap add
• Move a plan back to your ideas if it doesn't work out

PRIVATE BY DESIGN
No account, no ads and no tracking. Everything stays on your iPhone, and suggestions are worked out on the device.

## Keywords (100)
planner,schedule,free time,ideas,tentative,plans,habits,suggestions,student,agenda,bucket list

## Screenshots
App Store Connect requires **iPhone with Dynamic Island (medium display)**. Upload the 1206 × 2622 set from `AppStore/screenshots/medium-display/` there, in the order below. Apple scales them for the other iPhone sizes.

The 1320 × 2868 set in `AppStore/screenshots/` is for the optional **iPhone with Dynamic Island (large display)** slot, if App Store Connect shows it. It gives Pro Max phones full-resolution images.

- **iPad, Apple Watch:** not needed. The app is iPhone only and has no Watch app.
- **iPhone Duo:** optional for now. Apple will require Duo screenshots from April 2027 for apps built with the iOS 27.1 SDK or later.

All screenshots are PNGs with no alpha channel, which Apple requires.

1. `1-day.png`: a day with plans, maybes and suggestions in the free time
2. `2-free-time.png`: every option for one free gap
3. `3-ideas-tray.png`: the ideas tray, showing where each idea fits
4. `4-month.png`: the month view
5. `5-ideas.png`: the Ideas list

## Header and Search Results artwork (optional)
On the version page, open **App Previews and Screenshots → Header and Search Results** and upload from `AppStore/creative/`:

| Tab | File | Size |
| --- | --- | --- |
| Header | `header.png` | 3840 × 1646 (21:9) |
| Search Results | `search.png` | 3840 × 2560 (3:2) |

Both are PNGs with no transparency. The headline ("Plans, maybes, and everything in between") and the day card sit inside Apple's art safe area for each size, so they stay fully visible however the App Store crops the image. The shapes around them are decoration and may be cropped. If App Store Connect offers "Use header asset in search results", leave it off so search uses its own image. These placements show on iOS 27 and later.

The artwork follows Apple's creative asset rules: a short phrase, suitable for 4+, no prices, URLs, awards or Apple devices, and no SF Symbols or emoji (the icons are drawn by hand). The text is English, so add localized versions if the app adds languages.

## Age rating
Answer **None** or **No** to every question. The app has no user-generated content shared with others, no messaging, no web browsing, no ads and no purchases. The result should be **4+**.

## App Privacy
Choose **"No, we do not collect data from this app"**. The label will read **Data Not Collected**. This matches the privacy manifest in the app (`PrivacyInfo.xcprivacy`).

## Export compliance
Already answered in the build (`ITSAppUsesNonExemptEncryption = NO`), so App Store Connect won't ask.

## App Review information
- **Sign-in required:** No
- **Contact:** your name, phone and email (only Apple sees these)
- **Notes:** paste the text below. It answers the six questions App Review asked for (Guideline 2.1, Information Needed). Fill in the three placeholders in part 1 first. It is about 2,600 characters; the limit is 4,000.

```text
1. SCREEN RECORDING
Link: [PASTE LINK HERE]
Recorded on [iPhone model] with iOS [version]. It begins at the Home Screen, launches the app and shows the typical flow. The app has no accounts, no content shared between users and no paid content, so there are no login, account deletion, reporting or purchase flows.

2. PURPOSE AND AUDIENCE
Maybe Calendar is a personal calendar for the plans you've committed to and the ones you might do. Regular calendars only hold commitments, so tentative plans and "someday" activities get forgotten, or they block off time that may be needed for something else. Maybe Calendar keeps maybes on a separate see-through layer that can be shown or hidden, keeps a list of ideas with no date, and suggests those ideas in the free gaps of the day. It is for anyone who manages their own schedule, such as students and busy people, who wants to keep track of possible plans and make time for things they want to do.

3. HOW TO USE IT
No account, login or sample files are needed. The app opens to an empty calendar, and all data stays on the device.
- Add a plan: on the Calendar tab, tap an empty time. Under "Is this happening for sure?" choose Confirmed (solid block) or Potential (a maybe: see-through with a dashed border), then tap Save.
- Add ideas: open the "Your ideas" tray at the bottom of the calendar and tap a starter idea, or open the Ideas tab, type an idea (for example "Go for a walk") and tap Add.
- Smart Suggestions: on the Calendar tab, yellow dotted blocks appear in free time between 8 AM and 10 PM that hasn't passed yet. Late in the day, swipe to tomorrow. Tap + on a suggestion to add it as a maybe, or tap the block to see every option for that free time.
- Commit to a maybe: tap + on a dashed plan. It turns solid.
- Show or hide maybes: tap the eye button.
- Move or resize: press and hold a plan, then drag it. Drag its bottom edge to change its length.
- Schedule an idea: drag an idea from the tray onto a time.
- Month and year views: tap the month name.

4. EXTERNAL SERVICES
None. The app makes no network requests and uses no third-party services or SDKs: no data providers, authentication, payments, analytics, ads or AI services. It uses only Apple frameworks (SwiftUI, Foundation, TipKit). Suggestions are worked out on the device from the user's own ideas and plans.

5. REGIONAL DIFFERENCES
None. The app works the same in every region where it is available. It is in English.

6. REGULATED INDUSTRY OR THIRD-PARTY MATERIAL
Not applicable. The app is not in a regulated industry and contains no protected third-party material.
```

### Screen recording for App Review
App Review asked for a recording made on a physical iPhone running the latest iOS. It must start with launching the app.

1. Install the submitted build on your iPhone with TestFlight (internal testing), or run it from Xcode.
2. Update the iPhone to the latest iOS and turn on Do Not Disturb, so no notifications appear in the video.
3. Start Screen Recording from Control Center on the Home Screen, then open the app.
4. Show: the empty calendar, adding a confirmed plan, adding a potential plan, adding ideas, a suggestion appearing in free time and adding it with +, tapping a suggestion to see all options, committing to a maybe, hiding and showing maybes, dragging a plan, dragging an idea from the tray, and the month view. Record before about 8 PM so today still has free time for suggestions.
5. Upload the video with a share link that works without signing in (iCloud Drive or Google Drive set to "anyone with the link", or an unlisted YouTube video) and paste the link into part 1 of the notes.

## Version
1.0 (build 1). For each new upload, raise the build number in Xcode (target → General → Build).
