# PM Newsletter Digest

An agent skill that turns a week of product-management newsletters, podcasts, and videos into one short, skimmable web page.

It collects what your chosen sources published in the last 7 days, curates a handful of picks, adds talking points you can post, and publishes a readable page — then checks that the page works on a phone and on a desktop.

## Who it's for

Product managers and anyone who wants a weekly thought-leadership digest instead of a raw dump of every post.

Drop the skill into an agent that reads `SKILL.md` files (Cursor, Claude Code, Grok Bot, and similar) and tell it you want this week's PM digest.

## What you get

- **Themes.** At most three lines that capture what the week was about, with one key phrase in bold.
- **Up to 4 picks.** Each card has a type chip (article, podcast, or video), a Free or Paid tag, a short summary, a "Why click" line, and a clear button to open the source.
- **Talking points.** Three questions you can post on LinkedIn or elsewhere.
- **A live page.** A mobile-first HTML digest, tested at about 390px and 1280px.
- **A short delivery.** One sentence plus the live link — not a wall of text in chat.

## Example sources

You choose the list. A common starting set:

- [Lenny's Newsletter](https://www.lennysnewsletter.com/) and podcast
- [How I AI](https://www.chatprd.ai/how-i-ai) (Claire Vo)
- [Product Growth](https://www.news.aakashg.com/) (Aakash Gupta)
- [The Product Compass](https://www.productcompass.pm/) (Paweł Huryn)

## How to use it

1. Copy `SKILL.md` into your agent's skills folder, for example:
   - **Cursor:** `.cursor/skills/pm-newsletter-digest/SKILL.md` in a project, or `~/.cursor/skills/pm-newsletter-digest/SKILL.md` for all projects
   - **Claude Code:** `.claude/skills/pm-newsletter-digest/SKILL.md` or `~/.claude/skills/pm-newsletter-digest/SKILL.md`
   - **Grok Bot and similar:** the agent's skills or workflows folder, as a directory named `pm-newsletter-digest` containing `SKILL.md`
2. Ask the agent for this week's PM newsletter digest.
3. The first time, it will ask you to configure the inputs below. After that, you can schedule it to run weekly.

## Inputs to configure (once)

| Input | What to provide |
| --- | --- |
| **Sources** | Newsletters, podcasts, or YouTube channels, with URLs |
| **Brand** | Colors and fonts for the page. If you skip this, the skill uses a calm light palette |
| **Publishing** | Where the page should go (here.now, Vercel, Netlify, GitHub Pages, or a plain HTML file), and whether there is a permanent URL to update each week |
| **Time zone and schedule** | The reader's time zone, plus the day and time if it should run on a routine |

## Guardrails

- Never invents titles, quotes, stats, or URLs.
- Counts the 7-day window in the reader's time zone, and verifies each item's type and access (free, paid, or paid with a free preview).
- For paywalled posts, summarizes only the free preview and tags the item Paid.
- Does not pad a thin week: fewer than four picks is fine.
- Asks before publishing the first time (and before creating a new publishing account). After that, it updates the same permanent URL.
- Does not paste the full digest or raw HTML into chat.

## License

[MIT](LICENSE) © paula-strunz
