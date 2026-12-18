# mooncrier jobs widget: tester

Live local jobs from [mooncrier](https://mooncrier.com) on any website, new every morning at 6. Copy a line, paste it into your page, and the jobs keep themselves up to date.

**See it live:** https://madagon.github.io/mooncrier-widget-tester/

## Quick start

A city's newest jobs:

```html
<script async src="https://mooncrier.com/widget.js" data-paper="london"></script>
```

Only care and health jobs in New York:

```html
<script async src="https://mooncrier.com/widget.js" data-paper="new-york" data-sections="care"></script>
```

One narrow column, for a slim sidebar, in a window that scrolls:

```html
<script async src="https://mooncrier.com/widget.js" data-paper="glasgow" data-columns="1" data-height="520"></script>
```

To show only your own company's jobs on your careers page, get your line, with its key, at [mooncrier.com/widget](https://mooncrier.com/widget). One email to an address at your company's domain turns it on.

## Sample pages

The widget inside made-up sites:

- [A careers page, jobs only on mooncrier](https://madagon.github.io/mooncrier-widget-tester/careers.html): the widget is the company's whole job list.
- [A careers page with its own list](https://madagon.github.io/mooncrier-widget-tester/careers-sidebar.html): the company's own list, and the widget one column wide at its side.
- [A hiring box on a home page](https://madagon.github.io/mooncrier-widget-tester/careers-home.html): two columns, rounded, and gone by itself when no job is open.
- [A careers page among local jobs](https://madagon.github.io/mooncrier-widget-tester/careers-around.html): the company's jobs circled in red among other jobs nearby.
- [A local news site](https://madagon.github.io/mooncrier-widget-tester/local-news.html): jobs near you in the sidebar, in a window that scrolls.
- [A college careers office](https://madagon.github.io/mooncrier-widget-tester/college.html): part-time jobs for students, on a dark site.

## Settings

| Setting | What it does |
|---|---|
| `data-paper="london"` | Which city's jobs to show, as in its address on mooncrier (mooncrier.com/e/london). |
| `data-sections="kitchen,retail"` | Only jobs in these sections. All sections without it. |
| `data-theme="dark"` | Dark, or `"auto"` to follow each visitor's device. Light without it. |
| `data-columns="3"` | At most this many columns. Fewer on small screens. |
| `data-height="600"` | A fixed-height window that scrolls inside. Without it, the widget grows to fit. |
| `data-surroundings="off"` | No cut-off neighbouring ads around the window. |
| `data-corners="rounded"` | Rounded corners. Square without it. |
| `data-border="none"` | No line round the widget. A thin line without it. |
| `data-empty="hide"` | With no open jobs, the widget takes no room on your page. |

## About

mooncrier has free local job listings for the UK, Ireland, the US, Canada, Australia and New Zealand, new in each city every morning at 6. The examples here are free to copy.
