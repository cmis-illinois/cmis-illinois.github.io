# Center for Mechanics of Interacting Systems

Our group at the University of Illinois Urbana-Champaign: faculty and students who study what happens when distinct physical systems interact. **This repo is our working home** — the record of who we are, how we run the group, and the source of our website (`site/`). The website is online now for us to review, and is announced with our first spring meeting.

---

## How we work

- **Slack** (*physics-of-interacting-systems*) — everyday conversation, announcements and quick polls. Anything meant to last gets written down here or on the site, since Slack's free plan hides older messages.
- **A weekly noon hour that alternates:** the seminar series one week, a faculty lunch the next. The lunches are for the big-picture conversations.
- **Decisions** — mostly at the faculty lunches; a short Slack poll with a closing date when something can't wait. The results are written up here.
- **This repo** — the record: who we are (`identity/identity.md`, where the website's text comes from), the seminar plan, meeting notes and the website's source. **Andres maintains it.** Nobody needs git to take part — send feedback on Slack or to Andres directly.
- **The website** — our front door, for anyone who might want to join or work with us: who we are and why the work matters, who's involved, the seminar schedule, and how to get involved. **It's online now for us to review** (kept out of search engines until launch) — send feedback on its content, including our identity text, on Slack or to Andres.

## The plan to spring

| When | What |
|---|---|
| **Dec 2 lunch** ✓ | The series settled: a weekly noon block alternating seminar and faculty lunch, 60 minutes, two 30-minute slots used flexibly; the first meeting plans the rest |
| **Early December** | The day settled (Tuesday or Thursday) · the draft website online for our feedback |
| **Before the break** | Andres picks the start date, books the room and sends calendar invites · everyone starts telling their students about the series |
| **January** | A short form from each of us for the People page (photo, one line, a link, and an optional image or GIF from your work) · each PI brings their students in (`onboarding/students.md`) |
| **First meeting, late January** | Five-minute overviews from each faculty member, then we chart the semester together · the website is announced |

## What's here

- **`identity/identity.md`** — who we are; the website's text comes from it.
- **`series/spring-2027.md`** — the seminar series: what's settled and what's still open.
- **`meetings/`** — agendas and notes from our lunches.
- **`onboarding/`** — bringing students in.
- **`forms/`** — the questions for our Google Forms: the People-page form, and the contact form linked from the site's Join us page.
- **`site/`** — the website's source.

## Working on the site

```sh
cd site
quarto preview
```

- **A person:** an entry in `site/people/members.yml`; the photo goes in `site/assets/people/<lastname>.jpg`, resized first:
  `sips -Z 600 -s formatOptions 80 original.jpg --out site/assets/people/lastname.jpg`
- **A talk:** an entry in `site/seminars/schedule.yml`.
- **A figure from our work:** resized into `site/assets/figures/`, then placed in its focus-area tile on Home and on the Focus areas page (each spot is marked in the page source).

**Publishing:** from `site/`, run `quarto publish gh-pages`. It renders the site and updates https://cmis-illinois.github.io (kept out of search engines until launch).
