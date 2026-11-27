# The Story Between Frames

> Complete presentation-generation prompt. File: `the-story-between-frames.md`. Output: `the-story-between-frames.html`.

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

## Theme: a cinematic constellation

Mood: a cinema essay, not a pitch deck. Near-black plum, immense typography, tiny glowing points, lines connecting crafts, room to breathe. Meaningful content must stay crisp and readable over the background. All film/story content is invented, with no movie posters, studios, real scenes, actors or named films.

### Exact visual language

Tokens: background `#0b0912`, ink `#f3efff`, muted `#aaa0ba`, accent `#ccb4ff`, hairline `#bba5dc27`, glass wash `#d1b9ff07`. Supporting particle colours: pink `#efa5c4`, blue `#9bb2ed`, amber `#e3c38a`, sage `#85c5bd`.

Header 80px, footer 78px. Canvas behind everything. Scenes use 6vh/8vw padding, vertically centred. Hero and closing scene centre all copy; other moments are left aligned. Hero headings roughly `clamp(55px,8vw,125px)` and 13ch maximum width. Other headings `clamp(42px,5.3vw,85px)`, up to 18ch. Use clean system sans for the main statement and Georgia italic for the emotional phrase. Keep the serif restrained, not decorative everywhere. Paragraphs 15–23px with generous leading. Monospace uppercase eyebrows 11px, tracked 2px.

Scene transitions are directional zoom-throughs: outgoing opacity falls, incoming scales from 0.92 to 1 and loses 9px of blur over 0.8–1s with `cubic-bezier(.2,.75,.1,1)`. Do not animate the entire header/footer. Inactive scenes remain inert. Reduced motion disables zoom/blur.

Glass cards have 13px corners, 1px hairlines, dark translucent fill and restrained backdrop blur. Most scenes have only one dominant composition. The three-card moments have small category labels, one short heading and one sentence each. Avoid turning every slide into a grid.

### Living constellation

Seed 85 nodes with stable positions and five craft groups. Draw about 1–3px dots; very thin lines join nearby nodes inside roughly 25% of the smaller canvas dimension, alpha fading with distance. Idle drift is low-amplitude and slow (sin/cos over 4.5–5.5 seconds). On the hero and ending, arrange nodes into loose concentric elliptical rings around the headline, not on top of it. The spark/script chapters cluster nodes toward the right, leaving the text quiet on the left. Elsewhere let the constellation breathe across the scene. Use a single Canvas and time-based rendering. Pause hidden-tab drawing; reduced-motion nodes are static.

### Designed scene-specific elements

- Question scene: three cards for the spark, the craft, the feeling.
- Spark scene: one large italic invented quote.
- Script scene: a three-part connected timeline (want, obstacle, choice), not bullet points.
- Image scene: three cards for wide, close and detail, with framing language.
- Edit scene: five horizontal abstract film stills created only with CSS gradients and silhouette shapes. Labels: THE DOOR, THE FACE, THE TICKET, THE CHAIR, THE LIGHT. Thick dark film borders. On mobile, wrap into a 3-column grid.
- Sound scene: 64 vertical bars forming a soft waveform, variable heights, 2.2s scale pulses with stagger. This is decorative, **no audio is played**. Say this in its accessible label. Pause when inactive and freeze for reduced motion.
- Audience scene: a single elegant horizontal quote/result card describing the fictional resolution.
- Ending: centred hero-scale type with no cards.

Below 700px, pad 7vw, allow content to scroll and use 43px section headings / about 62px hero. Stack three-card scenes vertically. Keep paragraphs at least 14px. Simplify Canvas complexity if needed.

### Fictional short-film spine

The last projectionist in an imaginary town wants one more full theatre, but the final reel is missing. He asks the audience to write their own endings on the backs of their tickets, then reads them aloud. This fictional short is the thread connecting all nine moments. Never substitute a real film, studio, filmmaker or commercial product.

## Exact narrative and scene content

### Moment 1 — An ode to making movies

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page hero" data-chapter="An ode to making movies"><div class="eyebrow reveal">An ode to making movies</div><h2 class="reveal">The story<br><em>between frames.</em></h2><p class="lead reveal">A hundred invisible choices. One unforgettable feeling.</p><span class="tagline reveal">AN ORIGINAL CINEMA ESSAY</span></section>
```

Presenter note: Introduce the idea that a film is a collaboration of many invisible crafts.

### Moment 2 — The question

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="The question"><div class="eyebrow reveal">The question</div><h2 class="reveal">Why does a film<br><em>stay with us?</em></h2><p class="lead reveal">The plot is only the surface. Underneath it, an entire constellation is working together.</p><div class="cards"><article class="card reveal"><small>THE SPARK</small><b>A tiny human truth.</b><p>Someone wants something. Something stands in the way.</p></article><article class="card reveal"><small>THE CRAFT</small><b>A thousand choices.</b><p>Where to put the camera. What to leave unsaid.</p></article><article class="card reveal"><small>THE FEELING</small><b>One shared moment.</b><p>A room full of strangers, holding the same breath.</p></article></div></section>
```

