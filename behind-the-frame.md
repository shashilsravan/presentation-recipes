# Behind the Frame

> Reusable prompt for `behind-the-frame.html`. The gallery title and this recipe refer to the same complete presentation.

## Your assignment

Return one complete, runnable HTML presentation based on the exact template below. Reproduce the included demonstration unless I supply replacement content. If I give you a different subject, rewrite every piece of content for that subject while preserving this presentation’s visual theme, frames and animation logic.

## Story and visual direction

Tell the story of making an imagined short film called The Last Lantern. A projectionist finds the final reel has no ending. A handwritten invitation on the back of each ticket lets the audience finish it together. The presentation follows story, performance, camera, light, sound, editing, props and audience response. Studio / Frame is fictional demonstration branding.

Preserve all 12 cinematic frames and every internal substep: the story question and five creative crafts; the production notebook introduction; the reason for the final screening; three creative turning points; the connected creative notebook; the zoom from story thread to a handwritten prop; four rehearsal questions; the six craft cards; the rehearsal-to-screening sequence; the ticket invitation scene with its animated draft; the Frame definition and closing statistics; and the future-story cards.

Visual authority: the exact near-black background, blue/cyan/lilac points, thin lines, original typography and large text compositions. Begin with the story question. Keep the remaining canvas scenes, graph zooms, panels and complete animations. Do not add a separate opening hero slide. The graph records are film material, locations, departments, shots, props and audience voices. Preserve all positions, easing, numerical animation data, scene timings, transitions, controls, hashes, resize handling and word-flip effects. Do not turn the film subject into a movie-poster redesign.

## Adaptation requirements

1. Use the supplied HTML as the starting point. Keep its frame structure, CSS, stage dimensions, coordinates, fonts, palette, diagrams, animation code, transitions, ordering and interaction model. Change text and branding within the existing elements.
2. Rewrite the entire subject consistently: titles, captions, chat messages, diagram labels, graph records, query examples, answers, mock screens, tooltips, accessibility labels, data attributes that display text, generated JavaScript strings, beat descriptions and presenter notes. Never leave examples from the previous subject behind.
3. Match the original text lengths and line breaks closely so every frame keeps its composition. Preserve functional identifiers, selectors, element IDs and controls. If a visible graph type is renamed, rename its matching data keys and comparisons consistently without changing the graph behaviour.
4. Keep the existing neutral logo and image positions, dimensions and geometry. Any replacement assets must be original, fictional or supplied for this use. Do not introduce real employer names, customer records, internal services, proprietary screenshots or work scenarios.
5. Keep all sections and substeps fully implemented. Include every function, dataset, canvas routine and handler. Return the whole file with no omitted code or placeholders.
6. Verify every section, internal step, previous/next action, keyboard shortcut, resize behaviour, relevant theme/writing modes and presenter feature. Check text fit and the browser console after adaptation.
7. The template uses the same font families as the preview. A large embedded Inter font, where present in the preview, is replaced here with an Inter web-font reference so this recipe can be copied into an LLM.

## Complete HTML template

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="description" content="A presentation with fictional demonstration branding and sample scenarios.">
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

/* ---------- slide 1: Lumaio site hero ---------- */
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

</style>
</head>
<body>
<canvas id="bg"></canvas>
<div class="vig"></div>
<div id="brand"><b>Studio</b>Production Notebook</div>
<div id="chap"></div>
<div id="num"></div>
<div id="prog"></div>
<div id="hint" style="display:none"></div>

<main id="deck">

<!-- 1 · The question -->
<section class="sl center" data-ch="The story question">
  <div class="eb r"><i></i>The story question</div>
  <h1 class="wr">“What remains when <span class="g">the last light</span> goes out?”</h1>
  <div class="roles">
    <div class="role card r" data-s="1" style="--d:0s"><b>Writer</b><p>Hears a line of dialogue.</p><small>It sounds like a beginning.</small></div>
    <div class="role card r" data-s="1" style="--d:.12s"><b>Cinematographer</b><p>Finds the evening light.</p><small>It will last seven minutes.</small></div>
    <div class="role card r" data-s="1" style="--d:.24s"><b>Art Director</b><p>Opens a box of old tickets.</p><small>The room starts telling stories.</small></div>
    <div class="role card r" data-s="1" style="--d:.36s"><b>Editor</b><p>Leaves a little silence.</p><small>A glance says more than a speech.</small></div>
    <div class="role card r" data-s="1" style="--d:.48s"><b>Composer</b><p>Finds three quiet notes.</p><small>“Let the room breathe.”</small></div>
  </div>
  <p class="lead r" data-s="2">Five crafts. Five instincts. One story slowly finding its shape.</p>
</section>

<!-- 2 · Title -->
<section class="sl center" data-ch="Meet the notebook">
  <div class="eb r"><i></i>Meet the notebook</div>
  <h1 class="wr" style="--d:.3s">Studio <span class="g">Production Notebook</span></h1>
  <p class="lead r" style="--d:.9s;font-size:clamp(18px,1.7vw,30px);color:#fff">A home for the choices that turn a script into a film.</p>
  <p class="lead r" style="--d:1.3s">The Last Lantern: an imagined short about a projectionist, a missing reel, and a town that writes the ending together.</p>
</section>

<!-- 3 · Why now -->
<section class="sl" data-ch="Why this story">
  <div class="eb r"><i></i>Why this story</div>
  <h2 class="wr">The doors are about to <span class="g">open</span> for the final screening.</h2>
  <p class="lead r" style="--d:.4s">Before we roll the camera, decide what we want the audience to carry home.</p>
  <div class="cmp">
    <div class="cc bad card r" data-s="1"><h4>If we only show the plot</h4><ul>
      <li>The theatre is simply an old building</li><li>The missing reel is merely a problem</li><li>The ending arrives without a feeling</li></ul></div>
    <div class="cc good card r" data-s="2"><h4>If we find the human truth</h4><ul>
      <li>The theatre holds the town’s memories</li><li>The missing reel makes room for other voices</li><li>The ending becomes an act of belonging</li></ul></div>
  </div>
</section>

