# Faith Heritage Website — Claude Code Instructions

## Scope

This file governs the public site itself: the content rules, JSON schemas
(people, hymns, quiz, connections, what's new), site architecture, search/
filter behaviour, and the human workflow for adding a new person or hymn. It
is checked into the repo and pushed to GitHub.

It does **not** cover the private `_build/` pipeline's internals in detail —
those live in their own gitignored docs, cross-referenced from here:
`_build/PAGEVIEWS.md` (GA4 pageview tracking setup), `_build/REVIEW.md`
(the local human-review tool), `_build/FACEBOOK_SCHEDULING.md` (operating
instructions for the Facebook scheduler, including Instagram cross-posting),
and `_build/fb/CLAUDE.md` (the Facebook/Instagram pipeline's architecture).
This file references what those systems do only where it affects public data
(e.g. `image.redistribution_safe`).

## Project Overview

Build a static GitHub Pages website profiling notable Christians throughout history —
hymn writers, theologians, missionaries, martyrs, and believers from all eras and regions.
The site serves worship leaders, Bible teachers, and families seeking Christ-centred
biographical content for use in services, devotions, and family worship.

---

## Absolute Content Rules

These rules are non-negotiable and must be applied to every piece of generated content
without exception.

### Theological Requirements
- Every story must point to **Christ**, not to the individual
- Every story must contain a clear thread of **salvation by grace through faith alone**,
  not by works
- No hero-worship, hagiography, or romanticisation of any person
- Tone is reverent, instructive, and worshipful — never sensational

### Factual Accuracy
- All biographical content must be grounded in **Wikipedia and/or the sources listed**
  in the Sources section below
- Do **not** invent, embellish, or speculate beyond what sources confirm
- If a fact is uncertain, omit it or flag it explicitly
- AI generates from source facts — it elaborates style, never invents substance

### Inclusion
- Deliberately global scope — do not default to British or American figures
- Actively include Africa, Asia, Latin America, Eastern Europe, and the Global South
- Examples: Wang Ming Dao, Samuel Ajayi Crowther, John Sung, Sadhu Sundar Singh,
  Pandita Ramabai, Allen Gardiner, Robert Moffat

### Exclusions — Never include anyone from the following
- Roman Catholics
- Mormons / LDS
- Jehovah's Witnesses
- Christian Scientists
- Word of Faith / prosperity gospel figures
- Oneness Pentecostals
- Any other cult, sect, or heterodox movement

### Flagged Figures
Some figures are theologically orthodox but have specific areas of concern. These
fall into two categories, and either is sufficient grounds to flag:
- **Theological** — a doctrinal position not shared across evangelical traditions
  (e.g. C.S. Lewis — purgatory views; Watchman Nee — ecclesiology; Sadhu Sundar
  Singh — mystical claims)
- **Moral/historical** — a documented act or position, judged by the ethical
  standard of Scripture rather than by modern sensibility, that a reader would
  reasonably want disclosed alongside the person's story (e.g. Martin Luther —
  antisemitic writings; John Calvin — involvement in the execution of Michael
  Servetus; a slaveholder or someone who defended slavery)

**Not flaggable on its own:** ordinary intramural evangelical debates — positions
held across a wide swath of mainstream evangelicalism rather than idiosyncratic to
one figure. Dispensational premillennialism (a pretribulational/premillennial
reading of Christ's return, a distinct rapture, etc.) is explicitly **not** grounds
for a flag — it is the site owner's own position and a mainstream evangelical view,
not a fringe one. (Contrast John Nelson Darby, who is flagged not for originating
dispensationalism but for his separatist "ecclesiology of ruin" — total-separation
doctrine that caused the 1848 Brethren schism.) Cessationism/continuationism,
Calvinist/Arminian soteriology, and paedobaptist/credobaptist views fall in the
same not-flaggable category by default, absent some further idiosyncratic or
divisive element specific to the person.

Flagged figures may be included but must:
- Have `"flagged": true` in their JSON entry
- Have a `"footnote"` field with a specific, factual, charitable note — naming
  the concern plainly without excusing it or dwelling on it
- Be marked for mandatory human review before publishing
- Display the footnote visibly at the bottom of their page

---

## Exclusion Vetting Checklist

Before generating content for any person, confirm all of the following:
1. Trinitarian orthodox faith (Father, Son, Holy Spirit)
2. Salvation by grace through faith in Christ's atoning work — not by sacrament or works
3. No affiliation with excluded groups listed above
4. If any doubt exists — flag for human review, do not silently include

---

## Two Story Versions Per Person

Both versions follow a **three-paragraph structure**:
1. Who they are (background, calling, key facts)
2. What they're known for — for hymn writers, name their most famous hymns
3. A short story or moment that illustrates their faith

The Wikipedia link on each page provides further context — the story itself need not be exhaustive.

### Adult Version
- Richer theological and historical context
- May reference doctrine, historical setting, church history
- Suitable for use in adult Bible study or worship service
- **Preferred length ~200 words; hard cap 250 words**

### Family Version
- Simpler vocabulary, narrative-focused
- Engaging for children aged 8–14
- Avoids complex theology but retains the gospel thread clearly
- **Preferred length ~100 words; hard cap 125 words**

Both versions must:
- Be factually accurate to the sourced material
- Point to Christ and contain a salvation-by-faith thread
- Avoid invented dialogue or unverified anecdotes

### Home Page Featured Person

The home page's daily "Featured Person" box (`renderFeaturedPerson()` in
`js/app.js`) shows an excerpt of one of the two story versions. Default to
the **adult ("for worship and teaching") version**. A person can be given a
recorded preference for the family version instead by setting
`"featured_story_preference": "family"` on their JSON entry — omit the field
entirely for the (default) adult version.

---

## Image Requirements

### Publication Rule
- **All published portrait images are AI-generated — no third-party image is ever
  published on the site under any circumstances**
- Every published image has the caption text **burned directly into the image file**
  as a visible strip at the bottom, exactly:

  > AI-generated image — no copyright claimed

  This is done automatically by `_build/lineart.py` immediately after generation
  using PIL (`stamp_caption()`). The text is embedded in the JPEG itself — it is
  not only an HTML caption.

### Image Generation Process
AI portraits must be generated using a **reference image** to ensure visual and
historical accuracy. The reference image:

1. Must be either a **public domain image** (Wikimedia Commons or other verified
   public domain source) **or** an image **personally selected and approved by the
   site owner**
2. Is used solely as a visual reference for the AI generation tool — it is never
   uploaded to the site or distributed
3. Must be recorded in the JSON entry's `prompt_image_source` field for
   reproducibility and audit purposes

### Why This Matters
Using a verified reference image grounds the AI portrait in documented historical
appearance rather than plausible fiction. It also means every image can be traced
back to a specific, approved source.

### JSON Image Schema
```json
"image": {
  "file": "william-carey.jpg",
  "prompt_used": "Photorealistic portrait of William Carey, English Baptist missionary, late 18th century, wearing dark clerical coat, serious and determined expression, historically accurate to 1790s dress",
  "prompt_image_source": "https://commons.wikimedia.org/wiki/File:William_Carey.jpg — public domain, published before 1931",
  "caption": "AI-generated image — no copyright claimed",
  "redistribution_safe": true,
  "redistribution_note": "Published before 1931 — clear public-domain claim, no caveat."
}
```

- Store `prompt_used` and `prompt_image_source` in the JSON for every entry
- If no approved reference image exists yet, set `"image": null` until one is sourced
- `redistribution_safe` / `redistribution_note` — this is a **separate** question from
  "is this good enough to use as an AI-generation reference." It asks: is the actual
  source photo (not the AI portrait) confirmed safe to republish as-is somewhere off
  the site (e.g. a scheduled Facebook post)? Set `true` only when the source note is
  an unambiguous public-domain claim with no caveat, resolvable to a direct file (a
  `commons.wikimedia.org` URL). Default `false` whenever the note hedges ("reference
  only", "URAA may apply", "no known copyright restrictions", a CC-licensed personal
  permission grant, etc.) or the source isn't a Commons URL. This field is never used
  by the website itself — only by the private Facebook scheduler in `_build/fb/`,
  which must not consider a person for a real-photo post unless this is `true`.

---

## Human Review System

Every person entry has a review status stored in JSON:

```json
"review": {
  "human_reviewed": false,
  "reviewed_by": "",
  "reviewed_date": ""
}
```

On the rendered page this displays as a badge:
- ✅ Reviewed for accuracy — when `human_reviewed: true`
- No badge at all — when `human_reviewed: false`

As of 2026-08-07, the site no longer displays a "⚠️ AI-generated — not yet
human reviewed" warning badge for unreviewed entries (`reviewBadgeHtml()` in
`js/app.js`, plus the equivalent inline logic for hymn cards/pages, now
returns `''` when `human_reviewed` is `false`). This is a deliberate choice
to de-emphasise the AI-generation angle in the site's public presentation —
it is not a change to the underlying editorial process. `human_reviewed`
still exists on every entry, still gates the ✅ badge, and still drives the
`review-status` filter on `people.html`/`hymns.html` — content should still
go through the same human review pass before Step 8 sets it `true`; the
change only affects whether the unreviewed state is surfaced to visitors.

