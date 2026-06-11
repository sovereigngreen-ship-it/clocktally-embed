# ClockTally — Free Embeddable Time Card Calculator

Add a full **time card calculator** to your own website with one line of HTML — free, no
account, no cost. It handles weekly and bi-weekly periods, multiple in/out pairs per day for
split shifts, unpaid breaks, daily and weekly overtime plus double time, punch rounding
(including the 7-minute rule), decimal **and** h:mm totals, and gross pay from an hourly rate.

Everything runs entirely in the visitor's browser — **nothing they type passes through your
site or ours**. There is no tracking of their entries, no signup, and no backend call.

🔗 **Tool:** <https://clocktally.com>
📋 **Embed page (copy-paste UI + live preview):** <https://clocktally.com/embed/>

---

## Quick start

Paste this wherever you want the calculator to appear — WordPress, Webflow, Squarespace,
Ghost, or hand-coded HTML all work:

```html
<iframe
  src="https://clocktally.com/embed/time-card-calculator/"
  title="Free Time Card Calculator by ClockTally"
  width="100%" height="900" loading="lazy"
  style="border:1px solid #d9e1e8;border-radius:8px;max-width:760px;width:100%;">
</iframe>
```

That's it — the calculator is now live on your page.

## Optional: auto-resize to fit

The calculator grows as rows and totals are added. If you'd like the iframe to resize itself
to fit (no inner scrollbar), add this small script anywhere on the same page. The embed posts
its height with a `clocktally:embed-height` message:

```html
<script>
window.addEventListener("message", function (e) {
  if (e.data && e.data.type === "clocktally:embed-height") {
    var f = document.querySelector('iframe[src*="clocktally.com/embed"]');
    if (f) f.style.height = e.data.height + "px";
  }
});
</script>
```

A complete working page is in [`example.html`](./example.html) — open it in any browser.

## Features

- Weekly or bi-weekly pay periods
- Multiple clock-in/clock-out pairs per day (split shifts)
- Unpaid break deduction
- Configurable daily/weekly overtime + double-time thresholds
- Punch rounding: nearest 5, 6, or 15 minutes (the 7-minute rule), in nearest/up/down modes
- Totals in both `h:mm` and decimal hours
- Gross pay from an hourly rate
- Print / save-as-PDF
- 100% client-side — no account, no data upload

## Usage & attribution

- **Free** on any website, commercial or personal.
- Please keep the small *"Free time card calculator by ClockTally"* credit link that appears
  under the tool — that is the only thing asked in return.
- Everything runs in the visitor's browser; no data passes through your site or ClockTally's.

Questions, or want a custom version? Email **hello@clocktally.com**.

## License

[MIT](./LICENSE) for the snippets and example in this repository. The hosted calculator at
clocktally.com is a free service provided by ClockTally.