<!-- 4 · It already happened -->
<section class="sl" data-ch="Three creative turning points">
  <div class="eb r" style="--c:var(--red)"><i></i>Three creative turning points</div>
  <h2 class="sm wr">Three decisions. <span class="gr">A different kind of ending.</span></h2>
  <div class="trio">
    <div class="inc card r" data-s="1"><div class="yr">SCENE A · THE EMPTY ROOM</div><b>The theatre</b><div class="big">9.5 min<small>before sunset</small></div>
      <p class="what">An empty theatre could feel abandoned. A curtain catches the light and makes it feel <span style="color:#fff">quietly alive</span> before anyone enters.</p>
      <div class="ask"><small>The question behind the scene</small>“What could this room remember that its owner has forgotten?”</div></div>
    <div class="inc card r" data-s="2"><div class="yr">SCENE B · THE MISSING REEL</div><b>The invitation</b><div class="big">1 note<small>on each ticket</small></div>
      <p class="what">The projectionist writes one small <span style="color:#fff">“what if”</span> on the back of every ticket. A small gesture gives the audience a part to play.</p>
      <div class="ask"><small>The question behind the scene</small>“What happens when the audience becomes part of the story?”</div></div>
    <div class="inc card r" data-s="3"><div class="yr">SCENE C · THE FIRST LAUGH</div><b>The sound</b><div class="big">~15s<small>of silence</small></div>
      <p class="what">Hold the silence a little longer. Then one laugh from the back row lets everyone exhale.</p>
      <div class="ask"><small>The question behind the scene</small>“Where should the music stop so the room can answer?”</div></div>
  </div>
  <p class="lead r" data-s="4">The script gives us events. The craft gives those events <b style="color:#fff">meaning</b>.</p>
  <div class="src">An original fictional short-film concept · all scenes and examples are imagined</div>
</section>

<!-- 5 · The map -->
<section class="sl" data-ch="The creative notebook">
  <div class="eb r"><i></i>The creative notebook</div>
  <h2 class="wr">A hundred little choices. <span class="g">One shared feeling.</span></h2>
  <div class="layers">
    <div class="ly card r" data-s="1" style="--c:#c08cff;--d:0s"><small>Story</small><b>What it means</b><div class="k cnt" data-to="338">0</div><div class="u">story fragments</div></div>
    <div class="ly card r" data-s="1" style="--c:#ff8fc8;--d:.1s"><small>People</small><b>Who brings it to life</b><div class="k cnt" data-to="68">0</div><div class="u">departments</div></div>
    <div class="ly card r" data-s="1" style="--c:#7f9cff;--d:.2s"><small>Place</small><b>Where we find it</b><div class="k cnt" data-to="23">0</div><div class="u">locations</div></div>
    <div class="ly card r" data-s="1" style="--c:#5ad8ff;--d:.3s"><small>Connections</small><b>What each choice changes</b><div class="k cnt" data-to="100">0</div><div class="u">scenes · 14 shooting days</div></div>
    <div class="ly card r" data-s="1" style="--c:#3ddc97;--d:.4s"><small>Detail</small><b>What the camera notices</b><div class="k cnt" data-to="52935">0</div><div class="u">props</div></div>
  </div>
  <div class="stats r" data-s="2"><span><b>1,842</b>scenes</span><span><b>105,833</b>creative connections</span><span>Collected in the notebook before the first day on set.</span></div>
</section>

<!-- 6 · Powers of ten -->
<section class="sl" data-ch="Look closer" data-steps="4">
  <div class="pow">
    <div class="eb r"><i></i>Look closer</div>
    <h2 class="sm wr">From the whole film <span class="g">to one handwritten word.</span></h2>
    <div class="lvs r" style="--d:.3s">
      <div class="lv" data-at="0" style="--c:#c08cff"><small>Story</small><b>14 story threads</b><p>The whole film, by what it makes us feel. The richest thread, <em>Scout the old theatre · 176</em>, holds 111 small choices.</p></div>
      <div class="lv" data-at="1" style="--c:#ff8fc8"><small>Sequence</small><b>Light the last screening</b><p>One of 111. Shaped together by <em>The Camera Department</em> and <em>The Art Department</em>, before the first rehearsal.</p></div>
      <div class="lv" data-at="2" style="--c:#7f9cff"><small>Location</small><b>riverside-courtyard · 187</b><p>A room with a hundred possible frames: <em>199 scene studies</em> in one location. A floor plan cannot show you the feeling.</p></div>
      <div class="lv" data-at="3" style="--c:#5ad8ff"><small>SCENE</small><b>Open the theatre doors</b><p><em>5 characters</em> enter it. <em>2 doorways</em> frame them. The light touches a <em>ticket desk, a velvet curtain, and a wall of photographs</em>. Evening light. Warm grain. Almost no dialogue.</p></div>
      <div class="lv" data-at="4" style="--c:#3ddc97"><small>Prop</small><b>lastTicketMessage</b><p>A detail among <em>22 small props</em> in the room. A whole story can live on the back of a ticket.</p></div>
    </div>
  </div>
  <div class="rail r" style="--d:.5s">
    <div data-at="0" style="--c:#c08cff">Story<i></i></div>
    <div data-at="1" style="--c:#ff8fc8">Sequence<i></i></div>
    <div data-at="2" style="--c:#7f9cff">Location<i></i></div>
    <div data-at="3" style="--c:#5ad8ff">SCENE<i></i></div>
    <div data-at="4" style="--c:#3ddc97">Prop<i></i></div>
  </div>
</section>

<!-- 7 · Proof -->
<section class="sl" data-ch="What would we choose?">
  <div class="eb r"><i></i>What would we choose?</div>
  <h2 class="sm wr">We put the scene on its feet.</h2>
  <div class="proof">
    <div class="pr card r" data-s="1" style="--d:0s"><div class="tag">THE LIGHT</div><div class="qq">“Does every doorway catch the sunset?”</div><div class="ans"><b>0</b><span>of 958 frame studies</span></div><div class="pill" style="--c:var(--grn)">Ready</div></div>
    <div class="pr card r" data-s="1" style="--d:.14s"><div class="tag">THE LIGHT</div><div class="qq">“Which frames need a little less movement?”</div><div class="ans"><b>682</b><span>of 910, reviewed one by one</span></div><div class="pill" style="--c:var(--amb)">Rehearse</div></div>
    <div class="pr card r" data-s="1" style="--d:.28s"><div class="tag">THE PERFORMANCE</div><div class="qq">“Which glances carry the turning point?”</div><div class="ans"><b>2</b><span>quiet moments, held without dialogue</span></div><div class="pill" style="--c:var(--amb)">Rehearse</div></div>
    <div class="pr card r" data-s="1" style="--d:.42s"><div class="tag">THE EDIT</div><div class="qq">“What changes if we hold the final silence?”</div><div class="ans"><b>1,538</b><span>frame pairs · all 100 scene studies</span></div><div class="pill" style="--c:var(--acc2)">Try it</div></div>
  </div>
  <p class="foot r" data-s="2">An imagined rehearsal notebook. Nothing here describes a real production. <b style="color:#fff">Let’s walk through the scene.</b></p>
