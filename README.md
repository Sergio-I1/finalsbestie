# Finals Bestie

![Finals Bestie](banner.jpg)

**"What grade are you shooting for, bestie?"**

Finals Bestie is a free web app for college students. It does two things:

1. **What do I need on my final?** Pick the grade you want (A, B, C, D, or any %). Then type your current grade from Canvas and how much the final is worth. It tells you the exact score you need, and shows what you'd need for every letter grade. If your syllabus breaks the grade into parts (homework 20%, exams 40%, final 30%...), you can enter each part instead. Paste the grading section of your syllabus and it finds the weights for you.
2. **Finals week calendar.** Tell it how many classes you're taking, then drop each class's syllabus into its own slot (or add each final by hand). It finds the date, time and room. It shows your finals in an Outlook-style week view: times down the left side, and each exam box as tall as the exam is long, with the score you need on it. Then export to:
   - a `.ics` file (works with Google Calendar, Outlook and Apple Calendar)
   - Google Calendar or Outlook links
   - a PDF of your finals and what you need on each one

Your data stays in your browser (localStorage). Nothing is uploaded to any server, and there's no account and no cost.

## The math

```
needed on final = (goal − current × (1 − final weight)) ÷ final weight
```

Example: you have 86.4%, the final is 25%, and you want a 90 → (90 − 86.4 × 0.75) ÷ 0.25 = **100.8%**. Close, but not on the final alone!

In "by category" mode, your current grade is the weighted average of the parts that have been graded, and the final's share is its weight out of everything graded so far plus the final.

Some classes have extra rules (the final replaces your lowest exam, you must pass the final, curves). Check your syllabus.

## AI syllabus reading

When the page is opened inside Claude, it shows a **"Read it with Claude"** button that reads the syllabus (even a photo), pulls out the dates, meeting times and grade weights, and can add events straight to a connected Google Calendar or Outlook. On GitHub Pages it uses free tools that run on your own phone instead: a built-in finder for dates and grade weights, and [Tesseract.js](https://tesseract.projectnaptha.com/) to read text out of photos. So it never costs anything.

## Themes

A cozy, lofi-study look: cream paper, soft pastels and warm ink outlines. Six themes on the **Style** tab: Cozy (default), Midnight, Blush, Sky, Graphite and Silver. Pull down from the top of the screen to meet the panda: its face changes the farther you pull, and if you pull too far it falls and pops back up.

## Put it on your phone

- **Right now, free:** open the site in Safari → Share → **Add to Home Screen**.
- **iPhone app (TestFlight → App Store):** the `ios/` folder is a real iOS app (Capacitor 8, Swift Package Manager). GitHub Actions builds it on a **macOS 26** runner with the **newest stable Xcode** and uploads it to TestFlight, so no Mac is needed. Apple has required Xcode 26 / the iOS 26 SDK for uploads since April 28, 2026.

### One-time setup (about 10 minutes)
1. **Register the app ID:** [developer.apple.com → Identifiers](https://developer.apple.com/account/resources/identifiers/list) → **+** → App IDs → App → Bundle ID (explicit): `io.github.sergioi1.finalsbestie`, description "Finals Bestie".
2. **Create the app:** [App Store Connect → Apps](https://appstoreconnect.apple.com/apps) → **+** → New App → iOS, name **Finals Bestie**, pick that bundle ID, SKU `finalsbestie`.
3. **Make an API key:** App Store Connect → Users and Access → Integrations → App Store Connect API → **+**, role **Admin** (so it can make the signing certificate). Download the `.p8` file (you only get one chance) and note the **Key ID** and **Issuer ID**.
4. **Add 4 secrets to this repo:** GitHub → Settings → Secrets and variables → Actions → New repository secret:
   - `APPLE_TEAM_ID`: your Team ID (developer.apple.com → Membership details)
   - `ASC_KEY_ID`: the Key ID
   - `ASC_ISSUER_ID`: the Issuer ID
   - `ASC_KEY_P8`: open the `.p8` file in a text editor and paste all of it
5. **Build:** GitHub → Actions → **TestFlight** → Run workflow. After that, every push to `main` that changes the app makes a new build.
6. **Test it:** when the build finishes processing, App Store Connect → your app → TestFlight → add yourself to an internal testing group, then install it with the TestFlight app on your iPhone.

### Building on a Mac instead
`npm install`, `npm run ios:sync`, `npm run ios:open`, then in Xcode pick your team and use Product → Archive.

## Run it

It's one file. Open `index.html` in a browser, or use the GitHub Pages link.

## Credits

Built by Sergio Ibarra with help from Claude (Anthropic). Uses [PDF.js](https://mozilla.github.io/pdf.js/) and [jsPDF](https://github.com/parallax/jsPDF).
