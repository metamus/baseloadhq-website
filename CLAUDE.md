# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The marketing site for Baseload HQ (baseloadhq.com), a Houston-based data center staffing company. The entire site is a single static file, `index.html`, with inline CSS and inline vanilla JS. There is no build step, package manager, framework, linter, or test suite.

## Commands

- Preview locally: open `index.html` directly, or `python3 -m http.server` and visit `http://localhost:8000`.
- Nothing to build, lint, or test. Verify changes by loading the page in a browser (check both the desktop layout and the `max-width: 900px` / `768px` breakpoints).

## Structure of `index.html`

- `<head>`: Google Fonts (Space Grotesk, JetBrains Mono), the Microsoft Clarity analytics snippet, then one `<style>` block holding all CSS. Colors are CSS custom properties on `:root` (`--cyan`, `--dark-900`, etc.); use those rather than new hex values.
- `<body>`: fixed `nav`, then sections in order: hero, `#services`, `#how-it-works`, `#roles`, `#why`, `#workers`, proof, CTA, `#contact`, footer. Nav and footer links are in-page anchors to those ids, so renaming an id means updating every `href="#..."` that points at it.
- Images are hotlinked from Unsplash (hero background in CSS, one `<img>` break); there are no local assets.
- One `<script>` block at the end of `<body>`.

## Things that span multiple places

- **Two audiences, two tabbed widgets.** The site addresses employers and workers. "How It Works" (`switchHIW`) and the contact form (`switchForm`) each toggle between an employer and a worker panel by adding/removing the `active` class. Both functions pick tabs by index (`[0]` = employer, `[1]` = worker), so tab order in the markup matters.
- **"Apply for Work" buttons** (hero and CTA section) link to `#contact` and call `switchForm('worker')` via an inline `onclick` with a `setTimeout`, so the worker form is showing after the scroll. Any new worker-facing CTA should do the same; employer CTAs just link to `#contact` (employer is the default tab).
- **Forms post to FormSubmit** (formsubmit.co), a third-party form-to-email service; there is no backend. The destination address is in each form's `action` URL: the employer form goes to `info@`, the worker form to `careers@`. Behavior is configured by hidden inputs (`_subject`, `_next`, `_captcha`, `_template`). The worker form uses `enctype="multipart/form-data"` and a file input named `attachment` for the resume upload; FormSubmit requires both for attachments.
- **Post-submit redirect.** `_next` sends users back to `https://baseloadhq.com?submitted=employer|worker#contact`, but nothing in the page currently reads the `submitted` query parameter, so no confirmation message is shown.
- **Mobile nav** is toggled by an inline `onclick` on the `.mobile-menu` button that flips `.nav-links` between `display: flex` and `none`.

## Known placeholders

- Footer "Privacy Policy" and "Terms of Service" links point to `#`.
- The contact section lists `hire@baseloadhq.com` for employers, while the employer form actually submits to `info@baseloadhq.com`.