</section>

<!-- 8 · Every seat -->
<section class="sl" data-ch="A shared craft">
  <div class="eb r"><i></i>A shared craft</div>
  <h2 class="sm wr">One film. <span class="g">A hundred ways to care.</span></h2>
  <div class="pers">
    <div class="pe card r" data-s="1" style="--c:#7f9cff;--d:0s"><small>Writer</small><q>What is the character avoiding?</q><p>Listen to the things they leave unsaid, <b>between</b> the lines.</p></div>
    <div class="pe card r" data-s="1" style="--c:#5ad8ff;--d:.08s"><small>Location Sound</small><q>What does this room sound like?</q><p><b>93 room-tone recordings</b> held past the first breath, without music.</p></div>
    <div class="pe card r" data-s="1" style="--c:#ffb340;--d:.16s"><small>Cinematographer</small><q>Where should the last light fall?</q><p><b>682 lighting studies</b>. Each one a different mood.</p></div>
    <div class="pe card r" data-s="1" style="--c:#ff5a5f;--d:.24s"><small>Production Designer</small><q>Which object has a life before the film?</q><p><b>1,449 reference images</b> collected for colour, texture, and memory.</p></div>
    <div class="pe card r" data-s="1" style="--c:#c08cff;--d:.32s"><small>Editor</small><q>When should we leave the face?</q><p>A single reaction connects <b>all 100</b> scene studies.</p></div>
    <div class="pe card agent r" data-s="1" style="--c:#b9c6ff;--d:.4s"><small>Composer</small><q>What can silence do here?</q><p>Leave enough space for the audience <b>between</b> to listen.</p></div>
  </div>
</section>

<!-- 9 · Roadmap -->
<section class="sl" data-ch="Finding the rhythm">
  <div class="split">
    <div>
      <div class="eb r"><i></i>Finding the rhythm</div>
      <h2 class="sm wr">The film finds its <span class="g">heartbeat</span> one rehearsal at a time.</h2>
      <div class="stages r" style="--d:.4s">
        <div class="st" data-at="0" style="--c:#7f9cff"><div class="no">01</div><div><small>First · Listen</small><b>A notebook full of questions</b><span>Walk the town. Notice the windows, the pauses, and the stories people tell twice.</span></div></div>
        <div class="st" data-at="1" style="--c:#5ad8ff"><div class="no">02</div><div><small>Then · Rehearse</small><b>Let the room change the scene</b><span>Put two people in the space. See what they do before they speak.</span></div></div>
        <div class="st" data-at="2" style="--c:#c08cff"><div class="no">03</div><div><small>Next · Roll</small><b>The crew brings the light</b><span>Camera, sound, performance, costume, and design meet in one frame. Everyone leaves room for a surprise.</span></div></div>
        <div class="st" data-at="3" style="--c:#3ddc97"><div class="no">04</div><div><small>Finally · Share</small><b>A room full of other people</b><span>The first audience gives the story a life we could never have planned alone.</span></div></div>
      </div>
      <div class="meter r" style="--d:.6s"><small>Emotional clarity <em data-txt="Find the story|+ Listen to the room|+ Rehearse the moment|+ Leave room for surprise">Finds the feeling</em></small><div class="bar"><i data-w="25,50,76,100"></i></div></div>
    </div>
    <div></div>
  </div>
</section>

<!-- 10 · Buy Load scenario -->
<section class="sl" data-ch="Imagine">
  <div class="night2">
    <div class="nl">
      <div class="eb r"><i></i>THE LAST LANTERN · AN IMAGINED SCENE</div>
      <div class="clock r" style="--d:.15s"><span data-txt="6:14:07|2:14:09|2:14:10|2:14:12|2:16:30|2:16:30">6:14:07</span><small>p.m.</small></div>
      <div class="nar r" style="--d:.3s">
        <p data-at="0">The projectionist opens the last reel and finds <b>1,000 frames</b> of a story with no ending.</p>
        <p data-at="1" style="--c:var(--red)">A handwritten label on the tin carries one small instruction: <b>ending: your turn</b>. He reads it twice, then looks toward the empty seats.</p>
        <p data-at="2" style="--c:var(--amb)">His notebook reminds him: <b>the final line</b> does not have to come from him. The missing voice belongs to the <b>people in the room</b>.</p>
        <p data-at="3" style="--c:var(--cy)">He turns over a ticket and writes the invitation: <b>tell us the ending you remember</b>, even if it never happened.</p>
        <p data-at="4" style="--c:var(--grn)">A child in the front row picks up a pencil. <b>The room begins to answer</b>, and the projectionist stops trying to finish the story alone.</p>
        <div class="punch2" data-at="5"><div>The ending arrives in many voices, <span class="gg">not on a missing reel.</span></div>
          <div class="bars"><div><span>Without the invitation</span><i class="bl"></i><b>One unfinished screening</b></div><div><span>With the invitation</span><i class="bg"></i><b>A hundred possible endings</b></div></div></div>
      </div>
    </div>
    <div class="con card r" data-stc style="--d:.35s">
      <div class="chd"><span class="pulse"></span><b>The Last Lantern · rehearsal notebook</b><em class="stat" data-txt="First draft|A blank reel|Reading the note|A new idea|Shared ending|Shared ending">First draft</em></div>
      <div>
        <div class="req"><span class="tg">Audience version</span>
          <div><span class="mt">CLOSE</span> /last-lantern/final-reel</div>
          <div class="in"><span class="k">"seat":</span> <span class="val">"front-row-07"</span></div>
          <div class="in"><span class="k">"storyId":</span> <span class="val">"REEL-LAST"</span></div>
          <div class="in"><span class="k">"ending":</span> <span class="val t" data-txt="unfinished|1.00|1.00|1.00|unfinished|unfinished">unfinished</span></div>
        </div>
        <div class="gw">Director’s note: <b>room ready</b> · <b>light fading</b> · <b>roll camera</b>. Leave a little room for chance.</div>
      </div>
      <div class="cks">
        <div class="ck" style="--i:0"><i></i><span><b>the final line</b> belongs to the audience</span></div>
        <div class="ck" style="--i:1"><i></i><span>The next line lives on <b>the back of a ticket</b></span></div>
        <div class="ck" style="--i:2"><i></i><span>The last reel holds <b>1,000 frames</b>, not one perfect answer</span></div>
        <div class="ck" style="--i:3"><i></i><span>A shared gesture across <b>2 other</b> quiet scenes</span></div>
      </div>
      <div class="fix">
        <div class="fx"><small>Written at the ticket desk</small>Listen before choosing the last line</div>
        <div class="fx ok"><small>Rehearsal check</small><b>0</b> voices left unheard</div>
        <button class="ap" tabindex="-1"><span class="a1">Use this take</span><span class="a2">Selected · final rehearsal</span></button>
      </div>
    </div>
  </div>
