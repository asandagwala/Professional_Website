# Handover: Asanda Dunn's professional website

Read this first if you are Claude (or anyone) picking this project up on another device.

## What this is

**Live:** https://asanda-dunn.vercel.app (main link) · https://asandagwala.github.io/Professional_Website/ (GitHub Pages mirror, rebuilds automatically on every push to `main`).

- **Vercel** project `asanda-dunn` is deployed from the CLI, not linked to GitHub. After changes, redeploy with `npx vercel deploy --prod --yes` from the repo root, logged in as her Vercel account. `.vercelignore` keeps HANDOVER.md and cv/cv-source.html off Vercel. Optional: connect the Vercel project to the GitHub repo in the Vercel dashboard so it deploys on every push too.
- **GitHub Pages:** Settings → Pages → deploy from `main`, root. `.nojekyll` makes it serve files as they are.

A personal website for **Asanda Dunn**, an IT business analyst and software engineer in Cape Town. It works as a professional CV with depth and personality. It is not a personal blog or vlog.

- Repo: https://github.com/asandagwala/Professional_Website (branch `main`)
- Clone it from GitHub, not from any local scratch folder.

## What Asanda wants (read this carefully)

1. **Professional first.** It must read as a strong CV for business analysis and software roles. Earlier drafts undersold her skills and felt too personal. Lead with substance: experience, projects, skills, qualifications.
2. **Show, don't tell.** Her life story (mechanical fitting, law, running a business, divorce, starting over in tech) should come through *indirectly*, using creative devices, not as a confession. She rejected copy that just pasted her biography onto the page.
3. **Her voice.** She writes on Substack (https://asanda554413.substack.com/profile/posts). Short, plain, declarative sentences. Contrasts ("I speak business. I speak code."). Understated about hard things. No exclamation marks. South African / British spelling (organisation, analyse, programme).
4. **Creative layout with live movement.** An editorial "folio" aesthetic: cream, sand and rust palette, serif display type, animations on scroll.
5. **Her core belief:** software should be built for the people who use it, not to show off developer skills. Her strength is translating between technical and non-technical people. Code Your Future (2026 ITP cohort) gave her strong feedback on exactly this.

### Things she loved
- The **translator card** (`#translate`). It types out client quote → user story → Given-When-Then → Java code. Keep it.
- The **lexicon** (horizontal scroll of dictionary-style words: Tolerance, Compliance, Corrosion, Brownfield, Refactor, Ubuntu). The wording there is hers. Don't rewrite it.
- The editorial photo plate in the hero. The tan panel behind it was removed: she called it "a massive brown square". Do not add large decorative colour blocks.

### Things she disliked (don't bring back)
- A vlog or confessional tone.
- Hero tiles or badges overlapping the buttons (too cluttered).
- "Load-bearing" and "Tender" lexicon entries.
- The arch-shaped hero photo.
- "Still studying". Use "lifelong learner" framing instead.
- "N3" in the mechanical qualification. It is just "National Certificate in Mechanical Engineering: Fitting and Machining".
- Making MASLink about her. MASLink is a **brand she co-founded**. Describe the brand neutrally and give her role as "Co-founder".

## Change log (newest first)

- **2026-12-07** CWG Auto's web address, cwgauto.co.za (confirmed by her), added: linked in the website's Freelance Web Developer list, and shown on the main CV and the NSI CV. Phone number added to the private NSI CV and cover letter only; the public CV and site still show none.
- **2026-12-07** NSI application (private, `cv/applications/`): CV combined with the best of a Gemini draft she shared, kept in our two-column layout and at two pages. Now uses her full name, Asanda Pretty Dunn (as on her transcript and certificates), the title "Website Administrator & WordPress Web Developer", one freelance role with a "Websites I build and manage" list (including Imvelaphi and her own site), a "Content publishing" skills group, WeThinkCode_ credits and Semester 3 scores (checked against the transcript), and two referees. Pink accent replaced with rust #a64b25 in the CV and cover letter. POPIA added after she confirmed she handles personal information under it (profile, freelance role, skills). Left out from the Gemini draft because they are unconfirmed: the Healing Botanicals platform, and claims like "uninterrupted uptime".
- **2026-12-07** Pink removed for a more professional look (her request; she likes the layout). The `--rose` colour variable is gone: accent words in headings and story links now use `--rust` (#b0532c, the same red as the CV headings). The top bar is off-white `rgba(251,249,246,.96)` instead of pink. Accent words on dark photos and the dark footer use soft gold #d4af5f. To bring the pink back, revert this commit.
- **2026-12-07** Added her certificate "GenAI Course for Professionals", WeThinkCode_ (completed 2 November 2026), first in the certificate lists on the website, the main CV and the NSI CV. The certificate itself is not published.
- **2026-12-07** CVs made ATS-friendly (checked by extracting the PDF text with `pdftotext`, which is roughly what an ATS reads). Main CV: letter-spacing on the capitals cut from up to .24em to .03–.06em, because wide spacing split words ("B U SINESS A NA LY ST"); skills rows now put each label on the same line as its list (hanging indent, not a grid column); education and certificate years now follow the name on the same line. NSI CV (private): headings now say "Website administration experience" and "Web development experience" so ATS systems spot the experience sections. Both still two pages. To check again: `pdftotext cv/Asanda-Dunn-IT-Business-Analyst-CV.pdf -`.
- **2026-12-07** Main CV contact line: Substack removed at her request and replaced with the website, asanda-dunn.vercel.app. Substack stays on the website itself. The NSI CV never had it.
- **2026-12-07** "View CV ↗" added beside every "Download CV ↓" (home hero, both footers). View opens the PDF in a new tab so the browser shows it; Download keeps the `download` attribute. The hero's "See how I work" button was removed because three buttons wrapped onto the skills strip on narrower screens; the menu still links to How I work.
- **2026-12-07** Web development experience added. Site: a new first Experience entry, "Freelance Web Developer" (2024 — Now: CWG Auto WordPress site and Zoho Mail, SN Health WordPress site, Bongiwe Sokhulu Projects and PB Maintenance sites in Richards Bay, 3C South Coast website as a volunteer, Imvelaphi for a client); intro now "Five roles across tech, engineering and law"; 3C entry now "Website Administrator and Digital Content Coordinator"; "WordPress & web development" added to the moving skills strip. Main CV: role line adds "Web Developer", new "Web development" skills row and experience entry; the separate Imvelaphi project entry was folded into the web role, and a few bullets were merged and spacing tightened (9.4pt, smaller margins) to keep it at two pages. To undo, revert this commit.
- **2026-12-07** Fixed the moving skills strip on phones. It was stuck and stacked because the Lexicon's mobile rule (`.track{flex-direction:column;transform:none!important}`) also matched the strip's `.track`. The Lexicon rules are now scoped to `#lexicon .track`, and the strip has `flex:none;width:max-content` so iPhone browsers don't squeeze it. Substack links now go to https://asanda554413.substack.com/profile/posts (site, outside page and main CV).
- **2026-12-07** outside.html photo heading is now her choice: script "the rest of me" over "Tea, purpose, and *a little bit of chaos.*" (replaces "yes, I jumped" / "Off the clock and slightly airborne."). Both CVs rebuilt; they show imvelaphi.site.
- **2026-12-07** Healing Botanicals card blurb replaced with her own text, word for word ("Herbs, daily rituals, and a personal mission to get more people drinking good tea."). All three outside.html cards are now in her own words.
- **2026-12-07** Foundation card blurb replaced with her own text, word for word ("Building the big-sister network I didn't have growing up.").
- **2026-12-07** Writing and the outdoors card blurb replaced with her own text, word for word ("a terrible-yet-committed runner", "survived 75 Hard (eventually)").
- **2026-12-07** outside.html heading over the skydive photo is now "Off the clock and *slightly airborne.*" (was "Who I am outside work."), under the script "yes, I jumped". It is sized to stay on two lines on the left of the photo.
- **2026-12-07** outside.html: third story, "In my spare time." (`#spare-time-story`), her own text word for word, with the Lion's Head photo. It mentions running after her divorce, ADHD, 75 Hard after about five failed attempts, Substack, saunas and cold plunges, and her bookshelf, with a playful nod to the Bible ("the number one bestselling book of all time", "the renewal of my mind"). These are her choices in her own words: they override the older rules about keeping the divorce indirect and leaving faith out, but only for her own text. The writing card links down to the story.
- **2026-12-07** Healing Botanicals story replaced with her own two paragraphs, word for word ("my body basically staged a protest", "that person who always has an herb for everything"). Her closing line now sits at the end of her second paragraph rather than as a separate italic line. Her version drops the "not a miracle cure" sentence; that was her choice.
- **2026-12-07** The three outside.html cards rewritten in the same light voice (Foundation: "a proper sisterhood"; Healing Botanicals: "make healthy habits taste like a treat"; Writing and the outdoors: "survived the 75 Hard challenge"). A Writing story was not written: ask her what she writes about and why first, and don't invent it.
- **2026-12-07** Both brand stories rewritten to sound like her: light-hearted, warm and human, not corporate or scripted. She wants people to feel they would be excited to meet her, and she does not want to come across as perfect or a jack of all trades. Foundation: her own two paragraphs, word for word ("guesswork", "without dying of embarrassment", "a proper sisterhood"). Healing Botanicals: same playful voice ("a plot twist called insulin resistance", "a very deep rabbit hole"), still saying plainly that tea is not a miracle cure and she is not a doctor.
- **2026-12-07** Foundation story replaced with Asanda's own text, used word for word (she found the earlier version "cliche and rehearsed"). It now ends with three focus areas as a list: safe spaces and mentorship, honest conversations about safe sex, and GBV and relationship safety. Her own version leaves out the teen-mom line, so do not add it back. Lesson: for personal stories, prefer her own wording over polished rewrites.
- **2026-12-06** outside.html: second story, "Why I started Healing Botanicals." (`#botanicals-story`), in her words: insulin resistance in her mid-twenties, alternative medicine and natural ways to help reverse it, losing more than 20 kg, a passion for healthy living, teas that are not a cure but support healthy habits against lifestyle diseases, wellness as a way of life. It closes with her line "The leaves of the earth are for the healing of nations." Keep the "not meant to cure anything" sentence: it stops the copy reading as a health claim.
- **2026-12-06** outside.html: new "stories behind the brands" section (`.bstories`, one `.bstory` row per brand) below the three cards. First story: "Why I started the Foundation." Asanda asked for it in her words: losing her mom at twelve, going through puberty alone and being too embarrassed to ask for sanitary towels, the Foundation as a safe space to talk about dating and relationships, being a teen mom at eighteen and talking openly about safe sex, and educating girls and women about GBV and safety in relationships. The Foundation card links down to it. Healing Botanicals and writing stories can be added as more `.bstory` rows.
- **2026-12-06** All three project cards now show real logos. MASLink: the emblem from the MASLink site (`images/maslink-mark.webp`, transparent background) on a white card. Uhuru: its icon copied from the Uhuru site's own SVG code, with the name and tagline "Where money moves freely." set in type, on warm paper. Imvelaphi: redrawn SVG on cream. The old drawn pictures (checklist, payment routes, family tree) were removed from the cards.
- **2026-12-06** Imvelaphi card shows the client's logo, redrawn as an inline SVG in `index.html` (colours sampled from her 120px logo file) so it stays sharp at any size. The link is now https://www.imvelaphi.site/.
- **2026-12-06** Tailored CVs and cover letters for job applications live in `cv/applications/`. That folder is gitignored and kept off Vercel, so it stays private on her computer.
- **2026-12-06** WeThinkCode_ qualification title corrected to "Occupational Certificate: Software Engineer (NQF 6)", as on her transcript.
- **2026-12-05** Projects heading is "Selected projects."; accent words use a soft dusty rose (`--rose`).

## Facts to keep straight

- Name: **Asanda Dunn**. The Foundation keeps its name: *Asanda Gwala-Dunn Foundation for Girls* (2018, sanitary towels for girls in rural eShowe, KZN).
- She is not on LinkedIn. Contact is by **email only**: asandagwala@gmail.com, plus GitHub and Substack.
- **No phone number anywhere**, on the site or in the CV.
- YES AI Hub Hackathon win (MASLink): **2026**, with a six-month incubation.
- Mandla Ntuli Inc. (2019–2021): Paralegal & Bid Office Coordinator. Five municipal contracts.
- Weld Dunn Engineering (2021–2024): founder. Transnet ports, KZN Department of Health, corrosion protection, welding, boilermaking.
- PB Maintenance (2017–2019): apprentice mechanical fitter.
- WeThinkCode_ (2025–): Occupational Certificate: Software Engineer (NQF 6).
- **Uhuru** (live prototype: https://uhuru-pi.vercel.app/): a stablecoin cross-border payments prototype (formerly called "Famba" in her codebase). She built the **whole stack**. It is on testnet, so no real money moves.
- **Imvelaphi** (https://www.imvelaphi.site/): a family archive she built for a **client** (not a personal project). She built the **whole stack**.
- MASLink preview: https://maslink-preview.vercel.app/

### Placement rules
- **3C South Coast** is **volunteering**, not employment. It sits under "Volunteering & community".
- **Healing Botanicals** is a passion project, **not** formal employment. She wants it included creatively, not removed. It now sits in "Off the clock" as a short "after hours" note ("Why should coffee have all the fun?") beside a pinned card with a drawn sprig, her logo (images/healing-botanicals.webp) and her tagline. She disliked a "specimen label" table of mock catalogue wording on that card, so do not add labels or invented copy there. She gave a long brand story only as context: keep the site copy brief (`.herb` / `#specimen`, with a sprig that draws itself on scroll). It is not on the CV.
- **WeThinkCode_ project code belongs to WeThinkCode_.** Describe the projects (e.g. Robot Worlds) but never publish or copy their code.
- The old standalone GBV survivor note was removed at her request. On 2026-12-06 she asked for GBV education and safety in relationships to be part of the Foundation's story instead (outside.html, `#foundation-story`). Keep it there, not as a separate note.

## How the site is built

- One static page: `index.html` (inline CSS and JS). Images are in `images/` (webp). The CV is in `cv/`.
- Fonts: Cormorant Garamond, Ovo, Parisienne, Jost (Google Fonts).
- **Two pages.** `index.html` is the professional page. Its sections, marked with `<!-- ================= NAME ================= -->` comments, are: MASTHEAD, HERO, TRANSLATOR, LEXICON, PROJECTS (three compact cards plus one "Also built" line), WORK (collapsed roles, Volunteering, and Education folded in), CONTACT. `outside.html` is "Outside work": the full-width skydive photo she prefers (not framed or arched), three matching cards (Foundation logo, Healing Botanicals logo, Lion's Head photo) with a title and one or two plain sentences each, at most three sentences (foundation, Healing Botanicals, Substack, 75 Hard/skydive), the foundation and Healing Botanicals logos. The nav and contact footer link to it.
- **Plain, clear sentences.** She said some earlier copy "makes absolutely no sense". Write complete, grammatical sentences that are easy to read. Avoid clever fragments and slogans like "Same person. Different hours." or "Fear is just information." Exception: she likes the hero line "The work is in between."
- **No clutter.** She said the old hero made "everything look cluttered". The header is one row (name and nav only). The hero is a split screen (`.hero2`): the script greeting "hello, I'm Asanda" (she likes it; keep it), headline, "The work is in between." (also hers to keep), one paragraph and two buttons on the left; the portrait fills the right half edge to edge (on phones it sits on top). No caption, script greeting or "№ 00x" section numbers. Keep it that sparse.
- **Brevity is a hard rule.** She found the long version "terrible": too many stories, too much scrolling. Do not add sections, case-study essays or extra personal stories. The projects heading is "Selected projects." She rejected "Built for here." and the script taglines on the project cards. Faith is deliberately left out (could read as controversial). The old standalone "Mom" section was removed at her request; her mom now appears only inside the Foundation story, in her own words. The Profile and Capabilities sections were cut.
- JS: scroll reveals (IntersectionObserver; the clip-path goes on the `img`, not the observed element), count-up stats, parallax, the pinned horizontal lexicon scroll (off under 860px), live Cape Town clock, job accordion, translator typewriter. Respects `prefers-reduced-motion`.

### Preview locally
```
python -m http.server 8765
```
Then open http://localhost:8765. In Claude Code, `.claude/launch.json` (gitignored) can hold this as a config named `site`.

### The downloadable CV
- Source: `cv/cv-source.html`. This is a curated, two-page A4 CV written for BA and software roles. It is **not** her old uploaded CV.
- Output: `cv/Asanda-Dunn-IT-Business-Analyst-CV.pdf` (linked from the hero and contact buttons).
- Regenerate after editing the source (Windows, Edge headless, from Git Bash):
```
"/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" --headless=new --disable-gpu --no-pdf-header-footer --virtual-time-budget=8000 --print-to-pdf="C:\\path\\to\\Professional_Website\\cv\\Asanda-Dunn-IT-Business-Analyst-CV.pdf" "file:///C:/path/to/Professional_Website/cv/cv-source.html"
```
  Or open `cv-source.html` in Chrome or Edge, Print, Save as PDF, A4, no headers or footers. Check that it stays at **two pages**.

## Working practice
- Commit regularly with clear messages and push to `origin main`. She asked for this.
- Check visual changes at her screen size (about 1880×900) and on mobile.

## Open items / ideas
- Ask whether she wants Healing Botanicals mentioned on the CV too (e.g. a one-line "Outside work" note).
- ECBA™ is listed as "Enrolled". Update it when she passes.
- LLB is listed as "Resuming 2027". Confirm this with her if it changes.
