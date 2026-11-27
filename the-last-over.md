# The Last Over

> Complete presentation-generation prompt. File: `the-last-over.md`. Output: `the-last-over.html`.

## Your assignment

You are an expert presentation designer, motion designer and front-end engineer. Build the entire interactive presentation described below. Deliver **one complete, immediately runnable HTML file** with all CSS and JavaScript inline. Do not deliver a plan, a framework project, a static mockup, a Markdown slide deck, or a partial implementation. Start with `<!doctype html>` and finish with `</html>`.

The presentation must communicate through pacing, composition and visual cause-and-effect. Treat every scene as a designed moment, not a generic title and bullet list. The copy and fictional scenario below are safe demonstration content. Preserve the listed narrative for a faithful recreation. If the user supplies a replacement subject, rewrite every title, label, diagram, note and example around that subject while preserving this theme and its mechanics.

## Hard requirements

- Single HTML file, vanilla JavaScript, CSS and browser Canvas/SVG. No React, build step, CDN JavaScript, tracking, API keys, fetch calls or server dependencies.
- Use system sans-serif (Inter if available), Georgia for display serif, and `ui-monospace` for annotations. Do not make rendering dependent on downloading fonts.
- Create your own abstract graphics in Canvas, inline SVG or CSS. Do not embed photographs, corporate logos, screenshots, base64 assets, private names, customer information, product plans or external company materials. Everything is fictional.
- Header: presentation title linking back to `/my-ideas`, current chapter, keyboard help and fullscreen button. Footer: “AN IMAGINED STORY · MADE TO REMIX”, keyboard hint, Auto play/Pause, Replay, Previous, counter and Next. Visible progress rule along the viewport bottom.
- Previous and Next are genuine buttons, disabled at the ends. Never loop unexpectedly. Auto play advances every 8.5 seconds and stops at the end or when manually navigating. Pause autoplay when the document becomes hidden. Replay re-enters the current scene.
- Keyboard: Right / Space / PageDown next; Left / PageUp previous; Home first; End last; R replay; F fullscreen; N presenter notes; ? help. Escape dismisses notes or the native help dialog. Never intercept input-field keystrokes or activate slide navigation while the help dialog is open. Do not hijack modified shortcuts. Theme-specific keys are listed below.
- `#1`, `#2`, etc. deep links restore a moment. Validate/clamp hash values, and use replaceState on navigation, without reloading.
- One `<section>` per moment. Keep scene copy in the DOM. Mark inactive sections `inert` and `aria-hidden="true"` so screen readers and keyboard users only encounter the active moment.
- Use a polite screen-reader status for the new scene title. Every icon-only button has an accessible name. Help uses native `<dialog>` with a close button. Notes are an optional text panel with a close button; no popup permissions required.
- Touch: horizontal swipe, at least 65px and clearly more horizontal than vertical. Allow normal vertical scrolling on narrow screens.
- Desktop fills the viewport; do not require document scrolling to see controls. On phones, compose content vertically, use readable type, and allow scene scrolling. Avoid squeezing a 1600px stage down into unreadable miniature text.
- `prefers-reduced-motion`: show final states, disable blur/zoom/typewriter/continuous decorative movement; never hide essential content behind animation. Keep navigation functional.
- Cap Canvas pixel ratio at 2. Use one requestAnimationFrame loop per canvas, time-based motion, and skip drawing while hidden. No timers that keep appending elements indefinitely.
- Include useful, scene-specific presenter notes. Do not invent evidence, real metrics or historical claims. Scores and examples are only the fictional story specified below.

## Theme: a living particle story

Mood: understated, tactile, atmospheric. A cricket ground after sunset. Wide empty areas and a sharp light-green accent. Avoid stock sports imagery, saturated sports branding and dashboard decoration.

### Exact visual language

Dark tokens: background `#0b1511`, ink `#f2f3e9`, muted `#9aa99e`, accent `#c9f58a`, hairlines `#d9eed51b`, translucent wash `#d9eed508`. Light alternative: background `#f2f5ea`, ink `#213324`, muted `#61735f`, accent `#477134`, hairlines `#21332425`. Include Light / dark and T shortcut; persist only this preference under `the-last-over-theme`, with a try/catch for blocked storage. Refresh cached Canvas colours when switching.

The header is 80px tall, footer 78px. The main stage is the remaining viewport. Left 58% holds the caption, right side holds the particle graphic. Header title is italic 25px Georgia. Chapter captions are uppercase 11px monospace, tracked 2px. Headlines use Georgia, roughly `clamp(44px,5.7vw,94px)`, tight line height 1.04 and -3px tracking, a maximum line length near 12 characters. Accent italic phrase, muted supporting sentence at 14–20px. Word/caption reveals should feel like a thought coming into focus, over 0.8s, with no more than 5px blur.

A little match-status line sits top right. A row of six circular ball markers sits above a boundary-commentary card bottom right. The card is 290px wide with one short paragraph; uppercase “FROM THE BOUNDARY”. Played markers fill with accent and show runs, unplayed ones show a dot. Counter remains separate from the scorecard.

### Particle engine, specifically