</section>

<!-- 12 · Close: Orbit -->
<section class="sl" data-ch="">
  <div class="ph pa" data-at="0">
    <div class="eb r"><i></i>Studio Production Notebook</div>
    <h1 class="r" style="--d:.2s">Let the <span class="flip"><span class="fc">first viewers</span><span class="fc">next audience</span></span> <span class="g">finish it.</span></h1>
    <p class="lead r" style="--d:.8s">A story grows when every craft leaves room for the people who will watch it.</p>
  </div>
  <div class="ph pb">
    <div class="atl">
      <div class="r" data-s="1"><div class="eb"><i></i>So we kept a space around it</div>
        <h1 class="aname">Studio <span class="g">Frame</span></h1></div>
      <div class="def card r" data-s="2">
        <div class="dw"><b>frame</b><span>/freɪm/ · noun</span></div>
        <div class="dm"><em>1</em><div><p>A boundary that invites you to look closer.</p><small>Light, gesture, sound, and silence, held together for one moment.</small></div></div>
        <div class="dm"><em>2</em><div><p>A little space for a larger feeling.</p><small>What the camera leaves outside can matter as much as what it keeps.</small></div></div>
      </div>
      <div class="r" data-s="3">
        <div class="cstats left"><div><b class="cnt" data-to="1842">0</b><span>scenes</span></div><div><b class="cnt" data-to="52935">0</b><span>props</span></div><div><b class="cnt" data-to="100">0</b><span>locations</span></div><div><b class="cnt" data-to="68">0</b><span>departments</span></div></div>
        <p class="thanks"><b>A frame for a story worth sharing.</b>  And room for the next one.</p>
      </div>
    </div>
  </div>
</section>

<!-- 12 · Upcoming releases -->
<section class="sl" data-ch="What’s next">
  <div class="eb r"><i></i>FROM THE STUDIO NOTEBOOK</div>
  <h2 class="sm wr">What we are <span class="g">making next.</span></h2>
  <div class="rels">
    <div class="rel card live r" data-s="1" style="--c:var(--grn)">
      <div class="rh"><div class="lg"><svg viewBox="0 0 16.1538 16.1538" fill="none" xmlns="http://www.w3.org/2000/svg"><g fill="currentColor"><circle cx="6.946134" cy="8.0769" r="4.3615260000000005" fill="none" stroke="currentColor" stroke-width="0.888459"/><ellipse cx="6.946134" cy="8.0769" rx="6.46152" ry="2.2615320000000003" fill="none" stroke="currentColor" stroke-width="0.5653830000000001" transform="rotate(-35 6.946134 8.0769)"/><circle cx="11.792274" cy="4.684602" r="1.049997"/></g></svg>
</div><div><b>Afterglow</b><span class="kd">Short-film sketch</span></div></div>
      <p>A night-bus driver finds a passenger’s notebook and follows the unfinished route.</p>
      <div class="stt"><i></i>At the writing desk</div></div>
    <div class="rel card r" data-s="2" style="--c:var(--amb)">
      <div class="rh"><div><b>Sunday Matinee</b><span class="kd">Community screening</span></div></div>
      <p>A borrowed projector, a courtyard wall, and neighbours who bring their own chairs.</p>
      <div class="stt"><i></i>Waiting for a clear evening</div></div>
    <div class="rel card r" data-s="3" style="--c:var(--cy)">
      <div class="rh"><div class="lg"><img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMDAiIGhlaWdodD0iMTAwIiB2aWV3Qm94PSIwIDAgMTAwIDEwMCIgc3R5bGU9ImNvbG9yOiM4YjlmZTAiPjxnIGZpbGw9ImN1cnJlbnRDb2xvciI+PGNpcmNsZSBjeD0iNDMuMCIgY3k9IjUwLjAiIHI9IjI3LjAiIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2Utd2lkdGg9IjUuNSIvPjxlbGxpcHNlIGN4PSI0My4wIiBjeT0iNTAuMCIgcng9IjQwLjAiIHJ5PSIxNC4wMDAwMDAwMDAwMDAwMDIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iY3VycmVudENvbG9yIiBzdHJva2Utd2lkdGg9IjMuNTAwMDAwMDAwMDAwMDAwNCIgdHJhbnNmb3JtPSJyb3RhdGUoLTM1IDQzLjAgNTAuMCkiLz48Y2lyY2xlIGN4PSI3My4wIiBjeT0iMjguOTk5OTk5OTk5OTk5OTk2IiByPSI2LjUiLz48L2c+PC9zdmc+" alt="Frame" style="width:34px;height:auto;display:block"></div><div><b>Frame</b><span class="kd">Film notebook</span></div></div>
      <p>The film you just imagined: a theatre, a missing reel, and a town full of endings.</p>
      <div class="stt"><i></i>An imagined work in progress</div></div>
  </div>
  <p class="thanks r" data-s="4"><b>Stay for the credits.</b>  There is always one more story to tell.</p>
</section>

</main>