Presenter note: Ask the audience to remember a scene without naming a real movie.

### Moment 3 — The spark

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="The spark"><div class="eyebrow reveal">The spark</div><h2 class="reveal">Before the camera,<br><em>there is a question.</em></h2><p class="lead reveal">Our fictional short begins here: What if the last projectionist in town forgot the ending of his favourite story?</p><blockquote class="quote reveal">“Maybe the ending was never the part that mattered.”</blockquote></section>
```

Presenter note: This is an invented film premise. No real people, productions or plots are represented.

### Moment 4 — Writing the invisible

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="Writing the invisible"><div class="eyebrow reveal">Writing the invisible</div><h2 class="reveal">A script is a<br><em>map of attention.</em></h2><p class="lead reveal">Not everything needs to be explained. Some things are more powerful when the audience discovers them.</p><div class="steps"><div class="reveal"><small>WANT</small><b>One more screening.</b><p>The projectionist wants to fill the empty theatre.</p></div><div class="reveal"><small>OBSTACLE</small><b>The final reel is gone.</b><p>The story he planned to show is incomplete.</p></div><div class="reveal"><small>CHOICE</small><b>Let the town finish it.</b><p>Everyone brings a different ending.</p></div></div></section>
```

Presenter note: Show the three-part structure: desire, complication, choice. Use each as a beat.

### Moment 5 — The image

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="The image"><div class="eyebrow reveal">The image</div><h2 class="reveal">Point the camera.<br><em>Change the meaning.</em></h2><p class="lead reveal">A wide frame makes him small. A close frame lets us see the decision before he says a word.</p><div class="cards"><article class="card reveal"><small>WIDE</small><b>A quiet theatre.</b><p>Scale gives us loneliness. Leave room around the subject.</p></article><article class="card reveal"><small>CLOSE</small><b>A flicker of hope.</b><p>Proximity gives us intimacy. Stay with the face.</p></article><article class="card reveal"><small>DETAIL</small><b>A handwritten ticket.</b><p>A small object becomes a promise.</p></article></div></section>
```

Presenter note: The connected nodes now represent choices of framing, light and performance.

### Moment 6 — The edit

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="The edit"><div class="eyebrow reveal">The edit</div><h2 class="reveal">The magic lives<br><em>in the cut.</em></h2><p class="lead reveal">A door. A face. An empty chair. Put them in a different order and you have a different story.</p><div class="film reveal"><div class="frame"><span>THE DOOR</span></div><div class="frame"><span>THE FACE</span></div><div class="frame"><span>THE TICKET</span></div><div class="frame"><span>THE CHAIR</span></div><div class="frame"><span>THE LIGHT</span></div></div></section>
```

Presenter note: These frames are abstract CSS artwork. Explain how juxtaposition creates meaning.

