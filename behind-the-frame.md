# Behind the Frame

> Reusable prompt for `behind-the-frame.html`. This title matches the portfolio gallery and this complete HTML template.

## Your assignment

Return one complete, runnable HTML presentation using the exact template below. Reproduce this demonstration unless I supply replacement content. When adapting the subject, preserve the supplied theme, retained frames and animation behaviour.

## Story and visual direction

Make the continuous zoom the centrepiece. Tell a concise story about the imagined three-minute film The Last Lantern. On the last night of a small-town cinema, Mira discovers a blank final reel, writes “Your turn.” on a ticket, and passes it to the audience. The smallest detail changes the whole ending.

Keep exactly five main slides:
1. The Last Lantern: introduce the film and Mira’s invitation.
2. One continuous zoom: Film → Sequence → Scene → Shot → Detail. This single slide has five depths, meaning four internal advances. Eight sequences lead into The final screening; nine scene beats lead into Turn over the ticket; eight shots lead into The pencil moves; the shot connects eight craft/prop details; the final level contains eight ticket details with “Your turn.” highlighted.
3. Make the close-up count: the original three-card frame, with one window of light, no musical cue and two quiet beats.
4. The room answers: the original two-column narrative and shooting-note frame, with only three internal states: write, pass, return to wide.
5. A whole story. One small detail: a brief centred close.

Do not restore the removed opening hero, notebook diagrams, rehearsal questionnaires, six-card craft grid, growth sequence, statistics or future-story slides. Preserve the supplied five frames and their existing typefaces, near-black palette, blue/cyan/lilac particles, cards, word reveals and scene transitions. Do not replace the deck with film posters.

## Signature effect: a real continuous camera zoom

Use the supplied nested world coordinates and canvas engine. Every child must remain inside the exact parent location while the camera moves through it. Make the zoom dominate the canvas beside a compact caption column. Adjacent depth moves take 3,400 ms. Interpolate magnification exponentially with the existing cubic easing:

    z(t) = exp(lerp(log(z0), log(z1), ease(t)))
    s(t) = (1/z0 - 1/z(t)) / (1/z0 - 1/z1)
    centre(t) = lerp(centre0, centre1, s(t))

Keep the near-equal-scale fallback for numerical stability, resize handling and level-of-detail drawing. The inverse-scale pan interpolation holds the destination in a believable spatial relationship during the zoom. Keep the shared camera and world geometry throughout. Do not substitute crossfades, separate scenes, video or a CSS scale pulse for this effect.

Provide the five directly selectable depth buttons, a selected-depth state, live magnification readout and keyboard arrows in both directions. The gallery’s Explore the zoom action enters slide 2 via #2. Make reversals smooth even during a move by starting from the current camera. Check every adjacent depth forward and backward, a direct jump to Detail, caption readability, focus states and the mobile layout. The whole-film-to-detail magnification is about 7,800× in this template; it represents the diagram camera, not a physical lens specification.

## Adaptation requirements

1. Start from the complete HTML below. Preserve the retained frames, theme, fonts, stage geometry, animation engine and controls. Replace the subject consistently if I supply one.
2. Rewrite all audience-facing content together: titles, captions, chat, diagrams, tooltips, mock screens, labels, accessible text, generated strings, data attributes and presenter cues. Match the available space and line lengths. Keep functional selectors and IDs intact.
3. Use fictional or supplied branding and assets. Never include employer names, customer data, internal services or proprietary work examples. Do not use em dashes.
4. Return one complete runnable HTML file with every retained section, dataset, canvas routine and handler. No omitted code, placeholders or extra slides.
5. Verify counts, every internal step, previous/next navigation, keyboard controls, resizing, theme/writing modes and any presenter features. Check text fit and console errors.
6. Where the preview embeds a large Inter font, this copyable template uses the same family through a web-font reference.

## Complete HTML template

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="description" content="A five-slide film story built around a continuous five-level zoom.">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Behind the Frame</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Geist:wght@100..900&family=Geist+Mono:wght@100..900&family=Hepta+Slab:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#04050a;--ink:#f5f5f7;--ink2:#c9c9d2;--mute:#8b8b97;--dim:#50505c;
  --line:rgba(255,255,255,.09);--glass:rgba(255,255,255,.035);--glass2:rgba(255,255,255,.06);
  --acc:#7f9cff;--acc2:#c08cff;--cy:#5ad8ff;--red:#ff5a5f;--amb:#ffb340;--grn:#3ddc97;--pink:#ff8fc8;
  --ease:cubic-bezier(.2,.75,.1,1);--dir:1;
}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;background:var(--bg);color:var(--ink);overflow:hidden;
  font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","Inter","Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  -webkit-font-smoothing:antialiased;font-variant-numeric:tabular-nums}
body.idle{cursor:none}
canvas#bg{position:fixed;inset:0;width:100%;height:100%;z-index:0}
.vig{position:fixed;inset:0;z-index:1;pointer-events:none;background:radial-gradient(ellipse at 50% 45%,transparent 35%,rgba(0,0,0,.6) 100%)}
#deck{position:fixed;inset:0;z-index:2}

/* ---------- slides: zoom-through transitions ---------- */
.sl{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:center;padding:8vh 7vw;
  opacity:0;visibility:hidden;transform:scale(calc(1 - var(--dir)*.09));filter:blur(8px);
  transition:opacity .8s var(--ease),transform 1.2s var(--ease),filter .8s var(--ease),visibility 0s 1.2s}
.sl.on{opacity:1;visibility:visible;transform:none;filter:none;
  transition:opacity .9s var(--ease) .25s,transform 1.4s var(--ease) .2s,filter .9s var(--ease) .25s,visibility 0s}
.sl.out{opacity:0;visibility:visible;transform:scale(calc(1 + var(--dir)*.14));filter:blur(14px);
  transition:opacity .55s var(--ease),transform .9s cubic-bezier(.5,0,.75,0),filter .55s var(--ease),visibility 0s .9s}
.center{align-items:center;text-align:center}
.sl::before{content:"";position:absolute;inset:0;z-index:-1;pointer-events:none;background:linear-gradient(90deg,rgba(4,5,10,.62) 0%,rgba(4,5,10,.35) 40%,transparent 62%)}
.sl.center::before{background:radial-gradient(ellipse 46% 34% at 50% 52%,rgba(4,5,10,.82) 0%,rgba(4,5,10,.6) 50%,transparent 100%)}
.sl.top::before{background:radial-gradient(ellipse 40% 22% at 50% 18%,rgba(4,5,10,.75),transparent)}
.top{justify-content:flex-start;padding-top:9vh}

