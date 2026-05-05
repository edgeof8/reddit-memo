# reddit-memo

**Export any Reddit thread to clean Markdown with one click.**

Post body, nested comments, scores, and subreddit — captured as structured Markdown with YAML frontmatter. Works on new Reddit and old Reddit.

---

## The Problem

Reddit is full of genuinely useful information: expert answers, field reports, community knowledge that exists nowhere else on the internet.

It's also trapped in Reddit's UI, with no export, no clean copy, no way to save a thread to your notes without losing all the structure.

`reddit-memo` fixes that.

---

## Install (10 seconds)

**Easiest:** Go to [edgeof8.github.io/reddit-memo](https://edgeof8.github.io/reddit-memo) and drag the button to your bookmarks bar.

**Manual:**

1. Show your bookmarks bar (`Ctrl+Shift+B` / `Cmd+Shift+B`)
2. Right-click the bar → **Add bookmark**
3. Name it `reddit-memo`
4. Paste the code below into the **URL** field and save

```
javascript:(function(){var s=document.createElement('script');s.src='https://edgeof8.github.io/reddit-memo/reddit-memo.js?v='+Date.now();document.body.appendChild(s);})();
```

---

## How to Use

1. Open any Reddit thread
2. Scroll down to load the comments you want
3. Click `reddit-memo`
4. Paste into Obsidian, Notion, or your AI tool of choice

A toast confirms how many comments were captured.

---

## Output Format

```markdown
---
title: "What's the most counterintuitive thing you've learned from experience?"
subreddit: r/AskReddit
author: u/throwaway_99182
score: 47832
source: "https://reddit.com/r/AskReddit/comments/..."
clipped: 2026-05-05
---

# What's the most counterintuitive thing you've learned from experience?

**u/throwaway_99182**  ·  47832 points

---

## Comments

**u/practical_engineer** · 18421 pts

The faster you admit you don't know something, the faster
you actually learn it. Most people spend enormous energy
pretending to understand things they don't.

  **u/grizzled_PM** · 4201 pts

  This is especially true in meetings. "I don't know, let
  me find out" is a superpower most people never use.

    **u/intern2026** · 891 pts

    Taking notes on this thread for my first job next month.
```

---

## Supported Reddit Variants

| Variant | Detection |
|---|---|
| New Reddit | `shreddit-post`, `[data-testid="post-container"]` |
| Old Reddit (`old.reddit.com`) | `.thing.link`, `.thing.comment` |
| Fallback | `[data-testid="comment"]` |

Detection is automatic — no configuration needed.

---

## Notes

- **Scroll first** — Reddit loads comments lazily. Scroll down to load the comments you want captured before clicking.
- **Nested replies** — depth is preserved with 2-space indentation per level. Deep threads stay readable.
- **Deleted comments skipped** — `[deleted]` and `[removed]` entries are excluded from output.
- **Text posts only** — post body is captured for text posts. Link posts capture the title and metadata only.
- **Privacy** — runs entirely in your browser. Nothing is sent anywhere.
- **Only works on reddit.com** — clicking on any other site shows an error toast.

---

## Part of Edge Toolkit

`reddit-memo` is one of 14 tools in [Edge Toolkit](https://edgeof8.github.io) — zero-install bookmarklets for researchers, writers, and power users.

---

## License

MIT © edgeof8