<script>
var AREAS=[["Scout the old theatre · 176", 111], ["Find the turning point · 030", 67], ["Shape the opening image · 211", 67], ["Choose the evening palette · 032", 34], ["Rehearse the quiet exchange · 031", 31], ["Invite the first audience · 027", 28], ["Shape the opening image · 029", 8], ["Build the prop history · 025", 4], ["Hold the final reaction · 024", 3], ["Track the character’s gesture · 033", 2], ["Shape the opening image · 435", 1], ["Leave room for silence · 028", 1], ["Find the turning point · 436", 1], ["Cut the last sequence · 026", 1]];
var DOMS=[["Story and Performance", ["Shape the opening image · Story", "Find the turning point · Story", "Rehearse the quiet exchange · Story", "Choose the evening palette · Story", "Hold the final reaction · 09", "Dress the ticket counter · Story", "Build the prop history · 10", "Scout the old theatre · Story", "Cut the last sequence · 11", "Hold the final reaction · Story", "Build the prop history · Story", "Invite the first audience · 12"]], ["Find the turning point · 184", ["Shape the opening image · 14", "Find the turning point · 15", "Rehearse the quiet exchange · 16", "Choose the evening palette · 17", "Track the character’s gesture · 18", "Dress the ticket counter · 19", "Record the room tone · Camera", "Record the room tone · 20", "Scout the old theatre · 21", "Choose the evening palette · 186", "Build the prop history · Camera", "Hold the final reaction · 23", "Build the prop history · 24"]], ["Sound and Silence", ["Cut the last sequence · 25"]], ["Track the character’s gesture · 257", ["Rehearse the quiet exchange · 325", "Find the turning point · Art", "Record the room tone · 329", "Test the window light · 317", "Hold the final reaction · 164", "Scout the old theatre · 330", "Track the character’s gesture · 313"]], ["Hold the final reaction · 052", ["Shape the opening image · 323", "Dress the ticket counter · 328", "Dress the ticket counter · 314", "Track the character’s gesture · 327", "Find the turning point · 324", "Record the room tone · 315", "Hold the final reaction · 318", "Shape the opening image · 309"]], ["Editing and Rhythm", ["Shape the opening image · Editing", "Invite the first audience · 40", "Leave room for silence · 41", "Shape the opening image · 42", "Track the character’s gesture · Editing"]], ["Scout the old theatre · 050", ["Shape the opening image · Locations", "Find the turning point · Locations", "Find the turning point · 43", "Rehearse the quiet exchange · 44", "Light the last screening", "Choose the evening palette · 45", "Record the room tone · Locations", "Track the character’s gesture · 46", "Dress the ticket counter · 47", "Hold the final reaction · Locations", "Build the prop history · Locations", "Record the room tone · 48", "Scout the old theatre · 49"]], ["Test the window light · 50", ["Hold the final reaction · 51", "Find the turning point · Props", "Build the prop history · 52", "Cut the last sequence · 53", "Track the character’s gesture · Props", "Invite the first audience · 54", "Record the room tone · Props", "Scout the old theatre · Props", "Leave room for silence · 55", "Scout the old theatre · 036", "Build the prop history · Props"]], ["Test the window light · 177", ["Rehearse the quiet exchange · 58", "Choose the evening palette · 59", "Rehearse the quiet exchange · Rehearsal", "Track the character’s gesture · 60", "Dress the ticket counter · 61", "Dress the ticket counter · Rehearsal", "Record the room tone · Rehearsal", "Record the room tone · 62", "Build the prop history · 179", "Test the window light · 64", "Build the prop history · Rehearsal", "Hold the final reaction · 65", "Build the prop history · 66"]], ["Colour and Grain", ["Cut the last sequence · 320", "Find the turning point · Colour", "Cut the last sequence · 67", "Choose the evening palette · Colour", "Track the character’s gesture · Colour", "Dress the ticket counter · Colour", "Record the room tone · Colour", "Scout the old theatre · Colour", "Invite the first audience · 68", "Leave room for silence · 042", "Leave room for silence · 69", "Cut the last sequence · Colour"]], ["Track the character’s gesture · 047", ["Find the turning point · 71", "Rehearse the quiet exchange · 72", "Choose the evening palette · 73", "Choose the evening palette · Music"]], ["Track the character’s gesture · 74", ["Dress the ticket counter · 75", "Find the turning point · Casting", "Rehearse the quiet exchange · 311", "Scout the old theatre · 77", "Test the window light · 78", "Hold the final reaction · 79", "Build the prop history · 80", "Scout the old theatre · Casting", "Cut the last sequence · 81", "Hold the final reaction · Casting", "Invite the first audience · 82", "Leave room for silence · 83"]]];
var FIELDS=["cameraAngle", "characterName", "sceneNumber", "cameraMove", "shootingDay", "sceneDuration", "emotionalBeat", "ticketInvitation", "lastTicketMessage", "dialogueNote", "seatNumber · 284", "foldedCorner · 281", "foldedCorner · 286", "ticketMessage · 283", "pencilMark · 282", "lastGlance · 285", "pencilMark · 287", "seatNumber · 289", "lensChoice", "shotSize", "the final line", "colourTone"];

