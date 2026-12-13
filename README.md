# One Thing

**Stop planning everything. Start the one thing in 60 seconds.**

One Thing is a tiny anti-procrastination starter, built in one week for the Merry Shipmas online hackathon.

Most to-do apps make procrastination worse: longer lists, more planning, more guilt. One Thing does the opposite. It allows exactly one task at a time.

## How it works

1. Type the thing you have been avoiding.
2. It shrinks it to a concrete first step you can finish in 60 seconds (rule-based shrinking across 22 task types — writing, studying, exercise, housework, messages, code, publishing, social, work reports, design, reading, saving money, admin, planning, waking up, job hunting, health, phone habits, travel, shopping, repairs, language practice — plus a generic fallback; every step is physical and immediately doable), then starts a full-screen 60-second timer.
3. When time is up, it asks one question: done, or one more minute? Completions are recorded locally, and finishing generates a shareable completion card (screenshot or saved PNG) showing what you started and how many 60-second rounds it took.

## Design choices

- No account, no task list, no reminders, no leaderboard, no payments — by design.
- Single static HTML file, zero dependencies, no web fonts: the first screen is usable instantly (built for a ~45-second trial window).
- English-first with Chinese support text. Mobile-first.
- Completion history is stored in the browser's localStorage only.

## Who it's for

People who know exactly what they should do but cannot start. The first users are viewers of the Douyin series 《人生算法》 (Life Algorithm), which asks why young people know what to do yet cannot act. Their completions — not downloads — are the metric that matters.

## Run locally

Open `index.html` in any browser. That's it.

## License

MIT
