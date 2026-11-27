# The Sunday Club

> Complete presentation-generation prompt. File: `the-sunday-club.md`. Output: `the-sunday-club.html`.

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

## Theme: a document that writes itself

Mood: a lovingly typeset field guide. Warm white, quiet green, faint dot grid, human serif headlines, a visible contents rail, and ideas appearing as if someone were writing them with care. It should feel like an editorial tool gently becoming a presentation.

### Exact visual language

Tokens: paper `#f8f7f2`, ink `#2a302a`, muted `#7c8378`, accent `#5b7651`, line `#dfe2d6`, wash `#eef0e6`, rail `#f2f3ec`, card `#fffdf8`. Do not use actual branded logos or images. Create a simple circular seal marked SC / THE SUNDAY CLUB / COME AS YOU ARE, entirely from text and CSS, rotated 12 degrees.

Header 80px and footer 78px. Between them, use a 235px contents rail and a flexible main document. The paper has a very faint 20px dot grid fading beneath an off-white radial wash for readability. Scene width no more than 1150px, padding 45px / 6%, centred vertically. Headlines in Georgia, `clamp(40px,4.4vw,72px)`, -2.5px tracking, line height 1.04 and 18ch maximum. Italic green second phrase. Eyebrows 10–11px tracked monospace. Body 15px, generous leading. Restrained cards, 13px corners and fine borders. One useful invitation panel, not a sea of dashboard widgets.

The rail has six numbered navigation buttons, active sage highlight, and a small footnote: “Written with a little care. Made to be made your own.” All six sections are available immediately; do not trap navigation behind completion. Clicking contents shows that section and resets its writing state. On mobile replace the side rail with a horizontal, independently scrollable contents strip; never shrink the page into a miniature canvas.

### Live writing mechanics

Every section has a “Write this section” button, “Reveal all” button and live status. Keep a stored, immutable copy of heading text/markup before animating. The first eyebrow and main headline reveal roughly 2 characters every 35ms. When each finishes, restore its final semantic markup so italic text is preserved. Then reveal the supporting paragraph and each visual block in order using 0.4s opacity/8px translation. Clear old intervals before starting, changing sections or replaying. Never accumulate timers or duplicate text.

States: Ready to write; Writing…; Ready to share. The Write button becomes Replay writing after completion. Reveal all cancels typing and immediately renders complete headings and every block. Footer Replay starts writing again. During Auto play, entering each section triggers its writing automatically, keeping total reveal time shorter than the 8.5s advance interval. Reduced-motion immediately renders the completed section.

Before writing starts, full headings are readable but supporting visual pieces are hidden. Controls remain available. Switching a section resets blocks to hidden and headings to full text. Presenter notes should still work before, during and after writing. No AI service is actually called: this is a deterministic authoring animation.

### Scene-specific artwork

- Invitation: a two-column, light-sage event card and CSS seal. Left: concept and welcoming sentence; right: fictional time, place and what to bring. Dashed separator, monospace details.
- Reasons: three equal off-white cards with small warm amber headings. Movement, connection, delight.
- Ways in: a horizontal three-stop route with green station dots and labels. It is a participation map, not a migration architecture.
- Morning: three timeline cards for arrive / play / stay.
- Principles: three large serif figures `1`, `0`, `∞`, clearly descriptions of principles, not fabricated attendance metrics. Follow with a single promise panel.
- Close: a generous invitation card and a quiet monospace note.

Mobile: no seal if it competes for space; 43px headlines; three cards stack; invitation details below instead of beside; route labels wrap; controls reachable with scene scrolling. Keep background dots very subtle. No external product UI, screenshots, claims, pricing tables or logos.

### Fictional context

The Sunday Club is an invented neighbourhood cricket-and-picnic concept, not a real scheduled event. Use “the imaginary common” as the place. Times are an illustrative morning plan only. Everyone can join: beginners, experienced players and people who prefer a blanket and conversation. The theme is belonging over performance.

## Exact narrative and scene content

### Moment 1 — A neighbourhood field guide

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="A neighbourhood field guide"><div class="eyebrow reveal">A neighbourhood field guide</div><h2 class="typeText">Good Sundays.<br><em>Better company.</em></h2><p class="lead piece">An imagined little cricket club with a simple idea: a game, a picnic, and a place for everyone.</p><div class="clubSeal">EST. IN IMAGINATION<b>SC</b>COME AS YOU ARE</div><div class="invite piece"><div><h3>The Sunday Club</h3><p>No trials. No perfect technique required.<br>Just a free morning and a little curiosity.</p></div><div><span>WHEN / SUNDAY, 8 AM</span><span>WHERE / THE IMAGINARY COMMON</span><span>BRING / YOURSELF + A FRIEND</span></div></div><div class="beatTools"><button class="start write">Write this section</button><button class="finish">Reveal all</button><span class="documentStatus" role="status"></span></div></section>
```

Presenter note: Welcome the audience. This is a fictional community concept, not an actual event.

### Moment 2 — The reason to show up

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="The reason to show up"><div class="eyebrow reveal">The reason to show up</div><h2 class="typeText">Less scrolling.<br><em>More playing.</em></h2><p class="lead piece">A group chat is a good beginning. A shared morning is even better.</p><div class="cards piece"><article class="card reveal"><small>A LITTLE MOVEMENT</small><b>Stretch your Sunday.</b><p>Fresh air, a gentle jog, and a reason to leave the sofa.</p></article><article class="card reveal"><small>A LITTLE CONNECTION</small><b>Know your neighbours.</b><p>Learn a name before you learn someone’s batting average.</p></article><article class="card reveal"><small>A LITTLE DELIGHT</small><b>Keep it low stakes.</b><p>The best score is everyone wanting to come back.</p></article></div><div class="beatTools"><button class="start write">Write this section</button><button class="finish">Reveal all</button><span class="documentStatus" role="status"></span></div></section>
```

