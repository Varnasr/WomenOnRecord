# Women on Record

Shared engineering standard: @.claude/engineering-standards.md. It applies to all work in this repository. This file adds what is specific to the project, and wins where the two disagree.

Crimes against women in India, as police and courts recorded them, 2014 to
2024, at www.womenonrecord.net. Static HTML, no framework. Data from NCRB Crime
in India, Volume 1, read by script, and eight context sources beside it.

## Pages

Never edit a built page. `scripts/build_pages.py` writes every page from
`site/shell.html` (head, header, nav, footer) and `site/pages/*.html`, whose
first line is `<!--page {json} -->`. Pages: home (`index.html`),
`protests/`, `courts/`, `states/`, `north-east/`, `regions/`, `updates/`, `corrections/`, `crimes/`, `context/`, `explore/`, `method/`,
`law/`, `counting/`, `path/` and `terms/`. Two
sources are templates: `state.html` is written once per state and union
territory (`states/<slug>/`, 36) and `crime.html` once per crime
(`crimes/<slug>/`, the 17 in `CRIMES`), with the place or crime in a `data-`
attribute on `<body>`. The slug rule is in both `build_pages.py` and `js/app.js`
(`&` becomes "and"); change both or links break. CI runs `--check`.

Every file a page loads or offers for download carries `?v=<hash of its contents>`, and each page
carries the build it came from (`WOR_BUILD`); `build_pages.py` writes both, and
`version.json` with the live build. So build pages last, after `build_i18n.py`
and any data build, or the fingerprints describe old files. `netlify.toml`
serves pages with `max-age=0, must-revalidate` and fingerprinted CSS and JS as
immutable. When a reader returns to a tab or goes back to a page, `js/app.js`
fetches `version.json` and reloads if a newer build is live. It never reloads a
page while it is in view. A new file a page loads goes into `ASSETS` in
`build_pages.py`, and a new `fetch` in `app.js` goes through `ver()`, or it
escapes the fingerprint.

Women appear on the site only as data. `C.iso` in `js/charts.js` draws 100
standing figures, each 1 in 100 cases of a crime before the courts in a year,
split by largest remainder so they always add to 100: red for convicted,
red outline for acquitted or discharged, grey for ended another way, indigo for
still waiting. The figure is upright and still on purpose. Never draw a woman
hurt, hiding, crouched or afraid; that image shows women only as victims, and
this site is for the women protesting. The link preview draws the same figure.

Every chart and figure has a row of buttons under it (`tools()` in
`js/app.js`): PNG and SVG cards that carry the chart's title and source, a CSV
of the numbers behind it (each chart keeps them on its box as `__csv`), a
WhatsApp message with the section's finding and link, and a copied link. Every
section heading has a link button (`anchors()`). A new chart gets all of this
by sitting in a `figure.chart` and keeping its numbers in `__csv`.

`tools()` also puts a tab on the top edge of each figure's box (`.srctab`,
`srcOf()` in `js/app.js`) that names the source and the years the chart shows.
A figure that draws another source says so in `data-from` in its page source,
in English like the `.src` lines (all nine Context charts do). Every other
chart reads "NCRB · Crime in India" (`src.ncrb`, translated) and its years,
taken from `__year` on the chart's box where one year is picked, or from the
years in `__csv`. A chart with neither shows the source alone. No table number
is shown, because `site.json` does not carry one. The tab follows a redraw
through a MutationObserver on the box, and the years are wrapped in a
left-to-right isolate, because without it a range read 2024-2014 in Urdu. The
attribute is not `data-src`, which `check.py` reads as a link to a file. The
PNG and SVG cards are drawn from the box and do not include the tab.

