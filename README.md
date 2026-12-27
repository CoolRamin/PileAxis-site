# PileTrix Studio

**PileTrix Studio** (formerly PileAxis) is professional Windows software by RamisoftSolutions for the analysis of a single
deep foundation element under combined axial and lateral loads in layered soil: drilled shafts and caissons, driven
precast pretensioned concrete piles, driven steel H-piles and directly embedded wood and steel poles. It solves the p-y response coupled with the axial t-z and
Q-z response for every load combination, checks the section to ACI 318-25 or AISC 360-22, and audits the soil's
mobilization and the global equilibrium independently. Drilled-shaft analysis is free, with no limit on model size or time
and no account required.

**Latest version: 12.063 (December 27, 2026).** [Website](https://www.piletrix.com/) ·
[Features](https://www.piletrix.com/features/) · [Pro](https://www.piletrix.com/pro/) ·
[Verification](https://www.piletrix.com/verification/) · [What's new](https://www.piletrix.com/whats-new/) ·
[Changelog](CHANGELOG.md) · [Microsoft Store](https://apps.microsoft.com/detail/9N0QPQL17F66)

> This README describes the program as of its latest version. The website, https://www.piletrix.com, is the complete and
> authoritative description of what the program does, with its limits stated on the features page. This repository holds
> the website's source and the program's public issue tracker; the program's own source is private. The repository keeps
> its earlier name, PileAxis-site.

## What PileTrix Studio does

- **Single deep foundations under combined loads**: drilled shafts and caissons, and (Pro) driven precast pretensioned
  concrete piles, steel H-piles and directly embedded wood and steel poles, in layered soil, for every load combination.
- **Lateral and axial together**: the lateral response by the p-y method on a beam on nonlinear springs, coupled with the
  axial response on t-z and Q-z springs, with each node's stiffness from the section's moment-curvature response.
- **Soil models layer by layer**: Matlock soft clay, stiff clay below and above the water table, Reese sand, API sand, weak
  rock, strong rock and a linear soil, with a water table and effective stress, the Georgiadis correction and AASHTO group
  p-multipliers; and (Pro) user-defined tabular p-y curves.
- **Section strength**: ACI 318-25 axial-moment interaction and shear on a Mander-confined fiber section; driven piles to
  ACI 318-25, PCI practice and AISC 360-22 with FHWA driven-pile axial capacity (Pro).
- **Independent checks**: the soil's mobilization against a resistance-factored capacity and a global-equilibrium audit of
  every solution, and the governing case for section strength, soil capacity, and deflection and settlement.
- **Loads from StruTrix Studio** (Pro, with StruTrix Studio Pro or its trial): a load case reads its head loads from
  one support of a StruTrix Studio structure saved in the same cloud job, under a combination or a basic load case, in the
  plane chosen, and reads the latest saved version before every run.
- **Directly embedded wood and steel poles** (Pro): a utility pole set in a backfilled hole as its own foundation, its
  taper followed node by node; ASCE MOP 161's three backfill cases; the pole checked along its embedment by ASCE MOP 141
  (wood) or ASCE/SEI 48-19 (steel); its capacity ratio against the soil's factored ultimate resistance; groundline deflection
  and rotation limits on Service cases; a load at a height turned into groundline loads; and Find Embedment, the least
  embedment that passes.
- **Pushover capacity curves** (Pro) to failure: first yield, plastic hinges and curvature ductility.
- **Parametric and Monte Carlo studies** (Pro): one or two inputs swept as a curve or a heat map; or uncertain inputs given
  distributions, sampled by Latin Hypercube, with the probability of exceeding a ratio of 1 or a deflection limit, a
  sensitivity ranking and lognormal fragility curves. Every combination or trial is a full analysis, run in parallel.
- **Reports**: the governing report, CSV export and the PDF submittal report (free; the firm's name and logo on it Pro).
- **Cloud and AI** (free account): cloud projects in jobs shared with FoundaTrix Studio and StruTrix Studio, version
  history, a recycle bin, worked examples opened as your own copy, and a connector through which your own AI assistant
  (Claude, for one) creates pile analyses from a geotechnical report, reads the open analysis and its results, and runs
  what-if analyses on your computer that only you apply. A model it writes to a file opens with File > Open Model File.

## New in version 12.063

- Sand follows the published p-y curves more closely, layered soil is read layer by layer, a drilled shaft's side friction in
  clay follows the 2018 edition of the FHWA drilled shaft manual, and uplift is carried by side friction and weight alone.
  Lateral and axial results both move, so run a saved project again before relying on it.
- A clay states the test its strength came from (CIUC, UU or UC), and a sand with a blow count whether it is clean or silty.
- Since version 12.061: wood poles by ANSI O5.1-2017, Pro projects saved to a file on your computer, New opening a project at
  once, and cloud saves that show their progress.

Every release's notes are in [CHANGELOG.md](CHANGELOG.md) and on the website's
[What's new](https://www.piletrix.com/whats-new/) page.

## Common questions

- **Can PileTrix Studio read pile head loads from a structural analysis?** Yes: since version 12.029 a load case reads them
  from a StruTrix Studio structure's support reactions in the same cloud job (Pro, with StruTrix Studio Pro or its
  trial of your own).
- **Does PileTrix Studio design directly embedded poles?** Yes, since version 12.042 (in the Store with 12.055): wood and
  steel utility poles set in a backfilled hole, with ASCE MOP 161's backfill cases, the pole checked by ASCE MOP 141 or
  ASCE/SEI 48-19, movement limits and an embedment search (Pro). The pole's design above the ground is outside it.
- **Can it run parametric or probabilistic studies?** Yes: parametric sweeps and Monte Carlo studies with fragility curves,
  for every engineer with Pro.
- **Does it have an AI assistant?** It works with the one you already use: an AI assistant connected to your cloud projects
  creates pile analyses from a geotechnical report and, with your permission, reads and runs the analysis open on your
  computer and proposes changes that only you apply. The program's own AI Assistant window was retired in version 12.033.
- **Is it verified?** The [verification page](https://www.piletrix.com/verification/) sets 66 results beside the values
  published by FHWA, the Rural Utilities Service, ASCE and PCI: all are within 1%, and the largest difference is 0.7%. In 160
  runs of an independent p-y program, head deflections agree within 1.2%. No published lateral case in rock is reproduced.
  The comparisons are RamisoftSolutions' own; those publishers have not reviewed or endorsed the program.
- **Does it analyse pile groups?** It analyses a single pile; a pile in a group is analysed with AASHTO's group
  p-multipliers per row position.
- **Is it free?** The drilled shaft's coupled lateral and axial analysis, the built-in p-y soil models, the ACI 318-25
  section check, the soil and equilibrium checks and the PDF submittal report are free, with no limit on model size or time,
  no watermark and no account. It is professional software for real projects, not a student or evaluation edition. The
  Pro features are a separate set, free to try for 30 days.
- **Is PileTrix Studio the same program as PileAxis?** Yes: PileAxis was renamed PileTrix Studio on October 31, 2026 (version
  12.024). Projects, files, cloud jobs and accounts are unchanged.

## About this repository

This repository is the public source for the product website of PileTrix Studio, www.piletrix.com. Its **Issues** are also
the public place to report a bug in the program or ask for a feature: see
[Reporting bugs and requesting features](#reporting-bugs-and-requesting-features).

**With every Store release**, update together: a new card on top of `src/whats-new/index.html`, the same notes on top of
[CHANGELOG.md](CHANGELOG.md), this README's "Latest version", "What PileTrix Studio does", "New in version" and "Common
questions", `src/llms.txt` (its "Latest version"), the version `/verification/` names (once its numbers are measured again), the home page's announce bar and JSON-LD `softwareVersion`, the sitemap's
`lastmod` of the pages changed, and the repository's GitHub description and topics where the headline features change. AI
search tools read this README as the program's description, so a feature missing here reads to them as a feature the
program lacks.

## Scope of this repository

This repository contains **only the static website** (`src/`): HTML, CSS, a small script and SVG artwork, plus the
GitHub configuration that makes its Issues usable as a public support channel.

**It does not contain, and will never contain, any PileTrix Studio application source code.** The desktop program, its
engine and its cloud service are developed in a separate, private repository. Nothing here requires or exposes that
source: no engine code, no project files, no cloud configuration, no build output of the program.

## Reporting bugs and requesting features

- **Bug reports and feature requests (public):** open an [issue](../../issues/new/choose) and pick the template that
  fits.
- **Private matters** (confidential project data, licensing, security): email `admin@ramisoftsolutions.com`. Please do
  not attach a client's project to a public issue.
- **Version details:** in the program, **Help > About > Copy details** copies the version, the build and how the
  program was installed. Paste them into the issue.

## Site map

| Path | File | What it is |
|---|---|---|
| `/` | `src/index.html` | Home: what the program does, one tile a Pro feature, the verification, your own AI assistant (`#connect`), plans, download, support |
| `/features/` | `src/features/index.html` | The free engineering in detail: methods, soil models, axial capacity, checks, the report, the cloud, the assistant, limits and references; each Pro feature links to `/pro/` |
| `/pro/` | `src/pro/index.html` | Each Pro feature in full: driven piles, embedded poles, pushover, studies, loads from StruTrix Studio, tabular p-y curves and libraries |
| `/verification/` | `src/verification/index.html` | The program's results beside published worked examples and an independent program, where the comparison stops, and what the tests hold |
| `/pricing/` | `src/pricing/index.html` | Free, signed in, and Pro, with a comparison table and questions |
| `/whats-new/` | `src/whats-new/index.html` | Release notes, newest first: one card per Microsoft Store release, from the Store's own "What's new" text |
| `/support/` | `src/support/index.html` | Where to report a bug, ask for a feature or write privately |
| `/privacy/` | `src/privacy/index.html` | Privacy policy |
| `/terms/` | `src/terms/index.html` | Terms of use, including the engineering disclaimer |
| (any 404) | `src/404.html` | Not-found page |
| `/llms.txt` | `src/llms.txt` | A plain-text summary of the program for AI tools (the llms.txt convention) |

`/whats-new/` gets a new release card on top with every Store release: move `release--latest` and the Latest badge to it,
take its text from the "What's new" the release was submitted with (`PileTrix.Store/StoreListing.md`, section 6, in the
program's repository), checked against the manual, and state the display version (Help > About) and the Store's package
version. `src/llms.txt` is served at https://www.piletrix.com/llms.txt; keep it to what the pages say.

`styles.css` and `site.js` are FoundaTrix Studio's site's own files (www.foundatrix.com, the sibling product), so the
two product sites read as one family; PileTrix Studio's few additions sit at the end of `styles.css` under their own heading.
A change to a shared rule belongs in both sites. The pages are hand-written HTML with no build step and no framework.
The site uses no cookies, analytics, trackers or third-party scripts, fonts or images: everything it loads comes from
its own folder.

**Every `href` and `src` is root-absolute** (`/styles.css`, `/images/...`, `/pricing/`). The pages live in folders, so
a relative path that works from `/` breaks from `/pricing/`, and for a stylesheet it fails silently: the page still
renders, unstyled.

**No inline styles or scripts.** `staticwebapp.config.json` sends a content security policy with `style-src 'self'`
and `script-src 'self'`, so a `style=` attribute or a script body is ignored by the browser. The one `<script>` with a
body is the home page's JSON-LD block (`application/ld+json`), which is data and is not executed. The SVG artwork uses
presentation attributes only.

## Copy rules

- The company is **RamisoftSolutions**, one word.
- No competitor or competing program is named; where a comparison is needed, the word is "reference".
- Features that are available to administrators only in the program are not advertised; the Store listing draft
  (`PileTrix.Store/StoreListing.md`, in the program's repository) names them. Add them the day they open to customers.
- Pricing follows the manual's words (§1.5): free, signed in, Pro, free trial; Pro $49 a month or $490 a year, TripleTrix (all three programs) $169 or $1,690, sold by "our merchant of record" (FastSpring is named only in the terms and privacy policy); no
  promise of anything free for ever. The trial is 30 days per program, counted
  from the first sign-in to it.
- The emphasis is on what the program computes, end to end, and on its engineering accuracy.
- No connection details of the AI-assistant connector (no address, no client id) anywhere.
- Fictional project, client and site names only in any picture or example.

## Pictures

Real captures (WebP in `src/images/screens/`, the dark theme, a fictional "Sample Project" with pile P-1, taken 2026-12-27 signed
out, the window's caption row cropped off):

| Picture | Used on | What it is |
|---|---|---|
| `overview.webp` | Home (below the hero) | Results, LRFD Profiles: moment and shear for four strength combinations, the status bar with its three lights |
| `soil-profile.webp` | Home, Features `#soil` | The Soil tab: five layers beside the profile drawn to scale, water table at 10 ft |
| `interaction.webp` | Home, Features `#section` | Results, Interaction: the strength envelope with each combination's governing demand |
| `soil-checks.webp` | Home | Results, Soil Checks: lateral and side friction mobilization against 1.0 |
| `service-profiles.webp` | Features `#analysis` | Results, Service Profiles: deflection and soil reaction |
| `pdf-report.webp` | Home, Features `#report` | Three pages of the sample's PDF report, composed on a plain ground |
| `parametric-heatmap.webp` | Home, Pro `#studies` | Cut from the User's Manual's section 13.3 picture |
| `monte-carlo-histogram.webp`, `monte-carlo-fragility.webp` | Pro `#studies` | Cut from the User's Manual's section 13.4 pictures |

Choose pictures of the model and of results drawn on it, never a table of numbers.

### Placeholders still to replace

The Pro features' other pictures are clean SVG placeholders drawn to look like the program's dark theme (the program shows them only
signed in with Pro). Replace each with a real capture when one exists:

| Placeholder | Used on | The real screenshot it stands for |
|---|---|---|
| `src/images/screens/driven-piles.svg` | Home `#driven`, Pro `#driven` | Pile and Section tabs on an HP pile or a voided octagonal precast pile, the section sketch shown |
| `src/images/screens/pushover.svg` | Home, Pro `#pushover` | Pushover screen: two or three capacity curves with yield and hinge events marked |
| `src/images/screens/py-curve.svg` | Home, Pro `#curves` | The tabular p-y curve editor with its points and curve |
| `src/images/screens/embedded-poles.svg` | Home `#poles`, Pro `#poles` | Not a screenshot to replace: an illustration of a wood pole in tamped native soil and a steel pole in concrete backfill (MOP 161's cases i and ii), each loaded at a height (2026-12-13, 12.055); `src/images/types/type-pole.svg` is its pile-system card |
| `src/images/screens/structure-link.svg` | Home `#structure-link`, Pro `#structure-link` | Not a screenshot to replace: an illustration of a frame's support reaction becoming a pile's P, V and M (2026-12-27) |
| `src/images/screens/assistant-geotech.svg` | Home `#connect`, Features `#connect` | Not a screenshot to replace: a generic assistant reading a geotechnical report (fictional "Mill Creek Overpass", boring B-2) and creating a pile analysis with its five-layer soil profile, saved unrun, with the tool names the endpoint really exposes (2026-10-20, PileTrix Studio 12.019 and later) |
| `src/images/screens/assistant-whatif.svg` | Home `#connect`, Features `#connect` | Not a screenshot to replace: a generic assistant's conversation running two what-if versions of a pile on the engineer's computer, and the proposal in PileTrix Studio's Assistant Requests pane with Apply and Decline (2026-10-20, PileTrix Studio 12.022; FoundaTrix Studio's site has its footing twin) |

The same shot list, with captions, is in the program's Store listing draft (`PileTrix.Store/StoreListing.md`). When
replacing one: a fictional project and client only (never a real one), fictional coordinates on any map, a dark-theme
window cropped below the caption row, saved as WebP at quality 84 to 86 in `src/images/screens/`; then update the
`<img>` `src`, `width`, `height` and `alt`.

Artwork that is not a placeholder: `src/images/pileaxis-mark.svg` (the nav and footer mark) and `src/favicon.svg` are
the program's own mark, converted by hand from `PileTrix.Store/Logo.xaml` and `Logo.Small.xaml` (the same paths, the
gradients in user space, the XAML opacity masks as SVG masks, the ground grid clipped to the plate);
`src/images/hero-pile.svg` (the hero's illustration) and `src/images/types/*.svg` (the three pile systems) are
illustrations.

## Settled values

| What | Where | Now |
|---|---|---|
| Microsoft Store link | `src/index.html`, `#download`; every "Download" button goes to `/#download` | Settled 2026-10-16, the day the listing went live: the `.store-btn` links `https://apps.microsoft.com/detail/9N0QPQL17F66` (Store ID 9N0QPQL17F66), as FoundaTrix Studio's site does. The requirements are the Store package's: Windows 10 version 2004 or later, x64 (Windows 11 on ARM by emulation), the runtime included |
| Current installer | (retired) | The "Install the current release" button to the ClickOnce publish page was retired with the Store link; existing ClickOnce installs keep updating themselves |
| GitHub repository | Every GitHub icon and the issue links | `https://github.com/CoolRamin/PileAxis-site` |
| Head loads from StruTrix Studio | Home `#structure-link` (and its line in `#pro`), the Pro plan; Features `#structure-link` and its subnav entry; `/pricing/` (the Pro plan, the comparison's Pro features, the trial steps and the three-programs note); `/whats-new/` (12.029) | Released to every engineer with Pro in PileTrix Studio 12.025 and in the Store with 12.029 (2026-11-07). Described as the manual's §6.5 states it: one support's reaction under a combination or a basic load case, in the plane chosen (X, Y or both), the shear and moment across the plane and the torsion not carried, the latest saved version read before every run; Pro, and it needs the engineer's own StruTrix Studio subscription or trial as well |
| Free, with no limits, for real projects | Home: the description and og:description, the announce bar, the hero's assurances ("No size limit"), the free section (heading, text, and two tiles: No limit on model size, Made for real projects; "nothing is watermarked" on the trial tile), the Free plan; `/pricing/`: the description and og tags, the headline, the hero text, the Free plan, three questions (model size, real projects, a catch), the closing; the Features description; `src/llms.txt`; the JSON-LD on Home (SoftwareApplication) and `/pricing/` (FAQPage) | Stated on 2026-11-07 at the owner's word, as www.strutrix.com states it. Each claim was checked in the program's source by the parent session that day: nothing caps the number of pile analyses in a project, soil layers or load cases at any tier; the free part has no time limit (it is not a trial); the free PDF report carries no watermark; the terms of use restrict no commercial use, and the program is professional software, not a student or evaluation edition. The free part is the drilled shaft (the site's own list); the Pro features stay a separate set, named as before. No model size the program was developed or timed on is claimed (that number is StruTrix Studio's). The FAQ's JSON-LD is worked from the page's own questions: change a question, change the block. Never write "free to start" |

The privacy policy and terms of use are the text of `PileTrix Studio.Store/PrivacyPolicy.md` and `TermsOfUse.md` in the
program's repository (effective October 15, 2026). Change both together.

## Local preview

There is no build step. Because the links are root-absolute, serve `src/` with any static file server rather than
opening the files directly, for example:

```bash
python -m http.server 8080 --directory src
```

then open `http://localhost:8080/`.

## Deployment

The site is meant for **Azure Static Web Apps** (Free plan): the app `swa-pileaxis-site` in the resource group
`rg-lateralpile`. Every push to `main` publishes `src/` through `.github/workflows/deploy.yml`, which authenticates
with the repository secret `AZURE_STATIC_WEB_APPS_API_TOKEN` (the app's deployment token). Pull requests are not
deployed. `src/staticwebapp.config.json` sets trailing slashes, the 404 page and the security headers, including a
content security policy.

The canonical address is `https://www.piletrix.com`: the canonical links, `og:url`, `robots.txt` and `sitemap.xml`
all name it.

## Contributing

Typo fixes and copy improvements are welcome by pull request; see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT for the website's source and content (see [LICENSE](LICENSE)). The PileTrix Studio program itself is separate,
closed-source software under its own terms. "PileTrix Studio" and its mark are not licensed for reuse by the MIT license.

## The verification numbers

`/verification/`, Home `#verified`, `src/llms.txt` and "Is it verified?" above state one set of numbers, measured on 2026-12-27 by
running the engine of version 12.063 on each published example. A published value is printed as its source prints it, and a
difference is worked from the unrounded result. The independent runs are described without naming the program, the site or its
client. Measure again when a release changes the engine, and change the version the page names.