Presenter note: Make the invitation feel accessible. Winning is secondary to showing up.

### Moment 3 — Two ways in

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="Two ways in"><div class="eyebrow reveal">Two ways in</div><h2 class="typeText">Bring a bat.<br><em>Or just a blanket.</em></h2><p class="lead piece">There is more than one way to belong. Meet people where they are.</p><div class="route piece"><div class="stop"><b>New to the game?</b><span>Learn a grip. Try a throw.</span></div><div class="stop"><b>Know the game?</b><span>Pair up. Share a tip.</span></div><div class="stop"><b>Here for the picnic?</b><span>Pull up a chair. You count.</span></div></div><p class="smallNote piece">One common ground. Plenty of ways to join in.</p><div class="beatTools"><button class="start write">Write this section</button><button class="finish">Reveal all</button><span class="documentStatus" role="status"></span></div></section>
```

Presenter note: Treat each route as equally valid. Reveal each invitation at the same pace.

### Moment 4 — A morning, gently planned

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="A morning, gently planned"><div class="eyebrow reveal">A morning, gently planned</div><h2 class="typeText">A little structure.<br><em>A lot of room.</em></h2><p class="lead piece">Enough of a plan to make it easy. Enough space to let the good bits happen.</p><div class="cards piece"><article class="card reveal"><small>08:00 · ARRIVE</small><b>Say hello.</b><p>Names, a warm-up, and a quick check that everyone feels welcome.</p></article><article class="card reveal"><small>08:20 · PLAY</small><b>Make two teams.</b><p>Short overs. Rotating roles. Everyone gets a turn.</p></article><article class="card reveal"><small>09:30 · STAY</small><b>Tea at the boundary.</b><p>Share something to eat, a story, or an idea for next time.</p></article></div><div class="beatTools"><button class="start write">Write this section</button><button class="finish">Reveal all</button><span class="documentStatus" role="status"></span></div></section>
```

Presenter note: All times illustrate a proposed fictional morning. Adapt them to the audience.

### Moment 5 — Growing without losing the feeling

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="Growing without losing the feeling"><div class="eyebrow reveal">Growing without losing the feeling</div><h2 class="typeText">Small enough to care.<br><em>Open enough to grow.</em></h2><p class="lead piece">Start with one good morning. Build the next one together.</p><div class="metrics piece"><div><b>1</b><span>shared patch of grass</span></div><div><b>0</b><span>experience required</span></div><div><b>∞</b><span>reasons to return</span></div></div><div class="invite piece"><div><h3>The promise</h3><p>Rotate the hosts. Share the equipment. Ask who is missing.<br>Keep the welcome bigger than the scoreboard.</p></div><div><span>MORE PLAY</span><span>LESS PRESSURE</span><span>ROOM FOR EVERYONE</span></div></div><div class="beatTools"><button class="start write">Write this section</button><button class="finish">Reveal all</button><span class="documentStatus" role="status"></span></div></section>
```

Presenter note: These are principles, not attendance or growth metrics. Emphasise the welcome.

### Moment 6 — Your turn

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="Your turn"><div class="eyebrow reveal">Your turn</div><h2 class="typeText">Make a little room.<br><em>Something good will grow.</em></h2><p class="lead piece">A neighbourhood ritual starts with a small invitation. What would yours look like?</p><div class="invite piece"><div><h3>See you by the boundary.</h3><p>Bring your version of this idea into the world.<br>Start with the people, and the rest will follow.</p></div><div><span>ONE MORNING</span><span>ONE INVITATION</span><span>A NEW TRADITION</span></div></div><p class="smallNote piece">An original fictional story. A template for something real.</p><div class="beatTools"><button class="start write">Write this section</button><button class="finish">Reveal all</button><span class="documentStatus" role="status"></span></div></section>
```

Presenter note: Close with a question and a pause. Invite the audience to adapt the idea to their community.

## Before you return the file

Check every scene, not only the cover. Navigate first to last and back. Verify the counter, hash, keyboard help, notes, fullscreen fallback, disabled end controls, touch swipes, replay, and Auto play/Pause. Verify no section exposes hidden links to keyboard users. Test a narrow 390px viewport and reduced motion. If using Canvas, check sharpness on high-DPR screens. Confirm no original work data, logos, external links, hidden embedded assets or references to the source inspiration slipped in. Do not promise bit-for-bit reproduction from a generative prompt; implement the visual language and complete narrative faithfully.

Return the complete HTML only, with no omissions or placeholders. The file must be usable as a standalone presentation and ready to adapt to another subject.
