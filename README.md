# BioCity

An app that helps people make their yards more biodiverse. They scan the yard, AI identifies the plants, and the app suggests new native and pollinator-friendly plants to add. It also shows local plant shops and has libraries of local plants and pollinators.

## Status (2026-11-05)

**Stage: clickable prototype only.** None of the real app has been built yet.

- `prototype/index.html` is one self-contained HTML/JS file with mock data. It has no build step.
- Run it locally by opening `prototype/index.html` in a browser.
- **Live:** https://bob-squad-biocity.netlify.app (Netlify project `bob-squad-biocity`).
- `netlify.toml` publishes the `prototype/` folder as a static site with no build step.
- **Deploys are manual on purpose:** run `netlify deploy --prod` from the repo root. Pushing to GitHub does not redeploy, and the owner does not want GitHub linked to Netlify.
- **Look (2026-11-05):** a soft green garden theme in light and dark, adopted from another Claude session's version (see "Other versions" under Reference data). It uses Fredoka for headings and Nunito for body text, pill-shaped buttons and cards with chunky offset shadows, pastel tiles, faint color blobs in the page background, a round logo, a plant-pot mascot with a face, and floating emojis on the welcome, zip, account and Home pages. It replaced the multicolor sky look, which had a cartoon sky, sun, clouds and hills, and colored headers for each section.
- **To do checklists (2026-12-05):** A **To do** tab (signed in only, in the sidebar and phone bar) lists every project's checklist. Each project in My Yard has its checklist under it. Home no longer lists recent projects or checklists: remove each invasive plant found, plant the top suggestion in up to 3 categories, and, if any plant found has no close-up photo, finish the pictures. Ticks are saved per project as `pr.done`. `todos(p)` builds the list and `todoList(p)` draws it. A **Done** button at the lower right hides the list (`pr.todoHidden`) and becomes **Keep working on it**, which brings back the list with its ticks as they were. Not browser-tested yet.
- **Yards near me removed (2026-12-05):** the page, its nav item and Home tile, the Opt in switch and the `NEARBY` data are gone.
- **Demo mode (2026-11-06):** a "▶ Watch a demo" button on the welcome page and Home starts a guided tour. Each tap anywhere on the page (or Space, Enter or →) moves a highlighted cursor to the next thing and clicks it, about 25 taps from welcome through a full scan, the suggested plants and Shops. It no longer visits the libraries. Stop or Esc ends it, and the app goes back to exactly how it was; nothing from the demo is saved.
- **More information (2026-12-16):** the welcome page has a "More information" link under "Watch a demo" that opens an About page (`V.about`, `ACT.about`) with a "Why is BioCity different?" slide whose text fades in word by word.
- **Questions tile (2026-12-16):** Home has a "Questions" tile that opens an FAQ page (`V.questions`, `FAQ`) with tap-to-open answers. It is also the last item in the sidebar and tab bar (`navList`). The search bar above the FAQ (`askAI`, `askCard`) calls the Anthropic API straight from the browser with `claude-sonnet-5-5` and the web search tool, and shows a short answer, a "More detailed explanation" toggle and source links. The user pastes their own API key, which is stored in `localStorage` under `biocity.apikey`; this is for testing only and must not ship to a shared deploy. With no key it falls back to the closest FAQ match (`askMatch`). Untested against the live API.
- **QR code (2026-11-06):** a card at the bottom of Home shows a QR code and link to the live site, for opening BioCity on a phone. The code is a fixed inline SVG (`QR`, generated for `SITE`); if the URL changes, it must be regenerated.
- **Skip the zip (2026-11-25):** the first-use zip prompt has a **Skip for now** button that goes straight to Home. Guests also get a **Sign in or create an account** button below it. The skip is saved (`D.skipZip`), so later visits open on Home too. With no zip, the Home header chip and the sidebar say "Add zip code", Shops is titled "Shops near you", and the region label falls back to Northeast.
- **Favicon (2026-11-25):** the BioCity logo, as an inline SVG data URI in `<head>` with the light-mode colors baked in. If `logo()` changes, update it too.
- **How it was checked:**
  - 2026-11-25, skip zip: a Playwright script went welcome → Next → Skip for now → Home, reloaded and landed on Home again, and opened Shops, with no JS errors.
  - 2026-11-06, demo mode: a Playwright script tapped through the whole demo at 390px and 1440px with no JS errors, and checked that Stop, Esc and the end of the demo all restore the signed-in account, zip and page, with nothing written to `localStorage`.
  - 2026-11-05, after the soft green look: the inline script passes `node --check`. A Playwright script went from welcome to zip, Home, Plants, Shops and the first quiz question as a guest, in both modes at 390px and 1440px. It had no JS errors and no sideways scrolling. Not every page was checked.
  - The inline script passes `node --check`.
  - Home, a project page and Shops were screenshotted in dark mode at 390px and 1440px wide; none of them scrolled sideways.
  - 2026-10-25: a Playwright click-through (guest scan → sign up → Yards near me → libraries) at 390px and 1440px had no JS errors and no sideways scrolling. All Wikimedia photo URLs returned 200.
  - 2026-11-01, by browser script (signed in):
    - A full run from the first quiz question to a saved project had no JS errors, and the answers were saved.
    - 12,288 quiz answer combinations all returned at least one plant. Plants that matched directly fit the answers.
    - Back navigation through the quiz, sample photos changing on each tap, the dark/light choice surviving a reload, and the Nearby tab at 390px and 320px all worked.
    - All newly added Wikimedia photo URLs returned 200.
  - 2026-11-01, by screenshot: the current look was checked on Home, Plant Library, the quiz and other main pages, in both modes at 390px and at desktop widths up to 2560px. Not every page was checked in every mode or width. Home was also seen at 560px and 800px.
  - 2026-11-01, by calculation: theme text colors on solid backgrounds meet 4.5:1 contrast. Text over the sun or moon was only judged by eye, and an error message on the lowest part of a night cloud falls just short at 4.46:1.
  - Not yet checked: the quiz as a guest, sign-up in the current version, most pages at tablet widths (560–960px), and a full click-through on a real phone.