(function(){
'use strict';
var S=[].slice.call(document.querySelectorAll('.sl')),cur=0,step=0,sceneT=0,POWS=5;

/* ---------- word split ---------- */
S.forEach(function(s){s.querySelectorAll('.wr').forEach(function(el){
  var i=0,out=document.createDocumentFragment();
  [].slice.call(el.childNodes).forEach(function(n){
    if(n.nodeType===3){n.textContent.split(/(\s+)/).forEach(function(t){
      if(!t)return;if(/^\s+$/.test(t)){out.appendChild(document.createTextNode(' '));return}
      var w=document.createElement('span');w.className='w';w.style.setProperty('--i',i++);w.textContent=t;out.appendChild(w)})}
    else if(n.nodeType===1){var words=n.textContent.split(/\s+/).filter(Boolean);
      words.forEach(function(t,k){var w=document.createElement('span');w.className='w '+n.className;w.style.setProperty('--i',i++);w.textContent=t;out.appendChild(w);if(k<words.length-1)out.appendChild(document.createTextNode(' '))})}});
  el.innerHTML='';el.appendChild(out)})});

function stepsOf(s){if(s.classList.contains('hero-sl'))return 0;var m=+(s.dataset.steps||0);
  s.querySelectorAll('[data-s]').forEach(function(e){m=Math.max(m,+e.dataset.s)});
  s.querySelectorAll('[data-at]').forEach(function(e){m=Math.max(m,+e.dataset.at)});
  if(s.querySelector('[data-stc]'))m=Math.max(m,2);return m}
function countUp(el){if(el._done)return;el._done=1;var to=+el.dataset.to,t0=performance.now();
  (function f(now){var k=Math.min(1,(now-t0)/1500),e=1-Math.pow(2,-10*k);el.textContent=Math.round(to*(k>=1?1:e)).toLocaleString('en-US');if(k<1)requestAnimationFrame(f)})(t0)}


/* ---------- flip words (APIs/Agents, humans/agents) ---------- */
setInterval(function(){document.querySelectorAll('.sl.on .flip').forEach(function(f){f.classList.toggle('b')})},2600);

function apply(){var s=S[cur];if(s.classList.contains('hero-sl')){scene();chrome();return}
  s.querySelectorAll('.r,.wr').forEach(function(e){e.classList.toggle('v',step>=(+e.dataset.s||0))});
  s.querySelectorAll('[data-at]').forEach(function(e){var a=+e.dataset.at;e.classList.toggle('cur',step===a);e.classList.toggle('past',step>a)});
  s.querySelectorAll('[data-stc]').forEach(function(e){for(var k=1;k<=5;k++)e.classList.toggle('s'+k,step>=k)});
  s.querySelectorAll('[data-w]').forEach(function(e){var w=e.dataset.w.split(',');e.style.width=w[Math.min(step,w.length-1)]+'%'});
  s.querySelectorAll('[data-txt]').forEach(function(e){var t=e.dataset.txt.split('|');e.textContent=t[Math.min(step,t.length-1)]});
  setTimeout(function(){s.querySelectorAll('.cnt').forEach(function(el){var h=el.closest('[data-s]');if(step>=(h?+h.dataset.s:0))countUp(el)})},500);
  scene();chrome()}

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
  if(k==='ArrowRight'||k==='ArrowDown'||k===' '||k==='PageDown'||k==='Enter'){e.preventDefault();next()}
  else if(k==='ArrowLeft'||k==='ArrowUp'||k==='PageUp'||k==='Backspace'){e.preventDefault();prev()}
  else if(k==='Home')go(0,0);else if(k==='End')go(S.length-1,0);
  else if(k==='f'||k==='F'){if(!document.fullscreenElement)document.documentElement.requestFullscreen&&document.documentElement.requestFullscreen();else document.exitFullscreen()}});
addEventListener('click',function(e){var h=e.target.closest&&e.target.closest('.hero-v2');if(h){if(e.target.closest('#heroNext')){e.preventDefault();next()}return}if(e.clientX<innerWidth*.2)prev();else next()});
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
function cfg(si,st){var c={f:'galaxy',a:.3,cx:.5,cy:.5,sc:1,tilt:.62,links:0,red:0,calm:0,spin:1,agents:0,hexl:0,pulse:0,grow:0,pow:0,hole:0};
  switch(si){
    case 0: c.f='scatter';c.a=.32;c.tilt=1;c.hole=1;break;
    case 1: c.a=1;c.links=.7;c.sc=2.05;c.pulse=1;c.hole=1;break;
    case 2: c.a=.42;c.links=.3;c.cx=.62;break;
    case 3: c.a=.22;c.red=1;c.sc=1.1;c.calm=st>=4?0:0;break;
    case 4: c.a=.45;c.links=.35;c.cy=.45;c.sc=1.1;c.pulse=st>=2?1:0;c.hole=.6;break;
    case 5: c.f='pow';c.a=0;c.pow=1;break;
    case 6: c.a=.2;c.sc=1.15;break;
    case 7: c.a=.2;c.sc=1.15;c.pulse=.5;break;
    case 8: c.f='grow';c.a=1;c.cx=.73;c.sc=.82;c.grow=st;c.links=st>=1?.5+st*.15:.12;c.pulse=st>=1?1:0;c.agents=st>=2?1:0;c.hexl=st>=3?1:0;break;
    case 9: c.a=st>=4?.55:.32;c.red=st>=1&&st<4?1:0;c.calm=st>=4?1:0;break;
    case 10: if(st===0){c.a=1;c.links=.75;c.sc=2.1;c.pulse=1;c.spin=1.6;c.hole=1}else{c.f='globe';c.a=1;c.cx=.73;c.cy=.52;c.sc=.74;c.spin=1}break;
    case 11: c.a=.3;c.links=.25;c.sc=1.15;c.cy=.55;break}
  return c}
function scene(){var c=cfg(cur,step);F=c.f;GS=c.grow;delete c.f;delete c.grow;Object.assign(T,c);if(cur===POWS)powStep(step)}
/* zoom-through on every slide change: the map rushes toward (or away from) you */
function warp(d){if(F==='pow')return;P.sc*=d>0?.78:1.25;WARP=performance.now()}
var WARP=0;

