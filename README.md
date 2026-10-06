# Advisor Locator Prototype

A prototype of a financial-advisor search experience: find an advisor or office, compare results as a list or a live map, read a profile, send an inquiry, and save favorites.

**Live demo:** https://mbretz.github.io/advisor-locator-prototype/

It uses mock data and a spoofed sign-in, with no backend. Open the "prototype" tray at the bottom of any page for what it deliberately leaves out compared with a real application.

## Routes

| Route                  | What it shows                                                        |
| ---------------------- | -------------------------------------------------------------------- |
| `/`                    | Landing page with the advisor search module                          |
| `/search`              | Results as a list, a live map, or both side by side                  |
| `/advisor/:id`         | Advisor profile, with a "New Client Inquiry" form                    |
| `/branch/:id`          | Office profile and the advisors based there                          |
| `/advisor/:id/inquiry` | Dedicated inquiry page on small screens                              |
| `/favorites`           | Saved-advisor comparator (a Dialog on desktop, a carousel on mobile) |

## Running it

```bash
pnpm install
pnpm --filter locator dev
```

Build for GitHub Pages with `BASE_PATH=/advisor-locator-prototype/ pnpm --filter locator build`. The deploy workflow does this on every push to `main`, and copies `index.html` to `404.html` so deep links and refreshes still load the app.

## Notes

- The site asks search engines not to index it (a `noindex` meta tag), so it won't turn up in search results.
- Best viewed in a current Chromium browser (Chrome or Edge), which is what it was built and tested in. It uses cutting-edge web features, such as the View Transitions API for page transitions and `interpolate-size` for animating to intrinsic sizes, and support for them elsewhere is uneven, so other browsers may show instant changes in place of the animations.

## Stack

Vite, React 19, React Router, Tailwind v4, Radix UI Primitives and MapLibre GL. The UI is built from a small component library and a set of design tokens that live alongside the app in `packages/`.