### Open items
**Decisions for the owner**
- **Home button:** it is now last in the desktop sidebar. Confirm that's what was meant, or give it more space under the logo instead.
- **Sample yard photos:** they show different gardens, not one yard from different angles. Keep them, or supply photos of one yard.
- **`CLAUDE.md`:** consider adding a rule to check visual changes in both modes at phone and desktop widths.

**Known limits**
- At 320px wide, the Pollinators label sits tight against Plants in the phone bar.
- The time question uses water needs as a stand-in, and the wildlife matches rely on placeholder data. See "What's mocked" below.
- About 10% of quiz answer combinations have no exact match because the plant list is small, so the app widens the search.

**To reconcile with `data/Biocity.html`** (features it has that this prototype doesn't; not started)
- **Real Claude plant ID:** Claude finds up to 6 plants in the yard photo, then IDs each one from its close-ups. It gives a confidence level, native/invasive status, benefits and a tip for a better photo, with a Stop button and plain-language errors. It needs `window.claude`, so it only works inside a claude.ai artifact; on Netlify it would fall back to the mock data.
- **Plant lists for any zip code:** Claude writes native, invasive and pollinator lists for the zip's area, saved on the device for each 3-digit zip prefix. It has the same claude.ai-only limit.
- **Real nursery search:** a "Find real nurseries near [zip]" button that opens a Google Maps search. *(quick win)*
- **Learn more links:** Wikipedia, iNaturalist and NWF Native Plant Finder links for each plant. *(quick win)*
- **Extension-office footer:** a line saying to check with the local extension office before planting or removing anything. *(quick win)*
- **Smaller touches:**
  - a "When is it sunniest?" question (morning, afternoon or all day)
  - moving keyboard focus to each new page's heading
  - a "[zip] · change" chip in Home's header on phones
  - a fixed color for each Home tile instead of colors by position


### What's mocked in the prototype
- **Plant ID:** it picks 3 random plants from `YARD_POOL`, one tree, one bush and one small plant. In demo mode only the first 2 (tree and bush) are used. There is no real AI or database lookup. Match confidence rises with each extra close-up.
- **Log out:** signed-in users have a **Log out** button in every page's top bar. It returns to the first-open welcome screen; saved accounts stay on the device. Guests get back to that screen by tapping the logo on Home.
- **Accounts:** email only, no password or phone. The email is just a key in `localStorage`; no sign-in email is sent.
- **Photo locations:** each photo gets a random spot inside "your property" on a drawn satellite view, turned into lat/lng around a fixed point (`BASE`). There is no real GPS or parcel data.
- **Sample photos:** each tap of a sample button adds a different photo from `YARD_SAMPLES` or `CU_SAMPLES`, then the list repeats. The yard samples show different gardens, not one yard from several angles.
- **Photos:** plant and pollinator photos are hotlinked Wikimedia Commons thumbnails (`pic()`). If one fails to load, the old drawn leaf art is used instead.
- **Quiz matching:** plants have no real care data, so the time answer uses water needs as a stand-in. "A little" allows Low and Medium water, and "Some" excludes High. Pollinator matches come from `POLL` lists and words in each plant's benefits text. Songbird matches come from that text too, and the other animal matches are short hand-written lists in `QUIZ`. A plant only needs to match one chosen pollinator or animal.
- **Region data:** all plants and pollinators are Northeast US. The zip code only changes the region label, using the first digit (`REGIONS`).
- **Shops:** fictional shops on a hand-drawn SVG map. "Visit website" opens `https://example.com/`.
- **Storage:** accounts (email, optional zip, projects) are saved in `localStorage` under `biocity.v2`. Data under the old `biocity.v1` key is ignored. Each project stores only its first yard photo, downscaled; other photos keep just their location.

### Reference data (`data/`, not in git)
`data/` holds large source files and is listed in `.gitignore`, so it exists only on the owner's machine. If a file is missing, download it again from the source given below.
- `native-plants-for-willamette-valley-yards-booklet-high-res-20200107.pdf` (31 MB): "Native plants for Willamette Valley yards", a guide from Metro (the Portland-area regional government) and partners. It isn't used yet; it could supply data for a Pacific Northwest region.
  - **Where to get it:** the booklet's last page says it can be downloaded for free at [oregonmetro.gov/nativeplants](https://www.oregonmetro.gov/nativeplants). Residents of the Portland area can also call Metro at 503-234-3000 for printed copies.
- **Other versions:** `Biocity.html` is another version of the site, made by a separate Claude session and based on an older version of this prototype. Its soft green look was copied into `prototype/index.html` on 2026-11-05. Unlike this prototype, it uses real Claude photo ID and builds plant lists for any zip code with `window.claude`, so those only work inside a claude.ai artifact. `Biocity.md` holds only its eight floating emojis. Neither file can be downloaded again if lost.

## Original request

The design came from the user's Google Doc "Flowchart" (Drive file id `1N0rr7EZUIyLT7AGVlTYgbH6ShoqD46LXEwiwFJd7Pc8`), plus clarifications the user gave in chat.

### Flow from the doc
1. **Home** has 4 options: **My Yard**, **Shops**, **Plant Library**, **Pollinator Library**.
2. **First use only:** Welcome → **Enter zip code** (or **Sign in or create an account**) → **Zip Code** entry → back to Home.
3. **My Yard:**
   - Take a picture of the yard.
   - The app asks for a closer picture of one plant at a time, repeating until all plants are done.
   - Answer a few questions about light levels.
   - Land on the **Improve Biodiversity** page.
4. **Improve Biodiversity:** a list of plants, organised by type (Tree, Small tree, Bush, Small bush, Small plant).
   - Each plant is tagged native, non-native or good for pollinators.
   - Each plant shows benefits, a description, and sunlight and water levels.
5. **Shops:** a map of the local area with pins for local shops. Tapping a pin opens that shop's website.
6. **Plant Library:** common native and invasive plants in your region. Tap a plant to learn more.
7. **Pollinator Library:** local pollinators and the plants they help.

### App notes, 2026-10-25 (Google Doc "App notes", id `1UhN2ITmxiGysqUDajDx3RXugyq56GFlbRjgcpdz7F-M`, plus chat)
These override the earlier flow where they conflict.
- **Expand in place:** tapping a plant or pollinator makes its card bigger instead of opening a new page.
- **No light questions** in the scan. *(Replaced on 2026-11-01: see the setup quiz under Clarifications.)*
- **Real photos** instead of drawn art.
- **Take as many photos as you can:** the app prompts for more yard photos and close-ups to make the ID clearer, and has an **I'm done** button.
- **Photo locations** are saved to a satellite-style map showing property outlines. A separate light-level app can reuse them.
- **Commonly found in** section for each plant.
- **Pollinators** list the plants that help them and the plants that harm them.
- **Accounts:** email required, no phone, zip code optional.
  - **Guests:** no My Yard. They can scan but nothing is saved, and they enter a zip code every visit.
  - **Signed-in users without a saved zip** are also asked every visit.
- **Yards near me** (removed 2026-12-05): it was an opt-in map of nearby yards and projects. The feature and its fictional data are gone from the prototype.
- The corner navigation ("like Google Classroom") is already done.

### Clarifications from the user (these override the doc)
- **Buttons:** any button labelled "Picture" should say **My Yard**.
- **Zip code:**
  - It is used to find local shops and to set the region for native and invasive plant status.
  - The welcome screen and the zip prompt only appear on first use.
  - The zip prompt can be skipped; once skipped, it is not asked again on later visits. It can be added any time from the "Add zip code" chip.
- **Saved projects:** yards are saved. My Yard lists all previous projects plus an option to start a new one.
- **Plant identification:**
  - Done with AI plus searches of reputable plant databases.
  - Use only the most reputable sources.
  - Results must be cross-referenced between sources.
- **Suggestions:** Improve Biodiversity does **not** list the plants in the photos. It suggests **new** plants that would broaden biodiversity.
- **Doc numbering:** the step numbers in the doc were inconsistent. The sections start at steps 11, 21, 25 and 29.
- **Setup quiz (2026-11-01):** a new project starts with five questions, shown one at a time: light, plant types, pollinators to attract, animals to attract and time available. Each question has its own solid color. The answers shape the suggestions.
- **Plant categories (2026-11-01):** the app now shows large trees, small trees, large shrubs, small shrubs, flowers and small plants. In the data these are still `Tree`, `Small tree`, `Bush`, `Small bush`, plus `Flower` and `Small plant`.
- **Build first:** the user asked for a quick prototype before the real build.

## Proposed real build (not started)
This was drafted with the user, but they chose to start with the prototype.

- **App:** Expo (React Native + TypeScript) with Expo Router.
  - `expo-camera` / `expo-image-picker` for photos
  - `react-native-maps` for the shop map
  - `expo-sqlite` to save projects on the device
- **Backend proxy** (Node or Cloudflare Worker) so API keys stay off the device. It would handle:
  - **Vision:** Claude (`claude-opus-5-5`) finds plants in the yard photo, decides which close-ups to ask for, and gives first-pass IDs.
  - **Cross-reference:** IDs are checked with Pl@ntNet or Plant.id and normalised against GBIF / USDA PLANTS.
    - If the sources agree, the ID is high confidence.
    - If they disagree, the app asks for another photo or shows the top candidates.
  - **Native/invasive status:** USDA PLANTS native status by state, plus state invasive lists and EDDMapS.
  - **Pollinators:** Xerces Society and Pollinator Partnership regional guides, plus iNaturalist observations.
  - **Suggestions:** rank region-native, database-verified species against the plants already in the yard and the light answers. Never suggest invasives.
  - **Shops:** OpenStreetMap Overpass or Google Places, searching for nurseries and garden centres near the zip code.
- **Open decisions:**
  - Final platform: Expo is assumed but not confirmed.
  - OpenStreetMap vs Google Places for shop data.
  - Which plant-ID API to use, and its cost.

## Prototype code map (`prototype/index.html`)
- **Data:**
  - `PLANTS`: plants keyed by id. Short field names: `n` name, `s` scientific name, `c` category, `st` status, `p` pollinator-friendly, `sun`, `w` water, `b` benefits, `d` description, `loc` commonly found in, `x` invasive action, `sg` can be suggested, `h` hue for the fallback leaf art, `i` Wikimedia Commons path.
  - `POLL`: pollinators. `pl` is the plant ids it helps; `hm` is `[plant id or name, reason]` pairs for plants that harm it.
  - `SHOPS`: fictional shops and their map pins.
  - `YARD_POOL`: plants the mock scan can "find".
- **Routing:** an in-memory `stack` of `{v, ...params}`. Each view is a function `V.<view>` that returns HTML.
- **Navigation:** the sidebar and tab bar use `ACT.nav`, which resets the stack to `[home, section]`. `navList()` changes with sign-in: guests get "Scan a yard" in place of My Yard. Signed-in users have 6 items (the extra one is To do); guests have 5. `section()` decides which nav item is highlighted. `navItems()` lists Home last in the sidebar and first in the tab bar.
- **State:** `D` is persisted (`users`, `me`, `seen`, `skipZip`), and `user()` is the signed-in account. `zip` is per session: it is loaded from the account if one is saved, otherwise asked for again unless `D.skipZip` is set. `guest` holds an unsaved guest scan, which is saved to the account if the guest signs up from it.
- **Expanding cards:** `plantItem()` and `pollItem()` render collapsed rows. `openKey` (`p:<id>` / `b:<id>`) picks the one shown expanded, spanning the full grid row.
- **Survey link:** `SURVEY_URL` (a forms.gle link) feeds the big "Take our user survey" button under the footer line on every page (`.survey-wrap` / `.survey`).
- **Dark/light toggle:** `themeBtn()` draws the button at the right of every header, and as a floating button on the welcome screen. The choice is saved as `D.theme` and sets `data-theme` on the root. Until someone picks, the app follows the device setting. The handler updates the button in place instead of calling `render()`, so typed form input isn't lost.
- **Event handling:** delegated through `data-act` attributes, which map to handlers in `ACT`.
- **Forms:** `data-form` = `zip` or `account`.
- **Uploads:** file inputs marked `data-upload`.
- **New project flow:** state lives in `scan`, which moves through the steps `quiz → photo (many) → analyzing → closeup (many per plant, loops over plants)`. Every photo adds a `newShot()` to `scan.shots`. On the last plant, **I'm done** calls `finish()`, which saves the scan to the account or holds it in `guest`.
- **Maps:** `baseMap()` draws the mock map for Shops, and `pinSVG()` draws its pins. `satMap(pr)` draws the property satellite view with photo pins. `geojson(pr)` builds the "Export locations for a light app" download.
- **Quiz:** `QUIZ` holds the options and `QSTEPS` the question order and colors. `scan.qi` is the current question, and `scan.quiz` is saved on the project as `pr.quiz`. Back steps through the questions with answers kept, and back from the photo step returns to the last question.
- **Suggestions:** `suggestions(found,quiz)` returns `{groups,relaxed}` with at most 3 plants per category. It excludes plants already found and all invasives, and puts natives first. With quiz answers, it filters by light, type, time, and wanted pollinators and animals. If nothing matches, it drops time, then wanted pollinators and animals, then type, then light, and sets `relaxed`. Projects with no quiz are unfiltered.
- **Colors:** tokens on `:root` (`--bg`, `--surface`, `--sunken`, `--ink`, `--muted`, `--line`, `--leaf`, `--leaf-ink`, `--leaf2`, `--pollen`, `--pot`, and pastel `--tint-*` fills), redefined for dark mode. Chunky shadows use `--shadow` as a solid `0 4px 0` offset. Home tiles cycle through the pastel tints by position. Quiz cards keep their own color per question through `QSTEPS[].c`; `--green`, `--yellow`, `--orange`, `--teal` and `--purple` are now aliases for the pastel tints. `logo(k)` draws the round logo (shown in the sidebar, and in the header when there's no back button), and `buddy(cls)` draws the plant-pot mascot (welcome page, and an empty My Yard). The floating emojis are the static `#floaters` element; `render()` shows it only on welcome, zip, account and Home. The loading spinner is three bouncing dots (`DOTS`).
- **Demo mode:** `runDemo()` snapshots `D` and the view state, swaps in a temporary `demo@biocity.app` user, and runs `demoScript()`. `save()` does nothing while `demo` is set. Each `dClick(selector)` moves the `.demo-cur` cursor to the first visible match, waits for a tap on `.demo-shield` (`dTap()`, which also buffers early taps), then clicks it. `dSay()` sets the caption and progress bar in `.demo-bar`. `endDemo()` restores the snapshot.
- **Responsive layouts:**
  - **Phone (under 960px):** a single column with a bottom tab bar.
  - **Web (960px and up):** a left sidebar for navigation (`sidebar()`) and wider content. Lists use `.list` grids, and detail pages use the two-column `.split` layout.
  - Onboarding and the scan flow show neither the sidebar nor the tab bar (see `chrome()`).

## Checking layout changes
Headless Chrome won't render a window narrower than 500px, so a 390px `--window-size` screenshot is just a cropped 500px page. To see a real phone width:
- Open the page inside a 390px-wide `<iframe>`, and run Chrome with `--allow-file-access-from-files`.
- To skip onboarding, add a script after the app's own script that sets `S.zip`, `S.projects` and `stack`, then calls `render()`.