/* =================== powers-of-ten world =================== */
var AC=[[192,140,255],[127,156,255],[90,216,255],[255,143,200],[255,179,64],[61,220,151]];
var PA=[],PC=[],PD=[],PAPI=[],PALK=[],HUB=[],FLD=[],LVL=[],FOC={};
(function build(){
  /* 10^4 · business areas, packed */
  var A=AREAS.map(function(a,i){var f=a[0]==="Scout the old theatre · 176";return{n:a[0],c:a[1],r:f?.12:.035+.07*Math.sqrt(a[1]/111),f:f,x:0,y:0,col:AC[i%AC.length]}});
  A.forEach(function(a,i){if(i===0){PA.push(a);return}
    for(var t=1;t<6000;t++){var ang=t*.29,rad=.0016*t,x=Math.cos(ang)*rad,y=Math.sin(ang)*rad*.78;
      if(PA.every(function(p){return Math.hypot(p.x-x,p.y-y)>p.r+a.r+.014})){a.x=x;a.y=y;break}}
    PA.push(a)});
  PA.forEach(function(a){a.dots=[];var n=Math.min(70,a.f?0:a.c+6);for(var k=0;k<n;k++){var rr=a.r*.82*Math.sqrt(R()),aa=R()*6.283;a.dots.push([a.x+Math.cos(aa)*rr,a.y+Math.sin(aa)*rr])}});
  var minx=1e9,maxx=-1e9,miny=1e9,maxy=-1e9;PA.forEach(function(a){minx=Math.min(minx,a.x-a.r);maxx=Math.max(maxx,a.x+a.r);miny=Math.min(miny,a.y-a.r);maxy=Math.max(maxy,a.y+a.r)});
  var c0=[(minx+maxx)/2,(miny+maxy)/2],r0=Math.max(maxx-minx,(maxy-miny)*1.25)/2;
  var fa=PA[0];
  /* 10^3 · 111 capabilities inside Operations and Execution, as domain wedges */
  var tot=DOMS.reduce(function(s,d){return s+d[1].length},0),pts=[];
  for(var k=0;k<tot;k++){var rr2=.098*Math.sqrt((k+.5)/tot),th2=k*2.39996;pts.push([rr2,((th2%6.2832)+6.2832)%6.2832])}
  pts.sort(function(a,b){return a[1]-b[1]});
  var idx=0;DOMS.forEach(function(d,di){var col=AC[di%AC.length],sa=0,ca=0,n=d[1].length;
    d[1].forEach(function(name){var p=pts[idx++];var cap={n:name,x:fa.x+Math.cos(p[1])*p[0],y:fa.y+Math.sin(p[1])*p[0],r:.0072,col:col,d:d[0]};PC.push(cap);sa+=Math.sin(p[1]);ca+=Math.cos(p[1])});
    PD.push({n:d[0],a:Math.atan2(sa,ca),col:col,k:n})});
  var fc=PC.filter(function(c){return c.n==="Light the last screening"})[0];fc.f=1;
  /* 10^2 · payments-app: 199 APIs inside the capability */
  var r2=.0062;for(k=0;k<199;k++){var q=r2*.95*Math.sqrt((k+.5)/199),t3=k*2.39996;PAPI.push([fc.x+Math.cos(t3)*q,fc.y+Math.sin(t3)*q])}
  for(k=0;k<199;k++){var b1=-1,b2=-1,d1=1e9,d2=1e9;for(var m=0;m<199;m++){if(m===k)continue;var dd2=Math.hypot(PAPI[k][0]-PAPI[m][0],PAPI[k][1]-PAPI[m][1]);if(dd2<d1){d2=d1;b2=b1;d1=dd2;b1=m}else if(dd2<d2){d2=dd2;b2=m}}PALK.push(k,b1);if(k%2)PALK.push(k,b2)}
  var fi=31,c3=PAPI[fi];
  /* 10^1 · the API and everything it touches */
  var u=.00042;
  HUB=[
    {n:"The Balcony Audience · 266",t:"Character · entrance",x:-1.05,y:-.72,col:[255,143,200]},{n:"Saturday Regulars · 063",t:"Character · entrance",x:-1.05,y:-.36,col:[255,143,200]},{n:"Saturday Regulars · 267",t:"Character · entrance",x:-1.05,y:0,col:[255,143,200]},{n:"First-Time Guests · 416",t:"Character · entrance",x:-1.05,y:.36,col:[255,143,200]},{n:"Front Row Voices · 417",t:"Character · entrance",x:-1.05,y:.72,col:[255,143,200]},
    {n:"Stage entrance",t:"Doorway",x:-.5,y:-.25,col:[255,179,64]},{n:"Threshold",t:"Doorway",x:-.5,y:.25,col:[255,179,64]},
    {n:"Open the theatre doors",t:"Scene · Evening",x:0,y:0,col:[255,255,255],c:1},
    {n:"the-projection-booth · 215",t:"Scene it follows",x:.55,y:-.55,col:[127,156,255]},
    {n:"The Ticket Desk",t:"Ticket desk",x:.95,y:-.12,col:[61,220,151]},{n:"The Ticket Desk · 145",t:"Prop shelf",x:.95,y:.28,col:[61,220,151]},{n:"The Theatre Bell · 275",t:"Sound cue",x:.7,y:.66,col:[192,140,255]}];
  HUB.forEach(function(h){h.wx=c3[0]+h.x*u;h.wy=c3[1]+h.y*u});
  HUB.E=[[0,5],[1,5],[2,5],[2,6],[3,6],[4,6],[5,7],[6,7],[7,8],[7,9],[7,10],[7,11]];
  /* 10^0 · the 22 request fields */
  var r4=u*.075;FLD=FIELDS.map(function(n,k){var a4=.12+k/FIELDS.length*6.2832;return{n:n,x:c3[0]+Math.cos(a4)*r4,y:c3[1]+Math.sin(a4)*r4,a:a4,f:n==="lastTicketMessage"}});
  var ff=FLD.filter(function(f){return f.f})[0];
  LVL=[{x:c0[0],y:c0[1],r:r0},{x:fa.x+.006,y:fa.y,r:.118},{x:fc.x,y:fc.y,r:.0068},{x:c3[0]+u*.2,y:c3[1],r:u*1.28},{x:c3[0]+r4*.22,y:c3[1],r:r4*1.72}];
  FOC={fa:fa,fc:fc,c3:c3,fi:fi,ff:ff,u:u,r4:r4};
})();
var CAM={x:0,y:0,z:1},PAN=null;
function anchor(){return[W*.63,H*.53]}
function zOf(l){return Math.min(W*.6,H)*(l===0?.37:.42)/LVL[l].r}
function target(l){return{x:LVL[l].x,y:LVL[l].y,z:zOf(l)}}
function powEnter(from){var t=target(0);CAM={x:t.x,y:t.y,z:t.z*(from<POWS?.55:1)};PAN={a:Object.assign({},CAM),b:t,t0:performance.now(),d:1400}}
function powStep(l){var b=target(Math.min(4,l));PAN={a:Object.assign({},CAM),b:b,t0:performance.now(),d:Math.abs(Math.log(b.z/CAM.z))>.2?2800:900}}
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
function drawPow(now,ga){if(ga<.01)return;var lv=lvNow(),z=CAM.z,W2=W,H2=H;
  function on(x,y,r){var X=SX(x),Y=SY(y),R2=r*z;return X+R2>-50&&X-R2<W2+50&&Y+R2>-50&&Y-R2<H2+50}
  cx.globalCompositeOperation='lighter';
  /* L0 areas */
  var a0=vis(0,lv)*ga,l0=lab(0,lv)*ga;
  PA.forEach(function(a){if(!on(a.x,a.y,a.r))return;var X=SX(a.x),Y=SY(a.y),RR=a.r*z,av=a.f?Math.max(a0,vis(1,lv)*ga*.5):a0;if(av<.01)return;
    circ(X,Y,RR,rgba(a.col,(a.f?.16:.09)*av),rgba(a.col,(a.f?.9:.5)*av),a.f?1.8:1.1);
    if(a0>.02)a.dots.forEach(function(d){cx.fillStyle=rgba(a.col,.8*a0);var s=1.8;cx.fillRect(SX(d[0])-s/2,SY(d[1])-s/2,s,s)});
    if(a.r>.055&&!a.f){txt(a.n,X,Y-6,12,[255,255,255],l0*.85);txt(a.c+" creative choices",X,Y+10,11,[160,160,180],l0*.8,'center',500)}});
  if(l0>.02){var f0=PA[0];txt("Scout the old theatre · 176",SX(f0.x),SY(f0.y)-f0.r*z-26,15,[255,255,255],l0,'center',700);txt("111 creative choices",SX(f0.x),SY(f0.y)-f0.r*z-10,11.5,[192,140,255],l0,'center',600)}
  /* L1 capabilities */
  var a1=vis(1,lv)*ga,l1=lab(1,lv)*ga;
  if(a1>.01){PC.forEach(function(c){if(!on(c.x,c.y,c.r))return;var X=SX(c.x),Y=SY(c.y),RR=c.r*z;
      circ(X,Y,RR,rgba(c.col,(c.f?.32:.16)*a1),rgba(c.f?[255,255,255]:c.col,(c.f?.95:.45)*a1),c.f?1.6:1)});
    var fa=FOC.fa;PD.forEach(function(d){var rr=.112*z;txt(d.n,SX(fa.x)+Math.cos(d.a)*rr,SY(fa.y)+Math.sin(d.a)*rr,11.5,d.col,l1*.95,'center',600)});
    var fc=FOC.fc;txt("Light the last screening",SX(fc.x),SY(fc.y)-fc.r*z-12,13,[255,255,255],l1)}
  /* L2 payments-app */
  var a2=vis(2,lv)*ga,l2=lab(2,lv)*ga;
  if(a2>.01){cx.strokeStyle=rgba([127,156,255],.28*a2);cx.lineWidth=.7;cx.beginPath();
    for(var q=0;q<PALK.length;q+=2){var A1=PAPI[PALK[q]],B1=PAPI[PALK[q+1]];cx.moveTo(SX(A1[0]),SY(A1[1]));cx.lineTo(SX(B1[0]),SY(B1[1]))}cx.stroke();
    PAPI.forEach(function(p,k){var f=k===FOC.fi,rr=Math.max(f?2.6:1.4,.00011*z*(f?1.6:1));circ(SX(p[0]),SY(p[1]),rr,rgba(f?[90,216,255]:[170,190,255],(f?1:.8)*a2))});
    var fc2=FOC.fc;txt("riverside-courtyard · 187",SX(fc2.x),SY(fc2.y)-.0066*z-30,15,[255,255,255],l2);txt("199 scene studies",SX(fc2.x),SY(fc2.y)-.0066*z-12,11,[127,156,255],l2,'center',600);
    var c3=FOC.c3;txt("Open the theatre doors",SX(c3[0]),SY(c3[1])-18,12,[90,216,255],l2)}
  /* L3 the API hub */
  var a3=vis(3,lv)*ga,l3=lab(3,lv)*ga;
  if(a3>.01){HUB.E.forEach(function(e,n){var A2=HUB[e[0]],B2=HUB[e[1]],x1=SX(A2.wx),y1=SY(A2.wy),x2=SX(B2.wx),y2=SY(B2.wy),mx=(x1+x2)/2;
      cx.strokeStyle=rgba(B2.c?A2.col:B2.col,.35*a3);cx.lineWidth=1.2;cx.beginPath();cx.moveTo(x1,y1);cx.bezierCurveTo(mx,y1,mx,y2,x2,y2);cx.stroke();
      var t=((now/1000)*.45+n*.13)%1,it=1-t,bx=it*it*it*x1+3*it*it*t*mx+3*it*t*t*mx+t*t*t*x2,by=it*it*it*y1+3*it*it*t*y1+3*it*t*t*y2+t*t*t*y2;glow(bx,by,6,'160,230,255',.8*a3)});
    HUB.forEach(function(h){var X=SX(h.wx),Y=SY(h.wy),rr=h.c?Math.max(9,FOC.u*.1*z):Math.max(5,FOC.u*.045*z);
      glow(X,Y,rr*3,h.col.join(','),.35*a3);circ(X,Y,rr,rgba(h.col,(h.c?.25:.9)*a3),h.c?rgba([255,255,255],.9*a3):null,1.4);
      if(!h.c){txt(h.n,X,Y+rr+14,12.5,[255,255,255],l3);txt(h.t,X,Y+rr+29,10.5,h.col,l3*.9,'center',600)}
      else{txt(h.n,X,Y-rr-26,14,[255,255,255],l3);txt("Evening · warm grain · quiet performance",X,Y-rr-10,10.5,[90,216,255],l3,'center',600)}})}
  /* L4 the fields */
  var a4=vis(4,lv)*ga,l4=lab(4,lv)*ga;
  if(a4>.01){var c4=FOC.c3;circ(SX(c4[0]),SY(c4[1]),FOC.r4*z,null,rgba([90,216,255],.18*a4),1);
    FLD.forEach(function(f){var X=SX(f.x),Y=SY(f.y),rr=f.f?7:3.2;if(f.f){var ph=(now/1200)%1;circ(X,Y,rr+ph*22,null,rgba([61,220,151],(1-ph)*.8*a4),1.4);glow(X,Y,26,'61,220,151',.7*a4)}
      circ(X,Y,rr,rgba(f.f?[61,220,151]:[190,205,255],(f.f?1:.85)*a4));
      var cs=Math.cos(f.a),sn=Math.sin(f.a),lx=X+cs*(rr+12),ly=Y+sn*(rr+12);txt(f.n,lx,ly,f.f?14:11.5,f.f?[255,255,255]:[175,180,200],l4*(f.f?1:.85),cs>.25?'left':cs<-.25?'right':'center',f.f?700:500)});
    var ff=FOC.ff;txt("handwritten message",SX(ff.x)+Math.cos(ff.a)*20+(Math.cos(ff.a)>0?0:-0),SY(ff.y)+Math.sin(ff.a)*20+18,10.5,[61,220,151],l4,Math.cos(ff.a)>.25?'left':Math.cos(ff.a)<-.25?'right':'center',700);
    txt("22 details in the room",SX(c4[0]),SY(c4[1]),12,[150,160,190],l4,'center',600)}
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