---

## Copy to Clipboard

Every person page includes three copy buttons:
- **Copy Adult Story** — copies person name, dates, and adult story text
- **Copy Family Story** — copies person name, dates, and family story text
- **Copy Image** — copies the portrait image to clipboard using the Clipboard API

These buttons are intended for worship leaders copying content into presentations or
documents. Make them prominent and easy to find.

---

## JSON Schema — Person Entry

Each person is stored as a JSON object. The full schema is:

```json
{
  "id": "wang-ming-dao",
  "name": "Wang Ming Dao",
  "born": 1900,
  "died": 1991,
  "significant_dates": [
    {
      "date": "Jul 25, 1900",
      "event": "birth",
      "details": "Born in Beijing, China."
    },
    {
      "date": "Jul 28, 1991",
      "event": "death",
      "details": "Died in Shanghai, China, aged 91."
    }
  ],
  "nationality": "Chinese",
  "era": "20th Century",
  "region": "Asia",
  "tradition": "Independent evangelical",
  "flagged": false,
  "footnote": "",
  "topics": ["perseverance", "suffering", "faithfulness", "persecution"],
  "hymns": [],
  "wikipedia_url": "https://en.wikipedia.org/wiki/Wang_Mingdao",
  "source_summary": "Brief factual summary extracted from Wikipedia",
  "adult_story": "...",
  "family_story": "...",
  "image": {
    "file": "wang-ming-dao.jpg",
    "prompt_used": "Photorealistic portrait of Wang Ming Dao, Chinese Christian pastor, early 20th century, wearing simple Chinese clothing, serious and dignified expression, historically accurate",
    "caption": "AI-generated image — no copyright claimed"
  },
  "memorials": [
    {
      "type": "gravestone",
      "name": "Grave of Wang Ming Dao",
      "address": "Shanghai, China",
      "lat": 31.2304,
      "lng": 121.4737
    }
  ],
  "review": {
    "human_reviewed": false,
    "reviewed_by": "",
    "reviewed_date": ""
  }
}
```

### Significant Dates Schema

Each entry in the `significant_dates` array has:
- `date` — a string, formatted per precision available from the source:
  - Full date known: `"Jan 15, 1976"` (3-letter month, no leading zero on day)
  - Only month + year known: `"Jan 1976"`
  - Only year known: `"1976"`
  - Approximate/disputed per the source: prefix with `"c. "`, e.g. `"c. 1725"`
- `event` — one of: `"birth"`, `"death"`, `"martyred"`, `"saved"` (conversion/salvation experience), `"ordained"`, `"founded"` (founded/co-founded a church, mission, org, or school), `"published"` (a book, hymn, translation, or other written work), `"marriage"`, `"engagement"`, `"missionary travel"` (departed/arrived/settled as a missionary), `"baptism"`, `"other"`
- `details` — short (under 20 words) factual phrase, neutral tone, no invented dialogue. Can be `""` if nothing more needs to be said.
- `exclude_from_on_this_day` — optional boolean, omit unless `true`. Set on an individual event (not the whole person) to keep an otherwise-eligible full-precision date out of both "on this day" pickers (`app.js`'s homepage banner and `_build/fb/selector.py`'s FB scheduler) while still keeping the fact in the person's own timeline. See the exclusion policy below.

