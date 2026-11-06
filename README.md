# Physics of interaction supergroup

The working repo for our interaction-physics group at Illinois *(name pending our vote)*. **`site/` is the source of the group's public website;** the rest is for the group and isn't published.

- **`identity/identity.md`** — who we are; the site's text comes from it.
- **`series/`** — planning for the seminar series.
- **`forms/`** — the questions for our Google Forms: the member intake and the contact form.
- **`onboarding/`** — bringing students in.

## Preview the site

```sh
cd site
quarto preview
```

## Common edits

- **A person:** an entry in `site/people/board.yml`; the photo goes in `site/assets/people/<lastname>.jpg`, resized first:
  `sips -Z 600 -s formatOptions 80 original.jpg --out site/assets/people/lastname.jpg`
- **A talk:** an entry in `site/seminars/schedule.yml`.

## Publishing

The rendered site is published to a separate public repo under the group's GitHub organization, created once the name is chosen.