Use about 1,100 seeded particles, each with a stable radius 1–2.6 virtual pixels and phase. Work in a 1600×900 logical space, map to actual Canvas width/height with DPR capped at 2. Keep each particle object alive across scene changes. Generate a new target point for every particle when a scene changes, then exponentially interpolate to it using `1 - exp(-deltaMs / 190)`. Add at most 2 virtual pixels of slow idle motion. Every fifth particle uses accent, the rest ink, alpha roughly 0.25–0.9.

For lettering, draw bold or italic Georgia into an offscreen 1000×500 canvas, sample alpha every 5px, then distribute stable particle indices across sampled points. Keep text point clouds on the right; all meaningful headings also exist as normal HTML on the left.

Scene formations:
1. Oval cricket ground: boundary ellipse, inner ring, narrow pitch, eleven small fielder clusters.
2. Morph into `12 / 6`.
3. Return to the field; clearly imply an open gap.
4. Two groups representing the batters changing ends.
5. Morph into `FOUR`.
6. Morph into `0` and hold the tension.
7. Two connected orbiting/runner groups.
8. Morph into `4 TO WIN`.
9. A dotted parabolic boundary trajectory ending in a small celebratory cluster.
10. Morph into `HOME`.

Below 700px, the meaningful HTML headline and paragraph remain 48px/14px and occupy the top. Lower the opacity of the decorative canvas so it cannot obscure copy. Scorecard and commentary stack below; footer remains reachable. Reduced motion snaps all particles to their targets.

### Fictional scorekeeping (must stay mathematically consistent)

Orchard XI need 12 runs from 6 balls. Over: 1, 4, 0, 2, 1, 4. Equations by scene: 12 FROM 6; 12 FROM 6; 12 FROM 6; 11 FROM 5; 7 FROM 4; 7 FROM 3; 5 FROM 2; 4 FROM 1; CHASE COMPLETE; A STORY TO KEEP. Start adding ball markers only on scene 4. The final boundary completes the chase exactly.

## Exact narrative and scene content

### Moment 1 — The invitation

Headline: The last _over._

Supporting copy: Six balls. Twelve runs. One very deep breath.

Presenter note: Start with silence. Let the stadium appear before telling the audience the score.

### Moment 2 — The equation

Headline: A whole match. / _Six little moments._

Supporting copy: The imaginary Orchard XI need 12 from 6. The scoreboard knows the equation. The crowd knows nothing is certain.

Presenter note: All names and scores are fictional. Set the stakes without over-explaining cricket.

### Moment 3 — Read the field

Headline: Before the shot, / _see the spaces._

Supporting copy: Eleven players. A hundred small decisions. Sometimes the most important thing on the field is the gap.

Presenter note: Point out the open right boundary and the space between the fielders.

### Moment 4 — Ball one · a single

Headline: Small steps / _move the story._

Supporting copy: One run. The strike changes. The impossible starts to look like a sequence of possible things.

Presenter note: One run from the first ball. Eleven needed from five.

### Moment 5 — Ball two · four

Headline: A little room. / _A lot of belief._

Supporting copy: A short ball finds the gap. Four runs. The crowd remembers how to breathe.

Presenter note: Four runs from ball two. Seven needed from four. Let the flight line tell the story.

### Moment 6 — Ball three · a dot

Headline: Not every moment / _moves the score._

Supporting copy: A perfect yorker. No run. Pressure is just possibility with the volume turned up.

Presenter note: No run from ball three. Seven needed from three. Hold this scene longer.

### Moment 7 — Ball four · two

Headline: Trust is a / _second run._

Supporting copy: A call, a sprint, a turn. Two people making the same decision at exactly the same time.

Presenter note: Two from ball four. Five needed from two. The two orbiting groups represent the runners.

### Moment 8 — Ball five · a single

Headline: One ball. / _Four to win._

Supporting copy: The single is safe. The boundary is waiting. The whole evening narrows to the next two seconds.

Presenter note: One from ball five. Four needed from one. Pause before the final reveal.

### Moment 9 — The final ball

Headline: Find the gap. / _Follow through._

Supporting copy: A clean swing. A quiet second. Then the ball crosses the rope. Four. Orchard XI are home.

Presenter note: Exactly four from the final ball completes the chase. Reveal the boundary arc.

### Moment 10 — The thing we remember

Headline: Not the numbers. / _The feeling._

Supporting copy: Some stories fit on a scoreboard. The good ones stay with us long after it switches off.

Presenter note: End here. Invite your audience to tell a story of their own with this particle theme.

## Before you return the file

Check every scene, not only the cover. Navigate first to last and back. Verify the counter, hash, keyboard help, notes, fullscreen fallback, disabled end controls, touch swipes, replay, and Auto play/Pause. Verify no section exposes hidden links to keyboard users. Test a narrow 390px viewport and reduced motion. If using Canvas, check sharpness on high-DPR screens. Confirm no original work data, logos, external links, hidden embedded assets or references to the source inspiration slipped in. Do not promise bit-for-bit reproduction from a generative prompt; implement the visual language and complete narrative faithfully.

Return the complete HTML only, with no omissions or placeholders. The file must be usable as a standalone presentation and ready to adapt to another subject.