Rules:
- Every entry gets a `birth` event and either a `death` event **or** a `martyred` event — never both. Use `martyred` only for a violent death suffered specifically for the faith (executed, burned, beheaded, hanged for resistance to persecution, etc.) — imprisonment, torture, or persecution survived to a natural death (e.g. Richard Wurmbrand, Corrie ten Boom) still gets a normal `death` event.
- Include a `saved` event only if the source gives a reasonably specific date (at least a year) for the conversion/salvation experience — omit if the source is vague ("as a young man") with no date.
- Use `"ordained"`, `"founded"`, `"published"`, `"marriage"`, `"engagement"`, `"missionary travel"`, or `"baptism"` when an event matches that category cleanly. Episcopal consecration (becoming a bishop) is not the same rite as ordination — keep it under `"other"` rather than `"ordained"` unless it's genuinely the person's ordination to the priesthood/ministry.
- Include up to 3 events beyond `birth`/`death`/`martyred`/`saved` — combining `"ordained"`, `"founded"`, `"published"`, `"marriage"`, `"engagement"`, `"missionary travel"`, `"baptism"`, and `"other"` together, not 3 of `"other"` specifically — only for clearly-dated, well-documented events central to why the person matters (e.g. a famous hymn's composition date, ordination, founding of a ministry, a famous incident). Zero such events is fine if nothing solid exists — don't pad.
- Ground every date in Wikipedia (or another approved source) — never invent or guess a date. If uncertain, omit the event.
- Order the array chronologically.

**`exclude_from_on_this_day` policy** — "on this day" is meant to reverently commemorate a person's life and faith, not to relitigate church conflict or spotlight a person's ethically fraught actions toward someone else. Set the flag on a full-precision event when it falls into one of these categories, even though the fact itself still belongs in the timeline:
- An execution, persecution, or comparable act the featured person inflicted or was complicit in (e.g. John Calvin's role in Michael Servetus's execution — this is literally the concern behind Calvin's own `flagged`/`footnote`, so it must never be the thing the site celebrates on a given day).
- An excommunication (by Rome or otherwise) — factual and belongs in the timeline, but spotlighting it reads as anti-Catholic point-scoring rather than Christ-centered content.
- A denominational secession or schism (e.g. Abraham Kuyper's Doleantie secession, J. Gresham Machen founding a new denomination after being pushed out of the PCUSA) — celebrating a split, even a doctrinally-defensible one, looks like the site taking a side in ecclesiology.
- A public dispute or controversy between named, still-followed Christian figures or camps (e.g. Martyn Lloyd-Jones's 1966 call for separation, publicly opposed by John Stott) — spotlighting it looks like picking a side in a live debate rather than remembering history.

By contrast, martyrdom deaths (Hus, Cranmer, Tyndale, Lin Zhao, Wang Zhiming, etc.) are exactly what "on this day" should surface — reverent commemoration of suffering for the faith is core to the site's mission, not something to flag.

When adding a new person (or new `significant_dates` to an existing one), check any full-precision `"other"` event against this list as a standard part of the pipeline, alongside vetting and flagging the person themselves.

### Memorials Schema

Each memorial in the `memorials` array has:
- `type` — one of: `"gravestone"`, `"statue"`, `"plaque"`, `"monument"`, `"window"`, `"church"`, `"museum"`, `"library"`, `"archive"`, `"other"`
- `name` — short label for the memorial
- `address` — street address or descriptive location
- `lat` — decimal latitude
- `lng` — decimal longitude
- `open_to_public` — boolean, required whenever `type` is `"museum"`, `"library"`, or `"archive"`;
  omit for gravestones/statues/plaques/monuments/windows/churches, which are assumed
  publicly viewable. `true` means a member of the public can simply walk in during
  opening hours (a museum exhibit, a public library reading room, a cathedral library
  exhibition); `false` means it's a closed-stack research collection needing an
  appointment or reader registration — the normal case for a special-collections or
  manuscripts archive, even when described as open "by appointment" or "to accredited
  researchers." When unsure, check the institution's own visiting/access page rather
  than assuming.

Use `"memorials": []` when no confirmed physical memorials are known.
When adding a new person, research and populate memorials as part of the standard workflow.
For anyone who served as a pastor, vicar, minister, or similar church leadership role,
check whether the church building they served in is still standing — if so, include it
as a memorial with `"type": "church"`.

For anyone who was an author, scholar, missionary correspondent, or otherwise likely to
have left a body of personal papers, correspondence, or manuscripts, check whether a
named library, university, or seminary holds a personal papers/manuscript archive for
them — if so, include it as a memorial. Pick the type carefully rather than defaulting
to `"museum"`:
- `"museum"` — a genuine public exhibit space with open walk-in visiting hours, even if
  it also has an attached research archive (e.g. the Marion E. Wade Center at Wheaton
  College, or the Cowper & Newton Museum, Olney — both welcome walk-in visitors free of
  charge).
- `"archive"` — a closed-stack manuscripts/special-collections department: the normal
  case for "Papers of [Name]" entries at a university, seminary, or historical society
  archive. Set `"open_to_public": false` — see the Wheaton College Archives & Special
  Collections entries for the Auca martyrs, or the Christian Brethren Archive entry for
  F. F. Bruce, both at data/people.json.
- `"library"` — a national or major public/theological library where the institution
  and its reading room are open to any visitor, even though the specific manuscript may
  need requesting in advance (e.g. the National Library of Scotland, National Library
  of Wales, Yale Divinity School Library). Set `"open_to_public": true`.

Name the entry `"Papers of [Name] — [Institution] ([Collection name if notable])"` and
cite the institution's own special-collections page or an Archives Hub / finding-aid
record, not just a passing mention — a name-check in a biography is not enough to
confirm a dedicated archive exists.

---

## Quiz Questions

`data/quiz.json` is a flat array of trivia questions that power the homepage "Quiz
Question" box and the printable quiz generator (the print-quiz section of
`quiz.html`, driven by `js/app.js`'s `quiz-print-*` DOM ids — there is no
separate `quiz-print.html` file). Each entry:

```json
{
  "question": "What country did Hudson Taylor devote his life to reaching?",
  "answer": "China",
  "person_id": "hudson-taylor",
  "difficulty": 3
}
```

- `difficulty` — one of `1` (Easy), `3` (Medium), `5` (Hard). No other values are used.
  The calibration standard: a well-read Christian should get almost all difficulty-3
  questions right. `1`/`3` recall-type tiering (see below) only applies to
  household-name figures — someone a worship leader or Bible teacher with no
  specialist background in that particular era/movement would recognize by name
  unprompted (e.g. Martin Luther, C.S. Lewis, Billy Graham, John Bunyan). For
  anyone less broadly known (e.g. Ramez Atallah, Andrew Murray, Watchman Nee,
  J.C. Ryle), **every** question about them is difficulty `5`, even a simple
  book/name-identification type — the bottleneck is recognizing the person exists
  at all, not the type of fact asked, so it can never be an "easy" or "medium"
  question for a general reader. When in doubt about whether someone clears the
  household-name bar, default to `5`.
- `person_id` must match an existing entry in `people.json`.
- `hymn_id` — optional. Include it whenever the question is about a specific hymn
  (e.g. "Who wrote the hymn X?") **and** that hymn has its own entry in
  `data/hymns.json`. It must match that entry's `id`. Omit the field entirely
  (don't set it to `null` or `""`) when the question isn't about a hymn, or the
  hymn it names has no dedicated `hymns.json` page yet. `js/app.js`
  (`renderQuizQuestion`) uses it to link the homepage quiz box's answer to the
  hymn's story page instead of the writer's person page.
- Questions should be answerable from the person's `adult_story`/`family_story`/
  significant facts — not obscure trivia beyond what the page itself documents.
- Most people have 1–3 questions; vary the difficulty rather than making them all
  Medium. Keep the phrasing style consistent with existing entries (short, factual,
  "What/Who/Where..." questions with a short answer).
- Companion questions about the same hymn/person **may** name the author in
  their own text (e.g. "Complete this line from William Cowper's hymn X...").
  This used to be disallowed, because a "Who wrote the hymn X?" question
  (answer: the author's name) sitting on the same sheet as another question
  that named the author in its own text would give away the first question's
  answer before it was revealed. That's no longer a risk: both quiz-generation
  paths in `js/app.js` — `dailyDefaultQuizQuestions()` (the auto-picked 10 on
  `quiz.html`) and `addRandomQuizQuestion()` (the manual "add a question"
  button) — dedupe by `person_id`/`hymn_id`, so at most one question about a
  given hymn or person can ever appear on a generated sheet together. Reverted
  2026-07-23; see git history on `data/quiz.json` for the pre-2026-07-22
  phrasing if this policy changes again.

When adding a new person, also add 1–3 quiz questions for them to `data/quiz.json`
as a standard part of the pipeline, after connections are added (see Step 4 below).
When adding a new hymn story
to `data/hymns.json`, also add `hymn_id` to any existing quiz question about that
hymn (see above).

---

## Connections Dataset

`data/connections.json` is a flat array of directed, labelled relationships between
people already on the site — who converted whom, who mentored whom, who married
whom, who was martyred alongside whom, and so on. It powers the person page's
**Connections** section (replacing the old date-only "Contemporaries" widget),
rendered as a chain: `Person A — label — → Person B`.

```json
{
  "from": "cesar-malan",
  "to": "charlotte-elliott",
  "label": "led to faith in Christ",
  "type": "conversion",
  "mutual": false
}
```

- `from` / `to` — must match existing `people.json` ids.
- `label` — a short phrase, worded so `"{From's name} {label} {To's name}"` reads
  naturally (e.g. "married", "mentored", "led to faith in Christ", "composed the
  tune for his hymn X"). Grounded strictly in what the two people's `adult_story`/
  `family_story` text (or the `[[Name|id]]` cross-links within it) already states —
  do not research or invent a new relationship not already documented on the site.
- `type` — one of: `"conversion"` (led someone to faith), `"mentorship"`,
  `"influence"` (inspired/shaped without a direct discipling relationship),
  `"family"` (marriage, parent/child, siblings), `"collaboration"` (co-wrote,
  co-laboured, ministry partnership), `"martyrdom"` (died together/alongside),
  `"rivalry"` (public theological or personal dispute), `"milieu"` (same
  movement/circle, no specific documented interaction beyond that).
- `mutual` — `true` when the relationship is inherently two-directional (marriage,
  co-authorship, shared martyrdom, rivalry) so only one edge is stored instead of
  both directions; `false` for one-directional relationships (A converted B, A
  mentored B) where storing the reverse would misstate who acted on whom.
- Store each unordered relationship once — don't add both `A→B` and `B→A` for the
  same fact. For a group event (e.g. several missionaries martyred together), pick
  the best-known person as the hub and add one edge per other member rather than a
  full pairwise clique.

### Updating Connections When Adding a New Person

As a standard part of Step 4 (Update Cross-References) when adding a new person:
1. After wrapping mentions of existing people in `[[Name|id]]` links (and updating
   older pages to link back to the new person), check both directions of story text
   for any documented relationship — conversion, mentorship, marriage, collaboration,
   martyrdom, rivalry, or shared movement/circle.
2. Add one edge per documented relationship to `data/connections.json` following the
   schema above. Skip incidental mentions that aren't a real relationship (e.g. one
   person merely using another's hymn generations later).
3. If the new person has a `related_people` entry, check whether the relationship
   backing it is specific enough for a typed edge (conversion/mentorship/family/
   collaboration/martyrdom/rivalry) or only a shared-movement fact (`"milieu"`).

---

## Books Dataset

`data/books.json` is a flat array of two kinds of book, told apart by the
optional `kind` field:

- **Authored books** (no `kind` field): books **written by** people on the
  site. They power the person page's "📖 Books" section
  (`booksSectionHtml()` in `js/app.js`), headed "books they authored — a
  representative few, not exhaustive".
- **Biographies** (`"kind": "biography"`, added 2026-10-28): books **about**
  a person, by another author. They power a separate "📚 Biographies"
  section (`biographiesSectionHtml()`), headed "books about their life, in
  print from established publishers". See Biographies below.

Both sections show rows sorted by year, a hover tooltip showing `fb_summary`
(when it's non-empty), and a **Buy** button that runs an Amazon search by
ISBN (or by title + author when `isbn` is empty; see `bookBuyUrl()`, which
uses the biography's own `author` rather than the person's name).

```json
{
  "id": "the-mystery-of-providence",
  "person_id": "john-flavel",
  "title": "The Mystery of Providence",
  "year": "1678",
  "format": "Paperback",
  "isbn": "978-0-85151-104-7",
  "edition_note": "Modern reprint edition (Banner of Truth, Puritan Paperbacks, 1963); original work published 1678, predates the ISBN system.",
  "source": "https://openlibrary.org/books/OL8278376M",
  "cover_image_url": "",
  "cover_image_source": "",
  "fb_summary": "..."
}
```

- `id`: a unique kebab-case slug of the title. Add a short suffix (e.g.
  `-lyte`) if the slug already exists in the file.
- `person_id`: must match an existing `people.json` id. There is one author
  per entry, so for a co-written book (e.g. *Say and Seal*, by Anna and Susan
  Warner) use the site person's id and say it was co-written in `fb_summary`.
- `year`: the work's **original** publication year, even when the edition
  listed is a modern reprint. Use `"c. 1850"` or a range such as
  `"1529–1552"` when that's all the sources support. The page sorts on the
  first 4-digit number.
- `format`: `"Paperback"` or `"Hardcover"` for the specific edition listed.
- `isbn`: ISBN-13, hyphenated, for one real in-print or recent edition,
  confirmed against an Open Library edition record
  (`https://openlibrary.org/isbn/{isbn}.json`) or the publisher's page. Never
  guess an ISBN. Leave it `""` when no single edition fits, e.g. a tract sold
  only in multi-copy packs.
- `edition_note`: names the publisher/year of the listed edition and, for a
  reprint, says the original predates the ISBN system. For posthumous
  compilations of letters or journals, name the editor.
- `source`: the edition record you verified (prefer an Open Library
  `/books/OL…M` URL).
- `cover_image_url` / `cover_image_source`: leave both `""`. Third-party cover
  images are not published on the site (see Image Requirements; the
  non-compliant covers were removed 2026-07-19).
- `fb_summary`: 50–110 words, factual and Christ-pointing, grounded in
  Wikipedia/approved sources. Same rules as stories: no invented quotes and
  no claims beyond the sources. Despite the name, it is now used only for the
  person-page tooltip. The Facebook book-post format was retired (see
  `_build/fb/CLAUDE.md`).

**Which books qualify:** a work the person actually wrote that is named in
their Wikipedia article (works/bibliography section or body text) or another
approved source, *and* that has a buyable modern edition. Posthumous
editions of their own journals, letters or sermons count. Translations they
made, and hymnals or songbooks they only edited, don't count unless the
person is mainly remembered for that collection. Add 1–4 books per person,
choosing the best-known works over the obscure ones. Many people on the site
(martyrs, hymn writers known for one hymn, people who left no writings)
correctly have **no** books, so don't pad: a person with no qualifying book
simply gets no entry and the section doesn't render.

### Biographies

A biography entry uses the same schema plus three differences:

```json
{
  "id": "the-life-of-martyn-lloyd-jones-murray",
  "kind": "biography",
  "person_id": "martyn-lloyd-jones",
  "title": "The Life of Martyn Lloyd-Jones, 1899–1981",
  "author": "Iain H. Murray",
  "authorized": true,
  "year": "2013",
  "format": "Paperback",
  "isbn": "978-1-84871-180-8",
  "edition_note": "Banner of Truth Trust, 2013 edition. One-volume edition of Murray's authorized two-volume biography (1982, 1990).",
  "source": "https://openlibrary.org/books/OL25425209M",
  "cover_image_url": "",
  "cover_image_source": "",
  "fb_summary": ""
}
```

- `kind`: always `"biography"`.
- `id`: title slug plus the biographer's surname (e.g. `here-i-stand-bainton`),
  since two biographies of one person often share a short title.
- `author`: the biographer(s), shown as "by …" on the row. Use the full
  subtitle in `title`.
- `authorized`: `true` **only** when the title, subtitle or publisher calls it
  the authorized biography (e.g. *Andrew Murray: The Authorized Biography*,
  *Being Elisabeth Elliot: The Authorized Biography*). It shows an
  "Authorized" badge. Omit the field otherwise. Don't infer it from a family
  author or privileged access.
- `year`: the biography's own first publication year, not the subject's dates.
- `format`: leave `""` if the Open Library record doesn't state the binding.
  The row then just omits it.
- `fb_summary`: may be `""` (no tooltip). Only write one from the publisher's
  description or another source that actually describes the book's contents.
  Never summarize a book you haven't got a source for.

**Which biographies qualify:**
- A full-length biography of the person (not a chapter in a collective
  volume, and not a children's series title).
- Published by an established publisher: a university press, a trade house,
  or an established Christian publisher such as Banner of Truth, Crossway,
  Christian Focus, Eerdmans, Moody or CLC. Print-on-demand reprint houses
  (Kessinger, Creative Media Partners, Forgotten Books, Read Books, Legare
  Street, etc.) and self-publishing imprints (CreateSpace, Creation House,
  etc.) don't count.
- Still in print. Amazon and Google Books can't be queried from here, so
  the working test is an Open Library edition from 2000 or later by that
  publisher. Older ISBNs are acceptable only for well-known backlist titles
  that the same publisher still sells under the same ISBN (e.g. Banner of
  Truth's Dallimore *Spurgeon*).
- The subject's own autobiography or memoir goes under authored books, not
  here.

Add 1–2 per person, preferring an authorized biography first, then the
standard scholarly or popular one. Leave a person with none when nothing
qualifies, which is common for the less well-known people on the site.

---

## Hymn Stories

In addition to person biographies, the site publishes standalone **hymn story**
pages — the documented history behind an individual hymn (who wrote it, when,
the occasion, and the Scripture it is grounded in), distinct from the story of
the hymn's writer as a person. These live in `data/hymns.json` and render via
`hymn.html?id=...`, indexed at `hymns.html`.

A hymn only qualifies for a `hymns.json` entry if its composition is
**well-documented**: a specific, verifiable date, occasion, or Scripture basis
confirmed by Wikipedia or another approved source — not just "person X wrote
this hymn" with no further detail. Popular but apocryphal backstories (e.g.
the "sheltering in a storm-cleft rock" legend behind Toplady's "Rock of Ages")
must not be published as fact; state only what is confirmed, and note
explicitly in the story text when a well-known legend is disputed or
unconfirmed (see the "A Mighty Fortress" and "God Moves in a Mysterious Way"
entries in `data/hymns.json` for the pattern).

Before writing a hymn's story, verify who actually wrote the words versus the
music — many hymns are credited on a person's page to whoever the site's
biography is about, even when they only composed the tune (e.g. Ira Sankey)
or added a refrain to someone else's text (e.g. Robert Lowry's refrain on
Annie Hawks's "I Need Thee Every Hour"). The `hymns.json` story text itself
must credit authorship accurately regardless of which person the entry's
`person_id` points to — do not let the site's person-centred structure imply
sole authorship where none exists.

### JSON Schema — Hymn Entry

```json
{
  "id": "amazing-grace",
  "title": "Amazing Grace",
  "person_id": "john-newton",
  "year": "1772/1773",
  "scripture_basis": "1 Chronicles 17:16-17",
  "topics": ["grace", "conversion", "redemption"],
  "wikipedia_url": "https://en.wikipedia.org/wiki/Amazing_Grace",
  "adult_story": "...",
  "family_story": "...",
  "review": {
    "human_reviewed": false,
    "reviewed_by": "",
    "reviewed_date": ""
  }
}
```

- `person_id` must match an existing entry in `people.json` (or be `null` for
  a carol, see Christmas Carols below) — this is the only
  link between a hymn and its writer; `people.json` itself is never modified
  to add a reverse reference. `js/app.js` computes the reverse lookup at
  render time (`hymnWriter()`, `hymnTitleLinkHtml()`), so a person's `hymns`
  array (plain title strings) automatically links to the matching hymn page
  when one exists, and falls back to plain text when it doesn't.
- `topics` reuses the same taxonomy as `people.json` topics, for consistent
  filtering.
- `wikipedia_url` should point to the hymn's own dedicated Wikipedia article
  when one exists and has been confirmed to load (many famous hymns have
  one); otherwise fall back to the writer's Wikipedia URL rather than guess
  at an article slug that may not exist.
- Same `adult_story` (~200 words preferred, 250 hard cap) / `family_story`
  (~100 words preferred, 125 hard cap) two-tier system and `review` block as
  person entries — see Two Story Versions Per Person and Human Review System
  above; the same rules apply (grounded in sources, Christ-centred, no
  invented dialogue).
- Hymns do not have portrait images, `flagged`/`footnote`, `memorials`, or
  `significant_dates` fields — those are person-specific.

### Christmas Carols

Carols live in `data/hymns.json` like any other hymn, marked `"carol": true`,
and are listed on `carols.html` (the hymn index limited by `data-carols-only`
on `#hymn-grid`) and through the Collection filter on `hymns.html`.

**Carols only:** a carol may have a story page even when its writer has no
`people.json` entry (doesn't qualify, or is unknown). Then set
`"person_id": null` and add:
- `writer_name`: plain text, never linked (e.g. `"Phillips Brooks"`, `"Unknown"`).
- `writer_note`: one short factual line, naming any theological concern plainly
  and crediting the tune.

The story stays on the carol, its Scripture and Christ, and does not become a
profile of the writer. This exception (Andrew, 2026-12-27) does not extend to
other hymns, which still need a writer in `people.json`. A writer from an
excluded group is a case-by-case decision for Andrew.

A carol needs a real story behind it. Good words alone are not enough (Andrew,
2026-12-27). On that basis Silent Night, O Come All Ye Faithful, O Holy Night,
I Heard the Bells on Christmas Day, In the Bleak Midwinter and While Shepherds
Watched Their Flocks were considered and declined.

### Adding a New Hymn Story

1. Confirm the hymn's composition is well-documented per the bar above —
   research its own Wikipedia article if one exists, or the relevant section
   of the writer's article.
2. Verify actual authorship (words vs. music) before writing the story; credit
   accurately even if it complicates a clean attribution to the `person_id`.
3. Write the JSON entry following the schema above, with `"review": {"human_reviewed": false, ...}`.
4. Append it to `data/hymns.json`.
5. Run `python3 _build/generate_sitemap.py` and `python3 _build/generate_llms_txt.py`
   to pick up the new hymn page.
6. Commit `data/hymns.json`, `sitemap.xml`, `llms.txt`, and `llms-full.txt`
   together.

---

## What's New Feed

`data/whats-new.json` is a flat array powering the home page "What's New"
sidebar box (`js/app.js` `renderWhatsNew()`), replacing what used to be a
hardcoded `<ul>` in `index.html`. Only the 4 most recent entries (by `date`)
are displayed; older entries stay in the file as history.

```json
{
  "date": "2026-07-19",
  "label": "Jul 19, 2026",
  "title": "Books",
  "href": "people.html",
  "text": "browse the books each person wrote, right from their profile."
}
```

- `date` — ISO `YYYY-MM-DD`, used for sorting.
- `label` — display string, e.g. `"Jul 19, 2026"`.
- `title` — 1-3 words naming the feature.
- `href` — the page a visitor would click through to.
- `text` — one short factual sentence (lowercase start, ~7-12 words) of what
  changed. No marketing language.

### Kept Current Automatically

`_build/generate_whats_new.py` drafts new entries from git history instead
of from commit messages — Andrew's commit messages are frequently one word
("Quiz", "Header", "Approvals") and occasionally describe work that isn't
actually live yet (e.g. the 2026-07-18/19 "Hymn Tunes" and "Quotes" commits
added new `data/hymns.json` / `data/quotes.json` fields that no page renders).
The script instead inspects which files a commit actually touched:

- Any commit touching `js/app.js`, `css/style.css`, or a root `*.html` file
  is treated as a live, user-facing change.
- A commit touching only `data/*.json` is checked two ways before being
  trusted as live: (1) is that JSON file even fetched by `app.js` at all
  (catches `data/quotes.json`, which nothing loads), and (2) do the specific
  new keys it added appear anywhere in `app.js`/the HTML templates (catches
  a new field added to an *already-loaded* file, like `hymns.json`'s
  `audio` field, that still isn't rendered anywhere).

It drafts each new live entry via the Claude API (same `Anthropic` client
pattern as `_build/fb/content.py`) and writes `data/whats-new.json` directly
— no human review gate, per Andrew's instruction (2026-07-21) — then commits
and pushes that one file, the same scoped-commit pattern as
`fetch_pageviews.py`. State (last processed commit, and topics seen but not
yet live) lives in `_build/whats_new_state.json`, which is machine-local and
gitignored like the rest of `_build/`.

Set up (2026-07-21): task "Lives of Faith - Whats New" runs weekly, Mondays
at 7:05 AM, via `C:\Users\andya\lives-of-faith-whats-new.bat`, which shells
into WSL the same way `lives-of-faith-fetch-pageviews.bat` does (see
`_build/PAGEVIEWS.md`'s Windows Task Scheduler section for the pattern).
Output logs to `_build/whats_new.log` (gitignored). Recreate or change the
schedule from a WSL shell:

```bash
schtasks.exe /Create /TN "Lives of Faith - Whats New" /TR "C:\Users\andya\lives-of-faith-whats-new.bat" /SC WEEKLY /D MON /ST 07:05 /F
```

---

## Hymn Audio in Facebook Posts (Small Church Music)

Dianne Shapiro (Hymnary.org, Calvin University) granted written permission on
2026-07-20 to use **Small Church Music (SCM)** hymn recordings (organ/piano,
performed by Rev. Clyde McLennan, indexed at `hymnary.org/hymnal/scm`) in
videos posted to the Lives of Faith **Facebook page**
(facebook.com/profile.php?id=61591251525310) — e.g. a person's portrait paired
with the SCM recording of their hymn. Condition: **credit Small Church Music
and Hymnary.org** on the video/post.

This permission is scoped to Facebook only. It does **not** extend to
publishing SCM audio (or any third-party audio) on the website itself —
`livesoffaith.org` stays 100% AI-generated / copyright-free content per the
Image Requirements policy above, and Andrew has decided not to make an
exception for hymn audio even though permission exists. Do not add an audio
field to `hymns.json` or embed SCM recordings on any site page.

As of 2026-07-20 this Facebook hymn-video feature has not been built —
permission was secured but the `_build/fb/` pipeline has no audio/video
posting yet. See `_build/fb/CLAUDE.md` for scheduler architecture if this is
picked up later.

---

## Site Architecture

The site is a **flat static site** hosted on GitHub Pages. No backend, no database,
no server-side code. All data lives in JSON files. All filtering is client-side JavaScript.

### Directory Structure

```
/                        ← site root
├── index.html           ← home page: search/filter UI, featured person, quiz box, what's new
├── people.html          ← full person directory with search/filter
├── person.html          ← single person template page
├── hymns.html           ← hymn story index + search/filter UI
├── hymn.html            ← single hymn story template page
├── carols.html          ← Christmas carols index (see Christmas Carols above)
├── connections.html     ← relationship graph UI
├── timeline.html        ← chronological timeline of significant_dates across people
├── map.html             ← memorials + places map
├── quiz.html            ← quiz box + printable quiz generator
├── about.html           ← about the site, methodology, disclaimer
├── list_people.py       ← standalone CLI helper, not part of the live site (see below)
├── manifest.webmanifest ← PWA web app manifest (name, icons, theme colour) — see PWA below
├── sw.js                ← PWA service worker (offline caching) — see PWA below
├── apple-touch-icon.png ← 180px opaque home-screen icon for iOS
├── css/
│   └── style.css
├── js/
│   ├── app.js           ← filtering, search, rendering, clipboard logic for every page above
│   ├── consent.js       ← cookie-consent banner for Google Analytics
│   └── pwa.js           ← registers sw.js + "new version available" refresh prompt
├── data/
│   ├── people.json             ← all person entries
│   ├── hymns.json              ← all hymn story entries (see Hymn Stories above)
│   ├── connections.json        ← relationships between people (see Connections Dataset above)
│   ├── quiz.json                ← trivia questions (see Quiz Questions above)
│   ├── places.json              ← museums/libraries/archives not tied to one person
│   ├── books.json               ← books written by people on the site, plus biographies of them, rendered on person pages (see Books Dataset above)
│   ├── historical_events.json   ← general church-history events shown alongside people on timeline.html
│   ├── whats-new.json           ← home page "What's New" feed (see What's New Feed above)
│   ├── pageviews.json           ← GA4 view counts per person/hymn (see _build/PAGEVIEWS.md)
│   ├── verses.json              ← Scripture text keyed by reference, used for topic/verse lookups
│   └── quotes.json              ← quotes by person id, rendered as the person page's "In Their Own Words" section (see note below)
└── images/
    ├── portraits/       ← all AI-generated portraits
    ├── icons/           ← PWA app icons (192/512, plus maskable variants)
    └── logos/           ← site/social branding assets (favicon source, FB cover/profile images)
```

`list_people.py` just prints all people sorted by surname — a standalone
debugging helper, not called by `app.js` or any page.

`quotes.json` (rendered since 2026-11-02 by `quotesSectionHtml()` in
`js/app.js`, `iconic` before `well_known`, each with a Copy button) holds
`id`, `person_id`, `quote`, `source`, `source_url`, `confidence`, `renown`
(`"iconic"`/`"well_known"`) and `topics`. Only add a quote you can trace to
the person's own writing or a contemporary report via Wikipedia, Wikiquote's
sourced (not "Disputed"/"Misattributed") section, or a primary text. Popular
lines often fail this test (e.g. Luther's "Here I stand", Liddell's "I feel
His pleasure" from *Chariots of Fire*, Borden's "No reserves, no retreats, no
regrets"), so leave them out. When a famous line is genuine but has a
wrinkle, say so in `source`, as the Jim Elliot entry does for its Philip
Henry origin.

### Progressive Web App (PWA)

The site is installable to a phone/desktop home screen and works offline.
Three checked-in files provide this, plus a small tag block in every page's
`<head>` (manifest link, `theme-color`, apple-touch-icon, `apple-mobile-web-app-*`
meta, and `<script src="js/pwa.js" defer>`):

- **`manifest.webmanifest`** — app name, `start_url`, `display: standalone`,
  `background_color` (`#f9f8f5`), `theme_color` (`#1c3d5a`), the icon set, and
  four `shortcuts` (Today / People / Hymns / Quiz). All URLs are relative to the
  site root.
- **`sw.js`** — the service worker. Precaches the app shell (all 11 HTML pages,
  `css/style.css`, the three `js/*.js` files, header logo, app icons) on install.
  At runtime: HTML navigations are **network-first** (so daily content stays
  current, falling back to cache then to the cached home page when offline);
  `data/*.json` and CSS/JS are **stale-while-revalidate**; portraits are
  **cache-first** with a 120-item cap. Cross-origin requests (Google Analytics,
  Leaflet/OpenStreetMap tiles on `map.html`) are passed straight through and
  never cached. **Bump `CACHE_VERSION` in `sw.js` whenever the precached shell
  list changes** — otherwise ordinary content/JS/CSS deploys still propagate on
  their own within a visit or two via stale-while-revalidate.
- **`js/pwa.js`** — registers `sw.js` on `load`; when a new worker has been
  installed it shows a small bottom-centre "new version available / Refresh"
  toast that calls `postMessage('SKIP_WAITING')` and reloads. No-ops on browsers
  without service-worker support.
- **`images/icons/`** + **`apple-touch-icon.png`** — regenerate from
  `images/logos/livesoffaith_logo_1024.png` if the logo changes; the maskable
  variants sit on a `#1e2a38` square (the logo disc's own fill colour) so the
  safe-zone crop is seamless.

The service worker only ever caches same-origin `GET`s, so it does not affect
the private `_build/` automation (Facebook scheduler, pageview fetcher, etc.),
which is all server-side.

### Build/Process Scripts (Private — Never Pushed to GitHub)

All scripts live in `_build/` which is in `.gitignore`.
A separate private GitHub repo backs up the build scripts.

```
_build/
├── lineart.py            ← generates AI portrait engravings via Replicate ControlNet (Step 6 below)
├── generate_images.py    ← legacy DALL-E 3 portrait generator, superseded by lineart.py
├── stamp_portraits.py    ← backfill helper: burns the caption strip onto portraits already on disk
├── generate_sitemap.py   ← regenerates sitemap.xml (run after adding any person or hymn)
├── generate_llms_txt.py  ← regenerates llms.txt / llms-full.txt (run after adding any person or hymn)
├── generate_whats_new.py ← drafts data/whats-new.json entries from git history
├── fetch_pageviews.py    ← pulls GA4 view counts into data/pageviews.json (see _build/PAGEVIEWS.md)
├── review_server.py      ← local human-review tool backing review.html (see _build/REVIEW.md)
├── count_event_days.py   ← reports how many calendar days have a significant_dates match
├── animate.py            ← prototype: animates a portrait into a short looping video, unshipped
└── fb/                   ← private Facebook post-scheduling + Instagram cross-posting pipeline
```

`generate_images.py` is not part of the current add-person workflow — kept
for reference only. `animate.py` has not been promoted into the standard
add-person pipeline. `fb/` is documented separately in `_build/fb/CLAUDE.md`
(architecture) and `_build/FACEBOOK_SCHEDULING.md` (operating instructions).

There is no longer a separate `fetch_wikipedia.py` / `generate_stories.py` /
`generate_prompts.py` / `vetting.py` pipeline or `prompts/` template
directory — in current practice Claude Code performs vetting, Wikipedia
research, story drafting, and image-prompt writing directly in conversation
per the Step 1–10 workflow below, rather than through standalone scripts.

---

## Search and Filter

The site must be searchable and filterable by:
- **Person name** (text search)
- **Sermon / theological topic** (e.g. grace, suffering, perseverance, prayer,
  cross, resurrection, missions, martyrdom)
- **Hymn title** (where applicable)
- **Region** (UK/Ireland, North America, Africa, Asia, Latin America, Europe, Oceania)
- **Era** (Reformation, 17th Century, 18th Century, 19th Century, 20th Century,
  21st Century)
- **Review status** (reviewed / unreviewed)

All filtering happens client-side with no page reload.
Search is case-insensitive and matches partial strings.

---

## Reliable Sources

Use these sources for factual grounding. Wikipedia is primary for biography.
Others supplement for hymn and theological detail.

- **Wikipedia** — primary biographical source
  API: `https://en.wikipedia.org/api/rest_v1/page/summary/{title}`
- **Hymnary.org** — hymn metadata and biographical notes
- **CCEL (Christian Classics Ethereal Library)** — ccel.org — public domain texts
- **Dictionary of National Biography** — via Wikisource for UK figures

---

## Build Sequence (Iterative)

When building the site proceed in this order:

### Phase 1 — Foundation
1. Create the directory structure above
2. Create `people.json` with 5 seed entries (see Seed People below)
3. Build `index.html` with search/filter UI and person card grid
4. Build `person.html` template rendering from JSON
5. Build `app.js` with filtering and clipboard logic
6. Build `style.css` — clean, readable, worship-appropriate design

### Phase 2 — Build Scripts (private)
1. Write `fetch_wikipedia.py` — fetch and cache Wikipedia summaries for each person
2. Write `vetting.py` — apply exclusion checklist
3. Write `generate_stories.py` — call Claude API with sourced facts to generate
   both story versions
4. Write `generate_prompts.py` — build AI image prompts from biographical data

### Phase 3 — Content Population
1. Run build scripts for the initial 20 people list
2. Human review pass on all generated content
3. Update `human_reviewed` flags
4. Generate images using prompts

### Phase 4 — Expand
1. Add remaining people from the full list
2. Refine filtering and search
3. Add about page with methodology and disclaimer

---

## Seed People (Start With These 5)

1. **Wang Ming Dao** — Chinese pastor, suffered imprisonment for refusing to
   compromise with communist authorities
2. **John Newton** — English slave trader converted to faith, wrote Amazing Grace
3. **Fanny Crosby** — American blind hymn writer, wrote over 8,000 hymns
4. **Samuel Ajayi Crowther** — first African Anglican bishop, Nigerian, former slave
5. **John Bunyan** — English preacher and author of Pilgrim's Progress,
   imprisoned for his faith

---

## Design Principles

- Clean, readable, and dignified — appropriate for worship context
- Works well on mobile — worship leaders often use phones or tablets
- Fast loading — fully static, no external dependencies beyond standard fonts
- Accessible — good contrast, readable font sizes
- No advertising. Google Analytics is used for page-view tracking (sets analytics cookies); disclosed on the about page — do not describe the site as tracking-free or cookie-free
- Neutral background, clear typography, portrait images prominent but not dominant

---

## Disclaimer Page

The about page must include:

- Statement of purpose — Christ-centred, grace-focused
- Explanation of the two-tier story system
- Statement that all images are AI-generated with no copyright claimed
- Explanation of the human review badge system
- Statement of exclusions and why (to avoid confusion, not condemnation)
- Invitation for corrections and suggestions
- Note that flagged figures have footnotes explaining concerns

---

## Local Development

To preview the site locally, run this from the project root:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser.

The site is fully static — no build step required. Changes to `data/people.json`,
HTML, CSS, or JS are visible immediately on page refresh.

---

## How to Add a New Person (Human Workflow)

This is the process the site owner follows to add a new person to the site.
Claude Code assists at each step when asked.

**Default behaviour:** when asked to "add [Name]", Claude Code does the full
pipeline without being asked separately for each step — source and download a
reference image, generate the AI portrait (Step 6), research and populate
`memorials`, research and populate `significant_dates` (see Significant Dates
Schema above), research and add any books they authored and any in-print biographies of
them to `data/books.json` (see Books Dataset above), update cross-references and the connections
dataset, then add quiz questions (Step 4, connections before quiz questions —
see Quiz Questions above) — not just write the JSON skeleton with
`"image": null` and `"memorials": []`. If no suitable public domain reference
image can be found, do not stop the pipeline — leave `"image": null` and
complete every other step (content, memorials, significant_dates, books,
biographies,
cross-references, connections, quiz questions, sitemap) anyway. Image sourcing and portrait generation (Steps 2
and 6) can be revisited later once a reference image turns up.

### Step 1 — Decide and Vet
1. Choose a person to add
2. Ask Claude Code to run the **Exclusion Vetting Checklist** on them
3. Claude will confirm: Trinitarian faith, salvation by grace, no excluded group
   affiliation, and whether a `"flagged": true` entry is needed
4. If vetting passes, proceed. If doubtful, do not add.

### Step 2 — Source a Reference Image
1. Search Wikimedia Commons for a portrait of the person
2. Confirm the image is **public domain** (check the licence on the file page)
3. Alternatively, select and approve another image you hold rights to
4. Note the Wikimedia Commons URL or file source — this will go into `prompt_image_source`
5. If no suitable public domain image exists, the person can still be added but
   `"image": null` until one is found

### Step 3 — Generate Content
Ask Claude Code:
> "Add [Name] to people.json. Wikipedia URL: [url]. Reference image: [url]."

Claude will:
- Fetch biographical facts from Wikipedia
- Run the vetting checklist
- Write the adult story (~200 words, 250 hard cap) and family story (~100 words, 125 hard cap)
- Write the image generation prompt
- Research and populate `significant_dates` (birth, death or martyred, saved
  if dated, up to 3 other well-documented dated events — see Significant
  Dates Schema above)
- Add the full JSON entry with `"image": null` and all fields populated
- Flag the entry if needed and explain why
- **Add books** they authored to `data/books.json` (1–4 entries, each with an
  ISBN verified against Open Library or the publisher, or none at all if they
  left no qualifying written work — see Books Dataset above), and say in the
  hand-off which books were added or why none were
- **Add biographies** about them to `data/books.json` (`"kind": "biography"`,
  1–2 in-print entries from established publishers, or none — see Biographies
  under Books Dataset above), and say in the hand-off which were added or why
  none qualified
- **Update `sitemap.xml`** to include the new person's URL (run `python3 _build/generate_sitemap.py`)
- **Update `llms.txt` and `llms-full.txt`** so AI assistants have the new person's
  content (run `python3 _build/generate_llms_txt.py`)

### Step 4 — Update Cross-References
Stories link to each other with the `[[Display Name|person-id]]` syntax (rendered
by `storyToHtml()` in `js/app.js`), so a new person's arrival can affect existing
pages as well as their own:
1. Search the new person's `adult_story` and `family_story` for names of other
   people who already exist in `people.json` (e.g. a mentor, convert, or
   collaborator) and wrap those mentions in `[[Name|id]]` links
2. Search existing people's `adult_story` and `family_story` text for plain-text
   mentions of the new person's name and convert them to `[[Name|new-person-id]]`
   links so older pages now point to the new one
3. Only link a name the first time it's mentioned in a given story paragraph —
   don't over-link
4. Confirm existing `topics` shared with the new person still make sense (no
   JSON change needed here, just a sanity check)
5. **Add connections** — see Connections Dataset above: add one typed, labelled
   edge to `data/connections.json` for every documented relationship the new
   person's story text (or an existing person's story text) reveals with someone
   already on the site
6. **Add 1–3 quiz questions** for the person to `data/quiz.json` (see Quiz
   Questions schema above) — do this after connections, since a connection
   can suggest a good quiz question (e.g. "Who led [X] to faith?")

### Step 5 — Review Content
1. Read both stories carefully
2. Check theological accuracy: does it point to Christ? Is the gospel thread clear?
3. Check factual accuracy against the Wikipedia source
4. If the entry is flagged, verify the footnote is accurate and charitable
5. Optionally run a **Copyscape check** on the story text before publishing:
   - Go to [copyscape.com](https://www.copyscape.com) → use the Premium Batch or
     paste-text check
   - Look for any phrases that have been reproduced verbatim from Wikipedia or
     other sources — AI occasionally mirrors source text without paraphrasing
   - Rewrite any flagged passages, then re-check
6. Request any changes from Claude Code before proceeding

### Step 6 — Generate the AI Portrait
1. Place the approved reference image in `_build/sources/[person-id].jpg`
2. Run the generation script:
   ```bash
   python3 _build/lineart.py --id [person-id]
   ```
   The script calls Replicate (ControlNet SDXL), saves the result to
   `images/portraits/[person-id].jpg`, then **automatically burns the caption
   "AI-generated image — no copyright claimed" into the bottom of the image file**
   via `stamp_caption()`. The caption strip is part of the image itself — it
   travels with the file if copied or downloaded.
3. Review the result in a browser — regenerate with `--force` if historically inaccurate
4. If this step is being run in a later session to backfill a portrait for a
   person originally added with `"image": null` (Steps 1–5, 7–10 already
   committed and pushed), remember that `images/portraits/[person-id].jpg` is
   a new untracked file — it must be `git add`ed alongside the updated
   `data/people.json` when you commit this portrait, the same as Step 10 does
   for a brand-new person

### Step 7 — Update the JSON
Ask Claude Code to update the entry:
> "Update [person-id] image: file=[person-id].jpg, prompt_image_source=[url]"

Or edit `data/people.json` directly:
```json
"image": {
  "file": "person-id.jpg",
  "prompt_used": "...",
  "prompt_image_source": "https://commons.wikimedia.org/...",
  "caption": "AI-generated image — no copyright claimed"
}
```

### Step 8 — Mark as Reviewed
Once you are satisfied with the content and image, set:
```json
"review": {
  "human_reviewed": true,
  "reviewed_by": "Andrew",
  "reviewed_date": "YYYY-MM-DD"
}
```
The ✅ badge will then appear on the published page.

### Step 9 — Update Sitemap and llms.txt
Run the sitemap and llms.txt generators to add the new person and update dates:
```bash
python3 _build/generate_sitemap.py
python3 _build/generate_llms_txt.py
```
This regenerates `sitemap.xml`, `llms.txt`, and `llms-full.txt` from
`data/people.json` automatically.

### Step 10 — Commit and Push
```bash
git add data/people.json data/books.json data/quiz.json data/connections.json sitemap.xml llms.txt llms-full.txt images/portraits/[person-id].jpg
git commit -m "Add [Name]"
git push
```

---

## Periodic Site Maintenance

Run these checks occasionally — roughly every time a new batch of people is added,
or before any public promotion of the site.

### Copyscape Content Check
AI-generated text can occasionally reproduce Wikipedia or other source text verbatim
without paraphrasing properly. Check story text for plagiarism periodically:

1. Go to [copyscape.com](https://www.copyscape.com)
2. Use **Copyscape Premium** (batch mode or paste-text check) to check each
   person's adult and family story
3. If any passages match external sources too closely:
   - Ask Claude Code to rewrite the flagged passage with different phrasing
   - Re-check until clean
4. For bulk checking once the site is live: use the **Copyscape API** or the
   **CASSIA** batch checker to submit all page URLs at once

Note: images are AI-generated and carry no copyright, so image plagiarism is not
a concern. The Copyscape check covers text only.

### Image Audit
Periodically confirm that no non-AI images have crept into `images/portraits/`:
```bash
# All portraits should be listed in people.json with image.file set
python3 -c "
import json; data=json.load(open('data/people.json'))
files = {p['image']['file'] for p in data if p.get('image')}
print('Expected:', sorted(files))
"
ls images/portraits/
```

Any `.jpg` file in `images/portraits/` that is not listed in `people.json` should
be investigated and removed.

---

## What Claude Code Should Do First

1. Read this entire CLAUDE.md before doing anything
2. Confirm understanding of the theological requirements
3. Create the directory structure
4. Create `people.json` with the 5 seed entries
5. Build the site phase by phase as described above
6. Ask before making any theological judgement calls not covered by these instructions
7. Never generate content for a person without first confirming they pass the
   vetting checklist