/* ---------- unused opening-frame styles ---------- */
.hero-sl{--font-display:"Hepta Slab",Georgia,serif;--font-sans:"Geist",ui-sans-serif,system-ui,sans-serif;--font-mono:"Geist Mono",ui-monospace,Menlo,monospace}
.sl.hero-sl{padding:0;display:block;background:#030305}
.sl.hero-sl::before{display:none}
.hero-sl .hero-v2{--navh:72px;position:absolute;inset:72px 0 0 0}
.hero-sl .hlogo{position:absolute;top:28px;left:calc(max(20px,3.34vw) - 8px);z-index:5}
.hero-sl .hlogo svg{height:24px;width:auto;display:block;color:#edebe6;--logo-beam:#f7c52d;--logo-acted:#e84fa3;--logo-estate:#21c4d6}
.hero-v2 .askq{font:300 clamp(20px,1.75vw,30px)/1.25 var(--f-display);letter-spacing:-.03em;color:var(--ink);max-width:24ch}

/* ---------- reveals ---------- */
.r{opacity:0;transform:translateY(18px);filter:blur(8px);
  transition:opacity .8s var(--ease) var(--d,0s),transform 1s var(--ease) var(--d,0s),filter .8s var(--ease) var(--d,0s)}
.r.v{opacity:1;transform:none;filter:none}
.wr .w{display:inline-block;opacity:0;transform:translateY(.32em);filter:blur(12px);white-space:pre;
  transition:opacity .9s var(--ease) calc(var(--d,0s) + var(--i)*55ms),transform 1.1s var(--ease) calc(var(--d,0s) + var(--i)*55ms),filter .9s var(--ease) calc(var(--d,0s) + var(--i)*55ms)}
.wr.v .w{opacity:1;transform:none;filter:none}

/* ---------- type ---------- */
.eb{font-size:clamp(11px,.82vw,14px);letter-spacing:.24em;text-transform:uppercase;color:var(--mute);font-weight:600;margin-bottom:2.4vh;display:flex;align-items:center;gap:12px}
.center .eb{justify-content:center}
.eb i{width:7px;height:7px;border-radius:50%;background:var(--c,var(--acc));box-shadow:0 0 14px var(--c,var(--acc));flex:none}
h1{font-size:clamp(44px,6.4vw,124px);line-height:1.02;letter-spacing:-.045em;font-weight:700}
h2{font-size:clamp(34px,4.2vw,80px);line-height:1.05;letter-spacing:-.04em;font-weight:700}
h2.sm{font-size:clamp(30px,3.3vw,62px)}
.lead{font-size:clamp(16px,1.42vw,26px);line-height:1.45;color:var(--ink2);max-width:50ch;margin-top:3vh;letter-spacing:-.01em}
.center .lead{margin-left:auto;margin-right:auto}
.q2{font-size:clamp(22px,2.3vw,42px);line-height:1.2;letter-spacing:-.03em;font-weight:600;color:var(--ink2);margin-top:6vh;max-width:30ch}
.g{background:linear-gradient(100deg,#fff 0%,#b9c6ff 45%,#d9b6ff 100%);-webkit-background-clip:text;background-clip:text;color:transparent}
.gr{background:linear-gradient(100deg,#fff 0%,#ffb3ab 45%,#ff5a5f 100%);-webkit-background-clip:text;background-clip:text;color:transparent}
.gg{background:linear-gradient(100deg,#fff 0%,#a8f0d2 50%,#3ddc97 100%);-webkit-background-clip:text;background-clip:text;color:transparent}
.src{position:absolute;left:7vw;bottom:4.2vh;font-size:11px;color:var(--dim);letter-spacing:.02em}
.card{background:var(--glass);border:1px solid var(--line);border-radius:22px;backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px)}

/* ---------- chrome ---------- */
#brand{position:fixed;top:3.4vh;left:7vw;z-index:3;font-size:13px;letter-spacing:.02em;color:var(--mute);transition:opacity .8s}
#brand b{color:var(--ink);font-weight:700;margin-right:6px}
#chap{position:fixed;top:3.4vh;right:7vw;z-index:3;font-size:11px;letter-spacing:.24em;text-transform:uppercase;color:var(--mute);transition:opacity .5s}
#num{position:fixed;bottom:3.6vh;right:7vw;z-index:3;font-size:12px;color:var(--dim);letter-spacing:.08em}
#prog{position:fixed;left:0;bottom:0;height:2px;z-index:3;background:linear-gradient(90deg,var(--acc),var(--acc2));transition:width .9s var(--ease);box-shadow:0 0 12px var(--acc)}
#hint{position:fixed;bottom:4vh;left:50%;transform:translateX(-50%);z-index:3;font-size:12px;letter-spacing:.2em;text-transform:uppercase;color:var(--dim);transition:opacity .8s;animation:breathe 2.6s ease-in-out infinite}
@keyframes breathe{50%{color:var(--mute)}}
body.first #brand,body.first #chap,body.first #num{opacity:0}

/* ---------- roles ---------- */
.roles{display:grid;grid-template-columns:repeat(5,1fr);gap:1.2vw;margin-top:6vh;width:100%;max-width:1400px}
.role{padding:2.4vh 1.3vw;text-align:left}
.role b{display:block;font-size:clamp(15px,1.2vw,21px);letter-spacing:-.02em;margin-bottom:1.2vh}
.role p{font-size:clamp(13px,1vw,17px);color:var(--ink2);line-height:1.4}
.role small{display:block;margin-top:1.4vh;font-size:clamp(12px,.92vw,15px);color:var(--red);line-height:1.4}

/* ---------- compare ---------- */
.cmp{display:grid;grid-template-columns:1fr 1fr;gap:2vw;margin-top:5vh;max-width:1200px}
.cc{padding:3vh 2vw}
.cc h4{font-size:clamp(13px,.95vw,16px);letter-spacing:.2em;text-transform:uppercase;margin-bottom:2vh;font-weight:600}
.cc.bad h4{color:var(--red)}.cc.good h4{color:var(--grn)}
.cc.bad{border-color:rgba(255,90,95,.22);background:linear-gradient(160deg,rgba(255,90,95,.07),rgba(255,255,255,.02))}
.cc.good{border-color:rgba(61,220,151,.25);background:linear-gradient(160deg,rgba(61,220,151,.08),rgba(255,255,255,.02))}
.cc li{list-style:none;display:flex;gap:12px;align-items:baseline;font-size:clamp(15px,1.22vw,22px);line-height:1.4;padding:1vh 0;color:var(--ink2)}
.cc li::before{flex:none;font-weight:700;width:1.1em}
.cc.bad li::before{content:"✕";color:var(--red)}.cc.good li::before{content:"✓";color:var(--grn)}

/* ---------- incidents trio ---------- */
.trio{display:grid;grid-template-columns:repeat(3,1fr);gap:1.6vw;margin-top:5vh}
.inc{padding:3vh 1.8vw;display:flex;flex-direction:column}
.inc .yr{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--mute);font-weight:600}
.inc b{display:block;font-size:clamp(24px,2.2vw,40px);letter-spacing:-.03em;margin-top:.6vh}
.inc .big{font-size:clamp(40px,4.4vw,84px);font-weight:700;letter-spacing:-.05em;color:var(--red);line-height:1;margin:1.6vh 0 .4vh}
.inc .big small{font-size:.3em;color:var(--mute);font-weight:600;letter-spacing:0;margin-left:8px}
.inc p{font-size:clamp(14px,1.1vw,19px);line-height:1.45;color:var(--ink2);margin-top:1.4vh}
.inc .ask{margin-top:auto;padding-top:2vh;border-top:1px solid var(--line);font-size:clamp(14px,1.05vw,18px);line-height:1.45;color:#fff;font-weight:500}
.inc .ask small{display:block;font-size:11px;letter-spacing:.18em;text-transform:uppercase;color:var(--cy);margin-bottom:.8vh;font-weight:600}
.inc .what{min-height:7.5vh}

/* ---------- layers ---------- */
.layers{display:grid;grid-template-columns:repeat(5,1fr);gap:1.1vw;margin-top:5vh;width:100%}
.ly{padding:2.6vh 1.3vw 2.4vh;position:relative;overflow:hidden}
.ly::before{content:"";position:absolute;left:0;top:0;right:0;height:3px;background:var(--c);box-shadow:0 0 18px var(--c)}
.ly small{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--c);font-weight:600}
.ly b{display:block;font-size:clamp(17px,1.45vw,26px);letter-spacing:-.02em;margin:1vh 0 2.6vh}
.ly .k{font-size:clamp(26px,2.4vw,46px);font-weight:700;letter-spacing:-.04em}
.ly .u{font-size:clamp(12px,.9vw,15px);color:var(--mute);margin-top:.3vh}
.stats{display:flex;gap:3vw;margin-top:4vh;color:var(--mute);font-size:clamp(13px,1vw,17px);flex-wrap:wrap}
.stats b{color:#fff;font-weight:700;font-size:1.25em;margin-right:6px}

/* ---------- powers of ten ---------- */
.pow{position:absolute;left:7vw;top:50%;transform:translateY(-50%);width:31vw}
.lvs{position:relative;height:40vh;margin-top:3vh}
.lv{position:absolute;inset:0;opacity:0;transform:translateY(16px);filter:blur(6px);transition:all .9s var(--ease);pointer-events:none}
.lv.cur{opacity:1;transform:none;filter:none;transition-delay:.55s}
.lv .p{font-size:clamp(46px,4.6vw,88px);font-weight:700;letter-spacing:-.04em;color:var(--c);line-height:1}
.lv small{display:block;font-size:12px;letter-spacing:.22em;text-transform:uppercase;color:var(--c);font-weight:700}
.lv b{display:block;font-size:clamp(24px,2.3vw,42px);letter-spacing:-.03em;margin-top:.8vh;line-height:1.1}
.lv p{font-size:clamp(14px,1.15vw,20px);color:var(--ink2);line-height:1.5;margin-top:1.6vh}
.lv p em{font-style:normal;color:#fff;font-weight:600}
.rail{position:absolute;right:3.2vw;top:50%;transform:translateY(-50%);display:flex;flex-direction:column;gap:3.4vh;align-items:flex-end}
.rail div{display:flex;align-items:center;gap:12px;font-size:12px;letter-spacing:.14em;text-transform:uppercase;color:var(--dim);transition:color .6s}
.rail div i{width:22px;height:2px;border-radius:2px;background:var(--dim);transition:all .6s var(--ease)}
.rail div.cur{color:#fff}
.rail div.cur i{width:44px;background:var(--c);box-shadow:0 0 12px var(--c)}
.rail div.past{color:var(--mute)}

/* ---------- proof ---------- */
.proof{margin-top:3.6vh;display:flex;flex-direction:column;gap:1.2vh;width:100%}
.pr{display:grid;grid-template-columns:9vw 1fr 16vw 7vw;gap:1.6vw;align-items:center;padding:2vh 1.8vw}
.pr .tag{font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--mute);font-weight:600}
.pr .qq{font-size:clamp(16px,1.35vw,24px);letter-spacing:-.01em}
.pr .ans b{font-size:clamp(28px,2.5vw,46px);font-weight:700;letter-spacing:-.04em;display:block;line-height:1}
.pr .ans span{font-size:clamp(11px,.85vw,14px);color:var(--mute)}
.pill{justify-self:end;font-size:11px;font-weight:700;letter-spacing:.14em;text-transform:uppercase;padding:.7vh .9vw;border-radius:999px;color:var(--c);background:color-mix(in srgb,var(--c) 14%,transparent);border:1px solid color-mix(in srgb,var(--c) 40%,transparent)}
.foot{margin-top:2.6vh;color:var(--mute);font-size:clamp(13px,1vw,17px)}

/* ---------- personas ---------- */
.pers{display:grid;grid-template-columns:repeat(3,1fr);gap:1.2vw;margin-top:4vh;width:100%}
.pe{padding:2.6vh 1.6vw;display:flex;flex-direction:column}
.pe small{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--c);font-weight:700}
.pe q{display:block;font-size:clamp(17px,1.4vw,25px);letter-spacing:-.02em;font-weight:600;margin:1.3vh 0 1.4vh;line-height:1.3;quotes:"“" "”"}
.pe p{font-size:clamp(13px,1vw,17px);color:var(--ink2);line-height:1.45;margin-top:auto}
.pe p b{color:#fff}
.pe.agent{border-color:rgba(127,156,255,.35);background:linear-gradient(160deg,rgba(127,156,255,.14),rgba(192,140,255,.06))}

/* ---------- roadmap ---------- */
.split{display:grid;grid-template-columns:minmax(0,44%) 1fr;gap:4vw;align-items:center;height:100%}
.stages{display:flex;flex-direction:column;gap:1vh;margin-top:3.4vh}
.st{display:grid;grid-template-columns:3.4vw 1fr;gap:1.2vw;padding:1.6vh 1.4vw;border-radius:18px;border:1px solid transparent;opacity:.28;transition:all .8s var(--ease)}
.st .no{font-size:clamp(14px,1.1vw,19px);font-weight:700;color:var(--c);padding-top:.4vh}
.st small{display:block;font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--c);font-weight:700}
.st b{display:block;font-size:clamp(17px,1.5vw,27px);letter-spacing:-.02em;margin:.4vh 0}
.st span{display:block;font-size:clamp(13px,.98vw,16px);color:var(--ink2);line-height:1.45;max-height:0;overflow:hidden;opacity:0;transition:all .8s var(--ease)}
.st.past{opacity:.6}
.st.cur{opacity:1;background:var(--glass2);border-color:var(--line)}
.st.cur span{max-height:12vh;opacity:1}
.meter{margin-top:3vh}
.meter small{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--mute);font-weight:600;display:flex;justify-content:space-between}
.meter small em{font-style:normal;color:#fff;letter-spacing:.06em;text-transform:none;font-size:13px}
.bar{height:6px;border-radius:6px;background:rgba(255,255,255,.07);margin-top:1.2vh;overflow:hidden}
.bar i{display:block;height:100%;width:0;border-radius:6px;background:linear-gradient(90deg,var(--acc),var(--cy),var(--grn));box-shadow:0 0 16px var(--cy);transition:width 1.2s var(--ease)}

/* ---------- orbit ---------- */
.orb{position:relative;width:100%;height:56vh;margin-top:1vh}
.orb svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
.orb .spoke{stroke:rgba(160,180,255,.18);stroke-width:1;vector-effect:non-scaling-stroke;stroke-dasharray:3 5}
.orb .hex{stroke:url(#hexg);stroke-width:1.4;vector-effect:non-scaling-stroke;fill:none;opacity:0;transition:opacity 1.2s var(--ease)}
.orb.s2 .hex{opacity:.8}
.orb.s1 .spoke{stroke:rgba(160,180,255,.4);stroke-dasharray:none}
.core{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:18vh;height:18vh;border-radius:50%;display:grid;place-items:center;text-align:center;
  background:radial-gradient(circle,rgba(127,156,255,.32),rgba(127,156,255,.04) 70%);border:1px solid rgba(160,180,255,.35);box-shadow:0 0 70px rgba(127,156,255,.3);font-weight:700;font-size:clamp(14px,1.15vw,20px);letter-spacing:-.02em;line-height:1.2}
.core small{display:block;font-size:10px;letter-spacing:.2em;color:var(--mute);font-weight:600;text-transform:uppercase;margin-bottom:4px}
.orb.s2 .core{animation:corePulse 2.4s ease-in-out infinite}
@keyframes corePulse{50%{box-shadow:0 0 120px rgba(127,156,255,.6),0 0 0 14px rgba(127,156,255,.06)}}
.ag{position:absolute;transform:translate(-50%,-50%);width:min(17vw,260px);text-align:center;padding:1.2vh .9vw;border-radius:18px;background:rgba(4,5,10,.78);backdrop-filter:blur(6px);-webkit-backdrop-filter:blur(6px)}
.ag .dt{width:14px;height:14px;border-radius:50%;margin:0 auto 1.2vh;background:var(--dim);transition:all .9s var(--ease) calc(var(--i)*.12s)}
.ag .m{font-size:clamp(14px,1.1vw,19px);font-weight:600;color:var(--ink2);transition:all .9s var(--ease) calc(var(--i)*.12s)}
.ag .t{font-size:clamp(16px,1.3vw,23px);font-weight:700;letter-spacing:-.02em;color:var(--c);max-height:0;opacity:0;overflow:hidden;transition:all .9s var(--ease) calc(var(--i)*.12s)}
.ag .d{font-size:clamp(12px,.92vw,15px);color:var(--ink2);line-height:1.4;max-height:0;opacity:0;overflow:hidden;transition:all .9s var(--ease) calc(var(--i)*.12s + .1s)}
.orb.s1 .ag .dt{background:var(--c);box-shadow:0 0 0 6px color-mix(in srgb,var(--c) 18%,transparent),0 0 26px var(--c);transform:scale(1.15)}
.orb.s1 .ag .m{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--mute)}
.orb.s1 .ag .t{max-height:5vh;opacity:1;margin-top:.4vh}
.orb.s1 .ag .d{max-height:8vh;opacity:1;margin-top:.5vh}


/* ---------- slide 11 experience ---------- */
.orb{height:54vh}
.orb .beam{stroke-width:2;vector-effect:non-scaling-stroke;opacity:0;transition:opacity .7s var(--ease) calc(var(--i)*.16s)}
.orb.s1 .beam{opacity:.9}
.orb.s2 .beam{opacity:.35}
.orb .msg{fill:none;stroke:#bff0ff;stroke-width:2.2;vector-effect:non-scaling-stroke;opacity:0}
.orb .msg.go{animation:msgGlow 3.2s ease-out forwards}
@keyframes msgGlow{0%{opacity:0}15%{opacity:.85}70%{opacity:.6}100%{opacity:.15}}
.orb svg.ring{position:absolute;inset:auto;left:50%;top:50%;width:25vh;height:25vh;transform:translate(-50%,-50%) rotate(-90deg);overflow:visible;pointer-events:none}
.ring circle{fill:none;stroke-width:2.2}
.ring .rg0{stroke:rgba(160,180,255,.12)}
.ring .rg{stroke:url(#hexg);stroke:#8fb0ff;stroke-linecap:round;stroke-dasharray:100;stroke-dashoffset:88;transition:stroke-dashoffset 1.6s var(--ease) .3s;filter:drop-shadow(0 0 6px #7f9cff)}
.orb.s1 .ring .rg{stroke-dashoffset:42}
.orb.s2 .ring .rg{stroke-dashoffset:0;stroke:#9fe3ff}
.core em{display:block;font-style:normal;font-size:10px;letter-spacing:.14em;text-transform:uppercase;color:var(--cy);font-weight:700;margin-top:6px;opacity:0;transition:opacity .8s .9s}
.orb.s1 .core em{opacity:1}
.core.flash{animation:coreFlash .7s ease-out}
@keyframes coreFlash{0%{box-shadow:0 0 70px rgba(127,156,255,.3)}40%{box-shadow:0 0 140px rgba(160,230,255,.9),0 0 0 18px rgba(127,156,255,.12)}100%{box-shadow:0 0 70px rgba(127,156,255,.3)}}
.sl.on .orb .ag{animation:agIn 1s var(--ease) both;animation-delay:calc(.55s + var(--i)*.12s)}
@keyframes agIn{from{opacity:0;transform:translate(-50%,-50%) scale(.55);filter:blur(8px)}to{opacity:1;transform:translate(-50%,-50%) scale(1);filter:none}}
.ag{border:1px solid transparent;transition:border-color .5s,box-shadow .5s,background .5s}
.ag.hot,.ag.hot2{border-color:color-mix(in srgb,var(--c) 70%,transparent);box-shadow:0 0 0 1px color-mix(in srgb,var(--c) 25%,transparent),0 0 40px color-mix(in srgb,var(--c) 35%,transparent);background:rgba(10,12,22,.9)}
.orb.s2 .ag:not(.hot):not(.hot2)>*{opacity:.42;transition:opacity .5s}
.ag.hot .dt,.ag.hot2 .dt{transform:scale(1.5)!important}
.pkt{position:absolute;left:50%;top:50%;width:11px;height:11px;border-radius:50%;background:#fff;box-shadow:0 0 14px #bff0ff,0 0 36px #5ad8ff;transform:translate(-50%,-50%);opacity:0;pointer-events:none;z-index:3}
.say{margin-top:3.2vh;min-height:9vh;max-width:900px}
.say small{display:inline-block;font-size:11px;letter-spacing:.22em;text-transform:uppercase;font-weight:700;color:var(--cy);margin-bottom:1vh}
.say p{font-size:clamp(17px,1.5vw,27px);line-height:1.4;color:var(--ink2);letter-spacing:-.01em;transition:opacity .45s,transform .45s}
.say p b{color:#fff;font-weight:600}
.say p.swap{opacity:0;transform:translateY(8px)}


/* ---------- night ---------- */
.night{display:flex;flex-direction:column;gap:.6vh;margin-top:3.4vh;max-width:1000px}
.nr{display:grid;grid-template-columns:8.5vw 1fr;gap:1.6vw;align-items:baseline;padding:1.3vh 0;border-top:1px solid var(--line)}
.nr .tm{font-size:clamp(15px,1.2vw,21px);font-weight:700;color:var(--c);letter-spacing:.02em}
.nr p{font-size:clamp(16px,1.35vw,24px);line-height:1.4;color:var(--ink2);letter-spacing:-.01em}
.nr p b{color:#fff}
.punch{margin-top:4vh;font-size:clamp(30px,3.4vw,62px);font-weight:700;letter-spacing:-.04em;line-height:1.05}


/* ---------- slide 12: live incident ---------- */
.night2{display:grid;grid-template-columns:minmax(0,44%) 1fr;gap:4vw;align-items:center;height:100%}
.clock{font-size:clamp(64px,8.2vw,150px);font-weight:700;letter-spacing:-.05em;line-height:1;font-variant-numeric:tabular-nums;display:flex;align-items:baseline;gap:14px}
.clock small{font-size:.2em;letter-spacing:.1em;color:var(--mute);font-weight:600}
.nar{position:relative;height:26vh;margin-top:3vh}
.nar>*{position:absolute;left:0;right:0;top:0;opacity:0;transform:translateY(14px);filter:blur(6px);transition:all .8s var(--ease)}
.nar>.cur{opacity:1;transform:none;filter:none;transition-delay:.15s}
.nar p{font-size:clamp(18px,1.6vw,29px);line-height:1.4;color:var(--ink2);letter-spacing:-.01em;border-left:3px solid var(--c,var(--dim));padding-left:1.2vw}
.nar p b{color:#fff}
.punch2>div:first-child{font-size:clamp(28px,3vw,54px);font-weight:700;letter-spacing:-.04em;line-height:1.05}
.bars{margin-top:3vh;display:flex;flex-direction:column;gap:1.4vh}
.bars div{display:grid;grid-template-columns:9vw 1fr auto;gap:1vw;align-items:center;font-size:clamp(12px,.95vw,16px);color:var(--mute)}
.bars i{height:10px;border-radius:6px;display:block}
.bars b{color:#fff;font-size:clamp(14px,1.1vw,19px)}
.bars .bl{background:linear-gradient(90deg,#ff5a5f,#ff8a7a);box-shadow:0 0 14px rgba(255,90,95,.5);width:0;transition:width 1.6s var(--ease) .5s}
.bars .bg{background:var(--grn);box-shadow:0 0 14px var(--grn);width:0;transition:width .6s var(--ease) 1.9s}
.punch2.cur .bl{width:100%}.punch2.cur .bg{width:1.6%}
.con{padding:3vh 2vw;display:flex;flex-direction:column;gap:2.2vh}
.chd{display:flex;align-items:center;gap:12px}
.chd b{font-size:clamp(16px,1.3vw,23px);letter-spacing:-.02em}
.chd .pulse{width:10px;height:10px;border-radius:50%;background:var(--cy);box-shadow:0 0 12px var(--cy);transition:all .5s}
.chd .stat{margin-left:auto;font-style:normal;font-size:11px;font-weight:700;letter-spacing:.16em;text-transform:uppercase;padding:.6vh .9vw;border-radius:999px;color:var(--cy);border:1px solid rgba(90,216,255,.4);background:rgba(90,216,255,.08);transition:all .5s}
.con.s1:not(.s4) .stat{color:var(--red);border-color:rgba(255,90,95,.5);background:rgba(255,90,95,.12)}
.con.s1:not(.s4) .pulse{background:var(--red);box-shadow:0 0 16px var(--red);animation:blink 1s infinite}
.con.s4 .stat{color:var(--grn);border-color:rgba(61,220,151,.5);background:rgba(61,220,151,.12)}
.con.s4 .pulse{background:var(--grn);box-shadow:0 0 16px var(--grn)}
@keyframes blink{50%{opacity:.25}}
.sparkw{position:relative;border-radius:16px;background:rgba(255,255,255,.025);border:1px solid var(--line);padding:1.6vh 1vw 1vh}
.spark{width:100%;height:13vh;display:block;overflow:visible}
.spark path{fill:none;stroke-width:2.4;stroke-linecap:round;stroke-linejoin:round}
.spark .sp0{stroke:#7f9cff;opacity:.9;transition:opacity .4s}
.spark .sp1{stroke:#ff5a5f;stroke-dasharray:1 1;stroke-dashoffset:1;filter:drop-shadow(0 0 6px #ff5a5f);transition:stroke-dashoffset 1.2s var(--ease),opacity .4s}
.spark .sp2{stroke:#3ddc97;stroke-dasharray:1 1;stroke-dashoffset:1;opacity:0;filter:drop-shadow(0 0 6px #3ddc97);transition:stroke-dashoffset 1.4s var(--ease),opacity .4s}
.con.s1 .sp0{opacity:0}.con.s1 .sp1{stroke-dashoffset:0}
.con.s4 .sp1{opacity:0}.con.s4 .sp2{opacity:1;stroke-dashoffset:0}
.rate{position:absolute;top:1.4vh;right:1.2vw;text-align:right}
.rate b{display:block;font-size:clamp(22px,2vw,36px);font-weight:700;letter-spacing:-.03em;transition:color .4s}
.rate span{font-size:11px;color:var(--mute);letter-spacing:.12em;text-transform:uppercase}
.con.s1:not(.s4) .rate b{color:var(--red)}.con.s4 .rate b{color:var(--grn)}
.cks{display:grid;grid-template-columns:1fr 1fr;gap:1vh .8vw}
.ck{display:flex;align-items:center;gap:10px;padding:1.3vh 1vw;border-radius:12px;background:rgba(255,255,255,.03);border:1px solid var(--line);font-size:clamp(13px,1.02vw,17px);color:var(--ink2);opacity:.12;transform:translateY(8px);transition:all .6s var(--ease) calc(var(--i)*.22s)}
.ck b{color:#fff}
.ck i{width:8px;height:8px;border-radius:50%;background:var(--amb);box-shadow:0 0 10px var(--amb);flex:none}
.con.s2 .ck{opacity:1;transform:none;border-color:rgba(255,179,64,.28)}
.fix{display:grid;grid-template-columns:1fr 1fr auto;gap:.8vw;align-items:stretch;opacity:.12;transform:translateY(8px);transition:all .7s var(--ease)}
.con.s3 .fix{opacity:1;transform:none}
.fx{padding:1.3vh 1vw;border-radius:12px;background:rgba(90,216,255,.06);border:1px solid rgba(90,216,255,.25);font-size:clamp(13px,1vw,17px);color:#fff}
.fx small{display:block;font-size:10px;letter-spacing:.16em;text-transform:uppercase;color:var(--cy);font-weight:700;margin-bottom:.5vh}
.fx.ok{background:rgba(61,220,151,.06);border-color:rgba(61,220,151,.28)}.fx.ok small{color:var(--grn)}
.ap{font:inherit;border:0;border-radius:12px;padding:0 1.4vw;font-size:clamp(14px,1.1vw,18px);font-weight:700;color:#04050a;background:#fff;cursor:default;position:relative;overflow:hidden;min-width:9vw;transition:all .4s var(--ease)}
.ap .a2{display:none}
.con.s3:not(.s4) .ap{animation:apGlow 1.4s ease-in-out infinite}
@keyframes apGlow{50%{box-shadow:0 0 0 6px rgba(255,255,255,.12),0 0 30px rgba(255,255,255,.35)}}
.con.s4 .ap{background:var(--grn);transform:scale(.97);box-shadow:0 0 30px rgba(61,220,151,.55)}
.con.s4 .ap .a1{display:none}.con.s4 .ap .a2{display:inline}
/* ---------- slide 13: Orbit ---------- */
.ph{position:absolute;inset:0;padding:8vh 7vw;display:flex;flex-direction:column;justify-content:center}
.flip{display:inline-grid;vertical-align:bottom;perspective:900px;justify-items:center}
.flip>span{grid-area:1/1;transition:transform .8s cubic-bezier(.65,0,.25,1),opacity .6s;transform-origin:50% 50% -.45em;backface-visibility:hidden}
.flip>span:nth-child(2){transform:rotateX(-92deg);opacity:0}
.flip.b>span:nth-child(1){transform:rotateX(92deg);opacity:0}.flip.b>span:nth-child(2){transform:none;opacity:1}
.flip .fc{color:var(--cy)}
.req{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:clamp(13px,1.05vw,18px);line-height:1.75;border-radius:16px;background:rgba(255,255,255,.025);border:1px solid var(--line);padding:1.6vh 1.3vw;color:var(--ink2);position:relative}
.req .mt{color:var(--cy);font-weight:700}.req .k{color:#b9c6ff}.req .in{padding-left:1.6em}
.req .val{color:#fff;padding:.05em .35em;border-radius:6px;transition:all .5s}
.req .tg{position:absolute;top:1.4vh;right:1.2vw;font-family:Inter,system-ui,sans-serif;font-size:10px;font-weight:700;letter-spacing:.16em;text-transform:uppercase;color:var(--red);opacity:0;transition:opacity .5s}
.con.s1 .req .tg{opacity:1}.con.s4 .req .tg{opacity:0}
.con.s1 .req .val.t{color:var(--red);background:rgba(255,90,95,.15);box-shadow:0 0 0 1px rgba(255,90,95,.45)}
.con.s3 .req .val.t{text-decoration:line-through}
.con.s4 .req .val.t{color:var(--grn);background:rgba(61,220,151,.12);box-shadow:0 0 0 1px rgba(61,220,151,.4);text-decoration:none}
.gw{font-size:clamp(12px,.95vw,16px);color:var(--mute);margin-top:.8vh;opacity:0;transition:opacity .5s}
.gw b{color:var(--ink2)}.con.s1:not(.s2) .gw{opacity:1}
.ph.pa{align-items:center;text-align:center;transition:opacity .8s var(--ease),transform 1.2s var(--ease),filter .8s;opacity:0;transform:scale(1.04);filter:blur(8px);pointer-events:none}
.ph.pa.cur{opacity:1;transform:none;filter:none}
.ph.pa .eb{justify-content:center}.ph.pa .lead{margin-left:auto;margin-right:auto}
.atl{width:46%}
.aname{font-size:clamp(56px,7.4vw,140px);letter-spacing:-.05em;line-height:1}
.def{margin-top:3.4vh;padding:2.6vh 1.8vw}
.dw{display:flex;align-items:baseline;gap:14px;padding-bottom:1.6vh;border-bottom:1px solid var(--line)}
.dw b{font-family:"New York","Iowan Old Style",Georgia,serif;font-size:clamp(26px,2.3vw,42px);font-weight:600;letter-spacing:-.01em}
.dw span{color:var(--mute);font-size:clamp(13px,1vw,17px);font-style:italic}
.dm{display:grid;grid-template-columns:2vw 1fr;gap:1vw;padding-top:1.8vh}
.dm em{font-style:normal;color:var(--acc);font-weight:700;font-size:clamp(14px,1.1vw,19px)}
.dm p{font-family:"New York","Iowan Old Style",Georgia,serif;font-size:clamp(17px,1.45vw,26px);color:#fff;font-style:italic}
.dm small{display:block;margin-top:.6vh;font-size:clamp(13px,1.05vw,18px);color:var(--cy);line-height:1.4}
.dm small::before{content:"→ ";color:var(--mute)}
.cstats.left{justify-content:flex-start;gap:3vw;margin-top:3.6vh}
.cstats.left div{text-align:left}
.atl .thanks{margin-top:3vh}

/* ---------- close ---------- */
.cstats{display:flex;gap:4vw;margin-top:5vh;justify-content:center;flex-wrap:wrap}
.cstats div{text-align:center}
.cstats b{display:block;font-size:clamp(30px,3vw,56px);font-weight:700;letter-spacing:-.04em}
.cstats span{font-size:12px;letter-spacing:.18em;text-transform:uppercase;color:var(--mute)}
/* ---------- releases ---------- */
.rels{display:grid;grid-template-columns:repeat(3,1fr);gap:1.6vw;margin-top:5vh}
.rel{padding:3.4vh 1.9vw;display:flex;flex-direction:column;gap:1.6vh;min-height:30vh}
.rel .rh{display:flex;align-items:center;gap:14px}
.rel .lg{width:52px;height:52px;border-radius:14px;display:grid;place-items:center;background:rgba(255,255,255,.04);border:1px solid var(--line);flex:none}
.rel .lg svg{width:34px;height:34px}
.rel .lg.awz svg{width:34px;height:30px;color:#f5f5f7;--logo-beam:#f7c52d;--logo-acted:#e84fa3;--logo-estate:#21c4d6}
.rel b{display:block;font-size:clamp(22px,1.9vw,34px);letter-spacing:-.03em}
.rel .kd{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--mute);font-weight:600}
.rel p{font-size:clamp(14px,1.08vw,19px);line-height:1.5;color:var(--ink2)}
.rel .stt{margin-top:auto;align-self:flex-start;display:inline-flex;align-items:center;gap:9px;padding:.9vh 1vw;border-radius:999px;font-size:clamp(12px,.9vw,15px);font-weight:600;color:var(--c);border:1px solid color-mix(in srgb,var(--c) 45%,transparent);background:color-mix(in srgb,var(--c) 10%,transparent)}
.rel .stt i{width:8px;height:8px;border-radius:50%;background:var(--c);box-shadow:0 0 10px var(--c)}
.rel.live .stt i{animation:blink 1.6s infinite}
.thanks{margin-top:7vh;font-size:clamp(16px,1.3vw,22px);color:var(--mute);letter-spacing:.02em}
.thanks b{color:#fff;font-weight:600}
@keyframes hv2-pulse{0%,to{opacity:.25}50%{opacity:1}}@keyframes hv2-blink{50%{opacity:0}}@keyframes hv2-rise{0%{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}.hero-v2{--pad:clamp(20px, 3.34vw, 48px);--container:1856px;--navh:68px;--paper:#f3f1eb;--card:#faf9f6;--ink:#141416;--dim:#6e6d69;--line:#d6d4cc;--bubble:#e8e6e0;--biz:#a97e00;--warm:#f08a1c;--leaf:#7dba2f;--api:#13808a;--api2:#2d4fb4;--api3:#009a6e;--run:#b3306f;--run2:#e5432a;--run3:#7b2d9c;--risk:#b3306f;--impact:#a97e00;--yink:#9a7400;--accent:#c8006c;--f-display:var(--font-display);--f-body:var(--font-sans);--f-mono:var(--font-mono);color:var(--ink);font-family:var(--f-body);-webkit-font-smoothing:antialiased;text-rendering:optimizelegibility}.hero-v2 *,.hero-v2 :before,.hero-v2 :after{box-sizing:border-box}.hero-v2 .wrap{max-width:1360px;padding-left:max(32px, env(safe-area-inset-left,0px));padding-right:max(32px, env(safe-area-inset-right,0px));margin:0 auto}.hero-v2 .site-head{padding-top:12px}.hero-v2 .bar{height:51px;max-width:var(--container);padding:0 max(var(--pad), env(safe-area-inset-right,0px)) 0 max(var(--pad), env(safe-area-inset-left,0px));gap:8px;margin:0 auto;display:flex}.hero-v2 .bar .main{border:1px solid var(--line);flex:1;align-items:center;min-width:0;padding:0 8px 0 16px;display:flex}.hero-v2 .brand{color:var(--ink);font:400 21px/1 var(--f-display);letter-spacing:-.03em;align-items:center;gap:7px;text-decoration:none;display:flex}.hero-v2 .brand svg{flex:none;width:24px;height:24px}.hero-v2 .bar ul{align-items:center;margin:0 0 0 auto;padding:0;list-style:none;display:flex}.hero-v2 .bar ul a{color:var(--ink);font:400 13px/1 var(--f-display);white-space:nowrap;align-items:center;gap:6px;padding:16px;text-decoration:none;display:flex}.hero-v2 .bar ul a svg{opacity:.7;width:8px;height:11px}.hero-v2 .bar ul a:hover{color:var(--dim)}.hero-v2 .theme{all:unset;cursor:pointer;width:46px;height:46px;color:color-mix(in srgb, var(--ink) 70%, transparent);place-items:center;display:grid}.hero-v2 .theme svg{width:16px;height:16px}.hero-v2 .box{border:1px solid var(--line);color:var(--ink);font:600 13px/1 var(--f-display);white-space:nowrap;align-items:center;gap:24px;padding:16px 20px;text-decoration:none;display:flex}.hero-v2 .box svg{width:14px;height:14px}.hero-v2 .box:hover{background:color-mix(in srgb, var(--bubble) 60%, transparent)}.hero-v2 .theme:focus-visible,.hero-v2 .bar a:focus-visible{outline:2px solid var(--ink);outline-offset:3px}.hero-v2 .hero-grid{max-width:var(--container);padding-left:max(var(--pad), env(safe-area-inset-left,0px));padding-right:max(var(--pad), env(safe-area-inset-right,0px));grid-template-columns:minmax(0,1fr) minmax(0,1fr);align-items:center;gap:32px;margin:0 auto;padding-block:clamp(28px,3.4vw,48px) clamp(24px,3vw,40px);display:grid}.hero-v2 .copy{flex-direction:column;align-items:flex-start;gap:24px;min-width:0;display:flex}.hero-v2 .eyebrow{flex-direction:column;align-items:flex-start;gap:10px;display:flex}.hero-v2 .tagline{font:400 11px/1.3 var(--f-mono);letter-spacing:.04em;text-transform:uppercase;align-items:center;gap:10px;margin:0;display:flex}.hero-v2 .kicker{color:var(--accent);border:1px solid var(--accent);padding:2px 6px}.hero-v2 .label{color:color-mix(in srgb, var(--ink) 60%, transparent)}.hero-v2 .hook{font:300 16px/1.35 var(--f-body);letter-spacing:-.02em;color:var(--ink);margin:0}.hero-v2 h1{font:300 clamp(38px, 4.4vw, 68px)/1.1 var(--f-display);letter-spacing:-.05em;text-wrap:balance;color:var(--ink);margin:0}.hero-v2 h1 .rot{outline:1.5px dotted var(--accent);outline-offset:0;min-width:3ch;margin-left:-6px;padding:2px 6px 4px;font-weight:400;display:inline-block;position:relative}.hero-v2 h1 .rot span{transition:opacity .35s,transform .35s;display:inline-block}.hero-v2 h1 .rot span.out{opacity:0;transform:translateY(-8px)}.hero-v2 h1 .tail{font:300 22px/1.35 var(--f-display);letter-spacing:-.03em;color:color-mix(in srgb, var(--ink) 60%, transparent);margin-top:16px;display:block}.hero-v2 .sub{max-width:480px;font:300 16px/1.35 var(--f-body);letter-spacing:-.02em;color:color-mix(in srgb, var(--ink) 60%, transparent);margin:0}.hero-v2 .proof{font:400 14px/1.3 var(--f-body);letter-spacing:-.02em;color:var(--ink);flex-wrap:wrap;gap:8px 24px;margin:0;padding:0;list-style:none;display:flex}.hero-v2 .proof li{align-items:center;gap:8px;display:flex}.hero-v2 .proof li:before{content:"";background:var(--api);border-radius:50%;width:5px;height:5px}.hero-v2 .ctas{flex-wrap:wrap;align-items:center;gap:8px;padding-top:8px;display:flex}.hero-v2 .btn{font:500 13px/1.3 var(--f-display);border:1px solid var(--ink);align-items:center;gap:24px;padding:13px 16px;text-decoration:none;display:inline-flex}.hero-v2 .btn.primary{background:var(--ink);color:var(--paper);font-weight:600}.hero-v2 .btn.ghost{color:var(--ink);background:0 0}.hero-v2 .btn .arr{flex:none;width:15px;height:7px;transition:transform .2s}.hero-v2 .btn:hover .arr{transform:translate(3px)}.hero-v2 .btn:focus-visible,.hero-v2 .next:focus-visible{outline:2px solid var(--ink);outline-offset:3px}.hero-v2 .next{border-top:1px solid var(--line);color:inherit;align-self:stretch;align-items:center;gap:14px;margin-top:16px;padding-top:24px;text-decoration:none;display:flex}.hero-v2 .next .nc{border:1px solid color-mix(in srgb, var(--ink) 35%, transparent);width:34px;height:34px;color:color-mix(in srgb, var(--ink) 50%, transparent);border-radius:50%;flex:none;place-items:center;transition:border-color .2s,color .2s;display:grid}.hero-v2 .next .nc svg{width:13px;height:13px}.hero-v2 .strack:before,.hero-v2 .tseg .tr:before,.hero-v2 .ntl .nbar:before{content:"";position:absolute;inset:-8px 0}.hero-v2 .strack,.hero-v2 .tseg .tr,.hero-v2 .ntl .nbar{transition:transform .15s}.hero-v2 .strack:hover,.hero-v2 .strack.scrub,.hero-v2 .tseg .tr:hover,.hero-v2 .tseg .tr.scrub,.hero-v2 .ntl .nbar:hover,.hero-v2 .ntl .nbar.scrub{transform:scaleY(2)}.hero-v2 .next .nt{text-align:left;display:block}.hero-v2 .next small{font:400 10px/1 var(--f-mono);letter-spacing:.16em;text-transform:uppercase;color:var(--dim);display:block}.hero-v2 .next b{font:500 15px/1.3 var(--f-body);letter-spacing:-.01em;color:color-mix(in srgb, var(--ink) 78%, transparent);margin-top:9px;display:block}.hero-v2 .next:hover .nc{border-color:color-mix(in srgb, var(--ink) 55%, transparent);color:var(--ink)}@media (max-width:1180px){.hero-v2 .bar ul{display:none}.hero-v2 .bar .theme{margin-left:auto}}@media (max-width:560px){.hero-v2 .bar{gap:6px}.hero-v2 .bar .main{padding:0 4px 0 12px}.hero-v2 .box.login{display:none}.hero-v2 .box{gap:10px;padding:0 12px}.hero-v2 .sub{font-size:16px}}@media (prefers-reduced-motion:reduce){.hero-v2 h1 .rot span{transition:none}.hero-v2 .chat .caret{animation:none}}.hero-v2 .stage{min-width:0;position:relative}.hero-v2 .kg{isolation:isolate;position:relative}.hero-v2 .kg canvas#g{z-index:0;pointer-events:none;width:100%;height:100%;display:block;position:absolute;inset:0}.hero-v2 .kg .col{z-index:1;flex-direction:column;align-items:center;width:100%;display:flex;position:relative}.hero-v2 .gbox{width:var(--gd,320px);height:var(--gd,320px);pointer-events:none;flex:none}.hero-v2 .tlw,.hero-v2 .sbar,.hero-v2 .ncard,.hero-v2 .askw,.hero-v2 .wstat{display:none}.hero-v2 .sq{flex:none;width:7px;height:7px}.hero-v2 .pp{border:1px solid var(--line);background:var(--card);width:34px;height:34px;color:var(--ink);cursor:pointer;border-radius:50%;flex:none;place-items:center;padding:0;display:grid}.hero-v2 .pp svg{fill:currentColor;width:11px;height:11px}.hero-v2 .pp:hover{border-color:var(--dim)}.hero-v2 .pp:focus-visible,.hero-v2 .tab:focus-visible,.hero-v2 .tseg:focus-visible,.hero-v2 .nsteps button:focus-visible{outline:2px solid var(--ink);outline-offset:3px}.hero-v2 .lines .ln{white-space:nowrap;text-overflow:ellipsis;overflow:hidden}.hero-v2 .lines .ln b{margin-right:7px;font-weight:500}.hero-v2 .lines .ln span{color:var(--ink)}.hero-v2 .lines .ln:nth-last-child(n+2){opacity:.6}.hero-v2 .lines .ln:nth-last-child(n+5){opacity:.32}.hero-v2 .lines .ln:last-child{animation:.35s both hv2-rise}.hero-v2 .lines .ln.cur span{font-weight:600}.hero-v2 .lbl{font:500 9.5px/1 var(--f-mono);letter-spacing:.14em;text-transform:uppercase;color:var(--dim);white-space:nowrap;text-overflow:ellipsis;overflow:hidden}.hero-v2 .srow{font:400 10.5px/1.6 var(--f-body);color:var(--dim);grid-template-columns:6px minmax(0,1fr) auto;align-items:center;gap:7px;display:grid}.hero-v2 .srow .sq{width:6px;height:6px}.hero-v2 .srow>span:nth-child(2){white-space:nowrap;text-overflow:ellipsis;overflow:hidden}.hero-v2 .srow b{font:500 10.5px/1 var(--f-mono);color:var(--ink);font-variant-numeric:tabular-nums}.hero-v2 .srow.tot{border-top:1px dashed color-mix(in srgb, var(--line) 80%, transparent);margin-top:6px;padding-top:6px}.hero-v2 .qlist .q{font:400 10.5px/1.6 var(--f-mono);color:var(--ink);grid-template-columns:auto minmax(0,1fr);gap:7px;display:grid}.hero-v2 .qlist .q i{color:var(--dim);font-style:normal;font-weight:500}.hero-v2 .qlist .q span{white-space:nowrap;text-overflow:ellipsis;overflow:hidden}.hero-v2 .qlist .q.cur i{color:var(--qc)}.hero-v2 .qlist .q.cur span{white-space:normal;font-weight:600}.hero-v2 .qlist .q:nth-last-child(n+2){opacity:.6}.hero-v2 .qlist .q:nth-last-child(n+4){opacity:.32}.hero-v2 .qhead .lbl{display:block}.hero-v2 .qhead b{font:400 13px/1.1 var(--f-body);color:var(--ink);margin-top:5px;display:block}.hero-v2 .qlist{margin-top:9px}.hero-v2 .chat .umsg{background:var(--bubble);max-width:92%;font:500 13px/1.45 var(--f-body);letter-spacing:-.003em;color:var(--ink);border-radius:12px 12px 3px;align-self:flex-end;padding:9px 12px}.hero-v2 .chat .amsg{grid-template-columns:16px minmax(0,1fr);align-items:start;gap:10px;display:grid}.hero-v2 .chat .amark{background:conic-gradient(var(--biz) 0 33%, var(--api) 0 66%, var(--run) 0);border-radius:50%;width:14px;height:14px;margin-top:3px;-webkit-mask:radial-gradient(circle,#0000 3.5px,#000 4px);mask:radial-gradient(circle,#0000 3.5px,#000 4px)}.hero-v2 .chat .spark{width:17px;height:17px;color:var(--risk)}.hero-v2 .chat .think{font:500 11px/1.45 var(--f-mono);letter-spacing:.02em;color:var(--dim)}.hero-v2 .chat .think code{font:400 9.5px/1.5 var(--f-mono);opacity:.85;word-break:break-word;margin-top:5px;display:block}.hero-v2 .chat .think code em{color:var(--qc);font-style:normal}.hero-v2 .chat .dots{vertical-align:1px;gap:3px;margin-right:7px;display:inline-flex}.hero-v2 .chat .dots i{background:var(--qc);border-radius:50%;width:4px;height:4px;animation:1s ease-in-out infinite hv2-pulse}.hero-v2 .chat .dots i:nth-child(2){animation-delay:.15s}.hero-v2 .chat .dots i:nth-child(3){animation-delay:.3s}.hero-v2 .chat .atext{font:400 12.5px/1.55 var(--f-body);letter-spacing:-.003em;color:color-mix(in srgb, var(--ink) 78%, var(--paper))}.hero-v2 .chat .atext b{color:var(--ink);font-weight:600}.hero-v2 .chat .caret{vertical-align:-2px;background:var(--qc);width:1.5px;height:1em;margin-left:1px;animation:1s step-end infinite hv2-blink;display:inline-block}.hero-v2 .chat .sugg{border:1px solid var(--line);background:color-mix(in srgb, var(--bubble) 55%, var(--card));font:400 11px/1.55 var(--f-mono);color:var(--ink);border-radius:8px;margin-top:10px;padding:9px 11px 10px}.hero-v2 .chat .sugg .sh{font:500 9.5px/1 var(--f-mono);letter-spacing:.08em;text-transform:uppercase;color:var(--dim);justify-content:space-between;margin-bottom:5px;display:flex}.hero-v2 .chat .sugg .sq2{animation:.4s both hv2-rise;animation-delay:var(--d);grid-template-columns:12px minmax(0,1fr);gap:4px;padding:1px 0;display:grid}.hero-v2 .chat .sugg .sq2 i{color:var(--qc);font-style:normal}.hero-v2 .chat .prompt{border:1px solid var(--line);background:var(--card);border-radius:12px;align-items:center;gap:10px;padding:8px 8px 8px 12px;display:flex;box-shadow:0 1px #00000008,0 8px 22px -16px #00000073}.hero-v2 .chat .pin{min-width:0;font:400 13px/1.45 var(--f-body);color:var(--ink);white-space:nowrap;text-overflow:ellipsis;flex:1;overflow:hidden}.hero-v2 .chat .pin .ph{color:var(--dim)}.hero-v2 .chat .pin .caret{background:var(--ink)}.hero-v2 .chat .psend{background:color-mix(in srgb, var(--accent) 35%, var(--line));width:26px;height:26px;color:var(--paper);border-radius:8px;flex:none;place-items:center;transition:background .2s,transform .2s;display:grid}.hero-v2 .chat .psend.ready{background:var(--accent);transform:scale(1.06)}.hero-v2 .chat .psend svg{width:13px;height:13px}.hero-v2 .chat .hd{font:500 10px/1 var(--f-mono);letter-spacing:.14em;text-transform:uppercase;color:var(--dim);align-items:center;gap:8px;display:flex}.hero-v2 .chat .hd .dot{background:var(--risk);border-radius:50%;width:7px;height:7px}.hero-v2 .chat .hd .sp{flex:1}.hero-v2 .chat .thread{flex-direction:column;gap:12px;display:flex}.hero-v2 .pop{z-index:5;background:var(--card);border:1px solid var(--ink);width:288px;box-shadow:4px 4px 0 color-mix(in srgb, var(--ink) 14%, transparent);opacity:0;pointer-events:none;will-change:transform,opacity;padding:12px 14px 13px;position:absolute;top:0;left:0}.hero-v2 .pop .ph{justify-content:space-between;align-items:center;display:flex}.hero-v2 .pop .pt{font:600 10px/1 var(--f-mono);letter-spacing:.12em;color:#fff;background:var(--pc);padding:5px 6px}.hero-v2 .pop .pt[style*=--biz]{color:#141416}.hero-v2 .pop .px{font:400 16px/1 var(--f-mono);color:var(--dim)}.hero-v2 .pop .pn{font:500 14px/1.3 var(--f-mono);color:var(--ink);word-break:break-word;margin-top:10px}.hero-v2 .pop dl{border-top:1px solid var(--line);grid-template-columns:auto 1fr;gap:6px 12px;margin:10px 0 0;padding-top:10px;display:grid}.hero-v2 .pop dt{font:500 10px/1.45 var(--f-mono);letter-spacing:.06em;text-transform:uppercase;color:var(--dim)}.hero-v2 .pop dd{min-width:0;font:400 12.5px/1.4 var(--f-body);color:var(--ink);overflow-wrap:anywhere;margin:0}@media (max-width:560px){.hero-v2 .pop{width:240px}}@media (min-width:1280px){.hero-v2 .hero{height:calc(100svh - var(--navh,71px) - 8px);min-height:520px;display:flex;position:relative}.hero-v2 .hero-grid{flex:1;justify-content:space-between;align-items:center;gap:40px;width:100%;display:flex}.hero-v2 h1{font-size:clamp(40px,min(4.75vw,7.2vh),68px)}.hero-v2 h1 .tail{font-size:clamp(18px,min(1.6vw,2.6vh),22px)}.hero-v2 .copy{z-index:2;flex:0 690px;position:relative}.hero-v2 .stage{flex:none;align-self:stretch;align-items:center;display:flex}.hero-v2 .kg{width:100%}}@media (min-width:1280px) and (max-width:1920px){.hero-v2 .hero-grid{padding:32px calc(max(var(--pad), env(safe-area-inset-right,0px)) - 8px) 21px calc(max(var(--pad), env(safe-area-inset-left,0px)) - 8px);gap:15px}.hero-v2 .copy{margin-bottom:11px}.hero-v2 .stage{width:min(683px,52vw)}.hero-v2 .kg .col{gap:11px}.hero-v2 .sbar{flex-direction:column;flex:none;gap:11px;width:100%;height:198px;display:flex}.hero-v2 .spanel{height:144px;position:relative}.hero-v2 .spanel>div{opacity:0;visibility:hidden;align-items:flex-end;gap:46px;transition:opacity .45s,visibility 0s .45s;display:flex;position:absolute;inset:0}.hero-v2 .spanel>div.on{opacity:1;visibility:visible;transition:opacity .45s}.hero-v2 .ssum{flex:0 0 154px;min-width:0}.hero-v2 .ssum .lbl{display:block}.hero-v2 .ssum .big{font:700 13px/1.1 var(--f-body);color:var(--ink);font-variant-numeric:tabular-nums;margin:2px 0 3px}.hero-v2 .ssum .big.reg{margin:5px 0 0;font-weight:400}.hero-v2 .ssum .rows{gap:3px;display:grid}.hero-v2 .ssum .rows.rel{gap:0;margin-top:6px}.hero-v2 .sfeed{min-width:0;max-width:416px;font:400 10.5px/1.75 var(--f-mono);color:var(--dim);flex:416px}.hero-v2 .sp3{align-items:stretch!important;gap:16px!important}.hero-v2 .sq3{flex:1;align-self:flex-end;min-width:0}.hero-v2 .mchat{z-index:3;border:1px solid var(--line);background:var(--paper);border-radius:4px;flex-direction:column;flex:0 0 300px;align-self:flex-end;gap:10px;width:300px;min-width:0;max-width:300px;min-height:100%;padding:13px 13px 12px;display:flex;position:relative;box-shadow:0 8px 36px -22px #00000073}.hero-v2 .mchat .hd{display:none}.hero-v2 .mchat .prompt{margin-top:auto}.hero-v2 .mchat.typing:before{content:"Open the story notebook";font:500 10px/1.4 var(--f-mono);letter-spacing:.14em;text-transform:uppercase;color:var(--dim);opacity:.8;flex:1;place-items:center;display:grid}.hero-v2 .mchat .thread{flex:1;gap:9px}.hero-v2 .mchat .umsg{padding:7px 10px;font-size:11px}.hero-v2 .mchat .sugg{margin-top:8px;padding:7px 9px 8px;font-size:10px}.hero-v2 .mchat .amsg{grid-template-columns:14px minmax(0,1fr);align-items:start;gap:8px;display:grid}.hero-v2 .mchat .atext{letter-spacing:-.003em;font-size:11px;line-height:1.55}.hero-v2 .mchat .think{font-size:9.5px}.hero-v2 .mchat .think code{display:none}.hero-v2 .mchat .prompt{border-radius:9px;gap:7px;padding:3px 4px 3px 7px;box-shadow:0 1px #00000008}.hero-v2 .mchat .pin{font-size:9.6px;line-height:1.45}.hero-v2 .mchat .psend{border-radius:6px;width:19px;height:19px}.hero-v2 .mchat .psend svg{width:10px;height:10px}.hero-v2 .stabs{position:relative}.hero-v2 .strack{background:var(--line);cursor:pointer;touch-action:none;height:2px;margin-top:1px;position:relative}.hero-v2 .strack i{height:100%;top:0;left:var(--fl,0);width:var(--fw,0);background:var(--ink);position:absolute}.hero-v2 .srowt{align-items:flex-start;gap:16px;height:32px;margin-top:8px;display:flex}.hero-v2 .tab{all:unset;cursor:pointer;flex:0 168px;align-items:flex-start;gap:5px;min-width:0;transition:flex-grow .5s,flex-basis .5s;display:flex}.hero-v2 .tab.cur{flex:1 1 0;gap:8px}.hero-v2 .tab .sn{font:500 11px/1 var(--f-mono);color:var(--dim);border:1px solid #0000;flex:none;padding:2px 4px;font-style:normal}.hero-v2 .tab.cur .sn{color:var(--ink);border-color:var(--line);padding:1.5px 3px}.hero-v2 .tab .tt{-webkit-line-clamp:2;font:500 13px/15px var(--f-body);color:var(--dim);text-wrap:balance;-webkit-box-orient:vertical;display:-webkit-box;overflow:hidden}.hero-v2 .tab.done .tt{color:color-mix(in srgb, var(--ink) 70%, var(--paper))}.hero-v2 .tab.cur .tt{color:var(--ink);white-space:nowrap;text-overflow:ellipsis;font-weight:600;line-height:14.3px;display:block;overflow:hidden}.hero-v2 .tab .ts{font:400 11.5px/14.95px var(--f-body);color:var(--dim);white-space:nowrap;text-overflow:ellipsis;margin-top:2px;display:none;overflow:hidden}.hero-v2 .tab.cur .ts{display:block}.hero-v2 .tab>span:last-child{min-width:0}.hero-v2 .stabs .pp{width:24px;height:24px}.hero-v2 .stabs .pp svg{width:9px;height:9px}}@media (min-width:1921px){.hero-v2 .hero-grid{max-width:var(--container);padding:32px 0 28px max(var(--pad), env(safe-area-inset-left,0px));margin:0 auto}.hero-v2 .copy{margin-bottom:clamp(64px,11vh,140px)}.hero-v2 .stage{width:961px}.hero-v2 .kg .col{gap:var(--tg,40px)}.hero-v2 .tlw{box-sizing:border-box;align-items:flex-start;gap:16px;width:100%;padding-right:0;display:flex}.hero-v2 .tsegs{flex:1;grid-template-columns:repeat(3,minmax(0,1fr));column-gap:16px;min-width:0;display:grid}.hero-v2 .tseg{all:unset;cursor:pointer;flex-direction:column;min-width:0;display:flex}.hero-v2 .tseg .h{font:600 13px/1.25 var(--f-body);color:var(--dim);align-items:baseline;min-height:16px;transition:color .3s;display:flex}.hero-v2 .tseg .sn{font:500 11px/1 var(--f-mono);color:var(--dim);border:1px solid var(--line);vertical-align:1px;flex:none;margin-right:7px;padding:3px 4px;font-style:normal}.hero-v2 .tseg.cur .sn{color:var(--sc);border-color:currentColor}.hero-v2 .tseg.cur .h{color:var(--ink)}.hero-v2 .tseg.done .h{color:color-mix(in srgb, var(--ink) 70%, var(--paper))}.hero-v2 .tseg .s{font:400 11.5px/1.3 var(--f-body);color:var(--dim);opacity:.75;margin-top:4px;padding:4px 0 10px}.hero-v2 .tseg.cur .s{opacity:1}.hero-v2 .tseg .tr{background:var(--line);cursor:pointer;touch-action:none;height:2px;margin-top:4px;position:relative}.hero-v2 .tseg .tr span{background:var(--ink);width:0;height:100%;display:block}.hero-v2 .tseg.cur .tr span{background:var(--sc)}.hero-v2 .tseg .log{height:104px;font:400 10.5px/1.6 var(--f-mono);color:var(--dim);margin-top:11px;display:block;overflow:hidden}.hero-v2 .tseg:not(.cur):not(.done) .log{opacity:.4}.hero-v2 .tseg .log .sum{animation:.5s both hv2-rise}.hero-v2 .tseg .log .big{font:400 13px/1.1 var(--f-body);color:var(--ink);font-variant-numeric:tabular-nums;margin:5px 0 6px}.hero-v2 .askw{z-index:2;width:var(--aw,260px);left:var(--al,0);bottom:var(--ab,0);border:1px solid var(--line);background:color-mix(in srgb, var(--paper) 90%, transparent);-webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px);opacity:0;visibility:hidden;padding:16px 16px 14px;transition:opacity .5s,transform .5s,visibility 0s .5s;display:block;position:absolute;transform:translateY(6px);box-shadow:0 18px 40px -26px #00000073}.hero-v2 .askw.on{opacity:1;visibility:visible;transition:opacity .5s,transform .5s;transform:none}.hero-v2 .askw .hd{margin-bottom:12px}.hero-v2 .askw .prompt{margin-top:12px}.hero-v2 .wstat{z-index:2;left:var(--wl,0);bottom:var(--wb,220px);opacity:0;visibility:hidden;pointer-events:none;width:240px;transition:opacity .5s,visibility 0s .5s;display:block;position:absolute}.hero-v2 .wstat.on{opacity:1;visibility:visible;transition:opacity .5s}.hero-v2 .wcard{display:none}.hero-v2 .wcard.on{animation:.5s hv2-rise;display:block}.hero-v2 .wstat .lbl{font-size:10px;display:block}.hero-v2 .wstat .big{font:400 16px/1.25 var(--f-body);color:var(--ink);font-variant-numeric:tabular-nums;margin-top:6px}.hero-v2 .wstat .rows{gap:7px;width:max-content;min-width:150px;margin-top:12px;display:grid}.hero-v2 .wstat .srow{grid-template-columns:8px minmax(0,1fr) auto;gap:10px;font-size:12px;line-height:1.25}.hero-v2 .wstat .srow .sq{width:8px;height:8px}.hero-v2 .wstat .srow b{font-size:11.5px}.hero-v2 .wchip{font:500 10px/1 var(--f-mono);letter-spacing:.14em;text-transform:uppercase;color:var(--ink);align-items:center;gap:9px;margin-top:16px;display:flex}.hero-v2 .wchip b{font:500 10.5px/1 var(--f-mono);letter-spacing:.06em;color:var(--cc);border:1px solid var(--cc);background:color-mix(in srgb, var(--cc) 10%, var(--card));padding:5px 6px}}@media (min-width:2400px){.hero-v2 .hero-grid{justify-content:center;gap:63px}}@media (min-width:1921px) and (max-height:860px){.hero-v2 .askw .umsg{display:none}}@media (max-width:1279px){.hero-v2 .hero-grid{padding:0 max(var(--pad), env(safe-area-inset-right,0px)) 24px max(var(--pad), env(safe-area-inset-left,0px));display:block}.hero-v2 .copy{max-width:640px;min-height:calc(100svh - var(--navh,71px));box-sizing:border-box;text-align:center;flex-direction:column;justify-content:center;align-items:center;margin-inline:auto;padding-block:28px;display:flex}.hero-v2 .copy>*{max-width:100%}.hero-v2 .eyebrow{align-items:center}.hero-v2 .tagline{justify-content:center}.hero-v2 .next{display:none}.hero-v2 .sub{margin-inline:auto}.hero-v2 .proof,.hero-v2 .ctas{justify-content:center}.hero-v2 .kg{min-height:100svh;display:flex}.hero-v2 .kg .col{flex:1;justify-content:flex-start;gap:12px;min-height:100%}.hero-v2 .gbox{aspect-ratio:1;width:min(100%,760px);height:auto}.hero-v2 .ncard{border:1px solid var(--line);background:color-mix(in srgb, var(--paper) 88%, transparent);-webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px);flex:1;grid-template-columns:minmax(0,1fr) minmax(0,1fr);width:100%;max-width:660px;min-height:379px;display:grid}.hero-v2 .nl,.hero-v2 .nr{flex-direction:column;gap:16px;min-width:0;padding:19px 19px 21px;display:flex}.hero-v2 .ntop{flex-direction:column;align-items:flex-start;gap:14px;display:flex}.hero-v2 .nsteps{align-items:center;gap:6px;display:flex}.hero-v2 .nsteps button{all:unset;cursor:pointer;font:500 11px/1 var(--f-mono);color:var(--dim);border:1px solid var(--line);background:var(--card);padding:7px 8px}.hero-v2 .nsteps button.cur{color:var(--sc);border-color:var(--sc);background:color-mix(in srgb, var(--sc) 10%, var(--card))}.hero-v2 .nsteps i{background:var(--line);width:8px;height:1px;display:block}.hero-v2 .ntl{grid-template-columns:auto repeat(3,minmax(0,1fr)) auto;align-items:center;column-gap:8px;width:100%;display:grid}.hero-v2 .ntl .pp{width:24px;height:24px;margin-right:0}.hero-v2 .ntl .pp svg{width:9px;height:9px}.hero-v2 .ntl .nbar{background:var(--line);cursor:pointer;touch-action:none;height:2px;display:block;position:relative}.hero-v2 .ntl .nbar span{background:var(--ink);width:0;height:100%;display:block}.hero-v2 .ntl .tc{font:500 10px/1 var(--f-mono);color:var(--dim);font-variant-numeric:tabular-nums;white-space:nowrap;margin-left:4px}.hero-v2 .nst{width:100%;display:grid}.hero-v2 .nst>div{opacity:0;grid-area:1/1;transition:opacity .5s,transform .5s;transform:translateY(4px)}.hero-v2 .nst>div.on{opacity:1;transform:none}.hero-v2 .nst b{font:600 14.5px/1.25 var(--f-body);display:block}.hero-v2 .nst span{font:400 12px/1.35 var(--f-body);color:var(--dim);margin-top:4px;display:block}.hero-v2 .nchip{font:500 10px/1 var(--f-mono);letter-spacing:.14em;text-transform:uppercase;color:var(--ink);align-items:center;gap:9px;display:flex}.hero-v2 .nchip b{font:500 10px/1 var(--f-mono);letter-spacing:.06em;color:var(--cc);border:1px solid var(--cc);background:color-mix(in srgb, var(--cc) 10%, var(--card));padding:6px 7px}.hero-v2 .nstats{border-top:1px solid var(--line);padding-top:17px}.hero-v2 .nstats .lbl{font-size:10px}.hero-v2 .nstats .big{font:400 14.5px/1.25 var(--f-body);color:var(--ink);font-variant-numeric:tabular-nums;margin-top:6px}.hero-v2 .nstats .rows{gap:7px;margin-top:12px;display:grid}.hero-v2 .nstats .srow{grid-template-columns:8px minmax(0,1fr) auto;gap:8px;font-size:12px;line-height:1.25}.hero-v2 .nstats .srow .sq{width:7px;height:7px}.hero-v2 .nstats .srow b{font-size:11.5px}.hero-v2 .nfeed{min-height:0;font:400 10.5px/1.75 var(--f-mono);color:var(--dim);flex:1;overflow:hidden}.hero-v2 .nq,.hero-v2 .nchat,.hero-v2 .ncard[data-stage="3"] .nchip,.hero-v2 .ncard[data-stage="3"] .nstats,.hero-v2 .ncard[data-stage="3"] .nfeed{display:none}.hero-v2 .ncard[data-stage="3"] .nq{display:block}.hero-v2 .ncard[data-stage="3"] .nchat{border:1px solid var(--line);background:color-mix(in srgb, var(--paper) 90%, transparent);flex-direction:column;padding:16px 16px 14px;display:flex;box-shadow:0 18px 40px -26px #00000073}.hero-v2 .nchat .hd{margin-bottom:12px}.hero-v2 .nchat:not(.typing) .prompt{display:none}.hero-v2 .nq .q span{white-space:normal}}@media (max-width:560px){.hero-v2 .ncard{box-sizing:border-box;grid-template-columns:minmax(0,1fr);gap:16px;max-width:none;padding:19px 19px 21px}.hero-v2 .nl,.hero-v2 .nr{display:contents}.hero-v2 .ntop{order:1}.hero-v2 .nfeed{flex:none;order:2}.hero-v2 .nstats{order:3}.hero-v2 .nq{order:2}.hero-v2 .nchat{order:3}.hero-v2 .nfeed{height:110px}}@media (max-width:1279px){.hero-v2 h1{font-size:clamp(38px,5.291vw + 17.3651px,58px)}.hero-v2 h1 .tail{font-size:clamp(18px,2.116vw + 9.7476px,26px)}}[data-v-theme=dark] .hero-v2{--paper:#030305;--card:#101015;--ink:#edebe6;--dim:#9a988f;--line:#2b2b31;--bubble:#1c1c22;--biz:#e2b04c;--warm:#f5a55a;--leaf:#a6d46a;--api:#5ec2b8;--api2:#8ea2f2;--api3:#5ed6a6;--run:#f07db8;--run2:#f58a6e;--run3:#c08de6;--risk:#f07db8;--impact:#f3d96b;--yink:#f3d96b;--accent:#f07db8;--lightningcss-light: ;--lightningcss-dark:initial;color-scheme:dark}


/* The continuous zoom is the visual centre of this story. */
.zoom-sl .rail.r.v{transform:translateY(-50%)}
.zoom-sl .pow{left:5.5vw;width:25vw;top:49%}
.zoom-sl .pow h2{font-size:clamp(28px,2.8vw,46px);line-height:1.1}
.zoom-sl .lvs{height:32vh;margin-top:3vh}
.zoom-sl .lv b{font-size:clamp(21px,1.8vw,30px)}
.zoom-sl .lv p{font-size:clamp(14px,1.05vw,18px);line-height:1.65}
.rail button{all:unset;display:flex;align-items:center;gap:12px;font-size:12px;min-height:34px;width:132px;justify-content:flex-end;letter-spacing:.12em;text-transform:uppercase;color:var(--dim);cursor:pointer;transition:color .5s}
.rail button i{width:44px;transform:scaleX(.5);transform-origin:right;height:2px;border-radius:2px;background:var(--dim);transition:all .6s var(--ease)}
.rail button.cur{color:#fff}.rail button.cur i{transform:scaleX(1);background:var(--c);box-shadow:0 0 14px var(--c)}
.rail button.past{color:var(--mute)}.rail button:hover{color:#fff}.rail button:focus-visible{outline:2px solid var(--c);outline-offset:8px}
.zoom-readout{position:absolute;left:66%;top:8vh;transform:translateX(-50%);display:flex;gap:14px;align-items:center;font:12px 'Geist Mono',monospace;text-transform:uppercase;letter-spacing:.1em;color:var(--ink2);padding:10px 14px;border:1px solid var(--line);border-radius:6px;background:rgba(4,5,10,.65)}
.zoom-readout b{color:var(--cy);font-weight:500}.zoom-hint{position:absolute;left:5.5vw;bottom:6vh;max-width:25vw;color:var(--mute);font-size:12px;line-height:1.6}
@media(max-width:760px){.zoom-sl .rail.r.v{transform:none}.zoom-sl .pow{left:6vw;top:8vh;width:88vw;transform:none}.zoom-sl .pow h2{font-size:30px;line-height:1.05}.zoom-sl .lvs{position:fixed;left:6vw;right:6vw;bottom:12vh;height:18vh;margin:0}.zoom-sl .lv b{font-size:22px}.zoom-sl .lv p{font-size:14px;max-width:80vw}.zoom-sl .rail{left:6vw;right:6vw;top:auto;bottom:4vh;transform:none;flex-direction:row;justify-content:space-between;gap:8px;align-items:center}.rail button{font-size:9px;width:auto;justify-content:center;min-width:44px;min-height:44px;gap:0;flex-direction:column}.rail button i{margin-top:9px;width:20px}.rail button.cur i{width:28px}.zoom-readout{left:50%;top:25vh;font-size:10px}.zoom-hint{display:none}}
</style>
</head>
<body>
<canvas id="bg"></canvas>
<div class="vig"></div>
<div id="brand"><b>Studio</b>Behind the Frame</div>
<div id="chap"></div>
<div id="num"></div>
<div id="prog"></div>
<div id="hint" style="display:none"></div>

<main id="deck">
<!-- 1 · The film -->
<section class="sl center" data-ch="The Last Lantern">
  <div class="eb r"><i></i>A three-minute fictional short</div>
  <h1 class="wr">The Last <span class="g">Lantern</span></h1>
  <p class="lead r" style="--d:.4s;color:var(--ink2)">On the last night of a small-town cinema, the final reel is blank.</p>
  <p class="lead r" style="--d:.65s">Mira, the projectionist, turns over a ticket and writes two words: <b style="color:#fff">Your turn.</b></p>
  <p class="foot r" style="--d:.85s">A film about passing a story on. Told by moving closer.</p>
</section>
<!-- 2 · The signature zoom -->
<section class="sl zoom-sl" data-ch="One continuous zoom" data-steps="4">
  <div class="pow">
    <div class="eb r"><i></i>One continuous zoom</div>
    <h2 class="sm wr">One story.<br><span class="g">Five depths.</span></h2>
    <div class="lvs r" style="--d:.2s">
      <div class="lv" data-at="0" style="--c:#c08cff"><small>Film</small><b>The Last Lantern</b><p>Eight sequences trace the cinema's last evening. Follow <em>The final screening</em> into the room.</p></div>
      <div class="lv" data-at="1" style="--c:#ff8fc8"><small>Sequence</small><b>The final screening</b><p>Nine scene beats move from discovery to invitation. The turning point: <em>Turn over the ticket.</em></p></div>
      <div class="lv" data-at="2" style="--c:#7f9cff"><small>Scene</small><b>Turn over the ticket</b><p>Eight shots carry one decision. We follow <em>The pencil moves</em> from the room to Mira's hand.</p></div>
      <div class="lv" data-at="3" style="--c:#5ad8ff"><small>Shot</small><b>The pencil moves</b><p>A hand, a ticket, a pencil. The projector hum continues as Mira begins to write.</p></div>
      <div class="lv" data-at="4" style="--c:#3ddc97"><small>Detail</small><b>“Your turn.”</b><p>Two words change an unfinished screening into an invitation. The smallest detail holds the whole story.</p></div>
    </div>
  </div>
  <div class="zoom-readout" aria-label="Camera depth"><span id="zoomDepth">Film</span><b id="zoomScale">1×</b></div>
  <nav class="rail r" style="--d:.2s" aria-label="Choose a zoom depth">
    <button type="button" data-at="0" data-zoom-level="0" style="--c:#c08cff" aria-label="Zoom to Film">Film<i></i></button>
    <button type="button" data-at="1" data-zoom-level="1" style="--c:#ff8fc8" aria-label="Zoom to Sequence">Sequence<i></i></button>
    <button type="button" data-at="2" data-zoom-level="2" style="--c:#7f9cff" aria-label="Zoom to Scene">Scene<i></i></button>
    <button type="button" data-at="3" data-zoom-level="3" style="--c:#5ad8ff" aria-label="Zoom to Shot">Shot<i></i></button>
    <button type="button" data-at="4" data-zoom-level="4" style="--c:#3ddc97" aria-label="Zoom to Detail">Detail<i></i></button>
  </nav>
  <p class="zoom-hint">Use the depth controls or the arrow keys. Move back to see how the detail belongs to the film.</p>
</section>
<!-- 3 · The craft -->
<section class="sl" data-ch="Make the close-up count">
  <div class="eb r"><i></i>Three deliberate choices</div>
  <h2 class="sm wr">Make the close-up <span class="g">earn its place.</span></h2>
  <div class="trio">
    <div class="inc card r"><div class="yr">LIGHT</div><b>Keep it simple</b><div class="big">1<small>window</small></div><p class="what">The last daylight touches the paper. The room falls away; the handwriting stays visible.</p><div class="ask"><small>What we notice</small>The ticket feels handled, ordinary and real.</div></div>
    <div class="inc card r"><div class="yr">SOUND</div><b>Leave room</b><div class="big">No<small>musical cue</small></div><p class="what">Keep the pencil scratch and the projector hum. Let the audience discover the words themselves.</p><div class="ask"><small>What we hear</small>A small human gesture inside a familiar room.</div></div>
    <div class="inc card r"><div class="yr">EDIT</div><b>Hold the frame</b><div class="big">2<small>quiet beats</small></div><p class="what">Stay after the final full stop. Cut only when the ticket leaves Mira's hand.</p><div class="ask"><small>What we feel</small>The invitation has passed to someone else.</div></div>
  </div>
  <p class="lead r">The zoom tells us <b style="color:#fff">where to look.</b> The craft tells us why it matters.</p>
</section>
<!-- 4 · The payoff -->
<section class="sl" data-ch="The room answers" data-steps="2">
  <div class="night2">
    <div class="nl">
      <div class="eb r"><i></i>The last scene</div>
      <div class="clock r"><span data-txt="00:00|00:04|00:08">00:00</span><small>scene time</small></div>
      <div class="nar r">
        <p data-at="0">Mira turns over the ticket. <b>“Your turn.”</b> The pencil stops.</p>
        <p data-at="1">She passes it to a child in the front row. <b>Another hand begins a sentence.</b></p>
        <p data-at="2">The camera returns to the room. Tickets move between strangers. <b>The screening has an ending after all.</b></p>
      </div>
      <p class="lead r" style="margin-top:3vh">The close-up makes the invitation legible.<br>The wide shot shows what it changes.</p>
    </div>
    <div class="con card r" data-stc>
      <div class="chd"><b>Final sequence · shooting note</b><em class="stat" data-txt="Insert shot|Hand-off|Return to wide">Insert shot</em></div>
      <div class="req">
        <div><span class="mt">SHOT 07</span> THE HANDWRITTEN TICKET</div>
        <div class="in"><span class="k">Action:</span> <span class="val">Mira writes “Your turn.”</span></div>
        <div class="in"><span class="k">Sound:</span> <span class="val">Pencil. Projector. A held breath.</span></div>
        <div class="in"><span class="k">Next:</span> <span class="val">The child takes the ticket.</span></div>
      </div>
      <div class="gw">Keep the gesture in <b>one direction</b>. The story moves from Mira's hand to the audience.</div>
      <div class="cks">
        <div class="ck" style="--i:0"><i></i><span><b>Insert:</b> read the two words.</span></div>
        <div class="ck" style="--i:1"><i></i><span><b>Hand-off:</b> follow the paper.</span></div>
        <div class="ck" style="--i:2"><i></i><span><b>Wide:</b> see the room respond.</span></div>
      </div>
    </div>
  </div>
</section>
<!-- 5 · The idea -->
<section class="sl center" data-ch="One small detail">
  <div class="eb r"><i></i>Behind the Frame</div>
  <h1 class="wr">A whole story.<br><span class="g">One small detail.</span></h1>
  <p class="lead r">Start with the world. Move closer with a reason. Return with a feeling.</p>
  <p class="foot r">On closing night, one ticket keeps the cinema’s story moving.</p>
</section>
</main>

<script>
var AREAS=[["The final screening",9],["The town at dusk",4],["Opening the doors",5],["The first audience",6],["A missing reel",3],["The invitation",4],["The room answers",6],["Last light",3]];
var DOMS=[["Arrival",["The empty room","Check the projector","Find the blank reel"]],["Pause",["Look toward the seats","The unspoken worry","Turn over the ticket"]],["Invitation",["Find a pencil","Write the first word","Pass the ticket"]]];
var FIELDS=["paper edge","fold","pencil pressure","graphite","Your turn.","thumbprint","margin","ticket date"];

(function(){
'use strict';
var S=[].slice.call(document.querySelectorAll('.sl')),cur=0,step=0,sceneT=0,POWS=1;

/* ---------- word split ---------- */
S.forEach(function(s){s.querySelectorAll('.wr').forEach(function(el){
  var i=0,out=document.createDocumentFragment();
  [].slice.call(el.childNodes).forEach(function(n){
    if(n.nodeType===3){n.textContent.split(/(\s+)/).forEach(function(t){
      if(!t)return;if(/^\s+$/.test(t)){out.appendChild(document.createTextNode(' '));return}
      var w=document.createElement('span');w.className='w';w.style.setProperty('--i',i++);w.textContent=t;out.appendChild(w)})}
    else if(n.nodeType===1&&n.tagName==='BR'){out.appendChild(document.createElement('br'))}
    else if(n.nodeType===1){var words=n.textContent.split(/\s+/).filter(Boolean);
      words.forEach(function(t,k){var w=document.createElement('span');w.className='w '+n.className;w.style.setProperty('--i',i++);w.textContent=t;out.appendChild(w);if(k<words.length-1)out.appendChild(document.createTextNode(' '))})}});
  el.innerHTML='';el.appendChild(out)})});

function stepsOf(s){if(s.classList.contains('hero-sl'))return 0;var m=+(s.dataset.steps||0);
  s.querySelectorAll('[data-s]').forEach(function(e){m=Math.max(m,+e.dataset.s)});
  s.querySelectorAll('[data-at]').forEach(function(e){m=Math.max(m,+e.dataset.at)});
  if(s.querySelector('[data-stc]'))m=Math.max(m,2);return m}
function countUp(el){if(el._done)return;el._done=1;var to=+el.dataset.to,t0=performance.now();
  (function f(now){var k=Math.min(1,(now-t0)/1500),e=1-Math.pow(2,-10*k);el.textContent=Math.round(to*(k>=1?1:e)).toLocaleString('en-US');if(k<1)requestAnimationFrame(f)})(t0)}


/* ---------- word variations ---------- */
setInterval(function(){document.querySelectorAll('.sl.on .flip').forEach(function(f){f.classList.toggle('b')})},2600);

function apply(){var s=S[cur];if(s.classList.contains('hero-sl')){scene();chrome();return}
  s.querySelectorAll('.r,.wr').forEach(function(e){e.classList.toggle('v',step>=(+e.dataset.s||0))});
  s.querySelectorAll('[data-at]').forEach(function(e){var a=+e.dataset.at;e.classList.toggle('cur',step===a);e.classList.toggle('past',step>a)});
  s.querySelectorAll('[data-stc]').forEach(function(e){for(var k=1;k<=5;k++)e.classList.toggle('s'+k,step>=k)});
  s.querySelectorAll('[data-w]').forEach(function(e){var w=e.dataset.w.split(',');e.style.width=w[Math.min(step,w.length-1)]+'%'});
  s.querySelectorAll('[data-txt]').forEach(function(e){var t=e.dataset.txt.split('|');e.textContent=t[Math.min(step,t.length-1)]});
  setTimeout(function(){s.querySelectorAll('.cnt').forEach(function(el){var h=el.closest('[data-s]');if(step>=(h?+h.dataset.s:0))countUp(el)})},500);
  s.querySelectorAll('[data-zoom-level]').forEach(function(b){b.setAttribute('aria-pressed',String(+b.dataset.zoomLevel===step))});scene();chrome()}

function go(n,st){n=Math.max(0,Math.min(S.length-1,n));
  if(n===cur){step=st;apply();return}
  var d=n>cur?1:-1;document.documentElement.style.setProperty('--dir',d);
  var old=S[cur],nw=S[n];
  old.classList.remove('on');old.classList.add('out');setTimeout(function(){old.classList.remove('out')},950);
  nw.querySelectorAll('.v').forEach(function(e){e.classList.remove('v')});
  nw.querySelectorAll('.cnt').forEach(function(e){e._done=0;e.textContent='0'});
  nw.querySelectorAll('.flip').forEach(function(f){f.classList.remove('b')});
  void nw.offsetHeight;nw.classList.add('on');
  var was=cur;cur=n;step=st;sceneT=performance.now();
  warp(d);if(n===POWS)powEnter(was);
  requestAnimationFrame(function(){requestAnimationFrame(apply)});
  try{history.replaceState(null,'','#'+(cur+1))}catch(e){}}
function next(){if(step<stepsOf(S[cur])){step++;apply()}else if(cur<S.length-1)go(cur+1,0)}
function prev(){if(step>0){step--;apply()}else if(cur>0)go(cur-1,stepsOf(S[cur-1]))}
function chrome(){var s=S[cur];document.getElementById('chap').textContent=s.dataset.ch||'';
  document.getElementById('num').textContent=String(cur+1).padStart(2,'0')+' / '+S.length;
  var tot=0,done=0;S.forEach(function(x,i){var k=stepsOf(x)+1;tot+=k;if(i<cur)done+=k});done+=step+1;
  document.getElementById('prog').style.width=(done/tot*100)+'%';
  document.getElementById('hint').style.opacity=(cur===0&&step===0)?1:0}

addEventListener('keydown',function(e){var k=e.key;
  if((k==='Enter'||k===' ')&&e.target.closest&&e.target.closest('[data-zoom-level]'))return;
  if(k==='ArrowRight'||k==='ArrowDown'||k===' '||k==='PageDown'||k==='Enter'){e.preventDefault();next()}
  else if(k==='ArrowLeft'||k==='ArrowUp'||k==='PageUp'||k==='Backspace'){e.preventDefault();prev()}
  else if(k==='Home')go(0,0);else if(k==='End')go(S.length-1,0);
  else if(k==='f'||k==='F'){if(!document.fullscreenElement)document.documentElement.requestFullscreen&&document.documentElement.requestFullscreen();else document.exitFullscreen()}});
addEventListener('click',function(e){var depth=e.target.closest&&e.target.closest('[data-zoom-level]');if(depth){e.preventDefault();go(POWS,+depth.dataset.zoomLevel);return}var h=e.target.closest&&e.target.closest('.hero-v2');if(h){if(e.target.closest('#heroNext')){e.preventDefault();next()}return}if(e.clientX<innerWidth*.2)prev();else next()});
var idleT;addEventListener('mousemove',function(){document.body.classList.remove('idle');clearTimeout(idleT);idleT=setTimeout(function(){document.body.classList.add('idle')},2200)});

/* =================== canvas =================== */
var cv=document.getElementById('bg'),cx=cv.getContext('2d'),tmp=document.createElement('canvas'),tx2=tmp.getContext('2d'),W=0,H=0,DPR=1;
function rs(){DPR=Math.min(2,window.devicePixelRatio||1);W=innerWidth;H=innerHeight;cv.width=tmp.width=W*DPR;cv.height=tmp.height=H*DPR;cx.setTransform(DPR,0,0,DPR,0,0)}
rs();addEventListener('resize',rs);
var seed=7;function R(){seed|=0;seed=seed+0x6D2B79F5|0;var t=Math.imul(seed^seed>>>15,1|seed);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}
function G(){return (R()+R()+R()+R()-2)/2}
var N=1700,LC=[[192,140,255],[255,143,200],[127,156,255],[90,216,255],[61,220,151]],MONO=[196,206,255],RED=[255,90,95],GRN=[61,220,151];
var px=new Float32Array(N),py=new Float32Array(N),al=new Float32Array(N),cr=new Float32Array(N),cg=new Float32Array(N),cb=new Float32Array(N),
    rn=new Float32Array(N),lay=new Uint8Array(N),gx=new Float32Array(N),gy=new Float32Array(N),sx=new Float32Array(N),sy=new Float32Array(N),gd=new Float32Array(N);
var SC=[[-1.25,-.5],[-.42,-.72],[.48,-.62],[1.28,-.42],[-.86,.52],[.12,.6],[1.0,.58]];
for(var i=0;i<N;i++){var u=R();lay[i]=u<.07?0:u<.15?1:u<.3?2:u<.55?3:4;rn[i]=R();var r,a;
  if(i<N*.13){r=Math.abs(G())*.2;a=R()*6.283}else{var arm=i%3;r=.1+Math.pow(R(),.78)*.98;a=arm*2.094+r*3.3+G()*.32*(1.15-r*.5)}
  gx[i]=Math.cos(a)*r;gy[i]=Math.sin(a)*r;gd[i]=r;var c=SC[i%SC.length];sx[i]=c[0]+G()*.13;sy[i]=c[1]+G()*.1;
  px[i]=G()*.02;py[i]=G()*.02;cr[i]=MONO[0];cg[i]=MONO[1];cb[i]=MONO[2]}
var glo=new Float32Array(N),gla=new Float32Array(N),ggr=new Uint8Array(N);
for(i=0;i<N;i++){if(i<N*.58){ggr[i]=1;if(i%2===0){glo[i]=((i/2)%12)*Math.PI/6;gla[i]=-1.5708+R()*3.1416}else{gla[i]=((((i-1)/2)%7)-3)*Math.PI/8;glo[i]=R()*6.2832}}else{gla[i]=Math.asin(2*R()-1);glo[i]=R()*6.2832}}
var LK=[];for(i=N*.13|0;i<N;i++){var best=-1,bd=1e9;for(var k=0;k<22;k++){var j=(R()*N)|0;if(j===i)continue;var dx=gx[i]-gx[j],dy=gy[i]-gy[j],dd=dx*dx+dy*dy;if(dd<bd){bd=dd;best=j}}if(best>=0&&bd<.012)LK.push(i,best)}
var ALARM=[];for(i=0;ALARM.length<7&&i<N;i++){if(gd[i]>.35&&gd[i]<.85&&rn[i]>.92)ALARM.push(i)}
var AGT=[[127,156,255],[90,216,255],[255,179,64],[255,143,200],[61,220,151],[192,140,255]];
var AGL=AGT.map(function(){var a=[];for(var n=0;a.length<9&&n<N;n++){var q=(R()*N)|0;if(gd[q]>.55)a.push(q)}return a});

var P={a:0,cx:.5,cy:.5,sc:1,tilt:.62,links:0,red:0,calm:0,spin:1,agents:0,hexl:0,pulse:0,pow:0,hole:0},T=Object.assign({},P),F='dot',GS=0;
function cfg(si,st){var c={f:'galaxy',a:.3,cx:.5,cy:.5,sc:1,tilt:.62,links:0,red:0,calm:0,spin:1,agents:0,hexl:0,pulse:0,grow:0,pow:0,hole:0};switch(si){case 0:c.a=.65;c.links=.3;c.sc=1.55;c.hole=1;break;case 1:c.f='pow';c.a=0;c.pow=1;break;case 2:c.a=.16;c.links=.15;c.hole=.8;break;case 3:c.a=.22;c.sc=1.1;c.calm=1;break;case 4:c.a=.6;c.links=.4;c.sc=1.8;c.hole=1;break;}return c}
function scene(){var c=cfg(cur,step);F=c.f;GS=c.grow;delete c.f;delete c.grow;Object.assign(T,c);if(cur===POWS)powStep(step)}
/* zoom-through on every slide change: the map rushes toward (or away from) you */
function warp(d){if(F==='pow')return;P.sc*=d>0?.78:1.25;WARP=performance.now()}
var WARP=0;

/* =================== powers-of-ten world =================== */
var AC=[[192,140,255],[127,156,255],[90,216,255],[255,143,200],[255,179,64],[61,220,151]];
var PA=[],PC=[],PD=[],PAPI=[],PALK=[],HUB=[],FLD=[],LVL=[],FOC={};
(function build(){
  /* Film · eight sequences */
  var A=AREAS.map(function(a,i){var f=a[0]==="The final screening";return{n:a[0],c:a[1],r:f?.12:.035+.07*Math.sqrt(a[1]/9),f:f,x:0,y:0,col:AC[i%AC.length]}});
  A.forEach(function(a,i){if(i===0){PA.push(a);return}
    for(var t=1;t<6000;t++){var ang=t*.29,rad=.0016*t,x=Math.cos(ang)*rad,y=Math.sin(ang)*rad*.78;
      if(PA.every(function(p){return Math.hypot(p.x-x,p.y-y)>p.r+a.r+.014})){a.x=x;a.y=y;break}}
    PA.push(a)});
  PA.forEach(function(a){a.dots=[];var n=Math.min(70,a.f?0:a.c+6);for(var k=0;k<n;k++){var rr=a.r*.82*Math.sqrt(R()),aa=R()*6.283;a.dots.push([a.x+Math.cos(aa)*rr,a.y+Math.sin(aa)*rr])}});
  var minx=1e9,maxx=-1e9,miny=1e9,maxy=-1e9;PA.forEach(function(a){minx=Math.min(minx,a.x-a.r);maxx=Math.max(maxx,a.x+a.r);miny=Math.min(miny,a.y-a.r);maxy=Math.max(maxy,a.y+a.r)});
  var c0=[(minx+maxx)/2,(miny+maxy)/2],r0=Math.max(maxx-minx,(maxy-miny)*1.25)/2;
  var fa=PA[0];
  /* Sequence · nine scene beats */
  var tot=DOMS.reduce(function(s,d){return s+d[1].length},0),pts=[];
  for(var k=0;k<tot;k++){var rr2=.098*Math.sqrt((k+.5)/tot),th2=k*2.39996;pts.push([rr2,((th2%6.2832)+6.2832)%6.2832])}
  pts.sort(function(a,b){return a[1]-b[1]});
  var idx=0;DOMS.forEach(function(d,di){var col=AC[di%AC.length],sa=0,ca=0,n=d[1].length;
    d[1].forEach(function(name){var p=pts[idx++];var cap={n:name,x:fa.x+Math.cos(p[1])*p[0],y:fa.y+Math.sin(p[1])*p[0],r:.0072,col:col,d:d[0]};PC.push(cap);sa+=Math.sin(p[1]);ca+=Math.cos(p[1])});
    PD.push({n:d[0],a:Math.atan2(sa,ca),col:col,k:n})});
  var fc=PC.filter(function(c){return c.n==="Turn over the ticket"})[0];fc.f=1;
  /* Scene · eight shots */
  var r2=.0062;for(k=0;k<8;k++){var q=r2*.95*Math.sqrt((k+.5)/8),t3=k*2.39996;PAPI.push([fc.x+Math.cos(t3)*q,fc.y+Math.sin(t3)*q])}
  for(k=0;k<8;k++){var b1=-1,b2=-1,d1=1e9,d2=1e9;for(var m=0;m<8;m++){if(m===k)continue;var dd2=Math.hypot(PAPI[k][0]-PAPI[m][0],PAPI[k][1]-PAPI[m][1]);if(dd2<d1){d2=d1;b2=b1;d1=dd2;b1=m}else if(dd2<d2){d2=dd2;b2=m}}PALK.push(k,b1);if(k%2)PALK.push(k,b2)}
  var fi=3,c3=PAPI[fi];
  /* Shot · the gesture and its craft */
  var u=.00042;
  HUB=[{n:"Mira",t:"Actor's hand",x:-1.05,y:-.6,col:[255,143,200]},{n:"The pencil",t:"Prop",x:-1.05,y:0,col:[255,143,200]},{n:"The ticket",t:"Paper",x:-1.05,y:.6,col:[255,143,200]},{n:"Evening light",t:"Lighting",x:-.5,y:-.25,col:[255,179,64]},{n:"Projector hum",t:"Sound",x:-.5,y:.25,col:[255,179,64]},{n:"The pencil moves",t:"Insert shot",x:0,y:0,col:[255,255,255],c:1},{n:"A held breath",t:"Performance",x:.8,y:-.4,col:[127,156,255]},{n:"Your turn.",t:"Handwritten message",x:.95,y:.28,col:[61,220,151]}];
  HUB.forEach(function(h){h.wx=c3[0]+h.x*u;h.wy=c3[1]+h.y*u});
  HUB.E=[[0,5],[1,5],[2,5],[3,5],[4,5],[5,6],[5,7]];
  /* Detail · eight marks on one ticket */
  var r4=u*.075;FLD=FIELDS.map(function(n,k){var a4=.12+k/FIELDS.length*6.2832;return{n:n,x:c3[0]+Math.cos(a4)*r4,y:c3[1]+Math.sin(a4)*r4,a:a4,f:n==="Your turn."}});
  var ff=FLD.filter(function(f){return f.f})[0];
  LVL=[{x:c0[0],y:c0[1],r:r0},{x:fa.x+.006,y:fa.y,r:.118},{x:fc.x,y:fc.y,r:.0068},{x:c3[0]+u*.2,y:c3[1],r:u*1.28},{x:c3[0]+r4*.22,y:c3[1],r:r4*1.72}];
  FOC={fa:fa,fc:fc,c3:c3,fi:fi,ff:ff,u:u,r4:r4};
})();
var CAM={x:0,y:0,z:1},PAN=null;
function anchor(){return W<760?[W*.5,H*.43]:[W*.66,H*.53]}
function zOf(l){return (W<760?Math.min(W*.86,H*.46)*.45:Math.min(W*.74,H*.86)*(l===0?.45:.48))/LVL[l].r}
function target(l){return{x:LVL[l].x,y:LVL[l].y,z:zOf(l)}}
function powEnter(from){var t=target(0);CAM={x:t.x,y:t.y,z:t.z*(from<POWS?.55:1)};PAN={a:Object.assign({},CAM),b:t,t0:performance.now(),d:1400}}
function powStep(l){var b=target(Math.min(4,l));PAN={a:Object.assign({},CAM),b:b,t0:performance.now(),d:Math.abs(Math.log(b.z/CAM.z))>.2?3400:1000}}
function camTick(now){if(!PAN)return 0;var k=Math.min(1,(now-PAN.t0)/PAN.d),e=k<.5?4*k*k*k:1-Math.pow(-2*k+2,3)/2,a=PAN.a,b=PAN.b;
  var z=Math.exp(Math.log(a.z)+(Math.log(b.z)-Math.log(a.z))*e),s=Math.abs(a.z-b.z)<1e-9?e:(1/a.z-1/z)/(1/a.z-1/b.z);
  var pz=CAM.z;CAM={x:a.x+(b.x-a.x)*s,y:a.y+(b.y-a.y)*s,z:z};if(k>=1)PAN=null;return Math.log(z/pz)}
function lvNow(){var lz=Math.log(CAM.z),L=LVL.map(function(_,i){return Math.log(zOf(i))});if(lz<=L[0])return 0;for(var i=0;i<4;i++){if(lz<=L[i+1])return i+(lz-L[i])/(L[i+1]-L[i])}return 4}
function vis(k,lv){return k<=lv?Math.max(0,1-(lv-k)*.95):Math.max(0,Math.min(1,1.25-(k-lv)*.75))}
function lab(k,lv){return Math.max(0,1-Math.abs(lv-k)*2.4)}
function SX(x){return anchor()[0]+(x-CAM.x)*CAM.z}function SY(y){return anchor()[1]+(y-CAM.y)*CAM.z}
function rgba(c,a){return'rgba('+c[0]+','+c[1]+','+c[2]+','+Math.max(0,Math.min(1,a)).toFixed(3)+')'}
function txt(s,x,y,size,col,a,align,weight){if(a<.02)return;cx.globalCompositeOperation='source-over';cx.font=(weight||600)+' '+size+'px -apple-system,BlinkMacSystemFont,"SF Pro Display",Inter,sans-serif';cx.textAlign=align||'center';cx.textBaseline='middle';cx.fillStyle=rgba(col,a);cx.fillText(s,x,y)}
function circ(x,y,r,fill,stroke,lw){cx.beginPath();cx.arc(x,y,Math.max(.5,r),0,6.2832);if(fill){cx.fillStyle=fill;cx.fill()}if(stroke){cx.strokeStyle=stroke;cx.lineWidth=lw||1;cx.stroke()}}
function drawPow(now,ga){if(ga<.01)return;var lv=lvNow(),z=CAM.z,W2=W,H2=H;var depth=document.getElementById('zoomDepth'),scale=document.getElementById('zoomScale');if(depth)depth.textContent=['Film','Sequence','Scene','Shot','Detail'][Math.round(lv)];if(scale)scale.textContent=Math.max(1,Math.round(CAM.z/zOf(0))).toLocaleString('en-US')+'×';
  function on(x,y,r){var X=SX(x),Y=SY(y),R2=r*z;return X+R2>-50&&X-R2<W2+50&&Y+R2>-50&&Y-R2<H2+50}
  cx.globalCompositeOperation='lighter';
  /* Film sequences */
  var a0=vis(0,lv)*ga,l0=lab(0,lv)*ga;
  PA.forEach(function(a){if(!on(a.x,a.y,a.r))return;var X=SX(a.x),Y=SY(a.y),RR=a.r*z,av=a.f?Math.max(a0,vis(1,lv)*ga*.5):a0;if(av<.01)return;
    circ(X,Y,RR,rgba(a.col,(a.f?.16:.09)*av),rgba(a.col,(a.f?.9:.5)*av),a.f?1.8:1.1);
    if(a0>.02)a.dots.forEach(function(d){cx.fillStyle=rgba(a.col,.8*a0);var s=1.8;cx.fillRect(SX(d[0])-s/2,SY(d[1])-s/2,s,s)});
    if(a.r>.055&&!a.f){txt(a.n,X,Y-6,12,[255,255,255],l0*.85);txt(W<760?"":a.c+" scene beats",X,Y+10,11,[160,160,180],l0*.8,'center',500)}});
  if(l0>.02){var f0=PA[0];txt("The final screening",SX(f0.x),SY(f0.y)-f0.r*z-26,15,[255,255,255],l0,'center',700);txt("9 scene beats",SX(f0.x),SY(f0.y)-f0.r*z-10,11.5,[192,140,255],l0,'center',600)}
  /* Scene beats */
  var a1=vis(1,lv)*ga,l1=lab(1,lv)*ga;
  if(a1>.01){PC.forEach(function(c){if(!on(c.x,c.y,c.r))return;var X=SX(c.x),Y=SY(c.y),RR=c.r*z;
      circ(X,Y,RR,rgba(c.col,(c.f?.32:.16)*a1),rgba(c.f?[255,255,255]:c.col,(c.f?.95:.45)*a1),c.f?1.6:1)});
    var fa=FOC.fa;PD.forEach(function(d){var rr=.112*z;txt(d.n,SX(fa.x)+Math.cos(d.a)*rr,SY(fa.y)+Math.sin(d.a)*rr,11.5,d.col,l1*.95,'center',600)});
    var fc=FOC.fc;txt("Turn over the ticket",SX(fc.x),SY(fc.y)-fc.r*z-12,13,[255,255,255],l1)}
  /* Shots */
  var a2=vis(2,lv)*ga,l2=lab(2,lv)*ga;
  if(a2>.01){cx.strokeStyle=rgba([127,156,255],.28*a2);cx.lineWidth=.7;cx.beginPath();
    for(var q=0;q<PALK.length;q+=2){var A1=PAPI[PALK[q]],B1=PAPI[PALK[q+1]];cx.moveTo(SX(A1[0]),SY(A1[1]));cx.lineTo(SX(B1[0]),SY(B1[1]))}cx.stroke();
    PAPI.forEach(function(p,k){var f=k===FOC.fi,rr=Math.max(f?2.6:1.4,.00011*z*(f?1.6:1));circ(SX(p[0]),SY(p[1]),rr,rgba(f?[90,216,255]:[170,190,255],(f?1:.8)*a2))});
    var fc2=FOC.fc;txt("Turn over the ticket",SX(fc2.x),SY(fc2.y)-.0066*z-30,15,[255,255,255],l2);txt("8 shots in this scene",SX(fc2.x),SY(fc2.y)-.0066*z-12,11,[127,156,255],l2,'center',600);
    var c3=FOC.c3;txt("The pencil moves",SX(c3[0]),SY(c3[1])-18,12,[90,216,255],l2)}
  /* The shot and its craft */
  var a3=vis(3,lv)*ga,l3=lab(3,lv)*ga;
  if(a3>.01){HUB.E.forEach(function(e,n){var A2=HUB[e[0]],B2=HUB[e[1]],x1=SX(A2.wx),y1=SY(A2.wy),x2=SX(B2.wx),y2=SY(B2.wy),mx=(x1+x2)/2;
      cx.strokeStyle=rgba(B2.c?A2.col:B2.col,.35*a3);cx.lineWidth=1.2;cx.beginPath();cx.moveTo(x1,y1);cx.bezierCurveTo(mx,y1,mx,y2,x2,y2);cx.stroke();
      var t=((now/1000)*.45+n*.13)%1,it=1-t,bx=it*it*it*x1+3*it*it*t*mx+3*it*t*t*mx+t*t*t*x2,by=it*it*it*y1+3*it*it*t*y1+3*it*t*t*y2+t*t*t*y2;glow(bx,by,6,'160,230,255',.8*a3)});
    HUB.forEach(function(h){var X=SX(h.wx),Y=SY(h.wy),rr=h.c?Math.max(9,FOC.u*.1*z):Math.max(5,FOC.u*.045*z);
      glow(X,Y,rr*3,h.col.join(','),.35*a3);circ(X,Y,rr,rgba(h.col,(h.c?.25:.9)*a3),h.c?rgba([255,255,255],.9*a3):null,1.4);
      if(!h.c){txt(h.n,X,Y+rr+14,12.5,[255,255,255],l3);txt(h.t,X,Y+rr+29,10.5,h.col,l3*.9,'center',600)}
      else{txt(h.n,X,Y-rr-26,14,[255,255,255],l3);txt("Insert shot · pencil on paper",X,Y-rr-10,10.5,[90,216,255],l3,'center',600)}})}
  /* Ticket details */
  var a4=vis(4,lv)*ga,l4=lab(4,lv)*ga;
  if(a4>.01){var c4=FOC.c3;circ(SX(c4[0]),SY(c4[1]),FOC.r4*z,null,rgba([90,216,255],.18*a4),1);
    FLD.forEach(function(f){var X=SX(f.x),Y=SY(f.y),rr=f.f?7:3.2;if(f.f){var ph=(now/1200)%1;circ(X,Y,rr+ph*22,null,rgba([61,220,151],(1-ph)*.8*a4),1.4);glow(X,Y,26,'61,220,151',.7*a4)}
      circ(X,Y,rr,rgba(f.f?[61,220,151]:[190,205,255],(f.f?1:.85)*a4));
      var cs=Math.cos(f.a),sn=Math.sin(f.a),lx=X+cs*(rr+12),ly=Y+sn*(rr+12);txt(f.n,lx,ly,f.f?14:11.5,f.f?[255,255,255]:[175,180,200],l4*(f.f?1:.85),cs>.25?'left':cs<-.25?'right':'center',f.f?700:500)});
    var ff=FOC.ff;txt("the invitation",SX(ff.x)+Math.cos(ff.a)*20+(Math.cos(ff.a)>0?0:-0),SY(ff.y)+Math.sin(ff.a)*20+18,10.5,[61,220,151],l4,Math.cos(ff.a)>.25?'left':Math.cos(ff.a)<-.25?'right':'center',700);
    txt("8 details on one ticket",SX(c4[0]),SY(c4[1]),12,[150,160,190],l4,'center',600)}
}

/* =================== frame =================== */
var th=0,last=performance.now(),PU=[];
function frame(now){var dt=Math.max(0,Math.min(.05,(now-last)/1000));last=Math.max(last,now);
  for(var k in T){var rate=(k==='cx'||k==='cy'||k==='sc')?1.7:k==='pow'?(T.pow<P.pow?5:2.2):2.4;P[k]+=(T[k]-P[k])*(1-Math.exp(-dt*rate))}
  th+=dt*.035*P.spin;var dz=0;if(F==='pow')dz=camTick(now);
  var co=Math.cos(th),si=Math.sin(th),RR=Math.min(W,H)*.45*P.sc,X0=W*P.cx,Y0=H*P.cy,tilt=P.tilt;
  cx.setTransform(DPR,0,0,DPR,0,0);cx.globalCompositeOperation='source-over';cx.globalAlpha=1;cx.fillStyle='#04050a';cx.fillRect(0,0,W,H);
  /* warp trail while zooming */
  var wk=Math.max(Math.abs(dz)*14,Math.max(0,1-(now-WARP)/700)*.9);
  if(wk>.04){var an=F==='pow'?anchor():[X0,Y0],s=F==='pow'?Math.exp(dz*2.2):1+.04*wk;cx.globalAlpha=Math.min(.6,wk*.7);
    cx.drawImage(tmp,0,0,tmp.width,tmp.height,an[0]-an[0]*s,an[1]-an[1]*s,W*s,H*s);cx.globalAlpha=1}
  var ag=cx.createRadialGradient(X0,Y0,0,X0,Y0,RR*1.5);ag.addColorStop(0,'rgba(100,120,255,'+(.09*Math.max(P.a,P.pow*.6))+')');ag.addColorStop(.5,'rgba(150,100,255,'+(.035*P.a)+')');ag.addColorStop(1,'rgba(0,0,0,0)');
  cx.fillStyle=ag;cx.fillRect(0,0,W,H);cx.globalCompositeOperation='lighter';
  if(P.a>.005)for(var i=0;i<N;i++){var x,y,a2,c=MONO;
    if(F==='dot'){x=i?G()*.004:0;y=i?G()*.004:0;a2=i===0?1:0}
    else if(F==='scatter'){x=sx[i]+Math.sin(now*.0003+i)*.01;y=sy[i]+Math.cos(now*.00027+i)*.01;a2=.3+.5*rn[i]}
    else if(F==='globe'){var lo=glo[i]+th*5,cl=Math.cos(gla[i]),x3=cl*Math.sin(lo),y3=Math.sin(gla[i]),z3=cl*Math.cos(lo),yt=y3*.94-z3*.34,zt=y3*.34+z3*.94;x=x3*.95;y=-yt*.95;
      if(ggr[i]){c=[150,175,255];a2=0}else{c=LC[lay[i]];a2=zt>0?.5+.5*zt:.05}}
    else{x=gx[i]*co-gy[i]*si;y=(gx[i]*si+gy[i]*co)*tilt;a2=.32+.68*rn[i];c=LC[lay[i]];if(F==='grow'&&GS===0){c=MONO;a2=rn[i]<.45?.75:.04}}
    if(P.red>.01&&ALARM.indexOf(i)>=0){c=P.calm>.5?GRN:RED;a2=1}
    var k2=1-Math.exp(-dt*(1.1+2.6*rn[i]));px[i]+=(x-px[i])*k2;py[i]+=(y-py[i])*k2;al[i]+=(a2-al[i])*k2;cr[i]+=(c[0]-cr[i])*k2;cg[i]+=(c[1]-cg[i])*k2;cb[i]+=(c[2]-cb[i])*k2;
    var A=al[i]*P.a;if(A<.01)continue;var X=X0+px[i]*RR,Y=Y0+py[i]*RR,sz=.7+rn[i]*1.4;if(P.hole>.01){var hx=(X-W*.5)/(W*.4),hy=(Y-H*.53)/(H*.27),hd=hx*hx+hy*hy;A*=1-P.hole*.9*Math.exp(-hd*hd*1.6);if(A<.01)continue}
    cx.fillStyle='rgba('+(cr[i]|0)+','+(cg[i]|0)+','+(cb[i]|0)+','+A.toFixed(3)+')';cx.fillRect(X-sz/2,Y-sz/2,sz,sz)}
  if(P.links>.01&&P.a>.01){cx.strokeStyle='rgba(150,170,255,'+(P.links*.11*P.a).toFixed(3)+')';cx.lineWidth=.6;cx.beginPath();
    for(var q=0;q<LK.length;q+=2){var a1=LK[q],b1=LK[q+1];if(al[a1]<.25||al[b1]<.25)continue;var x1=X0+px[a1]*RR,y1=Y0+py[a1]*RR,x2=X0+px[b1]*RR,y2=Y0+py[b1]*RR;if(Math.abs(x1-x2)+Math.abs(y1-y2)>RR*.2)continue;if(P.hole>.3){var lx=(x1-W*.5)/(W*.4),ly=(y1-H*.53)/(H*.27);if(lx*lx+ly*ly<1.1)continue}cx.moveTo(x1,y1);cx.lineTo(x2,y2)}cx.stroke()}
  if(P.pulse>.05&&P.a>.05){if(PU.length<46&&R()<.5)PU.push({l:((R()*LK.length/2)|0)*2,t:0,s:.6+R()*.9});
    for(var p=PU.length-1;p>=0;p--){var u=PU[p];u.t+=dt*u.s;if(u.t>=1){PU.splice(p,1);continue}var a3=LK[u.l],b3=LK[u.l+1],xx=X0+(px[a3]+(px[b3]-px[a3])*u.t)*RR,yy=Y0+(py[a3]+(py[b3]-py[a3])*u.t)*RR;
      if(P.hole>.3){var qx=(xx-W*.5)/(W*.4),qy=(yy-H*.53)/(H*.27);if(qx*qx+qy*qy<1.1)continue}cx.fillStyle='rgba(140,230,255,'+(P.pulse*P.a*.9*Math.sin(u.t*Math.PI)).toFixed(3)+')';cx.beginPath();cx.arc(xx,yy,1.6,0,6.283);cx.fill()}}
  if(P.red>.01&&P.a>.05){ALARM.forEach(function(idx,n){var ph=((now/1000)*.55+n*.37)%1,X=X0+px[idx]*RR,Y=Y0+py[idx]*RR,col=P.calm>.5?'61,220,151':'255,90,95';
    cx.strokeStyle='rgba('+col+','+((1-ph)*.7*P.red).toFixed(3)+')';cx.lineWidth=1.2;cx.beginPath();cx.arc(X,Y,4+ph*38,0,6.283);cx.stroke();glow(X,Y,10,col,.8*P.red)})}
  if(F==='dot'){var pr=1+Math.sin(now/600)*.15;glow(X0,Y0,26*pr,'200,210,255',.9*P.a);cx.fillStyle='#fff';cx.beginPath();cx.arc(X0,Y0,2.4,0,6.283);cx.fill()}
  if(P.agents>.02){var pts=[];for(var g=0;g<6;g++){var ang=th*1.6+g*1.0472,ax=X0+Math.cos(ang)*RR*1.08,ay=Y0+Math.sin(ang)*RR*1.08*tilt;pts.push([ax,ay]);
      var col=AGT[g].join(',');cx.strokeStyle='rgba('+col+','+(.18*P.agents).toFixed(3)+')';cx.lineWidth=.7;cx.beginPath();AGL[g].forEach(function(q){cx.moveTo(ax,ay);cx.lineTo(X0+px[q]*RR,Y0+py[q]*RR)});cx.stroke();
      glow(ax,ay,22,col,.9*P.agents);cx.fillStyle='rgba(255,255,255,'+P.agents+')';cx.beginPath();cx.arc(ax,ay,3.2,0,6.283);cx.fill()}
    if(P.hexl>.02){cx.strokeStyle='rgba(180,200,255,'+(.45*P.hexl).toFixed(3)+')';cx.lineWidth=1.1;cx.beginPath();
      for(g=0;g<6;g++){var A1=pts[g],B1=pts[(g+1)%6],C1=pts[(g+2)%6];cx.moveTo(A1[0],A1[1]);cx.lineTo(B1[0],B1[1]);cx.moveTo(A1[0],A1[1]);cx.lineTo(C1[0],C1[1])}cx.stroke();
      for(g=0;g<6;g++){var f2=((now/1000)*.4+g/6)%1,A2=pts[g],B2=pts[(g+2)%6];glow(A2[0]+(B2[0]-A2[0])*f2,A2[1]+(B2[1]-A2[1])*f2,8,'160,230,255',.9*P.hexl)}}}
  if(F==='globe'&&P.a>.05){drawGlobe(now,X0,Y0,RR);cx.globalCompositeOperation='lighter';var gr2=cx.createRadialGradient(X0,Y0,RR*.8,X0,Y0,RR*1.25);gr2.addColorStop(0,'rgba(90,140,255,0)');gr2.addColorStop(.25,'rgba(110,150,255,'+(.16*P.a).toFixed(3)+')');gr2.addColorStop(1,'rgba(90,140,255,0)');cx.fillStyle=gr2;cx.fillRect(X0-RR*1.3,Y0-RR*1.3,RR*2.6,RR*2.6);
    cx.strokeStyle='rgba(170,195,255,'+(.35*P.a).toFixed(3)+')';cx.lineWidth=1.2;cx.beginPath();cx.arc(X0,Y0,RR*.955,0,6.2832);cx.stroke()}
  drawPow(now,P.pow);
  cx.globalCompositeOperation='source-over';
  tx2.setTransform(1,0,0,1,0,0);tx2.clearRect(0,0,tmp.width,tmp.height);tx2.drawImage(cv,0,0)}
function loop(now){frame(now);requestAnimationFrame(loop)}
var GR=[];(function(){var pl=[];for(var q=0;q<N;q++)if(!ggr[q])pl.push(q);for(var k=0;k<16;k++)GR.push([pl[(R()*pl.length)|0],pl[(R()*pl.length)|0],R()])})();
function gp(lon,lat,lift){var lo=lon+th*5,cl=Math.cos(lat),x3=cl*Math.sin(lo),y3=Math.sin(lat),z3=cl*Math.cos(lo),yt=y3*.94-z3*.34,zt=y3*.34+z3*.94;return[x3*.95*lift,-yt*.95*lift,zt]}
function v3(lon,lat){var cl=Math.cos(lat);return[cl*Math.sin(lon),Math.sin(lat),cl*Math.cos(lon)]}
function drawGlobe(now,X0,Y0,RR){var A=P.a;cx.globalCompositeOperation='lighter';cx.lineWidth=1;
  function line(pts){for(var pass=0;pass<2;pass++){cx.strokeStyle=pass?'rgba(150,180,255,'+(.32*A).toFixed(3)+')':'rgba(150,180,255,'+(.07*A).toFixed(3)+')';cx.beginPath();var pen=0;
    for(var k=0;k<pts.length;k++){var q=pts[k],front=q[2]>0;if((pass===1)===front){var X=X0+q[0]*RR,Y=Y0+q[1]*RR;if(pen)cx.lineTo(X,Y);else cx.moveTo(X,Y);pen=1}else pen=0}cx.stroke()}}
  for(var m=0;m<12;m++){var pts=[];for(var k=0;k<=40;k++)pts.push(gp(m*Math.PI/6,-1.5708+k/40*3.1416,1));line(pts)}
  for(var pr=-3;pr<=3;pr++){var pts2=[];for(k=0;k<=72;k++)pts2.push(gp(k/72*6.2832,pr*Math.PI/8,1));line(pts2)}
  GR.forEach(function(g,n){var a=v3(glo[g[0]],gla[g[0]]),b=v3(glo[g[1]],gla[g[1]]),dot=a[0]*b[0]+a[1]*b[1]+a[2]*b[2],om=Math.acos(Math.max(-1,Math.min(1,dot)));if(om<.3||om>2.4)return;
    var pts=[],so=Math.sin(om);for(var k=0;k<=30;k++){var t=k/30,f1=Math.sin((1-t)*om)/so,f2=Math.sin(t*om)/so,x=a[0]*f1+b[0]*f2,y=a[1]*f1+b[1]*f2,z=a[2]*f1+b[2]*f2,lat=Math.asin(y),lon=Math.atan2(x,z);pts.push(gp(lon,lat,1+.16*Math.sin(Math.PI*t)))}
    var col=LC[n%5];cx.strokeStyle='rgba('+col.join(',')+','+(.55*A).toFixed(3)+')';cx.lineWidth=1.3;cx.beginPath();var pen=0;
    pts.forEach(function(q){if(q[2]>-.05){var X=X0+q[0]*RR,Y=Y0+q[1]*RR;if(pen)cx.lineTo(X,Y);else cx.moveTo(X,Y);pen=1}else pen=0});cx.stroke();
    var tt=((now/1000)*.35+g[2])%1,q=pts[Math.round(tt*30)];if(q[2]>0)glow(X0+q[0]*RR,Y0+q[1]*RR,9,col.join(','),.95*A)})}
function glow(x,y,r,col,a){if(a<.01)return;var g=cx.createRadialGradient(x,y,0,x,y,r);g.addColorStop(0,'rgba('+col+','+a.toFixed(3)+')');g.addColorStop(1,'rgba('+col+',0)');cx.fillStyle=g;cx.fillRect(x-r,y-r,r*2,r*2)}

window.__deck={go:go,steps:function(n){return stepsOf(S[n])},count:S.length,snap:function(l){PAN=null;CAM=target(l);P.pow=1;P.a=0},lv:function(){return lvNow()},ff:function(n){var t=last;for(var k=0;k<n;k++){t+=50;frame(t)}}};
var h=parseInt((location.hash||'').slice(1),10);if(h>1&&h<=S.length)cur=h-1;
S[cur].classList.add('on');sceneT=performance.now();if(cur===POWS)powEnter(POWS);
requestAnimationFrame(function(){requestAnimationFrame(apply)});requestAnimationFrame(loop);
})();
</script>
</body>
</html>
```
