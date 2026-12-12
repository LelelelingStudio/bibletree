# Changelog

All notable changes to this project are documented in this file.

This repository is now **Bibletree**, forked from [People of the Bible](https://github.com/wazzac/people-of-the-bible) by Warren Coetzee under the MIT License. Entries dated before 2026-11-27 record the upstream project and keep their original wording, links and version numbers.

**2026-11-27:** the esbuild minify step and the `dist/` output directory were removed. The repository root is now the deployed site; there is no build command.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project intends to follow [Semantic Versioning](https://semver.org/)
once tagged releases begin.

## [Unreleased] - 2026-12-12

**Scripture links open one passage at a time.**

### Changed
- Every "Where to read" reference now links to the lelele Read Bible reader with
  `&passage=<reference>&only=1`, so one button opens one page showing only that
  passage (BibleGateway-style) instead of dropping the reader at the chapter's
  first verse. Verse ranges, comma lists (`3:5-7,9`), cross-chapter ranges
  (`Hebrews 4:14–5:10`) and whole-book ranges (`Matthew 1–28`) are all carried
  through, because the reader parses the reference itself.
- `book`/`chapter`/`verse` stay in the link as a fallback for older reader
  builds; the reader ignores them once `passage` is present.
- In the reader, hovering a verse in that view shows "Continue from here", which
  switches to the full chapter — so the map still leads into the whole text.

## [1.4.1-beta] - 2026-11-17

**A Share button, and a search-engine check-up.**

### Added
- **Share** button beside Posters. It opens a small window with X, Facebook,
  LinkedIn and Copy link, and always shares https://bible-people.wazzac.dev/.
  The networks' own share pages open in a new tab, and nothing from them loads
  before that. On small screens the button shows only its icon.
- **Preview picture** (`og-image.png`, 1200×630) for links shared on social
  media and in chat apps, with large-image Twitter/X cards.
- **`404.html`**, so unknown addresses return a real "not found" instead of
  the map with a 200 status, which search engines count as a duplicate page.
- **`apple-touch-icon.png`**, a PNG icon for phones and for search engines
  that don't use SVG icons.

### Changed
- **Search metadata:**
  - The page title now reads "People of the Bible: an interactive map of Bible
    characters".
  - The meta description is shortened to 154 characters, so search results
    show it in full.
  - `og:locale` is now a valid `en_GB`.
  - The JSON-LD gains an image and keywords.
- **The page's built-in subtitle and no-JavaScript text** now describe both
  testaments. Search engines read these before the map draws.
- **D3 and the three scripts now load with `defer`**, so the page is no longer
  held up while D3 downloads. They still run in the same order.

## [1.4.0-beta] - 2026-11-07

**Hebrews to Jude mapped: the New Testament is complete. God is now on the map as Father, Son and Holy Spirit.**

### Added
- **God: Father, Son and Holy Spirit.** Large circles, the same size as
  Jesus, with the gold halo.
  - **New Testament:** **God the Father** and **The Holy Spirit** stand beside
    Jesus, who stays the hub at the centre. The group is renamed "Father, Son &
    Holy Spirit".
  - **Old Testament:** **God (the LORD)** is the hub, at the centre, with
    **The Spirit of God** beside him in a new "God & the Spirit of God" group.
    Jesus is not added to the Old Testament.
  - A new tie, **God's dealings** (ivory), is drawn only where the NIV says
    God spoke to, appeared to, called or sent someone, or the Spirit came on,
    filled or spoke through them. There are 31 such ties in the New Testament
    and 70 in the Old, each with its verse.
  - In some scenes the text moves between "the angel of the LORD" and the LORD
    himself without explaining how (Genesis 16; Exodus 3). A dotted link marks
    this.
  - The entries say the word "Trinity" is not in the Bible, and label the
    creeds of Nicaea and Constantinople as historical record. Two short
    BibleProject podcast quotes are included, named and marked as teaching,
    not Scripture.
  - In the Structured layout the Trinity circles come first.
- **1 and 2 Peter, 1–3 John and Jude**, read chapter by chapter in the NIV
  on Bible.com, with every verse checked present. People grew from 409 to 414,
  and relationships from 550 to 559.
  - **The elder (2 and 3 John)**: a new circle, because the letters call their
    writer only "the elder". A dotted "the same man?" link joins him to John
    son of Zebedee. The NIV introductions say he also wrote 1 John and was very
    likely the apostle John; the entry says the letters themselves do not.
  - **Gaius (3 John)**, **Diotrephes** and **Demetrius (3 John)**, each linked
    to the elder. Gaius joins the **Gaius** lens, with a note that 3 John does
    not connect him to the three Gaiuses of Acts and Paul's letters. A new
    **Demetrius** lens sets him beside the silversmith of Ephesus.
  - **Korah** (Jude 11), linked to Moses and Aaron, whom he rose up against
    (Numbers 16).
  - New links: Peter and Silas (1 Peter 5:12); Satan and Cain, who "belonged
    to the evil one" (1 John 3:12); and a dotted link from Jude to James,
    because Jude 1 does not say which James is his brother.
- **Existing entries extended**: Peter (writer of both letters, eyewitness
  "on the sacred mountain"), Jesus, Paul ("our dear brother", 2 Peter 3:15),
  Sarah, Noah, Lot, Balaam, Cain, Enoch, Adam, Moses, Satan, Michael and
  Judas the brother of Jesus (the NIV introduction takes him to be the writer
  of Jude). Michael's entry adds the NIV footnote that Jude 9 alludes to the
  Jewish Testament of Moses.
- **Hebrews and James**, read chapter by chapter in the NIV on Bible.com, with
  every verse checked present (Hebrews 303, James 108). People grew from 399
  to 409, and relationships from 540 to 550.
  - New circles, all in "From the Old Testament": Melchizedek (linked to
    Abraham, whom he blessed, and to Jesus, "a high priest forever, in the
    order of Melchizedek"); Cain (Abel's brother, who killed him); the patriarch
    Levi, who "paid the tenth through Abraham"; Joshua son of Nun; Rahab of
    Jericho; Job; and Gideon, Barak, Samson and Jephthah.
  - Gideon, Barak, Samson, Jephthah and Job have no lines. Hebrews 11:32 and
    James 5:11 name them but tie them to no one on the map, so none are drawn.
  - **Rahab of Jericho** (Hebrews 11:31; James 2:25) is kept apart from the
    Rahab in Matthew's genealogy, joined by a dotted "the same woman?" link,
    because Matthew 1:5 does not say they are the same.
  - New name-lens entries: **Rahab** and **Joshua**. The patriarch Levi joins
    the **Levi** lens.
- **Existing entries extended** with what the two letters say: Jesus (the Son
  and high priest of Hebrews), Abraham, Sarah, Isaac, Jacob, Esau, Joseph,
  Moses, Aaron, Abel, Enoch, Noah, David, Samuel, Elijah, Judah, Timothy, James
  the Lord's brother and Satan (Hebrews 2:14; James 4:7).
  - Sarah's entry gives the NIV footnote on Hebrews 11:11, in which the faith
    may be Abraham's.
  - Timothy's entry says that Hebrews names neither its writer nor anything
    more about "our brother Timothy" (13:23).
  - James's entry says the letter does not say which James wrote it; the NIV
    introduction, like church tradition, takes him to be the Lord's brother.

### Changed
- **README status** now says both testaments have been built book by book
  from the NIV. It still described the New Testament as an earlier set of 71
  people.
- **Sourcing rules** (AGENTS.md, README, CONTRIBUTING): a Bible teaching such
  as BibleProject's may now be quoted, word for word, named and marked as
  teaching. It is still never the source of a fact, date or Scripture quote.

### Fixed
- **Hover tooltip** now appears just above the pointer. Before, it floated far
  above the circle, by the height of the header and filter bar.

## [1.3.1-beta] - 2026-11-06

**Name lens moved up beside Posters.**

### Changed
- **Name lens** now sits on the first row of the controls bar, after Posters
  and a "|" separator, instead of on a row of its own under the Groups. The
  Groups take the row below, which frees a little vertical space for the map.
  On small screens the Filters drawer now lists Name lens before Groups.

## [1.3.0-beta] - 2026-11-06

**README badges, and `LICENSE` split so GitHub detects it as MIT.**

### Added
- **README badges**: version, CI status, live-site status, D3.js, no
  framework, Cloudflare Pages, NIV, licence, issues and Buy me a coffee, plus
  a "Made with ☕" sign-off.

### Changed
- **`LICENSE` is now the plain MIT text**, so GitHub detects the licence as
  MIT. The content, sources and third-party notices (NIV copyright,
  BibleProject posters, D3.js and Google Fonts) moved unchanged to the new
  `NOTICE.md`, and README, CONTRIBUTING and AGENTS point to it.
- **Footer credit** now reads "built by Warren Coetzee as an open-source
  project", with the last words linking to https://github.com/wazzac. The
  footer no longer has a fixed width cap. It stays on one line on wide
  screens, and wraps only when the screen is too narrow to fit it beside the
  legend.

## [1.2.2-beta] - 2026-11-06

**The site is now public and open to search engines.**

### Added
- **Search engine support**, ready for Google Search Console and Bing
  Webmaster Tools:
  - the `noindex` robots tags are replaced with `index, follow`;
  - a meta description, canonical URL, Open Graph/Twitter tags and a
    schema.org `WebApplication` block;
  - `robots.txt` and `sitemap.xml`, which the build now copies into `dist/`;
  - a short `<noscript>` description for crawlers that don't run JavaScript.
- **Developer credit.** The credits line under the hint now ends with
  "built by Warren Coetzee", linking to https://wazzac.dev.

## [1.2.1-beta] - 2026-11-05

**`AGENTS.md` added as the shared AI agent guide.**

### Changed
- **`AGENTS.md` is now the main instruction file for AI coding agents**, so
  Codex, Cursor, Copilot and others get the same project guide as Claude. It
  holds everything that was in `CLAUDE.md`, plus the maintainer's working rules:
  - committing only when asked, with "main: …" titles;
  - releases tagged by the maintainer;
  - the rules for angels, the devil and identity links;
  - the book-by-book mapping workflow.

  `CLAUDE.md` now imports `AGENTS.md` and keeps only Claude Code specifics:
  skills, browser permissions and memory. README, CONTRIBUTING, the code of
  conduct, the GitHub templates and the data-entry skill now point to
  `AGENTS.md`. The repository link now uses the repo's new name,
  `wazzac/people-of-the-bible`.

## [1.2.0-beta] - 2026-11-05

**The New Testament rebuilt from the Gospels, Acts, Paul's letters and
Revelation, with Jesus at the centre, and new Angels and The devil groups in
both testaments.**

### Added
- **New Testament rebuilt from the full text.** Matthew, Mark, Luke, John,
  Acts and Revelation were read chapter by chapter in the NIV on Bible.com, and
  their people were mapped.
  - People grew from 71 to 330, and relationships from 110 to 449.
  - Jesus has his own group, "Jesus Christ", and the largest circle on the map.
    His entry quotes the NIV on who he is (John 1:1, 14; Matthew 16:16;
    John 20:28; Matthew 28:19; Revelation 22:16).
- **New New Testament groups**: Jesus Christ, Gospel encounters (the people
  Jesus healed or met), From the Old Testament, and Genealogy of Jesus
  (Matthew 1 and Luke 3). Where the two genealogies differ, both are shown and
  the difference is stated, not explained.
- **Angels group in both testaments**, with its own colour and a dashed outer
  ring.
  - Named angels: Gabriel and Michael in both testaments, and Abaddon/Apollyon
    in Revelation.
  - Angels the text does not name are grouped by what Scripture calls them:
    "Angel of the Lord (unnamed)" in the New Testament; "The angel of the LORD"
    and "Angels of God (unnamed)" in the Old Testament. Revelation's angel who
    showed John the visions and its mighty angel with the little scroll have
    their own circles.
  - An angel is linked to a person only where it appeared to or dealt with that
    person, with the verse quoted.
- **"The devil" group in both testaments**: Satan as a near-black circle with
  its own dash-dot ring. His ties use a new kind, "The devil's dealings", drawn
  as an ash-grey dash-dot line. They appear only where Scripture shows him
  dealing with a person, and each quotes the NIV: Jesus' temptation, Judas,
  Peter, Ananias, the crippled woman, Michael, Job, David's census and Joshua
  the high priest.
  - The tie to Eve is dotted as possible: Genesis 3 says only "the serpent",
    and Revelation 12:9 calls the devil "that ancient serpent".
  - His entry notes that Scripture speaks of "his angels" but does not call him
    an angel in so many words.
- **Revelation people**: John (Revelation), linked to John son of Zebedee only
  as a traditional identification; Antipas; "Jezebel" at Thyatira; Balaam and
  Balak (Revelation 2:14).
- **Paul's thirteen letters (Romans – Philemon)** read in full in the NIV and
  mapped. People grew from 330 to 399, and relationships from 449 to 540.
  - About 65 new people, mostly from the greetings and closings. They include
    Epaphras, Epaphroditus, Demas, Onesiphorus, Tertius (who wrote out
    Romans), and everyone greeted in Romans 16. The Old Testament figures Paul
    writes about (Sarah, Hagar, Rebekah, Esau, Eve) are added too, along with
    Jannes and Jambres, who are named only in 2 Timothy 3:8.
  - Paul's own account is added: tribe of Benjamin, Arabia, the basket at
    Damascus, the thorn in the flesh, and opposing Cephas at Antioch. Timothy,
    Titus, Philemon, Onesimus, Peter, James and others gain what the letters
    say of them. Jesus' entry quotes Philippians 2:6–8 and Colossians 1:15;
    2:9.
  - Where the letters don't say a person is the same as someone in Acts or the
    Gospels, they are kept apart and joined by a dotted "the same man?" tie:
    Sosthenes, Rufus, and the two Alexanders of 1 and 2 Timothy. Where a name
    may cover more than one person, such as Gaius or Erastus, the entry says
    the text doesn't settle it.
  - New name lenses: Sosthenes, Rufus, Lucius and Jason.
- **More New Testament name lenses**, now 28, including Joseph, Herod, Philip,
  Lazarus, Ananias and Saul.
- **New Testament timeline rebuilt** on Scripture's own anchors (Luke 3:1, 23;
  Gallio's proconsulship; Acts 24:27; 28:30). Estimated dates are marked with an
  asterisk and a reason, and events sit in lanes as on the Old Testament
  timeline.

### Changed
- Old New Testament entries that said more than the text are now marked or
  removed. Herodias's daughter is no longer called "Salome" except as a name from
  Josephus. Unstated identifications are drawn dotted with a reason: the beloved
  disciple as John, Nathanael as Bartholomew, Salome as the mother of Zebedee's
  sons, James son of Alphaeus as "James the younger", and Luke as the author.
  Quotations from the letters now match the NIV.
- Domitian's traditional link now goes to John (Revelation) rather than to the
  apostle.
- **The data now lives in its own files.** `main.js` was split into three plain
  scripts, loaded in order by `index.html`:
  - `data-nt.js`: New Testament data, plus the shared link helpers;
  - `data-ot.js`: Old Testament data;
  - `main.js`: the app code only.

  There is still no bundler or module system, and the site still opens
  straight from `index.html`. The build minifies each file on its own.
  `scripts/validate-data.mjs` now reads both data files, and also rejects any
  tie kind that isn't defined. The docs and the two data skills describe the
  new layout.

## [1.1.0-beta] - 2026-11-05

**Adding more Old Testament Bible characters and an updated timeline.**

### Added
- **Old Testament rebuilt from the full text.** Every book from Genesis to
  Malachi (Christian order) was read chapter by chapter in the NIV on
  Bible.com, and its people were mapped.
  - People grew from 101 to 669, and relationships from 125 to 1,021.
  - Main figures are drawn as large circles. Secondary figures, and names known
    only from family lists, are drawn small.
- **Seven new Old Testament groups**, each with its own colour: Creation &
  Flood, Genealogies, House of Jacob, Wider Family & Kin, Priests & Levites,
  Tribal Leaders, and Wisdom & Poetry. The old "Primeval & Patriarchs" group
  was split into Creation & Flood and Patriarchs & Matriarchs.
- **More Old Testament name lenses**, up from 6 to 82. These cover the many
  shared names among kings, priests, prophets and family-list figures, such as
  Joash, Ahaziah, Jeroboam, Zechariah and Joshua.
- **Default and Structured layout buttons** under Network / Timeline.
  - Structured arranges the visible people left to right, earliest to latest.
    In the New Testament it starts with Jesus.
  - Both buttons reset any moved figures. Dragging still pins a figure in
    either layout.
  - The chosen layout is remembered separately for each testament.
- **Main / All / None buttons** for groups. The page now opens with only the
  primary groups on.
  - Opening a person in a hidden group, from a link, search or the timeline,
    switches that group on.
- **Distinct colours for kinds of tie**, separate from the group colours.
  "Calling & succession" ties are dashed. Ties marked possible, disputed or
  traditional are dotted, and each one's note gives the reason.

### Changed
- **Old Testament timeline rebuilt**, now running from Adam to Nehemiah.
  - Bars went from 42 to 109 and events from 18 to 32. The new bars cover every
    king of Judah and Israel, the judges, the later prophets and the foreign
    rulers.
  - Dates use Scripture's own figures: ages, lengths of reigns, and anchors
    such as 1 Kings 6:1 and Exodus 12:40. They are placed on the calendar using
    standard chronologies.
  - Before Abraham, years are a straight count of Genesis 5 and 11.
  - Every estimate is marked with an asterisk (*), and hovering a bar shows its
    caveat. The caption states the assumptions (no gaps in the genealogies;
    Terah 130 at Abram's birth) and the alternatives (Exodus c. 1446 or c. 1250
    BC).
  - Bars share rows wherever they fit, and event labels sit in their own lanes
    so they no longer overlap. The chart uses three scales: compressed before
    Abraham and widened from Saul on, with each change marked.
- **Patriarch dates corrected** to fit the 1446 BC Exodus the site uses
  (Abraham c. 2166–1991 BC). The earlier figures (Abraham c. 2000 BC) did not
  fit it. People's dates in the detail panel now match the timeline.
- **Removed an unscriptural claim.** The timeline event "Malachi · the
  prophets fall silent" is not stated in Scripture. It now reads "Malachi
  prophesies (undated in the book)".
- `README.md` now has a "Scripture first" statement, a sources table, and a
  section explaining how anything beyond the biblical text is marked.
- `LICENSE` keeps the MIT terms and adds a content and third-party notice. It
  covers the NIV copyright notice (Biblica), the BibleProject posters, D3.js
  and the fonts.
- `CLAUDE.md` and `CONTRIBUTING.md` now state the "Nothing is made up" rule up
  front: the NIV text on Bible.com is the source of truth, and anything beyond
  it must be marked with its reason. `CLAUDE.md` also documents the new
  timeline and layout fields.
- `SECURITY.md` now covers the runtime CDN resources and the browser-only
  storage, and gives the CI checks.
- `CLAUDE.md` and `SECURITY.md` now give the correct live-site address
  (bible-people.wazzac.dev).
- The pull request template now asks contributors to confirm that nothing is
  made up and that anything not in the text is marked.
- Claude Code skills (`.claude/skills/`) updated to match.
  - `bible-data-entry` now opens with the "Nothing is made up" rule. It
    documents how to read the NIV on Bible.com and the method for mapping a
    whole book, chapter by chapter.
  - `bible-data-entry` also follows the sizing rule (main characters large,
    secondary figures small) and explains how to mark estimates and uncertain
    ties.
  - `bible-data-qa` now gives the validator's errors and warnings accurately and
    mentions CI. Its manual checklist covers the sourcing rules: exact NIV
    wording, silence stated, uncertain ties marked, honest dates, and labelled
    tradition and history.
  - Both skills now say to commit only when asked.

### Removed
- Stray `*.log` files that had been committed by accident. `*.log` is now in
  `.gitignore`.

### Fixed
- The "Kind of tie" legend no longer shows over the timeline view.

## [1.0.0-beta] - 2026-07-13

### Added
- `LICENSE` (MIT), `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`,
  and this `CHANGELOG.md`, in preparation for accepting outside contributions.
- `npm run build` script (`scripts/build.mjs`, esbuild) that minifies
  `main.css`/`main.js` into a `dist/` folder for deployment.
- `.github/workflows/ci.yml` — runs `npm run validate` (dataset referential
  integrity) and `npm run build` on every push/PR to `main`, so a broken data
  edit or build can't merge silently now that the repo is public.
- `.github/pull_request_template.md` and `.github/ISSUE_TEMPLATE/` (data
  correction and bug report templates) to guide outside contributors.

### Changed
- Split the previously monolithic `index.html` into `index.html` (markup),
  `main.css` (styles), and `main.js` (data + logic), so contributors can work
  in each concern separately. Local development still needs no build step —
  `index.html` loads the unminified files directly.
- Cloudflare Pages build settings now use `npm run build` with output
  directory `dist` (previously no build command, output directory `/`).
- `scripts/validate-data.mjs` now reads the dataset from `main.js` instead of
  `index.html`.

## [0.1.0] - 2026-07-09

### Added
- Initial release: an interactive D3.js force-directed relationship map of
  biblical figures, with separate Old Testament and New Testament datasets.
- Network view (force graph clustered by role/category) and timeline view
  (lifespan bars by estimated dates).
- Search, category filters, and a "name lens" clash comparison panel for
  disambiguating figures who share a name (multiple Marys, Jameses, Simons,
  Johns, and kings).
- Detail panel per person with description, dates, scripture references, and
  "not to be confused with" notes.
- Hyperlinks from every verse reference in the detail panel to the relevant
  chapter/verse on Bible.com (NIV).
- Mobile view support.
- `CLAUDE.md` documenting the data schema and sourcing rules (Bible.com NIV
  for scripture, general historical consensus for extra-biblical history,
  explicit "traditional" labelling for church tradition).
- `scripts/validate-data.mjs`, a referential-integrity checker for the
  hand-curated dataset.
