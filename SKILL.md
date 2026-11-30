---
name: pm-newsletter-digest
description: >-
  Use this when someone wants a weekly digest of product-management newsletters
  and podcasts (themes, top picks with links, social talking points) published
  as a readable, mobile-friendly web page.
---
# Weekly PM newsletter digest

Turn a week of product-management newsletters and podcasts into one short, skimmable web page: the week's themes, a few hand-picked items worth opening, and talking points for LinkedIn or other social posts. Curate. Don't dump every post.

## Inputs to ask for (once)
- **Sources:** a list of newsletters, podcasts or YouTube channels with their URLs. Example set: Lenny's Newsletter and Podcast, How I AI (Claire Vo), Product Growth (Aakash Gupta), The Product Compass (Paweł Huryn).
- **Brand:** the colors and fonts to use. If none are given, use a calm light palette.
- **Publishing:** where the page goes, such as here.now, Vercel, Netlify, GitHub Pages or a plain HTML file. Ask whether there's a permanent URL to update each week.
- **Time zone, plus the day and time** of the weekly run if it should be scheduled.

## Steps
1. **Collect.** For each source, check its RSS feed first. If it has none, use the archive or episode list page, then open each item. Keep only items from the last 7 days, counted in the reader's time zone. On each item's page, confirm its real title, date, type (article, podcast or video) and access: free, paid, or paid with a free preview. Never invent titles, quotes, stats or URLs. If the full text is paywalled, summarize only the free preview, tag the item Paid, and never guess at the rest. If a source has nothing new, say so in one short line.
2. **Curate.** Pick at most 4 items that carry a real idea, and drop promos, listicles and recaps. In a thin week, show fewer picks rather than padding. Write at most 3 theme lines, plus 3 talking points about what PMs are questioning right now.
3. **Build** one page (HTML, CSS and optional JS) with this structure, from top to bottom:
   - A header with the week's date range.
   - A "This week in 3 lines" box: one line per theme, with one key phrase in bold.
   - An optional one-sentence mantra.
   - A small sticky menu.
   - **Picks.** Each card has a type chip (📝 Article, 🎧 Podcast or 🎥 Video), a Free or Paid tag, a bold title, and a grey meta line (author, publication, date). Under that go a 2–3 sentence summary in regular weight, a "Why click" line, and an explicit button ("Read the article", "Listen to the episode" or "Watch the episode").
   - **Talk about this.** 3 numbered questions to post about.
   - **Also out this week.** A short list of other items.
4. **Publish.** If publishing needs a login or a new account, ask the user first. Publish only after the user says yes the first time. After that, update the same permanent URL each week.
5. **Test** the live page in a real browser at phone width (about 390px) and desktop width (about 1280px). Check that nothing scrolls sideways, fonts load, buttons are at least 44px tall, and all content stays visible with JavaScript off. Fix any problem and republish.
6. **Deliver** one short sentence plus the live link. Don't paste the digest into chat or send raw HTML.

## Readability rules
These make the page easy for skimmers, including readers with ADHD.
- Light background, high contrast, body text around 18px with generous line height, a max width of about 42rem, and plenty of white space. Design for phones first.
- Bold only headings, item titles, one key phrase per theme, and buttons. Keep body text in regular weight.
- At most 3 themes, 4 picks and 3 talking points.
- Motion: at most one gentle fade-in that plays once. No scroll-pinning, scrubbing, infinite loops, or content that hides when the reader scrolls back up. Respect `prefers-reduced-motion`, and never let content stay hidden if scripts fail.

## Done when
- [ ] Every item's date is inside the 7-day window and its type and access tag are verified.
- [ ] Every link opens the right page.
- [ ] The page is tested at 390px and 1280px with no issues left.
- [ ] The live link is sent to the user in one short message.

## Scheduling
To run the digest weekly, set up a recurring job (a routine or cron) that runs these steps, updates the same permanent URL and sends the link.
