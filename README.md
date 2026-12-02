# library-hours

A 16:9 digital-signage board showing today's NC State University Libraries hours. It uses the same look as the [eboards](https://github.com/dnwoodbury/eboards) academic calendar board.

## What it shows

- **Studios** (left): Digital Media Lab, Gaming and Virtual Reality Studio, Makerspace, Lenovo Gaming and Esports Lab and Maker Studio, each with Open / Closed status, today's hours and when it next opens or closes. Edit the `STUDIOS` list in `index.html` to change which spaces appear, and `NAME_OVERRIDES` to rename a space.
- **Up Next:** the next space to open or close today.
- **Today's Hours** (right): every library and service, grouped by library, color-coded as open, opening/closing within an hour, closed, or by appointment.

Open/closed status updates every 30 seconds. Hours are re-downloaded every 5 minutes.

## Where the hours come from

The data comes from the library's hours feed, `https://www.lib.ncsu.edu/api/hours/everything.json`. The library server doesn't allow other websites to read that feed directly, so the GitHub Action in `.github/workflows/deploy.yml` downloads a copy every 15 minutes and publishes it next to the page as `hours.json`.

## Setup (one time)

In the repo's **Settings → Pages**, set **Source** to **GitHub Actions**. The board will then be at `https://dnwoodbury.github.io/library-hours/`.

## Options (add to the URL)

| Option | Example | What it does |
| --- | --- | --- |
| `sample` | `?sample=1` | Uses the saved sample data in `sample-hours.json` |
| `now` | `?now=2026-12-02T19:30` | Shows the board as if it were that time (for testing) |

Space codes (for `STUDIOS` and `NAME_OVERRIDES`): `hill/general`, `hill/digital-media-lab`, `hill/makerspace`, `hill/vr-studio`, `hill/innovation-studio`, `hill/special-collections`, `hill/hill-beans-cafe`, `hunt/general`, `hunt/maker-studio`, `hunt/digital-media-services`, `hunt/gaming-esports-lab`, `hunt/ask-us-services`, `hunt/common-grounds`, `design/general`, `natural-resources/general`, `natural-resources/elements-cafe`, `vetmed/general`, `library/chat`.
