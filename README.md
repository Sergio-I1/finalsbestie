# Finals Bestie

**"What grade are you shooting for, bestie?"**

Finals Bestie is a free web app for college students. It does two things:

1. **What do I need on my final?** Pick the grade you want (A, B, C, D, or any %). Then type your current grade from Canvas and how much the final is worth. It tells you the exact score you need, and shows what you'd need for every letter grade. If your syllabus breaks the grade into parts (homework 20%, exams 40%, final 30%...), you can enter each part instead. Paste the grading section of your syllabus and it finds the weights for you.
2. **Syllabus → calendar.** Drop in your syllabus (PDF or text), and it finds the exam, quiz, homework and final dates. Add your class times, and it makes weekly repeating class events that skip spring break. Then export to:
   - a `.ics` file (works with Google Calendar, Outlook and Apple Calendar)
   - Google Calendar or Outlook links, one event at a time
   - a PDF list of every class, date, and what you need on each final

Your data stays in your browser (localStorage). Nothing is uploaded to any server, and there's no account and no cost.

## The math

```
needed on final = (goal − current × (1 − final weight)) ÷ final weight
```

Example: you have 86.4%, the final is 25%, and you want a 90 → (90 − 86.4 × 0.75) ÷ 0.25 = **100.8%**. Close, but not on the final alone!

In "by category" mode, your current grade is the weighted average of the parts that have been graded, and the final's share is its weight out of everything graded so far plus the final.

Some classes have extra rules (the final replaces your lowest exam, you must pass the final, curves). Check your syllabus.

## AI syllabus reading

When the page is opened inside Claude, it shows a **"Read it with Claude"** button that reads the syllabus (even a photo), pulls out the dates, meeting times and grade weights, and can add events straight to a connected Google Calendar or Outlook. On GitHub Pages it uses a free built-in date and weight finder instead, so it never costs anything.

## Themes

Five looks, picked on the **Style** tab: Midnight (dark blue), Blush (light pink), Sky (cyan / light blue), Graphite (dark grey / black) and Silver. Each one is a soft blended colour background with glassy cards, like a modern school or PTA site.

## Put it on your phone

- **Right now, free:** open the site in Safari → Share → **Add to Home Screen**. It opens full-screen like an app, with its own icon.
- **Apple App Store:** this repo is set up for [Capacitor](https://capacitorjs.com), which wraps the web app in a real iOS app. You need a Mac with Xcode and an Apple Developer account.
  1. `npm install`
  2. `npm run ios:add` (first time only; after changes use `npm run ios:sync`)
  3. `npm run ios:open`, which opens Xcode. Pick your team, set the app icon from `icon-1024.png`, then Product → Archive → Distribute to App Store Connect.
  4. In App Store Connect, add screenshots, a description and a privacy note ("Data not collected"), then submit for review.

## Run it

It's one file. Open `index.html` in a browser, or use the GitHub Pages link.

## Credits

Built by Sergio Ibarra with help from Claude (Anthropic). Uses [PDF.js](https://mozilla.github.io/pdf.js/) and [jsPDF](https://github.com/parallax/jsPDF).