### Moment 7 — The sound

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="The sound"><div class="eyebrow reveal">The sound</div><h2 class="reveal">Close your eyes.<br><em>The film is still there.</em></h2><p class="lead reveal">A projector hum. A chair unfolding. The first laugh from the back row. Silence has a soundtrack, too.</p><div class="wave reveal" role="img" aria-label="Decorative animated sound waveform; no audio is played"><i style="height:15px;--delay:0.0s"></i><i style="height:72px;--delay:0.05s"></i><i style="height:95px;--delay:0.1s"></i><i style="height:69px;--delay:0.15000000000000002s"></i><i style="height:20px;--delay:0.2s"></i><i style="height:76px;--delay:0.25s"></i><i style="height:95px;--delay:0.30000000000000004s"></i><i style="height:66px;--delay:0.35000000000000003s"></i><i style="height:24px;--delay:0.4s"></i><i style="height:78px;--delay:0.45s"></i><i style="height:94px;--delay:0.5s"></i><i style="height:62px;--delay:0.55s"></i><i style="height:29px;--delay:0.6000000000000001s"></i><i style="height:81px;--delay:0.65s"></i><i style="height:93px;--delay:0.7000000000000001s"></i><i style="height:58px;--delay:0.75s"></i><i style="height:34px;--delay:0.8s"></i><i style="height:84px;--delay:0.8500000000000001s"></i><i style="height:92px;--delay:0.9s"></i><i style="height:54px;--delay:0.9500000000000001s"></i><i style="height:38px;--delay:1.0s"></i><i style="height:86px;--delay:1.05s"></i><i style="height:91px;--delay:1.1s"></i><i style="height:50px;--delay:1.1500000000000001s"></i><i style="height:42px;--delay:1.2000000000000002s"></i><i style="height:88px;--delay:1.25s"></i><i style="height:89px;--delay:1.3s"></i><i style="height:46px;--delay:1.35s"></i><i style="height:47px;--delay:1.4000000000000001s"></i><i style="height:90px;--delay:1.4500000000000002s"></i><i style="height:87px;--delay:1.5s"></i><i style="height:41px;--delay:1.55s"></i><i style="height:51px;--delay:1.6s"></i><i style="height:91px;--delay:1.6500000000000001s"></i><i style="height:85px;--delay:1.7000000000000002s"></i><i style="height:37px;--delay:1.75s"></i><i style="height:55px;--delay:1.8s"></i><i style="height:93px;--delay:1.85s"></i><i style="height:83px;--delay:1.9000000000000001s"></i><i style="height:32px;--delay:1.9500000000000002s"></i><i style="height:59px;--delay:2.0s"></i><i style="height:94px;--delay:2.0500000000000003s"></i><i style="height:80px;--delay:2.1s"></i><i style="height:28px;--delay:2.15s"></i><i style="height:63px;--delay:2.2s"></i><i style="height:94px;--delay:2.25s"></i><i style="height:78px;--delay:2.3000000000000003s"></i><i style="height:23px;--delay:2.35s"></i><i style="height:67px;--delay:2.4000000000000004s"></i><i style="height:95px;--delay:2.45s"></i><i style="height:75px;--delay:2.5s"></i><i style="height:18px;--delay:2.5500000000000003s"></i><i style="height:70px;--delay:2.6s"></i><i style="height:95px;--delay:2.6500000000000004s"></i><i style="height:71px;--delay:2.7s"></i><i style="height:16px;--delay:2.75s"></i><i style="height:73px;--delay:2.8000000000000003s"></i><i style="height:95px;--delay:2.85s"></i><i style="height:68px;--delay:2.9000000000000004s"></i><i style="height:21px;--delay:2.95s"></i><i style="height:76px;--delay:3.0s"></i><i style="height:95px;--delay:3.0500000000000003s"></i><i style="height:64px;--delay:3.1s"></i><i style="height:26px;--delay:3.1500000000000004s"></i></div></section>
```

Presenter note: There is no audio playback. Let people imagine the sounds. The waveform illustrates rhythm.

### Moment 8 — The audience

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page " data-chapter="The audience"><div class="eyebrow reveal">The audience</div><h2 class="reveal">The last collaborator<br><em>is in the room.</em></h2><p class="lead reveal">The film is not finished when the edit is locked. It is finished, differently, by everyone who watches.</p><div class="wideCard reveal"><b>Many endings.</b><span>The town fills the theatre. Each person writes an ending on the back of a ticket. The projectionist reads them aloud.</span></div></section>
```

Presenter note: Bring back the invented short-film premise and resolve it through community.

### Moment 9 — The end, or a beginning

Use the following newly authored content and composition as the scene source. Rebuild the classes and layout according to the theme above.

```html
<section class="page hero" data-chapter="The end, or a beginning"><div class="eyebrow reveal">The end, or a beginning</div><h2 class="reveal">Make them<br><em>feel something.</em></h2><p class="lead reveal">The equipment changes. The screens change. The reason we tell stories stays beautifully the same.</p><span class="tagline reveal">YOUR STORY COULD BE NEXT.</span></section>
```

Presenter note: Hold the final scene. Invite the audience to remix this visual language for a story of their own.

## Before you return the file

Check every scene, not only the cover. Navigate first to last and back. Verify the counter, hash, keyboard help, notes, fullscreen fallback, disabled end controls, touch swipes, replay, and Auto play/Pause. Verify no section exposes hidden links to keyboard users. Test a narrow 390px viewport and reduced motion. If using Canvas, check sharpness on high-DPR screens. Confirm no original work data, logos, external links, hidden embedded assets or references to the source inspiration slipped in. Do not promise bit-for-bit reproduction from a generative prompt; implement the visual language and complete narrative faithfully.

Return the complete HTML only, with no omissions or placeholders. The file must be usable as a standalone presentation and ready to adapt to another subject.
