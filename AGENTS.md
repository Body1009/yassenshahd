# Project Guide

## Architecture

This is a static Netlify site centered on a single production file: `index.html`. All page markup, styling, animations, and JavaScript behavior live inline to preserve the requested one-file delivery format.

## Key Files

- `index.html` — complete wedding invitation experience
- `README.md` — project overview and local usage
- `.netlify/results.md` — implementation summary generated for each completed task

## Conventions

- Keep all invitation UI code in `index.html` unless the project requirements explicitly change.
- Preserve the existing section comments that separate page regions and JavaScript responsibilities.
- Use the CSS variables in `:root` for palette values and maintain the specified font assignments.
- Use vanilla JavaScript and standard HTML media elements; do not introduce external JavaScript libraries.
- Maintain accessible labels, keyboard behavior, focus states, and modal semantics when changing interactions.

## Non-Obvious Decisions

Decorative assets use intentionally restrained absolute positioning because their exact reference-site coordinates were unavailable. Their placement should remain non-intrusive, responsive, and secondary to the invitation text.

The RSVP form is client-side only by design. It is structured as a conventional HTML form so a hosted form endpoint can be added later without changing its fields or layout.
