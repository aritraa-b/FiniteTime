# FiniteTime

An animated **100-year clock** built from rotating rings for seconds, minutes,
hours, days, months, weekdays and years, with a personal **life countdown**:
enter a year and the clock marks the years you have left and counts down to it,
ticking every second.

**▶ Live demo:** https://aritraa-b.github.io/FiniteTime/

<!-- Add a screenshot or GIF: docs/preview.gif -->

## Features

- Seven concentric clock rings that rotate to the current date and time, taking
  the shortest path at each roll-over
- Month and weekday names in **30 locales** via `Intl.DateTimeFormat`, picked
  from a radial flag menu (defaults to the browser's language)
- Life countdown: calendar-accurate years, days, hours, minutes and seconds
  (leap years included), with years from the chosen year onward greyed out
- Native `<dialog>` modals, no frameworks or build step

## Run locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Built with

HTML · CSS · vanilla JavaScript (`Intl`, `<dialog>`, `requestAnimationFrame`)

## Credits

The rotating-ring clock and the locale flag picker are adapted from a public
CodePen whose original author I have not been able to find again. The design
of the clock is theirs.

My additions: the life countdown, the greyed-out remaining years and the
ticking sound, plus bug fixes (duplicate event handlers, leap-year-accurate
countdown, year validation).

If this is your pen, please [open an issue](https://github.com/aritraa-b/FiniteTime/issues)
and I will credit you properly.