The contents list (`nav#toc`, built by `toc()` from the page's section headings)
is drawn two ways from one element, so there is one landmark. From 1240px it is
the rail at the side. Below that, on the crime and state pages only, `secbar()`
makes it a slim bar that sticks under the header, marks the section being read
(`aria-current="location"`) and draws a line as long as the share of the page
read. The header's height is measured into `--toph`, and `scroll-padding-top`
adds the bar's height, so a link or a focused control never lands under it. The
items scroll sideways inside the bar; the page never gets wider. `covers()` puts
a ruled list of the same headings at the top of the Crimes and States index
pages, under the existing key `toc`. On the home page the findings are numbered
ruled rows (`findings()` splits a two-sentence finding into a heading and a
line), and the `dl.meth` carries the source, the coverage and what the figures
cannot show. In the page source it follows the hero figure, so on a phone the
figure sits directly under the two buttons and the block comes after it; from
960px the figure keeps the second column for two rows and the block sits under
the opening text beside it. From 960px the home page's hundred figures are also
twenty across and five down (`.hero > .hero-iso .iso`), and the figure's panel
stretches to the height of the first column. Ten by ten there made the figure
1,188px tall beside 575px of text and left about 613px of the first column
empty at 1280, 1440 and 1920; the two columns now end within 10px of each
other in English and together in Urdu and Tamil. Phones and the share cards
keep ten by ten. Every hero rule is written `.hero > ...`, because the state
pages use `.hero-iso` inside a one-column section: an unscoped
`grid-column: 2` squeezed the "Before the courts" heading on all 36 state
pages into a column 0px wide for a day in November 2026. After changing the
hero, look at the whole page at 1280 and 1440, and at a state page.
Measured at 390x844 on 20 November 2026, the
"90 in 100" line starts at 466px (559px before the block existed, 763px while
the block sat above the figure). `#findList` reserves its filled
height in `css/site.css`; measure it again if a finding's wording changes.

`js/app.js` draws only what the page's `data-page` names. `js/charts.js` holds
the charts, all plain SVG: `flow` (the sankey on the police and courts page),
`lines`, `stack`, `slope`, `columns`, `heat` (state by year, on the crime
pages), `dumbbell` (a state against India, on the state pages), `treemap` (what
was recorded, on the crimes page), `tiles` (a tile map of India with each
state's five years, on the states page) and `swarm` (every state's rate, one
row per year, with India marked, on the crime pages). The states page also
draws the map once per year on one shared scale. Every chart redraws when its
box changes width, and every chart has a phone layout: below 700px the flow
becomes one labelled bar per stage (`steps`), the dumbbell puts each name on
its own line, and more than five single columns lie on their side. Check every
chart at 390px wide before deploying; the owner reads the site on a phone.

The treemap's boxes must add to the total. The named headings are
`MIX_IPC` and `MIX_SLL` in `js/app.js`, none counted twice because NCRB files
each case under its most serious offence, and what they leave of
`IPC_TOTAL` and `SLL_TOTAL` is drawn as "every other heading". A heading that
contains another (RAPE_WOMEN inside RAPE, POCSO_RAPE inside POCSO_TOTAL) must
never be added to those lists.

`explore/` is the whole dataset as a table that can be filtered, searched,
sorted and downloaded, with the view kept in the address. It reads
`data/explore.json`, which `scripts/build_explore.py` writes from
`data/womenonrecord.csv` with every repeated value written once (about 1.8 MB against
25 MB, before gzip). The build fails unless every CSV row comes back exactly from the
compact file, and a download from the page rebuilds rows in the CSV's own
eighteen columns. Measure names there are English, as in the files; the page
says so in each translation. Rebuild it after any data change; CI runs
`--check`.

The flow joins the police stage to the court stage through "waiting in court
from earlier years", computed as cases before the courts less that year's
charge-sheets. That equals NCRB's own count of cases pending trial from the
year before, to the case in most years and within 0.1% in the rest; checked for
every crime and year before the chart was drawn. Do not draw a flow for a crime
or year where it goes negative.

States are listed alphabetically on every page and never ranked by rate.
NCRB warns against comparing states on these figures, and the state pages show
each state against itself (2020 against 2024) and against India.

`law/` sets each crime's IPC section against its BNS section and lists what the
BNSS requires when a woman reports a sexual offence, with the section for every
line. It is English only, because the English text of an Act is the
authoritative one. Each row of its table has an id, and the law line on every
crime page links to it through `LAW_ROW` in `js/app.js`; rename a row and
change both. Every quotation was checked on 9 October 2026: the BNS and BNSS against the
Gazette of India texts of 25 December 2023 (Acts 45 and 46 of 2023), the IPC
and CrPC sections against Indian Kanoon because India Code refused the sandbox,
and Imran Pratapgadhi v State of Gujarat (2025 INSC 410) and Lalita Kumari
((2014) 2 SCC 1, para 120.6 as reproduced there) against the judgment itself.
Add a line to it only from the text of the Act, the Gazette or a judgment.

`counting/` ("How the numbers are made") sets out how NCRB counts, in NCRB's
own words: the Principal Offence Rule (Crime in India 2024, Volume 1, General
Notes, pages v and vii), the 2016 edition's statement that the rule did not
apply to the chapter on crimes against women (2016, page xi) and the 2024
edition's silence on it, murder with rape, the 2016 rape and POCSO change,
the population sources, and what NFHS-5 says never reaches the police. Its two
sentences with figures are computed in `counting()` in `js/app.js` from
`site.json` and `context.json`. NCRB has not said whether the 2016 exception
still holds; the owner chose to say so plainly and not to file an RTI
application. Checked on 10 October 2026 in every edition from 2016 to 2024:
the exception appears only in 2016 (General Notes, page xi); 2017 to 2021 keep
the "Murder with Rape is accounted as Murder" example in their Limitations and
drop the exception; 2022 to 2024 drop the example too. The one measurement of
what the rule hides is NCRB's own, in the 2016 Limitations (page ix): about
38,632 FIRs carried a Dowry Prohibition Act charge in CCTNS against 9,683
counted, and the 2016 chapter (Table 3A.2) prints that same 9,683. So for that
heading in that year the chapter figure is the rule's figure, and the page says
exactly that much. Do not extend it to other headings or years, and do not
write that the rule applies to the whole chapter, or that it does not, until
NCRB says which.

`path/` ("Where a woman's case is lost") follows a case step by step: the
violence (NFHS-5), telling someone, the police (BNSS s.173, Lalita Kumari,
BNS s.199(c), the CHRI and AALI study of 14 cases), being counted, the
investigation and the trial (both computed in `pathPage()` in `js/app.js`).
Then the gaps in the law itself (BNS s.63 Exception 2 and the definition's
"A man"), cases and reports that changed the law by legal title only, and
organisations working on the same steps, each line from that organisation's
own pages. The help-seeking figure is a count (141 of 17,765, Ghoshal and
others 2024, Table 3), never a weighted percentage. Women were 12.3% of the
police in January 2023 (India Justice Report 2025, page 53); the 8% figure is
officers. Tuka Ram v State of Maharashtra (1978) is on the list with the
1983 Act as the sources state it: Act 43 of 1983, in force 25 December 1983,
adding IPC s.228A and CrPC s.327(2) (Nipun Saxena, paras 6 to 8) and Evidence
Act s.114A (Law Commission, 185th Report, page 265). The Act's own text could
not be read (India Code refuses the sandbox), so say nothing else about it,
and do not say the judgment caused the Act; the 84th Report (para 1.4) says
only that it provoked debate. A case goes on the list only by its legal title, with
no survivor named or described.

The header nav has eight items in three groups, with a rule between groups:
the records (Crimes, States, Police and courts), reading them (Context, How it
works, Protests) and the data (Explore, Data and method). `NAV` and
`NAV_GROUP_STARTS` in `build_pages.py` set the order and groups; the home
page's cards and the tour follow the same order. On a wide screen the rule sits
inside the gap between groups, so it costs the row no width; in the menu it is
a line across. `ALSO` in `build_pages.py` marks "How it works" as current
on `/counting/` and `/law/` too, and the home page's "How the records work"
band links all three. Eight items fill the header row at 1280px with almost
nothing to spare: the wordmark is 23px, the nav 15px with 10px gaps (17px
between groups) and the row 16px gaps, measured so that English, Hindi, Urdu, Bengali and Marathi fit
on one row at 1280 and 1440 (Tamil folds into the menu, as it did before).
A ninth item, or a longer label in any language, will fold the header into
the menu on a laptop. Measure at 1280 in all six languages after any change to
the nav.

## NFHS-6 on the Context page (October and December 2026)

`context/nfhs/data.csv` carries indicators 95, 96 and 97 of the NFHS-6 fact sheets (spousal violence, physical violence in pregnancy, sexual violence by age 18) as `NFHS6_FS_SPV_POS` (with `_URBAN`, `_RURAL`), `NFHS6_FS_PREG_PHY` and `NFHS6_FS_SV18`, each with a `_PREV` row for the NFHS-5 total printed beside it in the same sheet. The figures were read on 1 December 2026 from the compendium PDF the owner supplied (SHA-256 in `sources.json`), whose 36 sheets all have a text layer. The www.nfhsiips.in certificate chain is not trusted here and verification was not turned off, so the file cannot be fetched by script. All 408 cells of the earlier extraction (how-india-lives, OCR on 13 sheets) equal the PDF. 35 places and India have figures, Lakshadweep included, and Manipur has no sheet. Cells the sheet prints in parentheses rest on 25 to 49 unweighted cases and say so in their note and on the page (indicator 97 for Chandigarh, Goa and Lakshadweep). The in-sheet NFHS-5 column differs slightly from the NFHS-5 state sheets (0.1 points at the median, 1.0 at most), and the page uses the in-sheet column so that both figures come from one tabulation. Karnataka's fall from 44.4 to 14.1 and Assam's from 32.2 to 16.2 are shown as printed and described as provisional, with no cause offered.

## Hosting, credit and terms

The site is served by Netlify at www.womenonrecord.net. The footer credit, the
terms and privacy page, and the hosting and domain notes are kept in the
maintainer's private notes. Keep the Terms page's privacy section true: if the
site ever loads anything from another origin, or starts recording anything,
change the privacy section and the CSP in `netlify.toml` in the same commit.

## Context sources

`context/<source>/` holds each of the eight sources as collected: `data.csv`,
`sources.json` (addresses, dates, checksums) and `notes.md` (definitions,
limits and every check run). `scripts/build_context.py` writes
`data/context.json` for the page and `data/context.csv` for download, changing
no figure; `build_xlsx.py` writes `downloads/context.xlsx`. Limits each page
must keep saying: NFHS spousal violence is ever-married women 18 to 49; NCW
counts complaints, half from Uttar Pradesh; ADSI does not say why anyone died;
BPR&D is 1 January 2024 (the PDF is checked against the Wayback SHA-1 by
`scripts/context/bprd_2024.py`, which refuses any other file); the FTSC conviction rate has no stated denominator and the
dashboard's undated figure is never shown with a date; NJDG counts cases a
woman filed, which are not crimes against women; Nirbhaya state figures are
released and used combined; ADR counts declared pending cases, never
convictions, and no legislator is named anywhere on the site.

## Writing rules for everything on this site

These are the owner's rules. They apply to every word a reader sees: the page,
the five translations, the README, the dataset's notes and codebook, the
preview image, and commit messages.

- Write plainly, in full sentences, with facts and explanations. Say what a
  figure is, where it comes from and what it cannot show.
- No euphemisms. Rape is rape. Say "murdered", "killed", "acquitted".
- No em dashes and no double hyphens standing in for one. Use a full stop, a
  comma, parentheses or "and". A range takes "to" or a hyphen.
- No "X, not Y" in any form: "not X but Y", "it's not X, it's Y", "not only
  ... but also", "less about X than Y", "rather than" used as a turn. State
  the claim directly.
- No fragments, countdowns, punchline endings or slogans. End a paragraph on
  the fact. Headings and table labels may be short; sentences may not.
- No colon-hinged sentences ("X: Y") and no clauses strung on semicolons.
- No flourishes and no stock vocabulary. The words in `BANNED` in
  `scripts/check.py` fail the build; the rule covers the whole of the owner's
  list, which is longer than a regex can hold. Read what you write.
- No bold for emphasis in prose, no emoji, sentence-case headings.
- Facts only from a source. Every number on the site comes from the data
  files; every claim in prose names its source and page.
- No survivor is named, pictured or described, in any case. BNS s.72 (IPC
  s.228A) makes it an offence; Nipun Saxena v Union of India (2018) extends it
  to any detail that could identify her.

`scripts/check.py` catches what a regex can: em dashes, the banned words,
", not X." endings and "not only". It cannot catch a fragment or a flourish.

## Translations

`i18n/<lang>.json` for hi, ur, ta, bn, mr. English comes from the page sources
(the `data-i18n` text in `site/`) and `i18n/en.json`. Change an English string, then
change all five translations in the same commit; `build_i18n.py --check`
fails on a missing key or a changed placeholder. No native speaker has read
the translations yet, and every translated page says so. Numbers stay in
Western digits with Indian grouping in every language, and `check.py` fails on
Devanagari, Bengali, Tamil or Arabic-Indic digits (fourteen Bengali strings
had them until October 2026). In Urdu, India is
بھارت everywhere (the owner's rule), and `check.py` fails on ہندوستان.

## Years

The dataset runs from 2014 to 2024. The site's charts run from 2017
(`SITE_FROM` in `scripts/build_site_data.py`), the first year NCRB used the
crime headings and table layout it still uses. Before 2017 only India is
shown, only on the crime pages' trend line, and only for the headings in
`LONG`, which NCRB defined the same way throughout. Rape is in `LONG` for 2014
and 2015 and has a gap at 2016, because NCRB's 2016 rape figure included POCSO
cases. A line never joins two years across a gap (`lines` in `charts.js`).

2014 to 2019 were extracted once from NCRB's per-table PDFs by the scripts in
`scripts/old_extract/` and are read from `data/raw/old/`, where the sources,
checksums, every check and every definition difference are written down.
Do not add a pre-2017 heading to `LONG` unless its definition is the same; a
heading defined differently keeps its own code (`_2014DEF`, `_2016DEF`,
`OLD_HEADS` and `RENAME_2016` in `build_data.py`). Before 2020, Dadra and Nagar
Haveli and Daman and Diu are added together, Jammu and Kashmir includes Ladakh,
and West Bengal's 2019 figures are NCRB's repeat of 2018 (flag
`WB_2019_REPEATS_2018`). The population behind the rates changes in 2018 and
2020. NCRB's 2016 rate for trafficking in Uttarakhand is a misprint, kept as
printed and named in `MISPRINTS` in `check.py`.

## Data

`scripts/build_data.py` reads `data/raw/cii<year>_v1.txt` (the NCRB pages,
extracted with `pdftotext -layout`) and writes `data/womenonrecord.csv`. For every
count column the 28 states must add to NCRB's Total State(s), the 8 UTs to
Total UT(s), and both to Total All India, or the build stops.
`scripts/check.py` also checks every printed rate against cases over female
population, and IPC/BNS plus SLL against the total.

Traps already met, so nobody meets them again:

- 2024 splits heads the BNS split. s.354 is five heads (BNS 74 to 78), and
  kidnapping leaves out marriage (BNS 87) and procuration (BNS 96). Their sums
  are the comparable figures; read alone, kidnapping shows a false 23% fall.
- In 2024 each IPC/BNS head is five columns (IPC, BNS, Total, V, R). The
  Total column is the third. Pointing at the first gave IPC alone once, and
  the rate check caught it.
- Table 3A.2 page 25 of 2024 prints column numbers 252 to 254 twice.
- NCRB publishes police and court outcomes by state only for all crimes
  against women together. For single crimes such as rape it publishes them
  for India only (tables 3A.5 and 3A.7). Never present a state rape
  conviction rate.
- Rape of girls is mostly booked under POCSO s.4 and 6. Show POCSO beside
  rape whenever rape is shown.

## Accessibility

Audited with axe-core on 12 October 2026 over all 65 pages and the 404 page, in
both colour themes at 390 and 1280 wide, and over nine pages in Hindi, Urdu and
Tamil: 0 serious or critical. Three things it found, so they are not undone:

- An element that holds something focusable cannot be `role="img"`. The state map
  (`#map`) and the tile map are `role="group"`, because every state on them is a
  link, and the home page figure has no role, because the share buttons sit inside it.
- The 100 figures (`C.iso`) are `aria-hidden`. The text and legend beside them give
  every number.
- `.btn` writes `var(--ground)` on `var(--red)`, which is white on dark red in the
  light theme and near-black on pale red in the dark one. A literal `#fff` measured
  2.38:1 in the dark theme.

`scripts/audit.mjs` runs it in CI as its own job (`npm ci`, then
`node scripts/audit.mjs`; locally pass `CHROME=` the Chromium path). It walks every
page, so a new page is covered by existing, loads each in both themes at 390 and 1280
and three pages in Urdu and Tamil, and fails on a serious or critical axe finding, a
page wider than the screen, a script error or a failed request. The site loads
nothing from another origin, so a failed request is always a fault. 288 page views,
about four minutes.

## Tables added in October 2026

`scripts/add_raw_tables.py` copies more NCRB tables into `data/raw/cii<year>_v1.txt`
from the edition's PDF, by the footer NCRB prints on each table page, and refuses a
PDF whose SHA-256 is not the one in `sources.json`. It appends and never rewrites.
The tables it added, all 2020 to 2024, and what each needs:

- **3A.4 and 4A.10, who the offender was** (`RAPE_OFFENDER`, `POCSO_OFFENDER`). The two
  tables print their middle columns in opposite order (3A.4 has partners in col 5 and
  acquaintances in col 6, 4A.10 the reverse), checked against the printed header
  positions in every edition. 4A.10 is from the chapter on crimes against children and
  counts boys, so its total is above POCSO_RAPE. 3A.4's total equals RAPE, and
  `check.py` holds it there.
- **3A.11, rape by section** (`RAPE_SECTION`). IPC columns to 2023, BNS from 2024,
  mapped head by head in `build_data.py`; gang rape is IPC 376D+376DA+376DB. The
  top-level columns must add to all rape cases in every row, and the build fails if
  they do not. IPC 376AB is labelled differently in different editions and is left out.
  Page 3 of the 2024 table prints its footer as "TABLE 3A.11 Page 3" with no "of 4",
  which is why `table_pages()` accepts a footer without it.
- **3A.9 and 3A.10, persons arrested to acquitted** (`PERSONS` by state, `persons_*`
  measures on the FIR crime codes for India). 2020 has no transgender columns, so its
  totals sit in different columns. 3A.9's later pages drop the row numbers, so rows are
  matched by position and every row's sexes must add to its printed total.
  `check.py` holds the state table's India row equal to 3A.9's total. More people are
  charge-sheeted than arrested in most states, which the courts page explains with
  Siddharth v State of Uttar Pradesh (16 August 2021).
- **4A.9, girls' ages under POCSO s.4 and 6** (`POCSO_VICTIMS_AGE`). Boys, girls and
  (from 2021) transgender columns per age band; only girls are read. The girls' total
  equals POCSO_RAPE victims in chapter 3A in every state and year, and `check.py`
  holds it there. The rape age chart puts these beside table 3A.3, where few girls appear.
- **Volume 2, rape of Scheduled Caste and Scheduled Tribe women and girls**
  (`RAPE_SC`, `RAPE_ST`), tables 7A.2, 7A.3, 7A.5, 7C.2, 7C.3 and 7C.5, 2021 to 2024,
  in `data/raw/cii<year>_v2.txt` with `sources_v2.json` (`add_raw_tables.py --vol2`).
  The 2020 Volume 2 is not held: NCRB's 2020 page serves it as chapter files behind
  tabs and no mirror carries it. The heading is rape under the IPC or BNS read with the
  SC/ST (Prevention of Atrocities) Act, the only heading under which NCRB lists it, so a
  case where police did not apply the Act is not in these tables, and the page says so.
  Rows are found by label (`head_row`), because their numbers move between editions
  (1A.8 to 2023, 1A.1 in 2024). The build recomputes the printed charge-sheeting rate
  (col 18 / col 19) and conviction rate (col 15 / col 18) from their counts. The state
  table's rape total is col 87 to 2023 and col 10 in 2024; only that column is read,
  because 2024's 7A.2 misprints Chhattisgarh's IPC count (100 beside BNS 32 and a total
  of 119). Never compare these counts between states: the SC and ST populations differ.
- **3B.1, the 19 cities** (`CITY`, `kind` = city). Cities are kept out of
  `site.json` places (they would land on every state map) and sit in `cities`.
  NCRB's city rate divides by the 2011 census population and is stored as
  `rate_2011pop`, never compared with state rates.

## Link previews and search engines

Every page carries Open Graph and Twitter tags, `og:site_name`, `og:locale` with the
five translations as alternates, a canonical address and hreflang links. The home
page carries a `WebSite` JSON-LD block and the Data and method page a `Dataset`
block (licence, creators, publisher, coverage, the CSV and workbook), which is what
Google Dataset Search reads. Both are written by `structured()` in `build_pages.py`.

`assets/og.png` is the default preview, from `scripts/og/make_card.py`. Each crime
and state page has its own, `assets/og/<crimes|states>-<slug>.png`, from
`scripts/og/make_page_cards.py`: the page's figure for the latest year and its line
from 2017, both ends labelled with year and figure, all from `data/site.json`. The
image address carries `?v=<hash>`, because WhatsApp and others cache a preview by
address. `check.py` fails if a crime or state page has no card or if
`assets/og/cards.json` no longer matches what the data gives, so re-run the script
after any data change. WhatsApp share buttons under every chart pre-fill the
section's finding and link.

## Adding an NCRB edition

Rehearsed on 12 October 2026 with a fake 2025 made from the 2024 pages. In order:

1. Get Volume 1 and Volume 2, add each to `data/raw/sources.json` and
   `sources_v2.json` with its URL, SHA-256 and date, and copy the tables in with
   `add_raw_tables.py` (the list is every table already in the 2024 raw files).
2. Add the year to `YEARS` in `build_data.py`. The build stops at once with "No
   layout recorded": that is deliberate. Read the column headers of 3A.2, 3A.9, 3A.10,
   3A.11, 4A.9 and 7A.2 against 2024. If they match, add the year to `LAYOUT` as
   `'split'`. If NCRB drops the IPC column, that is a new layout: add a name for it and
   give every branch on `layout(y)` its columns. `HEADS` holds the 3A.2 columns.
3. Run every build and `check.py`. The continuity check fails if a crime's India count
   moves more than 2.5 times, or its spread across states more than 0.36, from the
   year before. That is what a column read from the wrong place looks like, and the
   sum and rate checks cannot see it. If a change is real, put it in `CONTINUITY_OK`
   with the reason.
4. Every sentence about the latest year takes it from the data: `{last}` in a page
   source or a string becomes the latest year at build, and scripts read
   `D.years`. A new sentence about the latest year uses one or the other, never a
   literal year. A literal year is right only for a fixed fact (1 July 2024, the 2024
   edition's notes).
5. `note_for`, `flags_for`, `SUMS_2024` and the 2024 caption on the rape-by-section
   table describe 2024. Decide whether each holds for the new year.
6. The context sources and their pages are separate and dated; update them only from
   their own new editions.
7. Re-run `scripts/og/make_card.py` and `scripts/og/make_page_cards.py`, the audit, and read the home, rape, courts and a
   state page at 390 wide.

## Commands

```bash
python3 scripts/build_data.py && python3 scripts/build_site_data.py
python3 scripts/build_context.py
python3 scripts/build_explore.py
python3 scripts/build_xlsx.py
python3 scripts/build_i18n.py
python3 scripts/build_pages.py      # last: it fingerprints everything above
python3 scripts/check.py
PLAYWRIGHT_CORE=... CHROME=... python3 scripts/og/make_card.py   # preview image
bash scripts/deploy.sh                                            # until Netlify is linked to the repo
```

## The North-East page, the POCSO sentence and the events list (October 2026)

`/north-east/` (`site/pages/north-east.html`, `northEast()` in `js/app.js`) sets the eight North-Eastern states side by side. It is not in the header nav, which is full at 1280px; it is linked from the states page and from each of the eight state pages. States stay alphabetical and are never ranked. NCRB prints no regions, so the total adds the state rows and the rate divides summed cases by summed women. A generated note names the largest one-year fall in the total (2021 to 2022: 14,898 of the 15,018 fewer cases were in Assam, mostly cruelty by husband or relatives, 12,950 to 4,704) and says the figures give no cause. Do not let a table of this region be read as the North-East improving. No source we hold goes below the state, so there is no district view.

Every state page carries one sentence from the data: the share of the state's cases booked under POCSO against India's (Meghalaya 2024: 64% against 15%). Rape of girls under 18 is mostly booked under POCSO, so the rape box alone understates sexual violence where POCSO is large (Meghalaya's rape count fell from 119 in 2017 to 57 in 2024 while POCSO rose from 239 to 420).

`data/events.json` feeds the "Marches and protests listed" section of `/protests/`. It is English only and edited by hand. An entry is added only after the report has been read. It needs the report's own words (`quote`, copied exactly and cut before any detail about a survivor), its link, and `date_basis`: `stated`, or `worked out` with a `date_note` saying how (a report that says "on Saturday" is dated from its publication day). A political party's student wing is named in `affiliation`. Never add a name, age or detail that could identify a survivor (BNS s.72); `scripts/check.py` fails on the obvious patterns and cannot catch the rest. The Indian Express blocks automated fetching, so its reports cannot be checked here. The first six entries came from reports read on 24 October 2026.

The translations of the new strings (`state.pocso`, `ne.*`) were written by a model and have not been read by a native speaker, like the rest.

## What's new, Corrections, and why the figures stop at 2024 (October 2026)

`/updates/` and `/corrections/` are English-only lists drawn by `updates()` and `corrections()` in `js/app.js` from `data/updates.json` and `data/corrections.json`, newest first, linked from the footer (the header nav is full). The Terms page promises that a correction is made on the page itself, and the Corrections page is the public record of it. The same split is used on Off the Roll.

- **Add to `updates.json`** whenever something is added: a page, a chart, a source, a year. Additions only.
- **Add to `corrections.json`** whenever a figure, a finding or a claim already on the site changes: the date, the page, what it said before, what it says now, and why. A change of wording that leaves the meaning as it was is not listed.
- **A detail removed because it could identify a survivor is described, never repeated**, in the "before" text. Repeating it on the Corrections page would publish it again. `scripts/check.py` fails on the obvious patterns (an age, "schoolgirl") and cannot catch the rest.
- Both files follow the writing rules, and `check.py` also fails on a list that is not newest first and on a link to a page that does not exist. Fault-injected on 24 October 2026 with all four failures.
- The first entries were built from the git history, 9 to 24 October 2026, which is the whole history of the site.

The figures stop at 2024 because NCRB has not published a later Crime in India. It released its 2023 report on 29 September 2025, more than 20 months after that year ended (Ramanath Jha, Observer Research Foundation, 15 November 2025), and the 2024 edition was retrieved on 9 October 2026. The Data and method page says so (`read.stop`, with `{last}`). Some Context sources are newer than NCRB: the fast track courts to 30 April 2026 and the National Judicial Data Grid on 9 October 2026. Do not fill 2025 or 2026 from a state police release or a news report; the dataset is NCRB's, as printed.

## Regions and capital cities (October 2026)

`/regions/` (`site/pages/regions.html`, `regions()` in `js/app.js`) groups all 36 states and union territories by the five Zonal Councils and the North Eastern Council, from `data/regions.json`. The membership is the Press Information Bureau's list of 31 January 2017 (A Note on Zonal Councils, pib.gov.in factsheet 148532), which says the councils were created under the States Reorganization Act, 1956. Two placements are ours, because the list predates them: Ladakh (part of Jammu and Kashmir until 2019) goes with Northern, and Dadra and Nagar Haveli and Daman and Diu (merged in 2020 from two union territories the list puts in Western) goes with Western. The Andaman and Nicobar Islands and Lakshadweep are on no list and are shown apart. Do not invent a membership for them. Regions and the states inside them are alphabetical and never ranked, and a region's total adds its state rows, so the page also says which state holds most of each region's cases (Assam holds 82% of the North-East's).

The capital table uses NCRB's 19 cities only (`CITY`, table 3B.1). Nine are capitals (Bengaluru, Chennai, Delhi City, Hyderabad, Jaipur, Kolkata, Lucknow, Mumbai, Patna), and no North-Eastern capital is among the 19. NCRB publishes no figure for any other capital, and this site shows none. City rates use 2011 population and are never set beside state rates, so the table gives each city's share of its state's cases instead. `scripts/check.py` fails if a place is in two regions or none, if a capital's city or state is not in `site.json`, or if the `NE` list in `app.js` stops matching the North-East region.

## The Review page and the state sheet (December 2026)

`/review/` (`site/pages/review.html`, `review()` in `js/app.js`) is English only and sets out what the latest records show and what other sources added in 2026. Every figure is computed from `site.json`, `context.json`, `updates.json` and `corrections.json`, so nothing on it is typed. Its table covers eight headings (all crimes, rape, POCSO, assault on modesty, cruelty by husband or relatives, dowry deaths, kidnapping, cyber crimes), each since 2023 and since 2017. Trafficking is left out because table 3A.2 prints no 2024 figure for it. A change under 0.05% is shown as "0.0%". The page says NCRB has published nothing for 2025, and NCW's 2025 count is 27,672 complaints. Update it when NCW publishes calendar 2026, and keep to NCRB's printed figures: never fill 2025 or 2026 from another source.

It is linked from the footer and from a card on the home page, and not from the header. Measured in December 2026, a ninth nav item folds the header into the menu at 1280 and 1366px wide in English, Hindi, Urdu and Bengali. Do not add one without measuring all six languages again.

A section listing the site's own additions by month was removed on 25 December 2026, because a page about the site belongs in this file and in What's new, not on a page of its own.

Every state and union territory page has a "Print a one-page sheet" button (`stateSheet()` in `js/app.js`, the `#stateSheet` section in `site/pages/state.html`, a print block in `css/site.css`). The sheet is built in the browser from text already on the page, so it cannot disagree with it. It prints A4 in a light theme whatever the reader's theme is (`beforeprint` and `afterprint` switch `data-theme`). The print CSS hides everything but `#stateSheet`, and `main` sits inside `div.page.wrap`, so a rule hiding body children other than `main` prints a blank page. The 100 figures are a 25-column grid on the sheet, because ten by ten ran to six pages. Urdu needs a smaller size and tighter line height to keep one page. Checked at one page for Kerala (English, Urdu), Bihar, Lakshadweep and Uttar Pradesh (Hindi). After changing the sheet or the page above it, print one state in English and one in Urdu and count the pages. `sheet.print` is the only new string, and it sits in the five translations only, because the English comes from the page source.

## Embeddable charts (December 2026)

Three charts can be placed on other sites: the hundred women before the courts (`chart=iso`, for All India with a crime, or for one state with all crimes together), one crime year by year (`chart=trend`, with `mode=cases|rate`) and the state tile map (`chart=tiles`, with `head` and `measure`). `/embed/` (`site/embed.html` is its shell, `embed()` in `js/app.js`) draws one chart with no header or footer, from the same functions as the page it came from (`isoBlock`, `trend`, `tileMap`), so the figures cannot differ. It reads `lang` and `theme` from the address, and ignores the reader's saved language and theme: `setLang()` does not write `wor-lang` on an embed, or a chart on another site would change the language chosen here. The source, the years and a link back sit inside the chart in a footer line, and links leave the frame in a new tab. The page tells its host its height with a `wor-embed-height` message; the code carries a fixed height (`EMBED_H`) for hosts that do not listen. `/charts/` (`chartsPage()`) writes the code with a live preview, and each of the five charts that can be embedded has an Embed button in its tools row (`embedSpec()`). The embed code names `https://www.womenonrecord.net` and not the address the page was opened on.

Only `/embed/` can be framed. The `/*` policy in `netlify.toml` no longer carries `frame-ancestors`, and every other page has its own rule that repeats the whole policy and adds `frame-ancestors 'none'`, with `X-Frame-Options: DENY` (the home page, the 404 page and each top-level folder). Netlify does not combine two matching header rules: on a draft deploy the specific rule replaced the policy of `/*`, so a first version that carried `frame-ancestors` alone left every page without its script and style limits. Do not shorten the rules back. `scripts/check.py` fails when a top-level folder with an `index.html` has no such rule, when a rule's policy is not the policy for `/*` plus `frame-ancestors`, when `/*` names `frame-ancestors` again, and when `/embed/` is given one. A new top-level page therefore needs a header rule in the same commit. `/embed/` is `noindex` and is kept out of the sitemap through `noindex` in its page header.

Terms: the Terms page says the charts may be embedded with the source in place, and that an embedded chart sets no cookie and records nothing. Keep both true: an embed must never load anything from another origin or store anything.
