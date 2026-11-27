# Notefly Product Journey

> Complete source-backed presentation prompt. Matching file names: `notefly-product-journey.md` and `notefly-product-journey.html`.

## Assignment

Use the exact HTML template below as the starting point. Return one complete runnable HTML file. This is a preservation/adaptation task, not a request to redesign or invent a different presentation. Keep the main frames, diagrams, layout, typography, animation engine, transitions, navigation, choreography and section order unchanged.

Keep all six document pages and every beat/subview. Preserve the top toolbar, Auto/Step mode, pause, skip, replay, presenter popup, fullscreen/help, table of contents and narrow-screen drawer. Keep the 1200×760 design stage and its fit function, the Venn union choreography, four reason cards with SVG drawing, two onboarding rail paths, product-expansion tab scenes, admin mockup, consumer preview, product/package/app subviews, three pricing plans, capability radar chart and hover tooltips, roadmap/promotional layers, performance metrics, and final live-demo band. Keep the deterministic seekable timeline, data-p/data-b hooks, word-typing engine, skeleton measurement, caret placement, beat queue, per-page clocks, notes content shape and print handling. The neutral logos and replacement screenshot must occupy the same original frames. Do not turn this into a simplified community slideshow.

## Adaptation rules

1. If no replacement subject is supplied, reproduce the included demonstration exactly. The template is the authority; do not approximate it from the prose.
2. If the user provides new names or branding, replace visible names and matching strings consistently, including canvas-rendered text, generated markup, accessibility labels, storage keys and presenter notes. Keep text lengths close enough to fit the same frames.
3. Keep the exact palette, CSS dimensions, fonts, stage proportions, particle counts/seeds, timing values, camera transforms and interaction handlers. Do not add a new framework, dependency, shell, slide order, autoplay mode or visual theme.
4. Replace logos or screenshots only inside their existing elements. Preserve image dimensions/aspect ratio and the surrounding frame. Use original neutral artwork; never embed employer or customer assets.
5. All branding and named scenarios here are fictional demonstration placeholders. Do not restore original employer, customer, repository, source-document or internal endpoint identifiers. Treat numerical examples and release statements as illustrative, not real product claims.
6. The document's normal font stack is required. The web template below references the same Inter family instead of embedding a large font binary. Otherwise the source includes its complete HTML, CSS, JavaScript and neutral assets.
7. Return the whole file, with no omitted functions, ellipses or placeholders. Test every section and substep, previous/next, relevant keyboard shortcuts, resize handling, theme or writing modes where present, and presenter features. A cover-only mockup is not acceptable.

## Exact presentation template

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="description" content="A presentation with fictional demonstration branding and sample scenarios.">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Notefly Product Journey</title>
<style>
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap");
:root{
  --bg:#fbfcfe;--bar:#f4f7fd;--panel:#f6f8fc;--white:#fff;
  --ink:#1b1c21;--navy:#0f1729;--body:#5f6673;--muted:#8a91a0;--accent:#4a6390;--accent-soft:#e9eef7;
  --line:#e5e9f1;--grid:rgba(38,58,100,.06);--green:#1fb573;--green-soft:#e4f7ee;--amber:#b7791f;--amber-soft:#fdf5e4;
  --code:#17181d;--code-line:#2b2d35;
  --shadow:0 1px 2px rgba(17,30,60,.04),0 10px 30px rgba(17,30,60,.07);
  --shadow-lg:0 2px 4px rgba(17,30,60,.05),0 22px 54px rgba(17,30,60,.12);
  --mono:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;
  --toc:276px;--barh:64px;--ease:cubic-bezier(.22,.8,.24,1);
}
*{box-sizing:border-box}
[hidden]{display:none!important}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--ink);font-family:Inter,-apple-system,"Segoe UI",Arial,sans-serif;-webkit-font-smoothing:antialiased;overflow:hidden;font-feature-settings:"cv11","ss03"}
h1,h2,h3,h4,p,ol,ul,figure{margin:0;padding:0}ol,ul{list-style:none}
button{font:inherit;color:inherit;background:none;border:0;cursor:pointer;padding:0}
button:focus-visible,a:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
em{font-style:normal;color:var(--accent)}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}

/* ---------- App shell ---------- */
#app{display:grid;grid-template:var(--barh) minmax(0,1fr)/var(--toc) minmax(0,1fr);height:100dvh;transition:grid-template-columns .4s var(--ease)}
#app.toc-closed{grid-template-columns:0 minmax(0,1fr)}
#bar{grid-column:1/-1;display:flex;align-items:center;gap:10px;padding:0 20px 0 18px;background:var(--bar);border-bottom:1px solid var(--line);z-index:30;min-width:0}
.logo{display:flex;align-items:center;height:28px;margin:0 14px 0 6px;flex:none}.logo img{height:26px;display:block}
.crumbs{display:flex;align-items:center;gap:9px;font-size:14px;color:var(--body);min-width:0;white-space:nowrap}
.crumbs i{font-style:normal;color:#c3c9d5}.crumbs b{font-weight:550;color:var(--ink);overflow:hidden;text-overflow:ellipsis}
.spacer{flex:1;min-width:8px}
.status{display:inline-flex;align-items:center;gap:7px;height:32px;padding:0 8px;font-size:12.5px;font-weight:500;color:var(--muted);white-space:nowrap;flex:none}
.status .dot{width:5px;height:5px;border-radius:50%;background:#c4cad6}
.status.writing .dot{background:var(--accent);animation:pulse 1.6s ease-in-out infinite}
.status.saved{color:var(--body)}.status.saved .dot{background:var(--green)}
.status.paused .dot{background:var(--amber)}
@keyframes pulse{50%{opacity:.3}}
.ctrl{display:flex;align-items:center;gap:6px;flex:none}
.icon{width:36px;height:36px;border-radius:50%;display:grid;place-items:center;color:#3c4250;border:1px solid transparent;transition:background .15s,border-color .15s,opacity .15s}
.icon:hover{background:rgba(15,23,41,.045)}.icon:disabled{opacity:.3;cursor:default;background:none;border-color:transparent}
.icon svg{width:17px;height:17px}
.seg{display:inline-flex;align-items:center;height:32px;padding:0 4px;font-size:12px;font-weight:520}
.seg span{padding:0 6px;color:var(--muted);transition:color .2s}
.seg[data-mode=auto] span:first-child,.seg[data-mode=step] span:last-child{color:var(--ink)}
.primary{display:inline-flex;align-items:center;gap:8px;height:40px;padding:0 19px;margin-left:6px;border-radius:99px;background:var(--navy);color:#fff;font-size:14px;font-weight:560;white-space:nowrap;transition:transform .15s,background .15s,opacity .15s}
.primary:hover{background:#1d2a47;transform:translateY(-1px)}.primary:disabled{opacity:.42;cursor:default;transform:none}
.primary svg{width:15px;height:15px}

/* ---------- Table of contents ---------- */
#toc{grid-row:2;background:rgba(255,255,255,.72);border-right:1px solid var(--line);display:flex;flex-direction:column;overflow:hidden;min-width:0;z-index:20}
.toc-in{width:var(--toc);flex:1;min-height:0;display:flex;flex-direction:column;padding:24px 16px 16px}
.toc-head{display:flex;justify-content:space-between;align-items:baseline;padding:0 10px;font-size:12px;font-weight:620;color:var(--ink)}
.toc-head span:last-child{font-family:var(--mono);font-weight:500;font-size:11.5px;color:var(--muted)}
.toc-track{height:2px;margin:11px 10px 16px;border-radius:9px;background:#e9edf4;overflow:hidden}
.toc-track i{display:block;height:100%;width:0;border-radius:9px;background:#8795ae;transition:width .7s var(--ease)}
#tocScroll{flex:1;min-height:0;overflow:auto;scrollbar-width:thin}
.toc-empty{padding:4px 10px;font-size:13px;line-height:1.55;color:var(--muted)}
.toc-item{position:relative;margin-bottom:2px}
.toc-btn{position:relative;display:flex;align-items:baseline;gap:10px;width:100%;padding:8px 10px;text-align:left;font-size:13.5px;line-height:1.35;font-weight:500;color:#6d7482;transition:color .25s}
.toc-btn::before{content:"";position:absolute;left:0;top:9px;bottom:9px;width:2px;border-radius:2px;background:var(--navy);opacity:0;transform:scaleY(.4);transition:opacity .25s,transform .35s var(--ease)}
.toc-btn:hover{color:var(--ink)}
.toc-no{font-family:var(--mono);font-size:11px;color:var(--muted);flex:none}
.toc-title{flex:1;min-width:0}
.toc-item.current>.toc-btn{color:var(--ink)}.toc-item.current>.toc-btn::before{opacity:1;transform:none}
.toc-item.arriving{animation:tocIn .5s var(--ease) both}
@keyframes tocIn{from{opacity:0;transform:translateY(-5px)}}
.toc-item.arriving .toc-subwrap{grid-template-rows:0fr!important}
.toc-subwrap{display:grid;grid-template-rows:0fr;transition:grid-template-rows .4s var(--ease)}
.toc-item.current .toc-subwrap{grid-template-rows:1fr}
.toc-sub{overflow:hidden;min-height:0;margin-left:19px;border-left:1px solid var(--line)}
.toc-sub button{display:block;width:100%;padding:5px 10px 5px 13px;text-align:left;font-size:12.5px;line-height:1.35;color:var(--body);border-radius:0 7px 7px 0}
.toc-sub li:first-child button{margin-top:5px}.toc-sub li:last-child button{margin-bottom:6px}
.toc-sub button:hover{color:var(--ink)}
.toc-foot{display:flex;align-items:center;gap:9px;padding:12px 10px 0;margin-top:10px;border-top:1px solid var(--line);font-size:12px;color:var(--muted)}
.toc-foot img{height:16px}

/* ---------- Stage ---------- */
#main{grid-row:2;position:relative;overflow:hidden;background:var(--bg)}
#gridlines{position:absolute;inset:-260px 0;background-image:linear-gradient(to right,var(--grid) 1px,transparent 1px),linear-gradient(to bottom,var(--grid) 1px,transparent 1px);background-size:128px 128px;pointer-events:none}
#main::after{content:"";position:absolute;inset:0;pointer-events:none;background:radial-gradient(ellipse 62% 56% at 50% 46%,rgba(251,252,254,.92),rgba(251,252,254,.34) 70%,transparent)}
#stage{position:absolute;left:0;top:0;width:1200px;height:760px;transform-origin:0 0;z-index:2}
#camera{position:absolute;inset:0}
.page{position:absolute;left:0;width:1200px;height:760px;padding:22px 64px 48px;display:flex;flex-direction:column;justify-content:center;opacity:0;visibility:hidden;will-change:opacity,transform}
.page.current,.page.leaving{opacity:1;visibility:visible}
.page.instant,.page.instant *,.page.instant *::before,.page.instant *::after{transition:none!important;animation:none!important}
.doc-foot{position:absolute;left:64px;right:64px;bottom:14px;display:grid;grid-template-columns:1fr auto 1fr;font-size:11.5px;color:var(--muted)}
.doc-foot .chapter{color:var(--body);font-weight:520}.doc-foot .page-count{text-align:right;font-family:var(--mono)}

/* ---------- Authoring states ---------- */
.tw-off{visibility:hidden}
.lu{opacity:0;visibility:hidden;transition:opacity .28s ease,visibility .28s}
.lu.sk-on,.lu.in{opacity:1;visibility:visible}
.lu>:not(.sk){opacity:0;transition:opacity .44s ease}
.lu.in>:not(.sk){opacity:1;transition:opacity .4s ease .08s}
.sk{position:absolute;inset:0;z-index:2;pointer-events:none;overflow:hidden;border-radius:inherit;transition:opacity .3s ease}
.lu.in>.sk{opacity:0;transition:opacity .16s ease}
.sk i{position:absolute;display:block;border-radius:4px;background:#eceff5}
.page.loading .lu:not(.in)>.sk i{background:linear-gradient(90deg,#eceff5 25%,#f7f8fb 50%,#eceff5 75%);background-size:220% 100%;animation:skel 1.5s linear infinite}
.page .line-tag>.sk i,.page .invite>.sk i,.page .band>.sk i{background:rgba(255,255,255,.13)!important;animation:none!important}
@keyframes skel{to{background-position:-220% 0}}
.dr{visibility:hidden;stroke-dasharray:1;stroke-dashoffset:1}.dr.in{visibility:visible}
.spot{animation:spot 1.5s var(--ease)}
@keyframes spot{0%,60%{box-shadow:0 0 0 1.5px rgba(74,99,144,.45),var(--shadow)}100%{box-shadow:0 0 0 1.5px rgba(74,99,144,0),var(--shadow)}}

#caret{position:fixed;left:0;top:0;width:2px;background:var(--accent);border-radius:2px;z-index:60;opacity:0;pointer-events:none;will-change:transform}
#caret.on{opacity:1}
#caret.idle{animation:blink 1s steps(2,jump-none) infinite}
@keyframes blink{50%{opacity:0}}

/* ---------- Cover ---------- */
#cover{position:absolute;inset:0;z-index:5;display:grid;place-content:center;justify-items:center;text-align:center;transition:opacity .45s,visibility .45s}
#cover.off{opacity:0;visibility:hidden}
.cover-fly{width:92px;height:92px;margin-bottom:22px;}
.cover-fly svg{display:block;width:100%;height:100%;overflow:visible}
.cover-doc{font-size:50px;font-weight:720;letter-spacing:-.04em;color:#c6ccd8;display:flex;align-items:center;gap:6px}
.cover-doc::after{content:"";width:3px;height:50px;background:var(--accent);border-radius:2px;animation:blink 1.05s steps(2,jump-none) infinite}
.cover-sub{margin:12px 0 26px;font-size:16px;color:var(--body)}
.cover-start{display:inline-flex;align-items:center;gap:10px;height:46px;padding:0 24px;border-radius:99px;background:var(--navy);color:#fff;font-size:15px;font-weight:560;transition:transform .15s,background .15s}
.cover-start:hover{background:#1d2a47;transform:translateY(-1px)}
kbd{display:inline-grid;place-items:center;min-width:22px;height:22px;padding:0 5px;border-radius:5px;border:1px solid rgba(255,255,255,.25);font:500 11.5px var(--mono);background:rgba(255,255,255,.1)}

/* ---------- Shared content ---------- */
.eyebrow{font-size:15px;font-weight:540;color:var(--accent);margin-bottom:9px;min-height:20px}
.doc-title{font-size:50px;line-height:1.06;font-weight:740;letter-spacing:-.042em;color:var(--ink)}
.lead{font-size:18px;line-height:1.5;color:var(--body);margin-top:10px}
.card{background:var(--white);border:1px solid var(--line);border-radius:15px;box-shadow:var(--shadow)}
.tag{font:520 11px var(--mono);letter-spacing:.02em;color:var(--accent)}
.note{font-size:12px;line-height:1.5;color:var(--muted)}

/* 01 combined strengths */
.hero{text-align:center;padding-top:0}
.hero h1{font-size:58px;line-height:1.07;font-weight:750;letter-spacing:-.045em}
.hero .lead{font-size:18px;margin-top:10px}
.union{position:relative;width:1072px;height:318px;margin-top:22px;flex:none}
.u-link{position:absolute;left:0;top:0;width:1072px;height:214px;overflow:visible}
.u-link path{fill:none;stroke:var(--accent);stroke-width:1.5;stroke-linecap:round}
.union.merge .u-link .ln{opacity:0;transition:opacity .3s}
.half{position:absolute;top:0;width:476px;height:214px;padding:16px 20px;display:flex;flex-direction:column;transition:opacity .28s ease,visibility .28s,transform .72s var(--ease),border-radius .4s ease}
.half.left{left:0}.half.right{left:596px}
.union.merge .half.left.in{transform:translateX(60px);border-radius:15px 0 0 15px}
.union.merge .half.right.in{transform:translateX(-60px);border-radius:0 15px 15px 0}
.union.merge .half.left{padding-right:58px}.union.merge .half.right{padding-left:58px}
.half header{display:flex;align-items:center;gap:12px;height:44px}
.half header img{height:26px;width:auto;flex:none}.half header svg{width:34px;height:34px;flex:none;overflow:visible}
.half header strong{display:block;font-size:17px;font-weight:680;letter-spacing:-.02em;line-height:1.2}
.half header div>span{display:block;font-size:12.5px;color:var(--body);margin-top:1px}
.strengths{display:grid;grid-template-columns:1fr 1fr;gap:6px 14px;margin-top:12px}
.strengths li{display:flex;align-items:center;gap:8px;font-size:13.5px;font-weight:520;color:#343946;white-space:nowrap}
.si{display:grid;place-items:center;width:26px;height:26px;border-radius:7px;background:var(--accent-soft);color:var(--accent);flex:none}
.si svg{width:15px;height:15px}
.half small{margin-top:auto;font:500 11px var(--mono);color:var(--accent)}
.hub{position:absolute;left:536px;top:107px;width:92px;height:92px;margin:-46px 0 0 -46px;padding:14px;border-radius:50%;background:#fff;border:1px solid var(--line);box-shadow:var(--shadow-lg);z-index:4;transform:scale(.8);transition:opacity .35s ease,visibility .35s,transform .6s var(--ease)}
.hub.in{transform:none}.hub svg{display:block;width:100%;height:100%;overflow:visible}
.u-out{position:absolute;left:0;right:0;top:214px;display:flex;flex-direction:column;align-items:center}
.u-tree{display:block;width:712px;height:42px;overflow:visible}
.u-tree path{fill:none;stroke:#b9c5d9;stroke-width:1.5;stroke-linecap:round}
.u-caps{display:grid;grid-template-columns:repeat(3,226px);gap:17px}
.u-cap{display:flex;align-items:center;justify-content:center;height:42px;padding:0 10px;white-space:nowrap;font-size:14px;font-weight:580;border-radius:99px}
.u-cap.card{box-shadow:none}

/* 02 why */
.why-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-top:30px}
.why-card{padding:14px 14px 20px;height:386px;display:flex;flex-direction:column}
.mini{height:190px;border-radius:10px;background:var(--panel);border:1px solid #edf0f6;display:grid;place-items:center;overflow:hidden}
.mini svg{width:100%;height:100%;display:block}
.mini .n{fill:#fff;stroke:#c8d0de;stroke-width:1.3}.mini .nd{fill:var(--navy)}
.mini .e{fill:none;stroke:#aeb9cc;stroke-width:1.4;stroke-linecap:round}.mini .g{fill:none;stroke:var(--green);stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.mini text{font:600 10.5px Inter,sans-serif;fill:var(--body)}.mini .wt{fill:#fff}.mini .lb{font:500 9.5px var(--mono);fill:var(--muted)}
.why-card .tag{margin:18px 6px 8px}
.why-card h2{font-size:22px;line-height:1.15;font-weight:690;letter-spacing:-.028em;margin:0 6px}
.why-card p{font-size:14.5px;line-height:1.5;color:var(--body);margin:9px 6px 0}

/* 03 metro map */
.head-row{display:flex;justify-content:space-between;align-items:flex-end;gap:30px}
.head-row .lead{margin-top:6px}
.ico{display:grid;place-items:center;width:32px;height:32px;border-radius:9px;background:var(--accent-soft);color:var(--accent);flex:none}.ico svg{width:18px;height:18px}
.metro{position:relative;width:1072px;height:402px;margin-top:18px;flex:none}
.tracks{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
.tracks path{fill:none;stroke-width:5;stroke-linecap:round;stroke-linejoin:round}
.tracks .bg{stroke:#e8ecf3}.tracks .ta{stroke:var(--navy)}.tracks .tb{stroke:#5f7fb5}
.line-tag{position:absolute;left:0;width:130px;height:100px;padding:10px 12px;border-radius:12px;background:var(--navy);color:#fff;display:flex;flex-direction:column;z-index:2}
.line-tag.line-b{background:#5f7fb5}
.line-tag>span{font:520 10px var(--mono);color:#c3cfe3}.line-b>span{color:#e6edf8}
.line-tag h3{font-size:17px;line-height:1.08;font-weight:680;letter-spacing:-.022em;margin-top:auto}
.line-tag p{font-size:10.5px;line-height:1.25;margin-top:3px;color:#d4dcea}
.stn{position:absolute;width:226px;z-index:2}
.st-dot{display:block;width:22px;height:22px;border-radius:50%;background:#fff;border:5px solid var(--navy);box-shadow:0 0 0 3px #fff}
.st-dot.b{border-color:#5f7fb5}
.stn-body{margin-top:9px}
.stn-h{display:flex;align-items:center;gap:9px}
.stn-h .ico{width:30px;height:30px}
.stn-n{display:block;font:520 9.5px var(--mono);color:var(--muted)}
.stn h3{font-size:15.5px;line-height:1.18;font-weight:660;letter-spacing:-.018em}
.stn p{font-size:12.5px;line-height:1.38;color:var(--body);margin-top:5px;max-width:214px}
.outcome{display:inline-block;margin-top:5px;font-size:11.5px;font-weight:550;color:var(--accent)}
.terminus{position:absolute;left:950px;width:116px;height:116px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:5px;z-index:3}
.terminus svg{width:56px;height:56px;overflow:visible}.terminus b{font-size:13px;font-weight:680}
.readiness{display:flex;align-items:center;gap:12px;margin-top:6px;padding:9px 15px;border-radius:10px;background:var(--amber-soft);border:1px solid #f4e3bf;font-size:13.5px;color:#6f5017}
.readiness>span:first-child{font:600 11px var(--mono);color:var(--amber);flex:none}

/* 04 tour */
.tabs{display:flex;gap:22px;border-bottom:1px solid var(--line);flex:none}
.tabs button{position:relative;display:flex;gap:6px;align-items:baseline;padding:8px 1px 10px;font-size:13.5px;font-weight:520;color:var(--muted);transition:color .25s}
.tabs button::after{content:"";position:absolute;left:0;right:0;bottom:-1px;height:1.5px;background:var(--navy);transform:scaleX(0);transform-origin:left;transition:transform .4s var(--ease)}
.tabs button i{font:500 10.5px var(--mono);font-style:normal;color:var(--muted)}
.tabs button:hover{color:var(--ink)}
.tabs button.on{color:var(--ink)}.tabs button.on::after{transform:scaleX(1)}
.canvas{position:relative;height:536px;margin-top:14px;flex:none}
.scene{position:absolute;inset:0;display:grid;grid-template-columns:286px 1fr;gap:28px;align-items:center;opacity:0;visibility:hidden;transform:translateY(6px);transition:opacity .12s ease,visibility 0s .12s}
.scene.on{opacity:1;visibility:visible;transform:none;transition:opacity .36s ease .12s,transform .5s var(--ease) .12s,visibility 0s .12s}
.scene .tag{display:block;margin-bottom:10px}
.msg h3{font-size:32px;line-height:1.1;font-weight:720;letter-spacing:-.036em}
.msg p{font-size:15px;line-height:1.5;color:var(--body);margin-top:12px}
.msg .foot{margin-top:15px;padding-top:11px;border-top:1px solid var(--line);font-size:12px;line-height:1.5;color:var(--muted)}
.msg .foot.alt{border-top:0;padding-top:0;margin-top:8px;color:var(--accent)}
.new{font:560 10px var(--mono);color:var(--accent);border:1px solid #d5deed;border-radius:5px;padding:2px 6px;flex:none}
.dw,.pw-win{height:522px;overflow:hidden;display:flex;flex-direction:column;padding:0}
.dw-bar{display:flex;align-items:center;gap:12px;height:40px;padding:0 15px;border-bottom:1px solid var(--line);background:#fafbfd;flex:none}
.dw-bar img{height:20px}.dw-bar span{font:520 10.5px var(--mono);color:var(--muted)}
.dw-body{flex:1;min-height:0;display:flex}
.rail{position:relative;width:76px;flex:none;display:flex;flex-direction:column;padding:6px 5px;border-right:1px solid var(--line);background:#fbfcfe}
.rail-i{position:relative;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;width:100%;height:46px;flex:none;color:#4a505d;border-radius:7px}
.rail-i svg{width:18px;height:18px;flex:none}
.rail-i em{font-style:normal;font-size:9.5px;line-height:1;color:var(--muted);white-space:nowrap}
.rail-new{height:0;overflow:hidden;transition:height .45s var(--ease),opacity .3s ease .08s,visibility .3s,color .2s}
.rail-new.in{height:46px}
.rail-new.on{background:#e7edf7;color:#2d4c86}.rail-new.on em{color:#2d4c86;font-weight:560}
.rail-new:hover{background:#f0f3f9}.rail-new.on:hover{background:#e7edf7}
.rail-foot{position:relative;margin-top:auto;display:flex;justify-content:center;padding-bottom:4px}
.avatar{display:grid;place-items:center;width:30px;height:30px;border-radius:50%;background:#eef1f6;border:1px solid var(--line);font-size:12px;font-weight:560}
.avatar-pop{position:absolute;left:52px;bottom:2px;z-index:6;display:flex;align-items:center;gap:7px;height:34px;padding:0 12px;border-radius:8px;background:#fff;border:1px solid var(--line);box-shadow:var(--shadow);font-size:12.5px;font-weight:540;white-space:nowrap}
.avatar-pop svg{width:15px;height:15px;color:var(--accent)}.avatar-pop.on{background:#e7edf7;border-color:#d5deed;color:#2d4c86}.avatar-pop.on svg{color:#2d4c86}
.dw-main{position:relative;flex:1;min-width:0}
.dv{position:absolute;inset:0;padding:20px 22px;background:#fff;opacity:0;visibility:hidden;transition:opacity 0s linear .17s,visibility 0s .17s}
.dv.on{z-index:2;opacity:1;visibility:visible;transition:opacity .16s ease-out}
.dv-head{position:relative;display:flex;align-items:center;gap:13px;padding-bottom:15px;border-bottom:1px solid var(--line)}
.dv-head .ico{width:42px;height:42px;border-radius:11px}.dv-head .ico svg{width:23px;height:23px}
.dv-head div{flex:1;min-width:0}
.dv-head h4{font-size:21px;line-height:1.15;font-weight:700;letter-spacing:-.025em}
.dv-head p{font-size:13.5px;color:var(--body);margin-top:2px}
.dv-body{position:relative;margin-top:15px}
.build{display:grid;grid-template-columns:138px 1fr;gap:12px;height:352px}
.build aside{display:flex;flex-direction:column;gap:6px;padding:11px;border:1px solid var(--line);border-radius:10px;background:var(--panel)}
.build aside b{font-size:11.5px;font-weight:620;margin-bottom:3px}
.build aside span{padding:7px 9px;border-radius:6px;background:#fff;border:1px solid #edf0f6;font-size:12px}
.canvas-m{display:flex;flex-direction:column;gap:9px;padding:13px;border:1px solid var(--line);border-radius:10px}
.cm-top{display:flex;justify-content:flex-end;gap:7px;font-size:11.5px;font-weight:560;margin-bottom:8px}
.cm-top span{padding:5px 11px;border:1px solid var(--line);border-radius:99px}.cm-top .pub{background:var(--navy);border-color:var(--navy);color:#fff}
.canvas-m>i{display:block;height:14px;border-radius:5px;background:#e9edf4;margin:0 auto}.canvas-m .w70{width:70%;height:24px}.canvas-m .w45{width:45%}
.cm-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:9px;flex:1;margin-top:10px}.cm-grid u{display:block;border-radius:8px;background:var(--panel);border:1px solid #edf0f6}
.subtabs{display:flex;align-items:baseline;gap:16px;border-bottom:1px solid var(--line);font-size:12.5px;font-weight:520;color:var(--muted)}
.subtabs span{padding:0 1px 7px}.subtabs .on{color:var(--ink);box-shadow:0 1.5px 0 var(--navy)}
.subtabs small{margin-left:auto;font-size:10.5px;color:var(--muted)}
.gw{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:14px}
.gw article{display:flex;flex-direction:column;gap:7px;height:150px;padding:14px;border:1px solid var(--line);border-radius:10px}
.gw b{font-size:15px;font-weight:660}.gw span{font-size:12px;line-height:1.4;color:var(--body)}
.src-note{margin-top:12px;font-size:12px;color:var(--muted)}
.tbl{margin-top:10px;font-size:12.5px}
.th,.tr{display:grid;grid-template-columns:1.5fr .9fr 1.1fr 70px;align-items:center;gap:8px}
.th{height:30px;font:560 10px var(--mono);color:var(--muted)}
.tr{height:47px;border-top:1px solid #eff2f7;color:var(--body)}.tr b{font-weight:600;color:var(--ink)}
.st{font-size:11.5px;font-weight:560}.st.approved{color:#167a4f}.st.pending{color:var(--amber)}
.act-b{justify-self:end;padding:4px 9px;border:1px solid var(--line);border-radius:6px;font-size:11.5px;font-weight:540;color:var(--ink)}
.set-grid{display:grid;grid-template-columns:1fr 1fr;gap:11px}
.set-grid article{display:flex;flex-direction:column;gap:6px;height:165px;padding:16px;border:1px solid var(--line);border-radius:10px}
.set-grid b{font-size:15.5px;font-weight:660}.set-grid span{font-size:12.5px;line-height:1.45;color:var(--body)}
.ptop{display:flex;align-items:center;gap:12px;height:48px;padding:0 15px;border-bottom:1px solid var(--line);background:#f5f8fd;flex:none;font-size:12px}
.pbrand{display:flex;align-items:center;gap:6px;font-size:13.5px;font-weight:680;letter-spacing:-.015em}.pbrand i{display:grid;place-items:center;width:20px;height:20px;border-radius:5px;background:var(--navy);color:#fff;font-style:normal;font-size:11px}
.ptop nav{flex:1;min-width:0;display:flex;align-items:center;justify-content:center;gap:2px;color:#454b58;font-weight:520}
.ptop nav>span,.ptop nav button{padding:6px 9px;border-radius:7px;font-weight:520;color:#454b58;transition:background .2s,color .2s}
.ptop nav button:hover{background:#ebeff7}
.ptop nav .ptop-new{position:relative;max-width:0;padding-left:0;padding-right:0;overflow:hidden;white-space:nowrap;transition:max-width .45s var(--ease),padding .45s var(--ease),opacity .3s ease .08s,visibility .3s,background .2s,color .2s}
.ptop nav .ptop-new.in{max-width:84px;padding-left:9px;padding-right:9px}
.ptop nav button.on{background:#e4ebf6;color:#2d4c86}
.plog{font-weight:560}.psign{padding:6px 12px;border-radius:99px;background:var(--navy);color:#fff;font-weight:560}
.pv-stage{position:relative;flex:1;min-height:0}
.pv{position:absolute;inset:0;padding:18px 20px;background:#fff;opacity:0;visibility:hidden;transition:opacity 0s linear .17s,visibility 0s .17s}
.pv.on{z-index:2;opacity:1;visibility:visible;transition:opacity .16s ease-out}
.pv[data-v="0"]{padding:0;display:flex;flex-direction:column}
.pv[data-v="0"]{overflow:hidden}
.pv img{display:block;width:100%;height:auto;flex:none;margin-top:-5%}
.pv figcaption{position:absolute;left:0;right:0;bottom:0;padding:8px 14px;font-size:11.5px;color:var(--muted);background:#fff;border-top:1px solid var(--line)}
.pv-head{display:flex;align-items:center;gap:10px;padding-bottom:12px}
.pv-head div{flex:1;min-width:0}.pv-head h4{font-size:21px;font-weight:700;letter-spacing:-.025em}.pv-head p{font-size:13px;color:var(--body);margin-top:2px}
.pv-head small{font-size:10.5px;color:var(--muted)}
.pgrid{display:grid;grid-template-columns:1fr 1fr;gap:11px}
.pgrid article{display:flex;flex-direction:column;align-items:flex-start;height:172px;padding:15px;border:1px solid var(--line);border-radius:11px;background:#fff}
.pill{font-size:10.5px;font-weight:560;color:var(--accent);background:var(--accent-soft);border-radius:5px;padding:2px 7px;white-space:nowrap}
.pgrid b{font-size:16px;font-weight:670;letter-spacing:-.018em;margin-top:auto}.pgrid p{font-size:12.5px;line-height:1.42;color:var(--body);margin-top:4px}
.plist>div{display:flex;align-items:center;gap:12px;height:80px;padding:0 4px;border-top:1px solid #eff2f7}
.pl-m{flex:1;min-width:0}.pl-m b{display:block;font-size:14.5px;font-weight:640}.pl-m small{display:block;font-size:12px;color:var(--body);margin-top:1px}
.plist .st{width:62px;text-align:right}
.stack{position:relative;height:476px}
.stack-axis{position:absolute;left:150px;top:62px;height:300px;border-left:1px dashed #cdd6e4}
.plan-layer{position:absolute;left:0;right:0;height:136px;display:flex;align-items:center;transform:translateY(-12px);transition:opacity .34s ease,visibility .34s,transform .6s var(--ease)}
.plan-layer.in{transform:none}
.plate{width:300px;height:136px;flex:none;overflow:visible}
.lead-l{width:26px;height:1px;background:#b9c5d9;flex:none;margin-top:-22px}
.pl-t{flex:1;min-width:0;margin-top:-22px;padding-left:12px;display:grid;grid-template-columns:1fr;gap:3px}
.idx{font:520 10.5px var(--mono);color:var(--muted)}.idx i{font-style:normal;color:var(--accent);margin-left:3px}
.pl-t>div:first-of-type{display:flex;align-items:baseline;gap:10px;flex-wrap:wrap}
.pl-t h4{font-size:23px;font-weight:720;letter-spacing:-.03em}
.pl-t>div:first-of-type p{font-size:13px;color:var(--body)}.pl-t br{display:none}
.pl-c{display:grid;gap:1px;font-size:12px;color:var(--body)}
.pl-c b{font-weight:620;color:var(--ink)}
.stack-note{position:absolute;left:0;right:0;top:430px;text-align:center;font-size:12.5px;color:var(--muted)}
.aud{display:grid;gap:12px;align-content:start}
.imp{display:flex;flex-direction:column;height:199px;padding:15px 17px}
.imp .sym{display:grid;place-items:center;width:32px;height:32px;border-radius:9px;background:var(--accent-soft);color:var(--accent);font-size:18px;font-weight:500;margin-bottom:auto}
.imp .tag{font-size:10px;margin-bottom:5px}
.imp h4{font-size:18px;line-height:1.16;font-weight:700;letter-spacing:-.024em}
.imp p{font-size:12px;line-height:1.42;color:var(--body);margin-top:6px}.imp p br{display:none}

/* 05 roadmap */
.plan-product{margin-top:13px;padding:12px 16px 12px}
.plan-product header,.plan-promo header{display:flex;align-items:baseline;gap:12px}
.plan-product h3,.plan-promo h3{font-size:18px;font-weight:690;letter-spacing:-.022em}
.g-axis{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-top:9px;font-size:11.5px;color:var(--body)}
.g-axis span{padding:5px 0;border-bottom:2px solid #d9e0ec}.g-axis span:last-child{border-color:#9fb3d6}.g-axis b{color:var(--ink);font-weight:660;margin-right:5px}
.gantt{display:grid;gap:5px;margin-top:7px}
.g-row{display:grid;grid-template-columns:1fr 1fr;gap:6px}
.g-bar{display:flex;align-items:center;gap:10px;height:44px;padding:0 11px;border-radius:8px;background:var(--panel);border:1px solid #e9edf4}
.g-bar.first{grid-column:1}.g-bar.second{grid-column:2}
.g-bar.full{grid-column:1/3;background:linear-gradient(90deg,#e9eef7,#f7f9fc 88%)}
.g-bar .ico{width:27px;height:27px;background:#fff}.g-bar .ico svg{width:15px;height:15px}
.g-t{min-width:0}.g-t b{display:block;font-size:13.5px;line-height:1.2;font-weight:640;letter-spacing:-.012em}.g-t small{display:block;font-size:11.5px;line-height:1.25;color:var(--body);white-space:nowrap}
.plan-promo{margin-top:10px;padding:11px 16px 19px}
.loop{position:relative;display:grid;grid-template-columns:repeat(4,1fr);gap:20px;margin-top:9px}
.loop::after{content:"";position:absolute;left:12%;right:12%;bottom:-11px;height:9px;border:1px solid #c5d0e1;border-top:0;border-radius:0 0 9px 9px}
.loop-i{position:relative;display:grid;grid-template-columns:27px 1fr;column-gap:8px;align-items:center}
.loop-i:not(:last-child)::after{content:"→";position:absolute;right:-16px;top:3px;color:#9aa8bf;font-size:13px}
.loop-i .ico{width:27px;height:27px}.loop-i .ico svg{width:15px;height:15px}
.loop-i b{font-size:13px;line-height:1.2;font-weight:640;letter-spacing:-.012em}
.loop-i small{grid-column:1/3;margin-top:5px;font-size:11.5px;line-height:1.33;color:var(--body)}
.invite{display:flex;align-items:center;gap:18px;margin-top:10px;height:48px;padding:0 20px;border-radius:12px;background:var(--code);color:#fff;box-shadow:var(--shadow);flex:none}
.invite>span{font:560 11px var(--mono);color:#57dfa2;flex:none}
.invite p{font-size:16px;font-weight:560;letter-spacing:-.012em;flex:1}
.invite b{font-size:19px;color:#f7c01c;font-weight:500}

/* 06 performance */
.perf{display:grid;grid-template-columns:432px 1fr;gap:34px;margin-top:4px}
.perf h2{font-size:56px;line-height:1.05;font-weight:750;letter-spacing:-.045em}
.points{margin-top:18px;display:grid;gap:7px}
.point{display:flex;gap:11px;padding:10px 13px;align-items:flex-start;border-radius:11px}
.point .ico{display:grid;width:30px;height:30px;border-radius:8px;margin:1px 0 0}.point .ico svg{width:16px;height:16px}
.point b{display:block;font-size:14px;font-weight:650;letter-spacing:-.01em;color:var(--ink)}
.point .pt{display:block}.point .pd{display:block;font-size:13px;line-height:1.38;color:var(--body);margin-top:1px}
.charts{display:grid;gap:14px;align-content:start}
.chart{padding:18px 22px 20px}
.chart-head{display:flex;justify-content:space-between;align-items:flex-start}
.chart-head h3{font-size:16px;font-weight:640;letter-spacing:-.015em;padding-top:6px}
.chart-head strong{font-size:44px;line-height:1;font-weight:760;letter-spacing:-.04em;color:var(--green);font-variant-numeric:tabular-nums}
.bar-row{display:grid;grid-template-columns:56px 1fr;align-items:center;gap:10px;margin-top:10px;font-size:12.5px;color:var(--body)}
.bar{position:relative;height:30px;border-radius:7px;background:#f1f3f8}
.bar i{position:absolute;left:0;top:0;bottom:0;width:0;border-radius:7px;background:#c9d2e1}
.bar.after i{background:var(--navy)}
.bar b{position:absolute;left:11px;top:50%;transform:translateY(-50%);font-size:12.5px;font-weight:620;color:#2c3445}
.bar.after b{color:#fff}
.band{display:flex;align-items:center;gap:26px;margin-top:14px;height:92px;padding:0 26px;border-radius:15px;background:var(--code);color:#fff;box-shadow:var(--shadow-lg)}
.band .start{display:block;font:560 11px var(--mono);color:#57dfa2;margin-bottom:5px}
.band h3{font-size:25px;font-weight:710;letter-spacing:-.03em;white-space:nowrap}
.steps{flex:1;display:flex;align-items:center;justify-content:flex-end;gap:7px}
.steps .jstep{display:inline-flex;align-items:center;gap:7px;height:36px;padding:0 13px;border:1px solid var(--code-line);border-radius:9px;font-size:13px;font-weight:540;color:#e6e8ee;white-space:nowrap}
.steps i{font:500 10.5px var(--mono);font-style:normal;color:#7f8798}
.steps .arr{color:#596072;font-size:13px}

/* ---------- Round 6: less text, radar, performance ---------- */
.hero h1{font-size:60px}
.union{height:286px;margin-top:26px}
.u-link{height:176px}
.half{height:176px;padding:16px 20px}
.half header{height:34px;gap:10px}
.half header strong{font-size:17px}
.half header img{height:24px}.half header svg{width:32px;height:32px}
.strengths{margin-top:10px}
.hub{top:88px;width:84px;height:84px;margin:-42px 0 0 -42px}
.u-out{top:176px}

.why-grid{margin-top:32px}
.why-card{height:286px;padding:14px 14px 18px}
.why-card h2{margin:18px 6px 0;font-size:21px}

.metro{height:310px;margin-top:30px}
.line-tag{height:72px;justify-content:center;gap:3px;padding:8px 12px}
.line-tag h3{margin-top:0;font-size:15.5px;line-height:1.12}
.stn{width:224px}
.stn-body{display:flex;align-items:center;gap:10px;margin-top:12px}
.stn-body .ico{width:34px;height:34px}
.stn h3{font-size:16px}
.outcome{margin-top:2px;font-size:12px}
.readiness{margin-top:10px}

.msg h3{font-size:34px}
.msg p{font-size:15px;margin-top:12px}
.dw-bar{height:38px}
.dw-bar img{height:19px}
.gw article{height:190px;align-items:center;justify-content:center;gap:12px}
.gw b{font-size:17px}
.gw .ico,.set-grid .ico{width:44px;height:44px;border-radius:12px}.gw .ico svg,.set-grid .ico svg{width:24px;height:24px}
.th,.tr{grid-template-columns:1.6fr .8fr 74px}
.tr{height:66px;font-size:13.5px}.tbl{margin-top:6px}
.set-grid article{height:168px;align-items:center;justify-content:center;gap:12px}
.set-grid b{font-size:16px}
.ptop nav{gap:2px}
.pgrid article{height:188px;align-items:flex-start;justify-content:space-between;padding:17px}
.pgrid .ico{width:38px;height:38px}.pgrid b{margin-top:auto;font-size:17px}.pgrid .pill{margin-top:7px}
.plist>div{height:92px}.pl-m b{font-size:15.5px}

.plan-layer{height:136px}
.pl-t{margin-top:-22px;gap:2px}
.pl-t h4{font-size:27px}
.pl-t p{font-size:14px;line-height:1.35;color:var(--body)}
.stack-axis{top:82px}

.scene.impact{grid-template-columns:226px 500px 1fr;gap:23px;align-items:center;padding:0}
.impact-head h3{font-size:30px;line-height:1.1;font-weight:720;letter-spacing:-.034em}
.impact-head .tag{margin-bottom:9px}
.rz-legend{display:grid;gap:10px;margin-top:20px;padding-top:16px;border-top:1px solid var(--line);font-size:13.5px;color:var(--body)}
.rz-legend span{display:flex;align-items:center;gap:9px}
.rz-legend i{width:15px;height:15px;border-radius:4px}.rz-legend .b{background:#8fa5c9}.rz-legend .n{background:#1f3a6e}
.radar{position:relative;width:500px;height:500px}
.rz{display:block;width:500px;height:500px;overflow:visible}
.rz-base{opacity:0;transition:opacity .4s ease}.radar.on .rz-base{opacity:1}
.rz-grid{fill:none;stroke:#e3e8f0;stroke-width:1}
.rz-spoke{stroke:#e3e8f0;stroke-width:1}
.rz-now{fill:rgba(31,58,110,.13);stroke:#1f3a6e;stroke-width:2;stroke-linejoin:round;pointer-events:none}
.rz-before{fill:rgba(143,165,201,.62);stroke:#8fa5c9;stroke-width:2;stroke-linejoin:round;pointer-events:none}
.rz-dot{stroke:var(--bg);stroke-width:2;pointer-events:none}
.rz-dn{fill:#1f3a6e}.rz-db{fill:#8fa5c9}
.rz-hit{fill:transparent}
.rz-t{opacity:0;transition:opacity .35s ease}.radar.on .rz-t{opacity:1}
.rz-name{font:640 13.5px Inter,sans-serif;fill:var(--ink)}
.rz-val{font:560 12.5px var(--mono);fill:var(--body)}
.radar.hovering .rz-axis:not(.hot) .rz-t{opacity:.35}
.rz-axis.hot .rz-hit{fill:rgba(74,99,144,.05)}
.rd-tip{max-width:240px}.rd-tip span{line-height:1.4}
.rd-tw{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
.aud{align-content:center}
.imp{height:176px;padding:16px 17px}
.imp .sym{margin-bottom:auto}
.imp h4{font-size:19px;line-height:1.18}

.plan-product{margin-top:18px;padding:13px 16px 14px}
.plan-product header,.plan-promo header{display:block}
.g-axis{margin-top:7px;font-size:12.5px}
.gantt{gap:6px}
.g-bar{height:46px}
.g-bar b{font-size:14.5px;font-weight:640;letter-spacing:-.012em}
.plan-promo{margin-top:11px;padding:12px 16px 22px}
.loop{margin-top:10px}
.loop-i{grid-template-columns:32px 1fr;column-gap:10px}
.loop-i .ico{width:32px;height:32px}
.loop-i b{font-size:14px}
.loop-i:not(:last-child)::after{top:7px}
.invite{margin-top:11px;height:52px}

.metrics{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:24px}
.metric{padding:20px 24px 20px}
.metric header{display:flex;align-items:flex-start;justify-content:space-between;gap:12px}
.metric h3{font-size:16px;font-weight:640;letter-spacing:-.015em;padding-top:8px;color:var(--body)}
.metric strong{font-size:62px;line-height:1;font-weight:760;letter-spacing:-.05em;color:var(--ink);font-variant-numeric:tabular-nums}
.shrink{position:relative;height:16px;margin-top:20px;border-radius:8px;background:#e9edf4;overflow:hidden}
.shrink i{position:absolute;left:0;top:0;bottom:0;width:100%;border-radius:8px;background:var(--navy)}
.m-vals{display:flex;align-items:baseline;gap:8px;margin-top:11px;font-size:15px;color:var(--muted);font-variant-numeric:tabular-nums}
.m-vals b{font-weight:660;color:var(--ink)}
.benefits{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-top:16px}
.benefit{display:flex;align-items:center;gap:11px;height:56px;padding:0 16px;border:1px solid var(--line);border-radius:12px;background:#fff}
.benefit .ico{width:32px;height:32px}
.benefit b{font-size:14.5px;font-weight:620;letter-spacing:-.012em}
.band{height:86px;margin-top:16px}

/* ---------- Round 7: Venn, radar, pricing ---------- */
.hero h1{font-size:50px;line-height:1.08}
.union{position:relative;width:1072px;height:470px;margin-top:12px;flex:none;isolation:isolate}
.vc{position:absolute;left:0;top:0;width:410px;height:410px;border-radius:50%;--x:var(--ax);--s:1;transform:translate(calc(var(--x) - 205px),30px) scale(var(--s));transition:transform 1.05s cubic-bezier(.22,.8,.24,1),opacity .5s ease,visibility .5s,background-color .6s ease,border-color .6s ease,box-shadow .6s ease;mix-blend-mode:multiply}
.vc.l{--ax:286px;--bx:406px;background-color:rgba(63,110,220,.15);border:1.5px solid rgba(63,110,220,.45)}
.vc.r{--ax:786px;--bx:666px;background-color:rgba(245,184,31,.22);border:1.5px solid rgba(224,161,6,.6)}
.union.venn .vc{--x:var(--bx)}
.union.merged .vc{--x:536px;--s:1.1}
.union.merged .vc.r{opacity:0;visibility:hidden}
.union.merged .vc.l{background-color:rgba(63,110,220,.08);border-color:rgba(63,110,220,.34)}
.union.final .vc.l{background-color:rgba(63,110,220,.1);border-color:rgba(63,110,220,.42);box-shadow:0 0 0 12px rgba(63,110,220,.05),0 26px 60px rgba(31,58,110,.14)}
.vorbit{position:absolute;left:536px;top:235px;border:1px dashed rgba(63,90,150,.3);border-radius:50%;opacity:0;transform:translate(-50%,-50%) scale(.72);transition:opacity .5s ease .2s,transform .9s cubic-bezier(.22,.8,.24,1) .1s;z-index:1}
.vorbit.o1{width:192px;height:192px}.vorbit.o2{width:356px;height:356px}
.union.merged .vorbit{opacity:1;transform:translate(-50%,-50%)}
.mod{position:absolute;left:0;top:0;width:48px;height:48px;display:grid;place-items:center;border-radius:13px;background:#fff;box-shadow:0 1px 2px rgba(17,30,60,.08),0 6px 16px rgba(17,30,60,.11);--x:var(--ax);--y:var(--ay);transform:translate(calc(var(--x) - 24px),calc(var(--y) - 24px));transition:transform 1.05s cubic-bezier(.22,.8,.24,1) calc(var(--i)*14ms),opacity .3s ease,visibility .3s,color .5s ease;z-index:3}
.mod svg{width:26px;height:26px}
.mod.p{color:#2f5fd0}.mod.d{color:#b07d00}.mod.s{color:var(--navy);z-index:4}
.union.venn .mod{--x:var(--bx);--y:var(--by)}
.union.merged .mod{--x:var(--cx);--y:var(--cy)}
.union.venn .mod.dup.in{opacity:0;visibility:hidden;transition:transform 1.05s cubic-bezier(.22,.8,.24,1),opacity .2s ease .85s,visibility 0s 1.05s}
.union.final .mod{color:#274a8e}
.vlogo{position:absolute;left:0;top:0;width:48px;height:48px;display:grid;place-items:center;z-index:5;--x:var(--ax);--y:76px;--k:1;transform:translate(calc(var(--x) - 24px),calc(var(--y) - 24px)) scale(var(--k));transition:transform 1.05s cubic-bezier(.22,.8,.24,1),opacity .35s ease,visibility .35s}
.vlogo img,.vlogo svg{display:block;height:40px;width:auto;overflow:visible}.vlogo svg{width:42px;height:42px}
.vlogo.l{--ax:286px;--bx:330px}.vlogo.r{--ax:786px;--bx:742px}
.union.venn .vlogo{--x:var(--bx)}
.union.merged .vlogo{--x:536px;--y:235px}
.union.merged .vlogo.l{opacity:0;visibility:hidden}
.union.merged .vlogo.r{--k:1.25}.union.final .vlogo.r{--k:1.55}

.scene.plans-scene{display:block}
.plans-head{position:absolute;left:0;top:6px;width:346px;z-index:2}
.plans-head h3{font-size:36px;line-height:1.08;font-weight:730;letter-spacing:-.038em}
.ladder{position:absolute;inset:0;display:grid;grid-template-columns:repeat(3,1fr);gap:16px;align-items:end}
.plan-card{position:relative;display:flex;flex-direction:column;padding:20px 22px;border-radius:18px;border:1px solid var(--line);background:#fff;box-shadow:var(--shadow);overflow:hidden;transform:translateY(30px);transition:opacity .4s ease,visibility .4s,transform .75s cubic-bezier(.22,.8,.24,1)}
.plan-card.in{transform:none}
.plan-card.c0{height:356px}
.plan-card.c1{height:440px;background:linear-gradient(165deg,#f3f7ff 0,#fff 62%);border-color:#d6e1f5;box-shadow:0 2px 4px rgba(17,30,60,.05),0 18px 44px rgba(47,95,208,.13)}
.plan-card.c2{height:526px;color:#fff;border-color:#16213a;background:radial-gradient(120% 70% at 92% 0,#34507f 0,rgba(52,80,127,0) 62%),linear-gradient(170deg,#141e36 0,#0d1526 100%);box-shadow:0 4px 8px rgba(13,21,38,.2),0 28px 60px rgba(13,21,38,.32)}
.pc-top{display:flex;align-items:center;justify-content:space-between;height:40px}
.pc-level{display:flex;align-items:flex-end;gap:4px;height:22px}
.pc-level i{display:block;width:7px;border-radius:3px;background:#e2e7f0}
.pc-level i:nth-child(1){height:9px}.pc-level i:nth-child(2){height:15px}.pc-level i:nth-child(3){height:22px}
.pc-level i.on{background:#2f5fd0}
.c2 .pc-level i{background:rgba(255,255,255,.18)}.c2 .pc-level i.on{background:#f7c01c}
.pc-ic{display:grid;place-items:center;width:40px;height:40px;border-radius:12px;background:var(--accent-soft);color:#2f5fd0}
.pc-ic svg{width:22px;height:22px}
.c1 .pc-ic{background:#dfe9fb}.c2 .pc-ic{background:rgba(247,192,28,.16);color:#f7c01c}
.plan-card h4{margin-top:14px;font-size:34px;line-height:1.05;font-weight:740;letter-spacing:-.04em}
.plan-card>p{margin-top:5px;font-size:14px;line-height:1.35;color:var(--body)}
.c2>p{color:#b9c5da}
.pc-inh{align-self:flex-start;display:inline-flex;align-items:center;gap:6px;margin-top:14px;padding:5px 11px 5px 7px;border-radius:99px;background:#e8effb;color:#2c4d8f;font-size:12px;font-weight:580}
.pc-inh b{display:grid;place-items:center;width:16px;height:16px;border-radius:50%;background:#2f5fd0;color:#fff;font-size:12px;line-height:1}
.c2 .pc-inh{background:rgba(255,255,255,.1);color:#e6ebf5}.c2 .pc-inh b{background:#f7c01c;color:#141e36}
.pc-held{display:flex;flex-wrap:wrap;gap:6px;margin-top:11px}
.pc-held i{display:grid;place-items:center;width:30px;height:30px;border-radius:8px;background:#fff;color:#6d84ad;box-shadow:inset 0 0 0 1px #e1e8f4}
.pc-held svg{width:17px;height:17px}
.c2 .pc-held i{background:rgba(255,255,255,.07);color:#aebcd4;box-shadow:inset 0 0 0 1px rgba(255,255,255,.1)}
.pc-feats{display:grid;gap:7px;margin-top:auto;padding-top:14px}
.pf{display:flex;align-items:center;gap:10px;height:42px;padding:0 10px;border-radius:10px;background:#f6f8fc;font-size:14px;font-weight:570;letter-spacing:-.01em;opacity:0;transform:translateY(9px);transition:opacity .35s ease calc(var(--i)*75ms + .18s),transform .5s cubic-bezier(.22,.8,.24,1) calc(var(--i)*75ms + .18s)}
.plan-card.in .pf{opacity:1;transform:none}
.pf-i{display:grid;place-items:center;width:26px;height:26px;border-radius:7px;background:#fff;color:#2f5fd0;flex:none}
.pf-i svg{width:16px;height:16px}
.c1 .pf{background:rgba(255,255,255,.85);box-shadow:inset 0 0 0 1px #e3eaf6}
.c2 .pf{background:rgba(255,255,255,.07)}.c2 .pf-i{background:rgba(247,192,28,.14);color:#f7c01c}

.scene.impact{grid-template-columns:190px 560px 1fr;gap:18px;align-items:center}
.impact-head h3{font-size:28px}
.rz-legend{display:flex;gap:16px;margin-top:18px;padding-top:14px}
.rz-legend .b{background:linear-gradient(160deg,#ffd25e,#f0ac12)}.rz-legend .n{background:linear-gradient(135deg,#4f86f0,#23439c)}
.radar{position:relative;width:560px;height:536px}
.rz{display:block;width:560px;height:536px;overflow:visible}
.rz-band{stroke:#dfe5ef;stroke-width:1;stroke-linejoin:round}
.rz-band.b0{fill:#f4f7fc}.rz-band.b1{fill:#fff}.rz-band.b2{fill:#f4f7fc}.rz-band.b3{fill:#fff}
.rz-spoke{stroke:#dfe5ef;stroke-width:1;stroke-dasharray:3 4}
.rz-now{fill:url(#rzNowFill);stroke:url(#rzNowLine);stroke-width:3;stroke-linejoin:round;filter:drop-shadow(0 10px 18px rgba(47,95,208,.32))}
.rz-before{fill:url(#rzBeforeFill);stroke:#e0a106;stroke-width:2.5;stroke-linejoin:round;filter:drop-shadow(0 4px 8px rgba(224,161,6,.3))}
.rz-dot{fill:#fff;stroke-width:3}
.rz-dn{fill:#fff;stroke:#2f5fd0}.rz-db{fill:#fff;stroke:#e0a106}
.rz-lab{position:absolute;display:flex;align-items:center;gap:8px;white-space:nowrap;opacity:0;transition:opacity .4s ease;z-index:3}
.radar.on .rz-lab{opacity:1}
.rz-lab.top{flex-direction:row;transform:translate(-50%,-100%)}
.rz-lab.bottom{transform:translate(-50%,0)}
.rz-lab.right{transform:translate(0,-50%)}
.rz-lab.left{transform:translate(-100%,-50%);flex-direction:row-reverse;text-align:right}
.rz-lab .ico{width:32px;height:32px;border-radius:9px;background:#fff;color:#2f5fd0;box-shadow:0 1px 2px rgba(17,30,60,.08),0 4px 12px rgba(17,30,60,.1)}
.rz-lab .ico svg{width:18px;height:18px}
.rz-tx{display:block}
.rz-lab .rz-name{display:block;font:640 13px Inter,sans-serif;color:var(--ink);fill:none;letter-spacing:-.01em}
.rz-lab .rz-val{display:block;margin-top:1px;font:540 11.5px var(--mono);color:var(--body)}
.rz-gain{font-style:normal;font-size:11px;font-weight:680;color:#23439c;background:#e6eefc;border-radius:99px;padding:2px 7px}
.radar.hovering .rz-lab:not(.hot){opacity:.38}
.rz-axis.hot .rz-hit{fill:rgba(47,95,208,.05)}
.imp{height:186px}

/* ---------- Round 8: logos outside the Venn, cleaner radar ---------- */
.vlogo{width:60px;height:60px;--y:235px;transform:translate(calc(var(--x) - 30px),calc(var(--y) - 30px)) scale(var(--k))}
.vlogo img{height:52px}.vlogo svg{width:56px;height:56px}
.vlogo.l{--ax:38px;--bx:150px}.vlogo.r{--ax:1034px;--bx:922px}
.union.merged .vlogo.r{--k:1}.union.final .vlogo.r{--k:1.25}

.rz-band,.rz-band.b0,.rz-band.b1,.rz-band.b2,.rz-band.b3{fill:none;stroke:#e4e9f1}
.rz-band.b0{stroke:#d3dbe7}
.rz-spoke{stroke:#e4e9f1;stroke-dasharray:none}
.rz-now{fill:url(#rzHatch);stroke:#1f3a6e;stroke-width:2.25;filter:none}
.rz-before{fill:#d6dee9;stroke:#7f8ea6;stroke-width:1.75;filter:none}
.rz-dn{fill:#1f3a6e;stroke:var(--bg);stroke-width:2.5}
.rz-db{fill:#7f8ea6;stroke:var(--bg);stroke-width:2}
.rz-lab{gap:0}
.rz-lab.top,.rz-lab.bottom{text-align:center}
.rz-lab .rz-name{font:620 13.5px Inter,sans-serif}
.rz-lab .rz-val{margin-top:3px;font:500 13px Inter,sans-serif;font-variant-numeric:tabular-nums;color:var(--muted)}
.rz-val i{font-style:normal;margin:0 2px;color:#aab4c4}
.rz-val b{font-weight:720;color:var(--ink)}
.rz-legend .b{background:#d6dee9;box-shadow:inset 0 0 0 1.5px #7f8ea6}
.rz-legend .n{background:repeating-linear-gradient(135deg,#1f3a6e 0 1.5px,#eef2f8 1.5px 4.5px);box-shadow:inset 0 0 0 1.5px #1f3a6e}
.rz-axis.hot .rz-hit{fill:rgba(31,58,110,.04)}

/* ---------- Dialogs ---------- */
#help{position:fixed;inset:0;z-index:80;display:none;place-items:center;background:rgba(15,23,41,.28);backdrop-filter:blur(3px)}
#help.on{display:grid}
.help-card{width:min(480px,calc(100vw - 32px));max-height:calc(100dvh - 32px);overflow:auto;padding:24px 26px;background:#fff;border-radius:16px;box-shadow:var(--shadow-lg)}
.help-card h2{font-size:20px;font-weight:700;letter-spacing:-.022em;margin-bottom:12px}
.help-card dl{display:grid;grid-template-columns:auto 1fr;gap:8px 16px;margin:0;font-size:14px;color:var(--body);align-items:center}
.help-card dd{margin:0}.help-card dt{display:flex;gap:4px}
.help-card kbd{border-color:var(--line);background:var(--panel);color:var(--ink);height:24px;min-width:24px}
.popup{position:fixed;left:50%;bottom:20px;z-index:75;transform:translateX(-50%);display:none;padding:10px 16px;border-radius:10px;background:var(--amber-soft);border:1px solid #f4e3bf;color:#6f5017;font-size:13px}

/* ---------- Narrow screens: a normal scrolling document ---------- */
@media (max-width:860px){
  :root{--toc:min(300px,84vw)}
  #app,#app.toc-closed{grid-template-columns:minmax(0,1fr)}
  #bar{padding:0 8px;gap:2px}.crumbs,.seg,.status,.spacer,#notes,#full,#help-btn,#pause,#replay{display:none}.ctrl{margin-left:auto;gap:2px}.logo{margin:0 4px}.logo img{height:22px}.primary{height:36px;padding:0 13px;margin-left:2px;font-size:13px}.icon{width:32px;height:32px}
  #toc{position:fixed;left:0;top:var(--barh);bottom:0;width:var(--toc);transform:translateX(-102%);transition:transform .3s var(--ease);box-shadow:var(--shadow-lg);background:#fff;z-index:40}
  #app.toc-open #toc{transform:none}
  #main{grid-column:1;overflow-y:auto;overflow-x:hidden}
  #gridlines{position:fixed}#main::after{display:none}
  #stage{position:relative;width:100%;height:auto;transform:none!important}
  #camera{position:relative;transform:none!important}
  .page{position:relative;display:none;justify-content:flex-start;top:auto!important;width:100%;height:auto;padding:22px 16px 60px}
  .page.current{display:flex}
  .doc-foot{left:16px;right:16px;grid-template-columns:1fr auto}.doc-foot .chapter{display:none}
  .doc-title,.hero h1,.perf h2{font-size:36px}.lead,.hero .lead{font-size:16px}
  .head-row{display:block}.tabs{margin-top:14px;gap:16px;overflow-x:auto}.tabs button{white-space:nowrap}
  .union{width:1072px;height:470px;margin-top:16px;transform:scale(var(--u,.33));transform-origin:0 0;margin-bottom:calc(470px * (var(--u,.33) - 1))}
  .why-grid,.perf,.metrics,.benefits{grid-template-columns:1fr}.why-card{height:auto}.mini{height:170px}.metric strong{font-size:46px}
  .metro{width:100%;height:auto;display:flex;flex-direction:column;gap:12px}.tracks{display:none}
  .line-tag{position:relative;top:auto!important;width:100%;height:auto}.line-tag h3{margin-top:10px}
  .metro{height:auto;margin-top:18px}.line-tag{height:auto}
  .stn{position:relative;left:auto!important;top:auto!important;width:100%;padding:12px 14px;border:1px solid var(--line);border-radius:12px;background:#fff}.st-dot{display:none}.stn-body{margin:0}.stn p{max-width:none}
  .terminus{position:relative;left:auto;top:auto!important;width:100%;height:auto;flex-direction:row;padding:12px}.terminus svg{width:32px;height:32px}
  .readiness{align-items:flex-start;flex-direction:column;gap:3px}
  .canvas{height:auto}.scene{position:relative;display:none;grid-template-columns:minmax(0,1fr);gap:18px}.scene.on{display:grid}.impact.on{display:grid}
  .msg h3{font-size:28px}
  .dw,.pw-win{height:auto}.dw-body{flex-direction:column}
  .rail{width:100%;flex-direction:row;flex-wrap:wrap;border-right:0;border-bottom:1px solid var(--line)}.rail-i{width:25%}.rail-new{height:46px;width:0}.rail-new.in{width:25%}.rail-foot{display:none}
  .dv,.pv{position:relative;display:none;inset:auto;padding:14px}.dv.on,.pv.on{display:block}.pv[data-v="0"]{padding:0}.pv[data-v="0"].on{display:flex}.pv figcaption{position:static}
  .build{grid-template-columns:1fr;height:auto}.canvas-m{min-height:150px}.gw,.pgrid,.set-grid{grid-template-columns:1fr}.gw article,.pgrid article,.set-grid article{height:auto;min-height:100px}.pgrid b{margin-top:10px}
  .th,.tr{grid-template-columns:1.4fr .9fr 66px}.th span:nth-child(3),.tr span:nth-child(3){display:none}
  .ptop{height:auto;flex-wrap:wrap;padding:8px 10px;gap:6px}.ptop nav{order:3;flex-basis:100%;justify-content:flex-start;flex-wrap:wrap;gap:6px 12px}.plog{margin-left:auto}
  .plist>div{height:auto;padding:10px 2px;flex-wrap:wrap}
  .scene.plans-scene{display:none}.scene.plans-scene.on{display:block}.plans-head{position:static;width:auto;margin-bottom:14px}.ladder{position:static;grid-template-columns:minmax(0,1fr);align-items:stretch}.plan-card.c0,.plan-card.c1,.plan-card.c2{height:auto}.pc-feats{margin-top:12px}
  .stack{height:auto;display:flex;flex-direction:column-reverse;gap:10px}.stack-axis{display:none}.plan-layer{position:relative;top:auto!important;height:auto;flex-direction:column;align-items:stretch;padding:12px;border:1px solid var(--line);border-radius:12px;background:#fff;transform:none}.plate,.lead-l{display:none}.pl-t{margin:0;padding:0}.stack-note{position:relative}
  .scene.impact{grid-template-columns:minmax(0,1fr)}.radar,.rz{width:100%;height:auto}.rz-lab .ico,.rz-gain{display:none}.rz-lab .rz-name{font-size:10.5px}.rz-lab .rz-val{font-size:10px}.radar{aspect-ratio:560/536}.imp{height:auto;min-height:180px}.imp .sym{margin-bottom:14px}
  .g-axis,.g-row{grid-template-columns:1fr}.g-bar,.g-bar.first,.g-bar.second,.g-bar.full{grid-column:1;height:auto;padding:9px 11px}.g-t small{white-space:normal}.plan-product header,.plan-promo header{display:block}
  .loop{grid-template-columns:1fr;gap:12px}.loop::after,.loop-i::after{display:none!important}
  .invite{height:auto;padding:14px 16px;flex-wrap:wrap;gap:6px}
  .band{height:auto;display:block;padding:18px}.band h3{white-space:normal}.steps{flex-wrap:wrap;justify-content:flex-start;margin-top:12px}.steps .arr{display:none}
  .cover-doc{font-size:34px}.cover-doc::after{height:34px}.cover-sub{padding:0 20px}
}

@media (prefers-reduced-motion:reduce){
  #caret{display:none!important}
  *,*::before,*::after{animation-duration:.001ms!important;animation-iteration-count:1!important;transition-duration:.001ms!important}
}

@media print{
  @page{size:1200px 760px;margin:0}
  html,body{height:auto;overflow:visible;background:#fff}
  #bar,#toc,#cover,#caret,#help,.popup,#gridlines{display:none!important}
  #app{display:block;height:auto}#main{overflow:visible}#main::after{display:none}
  #stage,#camera{position:static;transform:none!important;width:auto;height:auto}
  .page{position:relative!important;display:block!important;top:auto!important;height:760px!important;padding-top:44px;opacity:1!important;visibility:visible!important;overflow:hidden;break-inside:avoid;break-after:page}
  .page:last-child{break-after:auto}
  .page[data-has-tabs]{height:auto!important;overflow:visible;break-inside:auto;padding-bottom:60px}
  .sk{display:none!important}
  .lu,.lu>*,.dr,.chart-head strong{opacity:1!important;visibility:visible!important;transform:none!important}
  .dr{stroke-dashoffset:0!important}.bar i{width:var(--w)!important}
  .tw-off{visibility:visible!important}
  .canvas,.dw,.pw-win,.dw-main,.pv-stage{height:auto}
  .dv,.pv{position:relative!important;opacity:1!important;visibility:visible!important;break-inside:avoid}
  .rail-new,.ptop-new{height:auto;max-width:none}
  .scene{position:relative;opacity:1!important;visibility:visible!important;transform:none!important;break-inside:avoid;margin-bottom:24px}
  .tabs{display:none}
  .union.dissolve .u-card{display:none}
}


html:not(.ready) #app{visibility:hidden}
</style>
</head>
<body>
<div id="app">
<header id="bar">
  <button class="icon" id="tocToggle" aria-label="Toggle table of contents" title="Table of contents (T)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="4" width="18" height="16" rx="2.5"/><path d="M9 4v16"/></svg></button>
  <span class="logo"><img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMTAiIGhlaWdodD0iNTYiIHZpZXdCb3g9IjAgMCAyMTAgNTYiIHN0eWxlPSJjb2xvcjojNzE4NWE5Ij48ZyBmaWxsPSJjdXJyZW50Q29sb3IiPjxjaXJjbGUgY3g9IjI0LjA4IiBjeT0iMjguMCIgcj0iMTUuMTIwMDAwMDAwMDAwMDAxIiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIzLjA4Ii8+PGVsbGlwc2UgY3g9IjI0LjA4IiBjeT0iMjguMCIgcng9IjIyLjQwMDAwMDAwMDAwMDAwMiIgcnk9IjcuODQwMDAwMDAwMDAwMDAxIiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIxLjk2MDAwMDAwMDAwMDAwMDIiIHRyYW5zZm9ybT0icm90YXRlKC0zNSAyNC4wOCAyOC4wKSIvPjxjaXJjbGUgY3g9IjQwLjg3OTk5OTk5OTk5OTk5NSIgY3k9IjE2LjI0IiByPSIzLjY0Ii8+PC9nPjx0ZXh0IHg9IjU4LjI0IiB5PSI0MC4zMiIgZmlsbD0iY3VycmVudENvbG9yIiBmb250LWZhbWlseT0iQXJpYWwsc2Fucy1zZXJpZiIgZm9udC1zaXplPSI0MC4zMiIgZm9udC13ZWlnaHQ9IjYwMCI+Tm90ZWZseTwvdGV4dD48L3N2Zz4=" alt="Notefly"></span>
  <nav class="crumbs" aria-label="Breadcrumb"><span>Product journey</span><i>/</i><b id="crumb"></b></nav>
  <span class="spacer"></span>
  <div class="status" id="status" role="status"><span class="dot"></span><span id="statusText">Ready to write</span></div>
  <div class="ctrl">
    <button class="seg" id="mode" data-mode="auto" title="Auto writes the whole section. Step pauses at each moment (M)" aria-label="Toggle auto or step writing"><span>Auto</span><span>Step</span></button>
    <button class="icon" id="pause" aria-label="Pause writing" title="Pause or resume (P)"><span id="pauseIcon" style="display:contents"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M8 5v14M16 5v14"/></svg></span><span id="playIcon" style="display:contents"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m7 4 13 8-13 8Z"/></svg></span></button>
    <button class="icon" id="skip" aria-label="Finish this section now" title="Finish this section now (S)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m5 4 10 8-10 8ZM19 5v14"/></svg></button>
    <button class="icon" id="replay" aria-label="Replay this section" title="Replay this section (R)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 12a9 9 0 1 0 3-6.7L3 8"/><path d="M3 3v5h5"/></svg></button>
    <button class="icon" id="notes" aria-label="Open presenter notes" title="Presenter notes (N)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M6 3h9l4 4v14H6Z"/><path d="M9 11h7M9 15h7"/></svg></button>
    <button class="icon" id="full" aria-label="Toggle fullscreen" title="Fullscreen (F)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5"/></svg></button>
    <button class="icon" id="help-btn" aria-label="Keyboard shortcuts" title="Shortcuts (?)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M9.5 9.5a2.5 2.5 0 0 1 4.8 1c0 1.700-2.300 2-2.300 3.500M12 17.200v.1"/></svg></button>
    <button class="icon" id="prev" aria-label="Previous moment" title="Previous (←)"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M19 12H5m6-6-6 6 6 6"/></svg></button>
    <button class="primary" id="next"><span id="nextLabel">Start writing</span><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14m-6-6 6 6-6 6"/></svg></button>
  </div>
</header>
<aside id="toc" aria-label="Table of contents"><div class="toc-in">
  <div class="toc-head"><span>On this page</span><span id="tocCount">0 / 6</span></div>
  <div class="toc-track"><i id="tocBar"></i></div>
  <div id="tocScroll"><p class="toc-empty" id="tocEmpty">Sections appear here as Notefly finishes writing them.</p><ol id="tocList"></ol></div>
  <div class="toc-foot"><img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMTAiIGhlaWdodD0iNTYiIHZpZXdCb3g9IjAgMCAyMTAgNTYiIHN0eWxlPSJjb2xvcjojNzE4NWE5Ij48ZyBmaWxsPSJjdXJyZW50Q29sb3IiPjxjaXJjbGUgY3g9IjI0LjA4IiBjeT0iMjguMCIgcj0iMTUuMTIwMDAwMDAwMDAwMDAxIiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIzLjA4Ii8+PGVsbGlwc2UgY3g9IjI0LjA4IiBjeT0iMjguMCIgcng9IjIyLjQwMDAwMDAwMDAwMDAwMiIgcnk9IjcuODQwMDAwMDAwMDAwMDAxIiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIxLjk2MDAwMDAwMDAwMDAwMDIiIHRyYW5zZm9ybT0icm90YXRlKC0zNSAyNC4wOCAyOC4wKSIvPjxjaXJjbGUgY3g9IjQwLjg3OTk5OTk5OTk5OTk5NSIgY3k9IjE2LjI0IiByPSIzLjY0Ii8+PC9nPjx0ZXh0IHg9IjU4LjI0IiB5PSI0MC4zMiIgZmlsbD0iY3VycmVudENvbG9yIiBmb250LWZhbWlseT0iQXJpYWwsc2Fucy1zZXJpZiIgZm9udC1zaXplPSI0MC4zMiIgZm9udC13ZWlnaHQ9IjYwMCI+THVtYWlvPC90ZXh0Pjwvc3ZnPg==" alt="Lumaio"><span>An Lumaio product</span></div>
</div></aside>
<main id="main" aria-label="Notefly product presentation">
  <div id="gridlines"></div>
  <div id="stage"><div id="camera"><article class="page" data-title="One connected experience" data-minutes="2:30" aria-labelledby="t1">
<div class="hero">
  <p class="eyebrow" data-p="type">One connected experience</p>
  <h1 id="t1" data-p="type">Everything comes together <em>in Notefly.</em></h1>
</div>
<div class="union" id="union" role="img" aria-label="A Venn diagram of Developer Portal and Notefly modules. Guides, References and Users are shared. The two circles then merge into one Notefly circle containing every module.">
  <span class="vorbit o1" aria-hidden="true"></span><span class="vorbit o2" aria-hidden="true"></span>
  <span class="vc l" data-b="0" data-p="block"></span>
  <span class="vc r" data-b="0" data-p="block"></span>
  <span class="vlogo l" data-b="0" data-p="block"><img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMTAiIGhlaWdodD0iNTYiIHZpZXdCb3g9IjAgMCAyMTAgNTYiIHN0eWxlPSJjb2xvcjojNzE4NWE5Ij48ZyBmaWxsPSJjdXJyZW50Q29sb3IiPjxjaXJjbGUgY3g9IjI0LjA4IiBjeT0iMjguMCIgcj0iMTUuMTIwMDAwMDAwMDAwMDAxIiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIzLjA4Ii8+PGVsbGlwc2UgY3g9IjI0LjA4IiBjeT0iMjguMCIgcng9IjIyLjQwMDAwMDAwMDAwMDAwMiIgcnk9IjcuODQwMDAwMDAwMDAwMDAxIiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIxLjk2MDAwMDAwMDAwMDAwMDIiIHRyYW5zZm9ybT0icm90YXRlKC0zNSAyNC4wOCAyOC4wKSIvPjxjaXJjbGUgY3g9IjQwLjg3OTk5OTk5OTk5OTk5NSIgY3k9IjE2LjI0IiByPSIzLjY0Ii8+PC9nPjx0ZXh0IHg9IjU4LjI0IiB5PSI0MC4zMiIgZmlsbD0iY3VycmVudENvbG9yIiBmb250LWZhbWlseT0iQXJpYWwsc2Fucy1zZXJpZiIgZm9udC1zaXplPSI0MC4zMiIgZm9udC13ZWlnaHQ9IjYwMCI+THVtYWlvPC90ZXh0Pjwvc3ZnPg==" alt=""></span>
  <span class="vlogo r" data-b="0" data-p="block"><svg viewBox="0 0 370 370" aria-hidden="true"><g fill="currentColor"><circle cx="159.1" cy="185.0" r="99.9" fill="none" stroke="currentColor" stroke-width="20.35"/><ellipse cx="159.1" cy="185.0" rx="148.0" ry="51.800000000000004" fill="none" stroke="currentColor" stroke-width="12.950000000000001" transform="rotate(-35 159.1 185.0)"/><circle cx="270.09999999999997" cy="107.3" r="24.05"/></g></svg></span>
  <span class="mod p" data-b="0" data-p="block" title="Gateways" style="--i:0;--ax:181px;--ay:143px;--bx:270px;--by:143px;--cx:536.0px;--cy:57.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M76,124l56,56-29,29a24,24,0,0,1-33.94,0L47,186.91A24,24,0,0,1,47,153ZM209,69.09,186.91,47A24,24,0,0,0,153,47L124,76l56,56,29-29A24,24,0,0,0,209,69.09Z" opacity=".2"/><path d="M149.66,138.34a8,8,0,0,0-11.32,0L120,156.69,99.31,136l18.35-18.34a8,8,0,0,0-11.32-11.32L88,124.69,69.66,106.34a8,8,0,0,0-11.32,11.32L64.69,124,41.37,147.31a32,32,0,0,0,0,45.26l5.38,5.37-28.41,28.4a8,8,0,0,0,11.32,11.32l28.4-28.41,5.37,5.38a32,32,0,0,0,45.26,0L132,191.31l6.34,6.35a8,8,0,0,0,11.32-11.32L131.31,168l18.35-18.34A8,8,0,0,0,149.66,138.34Zm-52.29,65a16,16,0,0,1-22.62,0L52.69,181.25a16,16,0,0,1,0-22.62L76,135.31,120.69,180Zm140.29-185a8,8,0,0,0-11.32,0l-28.4,28.41-5.37-5.38a32.05,32.05,0,0,0-45.26,0L124,64.69l-6.34-6.35a8,8,0,0,0-11.32,11.32l80,80a8,8,0,0,0,11.32-11.32L191.31,132l23.32-23.31a32,32,0,0,0,0-45.26l-5.38-5.37,28.41-28.4A8,8,0,0,0,237.66,18.34Zm-34.35,79L180,120.69,135.31,76l23.32-23.31a16,16,0,0,1,22.62,0l22.06,22A16,16,0,0,1,203.31,97.37Z"/></svg></span><span class="mod p" data-b="0" data-p="block" title="API products" style="--i:1;--ax:181px;--ay:235px;--bx:270px;--by:235px;--cx:650.4px;--cy:98.6px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.18a8,8,0,0,1-4.16-7V80.18a8,8,0,0,1,.7-3.25Z" opacity=".2"/><path d="M223.68,66.15,135.68,18a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32l80.34,44-29.77,16.3-80.35-44ZM128,120,47.66,76l33.9-18.56,80.34,44ZM40,90l80,43.78v85.79L40,175.82Zm176,85.78h0l-80,43.79V133.82l32-17.51V152a8,8,0,0,0,16,0V107.55L216,90v85.77Z"/></svg></span><span class="mod p" data-b="0" data-p="block" title="Packages" style="--i:2;--ax:181px;--ay:327px;--bx:270px;--by:327px;--cx:711.3px;--cy:204.1px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M192,88V200a8,8,0,0,1-8,8H40a8,8,0,0,1-8-8V88a8,8,0,0,1,8-8H184A8,8,0,0,1,192,88Z" opacity=".2"/><path d="M184,72H40A16,16,0,0,0,24,88V200a16,16,0,0,0,16,16H184a16,16,0,0,0,16-16V88A16,16,0,0,0,184,72Zm0,128H40V88H184V200ZM232,56V176a8,8,0,0,1-16,0V56H64a8,8,0,0,1,0-16H216A16,16,0,0,1,232,56Z"/></svg></span><span class="mod p" data-b="0" data-p="block" title="Apps" style="--i:3;--ax:286px;--ay:143px;--bx:375px;--by:143px;--cx:690.2px;--cy:324.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M64,64l40,120H24ZM200,76a44,44,0,1,0-44,44A44,44,0,0,0,200,76Zm-64,76v56h88V152Z" opacity=".2"/><path d="M224,144H136a8,8,0,0,0-8,8v56a8,8,0,0,0,8,8h88a8,8,0,0,0,8-8V152A8,8,0,0,0,224,144Zm-8,56H144V160h72ZM71.59,61.47a8,8,0,0,0-15.18,0l-40,120A8,8,0,0,0,24,192h80a8,8,0,0,0,7.59-10.53ZM35.1,176,64,89.3,92.9,176ZM208,76a52,52,0,1,0-52,52A52.06,52.06,0,0,0,208,76Zm-88,0a36,36,0,1,1,36,36A36,36,0,0,1,120,76Z"/></svg></span><span class="mod p" data-b="0" data-p="block" title="App approvals" style="--i:4;--ax:286px;--ay:235px;--bx:375px;--by:235px;--cx:596.9px;--cy:402.3px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,128c0,12.51-17.82,21.95-22.68,33.69-4.68,11.32,1.42,30.65-7.78,39.85s-28.53,3.1-39.85,7.78C150,214.18,140.5,232,128,232s-22-17.82-33.69-22.68c-11.32-4.68-30.65,1.42-39.85-7.78s-3.1-28.53-7.78-39.85C41.82,150,24,140.5,24,128s17.82-22,22.68-33.69C51.36,83,45.26,63.66,54.46,54.46S83,51.36,94.31,46.68C106.05,41.82,115.5,24,128,24S150,41.82,161.69,46.68c11.32,4.68,30.65-1.42,39.85,7.78s3.1,28.53,7.78,39.85C214.18,106.05,232,115.5,232,128Z" opacity=".2"/><path d="M225.86,102.82c-3.77-3.94-7.67-8-9.14-11.57-1.36-3.27-1.44-8.69-1.52-13.94-.15-9.76-.31-20.82-8-28.51s-18.75-7.85-28.51-8c-5.25-.08-10.67-.16-13.94-1.52-3.56-1.47-7.63-5.37-11.57-9.14C146.28,23.51,138.44,16,128,16s-18.27,7.51-25.18,14.14c-3.94,3.77-8,7.67-11.57,9.14C88,40.64,82.56,40.72,77.31,40.8c-9.76.15-20.82.31-28.51,8S41,67.55,40.8,77.31c-.08,5.25-.16,10.67-1.52,13.94-1.47,3.56-5.37,7.63-9.14,11.57C23.51,109.72,16,117.56,16,128s7.51,18.27,14.14,25.18c3.77,3.94,7.67,8,9.14,11.57,1.36,3.27,1.44,8.69,1.52,13.94.15,9.76.31,20.82,8,28.51s18.75,7.85,28.51,8c5.25.08,10.67.16,13.94,1.52,3.56,1.47,7.63,5.37,11.57,9.14C109.72,232.49,117.56,240,128,240s18.27-7.51,25.18-14.14c3.94-3.77,8-7.67,11.57-9.14,3.27-1.36,8.69-1.44,13.94-1.52,9.76-.15,20.82-.31,28.51-8s7.85-18.75,8-28.51c.08-5.25.16-10.67,1.52-13.94,1.47-3.56,5.37-7.63,9.14-11.57C232.49,146.28,240,138.44,240,128S232.49,109.73,225.86,102.82Zm-11.55,39.29c-4.79,5-9.75,10.17-12.38,16.52-2.52,6.1-2.63,13.07-2.73,19.82-.1,7-.21,14.33-3.32,17.43s-10.39,3.22-17.43,3.32c-6.75.1-13.72.21-19.82,2.73-6.35,2.63-11.52,7.59-16.52,12.38S132,224,128,224s-9.15-4.92-14.11-9.69-10.17-9.75-16.52-12.38c-6.1-2.52-13.07-2.63-19.82-2.73-7-.1-14.33-.21-17.43-3.32s-3.22-10.39-3.32-17.43c-.1-6.75-.21-13.72-2.73-19.82-2.63-6.35-7.59-11.52-12.38-16.52S32,132,32,128s4.92-9.15,9.69-14.11,9.75-10.17,12.38-16.52c2.52-6.1,2.63-13.07,2.73-19.82.1-7,.21-14.33,3.32-17.43S70.51,56.9,77.55,56.8c6.75-.1,13.72-.21,19.82-2.73,6.35-2.63,11.52-7.59,16.52-12.38S124,32,128,32s9.15,4.92,14.11,9.69,10.17,9.75,16.52,12.38c6.1,2.52,13.07,2.63,19.82,2.73,7,.1,14.33.21,17.43,3.32s3.22,10.39,3.32,17.43c.1,6.75.21,13.72,2.73,19.82,2.63,6.35,7.59,11.52,12.38,16.52S224,124,224,128,219.08,137.15,214.31,142.11ZM173.66,98.34a8,8,0,0,1,0,11.32l-56,56a8,8,0,0,1-11.32,0l-24-24a8,8,0,0,1,11.32-11.32L112,148.69l50.34-50.35A8,8,0,0,1,173.66,98.34Z"/></svg></span><span class="mod p" data-b="0" data-p="block" title="Invoices" style="--i:5;--ax:286px;--ay:327px;--bx:375px;--by:327px;--cx:475.1px;--cy:402.3px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,56V208l-32-16-32,16-32-16L96,208,64,192,32,208V56a8,8,0,0,1,8-8H216A8,8,0,0,1,224,56Z" opacity=".2"/><path d="M72,104a8,8,0,0,1,8-8h96a8,8,0,0,1,0,16H80A8,8,0,0,1,72,104Zm8,40h96a8,8,0,0,0,0-16H80a8,8,0,0,0,0,16ZM232,56V208a8,8,0,0,1-11.58,7.15L192,200.94l-28.42,14.21a8,8,0,0,1-7.16,0L128,200.94,99.58,215.15a8,8,0,0,1-7.16,0L64,200.94,35.58,215.15A8,8,0,0,1,24,208V56A16,16,0,0,1,40,40H216A16,16,0,0,1,232,56Zm-16,0H40V195.06l20.42-10.22a8,8,0,0,1,7.16,0L96,199.06l28.42-14.22a8,8,0,0,1,7.16,0L160,199.06l28.42-14.22a8,8,0,0,1,7.16,0L216,195.06Z"/></svg></span><span class="mod s" data-b="0" data-p="block" title="Guides" style="--i:6;--ax:391px;--ay:143px;--bx:536px;--by:143px;--cx:536.0px;--cy:139.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,56V200H160a32,32,0,0,0-32,32,32,32,0,0,0-32-32H24V56H96a32,32,0,0,1,32,32,32,32,0,0,1,32-32Z" opacity=".2"/><path d="M232,48H160a40,40,0,0,0-32,16A40,40,0,0,0,96,48H24a8,8,0,0,0-8,8V200a8,8,0,0,0,8,8H96a24,24,0,0,1,24,24,8,8,0,0,0,16,0,24,24,0,0,1,24-24h72a8,8,0,0,0,8-8V56A8,8,0,0,0,232,48ZM96,192H32V64H96a24,24,0,0,1,24,24V200A39.81,39.81,0,0,0,96,192Zm128,0H160a39.81,39.81,0,0,0-24,8V88a24,24,0,0,1,24-24h64Z"/></svg></span><span class="mod s" data-b="0" data-p="block" title="References" style="--i:7;--ax:391px;--ay:235px;--bx:536px;--by:235px;--cx:619.1px;--cy:283.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M240,128c-64,0,0,88-64,88H80c-64,0,0-88-64-88,64,0,0-88,64-88h96C240,40,176,128,240,128Z" opacity=".2"/><path d="M43.18,128a29.78,29.78,0,0,1,8,10.26c4.8,9.9,4.8,22,4.8,33.74,0,24.31,1,36,24,36a8,8,0,0,1,0,16c-17.48,0-29.32-6.14-35.2-18.26-4.8-9.9-4.8-22-4.8-33.74,0-24.31-1-36-24-36a8,8,0,0,1,0-16c23,0,24-11.69,24-36,0-11.72,0-23.84,4.8-33.74C50.68,38.14,62.52,32,80,32a8,8,0,0,1,0,16C57,48,56,59.69,56,84c0,11.72,0,23.84-4.8,33.74A29.78,29.78,0,0,1,43.18,128ZM240,120c-23,0-24-11.69-24-36,0-11.72,0-23.84-4.8-33.74C205.32,38.14,193.48,32,176,32a8,8,0,0,0,0,16c23,0,24,11.69,24,36,0,11.72,0,23.84,4.8,33.74a29.78,29.78,0,0,0,8,10.26,29.78,29.78,0,0,0-8,10.26c-4.8,9.9-4.8,22-4.8,33.74,0,24.31-1,36-24,36a8,8,0,0,0,0,16c17.48,0,29.32-6.14,35.2-18.26,4.8-9.9,4.8-22,4.8-33.74,0-24.31,1-36,24-36a8,8,0,0,0,0-16Z"/></svg></span><span class="mod s" data-b="0" data-p="block" title="Users" style="--i:8;--ax:391px;--ay:327px;--bx:536px;--by:327px;--cx:452.9px;--cy:283.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M136,108A52,52,0,1,1,84,56,52,52,0,0,1,136,108Z" opacity=".2"/><path d="M117.25,157.92a60,60,0,1,0-66.5,0A95.83,95.83,0,0,0,3.53,195.63a8,8,0,1,0,13.4,8.74,80,80,0,0,1,134.14,0,8,8,0,0,0,13.4-8.74A95.83,95.83,0,0,0,117.25,157.92ZM40,108a44,44,0,1,1,44,44A44.05,44.05,0,0,1,40,108Zm210.14,98.7a8,8,0,0,1-11.07-2.33A79.83,79.83,0,0,0,172,168a8,8,0,0,1,0-16,44,44,0,1,0-16.34-84.87,8,8,0,1,1-5.94-14.85,60,60,0,0,1,55.53,105.64,95.83,95.83,0,0,1,47.22,37.71A8,8,0,0,1,250.14,206.7Z"/></svg></span><span class="mod s dup" data-b="0" data-p="block" title="Guides" style="--i:9;--ax:681px;--ay:143px;--bx:536px;--by:143px;--cx:536.0px;--cy:139.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,56V200H160a32,32,0,0,0-32,32,32,32,0,0,0-32-32H24V56H96a32,32,0,0,1,32,32,32,32,0,0,1,32-32Z" opacity=".2"/><path d="M232,48H160a40,40,0,0,0-32,16A40,40,0,0,0,96,48H24a8,8,0,0,0-8,8V200a8,8,0,0,0,8,8H96a24,24,0,0,1,24,24,8,8,0,0,0,16,0,24,24,0,0,1,24-24h72a8,8,0,0,0,8-8V56A8,8,0,0,0,232,48ZM96,192H32V64H96a24,24,0,0,1,24,24V200A39.81,39.81,0,0,0,96,192Zm128,0H160a39.81,39.81,0,0,0-24,8V88a24,24,0,0,1,24-24h64Z"/></svg></span><span class="mod s dup" data-b="0" data-p="block" title="References" style="--i:10;--ax:681px;--ay:235px;--bx:536px;--by:235px;--cx:619.1px;--cy:283.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M240,128c-64,0,0,88-64,88H80c-64,0,0-88-64-88,64,0,0-88,64-88h96C240,40,176,128,240,128Z" opacity=".2"/><path d="M43.18,128a29.78,29.78,0,0,1,8,10.26c4.8,9.9,4.8,22,4.8,33.74,0,24.31,1,36,24,36a8,8,0,0,1,0,16c-17.48,0-29.32-6.14-35.2-18.26-4.8-9.9-4.8-22-4.8-33.74,0-24.31-1-36-24-36a8,8,0,0,1,0-16c23,0,24-11.69,24-36,0-11.72,0-23.84,4.8-33.74C50.68,38.14,62.52,32,80,32a8,8,0,0,1,0,16C57,48,56,59.69,56,84c0,11.72,0,23.84-4.8,33.74A29.78,29.78,0,0,1,43.18,128ZM240,120c-23,0-24-11.69-24-36,0-11.72,0-23.84-4.8-33.74C205.32,38.14,193.48,32,176,32a8,8,0,0,0,0,16c23,0,24,11.69,24,36,0,11.72,0,23.84,4.8,33.74a29.78,29.78,0,0,0,8,10.26,29.78,29.78,0,0,0-8,10.26c-4.8,9.9-4.8,22-4.8,33.74,0,24.31-1,36-24,36a8,8,0,0,0,0,16c17.48,0,29.32-6.14,35.2-18.26,4.8-9.9,4.8-22,4.8-33.74,0-24.31,1-36,24-36a8,8,0,0,0,0-16Z"/></svg></span><span class="mod s dup" data-b="0" data-p="block" title="Users" style="--i:11;--ax:681px;--ay:327px;--bx:536px;--by:327px;--cx:452.9px;--cy:283.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M136,108A52,52,0,1,1,84,56,52,52,0,0,1,136,108Z" opacity=".2"/><path d="M117.25,157.92a60,60,0,1,0-66.5,0A95.83,95.83,0,0,0,3.53,195.63a8,8,0,1,0,13.4,8.74,80,80,0,0,1,134.14,0,8,8,0,0,0,13.4-8.74A95.83,95.83,0,0,0,117.25,157.92ZM40,108a44,44,0,1,1,44,44A44.05,44.05,0,0,1,40,108Zm210.14,98.7a8,8,0,0,1-11.07-2.33A79.83,79.83,0,0,0,172,168a8,8,0,0,1,0-16,44,44,0,1,0-16.34-84.87,8,8,0,1,1-5.94-14.85,60,60,0,0,1,55.53,105.64,95.83,95.83,0,0,1,47.22,37.71A8,8,0,0,1,250.14,206.7Z"/></svg></span><span class="mod d" data-b="0" data-p="block" title="Recipes" style="--i:12;--ax:786px;--ay:143px;--bx:697px;--by:143px;--cx:619.1px;--cy:187.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.16a8,8,0,0,1-4.16-7V80.2a8,8,0,0,1,.7-3.27Z" opacity=".2"/><path d="M223.68,66.15,135.68,18h0a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32h0l80.34,44L128,120,47.66,76ZM40,90l80,43.78v85.79L40,175.82Zm96,129.57V133.82L216,90v85.78Z"/></svg></span><span class="mod d" data-b="0" data-p="block" title="Categories" style="--i:13;--ax:786px;--ay:235px;--bx:697px;--by:235px;--cx:536.0px;--cy:331.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,80l-96,56L32,80l96-56Z" opacity=".2"/><path d="M230.91,172A8,8,0,0,1,228,182.91l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,36,169.09l92,53.65,92-53.65A8,8,0,0,1,230.91,172ZM220,121.09l-92,53.65L36,121.09A8,8,0,0,0,28,134.91l96,56a8,8,0,0,0,8.06,0l96-56A8,8,0,1,0,220,121.09ZM24,80a8,8,0,0,1,4-6.91l96-56a8,8,0,0,1,8.06,0l96,56a8,8,0,0,1,0,13.82l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,24,80Zm23.88,0L128,126.74,208.12,80,128,33.26Z"/></svg></span><span class="mod d" data-b="0" data-p="block" title="Templates" style="--i:14;--ax:786px;--ay:327px;--bx:697px;--by:327px;--cx:452.9px;--cy:187.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M104,104V208H40a8,8,0,0,1-8-8V104Z" opacity=".2"/><path d="M216,40H40A16,16,0,0,0,24,56V200a16,16,0,0,0,16,16H216a16,16,0,0,0,16-16V56A16,16,0,0,0,216,40Zm0,16V96H40V56ZM40,112H96v88H40Zm176,88H112V112H216v88Z"/></svg></span><span class="mod d" data-b="0" data-p="block" title="Comments" style="--i:15;--ax:891px;--ay:143px;--bx:802px;--by:143px;--cx:381.8px;--cy:324.0px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,128A96,96,0,0,1,79.93,211.11h0L42.54,223.58a8,8,0,0,1-10.12-10.12l12.47-37.39h0A96,96,0,1,1,224,128Z" opacity=".2"/><path d="M128,24A104,104,0,0,0,36.18,176.88L24.83,210.93a16,16,0,0,0,20.24,20.24l34.05-11.35A104,104,0,1,0,128,24Zm0,192a87.87,87.87,0,0,1-44.06-11.81,8,8,0,0,0-4-1.08,7.85,7.85,0,0,0-2.53.42L40,216,52.47,178.6a8,8,0,0,0-.66-6.54A88,88,0,1,1,128,216Zm12-88a12,12,0,1,1-12-12A12,12,0,0,1,140,128Zm-44,0a12,12,0,1,1-12-12A12,12,0,0,1,96,128Zm88,0a12,12,0,1,1-12-12A12,12,0,0,1,184,128Z"/></svg></span><span class="mod d" data-b="0" data-p="block" title="Approval workflow" style="--i:16;--ax:891px;--ay:235px;--bx:802px;--by:235px;--cx:360.7px;--cy:204.1px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M216,64V192H128V64Z" opacity=".2"/><path d="M224,128a8,8,0,0,1-8,8H128a8,8,0,0,1,0-16h88A8,8,0,0,1,224,128ZM128,72h88a8,8,0,0,0,0-16H128a8,8,0,0,0,0,16Zm88,112H128a8,8,0,0,0,0,16h88a8,8,0,0,0,0-16ZM82.34,42.34,56,68.69,45.66,58.34A8,8,0,0,0,34.34,69.66l16,16a8,8,0,0,0,11.32,0l32-32A8,8,0,0,0,82.34,42.34Zm0,64L56,132.69,45.66,122.34a8,8,0,0,0-11.32,11.32l16,16a8,8,0,0,0,11.32,0l32-32a8,8,0,0,0-11.32-11.32Zm0,64L56,196.69,45.66,186.34a8,8,0,0,0-11.32,11.32l16,16a8,8,0,0,0,11.32,0l32-32a8,8,0,0,0-11.32-11.32Z"/></svg></span><span class="mod d" data-b="0" data-p="block" title="Source control" style="--i:17;--ax:891px;--ay:327px;--bx:802px;--by:327px;--cx:421.6px;--cy:98.6px"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,64a24,24,0,1,1-24-24A24,24,0,0,1,224,64Z" opacity=".2"/><path d="M232,64a32,32,0,1,0-40,31v17a8,8,0,0,1-8,8H96a23.84,23.84,0,0,0-8,1.38V95a32,32,0,1,0-16,0v66a32,32,0,1,0,16,0V144a8,8,0,0,1,8-8h88a24,24,0,0,0,24-24V95A32.06,32.06,0,0,0,232,64ZM64,64A16,16,0,1,1,80,80,16,16,0,0,1,64,64ZM96,192a16,16,0,1,1-16-16A16,16,0,0,1,96,192ZM200,80a16,16,0,1,1,16-16A16,16,0,0,1,200,80Z"/></svg></span>
  <i data-b="1" data-p="cls" data-t="#union" data-cls="venn" data-dur="1150" hidden></i>
  <i data-b="2" data-p="cls" data-t="#union" data-cls="merged" data-dur="1200" hidden></i>
  <i data-b="3" data-p="cls" data-t="#union" data-cls="final" data-dur="700" hidden></i>
</div>
<footer class="doc-foot"><span></span><span class="chapter"></span><span class="page-count">01 / 06</span></footer>
</article><article class="page" data-title="Why bring them together?" data-minutes="1:30" aria-labelledby="t2">
<p class="eyebrow" data-p="type">One product. Fewer moving parts.</p>
<h1 class="doc-title" id="t2" data-p="type">Why bring them <em>together?</em></h1>
<ul class="why-grid"><li class="why-card card" data-b="0" data-p="block"><div class="mini"><svg viewBox="0 0 232 190" aria-hidden="true">
<g data-p="block" data-dur="130"><rect class="n" x="16" y="30" width="58" height="30" rx="7"/><rect class="n" x="16" y="80" width="58" height="30" rx="7"/><rect class="n" x="16" y="130" width="58" height="30" rx="7"/></g>
<path class="e" data-p="draw" data-dur="210" d="M74 45C112 45 112 95 148 95"/><path class="e" data-p="draw" data-dur="210" d="M74 95H148"/><path class="e" data-p="draw" data-dur="210" d="M74 145C112 145 112 95 148 95"/>
<g data-p="block" data-dur="130"><rect class="nd" x="148" y="69" width="68" height="52" rx="11"/><text class="wt" x="182" y="99" text-anchor="middle">One</text></g>
<text class="lb" x="45" y="20" text-anchor="middle">separate</text><text class="lb" x="182" y="58" text-anchor="middle">product</text></svg></div><h2>Less duplicated work</h2></li><li class="why-card card" data-b="1" data-p="block"><div class="mini"><svg viewBox="0 0 232 190" aria-hidden="true">
<g data-p="block" data-dur="130"><g><circle class="n" cx="42" cy="44" r="19"/><ellipse cx="42" cy="44" rx="8.6" ry="19" fill="none" stroke="#c8d0de" stroke-width="1.1"/><path d="M23 44h38" fill="none" stroke="#c8d0de" stroke-width="1.1"/></g><g><circle class="n" cx="42" cy="95" r="19"/><ellipse cx="42" cy="95" rx="8.6" ry="19" fill="none" stroke="#c8d0de" stroke-width="1.1"/><path d="M23 95h38" fill="none" stroke="#c8d0de" stroke-width="1.1"/></g><g><circle class="n" cx="42" cy="146" r="19"/><ellipse cx="42" cy="146" rx="8.6" ry="19" fill="none" stroke="#c8d0de" stroke-width="1.1"/><path d="M23 146h38" fill="none" stroke="#c8d0de" stroke-width="1.1"/></g></g>
<path class="e" data-p="draw" data-dur="210" d="M61 44C104 44 104 95 138 95"/><path class="e" data-p="draw" data-dur="210" d="M61 95H138"/><path class="e" data-p="draw" data-dur="210" d="M61 146C104 146 104 95 138 95"/>
<g data-p="block" data-dur="130"><circle class="nd" cx="176" cy="95" r="38"/><ellipse cx="176" cy="95" rx="17" ry="38" fill="none" stroke="#6f83a8" stroke-width="1.3"/><path d="M138 95h76M144 76h64M144 114h64" fill="none" stroke="#6f83a8" stroke-width="1.3"/></g></svg></div><h2>Fewer DNS setups</h2></li><li class="why-card card" data-b="2" data-p="block"><div class="mini"><svg viewBox="0 0 232 190" aria-hidden="true">
<text class="lb" x="18" y="24">before</text>
<path class="e" data-p="draw" data-dur="340" d="M22 72L68 40L112 80L158 42L208 70"/>
<g data-p="block" data-dur="120"><circle class="n" cx="22" cy="72" r="6"/><circle class="n" cx="68" cy="40" r="6"/><circle class="n" cx="112" cy="80" r="6"/><circle class="n" cx="158" cy="42" r="6"/><circle class="n" cx="208" cy="70" r="6"/></g>
<text class="lb" x="18" y="122">with notefly</text>
<path class="g" data-p="draw" data-dur="320" d="M22 152H204M196 144l9 8-9 8"/>
<g data-p="block" data-dur="120"><circle cx="22" cy="152" r="6" fill="#1fb573"/></g></svg></div><h2>Fewer redirects</h2></li><li class="why-card card" data-b="3" data-p="block"><div class="mini"><svg viewBox="0 0 232 190" aria-hidden="true">
<g data-p="block" data-dur="130"><rect class="n" x="16" y="116" width="60" height="44" rx="7"/><text x="46" y="143" text-anchor="middle">Free</text></g>
<g data-p="block" data-dur="130"><rect class="n" x="86" y="84" width="60" height="76" rx="7"/><text x="116" y="127" text-anchor="middle">Premium</text></g>
<g data-p="block" data-dur="130"><rect class="nd" x="156" y="48" width="60" height="112" rx="7"/><text class="wt" x="186" y="109" text-anchor="middle" style="font-size:9.5px">Enterprise</text></g>
<path class="g" data-p="draw" data-dur="340" d="M28 102C62 96 84 74 112 68S158 40 196 30M187 26l10 3.500-5 9"/></svg></div><h2>Simpler pricing</h2></li></ul>
<footer class="doc-foot"><span></span><span class="chapter"></span><span class="page-count">02 / 06</span></footer>
</article><article class="page" data-title="How we migrate and onboard" data-minutes="3:00" aria-labelledby="t3">
<p class="eyebrow" data-p="type">Migration and onboarding</p>
<h2 class="doc-title" id="t3" data-p="type">Two paths into <em>Notefly.</em></h2>
<div class="metro">
  <svg class="tracks" viewBox="0 0 1072 310" aria-hidden="true"><path class="bg" data-b="0" data-p="draw" data-dur="420" d="M130 46H690H872C916 46 908 126 950 126"/><path class="ta" data-b="0" data-p="draw" data-dur="170" d="M130 46H190"/><path class="ta" data-b="1" data-p="draw" data-dur="340" d="M190 46H440"/><path class="ta" data-b="2" data-p="draw" data-dur="340" d="M440 46H690"/><path class="ta" data-b="2" data-o="1" data-p="draw" data-dur="420" d="M690 46H872C916 46 908 126 950 126"/><path class="bg" data-b="3" data-p="draw" data-dur="420" d="M130 206H690H872C916 206 908 126 950 126"/><path class="tb" data-b="3" data-p="draw" data-dur="170" d="M130 206H190"/><path class="tb" data-b="4" data-p="draw" data-dur="340" d="M190 206H440"/><path class="tb" data-b="5" data-p="draw" data-dur="340" d="M440 206H690"/><path class="tb" data-b="5" data-o="1" data-p="draw" data-dur="420" d="M690 206H872C916 206 908 126 950 126"/></svg>
  <div class="line-tag line-a" data-b="0" data-p="block" style="top:10px"><span>MIGRATE</span><h3>Existing customers</h3></div>
  <div class="stn" data-b="0" data-p="block" style="left:179px;top:35px"><i class="st-dot"></i><div class="stn-body"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><ellipse cx="12" cy="5" rx="8" ry="3"/><path d="M4 5v13c0 4 16 4 16 0V5M4 11c0 4 16 4 16 0"/></svg></span><div><h3>Import their setup</h3><span class="outcome">Preserve accounts &amp; status</span></div></div></div><div class="stn" data-b="1" data-p="block" style="left:429px;top:35px"><i class="st-dot"></i><div class="stn-body"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m12 2 9 4v7c0 5-9 9-9 9S3 18 3 13V6Z"/><path d="m8 12 3 3 5-6"/></svg></span><div><h3>Verify the transition</h3><span class="outcome">Rehearse before cutover</span></div></div></div><div class="stn" data-b="2" data-p="block" style="left:679px;top:35px"><i class="st-dot"></i><div class="stn-body"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8h17m-5-5 5 5-5 5M21 17H4m5-5-5 5 5 5"/></svg></span><div><h3>Manage the switch</h3><span class="outcome">Pilot + rollback plan</span></div></div></div>
  <div class="line-tag line-b" data-b="3" data-p="block" style="top:170px"><span>ONBOARD</span><h3>New customers</h3></div>
  <div class="stn" data-b="3" data-p="block" style="left:179px;top:195px"><i class="st-dot b"></i><div class="stn-body"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="15" rx="2"/><path d="M8 5V3h8v2M3 11h18M10 11v3h4v-3"/></svg></span><div><h3>Set up the workspace</h3><span class="outcome">Direct Notefly onboarding</span></div></div></div><div class="stn" data-b="4" data-p="block" style="left:429px;top:195px"><i class="st-dot b"></i><div class="stn-body"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 5C7 2 3 4 3 4v15s4-2 9 1c5-3 9-1 9-1V4s-4-2-9 1Zm0 0v15"/></svg></span><div><h3>Publish their portal</h3><span class="outcome">One publishing flow</span></div></div></div><div class="stn" data-b="5" data-p="block" style="left:679px;top:195px"><i class="st-dot b"></i><div class="stn-body"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m8 3 3 3m5 5 3 3M6 8l5-5 10 10-5 5ZM3 21l6-6M4 10l10 10"/></svg></span><div><h3>Enable API access</h3><span class="outcome">Verify the connection</span></div></div></div>
  <div class="terminus card" data-b="2" data-o="2" data-p="block" style="top:68px"><svg viewBox="0 0 370 370" aria-hidden="true"><g fill="currentColor"><circle cx="159.1" cy="185.0" r="99.9" fill="none" stroke="currentColor" stroke-width="20.35"/><ellipse cx="159.1" cy="185.0" rx="148.0" ry="51.800000000000004" fill="none" stroke="currentColor" stroke-width="12.950000000000001" transform="rotate(-35 159.1 185.0)"/><circle cx="270.09999999999997" cy="107.3" r="24.05"/></g></svg><b>Notefly</b></div>
</div>
<p class="readiness" data-b="5" data-o="3" data-p="block"><span>ROLLOUT STATUS</span> Import planned. Authentication and provider checks pending.</p>
<footer class="doc-foot"><span></span><span class="chapter"></span><span class="page-count">03 / 06</span></footer>
</article><article class="page" data-title="What changes in the product" data-minutes="2:30" data-has-tabs aria-labelledby="t4">
<div class="head-row"><div><p class="eyebrow" data-p="type">Product expansion</p><h2 class="doc-title" id="t4" data-p="type">What’s new in <em>Notefly.</em></h2></div>
<nav class="tabs" aria-label="Product tour" data-p="block"><button><i>01</i> Admin</button><button><i>02</i> Consumer</button><button><i>03</i> Plans</button><button><i>04</i> User impact</button></nav></div>
<div class="canvas"><section class="scene ui-scene" aria-label="Admin capabilities"><i data-p="tab" data-tab="0" data-b="0" hidden></i>
    <div class="msg" data-b="0"><span class="tag" data-p="type">ADMIN</span><h3 data-p="type">The workspace<br>gets bigger.</h3></div>
    <div class="dw card" data-b="0" data-p="block"><div class="dw-bar"><img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyMTAiIGhlaWdodD0iNTYiIHZpZXdCb3g9IjAgMCAyMTAgNTYiIHN0eWxlPSJjb2xvcjojNzE4NWE5Ij48ZyBmaWxsPSJjdXJyZW50Q29sb3IiPjxjaXJjbGUgY3g9IjI0LjA4IiBjeT0iMjguMCIgcj0iMTUuMTIwMDAwMDAwMDAwMDAxIiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIzLjA4Ii8+PGVsbGlwc2UgY3g9IjI0LjA4IiBjeT0iMjguMCIgcng9IjIyLjQwMDAwMDAwMDAwMDAwMiIgcnk9IjcuODQwMDAwMDAwMDAwMDAxIiBmaWxsPSJub25lIiBzdHJva2U9ImN1cnJlbnRDb2xvciIgc3Ryb2tlLXdpZHRoPSIxLjk2MDAwMDAwMDAwMDAwMDIiIHRyYW5zZm9ybT0icm90YXRlKC0zNSAyNC4wOCAyOC4wKSIvPjxjaXJjbGUgY3g9IjQwLjg3OTk5OTk5OTk5OTk5NSIgY3k9IjE2LjI0IiByPSIzLjY0Ii8+PC9nPjx0ZXh0IHg9IjU4LjI0IiB5PSI0MC4zMiIgZmlsbD0iY3VycmVudENvbG9yIiBmb250LWZhbWlseT0iQXJpYWwsc2Fucy1zZXJpZiIgZm9udC1zaXplPSI0MC4zMiIgZm9udC13ZWlnaHQ9IjYwMCI+Tm90ZWZseTwvdGV4dD48L3N2Zz4=" alt="Notefly"></div><div class="dw-body"><nav class="rail" aria-label="Notefly admin navigation"><span class="rail-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,152v24a8,8,0,0,1-8,8H32a8,8,0,0,1-8-8V153.13C24,95.65,70.15,48.2,127.63,48A104,104,0,0,1,232,152Z" opacity=".2"/><path d="M207.06,72.67A111.24,111.24,0,0,0,128,40h-.4C66.07,40.21,16,91,16,153.13V176a16,16,0,0,0,16,16H224a16,16,0,0,0,16-16V152A111.25,111.25,0,0,0,207.06,72.67ZM224,176H119.71l54.76-75.3a8,8,0,0,0-12.94-9.42L99.92,176H32V153.13c0-3.08.15-6.12.43-9.13H56a8,8,0,0,0,0-16H35.27c10.32-38.86,44-68.24,84.73-71.66V80a8,8,0,0,0,16,0V56.33A96.14,96.14,0,0,1,221,128H200a8,8,0,0,0,0,16h23.67c.21,2.65.33,5.31.33,8Z"/></svg><em>Overview</em></span><span class="rail-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,56V200H160a32,32,0,0,0-32,32,32,32,0,0,0-32-32H24V56H96a32,32,0,0,1,32,32,32,32,0,0,1,32-32Z" opacity=".2"/><path d="M232,48H160a40,40,0,0,0-32,16A40,40,0,0,0,96,48H24a8,8,0,0,0-8,8V200a8,8,0,0,0,8,8H96a24,24,0,0,1,24,24,8,8,0,0,0,16,0,24,24,0,0,1,24-24h72a8,8,0,0,0,8-8V56A8,8,0,0,0,232,48ZM96,192H32V64H96a24,24,0,0,1,24,24V200A39.81,39.81,0,0,0,96,192Zm128,0H160a39.81,39.81,0,0,0-24,8V88a24,24,0,0,1,24-24h64Z"/></svg><em>Guides</em></span><span class="rail-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M240,128c-64,0,0,88-64,88H80c-64,0,0-88-64-88,64,0,0-88,64-88h96C240,40,176,128,240,128Z" opacity=".2"/><path d="M43.18,128a29.78,29.78,0,0,1,8,10.26c4.8,9.9,4.8,22,4.8,33.74,0,24.31,1,36,24,36a8,8,0,0,1,0,16c-17.48,0-29.32-6.14-35.2-18.26-4.8-9.9-4.8-22-4.8-33.74,0-24.31-1-36-24-36a8,8,0,0,1,0-16c23,0,24-11.69,24-36,0-11.72,0-23.84,4.8-33.74C50.68,38.14,62.52,32,80,32a8,8,0,0,1,0,16C57,48,56,59.69,56,84c0,11.72,0,23.84-4.8,33.74A29.78,29.78,0,0,1,43.18,128ZM240,120c-23,0-24-11.69-24-36,0-11.72,0-23.84-4.8-33.74C205.32,38.14,193.48,32,176,32a8,8,0,0,0,0,16c23,0,24,11.69,24,36,0,11.72,0,23.84,4.8,33.74a29.78,29.78,0,0,0,8,10.26,29.78,29.78,0,0,0-8,10.26c-4.8,9.9-4.8,22-4.8,33.74,0,24.31-1,36-24,36a8,8,0,0,0,0,16c17.48,0,29.32-6.14,35.2-18.26,4.8-9.9,4.8-22,4.8-33.74,0-24.31,1-36,24-36a8,8,0,0,0,0-16Z"/></svg><em>References</em></span><span class="rail-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.16a8,8,0,0,1-4.16-7V80.2a8,8,0,0,1,.7-3.27Z" opacity=".2"/><path d="M223.68,66.15,135.68,18h0a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32h0l80.34,44L128,120,47.66,76ZM40,90l80,43.78v85.79L40,175.82Zm96,129.57V133.82L216,90v85.78Z"/></svg><em>Recipes</em></span><span class="rail-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,80l-96,56L32,80l96-56Z" opacity=".2"/><path d="M230.91,172A8,8,0,0,1,228,182.91l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,36,169.09l92,53.65,92-53.65A8,8,0,0,1,230.91,172ZM220,121.09l-92,53.65L36,121.09A8,8,0,0,0,28,134.91l96,56a8,8,0,0,0,8.06,0l96-56A8,8,0,1,0,220,121.09ZM24,80a8,8,0,0,1,4-6.91l96-56a8,8,0,0,1,8.06,0l96,56a8,8,0,0,1,0,13.82l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,24,80Zm23.88,0L128,126.74,208.12,80,128,33.26Z"/></svg><em>Categories</em></span><button class="rail-i rail-new" data-b="0" data-p="block" data-nav="admin" data-v="0" aria-label="Customize"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,127.17a96.48,96.48,0,0,1-2.39,22.18A24,24,0,0,1,198.21,168H152a24,24,0,0,0-24,24,24,24,0,0,1-32,22.61C58.73,201.44,32,169.81,32,128a96,96,0,0,1,95-96C179.84,31.47,223.55,74.35,224,127.17Z" opacity=".2"/><path d="M200.77,53.89A103.27,103.27,0,0,0,128,24h-1.07A104,104,0,0,0,24,128c0,43,26.58,79.06,69.36,94.17A32,32,0,0,0,136,192a16,16,0,0,1,16-16h46.21a31.81,31.81,0,0,0,31.2-24.88,104.43,104.43,0,0,0,2.59-24A103.28,103.28,0,0,0,200.77,53.89Zm13,93.71A15.89,15.89,0,0,1,198.21,160H152a32,32,0,0,0-32,32,16,16,0,0,1-21.31,15.07C62.49,194.3,40,164,40,128a88,88,0,0,1,87.09-88h.9a88.35,88.35,0,0,1,88,87.25A88.86,88.86,0,0,1,213.81,147.6ZM140,76a12,12,0,1,1-12-12A12,12,0,0,1,140,76ZM96,100A12,12,0,1,1,84,88,12,12,0,0,1,96,100Zm0,56a12,12,0,1,1-12-12A12,12,0,0,1,96,156Zm88-56a12,12,0,1,1-12-12A12,12,0,0,1,184,100Z"/></svg><em>Customize</em></button><button class="rail-i rail-new" data-b="1" data-p="block" data-nav="admin" data-v="1" aria-label="Org"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M168,144a40,40,0,1,1-40-40A40,40,0,0,1,168,144ZM64,56A32,32,0,1,0,96,88,32,32,0,0,0,64,56Zm128,0a32,32,0,1,0,32,32A32,32,0,0,0,192,56Z" opacity=".2"/><path d="M244.8,150.4a8,8,0,0,1-11.2-1.6A51.6,51.6,0,0,0,192,128a8,8,0,0,1,0-16,24,24,0,1,0-23.24-30,8,8,0,1,1-15.5-4A40,40,0,1,1,219,117.51a67.94,67.94,0,0,1,27.43,21.68A8,8,0,0,1,244.8,150.4ZM190.92,212a8,8,0,1,1-13.85,8,57,57,0,0,0-98.15,0,8,8,0,1,1-13.84-8,72.06,72.06,0,0,1,33.74-29.92,48,48,0,1,1,58.36,0A72.06,72.06,0,0,1,190.92,212ZM128,176a32,32,0,1,0-32-32A32,32,0,0,0,128,176ZM72,120a8,8,0,0,0-8-8A24,24,0,1,1,87.24,82a8,8,0,1,0,15.5-4A40,40,0,1,0,37,117.51,67.94,67.94,0,0,0,9.6,139.19a8,8,0,1,0,12.8,9.61A51.6,51.6,0,0,1,64,128,8,8,0,0,0,72,120Z"/></svg><em>Org</em></button><button class="rail-i rail-new" data-b="2" data-p="block" data-nav="admin" data-v="2" aria-label="API Access"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M76,124l56,56-29,29a24,24,0,0,1-33.94,0L47,186.91A24,24,0,0,1,47,153ZM209,69.09,186.91,47A24,24,0,0,0,153,47L124,76l56,56,29-29A24,24,0,0,0,209,69.09Z" opacity=".2"/><path d="M149.66,138.34a8,8,0,0,0-11.32,0L120,156.69,99.31,136l18.35-18.34a8,8,0,0,0-11.32-11.32L88,124.69,69.66,106.34a8,8,0,0,0-11.32,11.32L64.69,124,41.37,147.31a32,32,0,0,0,0,45.26l5.38,5.37-28.41,28.4a8,8,0,0,0,11.32,11.32l28.4-28.41,5.37,5.38a32,32,0,0,0,45.26,0L132,191.31l6.34,6.35a8,8,0,0,0,11.32-11.32L131.31,168l18.35-18.34A8,8,0,0,0,149.66,138.34Zm-52.29,65a16,16,0,0,1-22.62,0L52.69,181.25a16,16,0,0,1,0-22.62L76,135.31,120.69,180Zm140.29-185a8,8,0,0,0-11.32,0l-28.4,28.41-5.37-5.38a32.05,32.05,0,0,0-45.26,0L124,64.69l-6.34-6.35a8,8,0,0,0-11.32,11.32l80,80a8,8,0,0,0,11.32-11.32L191.31,132l23.32-23.31a32,32,0,0,0,0-45.26l-5.38-5.37,28.41-28.4A8,8,0,0,0,237.66,18.34Zm-34.35,79L180,120.69,135.31,76l23.32-23.31a16,16,0,0,1,22.62,0l22.06,22A16,16,0,0,1,203.31,97.37Z"/></svg><em>API Access</em></button><button class="rail-i rail-new" data-b="3" data-p="block" data-nav="admin" data-v="3" aria-label="Apps"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M64,64l40,120H24ZM200,76a44,44,0,1,0-44,44A44,44,0,0,0,200,76Zm-64,76v56h88V152Z" opacity=".2"/><path d="M224,144H136a8,8,0,0,0-8,8v56a8,8,0,0,0,8,8h88a8,8,0,0,0,8-8V152A8,8,0,0,0,224,144Zm-8,56H144V160h72ZM71.59,61.47a8,8,0,0,0-15.18,0l-40,120A8,8,0,0,0,24,192h80a8,8,0,0,0,7.59-10.53ZM35.1,176,64,89.3,92.9,176ZM208,76a52,52,0,1,0-52,52A52.06,52.06,0,0,0,208,76Zm-88,0a36,36,0,1,1,36,36A36,36,0,0,1,120,76Z"/></svg><em>Apps</em></button><span class="rail-foot"><span class="avatar">D</span><button class="avatar-pop" data-b="4" data-p="block" data-nav="admin" data-v="4"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,80a24,24,0,1,1-24-24A24,24,0,0,1,128,80Zm40,72a24,24,0,1,0,24,24A24,24,0,0,0,168,152Z" opacity=".2"/><path d="M40,88H73a32,32,0,0,0,62,0h81a8,8,0,0,0,0-16H135a32,32,0,0,0-62,0H40a8,8,0,0,0,0,16Zm64-24A16,16,0,1,1,88,80,16,16,0,0,1,104,64ZM216,168H199a32,32,0,0,0-62,0H40a8,8,0,0,0,0,16h97a32,32,0,0,0,62,0h17a8,8,0,0,0,0-16Zm-48,24a16,16,0,1,1,16-16A16,16,0,0,1,168,192Z"/></svg> Settings</button></span></nav><div class="dw-main" data-viewset="admin"><section class="dv" data-v="0"><i data-p="view" data-set="admin" data-view="0" data-b="0" data-o="1" hidden></i><header class="dv-head"><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,127.17a96.48,96.48,0,0,1-2.39,22.18A24,24,0,0,1,198.21,168H152a24,24,0,0,0-24,24,24,24,0,0,1-32,22.61C58.73,201.44,32,169.81,32,128a96,96,0,0,1,95-96C179.84,31.47,223.55,74.35,224,127.17Z" opacity=".2"/><path d="M200.77,53.89A103.27,103.27,0,0,0,128,24h-1.07A104,104,0,0,0,24,128c0,43,26.58,79.06,69.36,94.17A32,32,0,0,0,136,192a16,16,0,0,1,16-16h46.21a31.81,31.81,0,0,0,31.2-24.88,104.43,104.43,0,0,0,2.59-24A103.28,103.28,0,0,0,200.77,53.89Zm13,93.71A15.89,15.89,0,0,1,198.21,160H152a32,32,0,0,0-32,32,16,16,0,0,1-21.31,15.07C62.49,194.3,40,164,40,128a88,88,0,0,1,87.09-88h.9a88.35,88.35,0,0,1,88,87.25A88.86,88.86,0,0,1,213.81,147.6ZM140,76a12,12,0,1,1-12-12A12,12,0,0,1,140,76ZM96,100A12,12,0,1,1,84,88,12,12,0,0,1,96,100Zm0,56a12,12,0,1,1-12-12A12,12,0,0,1,96,156Zm88-56a12,12,0,1,1-12-12A12,12,0,0,1,184,100Z"/></svg></span><div><h4>Customize</h4><p>Portal design, templates, draft &amp; publish</p></div><span class="new">New</span></header><div class="dv-body"><div class="build"><aside><b>Sections</b><span>Hero</span><span>Getting Started</span><span>Resources</span><span>FAQ</span></aside><div class="canvas-m"><div class="cm-top"><span>Draft</span><span class="pub">Publish</span></div><i class="w70"></i><i class="w45"></i><div class="cm-grid"><u></u><u></u><u></u></div></div></div></div></section><section class="dv" data-v="1"><i data-p="view" data-set="admin" data-view="1" data-b="1" data-o="1" hidden></i><header class="dv-head"><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M168,144a40,40,0,1,1-40-40A40,40,0,0,1,168,144ZM64,56A32,32,0,1,0,96,88,32,32,0,0,0,64,56Zm128,0a32,32,0,1,0,32,32A32,32,0,0,0,192,56Z" opacity=".2"/><path d="M244.8,150.4a8,8,0,0,1-11.2-1.6A51.6,51.6,0,0,0,192,128a8,8,0,0,1,0-16,24,24,0,1,0-23.24-30,8,8,0,1,1-15.5-4A40,40,0,1,1,219,117.51a67.94,67.94,0,0,1,27.43,21.68A8,8,0,0,1,244.8,150.4ZM190.92,212a8,8,0,1,1-13.85,8,57,57,0,0,0-98.15,0,8,8,0,1,1-13.84-8,72.06,72.06,0,0,1,33.74-29.92,48,48,0,1,1,58.36,0A72.06,72.06,0,0,1,190.92,212ZM128,176a32,32,0,1,0-32-32A32,32,0,0,0,128,176ZM72,120a8,8,0,0,0-8-8A24,24,0,1,1,87.24,82a8,8,0,1,0,15.5-4A40,40,0,1,0,37,117.51,67.94,67.94,0,0,0,9.6,139.19a8,8,0,1,0,12.8,9.61A51.6,51.6,0,0,1,64,128,8,8,0,0,0,72,120Z"/></svg></span><div><h4>Organization</h4><p>Teams, roles, partners and companies</p></div><span class="new">New</span></header><div class="dv-body"><div class="set-grid"><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M168,144a40,40,0,1,1-40-40A40,40,0,0,1,168,144ZM64,56A32,32,0,1,0,96,88,32,32,0,0,0,64,56Zm128,0a32,32,0,1,0,32,32A32,32,0,0,0,192,56Z" opacity=".2"/><path d="M244.8,150.4a8,8,0,0,1-11.2-1.6A51.6,51.6,0,0,0,192,128a8,8,0,0,1,0-16,24,24,0,1,0-23.24-30,8,8,0,1,1-15.5-4A40,40,0,1,1,219,117.51a67.94,67.94,0,0,1,27.43,21.68A8,8,0,0,1,244.8,150.4ZM190.92,212a8,8,0,1,1-13.85,8,57,57,0,0,0-98.15,0,8,8,0,1,1-13.84-8,72.06,72.06,0,0,1,33.74-29.92,48,48,0,1,1,58.36,0A72.06,72.06,0,0,1,190.92,212ZM128,176a32,32,0,1,0-32-32A32,32,0,0,0,128,176ZM72,120a8,8,0,0,0-8-8A24,24,0,1,1,87.24,82a8,8,0,1,0,15.5-4A40,40,0,1,0,37,117.51,67.94,67.94,0,0,0,9.6,139.19a8,8,0,1,0,12.8,9.61A51.6,51.6,0,0,1,64,128,8,8,0,0,0,72,120Z"/></svg></span><b>Teams</b></article><article><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="5" y="4" width="14" height="18" rx="2"/><path d="M9 4V2h6v2m-6 9 2 2 5-5"/></svg></span><b>Roles &amp; access</b></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M64,64l40,120H24ZM200,76a44,44,0,1,0-44,44A44,44,0,0,0,200,76Zm-64,76v56h88V152Z" opacity=".2"/><path d="M224,144H136a8,8,0,0,0-8,8v56a8,8,0,0,0,8,8h88a8,8,0,0,0,8-8V152A8,8,0,0,0,224,144Zm-8,56H144V160h72ZM71.59,61.47a8,8,0,0,0-15.18,0l-40,120A8,8,0,0,0,24,192h80a8,8,0,0,0,7.59-10.53ZM35.1,176,64,89.3,92.9,176ZM208,76a52,52,0,1,0-52,52A52.06,52.06,0,0,0,208,76Zm-88,0a36,36,0,1,1,36,36A36,36,0,0,1,120,76Z"/></svg></span><b>Partner Groups</b></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,80l-96,56L32,80l96-56Z" opacity=".2"/><path d="M230.91,172A8,8,0,0,1,228,182.91l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,36,169.09l92,53.65,92-53.65A8,8,0,0,1,230.91,172ZM220,121.09l-92,53.65L36,121.09A8,8,0,0,0,28,134.91l96,56a8,8,0,0,0,8.06,0l96-56A8,8,0,1,0,220,121.09ZM24,80a8,8,0,0,1,4-6.91l96-56a8,8,0,0,1,8.06,0l96,56a8,8,0,0,1,0,13.82l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,24,80Zm23.88,0L128,126.74,208.12,80,128,33.26Z"/></svg></span><b>Companies</b></article></div></div></section><section class="dv" data-v="2"><i data-p="view" data-set="admin" data-view="2" data-b="2" data-o="1" hidden></i><header class="dv-head"><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M76,124l56,56-29,29a24,24,0,0,1-33.94,0L47,186.91A24,24,0,0,1,47,153ZM209,69.09,186.91,47A24,24,0,0,0,153,47L124,76l56,56,29-29A24,24,0,0,0,209,69.09Z" opacity=".2"/><path d="M149.66,138.34a8,8,0,0,0-11.32,0L120,156.69,99.31,136l18.35-18.34a8,8,0,0,0-11.32-11.32L88,124.69,69.66,106.34a8,8,0,0,0-11.32,11.32L64.69,124,41.37,147.31a32,32,0,0,0,0,45.26l5.38,5.37-28.41,28.4a8,8,0,0,0,11.32,11.32l28.4-28.41,5.37,5.38a32,32,0,0,0,45.26,0L132,191.31l6.34,6.35a8,8,0,0,0,11.32-11.32L131.31,168l18.35-18.34A8,8,0,0,0,149.66,138.34Zm-52.29,65a16,16,0,0,1-22.62,0L52.69,181.25a16,16,0,0,1,0-22.62L76,135.31,120.69,180Zm140.29-185a8,8,0,0,0-11.32,0l-28.4,28.41-5.37-5.38a32.05,32.05,0,0,0-45.26,0L124,64.69l-6.34-6.35a8,8,0,0,0-11.32,11.32l80,80a8,8,0,0,0,11.32-11.32L191.31,132l23.32-23.31a32,32,0,0,0,0-45.26l-5.38-5.37,28.41-28.4A8,8,0,0,0,237.66,18.34Zm-34.35,79L180,120.69,135.31,76l23.32-23.31a16,16,0,0,1,22.62,0l22.06,22A16,16,0,0,1,203.31,97.37Z"/></svg></span><div><h4>API Access</h4><p>Gateways · Products · Invoices</p></div><span class="new">New</span></header><div class="dv-body"><div class="subtabs"><span class="on">Gateways</span><span>Products</span><span>Invoices</span></div><div class="gw"><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M76,124l56,56-29,29a24,24,0,0,1-33.94,0L47,186.91A24,24,0,0,1,47,153ZM209,69.09,186.91,47A24,24,0,0,0,153,47L124,76l56,56,29-29A24,24,0,0,0,209,69.09Z" opacity=".2"/><path d="M149.66,138.34a8,8,0,0,0-11.32,0L120,156.69,99.31,136l18.35-18.34a8,8,0,0,0-11.32-11.32L88,124.69,69.66,106.34a8,8,0,0,0-11.32,11.32L64.69,124,41.37,147.31a32,32,0,0,0,0,45.26l5.38,5.37-28.41,28.4a8,8,0,0,0,11.32,11.32l28.4-28.41,5.37,5.38a32,32,0,0,0,45.26,0L132,191.31l6.34,6.35a8,8,0,0,0,11.32-11.32L131.31,168l18.35-18.34A8,8,0,0,0,149.66,138.34Zm-52.29,65a16,16,0,0,1-22.62,0L52.69,181.25a16,16,0,0,1,0-22.62L76,135.31,120.69,180Zm140.29-185a8,8,0,0,0-11.32,0l-28.4,28.41-5.37-5.38a32.05,32.05,0,0,0-45.26,0L124,64.69l-6.34-6.35a8,8,0,0,0-11.32,11.32l80,80a8,8,0,0,0,11.32-11.32L191.31,132l23.32-23.31a32,32,0,0,0,0-45.26l-5.38-5.37,28.41-28.4A8,8,0,0,0,237.66,18.34Zm-34.35,79L180,120.69,135.31,76l23.32-23.31a16,16,0,0,1,22.62,0l22.06,22A16,16,0,0,1,203.31,97.37Z"/></svg></span><b>Apigee</b></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M76,124l56,56-29,29a24,24,0,0,1-33.94,0L47,186.91A24,24,0,0,1,47,153ZM209,69.09,186.91,47A24,24,0,0,0,153,47L124,76l56,56,29-29A24,24,0,0,0,209,69.09Z" opacity=".2"/><path d="M149.66,138.34a8,8,0,0,0-11.32,0L120,156.69,99.31,136l18.35-18.34a8,8,0,0,0-11.32-11.32L88,124.69,69.66,106.34a8,8,0,0,0-11.32,11.32L64.69,124,41.37,147.31a32,32,0,0,0,0,45.26l5.38,5.37-28.41,28.4a8,8,0,0,0,11.32,11.32l28.4-28.41,5.37,5.38a32,32,0,0,0,45.26,0L132,191.31l6.34,6.35a8,8,0,0,0,11.32-11.32L131.31,168l18.35-18.34A8,8,0,0,0,149.66,138.34Zm-52.29,65a16,16,0,0,1-22.62,0L52.69,181.25a16,16,0,0,1,0-22.62L76,135.31,120.69,180Zm140.29-185a8,8,0,0,0-11.32,0l-28.4,28.41-5.37-5.38a32.05,32.05,0,0,0-45.26,0L124,64.69l-6.34-6.35a8,8,0,0,0-11.32,11.32l80,80a8,8,0,0,0,11.32-11.32L191.31,132l23.32-23.31a32,32,0,0,0,0-45.26l-5.38-5.37,28.41-28.4A8,8,0,0,0,237.66,18.34Zm-34.35,79L180,120.69,135.31,76l23.32-23.31a16,16,0,0,1,22.62,0l22.06,22A16,16,0,0,1,203.31,97.37Z"/></svg></span><b>Kong</b></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M76,124l56,56-29,29a24,24,0,0,1-33.94,0L47,186.91A24,24,0,0,1,47,153ZM209,69.09,186.91,47A24,24,0,0,0,153,47L124,76l56,56,29-29A24,24,0,0,0,209,69.09Z" opacity=".2"/><path d="M149.66,138.34a8,8,0,0,0-11.32,0L120,156.69,99.31,136l18.35-18.34a8,8,0,0,0-11.32-11.32L88,124.69,69.66,106.34a8,8,0,0,0-11.32,11.32L64.69,124,41.37,147.31a32,32,0,0,0,0,45.26l5.38,5.37-28.41,28.4a8,8,0,0,0,11.32,11.32l28.4-28.41,5.37,5.38a32,32,0,0,0,45.26,0L132,191.31l6.34,6.35a8,8,0,0,0,11.32-11.32L131.31,168l18.35-18.34A8,8,0,0,0,149.66,138.34Zm-52.29,65a16,16,0,0,1-22.62,0L52.69,181.25a16,16,0,0,1,0-22.62L76,135.31,120.69,180Zm140.29-185a8,8,0,0,0-11.32,0l-28.4,28.41-5.37-5.38a32.05,32.05,0,0,0-45.26,0L124,64.69l-6.34-6.35a8,8,0,0,0-11.32,11.32l80,80a8,8,0,0,0,11.32-11.32L191.31,132l23.32-23.31a32,32,0,0,0,0-45.26l-5.38-5.37,28.41-28.4A8,8,0,0,0,237.66,18.34Zm-34.35,79L180,120.69,135.31,76l23.32-23.31a16,16,0,0,1,22.62,0l22.06,22A16,16,0,0,1,203.31,97.37Z"/></svg></span><b>Azure</b></article></div></div></section><section class="dv" data-v="3"><i data-p="view" data-set="admin" data-view="3" data-b="3" data-o="1" hidden></i><header class="dv-head"><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M64,64l40,120H24ZM200,76a44,44,0,1,0-44,44A44,44,0,0,0,200,76Zm-64,76v56h88V152Z" opacity=".2"/><path d="M224,144H136a8,8,0,0,0-8,8v56a8,8,0,0,0,8,8h88a8,8,0,0,0,8-8V152A8,8,0,0,0,224,144Zm-8,56H144V160h72ZM71.59,61.47a8,8,0,0,0-15.18,0l-40,120A8,8,0,0,0,24,192h80a8,8,0,0,0,7.59-10.53ZM35.1,176,64,89.3,92.9,176ZM208,76a52,52,0,1,0-52,52A52.06,52.06,0,0,0,208,76Zm-88,0a36,36,0,1,1,36,36A36,36,0,0,1,120,76Z"/></svg></span><div><h4>App Approval</h4><p>Review apps and manage approvals</p></div><span class="new">New</span></header><div class="dv-body"><div class="subtabs"><span class="on">Apigee</span><span>Kong</span><span>Azure</span><small>Sample data</small></div><div class="tbl"><div class="tr"><b>Retail_Checkout</b><span class="st approved">Approved</span><span class="act-b">Revoke</span></div><div class="tr"><b>Partner_Onboarding</b><span class="st pending">Pending</span><span class="act-b">Approve</span></div><div class="tr"><b>Loan Origination</b><span class="st approved">Approved</span><span class="act-b">Revoke</span></div><div class="tr"><b>Card Controls</b><span class="st pending">Pending</span><span class="act-b">Approve</span></div></div></div></section><section class="dv" data-v="4"><i data-p="view" data-set="admin" data-view="4" data-b="4" data-o="1" hidden></i><header class="dv-head"><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,80a24,24,0,1,1-24-24A24,24,0,0,1,128,80Zm40,72a24,24,0,1,0,24,24A24,24,0,0,0,168,152Z" opacity=".2"/><path d="M40,88H73a32,32,0,0,0,62,0h81a8,8,0,0,0,0-16H135a32,32,0,0,0-62,0H40a8,8,0,0,0,0,16Zm64-24A16,16,0,1,1,88,80,16,16,0,0,1,104,64ZM216,168H199a32,32,0,0,0-62,0H40a8,8,0,0,0,0,16h97a32,32,0,0,0,62,0h17a8,8,0,0,0,0-16Zm-48,24a16,16,0,1,1,16-16A16,16,0,0,1,168,192Z"/></svg></span><div><h4>Expanded Settings</h4><p>Authentication · security · email · integrations</p></div><span class="new">New</span></header><div class="dv-body"><div class="set-grid"><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M168,144a40,40,0,1,1-40-40A40,40,0,0,1,168,144ZM64,56A32,32,0,1,0,96,88,32,32,0,0,0,64,56Zm128,0a32,32,0,1,0,32,32A32,32,0,0,0,192,56Z" opacity=".2"/><path d="M244.8,150.4a8,8,0,0,1-11.2-1.6A51.6,51.6,0,0,0,192,128a8,8,0,0,1,0-16,24,24,0,1,0-23.24-30,8,8,0,1,1-15.5-4A40,40,0,1,1,219,117.51a67.94,67.94,0,0,1,27.43,21.68A8,8,0,0,1,244.8,150.4ZM190.92,212a8,8,0,1,1-13.85,8,57,57,0,0,0-98.15,0,8,8,0,1,1-13.84-8,72.06,72.06,0,0,1,33.74-29.92,48,48,0,1,1,58.36,0A72.06,72.06,0,0,1,190.92,212ZM128,176a32,32,0,1,0-32-32A32,32,0,0,0,128,176ZM72,120a8,8,0,0,0-8-8A24,24,0,1,1,87.24,82a8,8,0,1,0,15.5-4A40,40,0,1,0,37,117.51,67.94,67.94,0,0,0,9.6,139.19a8,8,0,1,0,12.8,9.61A51.6,51.6,0,0,1,64,128,8,8,0,0,0,72,120Z"/></svg></span><b>Authentication</b></article><article><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="5" y="4" width="14" height="18" rx="2"/><path d="M9 4V2h6v2m-6 9 2 2 5-5"/></svg></span><b>Security</b></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,56V208l-32-16-32,16-32-16L96,208,64,192,32,208V56a8,8,0,0,1,8-8H216A8,8,0,0,1,224,56Z" opacity=".2"/><path d="M72,104a8,8,0,0,1,8-8h96a8,8,0,0,1,0,16H80A8,8,0,0,1,72,104Zm8,40h96a8,8,0,0,0,0-16H80a8,8,0,0,0,0,16ZM232,56V208a8,8,0,0,1-11.58,7.15L192,200.94l-28.42,14.21a8,8,0,0,1-7.16,0L128,200.94,99.58,215.15a8,8,0,0,1-7.16,0L64,200.94,35.58,215.15A8,8,0,0,1,24,208V56A16,16,0,0,1,40,40H216A16,16,0,0,1,232,56Zm-16,0H40V195.06l20.42-10.22a8,8,0,0,1,7.16,0L96,199.06l28.42-14.22a8,8,0,0,1,7.16,0L160,199.06l28.42-14.22a8,8,0,0,1,7.16,0L216,195.06Z"/></svg></span><b>Email</b></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M76,124l56,56-29,29a24,24,0,0,1-33.94,0L47,186.91A24,24,0,0,1,47,153ZM209,69.09,186.91,47A24,24,0,0,0,153,47L124,76l56,56,29-29A24,24,0,0,0,209,69.09Z" opacity=".2"/><path d="M149.66,138.34a8,8,0,0,0-11.32,0L120,156.69,99.31,136l18.35-18.34a8,8,0,0,0-11.32-11.32L88,124.69,69.66,106.34a8,8,0,0,0-11.32,11.32L64.69,124,41.37,147.31a32,32,0,0,0,0,45.26l5.38,5.37-28.41,28.4a8,8,0,0,0,11.32,11.32l28.4-28.41,5.37,5.38a32,32,0,0,0,45.26,0L132,191.31l6.34,6.35a8,8,0,0,0,11.32-11.32L131.31,168l18.35-18.34A8,8,0,0,0,149.66,138.34Zm-52.29,65a16,16,0,0,1-22.62,0L52.69,181.25a16,16,0,0,1,0-22.62L76,135.31,120.69,180Zm140.29-185a8,8,0,0,0-11.32,0l-28.4,28.41-5.37-5.38a32.05,32.05,0,0,0-45.26,0L124,64.69l-6.34-6.35a8,8,0,0,0-11.32,11.32l80,80a8,8,0,0,0,11.32-11.32L191.31,132l23.32-23.31a32,32,0,0,0,0-45.26l-5.38-5.37,28.41-28.4A8,8,0,0,0,237.66,18.34Zm-34.35,79L180,120.69,135.31,76l23.32-23.31a16,16,0,0,1,22.62,0l22.06,22A16,16,0,0,1,203.31,97.37Z"/></svg></span><b>Integrations</b></article></div></div></section></div></div></div>
  </section><section class="scene ui-scene" aria-label="Consumer customization"><i data-p="tab" data-tab="1" data-b="5" hidden></i>
    <div class="msg" data-b="5"><span class="tag" data-p="type">CONSUMER</span><h3 data-p="type">A portal shaped<br>by the customer.</h3></div>
    <figure class="pw-win card" data-b="5" data-p="block"><div class="ptop"><span class="pbrand"><i>✧</i>Oakridge</span><nav aria-label="Consumer portal navigation"><button class="ptop-home" data-nav="consumer" data-v="0">Home</button><span>Guides</span><span>References</span><button class="ptop-new" data-b="6" data-p="block" data-nav="consumer" data-v="1">Products</button><button class="ptop-new" data-b="7" data-p="block" data-nav="consumer" data-v="2">Packages</button><button class="ptop-new" data-b="8" data-p="block" data-nav="consumer" data-v="3">My Apps</button></nav><span class="psign">Sign Up</span></div>
      <div class="pv-stage" data-viewset="consumer">
        <section class="pv" data-v="0"><i data-p="view" data-set="consumer" data-view="0" data-b="5" data-o="1" hidden></i><img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxMjgwIiBoZWlnaHQ9Ijk2MCIgdmlld0JveD0iMCAwIDEyODAgOTYwIj48cmVjdCB3aWR0aD0iMTI4MCIgaGVpZ2h0PSI5NjAiIGZpbGw9IiNmZmYiLz48cmVjdCB3aWR0aD0iMTI4MCIgaGVpZ2h0PSI2MiIgZmlsbD0iI2Y3ZjhmYyIvPjx0ZXh0IHg9IjU1IiB5PSIzOSIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXdlaWdodD0iNjAwIiBmb250LXNpemU9IjIxIiBmaWxsPSIjMjczMTQ5Ij5PYWtyaWRnZTwvdGV4dD48ZyBmaWxsPSIjN2M4NzlhIiBmb250LXNpemU9IjE0IiBmb250LWZhbWlseT0iQXJpYWwiPjx0ZXh0IHg9IjIzNSIgeT0iMzkiPkhvbWU8L3RleHQ+PHRleHQgeD0iMzIwIiB5PSIzOSI+R3VpZGVzPC90ZXh0Pjx0ZXh0IHg9IjQxNSIgeT0iMzkiPlJlZmVyZW5jZXM8L3RleHQ+PHRleHQgeD0iNTQwIiB5PSIzOSI+UHJvZHVjdHM8L3RleHQ+PHRleHQgeD0iMTEwMCIgeT0iMzkiPlNpZ24gdXA8L3RleHQ+PC9nPjxyZWN0IHg9IjU1IiB5PSIxNDciIHdpZHRoPSIxNzgiIGhlaWdodD0iMjgiIHJ4PSIxNCIgZmlsbD0iI2VkZjFmYSIvPjx0ZXh0IHg9IjczIiB5PSIxNjYiIGZpbGw9IiM2ZDgwYTMiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxMiI+WU9VUiBERVZFTE9QRVIgU1BBQ0U8L3RleHQ+PGcgZmlsbD0iIzIwMmE0MCIgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjY2IiBmb250LXdlaWdodD0iNjAwIj48dGV4dCB4PSI1NSIgeT0iMjY1Ij5CdWlsZCBzb21ldGhpbmc8L3RleHQ+PHRleHQgeD0iNTUiIHk9IjM0NCI+d29ydGggc2hhcmluZy48L3RleHQ+PC9nPjxnIGZpbGw9IiM4NzkwYTAiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIyMCI+PHRleHQgeD0iNTciIHk9IjQwNSI+QSBjbGVhciBzdGFydGluZyBwb2ludCBmb3IgeW91ciBuZXh0IGdyZWF0IGlkZWEuPC90ZXh0Pjx0ZXh0IHg9IjU3IiB5PSI0MzciPkZpbmQgeW91ciBndWlkZXMsIGV4cGxvcmUsIGFuZCBjcmVhdGUuPC90ZXh0PjwvZz48cmVjdCB4PSI1NiIgeT0iNDg0IiB3aWR0aD0iMTYwIiBoZWlnaHQ9IjQ2IiByeD0iNyIgZmlsbD0iIzYzN2RhNSIvPjx0ZXh0IHg9IjgyIiB5PSI1MTMiIGZpbGw9IndoaXRlIiBmb250LWZhbWlseT0iQXJpYWwiIGZvbnQtc2l6ZT0iMTUiPkdldCBzdGFydGVkPC90ZXh0PjxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKDc4NSAyMDApIj48cmVjdCB4PSI1NSIgeT0iNSIgd2lkdGg9IjI0NSIgaGVpZ2h0PSIyNjAiIHJ4PSIyMCIgZmlsbD0iI2VkZjFmYSIgdHJhbnNmb3JtPSJyb3RhdGUoMTIgMTgwIDEzMCkiLz48cmVjdCB4PSIxMCIgeT0iNjAiIHdpZHRoPSIyNDUiIGhlaWdodD0iMjYwIiByeD0iMjAiIGZpbGw9IiNmZmYiIHN0cm9rZT0iI2Q4ZGZlZCIvPjxyZWN0IHg9IjQwIiB5PSIxMDAiIHdpZHRoPSIxMTAiIGhlaWdodD0iMTQiIHJ4PSI3IiBmaWxsPSIjOGZhN2NjIi8+PHJlY3QgeD0iNDAiIHk9IjE0MSIgd2lkdGg9IjE4MCIgaGVpZ2h0PSI5IiByeD0iNCIgZmlsbD0iI2Q4ZGZlZCIvPjxyZWN0IHg9IjQwIiB5PSIxNjYiIHdpZHRoPSIxNDAiIGhlaWdodD0iOSIgcng9IjQiIGZpbGw9IiNkOGRmZWQiLz48cmVjdCB4PSI0MCIgeT0iMjA2IiB3aWR0aD0iMTgwIiBoZWlnaHQ9Ijc0IiByeD0iOCIgZmlsbD0iI2YxZjRmYSIvPjwvZz48cGF0aCBkPSJNNTUgNjM1aDExNzAiIHN0cm9rZT0iI2U2ZWFmMSIvPjxnIGZpbGw9IiNmZmYiIHN0cm9rZT0iI2UwZTZmMCI+PHJlY3QgeD0iNTUiIHk9IjY4MCIgd2lkdGg9IjM2MCIgaGVpZ2h0PSIxOTAiIHJ4PSIxMiIvPjxyZWN0IHg9IjQ2MCIgeT0iNjgwIiB3aWR0aD0iMzYwIiBoZWlnaHQ9IjE5MCIgcng9IjEyIi8+PHJlY3QgeD0iODY1IiB5PSI2ODAiIHdpZHRoPSIzNjAiIGhlaWdodD0iMTkwIiByeD0iMTIiLz48L2c+PGcgZm9udC1mYW1pbHk9IkFyaWFsIiBmb250LXNpemU9IjIzIiBmaWxsPSIjMmUzOTRkIj48dGV4dCB4PSI4NSIgeT0iNzQxIj5HZXR0aW5nIHN0YXJ0ZWQ8L3RleHQ+PHRleHQgeD0iNDkwIiB5PSI3NDEiPkV4cGxvcmUgdGhlIGd1aWRlczwvdGV4dD48dGV4dCB4PSI4OTUiIHk9Ijc0MSI+VHJ5IHNvbWV0aGluZyBuZXc8L3RleHQ+PC9nPjxnIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIxNSIgZmlsbD0iIzhiOTVhNSI+PHRleHQgeD0iODUiIHk9Ijc4MiI+RmluZCB5b3VyIHdheSBhcm91bmQuPC90ZXh0Pjx0ZXh0IHg9IjQ5MCIgeT0iNzgyIj5BIGxpdHRsZSBoZWxwIGZvciBldmVyeSBzdGVwLjwvdGV4dD48dGV4dCB4PSI4OTUiIHk9Ijc4MiI+WW91ciBuZXh0IGlkZWEgc3RhcnRzIGhlcmUuPC90ZXh0PjwvZz48L3N2Zz4=" alt="Fictional Oakridge documentation starter preview"><figcaption>Docs starter · sample branding</figcaption></section>
        <section class="pv" data-v="1"><i data-p="view" data-set="consumer" data-view="1" data-b="6" data-o="1" hidden></i><header class="pv-head"><div><h4>Products</h4><p>Browse APIs by gateway</p></div><span class="new">New</span><small>Sample data</small></header><div class="pgrid"><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.18a8,8,0,0,1-4.16-7V80.18a8,8,0,0,1,.7-3.25Z" opacity=".2"/><path d="M223.68,66.15,135.68,18a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32l80.34,44-29.77,16.3-80.35-44ZM128,120,47.66,76l33.9-18.56,80.34,44ZM40,90l80,43.78v85.79L40,175.82Zm176,85.78h0l-80,43.79V133.82l32-17.51V152a8,8,0,0,0,16,0V107.55L216,90v85.77Z"/></svg></span><b>Payments</b><span class="pill">Apigee</span></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.18a8,8,0,0,1-4.16-7V80.18a8,8,0,0,1,.7-3.25Z" opacity=".2"/><path d="M223.68,66.15,135.68,18a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32l80.34,44-29.77,16.3-80.35-44ZM128,120,47.66,76l33.9-18.56,80.34,44ZM40,90l80,43.78v85.79L40,175.82Zm176,85.78h0l-80,43.79V133.82l32-17.51V152a8,8,0,0,0,16,0V107.55L216,90v85.77Z"/></svg></span><b>Loans Service</b><span class="pill">Kong</span></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.18a8,8,0,0,1-4.16-7V80.18a8,8,0,0,1,.7-3.25Z" opacity=".2"/><path d="M223.68,66.15,135.68,18a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32l80.34,44-29.77,16.3-80.35-44ZM128,120,47.66,76l33.9-18.56,80.34,44ZM40,90l80,43.78v85.79L40,175.82Zm176,85.78h0l-80,43.79V133.82l32-17.51V152a8,8,0,0,0,16,0V107.55L216,90v85.77Z"/></svg></span><b>Notifications</b><span class="pill">Kong</span></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.18a8,8,0,0,1-4.16-7V80.18a8,8,0,0,1,.7-3.25Z" opacity=".2"/><path d="M223.68,66.15,135.68,18a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32l80.34,44-29.77,16.3-80.35-44ZM128,120,47.66,76l33.9-18.56,80.34,44ZM40,90l80,43.78v85.79L40,175.82Zm176,85.78h0l-80,43.79V133.82l32-17.51V152a8,8,0,0,0,16,0V107.55L216,90v85.77Z"/></svg></span><b>FX Rates</b><span class="pill">Azure</span></article></div></section>
        <section class="pv" data-v="2"><i data-p="view" data-set="consumer" data-view="2" data-b="7" data-o="1" hidden></i><header class="pv-head"><div><h4>Packages</h4><p>Endpoints, pricing and reviews</p></div><span class="new">New</span><small>Sample data</small></header><div class="pgrid"><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,80l-96,56L32,80l96-56Z" opacity=".2"/><path d="M230.91,172A8,8,0,0,1,228,182.91l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,36,169.09l92,53.65,92-53.65A8,8,0,0,1,230.91,172ZM220,121.09l-92,53.65L36,121.09A8,8,0,0,0,28,134.91l96,56a8,8,0,0,0,8.06,0l96-56A8,8,0,1,0,220,121.09ZM24,80a8,8,0,0,1,4-6.91l96-56a8,8,0,0,1,8.06,0l96,56a8,8,0,0,1,0,13.82l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,24,80Zm23.88,0L128,126.74,208.12,80,128,33.26Z"/></svg></span><b>Payments Essentials</b><span class="pill">Payments</span></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,80l-96,56L32,80l96-56Z" opacity=".2"/><path d="M230.91,172A8,8,0,0,1,228,182.91l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,36,169.09l92,53.65,92-53.65A8,8,0,0,1,230.91,172ZM220,121.09l-92,53.65L36,121.09A8,8,0,0,0,28,134.91l96,56a8,8,0,0,0,8.06,0l96-56A8,8,0,1,0,220,121.09ZM24,80a8,8,0,0,1,4-6.91l96-56a8,8,0,0,1,8.06,0l96,56a8,8,0,0,1,0,13.82l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,24,80Zm23.88,0L128,126.74,208.12,80,128,33.26Z"/></svg></span><b>Lending Pro</b><span class="pill">Loan Services</span></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,80l-96,56L32,80l96-56Z" opacity=".2"/><path d="M230.91,172A8,8,0,0,1,228,182.91l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,36,169.09l92,53.65,92-53.65A8,8,0,0,1,230.91,172ZM220,121.09l-92,53.65L36,121.09A8,8,0,0,0,28,134.91l96,56a8,8,0,0,0,8.06,0l96-56A8,8,0,1,0,220,121.09ZM24,80a8,8,0,0,1,4-6.91l96-56a8,8,0,0,1,8.06,0l96,56a8,8,0,0,1,0,13.82l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,24,80Zm23.88,0L128,126.74,208.12,80,128,33.26Z"/></svg></span><b>Card Services</b><span class="pill">Cards</span></article><article><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,80l-96,56L32,80l96-56Z" opacity=".2"/><path d="M230.91,172A8,8,0,0,1,228,182.91l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,36,169.09l92,53.65,92-53.65A8,8,0,0,1,230.91,172ZM220,121.09l-92,53.65L36,121.09A8,8,0,0,0,28,134.91l96,56a8,8,0,0,0,8.06,0l96-56A8,8,0,1,0,220,121.09ZM24,80a8,8,0,0,1,4-6.91l96-56a8,8,0,0,1,8.06,0l96,56a8,8,0,0,1,0,13.82l-96,56a8,8,0,0,1-8.06,0l-96-56A8,8,0,0,1,24,80Zm23.88,0L128,126.74,208.12,80,128,33.26Z"/></svg></span><b>Market Data Feed</b><span class="pill">Market Data</span></article></div></section>
        <section class="pv" data-v="3"><i data-p="view" data-set="consumer" data-view="3" data-b="8" data-o="1" hidden></i><header class="pv-head"><div><h4>My Apps</h4><p>Create apps and manage credentials</p></div><span class="new">New</span><small>Sample data</small></header><div class="plist"><div><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M64,64l40,120H24ZM200,76a44,44,0,1,0-44,44A44,44,0,0,0,200,76Zm-64,76v56h88V152Z" opacity=".2"/><path d="M224,144H136a8,8,0,0,0-8,8v56a8,8,0,0,0,8,8h88a8,8,0,0,0,8-8V152A8,8,0,0,0,224,144Zm-8,56H144V160h72ZM71.59,61.47a8,8,0,0,0-15.18,0l-40,120A8,8,0,0,0,24,192h80a8,8,0,0,0,7.59-10.53ZM35.1,176,64,89.3,92.9,176ZM208,76a52,52,0,1,0-52,52A52.06,52.06,0,0,0,208,76Zm-88,0a36,36,0,1,1,36,36A36,36,0,0,1,120,76Z"/></svg></span><span class="pl-m"><b>Retail_Checkout</b></span><span class="pill">Apigee</span><span class="st approved">Approved</span></div><div><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M64,64l40,120H24ZM200,76a44,44,0,1,0-44,44A44,44,0,0,0,200,76Zm-64,76v56h88V152Z" opacity=".2"/><path d="M224,144H136a8,8,0,0,0-8,8v56a8,8,0,0,0,8,8h88a8,8,0,0,0,8-8V152A8,8,0,0,0,224,144Zm-8,56H144V160h72ZM71.59,61.47a8,8,0,0,0-15.18,0l-40,120A8,8,0,0,0,24,192h80a8,8,0,0,0,7.59-10.53ZM35.1,176,64,89.3,92.9,176ZM208,76a52,52,0,1,0-52,52A52.06,52.06,0,0,0,208,76Zm-88,0a36,36,0,1,1,36,36A36,36,0,0,1,120,76Z"/></svg></span><span class="pl-m"><b>Partner_Onboarding</b></span><span class="pill">Apigee</span><span class="st pending">Pending</span></div><div><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M64,64l40,120H24ZM200,76a44,44,0,1,0-44,44A44,44,0,0,0,200,76Zm-64,76v56h88V152Z" opacity=".2"/><path d="M224,144H136a8,8,0,0,0-8,8v56a8,8,0,0,0,8,8h88a8,8,0,0,0,8-8V152A8,8,0,0,0,224,144Zm-8,56H144V160h72ZM71.59,61.47a8,8,0,0,0-15.18,0l-40,120A8,8,0,0,0,24,192h80a8,8,0,0,0,7.59-10.53ZM35.1,176,64,89.3,92.9,176ZM208,76a52,52,0,1,0-52,52A52.06,52.06,0,0,0,208,76Zm-88,0a36,36,0,1,1,36,36A36,36,0,0,1,120,76Z"/></svg></span><span class="pl-m"><b>Loan Origination</b></span><span class="pill">Kong</span><span class="st approved">Approved</span></div><div><span class="ico"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M64,64l40,120H24ZM200,76a44,44,0,1,0-44,44A44,44,0,0,0,200,76Zm-64,76v56h88V152Z" opacity=".2"/><path d="M224,144H136a8,8,0,0,0-8,8v56a8,8,0,0,0,8,8h88a8,8,0,0,0,8-8V152A8,8,0,0,0,224,144Zm-8,56H144V160h72ZM71.59,61.47a8,8,0,0,0-15.18,0l-40,120A8,8,0,0,0,24,192h80a8,8,0,0,0,7.59-10.53ZM35.1,176,64,89.3,92.9,176ZM208,76a52,52,0,1,0-52,52A52.06,52.06,0,0,0,208,76Zm-88,0a36,36,0,1,1,36,36A36,36,0,0,1,120,76Z"/></svg></span><span class="pl-m"><b>FX_Dashboard</b></span><span class="pill">Azure</span><span class="st approved">Approved</span></div></div></section>
      </div></figure>
  </section><section class="scene plans-scene" aria-label="Pricing plans"><i data-p="tab" data-tab="2" data-b="9" hidden></i>
    <div class="plans-head" data-b="9"><span class="tag" data-p="type">PLANS</span><h3 data-p="type">One product.<br>Three plans.</h3></div>
    <div class="ladder"><article class="plan-card c0" data-b="9" data-p="block"><div class="pc-top"><span class="pc-level" aria-hidden="true"><i class="on"></i><i class=""></i><i class=""></i></span><span class="pc-ic"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M94.81,192,65.36,214.24a8,8,0,0,1-12.81-4.51L40.19,154.1a8,8,0,0,1,1.66-6.86l30.31-36.33C71,134.25,76.7,161.43,94.81,192Zm119.34-44.76-30.31-36.33c1.21,23.34-4.54,50.52-22.65,81.09l29.45,22.24a8,8,0,0,0,12.81-4.51l12.36-55.63A8,8,0,0,0,214.15,147.24Z" opacity=".2"/><path d="M152,224a8,8,0,0,1-8,8H112a8,8,0,0,1,0-16h32A8,8,0,0,1,152,224ZM128,112a12,12,0,1,0-12-12A12,12,0,0,0,128,112Zm95.62,43.83-12.36,55.63a16,16,0,0,1-25.51,9.11L158.51,200h-61L70.25,220.57a16,16,0,0,1-25.51-9.11L32.38,155.83a16.09,16.09,0,0,1,3.32-13.71l28.56-34.26a123.07,123.07,0,0,1,8.57-36.67c12.9-32.34,36-52.63,45.37-59.85a16,16,0,0,1,19.6,0c9.34,7.22,32.47,27.51,45.37,59.85a123.07,123.07,0,0,1,8.57,36.67l28.56,34.26A16.09,16.09,0,0,1,223.62,155.83ZM99.43,184h57.14c21.12-37.54,25.07-73.48,11.74-106.88C156.55,47.64,134.49,29,128,24c-6.51,5-28.57,23.64-40.33,53.12C74.36,110.52,78.31,146.46,99.43,184Zm-15,5.85Q68.28,160.5,64.83,132.16L48,152.36,60.36,208l.18-.13ZM208,152.36l-16.83-20.2q-3.42,28.28-19.56,57.69l23.85,18,.18.13Z"/></svg></span></div><h4>Free</h4><p>Docs starter</p><ul class="pc-feats"><li class="pf" style="--i:0"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,56V200H160a32,32,0,0,0-32,32,32,32,0,0,0-32-32H24V56H96a32,32,0,0,1,32,32,32,32,0,0,1,32-32Z" opacity=".2"/><path d="M232,48H160a40,40,0,0,0-32,16A40,40,0,0,0,96,48H24a8,8,0,0,0-8,8V200a8,8,0,0,0,8,8H96a24,24,0,0,1,24,24,8,8,0,0,0,16,0,24,24,0,0,1,24-24h72a8,8,0,0,0,8-8V56A8,8,0,0,0,232,48ZM96,192H32V64H96a24,24,0,0,1,24,24V200A39.81,39.81,0,0,0,96,192Zm128,0H160a39.81,39.81,0,0,0-24,8V88a24,24,0,0,1,24-24h64Z"/></svg></span>Guides</li><li class="pf" style="--i:1"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M240,128c-64,0,0,88-64,88H80c-64,0,0-88-64-88,64,0,0-88,64-88h96C240,40,176,128,240,128Z" opacity=".2"/><path d="M43.18,128a29.78,29.78,0,0,1,8,10.26c4.8,9.9,4.8,22,4.8,33.74,0,24.31,1,36,24,36a8,8,0,0,1,0,16c-17.48,0-29.32-6.14-35.2-18.26-4.8-9.9-4.8-22-4.8-33.74,0-24.31-1-36-24-36a8,8,0,0,1,0-16c23,0,24-11.69,24-36,0-11.72,0-23.84,4.8-33.74C50.68,38.14,62.52,32,80,32a8,8,0,0,1,0,16C57,48,56,59.69,56,84c0,11.72,0,23.84-4.8,33.74A29.78,29.78,0,0,1,43.18,128ZM240,120c-23,0-24-11.69-24-36,0-11.72,0-23.84-4.8-33.74C205.32,38.14,193.48,32,176,32a8,8,0,0,0,0,16c23,0,24,11.69,24,36,0,11.72,0,23.84,4.8,33.74a29.78,29.78,0,0,0,8,10.26,29.78,29.78,0,0,0-8,10.26c-4.8,9.9-4.8,22-4.8,33.74,0,24.31-1,36-24,36a8,8,0,0,0,0,16c17.48,0,29.32-6.14,35.2-18.26,4.8-9.9,4.8-22,4.8-33.74,0-24.31,1-36,24-36a8,8,0,0,0,0-16Z"/></svg></span>References</li><li class="pf" style="--i:2"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.16a8,8,0,0,1-4.16-7V80.2a8,8,0,0,1,.7-3.27Z" opacity=".2"/><path d="M223.68,66.15,135.68,18h0a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32h0l80.34,44L128,120,47.66,76ZM40,90l80,43.78v85.79L40,175.82Zm96,129.57V133.82L216,90v85.78Z"/></svg></span>Recipes</li><li class="pf" style="--i:3"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M104,104V208H40a8,8,0,0,1-8-8V104Z" opacity=".2"/><path d="M216,40H40A16,16,0,0,0,24,56V200a16,16,0,0,0,16,16H216a16,16,0,0,0,16-16V56A16,16,0,0,0,216,40Zm0,16V96H40V56ZM40,112H96v88H40Zm176,88H112V112H216v88Z"/></svg></span>Docs starter</li></ul></article><article class="plan-card c1" data-b="10" data-p="block"><div class="pc-top"><span class="pc-level" aria-hidden="true"><i class="on"></i><i class="on"></i><i class=""></i></span><span class="pc-ic"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M40,184h64v24a8,8,0,0,1-8,8H48a8,8,0,0,1-8-8ZM208,40H160a8,8,0,0,0-8,8V208a8,8,0,0,0,8,8h48a8,8,0,0,0,8-8V48A8,8,0,0,0,208,40Z" opacity=".2"/><path d="M208,32H160a16,16,0,0,0-16,16V208a16,16,0,0,0,16,16h48a16,16,0,0,0,16-16V48A16,16,0,0,0,208,32Zm0,176H160V176h24a8,8,0,0,0,0-16H160V136h24a8,8,0,0,0,0-16H160V96h24a8,8,0,0,0,0-16H160V48h48V208ZM77.66,26.34a8,8,0,0,0-11.32,0l-32,32A8,8,0,0,0,32,64V208a16,16,0,0,0,16,16H96a16,16,0,0,0,16-16V64a8,8,0,0,0-2.34-5.66ZM48,176V80H64v96ZM80,80H96v96H80ZM72,43.31,92.69,64H51.31ZM48,208V192H96v16Z"/></svg></span></div><h4>Premium</h4><p>Visual customization</p><span class="pc-inh"><b>+</b> Everything in Free</span><span class="pc-held"><i title="Guides"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,56V200H160a32,32,0,0,0-32,32,32,32,0,0,0-32-32H24V56H96a32,32,0,0,1,32,32,32,32,0,0,1,32-32Z" opacity=".2"/><path d="M232,48H160a40,40,0,0,0-32,16A40,40,0,0,0,96,48H24a8,8,0,0,0-8,8V200a8,8,0,0,0,8,8H96a24,24,0,0,1,24,24,8,8,0,0,0,16,0,24,24,0,0,1,24-24h72a8,8,0,0,0,8-8V56A8,8,0,0,0,232,48ZM96,192H32V64H96a24,24,0,0,1,24,24V200A39.81,39.81,0,0,0,96,192Zm128,0H160a39.81,39.81,0,0,0-24,8V88a24,24,0,0,1,24-24h64Z"/></svg></i><i title="References"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M240,128c-64,0,0,88-64,88H80c-64,0,0-88-64-88,64,0,0-88,64-88h96C240,40,176,128,240,128Z" opacity=".2"/><path d="M43.18,128a29.78,29.78,0,0,1,8,10.26c4.8,9.9,4.8,22,4.8,33.74,0,24.31,1,36,24,36a8,8,0,0,1,0,16c-17.48,0-29.32-6.14-35.2-18.26-4.8-9.9-4.8-22-4.8-33.74,0-24.31-1-36-24-36a8,8,0,0,1,0-16c23,0,24-11.69,24-36,0-11.72,0-23.84,4.8-33.74C50.68,38.14,62.52,32,80,32a8,8,0,0,1,0,16C57,48,56,59.69,56,84c0,11.72,0,23.84-4.8,33.74A29.78,29.78,0,0,1,43.18,128ZM240,120c-23,0-24-11.69-24-36,0-11.72,0-23.84-4.8-33.74C205.32,38.14,193.48,32,176,32a8,8,0,0,0,0,16c23,0,24,11.69,24,36,0,11.72,0,23.84,4.8,33.74a29.78,29.78,0,0,0,8,10.26,29.78,29.78,0,0,0-8,10.26c-4.8,9.9-4.8,22-4.8,33.74,0,24.31-1,36-24,36a8,8,0,0,0,0,16c17.48,0,29.32-6.14,35.2-18.26,4.8-9.9,4.8-22,4.8-33.74,0-24.31,1-36,24-36a8,8,0,0,0,0-16Z"/></svg></i><i title="Recipes"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.16a8,8,0,0,1-4.16-7V80.2a8,8,0,0,1,.7-3.27Z" opacity=".2"/><path d="M223.68,66.15,135.68,18h0a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32h0l80.34,44L128,120,47.66,76ZM40,90l80,43.78v85.79L40,175.82Zm96,129.57V133.82L216,90v85.78Z"/></svg></i><i title="Docs starter"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M104,104V208H40a8,8,0,0,1-8-8V104Z" opacity=".2"/><path d="M216,40H40A16,16,0,0,0,24,56V200a16,16,0,0,0,16,16H216a16,16,0,0,0,16-16V56A16,16,0,0,0,216,40Zm0,16V96H40V56ZM40,112H96v88H40Zm176,88H112V112H216v88Z"/></svg></i></span><ul class="pc-feats"><li class="pf" style="--i:0"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,127.17a96.48,96.48,0,0,1-2.39,22.18A24,24,0,0,1,198.21,168H152a24,24,0,0,0-24,24,24,24,0,0,1-32,22.61C58.73,201.44,32,169.81,32,128a96,96,0,0,1,95-96C179.84,31.47,223.55,74.35,224,127.17Z" opacity=".2"/><path d="M200.77,53.89A103.27,103.27,0,0,0,128,24h-1.07A104,104,0,0,0,24,128c0,43,26.58,79.06,69.36,94.17A32,32,0,0,0,136,192a16,16,0,0,1,16-16h46.21a31.81,31.81,0,0,0,31.2-24.88,104.43,104.43,0,0,0,2.59-24A103.28,103.28,0,0,0,200.77,53.89Zm13,93.71A15.89,15.89,0,0,1,198.21,160H152a32,32,0,0,0-32,32,16,16,0,0,1-21.31,15.07C62.49,194.3,40,164,40,128a88,88,0,0,1,87.09-88h.9a88.35,88.35,0,0,1,88,87.25A88.86,88.86,0,0,1,213.81,147.6ZM140,76a12,12,0,1,1-12-12A12,12,0,0,1,140,76ZM96,100A12,12,0,1,1,84,88,12,12,0,0,1,96,100Zm0,56a12,12,0,1,1-12-12A12,12,0,0,1,96,156Zm88-56a12,12,0,1,1-12-12A12,12,0,0,1,184,100Z"/></svg></span>Page editors</li><li class="pf" style="--i:1"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,164c0,15.46-14.33,28-32,28s-32-12.54-32-28,14.33-28,32-28S232,148.54,232,164ZM34.82,152h90.36L80,56Z" opacity=".2"/><path d="M87.24,52.59a8,8,0,0,0-14.48,0l-64,136a8,8,0,1,0,14.48,6.81L39.9,160h80.2l16.66,35.4a8,8,0,1,0,14.48-6.81ZM47.43,144,80,74.79,112.57,144ZM200,96c-12.76,0-22.73,3.47-29.63,10.32a8,8,0,0,0,11.26,11.36c3.8-3.77,10-5.68,18.37-5.68,13.23,0,24,9,24,20v3.22A42.76,42.76,0,0,0,200,128c-22.06,0-40,16.15-40,36s17.94,36,40,36a42.73,42.73,0,0,0,24-7.25,8,8,0,0,0,16-.75V132C240,112.15,222.06,96,200,96Zm0,88c-13.23,0-24-9-24-20s10.77-20,24-20,24,9,24,20S213.23,184,200,184Z"/></svg></span>Custom fonts</li><li class="pf" style="--i:2"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M208,72V184a8,8,0,0,1-8,8H176V104L136,64H80V40a8,8,0,0,1,8-8h80Z" opacity=".2"/><path d="M213.66,66.34l-40-40A8,8,0,0,0,168,24H88A16,16,0,0,0,72,40V56H56A16,16,0,0,0,40,72V216a16,16,0,0,0,16,16H168a16,16,0,0,0,16-16V200h16a16,16,0,0,0,16-16V72A8,8,0,0,0,213.66,66.34ZM168,216H56V72h76.69L168,107.31v84.53c0,.06,0,.11,0,.16s0,.1,0,.16V216Zm32-32H184V104a8,8,0,0,0-2.34-5.66l-40-40A8,8,0,0,0,136,56H88V40h76.69L200,75.31Zm-56-32a8,8,0,0,1-8,8H88a8,8,0,0,1,0-16h48A8,8,0,0,1,144,152Zm0,32a8,8,0,0,1-8,8H88a8,8,0,0,1,0-16h48A8,8,0,0,1,144,184Z"/></svg></span>Saved templates</li><li class="pf" style="--i:3"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M216,64V192H128V64Z" opacity=".2"/><path d="M224,128a8,8,0,0,1-8,8H128a8,8,0,0,1,0-16h88A8,8,0,0,1,224,128ZM128,72h88a8,8,0,0,0,0-16H128a8,8,0,0,0,0,16Zm88,112H128a8,8,0,0,0,0,16h88a8,8,0,0,0,0-16ZM82.34,42.34,56,68.69,45.66,58.34A8,8,0,0,0,34.34,69.66l16,16a8,8,0,0,0,11.32,0l32-32A8,8,0,0,0,82.34,42.34Zm0,64L56,132.69,45.66,122.34a8,8,0,0,0-11.32,11.32l16,16a8,8,0,0,0,11.32,0l32-32a8,8,0,0,0-11.32-11.32Zm0,64L56,196.69,45.66,186.34a8,8,0,0,0-11.32,11.32l16,16a8,8,0,0,0,11.32,0l32-32a8,8,0,0,0-11.32-11.32Z"/></svg></span>Approval workflow</li></ul></article><article class="plan-card c2" data-b="11" data-p="block"><div class="pc-top"><span class="pc-level" aria-hidden="true"><i class="on"></i><i class="on"></i><i class="on"></i></span><span class="pc-ic"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M216.71,99.73l-15.6,93.59a8,8,0,0,1-7.89,6.68H62.78a8,8,0,0,1-7.89-6.68L39.29,99.73l.08,0a19.82,19.82,0,0,0,9.22-4.16h0L88,144l32-73.65h0a20,20,0,0,0,15.92,0h0L168,144l39.39-48.48h0a19.82,19.82,0,0,0,9.22,4.16Z" opacity=".2"/><path d="M248,80a28,28,0,1,0-51.12,15.77l-26.79,33L146,73.4a28,28,0,1,0-36.06,0L85.91,128.74l-26.79-33a28,28,0,1,0-26.6,12L47,194.63A16,16,0,0,0,62.78,208H193.22A16,16,0,0,0,209,194.63l14.47-86.85A28,28,0,0,0,248,80ZM128,40a12,12,0,1,1-12,12A12,12,0,0,1,128,40ZM24,80A12,12,0,1,1,36,92,12,12,0,0,1,24,80ZM193.22,192H62.78L48.86,108.52,81.79,149A8,8,0,0,0,88,152a7.83,7.83,0,0,0,1.08-.07,8,8,0,0,0,6.26-4.74l29.3-67.4a27,27,0,0,0,6.72,0l29.3,67.4a8,8,0,0,0,6.26,4.74A7.83,7.83,0,0,0,168,152a8,8,0,0,0,6.21-3l32.93-40.52ZM220,92a12,12,0,1,1,12-12A12,12,0,0,1,220,92Z"/></svg></span></div><h4>Enterprise</h4><p>API access + custom HTML/CSS</p><span class="pc-inh"><b>+</b> Everything in Premium</span><span class="pc-held"><i title="Guides"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,56V200H160a32,32,0,0,0-32,32,32,32,0,0,0-32-32H24V56H96a32,32,0,0,1,32,32,32,32,0,0,1,32-32Z" opacity=".2"/><path d="M232,48H160a40,40,0,0,0-32,16A40,40,0,0,0,96,48H24a8,8,0,0,0-8,8V200a8,8,0,0,0,8,8H96a24,24,0,0,1,24,24,8,8,0,0,0,16,0,24,24,0,0,1,24-24h72a8,8,0,0,0,8-8V56A8,8,0,0,0,232,48ZM96,192H32V64H96a24,24,0,0,1,24,24V200A39.81,39.81,0,0,0,96,192Zm128,0H160a39.81,39.81,0,0,0-24,8V88a24,24,0,0,1,24-24h64Z"/></svg></i><i title="References"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M240,128c-64,0,0,88-64,88H80c-64,0,0-88-64-88,64,0,0-88,64-88h96C240,40,176,128,240,128Z" opacity=".2"/><path d="M43.18,128a29.78,29.78,0,0,1,8,10.26c4.8,9.9,4.8,22,4.8,33.74,0,24.31,1,36,24,36a8,8,0,0,1,0,16c-17.48,0-29.32-6.14-35.2-18.26-4.8-9.9-4.8-22-4.8-33.74,0-24.31-1-36-24-36a8,8,0,0,1,0-16c23,0,24-11.69,24-36,0-11.72,0-23.84,4.8-33.74C50.68,38.14,62.52,32,80,32a8,8,0,0,1,0,16C57,48,56,59.69,56,84c0,11.72,0,23.84-4.8,33.74A29.78,29.78,0,0,1,43.18,128ZM240,120c-23,0-24-11.69-24-36,0-11.72,0-23.84-4.8-33.74C205.32,38.14,193.48,32,176,32a8,8,0,0,0,0,16c23,0,24,11.69,24,36,0,11.72,0,23.84,4.8,33.74a29.78,29.78,0,0,0,8,10.26,29.78,29.78,0,0,0-8,10.26c-4.8,9.9-4.8,22-4.8,33.74,0,24.31-1,36-24,36a8,8,0,0,0,0,16c17.48,0,29.32-6.14,35.2-18.26,4.8-9.9,4.8-22,4.8-33.74,0-24.31,1-36,24-36a8,8,0,0,0,0-16Z"/></svg></i><i title="Recipes"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M128,129.09V232a8,8,0,0,1-3.84-1l-88-48.16a8,8,0,0,1-4.16-7V80.2a8,8,0,0,1,.7-3.27Z" opacity=".2"/><path d="M223.68,66.15,135.68,18h0a15.88,15.88,0,0,0-15.36,0l-88,48.17a16,16,0,0,0-8.32,14v95.64a16,16,0,0,0,8.32,14l88,48.17a15.88,15.88,0,0,0,15.36,0l88-48.17a16,16,0,0,0,8.32-14V80.18A16,16,0,0,0,223.68,66.15ZM128,32h0l80.34,44L128,120,47.66,76ZM40,90l80,43.78v85.79L40,175.82Zm96,129.57V133.82L216,90v85.78Z"/></svg></i><i title="Docs starter"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M104,104V208H40a8,8,0,0,1-8-8V104Z" opacity=".2"/><path d="M216,40H40A16,16,0,0,0,24,56V200a16,16,0,0,0,16,16H216a16,16,0,0,0,16-16V56A16,16,0,0,0,216,40Zm0,16V96H40V56ZM40,112H96v88H40Zm176,88H112V112H216v88Z"/></svg></i><i title="Page editors"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M224,127.17a96.48,96.48,0,0,1-2.39,22.18A24,24,0,0,1,198.21,168H152a24,24,0,0,0-24,24,24,24,0,0,1-32,22.61C58.73,201.44,32,169.81,32,128a96,96,0,0,1,95-96C179.84,31.47,223.55,74.35,224,127.17Z" opacity=".2"/><path d="M200.77,53.89A103.27,103.27,0,0,0,128,24h-1.07A104,104,0,0,0,24,128c0,43,26.58,79.06,69.36,94.17A32,32,0,0,0,136,192a16,16,0,0,1,16-16h46.21a31.81,31.81,0,0,0,31.2-24.88,104.43,104.43,0,0,0,2.59-24A103.28,103.28,0,0,0,200.77,53.89Zm13,93.71A15.89,15.89,0,0,1,198.21,160H152a32,32,0,0,0-32,32,16,16,0,0,1-21.31,15.07C62.49,194.3,40,164,40,128a88,88,0,0,1,87.09-88h.9a88.35,88.35,0,0,1,88,87.25A88.86,88.86,0,0,1,213.81,147.6ZM140,76a12,12,0,1,1-12-12A12,12,0,0,1,140,76ZM96,100A12,12,0,1,1,84,88,12,12,0,0,1,96,100Zm0,56a12,12,0,1,1-12-12A12,12,0,0,1,96,156Zm88-56a12,12,0,1,1-12-12A12,12,0,0,1,184,100Z"/></svg></i><i title="Custom fonts"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M232,164c0,15.46-14.33,28-32,28s-32-12.54-32-28,14.33-28,32-28S232,148.54,232,164ZM34.82,152h90.36L80,56Z" opacity=".2"/><path d="M87.24,52.59a8,8,0,0,0-14.48,0l-64,136a8,8,0,1,0,14.48,6.81L39.9,160h80.2l16.66,35.4a8,8,0,1,0,14.48-6.81ZM47.43,144,80,74.79,112.57,144ZM200,96c-12.76,0-22.73,3.47-29.63,10.32a8,8,0,0,0,11.26,11.36c3.8-3.77,10-5.68,18.37-5.68,13.23,0,24,9,24,20v3.22A42.76,42.76,0,0,0,200,128c-22.06,0-40,16.15-40,36s17.94,36,40,36a42.73,42.73,0,0,0,24-7.25,8,8,0,0,0,16-.75V132C240,112.15,222.06,96,200,96Zm0,88c-13.23,0-24-9-24-20s10.77-20,24-20,24,9,24,20S213.23,184,200,184Z"/></svg></i><i title="Saved templates"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M208,72V184a8,8,0,0,1-8,8H176V104L136,64H80V40a8,8,0,0,1,8-8h80Z" opacity=".2"/><path d="M213.66,66.34l-40-40A8,8,0,0,0,168,24H88A16,16,0,0,0,72,40V56H56A16,16,0,0,0,40,72V216a16,16,0,0,0,16,16H168a16,16,0,0,0,16-16V200h16a16,16,0,0,0,16-16V72A8,8,0,0,0,213.66,66.34ZM168,216H56V72h76.69L168,107.31v84.53c0,.06,0,.11,0,.16s0,.1,0,.16V216Zm32-32H184V104a8,8,0,0,0-2.34-5.66l-40-40A8,8,0,0,0,136,56H88V40h76.69L200,75.31Zm-56-32a8,8,0,0,1-8,8H88a8,8,0,0,1,0-16h48A8,8,0,0,1,144,152Zm0,32a8,8,0,0,1-8,8H88a8,8,0,0,1,0-16h48A8,8,0,0,1,144,184Z"/></svg></i><i title="Approval workflow"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M216,64V192H128V64Z" opacity=".2"/><path d="M224,128a8,8,0,0,1-8,8H128a8,8,0,0,1,0-16h88A8,8,0,0,1,224,128ZM128,72h88a8,8,0,0,0,0-16H128a8,8,0,0,0,0,16Zm88,112H128a8,8,0,0,0,0,16h88a8,8,0,0,0,0-16ZM82.34,42.34,56,68.69,45.66,58.34A8,8,0,0,0,34.34,69.66l16,16a8,8,0,0,0,11.32,0l32-32A8,8,0,0,0,82.34,42.34Zm0,64L56,132.69,45.66,122.34a8,8,0,0,0-11.32,11.32l16,16a8,8,0,0,0,11.32,0l32-32a8,8,0,0,0-11.32-11.32Zm0,64L56,196.69,45.66,186.34a8,8,0,0,0-11.32,11.32l16,16a8,8,0,0,0,11.32,0l32-32a8,8,0,0,0-11.32-11.32Z"/></svg></i></span><ul class="pc-feats"><li class="pf" style="--i:0"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M76,124l56,56-29,29a24,24,0,0,1-33.94,0L47,186.91A24,24,0,0,1,47,153ZM209,69.09,186.91,47A24,24,0,0,0,153,47L124,76l56,56,29-29A24,24,0,0,0,209,69.09Z" opacity=".2"/><path d="M149.66,138.34a8,8,0,0,0-11.32,0L120,156.69,99.31,136l18.35-18.34a8,8,0,0,0-11.32-11.32L88,124.69,69.66,106.34a8,8,0,0,0-11.32,11.32L64.69,124,41.37,147.31a32,32,0,0,0,0,45.26l5.38,5.37-28.41,28.4a8,8,0,0,0,11.32,11.32l28.4-28.41,5.37,5.38a32,32,0,0,0,45.26,0L132,191.31l6.34,6.35a8,8,0,0,0,11.32-11.32L131.31,168l18.35-18.34A8,8,0,0,0,149.66,138.34Zm-52.29,65a16,16,0,0,1-22.62,0L52.69,181.25a16,16,0,0,1,0-22.62L76,135.31,120.69,180Zm140.29-185a8,8,0,0,0-11.32,0l-28.4,28.41-5.37-5.38a32.05,32.05,0,0,0-45.26,0L124,64.69l-6.34-6.35a8,8,0,0,0-11.32,11.32l80,80a8,8,0,0,0,11.32-11.32L191.31,132l23.32-23.31a32,32,0,0,0,0-45.26l-5.38-5.37,28.41-28.4A8,8,0,0,0,237.66,18.34Zm-34.35,79L180,120.69,135.31,76l23.32-23.31a16,16,0,0,1,22.62,0l22.06,22A16,16,0,0,1,203.31,97.37Z"/></svg></span>API access</li><li class="pf" style="--i:1"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M152,32V96a16,16,0,0,1-16,16H32A16,16,0,0,1,16,96V32A16,16,0,0,1,32,16H136A16,16,0,0,1,152,32Z" opacity=".2"/><path d="M58.34,101.66l-32-32a8,8,0,0,1,0-11.32l32-32A8,8,0,0,1,69.66,37.66L43.31,64,69.66,90.34a8,8,0,0,1-11.32,11.32Zm40,0a8,8,0,0,0,11.32,0l32-32a8,8,0,0,0,0-11.32l-32-32A8,8,0,0,0,98.34,37.66L124.69,64,98.34,90.34A8,8,0,0,0,98.34,101.66ZM200,40H176a8,8,0,0,0,0,16h24V200H56V136a8,8,0,0,0-16,0v64a16,16,0,0,0,16,16H200a16,16,0,0,0,16-16V56A16,16,0,0,0,200,40Z"/></svg></span>Custom HTML/CSS</li><li class="pf" style="--i:2"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M216,56v56c0,96-88,120-88,120S40,208,40,112V56a8,8,0,0,1,8-8H208A8,8,0,0,1,216,56Z" opacity=".2"/><path d="M208,40H48A16,16,0,0,0,32,56v56c0,52.72,25.52,84.67,46.93,102.19,23.06,18.86,46,25.26,47,25.53a8,8,0,0,0,4.2,0c1-.27,23.91-6.67,47-25.53C198.48,196.67,224,164.72,224,112V56A16,16,0,0,0,208,40Zm0,72c0,37.07-13.66,67.16-40.6,89.42A129.3,129.3,0,0,1,128,223.62a128.25,128.25,0,0,1-38.92-21.81C61.82,179.51,48,149.3,48,112l0-56,160,0ZM82.34,141.66a8,8,0,0,1,11.32-11.32L112,148.69l50.34-50.35a8,8,0,0,1,11.32,11.32l-56,56a8,8,0,0,1-11.32,0Z"/></svg></span>SSO</li><li class="pf" style="--i:3"><span class="pf-i"><svg viewBox="0 0 256 256" fill="currentColor" aria-hidden="true"><path d="M200,152l-40,40L96,176,40,136,72.68,70.63,128,56l55.32,14.63L183.6,72H144L98.34,116.29a8,8,0,0,0,1.38,12.42C117.23,139.9,141,139.13,160,120Z" opacity=".2"/><path d="M254.3,107.91,228.78,56.85a16,16,0,0,0-21.47-7.15L182.44,62.13,130.05,48.27a8.14,8.14,0,0,0-4.1,0L73.56,62.13,48.69,49.7a16,16,0,0,0-21.47,7.15L1.7,107.9a16,16,0,0,0,7.15,21.47l27,13.51,55.49,39.63a8.06,8.06,0,0,0,2.71,1.25l64,16a8,8,0,0,0,7.6-2.1l55.07-55.08,26.42-13.21a16,16,0,0,0,7.15-21.46Zm-54.89,33.37L165,113.72a8,8,0,0,0-10.68.61C136.51,132.27,116.66,130,104,122L147.24,80h31.81l27.21,54.41ZM41.53,64,62,74.22,36.43,125.27,16,115.06Zm116,119.13L99.42,168.61l-49.2-35.14,28-56L128,64.28l9.8,2.59-45,43.68-.08.09a16,16,0,0,0,2.72,24.81c20.56,13.13,45.37,11,64.91-5L188,152.66Zm62-57.87-25.52-51L214.47,64,240,115.06Zm-87.75,92.67a8,8,0,0,1-7.75,6.06,8.13,8.13,0,0,1-1.95-.24L80.41,213.33a7.89,7.89,0,0,1-2.71-1.25L51.35,193.26a8,8,0,0,1,9.3-13l25.11,17.94L126,208.24A8,8,0,0,1,131.82,217.94Z"/></svg></span>Partner access</li></ul></article></div>
  </section><section class="scene impact" aria-label="Impact on existing users"><i data-p="tab" data-tab="3" data-b="12" hidden></i>
    <div class="impact-side" data-b="12">
      <div class="impact-head"><span class="tag" data-p="type">USER IMPACT</span><h3 data-p="type">What it means for our users.</h3></div>
      <div class="rz-legend" data-p="block"><span><i class="b"></i>Before</span><span><i class="n"></i>Added</span></div>
    </div>
    <figure class="radar" data-b="12" data-p="radar" data-cx="280" data-cy="268" data-r="160" data-max="8" data-dur="1800"><svg class="rz" viewBox="0 0 560 536" role="img" aria-label="Radar chart comparing Notefly capabilities before and now across six product areas."><defs><pattern id="rzHatch" width="7" height="7" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="7" height="7" fill="#eef2f8"/><line x1="0" y1="0" x2="0" y2="7" stroke="#1f3a6e" stroke-opacity=".36" stroke-width="1.4"/></pattern></defs><g class="rz-base"><polygon class="rz-band b0" points="280.00,108.00 418.56,188.00 418.56,348.00 280.00,428.00 141.44,348.00 141.44,188.00"/><polygon class="rz-band b1" points="280.00,148.00 383.92,208.00 383.92,328.00 280.00,388.00 176.08,328.00 176.08,208.00"/><polygon class="rz-band b2" points="280.00,188.00 349.28,228.00 349.28,308.00 280.00,348.00 210.72,308.00 210.72,228.00"/><polygon class="rz-band b3" points="280.00,228.00 314.64,248.00 314.64,288.00 280.00,308.00 245.36,288.00 245.36,248.00"/><line class="rz-spoke" x1="280" y1="268" x2="280.00" y2="108.00"/><line class="rz-spoke" x1="280" y1="268" x2="418.56" y2="188.00"/><line class="rz-spoke" x1="280" y1="268" x2="418.56" y2="348.00"/><line class="rz-spoke" x1="280" y1="268" x2="280.00" y2="428.00"/><line class="rz-spoke" x1="280" y1="268" x2="141.44" y2="348.00"/><line class="rz-spoke" x1="280" y1="268" x2="141.44" y2="188.00"/></g><polygon class="rz-now" points="280.00,108.00 280.00,268.00 280.00,268.00 280.00,268.00 228.04,298.00 210.72,228.00"/><polygon class="rz-before" points="280.00,108.00 280.00,268.00 280.00,268.00 280.00,268.00 228.04,298.00 210.72,228.00"/><circle class="rz-dot rz-dn" r="5.5" cx="280.00" cy="108.00"/><circle class="rz-dot rz-dn" r="5.5" cx="401.24" cy="198.00"/><circle class="rz-dot rz-dn" r="5.5" cx="418.56" cy="348.00"/><circle class="rz-dot rz-dn" r="5.5" cx="280.00" cy="408.00"/><circle class="rz-dot rz-dn" r="5.5" cx="141.44" cy="348.00"/><circle class="rz-dot rz-dn" r="5.5" cx="176.08" cy="208.00"/><circle class="rz-dot rz-db" r="4.5" cx="280.00" cy="108.00"/><circle class="rz-dot rz-db" r="4.5" cx="280.00" cy="268.00"/><circle class="rz-dot rz-db" r="4.5" cx="280.00" cy="268.00"/><circle class="rz-dot rz-db" r="4.5" cx="280.00" cy="268.00"/><circle class="rz-dot rz-db" r="4.5" cx="228.04" cy="298.00"/><circle class="rz-dot rz-db" r="4.5" cx="210.72" cy="228.00"/><g class="rz-axis" data-i="0" data-name="Content" data-before="8" data-now="8" data-list="Guides, References, Recipes, Categories, Templates, Comments, Approval workflow, Source control" data-a="0"><polygon class="rz-hit" points="280,268 125.00,-0.47 435.00,-0.47"/></g><g class="rz-axis" data-i="1" data-name="Portal design" data-before="0" data-now="7" data-list="Customize, Draft &amp; publish, Starter designs, Page sections, Custom fonts, Custom HTML/CSS, Signup fields" data-a="60"><polygon class="rz-hit" points="280,268 435.00,-0.47 590.00,268.00"/></g><g class="rz-axis" data-i="2" data-name="API access" data-before="0" data-now="8" data-list="Gateways, Products, Packages, My Apps, App Approval, Credentials, Usage &amp; logs, Invoices" data-a="120"><polygon class="rz-hit" points="280,268 590.00,268.00 435.00,536.47"/></g><g class="rz-axis" data-i="3" data-name="Organization" data-before="0" data-now="7" data-list="Team members, Roles &amp; access, Invites, Teams, Partners, Companies, User groups" data-a="180"><polygon class="rz-hit" points="280,268 435.00,536.47 125.00,536.47"/></g><g class="rz-axis" data-i="4" data-name="Settings" data-before="3" data-now="8" data-list="Login methods, Emails &amp; SMTP, Integrations, SSO &amp; Lumaio, Security controls, Password policy, Auth images, Workspace link" data-a="240"><polygon class="rz-hit" points="280,268 125.00,536.47 -30.00,268.00"/></g><g class="rz-axis" data-i="5" data-name="Insights" data-before="4" data-now="6" data-list="Dashboard, Demographics, Top content, Activity log, Signup metrics, Team activity" data-a="300"><polygon class="rz-hit" points="280,268 -30.00,268.00 125.00,-0.47"/></g></svg><div class="rz-lab top" data-i="0" data-name="Content" data-before="8" data-now="8" data-list="Guides, References, Recipes, Categories, Templates, Comments, Approval workflow, Source control" style="left:50.00%;top:16.79%"><span class="rz-tx"><b class="rz-name">Content</b><small class="rz-val">8 <i>→</i> <b>8</b></small></span></div><div class="rz-lab right" data-i="1" data-name="Portal design" data-before="0" data-now="7" data-list="Customize, Draft &amp; publish, Starter designs, Page sections, Custom fonts, Custom HTML/CSS, Signup fields" style="left:77.53%;top:33.40%"><span class="rz-tx"><b class="rz-name">Portal design</b><small class="rz-val">0 <i>→</i> <b>7</b></small></span></div><div class="rz-lab right" data-i="2" data-name="API access" data-before="0" data-now="8" data-list="Gateways, Products, Packages, My Apps, App Approval, Credentials, Usage &amp; logs, Invoices" style="left:77.53%;top:66.60%"><span class="rz-tx"><b class="rz-name">API access</b><small class="rz-val">0 <i>→</i> <b>8</b></small></span></div><div class="rz-lab bottom" data-i="3" data-name="Organization" data-before="0" data-now="7" data-list="Team members, Roles &amp; access, Invites, Teams, Partners, Companies, User groups" style="left:50.00%;top:83.21%"><span class="rz-tx"><b class="rz-name">Organization</b><small class="rz-val">0 <i>→</i> <b>7</b></small></span></div><div class="rz-lab left" data-i="4" data-name="Settings" data-before="3" data-now="8" data-list="Login methods, Emails &amp; SMTP, Integrations, SSO &amp; Lumaio, Security controls, Password policy, Auth images, Workspace link" style="left:22.47%;top:66.60%"><span class="rz-tx"><b class="rz-name">Settings</b><small class="rz-val">3 <i>→</i> <b>8</b></small></span></div><div class="rz-lab left" data-i="5" data-name="Insights" data-before="4" data-now="6" data-list="Dashboard, Demographics, Top content, Activity log, Signup metrics, Team activity" style="left:22.47%;top:33.40%"><span class="rz-tx"><b class="rz-name">Insights</b><small class="rz-val">4 <i>→</i> <b>6</b></small></span></div><div class="rd-tip" role="status"></div><div class="rd-tw"><table><caption>Capabilities by product area</caption><thead><tr><th>Area</th><th>Before</th><th>Now</th></tr></thead><tbody><tr><td>Content</td><td>8</td><td>8</td></tr><tr><td>Portal design</td><td>0</td><td>7</td></tr><tr><td>API access</td><td>0</td><td>8</td></tr><tr><td>Organization</td><td>0</td><td>7</td></tr><tr><td>Settings</td><td>3</td><td>8</td></tr><tr><td>Insights</td><td>4</td><td>6</td></tr></tbody></table></div></figure>
    <div class="aud">
      <article class="imp card" data-b="12" data-o="5" data-p="block"><span class="sym">+</span><span class="tag">EXISTING NOTEFLY USERS</span><h4>More capability in a familiar product.</h4></article>
      <article class="imp card" data-b="13" data-p="block"><span class="sym">↗</span><span class="tag">DEVELOPER PORTAL CUSTOMERS</span><h4>A new admin and consumer experience.</h4></article>
    </div>
  </section></div>
<footer class="doc-foot"><span>Capabilities depend on plan and role</span><span class="chapter"></span><span class="page-count">04 / 06</span></footer>
</article><article class="page" data-title="Our plan for Notefly" data-minutes="2:00" aria-labelledby="t5">
<p class="eyebrow" data-p="type">Our plan for Notefly</p>
<h2 class="doc-title" id="t5" data-p="type">Adoption first. <em>Value next.</em></h2>
<section class="plan-product card" data-b="0" data-p="block">
  <header><span class="tag">PRODUCT</span></header>
  <div class="g-axis"><span><b>0–3 months</b></span><span><b>3–6 months</b></span></div>
  <div class="gantt"><div class="g-row"><div class="g-bar first" data-b="0" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="9" cy="8" r="3"/><path d="M3 21v-3a6 6 0 0 1 12 0v3m2-14 2 2 3-4"/></svg></span><b>Help customers settle in</b></div></div><div class="g-row"><div class="g-bar full" data-b="1" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 19a10 10 0 1 1 16 0M12 12l5-5M4 19h16"/><circle cx="12" cy="12" r="2"/></svg></span><b>Focus on performance</b></div></div><div class="g-row"><div class="g-bar second" data-b="2" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 6h16M4 12h16M4 18h16"/><circle cx="8" cy="6" r="2" fill="white"/><circle cx="16" cy="12" r="2" fill="white"/><circle cx="10" cy="18" r="2" fill="white"/></svg></span><b>Refine what we already have</b></div></div><div class="g-row"><div class="g-bar second" data-b="3" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3 3 8l9 5 9-5Zm-9 9 9 5 9-5m-18 5 9 5 9-5"/></svg></span><b>Add features that earn their place</b></div></div></div>
</section>
<section class="plan-promo card" data-b="4" data-p="block">
  <header><span class="tag">PROMOTION</span></header>
  <ol class="loop"><li class="loop-i" data-b="4" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="3" width="18" height="18" rx="3"/><path d="M7 10v7m0-10v.1M11 17v-7m0 3c0-4 6-4 6 0v4"/></svg></span><b>Keep posting on LinkedIn</b></li><li class="loop-i" data-b="5" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 11v8a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h8m3 0h5v5m0-5L10 14"/></svg></span><b>Add your own voice</b></li><li class="loop-i" data-b="6" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="5" width="15" height="14" rx="2"/><path d="m17 10 5-3v10l-5-3M8 9l4 3-4 3Z"/></svg></span><b>Show a useful workflow</b></li><li class="loop-i" data-b="7" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="6" cy="6" r="3"/><circle cx="18" cy="6" r="3"/><path d="M1 21v-3a5 5 0 0 1 8-4m14 7v-3a5 5 0 0 0-8-4m-5 4h7m-3-3 3 3-3 3"/></svg></span><b>Make relevant introductions</b></li></ol>
</section>
<div class="invite" data-b="8" data-p="block"><span>YOUR NEXT STEP</span><p>Share one Notefly post with your take.</p><b aria-hidden="true">↗</b></div>
<footer class="doc-foot"><span></span><span class="chapter"></span><span class="page-count">05 / 06</span></footer>
</article><article class="page" data-title="The performance proof" data-minutes="2:30" aria-labelledby="t6">
<p class="eyebrow" data-p="type">Performance, with evidence</p>
<h2 class="doc-title" id="t6" data-p="type">Less to load. <em>More to do.</em></h2>
<div class="metrics"><article class="metric card" data-b="0" data-p="block"><header><h3>Compressed stylesheet</h3><strong data-b="1" data-p="count" data-goal="37">−37%</strong></header>
<div class="shrink"><i data-b="1" data-p="bar" data-from="100" data-w="63.2867"></i></div>
<div class="m-vals"><span>286 KB</span><b data-b="1" data-p="block">→ 181 KB</b></div></article><article class="metric card" data-b="0" data-p="block"><header><h3>Registered font payload</h3><strong data-b="2" data-p="count" data-goal="56">−56%</strong></header>
<div class="shrink"><i data-b="2" data-p="bar" data-from="100" data-w="44.4134"></i></div>
<div class="m-vals"><span>3.58 MB</span><b data-b="2" data-p="block">→ 1.59 MB</b></div></article></div>
<div class="benefits"><div class="benefit" data-b="3" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="4" width="18" height="6" rx="1.5"/><rect x="3" y="14" width="18" height="6" rx="1.5"/><path d="M7 7h.01M7 17h.01"/></svg></span><b>Hosting &amp; operations</b></div><div class="benefit" data-b="4" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m8 8-5 4 5 4m8-8 5 4-5 4M14 5l-4 14"/></svg></span><b>Engineering &amp; QA</b></div><div class="benefit" data-b="5" data-p="block"><span class="ico"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="6" y="6" width="12" height="12" rx="1.5"/><path d="M9 2v4m6-4v4M9 18v4m6-4v4M2 9h4m-4 6h4m12-6h4m-4 6h4"/></svg></span><b>Memory usage</b></div></div>
<div class="band" data-b="6" data-p="block"><div><span class="start">Next / Live demo</span><h3>Now follow the journey.</h3></div><div class="steps"><span class="jstep"><i>01</i>Publish a guide</span><span class="arr">→</span><span class="jstep"><i>02</i>Customize</span><span class="arr">→</span><span class="jstep"><i>03</i>Explore packages</span><span class="arr">→</span><span class="jstep"><i>04</i>Open an app</span></div></div>
<footer class="doc-foot"><span></span><span class="chapter"></span><span class="page-count">06 / 06</span></footer>
</article></div></div>
  <div id="cover"><div class="cover-fly"><svg viewBox="0 0 370 370" aria-hidden="true"><g fill="currentColor"><circle cx="159.1" cy="185.0" r="99.9" fill="none" stroke="currentColor" stroke-width="20.35"/><ellipse cx="159.1" cy="185.0" rx="148.0" ry="51.800000000000004" fill="none" stroke="currentColor" stroke-width="12.950000000000001" transform="rotate(-35 159.1 185.0)"/><circle cx="270.09999999999997" cy="107.3" r="24.05"/></g></svg></div><div class="cover-doc">Untitled document</div><p class="cover-sub">Notefly is ready to write the product journey.</p><button class="cover-start" id="coverStart">Start writing <kbd>→</kbd></button></div>
</main>
</div>
<div id="caret"></div>
<div id="help" role="dialog" aria-modal="true" aria-label="Keyboard shortcuts"><div class="help-card"><h2>Presenter shortcuts</h2><dl>
<dt><kbd>→</kbd><kbd>Space</kbd></dt><dd>Next moment, or next section when finished</dd><dt><kbd>←</kbd></dt><dd>Previous moment</dd><dt><kbd>S</kbd></dt><dd>Finish this section instantly</dd><dt><kbd>P</kbd></dt><dd>Pause or resume writing</dd><dt><kbd>M</kbd></dt><dd>Switch Auto and Step writing</dd><dt><kbd>R</kbd></dt><dd>Replay this section</dd><dt><kbd>1</kbd>–<kbd>6</kbd></dt><dd>Jump to a section</dd><dt><kbd>T</kbd></dt><dd>Show or hide the contents</dd><dt><kbd>N</kbd></dt><dd>Presenter notes</dd><dt><kbd>F</kbd></dt><dd>Fullscreen</dd><dt><kbd>Home</kbd></dt><dd>Start over with a blank document</dd></dl></div></div>
<div class="sr" id="announce" aria-live="polite"></div>
<div class="popup" id="popup-message" role="status">Allow pop-ups for this file to open the private presenter window, then select Notes again.</div>
<script>
const notes = [
                {
                    opening: 'Developer Portal and Catalog UI already form one portal experience. We are bringing that experience together with Notefly.',
                    points: [
                        'Present two experiences: Developer Portal together with Catalog UI, and Notefly. Do not describe Catalog UI as a separate customer-facing product.',
                        'The legacy implementation spans three repositories: portal backend, portal frontend and catalog UI. Repository count is an implementation detail, not a count of customer-facing portals. Catalog UI presents the published guides and references.',
                        'The Notefly source logo includes its static firefly. The two groups glide inward and dissolve into the final Notefly wordmark, without a separate flying mascot during the union.',
                        'At the union point, a central sparkle and six surrounding sparkles appear for two seconds. They clear before the aligned, static Notefly logo is revealed.',
                        'The attached admin screenshots remain reserved for a later comparison. This first slide is the consolidation story, with no UI comparison.',
                        'This describes the product direction. Existing-customer import, verification and retirement of old deployments remain separate rollout work.',
                    ],
                    bridge: 'With the experience coming together, here is how existing and new customers reach it.',
                    sources: [
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                    ],
                },
                {
                    opening: 'We are migrating feature by feature, while treating existing-customer cutover as a separate rollout activity.',
                    points: [
                        'First trace the actual Portal behavior and API contracts. Rebuild each feature in Notefly with the existing validation and agreed product changes. Keep server and client code separated in native feature modules.',
                        'Notefly owns native users, memberships, settings, content and customization. CoreHub remains the source for products, packages, apps and gateway configuration/associations. We call it directly instead of preserving the old portal middle layer.',
                        'Existing customers need explicit mappings for accounts, roles, statuses, settings, partner groups and gateway access. Do not apply new-user defaults to imported accounts or activate pending users. Preserve source backups and resolve ambiguous identities.',
                        'The user migration script is still planned. Password compatibility, duplicate identity handling and safe reruns require design. Customer effects can include a new UI, changed URLs, fresh sign-in, SSO callback/logout updates and agreed plan entitlements. We cannot promise zero downtime or unchanged passwords.',
                        'The proposed rollout is a rehearsal on isolated data, a pilot customer, verified login/access/content, and an agreed cutover with rollback. Retire legacy dependencies only after validation.',
                        'New customers start directly in Notefly: create the workspace, invite users, configure a template and publish documentation. Enterprise API workflows also need the Core connection and gateways. Cloud and on-prem authentication need separate verification.',
                    ],
                    bridge: 'The result is a different product footprint. Some duplication disappears and more workflows become native.',
                    sources: [
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                    ],
                },
                {
                    opening: 'We are removing duplicated storage and replacing the old customization surface while bringing API consumption into Notefly.',
                    points: [
                        'Screens are authentic public captures: the Harbor legacy portal on 22 November 2026 and local Notefly signup/published guides on 21 November. The final API access sequence is an explanatory diagram of implemented workflows, not a capture of a completed live transaction. Provider and browser verification remain pending.',
                        'Products read directly from CoreHub. The local ProductDetails model was removed. Gateway lists, defaults and associations also read/write CoreHub instead of a sync copy. Some legacy association models remain only for the pending migration.',
                        'The old Portal Customization page in Settings has been removed. Customize now provides draft and publish workflows. Saved content is retained. Custom signup fields are being rebuilt there, with some login-provider integration still pending.',
                        'Nginx and Cloudnest gateway tabs were removed by scope decision. The current migrated gateway/app scope is Apigee, Kong and Azure. This does not remove the separate Cloudnest storage connector.',
                        'Newly brought into Notefly: product and package browsing, app creation and management, app approvals, credentials, usage/transaction views and invoices. Some calls have been verified on development data; browser and provider checks are still incomplete.',
                        'Native teams, settings, permissions and plan controls sit alongside guides, references, recipes and the builder. Avoid claiming identical Portal RBAC: Notefly has its own role model, requiring explicit mappings.',
                        'The legacy portal itself has not yet been retired. What is new here means new to the integrated Notefly experience, not necessarily a feature that never existed in Portal.',
                    ],
                    bridge: 'The next six months should turn this implementation into a reliable rollout and a clear customer story.',
                    sources: [
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                    ],
                },
                {
                    opening: 'This is a proposed roadmap. The first phase proves migration readiness; the second expands adoption.',
                    points: [
                        'Next zero to three months: finish provider/browser verification, fix remaining authorization and API integration gaps, and build the user/settings/gateway data migration. Rehearse with isolated data and a small pilot cohort.',
                        'Benchmark complete journeys in customer-like conditions, including cold and warm loads, concurrent users, publishing visibility and memory use. Pilot readiness should include login, roles, links and access, not just a successful import command.',
                        'Months three to six: migrate customers in agreed waves, retire validated legacy dependencies and improve onboarding using actual friction seen in pilots. Dates depend on readiness and product approval.',
                        'Promotion should show the product, not just announce a merger. Create a short walkthrough video and a live webinar. Publish a case study only after a successful pilot and customer approval.',
                        'Use Free documentation as the entry point, then explain when Premium customization or Enterprise API access adds value. Measure first publication, first app creation for eligible customers, and pilot conversion. No numeric targets or approved campaign budget are being claimed.',
                    ],
                    bridge: 'Before the live demo, here is the evidence that we have been paying attention to speed and runtime cost.',
                    sources: [
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                    ],
                },
                {
                    opening:
                        'We have concrete evidence for lighter delivery and fewer repeated reads. These are measured engineering improvements, not a blanket production speed claim.',
                    points: [
                        'Compressed app CSS fell from 286 KB to 181 KB in the recorded clean-build audit, roughly 37 percent. Registered font payload fell from 3.58 MB to 1.59 MB, roughly 56 percent. These percentages describe bytes, not page-load time.',
                        'A verified guide page request shares one content read between metadata and the initial page. Request-scoped deduplication and seeding the initial content avoid fetching the same document again.',
                        'Heavy editors and dialogs load on demand. Image responses stream rather than allocating a full image buffer in the Node heap. Narrow database reads avoid pulling large fields into summary lists.',
                        'Persistent consumer-data caching was removed because separate server replicas could serve stale content after publication. Fresh reads and request-scoped deduplication preserve correctness without adding a Redis dependency to each on-prem install.',
                        'Production-like latency, load and memory checks remain part of rollout. Do not present repository measurements as customer production service-level guarantees.',
                        'Demo sequence: show a guide and its published view, customize the portal, browse a package, then open an app and its credentials/usage. Use a prepared workspace and demonstrate only flows verified for that environment. If demo mode is active, clearly say the displayed data is sample data.',
                    ],
                    bridge: 'Let’s open Notefly and follow that journey in the product.',
                    sources: [
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        "Fictional demonstration reference.",
                        'src/app/api/guides/images/[id]/route.ts: streamed images',
                        'docs/demo-mode.md: sample-data mode',
                    ],
                },
            ];
            notes[0].bridge = "First, why are we bringing these experiences together?";
            notes.splice(1, 0, {"opening": "The merger aims to simplify the customer experience and reduce the operating overhead of separate systems.", "points": ["Maintenance: reduce duplicated releases, fixes and support across separately maintained systems.", "Domains: reduce separate domain and DNS setup, certificate handling and configuration. Customer-specific domains still need migration planning.", "Security: reduce cross-portal redirects and authentication handoffs. Consolidation does not replace security validation or guarantee that vulnerabilities disappear.", "Pricing: one product makes the plan story clearer. This is a consolidation rationale, not an announcement of new prices."], "bridge": "Here is how existing customers move across, and how new customers start directly in Notefly.", "sources": ["Fictional demonstration reference."]});
            notes[2] = {"opening": "For existing customers, we need to migrate their setup and manage the cutover. For new customers, our onboarding flow starts directly in Notefly. This is our internal implementation and rollout plan.", "points": ["We will build the customer import to map users, workspace memberships, roles, approval/status values, settings, partner groups and gateway access. Preserve valid saved values and account status; do not ask existing users to re-register. The import remains planned, not implemented.", "We need to validate the new UI, portal URLs, bookmarks and redirect behavior, then communicate changes to customers. Depending on deployment, a fresh sign-in and SSO callback/logout changes may be required.", "Before cutover, resolve password-hash compatibility or an agreed reset route, role differences and plan entitlements. Do not promise identical permissions, unchanged passwords, automatic credential continuity or zero downtime. Verify gateway/app access against the customer setup; CoreHub remains the API business-data source.", "Our new-customer onboarding flow starts with workspace creation on Free and team invitations, followed by template/branding setup, guides and references, and publishing. The workspace owner creates the workspace; invited members join it.", "Enterprise API workflows add the Core connection and configured gateways. Login methods, approval policies and custom signup fields depend on plan/deployment settings. Cloud and on-prem authentication have different setup and verification requirements. No live upgrade UI is being promised.", "Migration approach: port feature behavior into Notefly, prepare explicit customer mappings, rehearse on isolated data, verify with a pilot, then agree cutover and rollback. The user import script remains planned and provider/browser verification is incomplete."], "bridge": "Now let\u2019s look at what has changed in the product itself.", "sources": ["Fictional demonstration reference.", "Fictional demonstration reference.", "Fictional demonstration reference.", "Fictional demonstration reference."]};
            notes[3] = {"opening": "This is a product expansion, not just a new sign-in or a backend consolidation. We are bringing administration, consumer design and plan-based packaging together in Notefly.", "points": ["Admin: Customize brings template, draft and publishing workflows into a dedicated section. API Access includes Gateways, Products and Invoices. App Approval adds application review and provider-specific approval controls. Expanded Settings covers authentication, security, emails/notifications and integrations. These are the product areas we are integrating, not a claim that all roles or plans receive every module.", "Related pattern: Organization tools (Teams, roles and access, Partner Groups and Companies) support the administration model. Consumer API discovery and app workflows sit alongside guides and references. Keep the live walkthrough focused on the prepared, verified flows.", "Consumer: portal owners/admins use Customize to design the experience that visitors see. Layouts, sections, branding, navigation and publishing are configurable. Do not imply that every visitor edits the portal or that all plans allow unlimited design. The on-slide image is rendered from the actual Docs starter definition and portal components in the repository. Oakridge branding and example API metrics are template sample content, not a customer or production claim.", "Current source uses Free, Premium and Enterprise. Free supports the Docs starter and its allowed edits; Premium adds visual DIY, custom fonts and template management; Enterprise adds custom HTML/CSS and API Access management. This is a feature-packaging summary, not an exact price or exhaustive entitlement table.", "Existing Notefly users gain modules within the product they already know. Availability depends on the stored plan and role, and plan transitions can change what is editable or accessible.", "Existing Developer Portal customers move into a substantially different admin and consumer experience. The change includes native Notefly workflows, Customize-driven consumer presentation and the plan model, so migration includes customer enablement, access mapping and rollout verification.", "Replacements: the old customization Settings surface gives way to Customize. The migration tracker also records direct CoreHub reads instead of local product copies/gateway sync and the narrowed gateway scope. These are supporting implementation changes; legacy portal retirement and customer data import remain rollout work. Provider/browser verification is not equivalent to a finished migration."], "bridge": "Next, how we turn these capabilities into a rollout and an adoption plan over the coming months.", "sources": ["Fictional demonstration reference.", "Fictional demonstration reference.", "Fictional demonstration reference.", "Fictional demonstration reference.", "Fictional demonstration reference."]};
            notes[4] = {"opening": "Our plan is to help customers adopt the experience we have built, improve how it performs and add only features that create meaningful value. Promotion is something the whole team can contribute to.", "points": ["First priority: help existing customers become comfortable with the new admin and consumer experience. Use short walkthroughs, migration guidance and responsive support to reduce confusion.", "Performance remains a focus: page loading, responsiveness in everyday tasks and runtime reliability. The following slide covers the concrete performance work already recorded.", "Avoid a feature-heavy roadmap for now. Refine usability, fix recurring issues and simplify confusing workflows. Collect feedback from customers and support; review actual usage to identify which improvements matter.", "Suggested focus over the next 0\u20133 months is adoption and performance; over 3\u20136 months, continue refinement and selectively add enhancements that solve repeated customer needs. These are focus areas, not a commitment to stop performance work after three months.", "We already post about Notefly on LinkedIn. Continue those posts with a mix of concise product updates, useful workflows and short demo clips.", "Ask the internal audience to contribute voluntarily: share a post with their own perspective, explain a relevant use case, or join a useful discussion. Keep contributions authentic rather than asking everyone to post identical copy.", "Team members can make relevant introductions and invite interested teams to a demo. Feed questions and feedback from those conversations back into product priorities.", "End with a specific invitation: share one Notefly post with a personal explanation of why a capability is useful. No external messages or social posts are being sent as part of this presentation edit."], "bridge": "That performance focus is already underway. Here are the improvements we can point to today.", "sources": ["Fictional demonstration reference.", "Fictional demonstration reference."]};
            const scenes = [
                [
                    ['The existing experience', 'Developer Portal and Catalog UI already work together. We are bringing that experience into Notefly.'],
                    ['Making the connection', 'Documentation, publishing and API access come together in one Notefly experience.'],
                    ['Together', 'The portal experience and Notefly, now connected.'],
                    ['One Notefly', 'Create content, publish documentation and manage API access in Notefly.'],
                ],
                [
                    ['Bring existing setup', 'Map the customer’s users, roles, settings and gateway access before moving anything.'],
                    ['Prove the move', 'Rehearse the import, verify login and access, then agree cutover and rollback.'],
                    ['Start new customers', 'New customers create a workspace, publish docs and connect API access directly in Notefly.'],
                    ['Make the change explicit', 'URLs, SSO, sign-in, passwords and plan mapping are part of the customer transition.'],
                ],
                [
                    ['The old entry point', 'Sign-in is a separate legacy portal step. The migration brings the experience into Notefly.'],
                    ['Start in Notefly', 'New customers register directly in Notefly instead of setting up a separate legacy portal.'],
                    ['Learn in the portal', 'Published guides and customer branding remain at the center of the experience.'],
                    ['Get access and use it', 'Discover a package, create an app, get approved, then use credentials and follow consumption.'],
                ],
                [
                    ['First 3 months', 'Close integration gaps, rehearse imports and prove the transition with a small customer pilot.'],
                    ['Months 3–6', 'Roll out in agreed waves, retire validated dependencies and improve onboarding from feedback.'],
                    ['Show the value', 'A short walkthrough, a customer-approved pilot story and a Free entry point support adoption.'],
                    ['Measure adoption', 'Track first publication, first app creation and pilot conversion. This roadmap is proposed.'],
                ],
                [
                    ['The delivery weight', 'The build audit measured the original CSS and font payloads before optimization.'],
                    ['Trim the stylesheet', 'Compressed CSS fell from 286 KB to 181 KB: about 37% fewer bytes.'],
                    ['Trim fonts and reads', 'Font payload fell by 56%. Guide metadata and initial content share one read.'],
                    ['Into the live demo', 'Now follow the journey in the product: publish, customize, explore a package and open an app.'],
                ],
            ];

            scenes.splice(1, 0, [["Less duplicated work", "Reduce the systems that teams need to release, maintain and support."], ["Fewer DNS setups", "Reduce separate domain setup and configuration across the customer experience."], ["Fewer redirects", "Reduce cross-portal handoffs and security exposure, with validation as part of rollout."], ["Simpler pricing", "One product makes the plan story easier to explain and navigate."]]);
            scenes[2] = [["Import existing customer setup", "We\u2019ll map users, roles, settings and gateway access, preserving account status without re-registration. The import script is planned."], ["Verify the transition", "We\u2019ll rehearse the import and check SSO, password handling and plan entitlements before cutover."], ["Manage the customer impact", "We\u2019ll communicate UI, URL and sign-in changes, validate a pilot and agree cutover and rollback."], ["Set up new workspaces", "New customers start directly in Notefly on Free, with workspace creation and team invitations."], ["Publish the new portal", "Onboarding covers branding, guides and references, followed by portal publication."], ["Enable Enterprise API access", "Enterprise onboarding adds the Core connection and gateway access, followed by provider and authentication verification."]];
            scenes[3] = [["Customize in admin", "We\u2019re adding a dedicated design workspace for templates, drafts and publishing."], ["API Access modules", "Gateways, Products and Invoices become part of the integrated admin experience."], ["App Approval", "Admins can review applications and manage provider-specific approval decisions."], ["Broader Settings", "Authentication, security, emails and integrations sit in the same workspace, subject to plan and role."], ["Consumer design freedom", "Customize shapes the customer-facing landing page: sections, layout, branding and navigation, with capabilities depending on the plan."], ["Pricing plans", "Free, Premium and Enterprise introduce a tiered feature model, from the Docs starter to visual customization and Enterprise API access."], ["For existing Notefly users", "The product expands with new modules and capabilities. What each workspace can use depends on its plan and roles."], ["For Developer Portal customers", "This is a substantially different experience: new admin workflows, a configurable consumer portal, and the Notefly plan model."]];
            scenes[4] = [["Help existing customers settle in", "We\u2019ll focus first on getting existing customers comfortable with the new experience through walkthroughs, clear guidance and support."], ["Prioritize performance", "Loading speed, responsive everyday workflows and reliability are core priorities."], ["Refine before expanding", "The product already has a broad feature set. We\u2019ll fix friction and recurring issues instead of adding features for their own sake."], ["Add meaningful value", "Customer feedback and real usage should guide a small number of useful enhancements."], ["Keep LinkedIn active", "We\u2019ll continue posting product updates, practical use cases and short demos on LinkedIn."], ["Bring your own perspective", "Everyone in this demo can help by sharing posts with their own useful perspective and participating in relevant discussions."], ["Show one practical workflow", "Short clips and tips can show how Notefly helps with a specific task."], ["Make relevant introductions", "Introduce interested teams to Notefly and invite them to a product walkthrough."], ["Take one step after the demo", "Share one Notefly post with a personal note about a capability or use case you find useful."]];
            scenes[5].splice(3, 0,
                ['Hosting and operations', 'As consolidation completes, fewer separate deployments and configurations need to be operated and monitored.'],
                ['Engineering and QA', 'Consolidation reduces duplicated development, testing and maintenance across the old portals.'],
                ['Memory usage', 'Image responses stream without first collecting the full file into a buffer.']
            );
            notes[5].points.splice(2, 0,
                'Hosting and operations: fewer separately managed deployments, configurations and monitoring setups are an intended benefit once legacy deployments are retired. No measured server-count or infrastructure-cost saving is claimed.',
                'Engineering and QA: one product reduces duplicated development, testing and maintenance across the old portals. This describes consolidation benefits, not a measured reduction in staffing or effort.'
            );
scenes[3].splice(5, 0,
    ['Products screen', 'Consumers browse API products read live from CoreHub, with descriptions, endpoints and external links, filtered by gateway.'],
    ['Packages screen', 'Packages bring endpoints, rate cards, ratings and reviews together on one page.'],
    ['My Apps screen', 'Developers create apps from products or packages, follow approval status and view credentials once approved.']
);
notes[3].points.splice(3, 0, 'Consumer screens: Products reads from CoreHub with a gateway filter. Packages shows endpoints, rate cards, ratings and reviews. My Apps creates apps from products or packages and shows credentials after approval. All three need Enterprise. Names on these screens are demo-mode sample data, and provider and browser verification remain pending.');
scenes[3].splice(1, 0, ['Organization', 'Teams, roles and access, Partner Groups and Companies now sit in one admin area.']);
scenes[3].splice(10, 0, ['Premium', 'Premium adds visual customization, custom fonts and template management.'], ['Enterprise', 'Enterprise adds custom HTML/CSS and API Access management.']);

(() => {
  'use strict';
  const $ = (s, r = document) => r.querySelector(s);
  const $$ = (s, r = document) => [...r.querySelectorAll(s)];
  const pad = (n) => String(n).padStart(2, '0');
  const clamp = (v, a, b) => Math.min(b, Math.max(a, v));
  const easeOut = (p) => 1 - Math.pow(1 - p, 3);

  const pages = $$('.page');
  const N = pages.length;
  const reduced = matchMedia('(prefers-reduced-motion: reduce)');
  const narrow = matchMedia('(max-width: 860px)');
  const GAP = 55;

  // Sub-entries shown under each finished section in the table of contents.
  const SUBS = [
    [['The existing experience', '.u-final', 0], ['One Notefly', '.u-final', 0]],
    [['Less duplicated work', '.why-card:nth-child(1)'], ['Fewer DNS setups', '.why-card:nth-child(2)'], ['Fewer redirects', '.why-card:nth-child(3)'], ['Simpler pricing', '.why-card:nth-child(4)']],
    [['Existing customers', '.line-a'], ['New customers', '.line-b'], ['Rollout status', '.readiness']],
    [['Admin', null, 0], ['Consumer', null, 1], ['Plans', null, 2], ['User impact', null, 3]],
    [['Product', '.plan-product'], ['Promotion', '.plan-promo'], ['Your next step', '.invite']],
    [['Compressed stylesheet', '.metric:nth-child(1)'], ['Registered font payload', '.metric:nth-child(2)'], ['Hosting & operations', '.benefit:nth-child(1)'], ['Engineering & QA', '.benefit:nth-child(2)'], ['Memory usage', '.benefit:nth-child(3)'], ['Live demo', '.band']],
  ];
  SUBS[0] = [];

  /* ------------------------------------------------------------------ *
   * Pieces: every animated thing is a pure function of progress (0..1),
   * so any slide can be seeked, skipped or replayed without stale state.
   * ------------------------------------------------------------------ */
  let seed = 7;
  const rnd = () => (seed = (seed * 16807) % 2147483647) / 2147483647;

  function typer(el) {
    const walker = document.createTreeWalker(el, NodeFilter.SHOW_TEXT);
    const nodes = [];
    while (walker.nextNode()) if (/[^ \t\r\n]/.test(walker.currentNode.nodeValue)) nodes.push(walker.currentNode);
    const parts = nodes.map((n) => {
      const full = n.nodeValue.replace(/[ \t\r\n]+/g, ' ');
      const on = document.createTextNode('');
      const off = document.createElement('span');
      off.className = 'tw-off';
      off.textContent = full;
      n.replaceWith(on, off);
      return { full, on, off, k: 0 };
    });
    const text = parts.map((x) => x.full).join('');
    const cum = new Float32Array(text.length + 1);
    for (let i = 0; i < text.length; i++) {
      const c = text[i];
      cum[i + 1] = cum[i] + (/[.,;:!?]/.test(c) ? 3 : c === ' ' ? 1.45 : 0.8 + rnd() * 0.45);
    }
    const total = cum[text.length] || 1;
    let lastPart = parts[0];
    const piece = {
      chars: text.length,
      render(p) {
        let lo = 0, hi = text.length;
        const goal = p * total;
        while (lo < hi) { const m = (lo + hi + 1) >> 1; if (cum[m] <= goal) lo = m; else hi = m - 1; }
        let k = p >= 1 ? text.length : lo;
        for (const x of parts) {
          const take = Math.min(k, x.full.length);
          if (take !== x.k) { x.on.nodeValue = x.full.slice(0, take); x.off.textContent = x.full.slice(take); x.k = take; }
          if (k > 0 || x === parts[0]) lastPart = x;
          k -= take;
        }
      },
      anchor() {
        const x = lastPart;
        if (!x) return el.getBoundingClientRect();
        if (x.off.textContent) { const r = x.off.getClientRects()[0]; if (r) return { left: r.left, top: r.top, height: r.height, width: 0 }; }
        const range = document.createRange();
        range.selectNodeContents(x.on);
        const rects = range.getClientRects();
        const r = rects[rects.length - 1];
        return r ? { left: r.right, top: r.top, height: r.height, width: 0 } : el.getBoundingClientRect();
      },
    };
    return piece;
  }

  /* Everything below a heading loads like a document: a skeleton shaped
     from the real text and media, which then resolves in place. */
  const HEADING = 'h1,.doc-title,.perf h2,.msg h3,.impact-head h3';
  const NO_SKELETON = '.eyebrow,.tag,.u-cap,.hub,.plan-layer,.rail-new,.ptop-new,.avatar-pop,.rz-legend,.benefit,.vc,.mod,.vlogo,.plan-card';
  const MEDIA = 'img,.ico,.si,.mini,.bar,.sym,.mark,.terminus svg';
  const beatOf = (el) => +(el.closest('[data-b]')?.dataset.b ?? 0);

  function normalise(page) {
    $$('[data-p="type"]', page).forEach((el) => { if (!el.matches(HEADING)) el.dataset.p = 'block'; });
    // App screens change as a whole, so nothing inside them loads separately.
    $$('.dv [data-p="block"], .pv [data-p="block"]', page).forEach((el) => el.removeAttribute('data-p'));
    $$('[data-p="block"]', page).forEach((el) => {
      const parent = el.parentElement.closest('[data-p="block"]');
      if (parent && beatOf(parent) === beatOf(el) && !el.matches('.rail-new,.ptop-new')) el.removeAttribute('data-p');
    });
  }

  function buildSkeleton(el) {
    const w = el.offsetWidth;
    if (!w || el.dataset.skw === String(w)) return;
    el.dataset.skw = w;
    let sk = el.querySelector(':scope > .sk');
    if (!sk) { sk = document.createElement('div'); sk.className = 'sk'; sk.setAttribute('aria-hidden', 'true'); el.append(sk); }
    if (getComputedStyle(el).position === 'static') el.style.position = 'relative';
    const box = el.getBoundingClientRect();
    const k = box.width / w || 1;
    const bars = [];
    const add = (r, text) => {
      if (r.width < 2 || r.height < 2) return;
      const top = text ? r.top + r.height * 0.2 : r.top;
      const height = text ? r.height * 0.6 : r.height;
      bars.push(`<i style="left:${((r.left - box.left) / k - el.clientLeft).toFixed(1)}px;top:${((top - box.top) / k - el.clientTop).toFixed(1)}px;width:${(r.width / k).toFixed(1)}px;height:${(height / k).toFixed(1)}px"></i>`);
    };
    $$(MEDIA, el).filter((m) => !m.parentElement.closest(MEDIA) && m.closest('.lu') === el).forEach((m) => add(m.getBoundingClientRect(), false));
    const walker = document.createTreeWalker(el, NodeFilter.SHOW_TEXT);
    const range = document.createRange();
    while (walker.nextNode()) {
      const n = walker.currentNode;
      if (!n.nodeValue.trim() || n.parentElement.closest(`${MEDIA},.sk`) || n.parentElement.closest('.lu') !== el) continue;
      range.selectNodeContents(n);
      for (const r of range.getClientRects()) add(r, true);
    }
    sk.innerHTML = bars.join('');
  }

  function makePiece(el) {
    const kind = el.dataset.p;
    const durAttr = el.dataset.dur ? +el.dataset.dur : null;
    if (kind === 'type') {
      const t = typer(el);
      return { ...t, kind, el, typed: true, dur: durAttr ?? clamp((t.chars / 32) * 1000, 320, 1500), label: 'Writing heading' };
    }
    if (kind === 'block') {
      el.classList.add('lu');
      const quick = el.matches(NO_SKELETON);
      if (quick) el.dataset.nosk = '';
      [...el.childNodes].forEach((n) => {
        if (n.nodeType === 3 && n.nodeValue.trim()) { const s = document.createElement('span'); s.className = 'lt'; n.replaceWith(s); s.append(n); }
      });
      return { kind, el, dur: quick ? 220 : 460, stagger: quick ? 60 : 120, label: 'Loading content', render(p) { el.classList.toggle('in', p > 0); } };
    }
    if (kind === 'draw') {
      const shapes = el.matches('path,line,polyline,circle,rect,ellipse') ? [el] : $$('path,line,polyline,circle,rect,ellipse', el);
      shapes.forEach((s) => { s.setAttribute('pathLength', '1'); s.classList.add('dr'); });
      return { kind, el, dur: durAttr ?? 380, label: 'Drawing diagram', render(p) { shapes.forEach((s) => { s.classList.toggle('in', p > 0); s.style.strokeDashoffset = String(1 - p); }); } };
    }
    if (kind === 'bar') {
      const w = +el.dataset.w, from = +(el.dataset.from ?? 0);
      return { kind, el, dur: durAttr ?? 850, label: 'Plotting chart', render(p) { el.style.setProperty('--w', `${w}%`); el.style.width = `${from + (w - from) * easeOut(p)}%`; } };
    }
    if (kind === 'count') {
      const goal = +el.dataset.goal;
      return { kind, el, dur: durAttr ?? 850, label: 'Plotting chart', render(p) { el.style.visibility = p > 0 ? 'visible' : 'hidden'; el.textContent = `−${p > 0 ? Math.round(goal * easeOut(p)) : goal}%`; } };
    }
    if (kind === 'cls') {
      const target = $(el.dataset.t, el.closest('.page'));
      const hold = el.dataset.hold !== '0';
      return { kind, el: target, dur: durAttr ?? 600, label: el.dataset.label || 'Composing diagram', render(p) { target.classList.toggle(el.dataset.cls, hold ? p > 0 : p > 0 && p < 1); } };
    }
    if (kind === 'radar') {
      const CX = +el.dataset.cx, CY = +el.dataset.cy, R = +el.dataset.r, MAX = +el.dataset.max;
      const axes = $$('.rz-axis', el).map((a) => ({ b: +a.dataset.before, n: +a.dataset.now, a: (+a.dataset.a * Math.PI) / 180 }));
      const at = (v, x) => [CX + (v / MAX) * R * Math.sin(x.a), CY - (v / MAX) * R * Math.cos(x.a)];
      const before = $('.rz-before', el), now = $('.rz-now', el);
      const dotsB = $$('.rz-db', el), dotsN = $$('.rz-dn', el);
      return { kind, el, dur: durAttr ?? 1700, label: 'Drawing chart', render(p) {
        el.classList.toggle('on', p > 0);
        const kb = easeOut(clamp(p / 0.36, 0, 1));
        const kn = p >= 1 ? 1 : easeOut(clamp((p - 0.36) / 0.64, 0, 1));
        const vb = axes.map((x) => x.b * kb);
        const vn = axes.map((x, i) => vb[i] + (x.n - vb[i]) * kn);
        const show = (poly, vals) => poly.setAttribute('points', vals.map((v, i) => at(v, axes[i]).map((n) => n.toFixed(2)).join(',')).join(' '));
        show(before, vb); show(now, vn);
        before.style.opacity = p > 0 ? 1 : 0;
        now.style.opacity = kn > 0 ? 1 : 0;
        axes.forEach((x, i) => {
          const [bx, by] = at(vb[i], x), [nx, ny] = at(vn[i], x);
          dotsB[i].setAttribute('cx', bx.toFixed(2)); dotsB[i].setAttribute('cy', by.toFixed(2)); dotsB[i].style.opacity = p > 0 && x.b > 0 ? 1 : 0;
          dotsN[i].setAttribute('cx', nx.toFixed(2)); dotsN[i].setAttribute('cy', ny.toFixed(2)); dotsN[i].style.opacity = kn > 0 ? 1 : 0;
        });
      } };
    }
    if (kind === 'view') {
      return { kind, el, set: el.dataset.set, view: +el.dataset.view, dur: 0, label: 'Opening screen', render() {} };
    }
    if (kind === 'tab') {
      const tab = +el.dataset.tab;
      return { kind, el, tab, dur: 300, label: 'Opening section', render() {} };
    }
    throw new Error('Unknown piece ' + kind);
  }

  const TL = pages.map((page, index) => {
    seed = 7 + index * 131;
    normalise(page);
    const items = $$('[data-p]', page).map((el, dom) => ({ el, dom, beat: beatOf(el), order: +(el.dataset.o ?? 0) }));
    items.sort((a, b) => a.beat - b.beat || a.order - b.order || a.dom - b.dom);
    const skeletonUnits = {};
    items.forEach((it) => { if (it.el.dataset.p === 'block' && !it.el.matches(NO_SKELETON)) (skeletonUnits[it.beat] ||= []).push(it.el); });
    const skeletonPlaced = new Set();
    const pieces = [];
    const beatEnd = [];
    let t = 0, maxEnd = 0, beat = -1, pendingCount = null;
    for (const item of items) {
      if (item.beat !== beat) { t = Math.max(t, maxEnd); beat = item.beat; }
      // Each moment shows its own brief skeleton, so a held slide never sits on grey placeholders.
      if (skeletonUnits[beat]?.includes(item.el) && !skeletonPlaced.has(beat)) {
        skeletonPlaced.add(beat);
        t = Math.max(t, maxEnd);
        const units = skeletonUnits[beat];
        pieces.push({ kind: 'skel', el: units[0], beat, start: t, dur: 260, p: -1, label: 'Loading content', render(p) {
          if (reduced.matches) return;
          units.forEach((u) => { if (p > 0) buildSkeleton(u); u.classList.toggle('sk-on', p > 0); });
        } });
        t += 260; maxEnd = t;
      }
      const piece = makePiece(item.el);
      piece.beat = item.beat; piece.p = -1;
      pieces.push(piece);
      if (piece.kind === 'view') {
        // The nav item appears first, then its screen fades in over the previous one.
        t = Math.max(t, maxEnd);
        piece.start = t;
        t += 340; maxEnd = t;
        beatEnd[item.beat] = t;
        continue;
      }
      if (piece.kind === 'count') { piece.start = t; pendingCount = piece; continue; }
      if (piece.kind === 'block') {
        // Blocks overlap slightly, so the moment resolves as one top-to-bottom wave.
        piece.start = t;
        maxEnd = Math.max(maxEnd, t + piece.dur);
        t += piece.stagger;
      } else {
        t = Math.max(t, maxEnd);
        piece.start = t;
        t += piece.dur + GAP;
        maxEnd = t;
        if (piece.kind === 'bar' && pendingCount) { pendingCount.start = piece.start; pendingCount.dur = piece.dur; pendingCount = null; }
      }
      beatEnd[item.beat] = Math.max(t, maxEnd);
    }
    // A beat with no pieces of its own holds the previous beat's end.
    for (let b = 0; b < scenes[index].length; b++) if (beatEnd[b] == null) beatEnd[b] = b ? beatEnd[b - 1] : 0;
    beatEnd.length = scenes[index].length;
    return { pieces, beatEnd, end: beatEnd[beatEnd.length - 1], clock: 0, tab: null, tabs: $$('.scene', page), tabBtns: $$('.tabs button', page), viewSets: $$('[data-viewset]', page).map((x) => x.dataset.viewset), viewOverride: {}, viewCur: {} };
  });

  /* ------------------------------------------------------------------ *
   * Playback
   * ------------------------------------------------------------------ */
  let cur = 0, clock = 0, running = false, stopAt = 0, lastFrame = 0, raf = 0, startTimer = 0;
  let mode = 'step', onCover = true, held = false, paused = false, resumeOnShow = false;
  let activePiece = null, scale = 1;
  const done = new Set();

  function applyPieces(i, t, instant) {
    const tl = TL[i], page = pages[i];
    if (instant) page.classList.add('instant');
    let active = null, tab = -1, views = null;
    for (const pc of tl.pieces) {
      const p = t < pc.start ? 0 : pc.dur <= 0 || t >= pc.start + pc.dur ? 1 : (t - pc.start) / pc.dur;
      if (p !== pc.p) { pc.p = p; pc.render(p); }
      if (p > 0 && p < 1) active = pc;
      if (pc.kind === 'tab' && p > 0) tab = pc.tab;
      if (pc.kind === 'view' && p > 0) (views ||= {})[pc.set] = pc.view;
    }
    if (tl.tabs.length) showTab(i, tl.tab ?? Math.max(tab, 0));
    for (const set of tl.viewSets) showView(i, set, tl.viewOverride[set] ?? views?.[set] ?? 0);
    if (instant) { void page.offsetWidth; page.classList.remove('instant'); }
    return active;
  }

  function showTab(i, n) {
    const tl = TL[i];
    tl.tabs.forEach((s, j) => { const on = j === n; s.classList.toggle('on', on); s.inert = !on; });
    tl.tabBtns.forEach((b, j) => { b.classList.toggle('on', j === n); b.setAttribute('aria-selected', String(j === n)); });
  }

  function showView(i, set, n) {
    const tl = TL[i];
    if (tl.viewCur[set] === n) return;
    tl.viewCur[set] = n;
    $$(`[data-viewset="${set}"] > [data-v]`, pages[i]).forEach((v) => { const on = +v.dataset.v === n; v.classList.toggle('on', on); v.inert = !on; });
    $$(`[data-nav="${set}"]`, pages[i]).forEach((b) => b.classList.toggle('on', +b.dataset.v === n));
  }

  function setTime(t, opts = {}) {
    clock = clamp(t, 0, TL[cur].end);
    TL[cur].clock = clock;
    activePiece = applyPieces(cur, clock, !!opts.instant);
    placeWriter(activePiece);
    syncChrome();
  }

  const beatAt = (tl, t) => { for (let b = 0; b < tl.beatEnd.length; b++) if (t <= tl.beatEnd[b] + 0.5) return b; return tl.beatEnd.length - 1; };
  const nextBeatEnd = (tl, t) => { for (const e of tl.beatEnd) if (e > t + 0.5) return e; return tl.end; };
  const isDone = () => clock >= TL[cur].end - 0.5;

  function frame(now) {
    if (!running) return;
    const dt = Math.min(now - lastFrame, 48);
    lastFrame = now;
    const t = clock + dt;
    if (t >= stopAt) { running = false; setTime(stopAt); afterStop(); return; }
    setTime(t);
    raf = requestAnimationFrame(frame);
  }

  function play(to) {
    clearTimeout(startTimer);
    cancelAnimationFrame(raf);
    paused = false;
    TL[cur].viewOverride = {};
    if (reduced.matches) { running = false; setTime(to, { instant: true }); afterStop(); return; }
    stopAt = to; running = true; lastFrame = performance.now();
    syncChrome();
    raf = requestAnimationFrame(frame);
  }

  function halt() {
    clearTimeout(startTimer);
    cancelAnimationFrame(raf);
    running = false;
  }

  function afterStop() {
    placeWriter(null);
    if (isDone()) { held = false; complete(cur); }
    syncChrome();
  }

  const target = () => (mode === 'auto' && !held ? TL[cur].end : nextBeatEnd(TL[cur], clock));

  function advance() {
    if (onCover) { begin(); return; }
    const tl = TL[cur];
    if (isDone()) { if (cur < N - 1) goTo(cur + 1); return; }
    if (running) {
      const end = nextBeatEnd(tl, clock);
      halt();
      setTime(end, { instant: true });
      if (isDone()) afterStop();
      else if (mode === 'auto' && !held) play(tl.end);
      else afterStop();
      return;
    }
    play(target());
  }

  function back() {
    if (onCover) return;
    halt(); paused = false;
    const tl = TL[cur];
    tl.viewOverride = {};
    let prevEnd = -1;
    for (const e of tl.beatEnd) if (e < clock - 1) prevEnd = e;
    if (prevEnd >= 0) { held = true; setTime(prevEnd, { instant: true }); placeWriter(null); return; }
    if (cur > 0) { held = true; goTo(cur - 1, { hold: true }); return; }
    setTime(0, { instant: true });
    showCover();
  }

  function skip() {
    if (onCover) begin({ noPlay: true });
    halt(); held = false; paused = false;
    setTime(TL[cur].end, { instant: true });
    afterStop();
  }

  function togglePause() {
    if (onCover) { begin(); return; }
    if (running) { halt(); paused = true; placeWriter(null); syncChrome(); return; }
    if (!isDone()) { held = false; play(target()); }
  }

  function toggleMode() {
    mode = mode === 'auto' ? 'step' : 'auto';
    held = false;
    if (running) stopAt = mode === 'auto' ? TL[cur].end : nextBeatEnd(TL[cur], clock);
    syncChrome();
  }

  function replay() {
    if (onCover) return;
    halt(); held = false; paused = false;
    TL[cur].tab = null;
    TL[cur].viewOverride = {};
    setTime(0, { instant: true });
    startTimer = setTimeout(() => play(target()), reduced.matches ? 0 : 260);
    if (reduced.matches) { clearTimeout(startTimer); play(TL[cur].beatEnd[0]); }
  }

  function restart() {
    halt();
    done.clear();
    TL.forEach((tl, i) => { tl.clock = 0; tl.tab = null; tl.viewOverride = {}; applyPieces(i, 0, true); });
    $('#tocList').replaceChildren();
    cur = 0; clock = 0; held = false; paused = false;
    showCover();
    history.replaceState(null, '', location.pathname + location.search);
  }

  function showCover() {
    onCover = true; halt(); placeWriter(null);
    $('#cover').classList.remove('off');
    clearPageMotion();
    pages.forEach((p) => p.classList.remove('current'));
    syncChrome();
  }

  function begin(opts = {}) {
    onCover = false;
    $('#cover').classList.add('off');
    goTo(0, { first: true, noPlay: opts.noPlay });
  }

  // One calm, direction-aware page change: the old page lifts away, the new one settles in.
  function clearPageMotion() {
    pages.forEach((p) => { p.getAnimations().forEach((a) => a.cancel()); p.classList.remove('leaving'); });
  }

  function swapPages(from, to, dir) {
    clearPageMotion();
    if (reduced.matches || narrow.matches) return;
    if (from && from !== to) {
      from.classList.add('leaving');
      const out = from.animate(
        [{ opacity: 1, transform: 'translateY(0)' }, { opacity: 0, transform: `translateY(${-10 * dir}px)` }],
        { duration: 220, easing: 'cubic-bezier(.4,0,1,1)', fill: 'forwards' },
      );
      out.onfinish = () => { from.classList.remove('leaving'); out.cancel(); };
    }
    to.animate(
      [{ opacity: 0, transform: `translateY(${14 * dir}px)` }, { opacity: 1, transform: 'translateY(0)' }],
      { duration: 480, delay: from && from !== to ? 170 : 40, easing: 'cubic-bezier(.16,1,.3,1)', fill: 'backwards' },
    );
  }

  function goTo(i, opts = {}) {
    i = clamp(i, 0, N - 1);
    halt();
    if (onCover) { onCover = false; $('#cover').classList.add('off'); }
    paused = false;
    if (!opts.hold) held = false;
    // Jumping ahead means the earlier sections have been written.
    for (let j = 0; j < i; j++) if (!done.has(j)) { TL[j].clock = TL[j].end; applyPieces(j, TL[j].end, true); complete(j, true); }
    const moved = i !== cur || opts.first;
    const prev = cur;
    if (i !== cur) { TL[cur].clock = clock; }
    cur = i;
    pages.forEach((p, j) => { const on = j === i; p.classList.toggle('current', on); p.inert = !on; });
    if (moved && !opts.instant) swapPages(opts.first ? null : pages[prev], pages[i], i >= prev ? 1 : -1);
    else clearPageMotion();
    $('#main').scrollTop = 0;
    const tl = TL[i];
    if (opts.beat != null) {
      setTime(tl.beatEnd[clamp(opts.beat, 0, tl.beatEnd.length - 1)], { instant: true });
      if (isDone()) complete(i, true);
      return;
    }
    if (done.has(i)) { tl.tab = opts.tab ?? tl.tab; setTime(tl.end, { instant: true }); return; }
    setTime(tl.clock, { instant: true });
    if (opts.noPlay) return;
    if (reduced.matches) { play(nextBeatEnd(tl, clock)); return; }
    startTimer = setTimeout(() => play(target()), moved && !opts.instant ? (opts.first ? 320 : 560) : 0);
  }

  function complete(i, quiet) {
    if (done.has(i)) { syncChrome(); return; }
    done.add(i);
    addTocEntry(i, quiet);
    syncChrome();
  }

  /* ------------------------------------------------------------------ *
   * Table of contents
   * ------------------------------------------------------------------ */
  function addTocEntry(i, quiet) {
    const li = document.createElement('li');
    li.className = 'toc-item' + (quiet || reduced.matches ? '' : ' arriving');
    li.dataset.i = i;
    const btn = document.createElement('button');
    btn.className = 'toc-btn';
    btn.innerHTML = '<span class="toc-no"></span><span class="toc-title"></span>';
    $('.toc-no', btn).textContent = pad(i + 1);
    $('.toc-title', btn).textContent = pages[i].dataset.title;
    btn.onclick = () => { TL[i].tab = TL[i].tabs.length ? TL[i].tab : null; goTo(i); closeDrawer(); };
    const wrap = document.createElement('div');
    wrap.className = 'toc-subwrap';
    const sub = document.createElement('ol');
    sub.className = 'toc-sub';
    SUBS[i].forEach(([label, sel, tab]) => {
      const row = document.createElement('li');
      const b = document.createElement('button');
      b.textContent = label;
      b.onclick = () => { goTo(i, { tab: tab ?? undefined }); if (tab != null) { TL[i].tab = tab; showTab(i, tab); } if (sel) spotlight($(sel, pages[i])); closeDrawer(); };
      row.append(b);
      sub.append(row);
    });
    wrap.append(sub);
    li.append(btn, wrap);
    const list = $('#tocList');
    const after = $$('.toc-item', list).find((x) => +x.dataset.i > i);
    list.insertBefore(li, after || null);
    if (!quiet && !reduced.matches) setTimeout(() => li.classList.remove('arriving'), 560);
    return li;
  }

  function spotlight(el) {
    if (!el) return;
    el.classList.remove('spot');
    void el.offsetWidth;
    el.classList.add('spot');
    if (narrow.matches) el.scrollIntoView({ block: 'center', behavior: reduced.matches ? 'auto' : 'smooth' });
    setTimeout(() => el.classList.remove('spot'), 1600);
  }

  /* ------------------------------------------------------------------ *
   * The writer: a single caret that follows the heading being typed
   * ------------------------------------------------------------------ */
  const caret = $('#caret');
  function placeWriter(pc) {
    if (!running || !pc || !pc.typed || reduced.matches) { caret.classList.remove('on'); return; }
    const r = pc.anchor();
    caret.style.height = `${r.height * 0.78}px`;
    caret.style.transform = `translate(${r.left + 2}px,${r.top + r.height * 0.11}px)`;
    caret.classList.add('on');
  }

  /* ------------------------------------------------------------------ *
   * Chrome
   * ------------------------------------------------------------------ */
  const statusEl = $('#status'), statusText = $('#statusText');
  function setStatus(cls, text) {
    if (statusEl.dataset.c !== cls) { statusEl.className = 'status ' + cls; statusEl.dataset.c = cls; }
    if (statusText.textContent !== text) statusText.textContent = text;
  }

  function syncChrome() {
    const tl = TL[cur];
    const shimmer = running ? cur : -1;
    if (shimmer !== syncChrome.shimmer) {
      syncChrome.shimmer = shimmer;
      pages.forEach((p, j) => p.classList.toggle('loading', j === shimmer));
    }
    const complete = !onCover && isDone();
    const b = beatAt(tl, clock);
    if (onCover) setStatus('', 'Ready to write');
    else if (running) setStatus('writing', activePiece?.label || 'Writing');
    else if (paused) setStatus('paused', 'Paused');
    else if (complete) setStatus('saved', done.size === N ? 'Document complete' : 'Section saved');
    else setStatus('paused', mode === 'step' || held ? 'Waiting for you' : 'Paused');

    $('#crumb').textContent = onCover ? 'New document' : pages[cur].dataset.title;
    $('#tocCount').textContent = `${done.size} / ${N}`;
    $('#tocBar').style.width = `${(done.size / N) * 100}%`;
    $('#tocEmpty').hidden = done.size > 0;
    $$('.toc-item').forEach((li) => li.classList.toggle('current', !onCover && +li.dataset.i === cur));

    const next = $('#next');
    const last = cur === N - 1;
    next.disabled = !onCover && complete && last;
    $('#nextLabel').textContent = onCover ? 'Start writing' : complete ? (last ? 'Ready for demo' : 'Next section') : running ? 'Next' : 'Continue';
    $('#prev').disabled = onCover;
    $('#skip').disabled = !onCover && complete;
    $('#replay').disabled = onCover;
    $('#pauseIcon').hidden = !running;
    $('#playIcon').hidden = running;
    $('#pause').disabled = !onCover && complete;
    $('#pause').setAttribute('aria-label', running ? 'Pause writing' : 'Resume writing');
    const seg = $('#mode');
    seg.dataset.mode = mode;
    seg.setAttribute('aria-pressed', String(mode === 'step'));

    if (!onCover) {
      const key = `${cur}.${b}`;
      if (key !== syncChrome.key) {
        syncChrome.key = key;
        const [title, line] = scenes[cur][b];
        $('#announce').textContent = `Chapter ${cur + 1}, moment ${b + 1}: ${title}. ${line}`;
        history.replaceState(null, '', `#${cur + 1}.${b + 1}`);
        updatePresenter();
      }
    }
  }

  function fit() {
    const main = $('#main'), stage = $('#stage');
    if (narrow.matches) { scale = 1; stage.style.transform = ''; $('#union').style.setProperty('--u', String(Math.min(1, (main.clientWidth - 32) / 1072))); return; }
    const w = main.clientWidth, h = main.clientHeight;
    scale = Math.min(w / 1200, h / 760);
    const x = Math.round((w - 1200 * scale) / 2), y = Math.round((h - 760 * scale) / 2);
    stage.style.transform = `translate(${x}px,${y}px) scale(${scale})`;
  }

  function toggleToc() {
    if (narrow.matches) { $('#app').classList.toggle('toc-open'); return; }
    $('#app').classList.toggle('toc-closed');
    const t0 = performance.now();
    (function settle(now) { fit(); if (now - t0 < 460) requestAnimationFrame(settle); })(t0);
  }
  const closeDrawer = () => $('#app').classList.remove('toc-open');

  /* ------------------------------------------------------------------ *
   * Presenter notes window (same notes, cues and sources as the original)
   * ------------------------------------------------------------------ */
  let presenterWindow = null, started = null;
  function openPresenter() {
    if (presenterWindow && !presenterWindow.closed) { presenterWindow.focus(); return; }
    presenterWindow = window.open('', 'notefly-presenter', 'width=1000,height=850');
    if (!presenterWindow) {
      const m = $('#popup-message');
      m.style.display = 'block';
      setTimeout(() => (m.style.display = 'none'), 6000);
      return;
    }
    presenterWindow.document.write(`<!doctype html><html><head><meta charset="utf-8"><title>Notefly journey | presenter</title><style>*{box-sizing:border-box}body{font:16px/1.6 Inter,system-ui,sans-serif;background:#fbfcfe;color:#1b1c21;margin:0;padding:25px 35px}header{position:sticky;top:0;background:#fbfcfe;border-bottom:1px solid #e5e9f1;padding:12px 0;display:flex;gap:15px;justify-content:space-between;align-items:center}button{border:0;border-radius:99px;padding:9px 15px;background:#0f1729;color:white;font:inherit;font-size:14px;cursor:pointer}button:disabled{opacity:.3}h1{line-height:1.1;font-size:32px;letter-spacing:-.03em}.meta{font-size:13px;color:#5f6673}.cue{padding:18px 22px;background:#f4f7fd;border-radius:12px;border:1px solid #e5e9f1}.cue b{display:block;font-size:12px;text-transform:uppercase;color:#4a6390}.cue p{font-size:20px;margin:8px 0}.next{font-size:13px;color:#5f6673}li{margin:15px 0}.bridge{font-weight:650}details{margin-top:25px;border-top:1px solid #e5e9f1;padding-top:15px;font-size:12px}.small{font-size:11px;color:#5f6673}#clock{font-variant-numeric:tabular-nums}</style></head><body><header><div><b>Presenter view</b><div class="small">Share only the slide window</div></div><div><span id="clock">00:00</span> <button id="timer">Start timer</button></div><div><button id="back">←</button> <button id="forward">Next →</button></div></header><p class="meta" id="meta"></p><h1 id="heading"></h1><div class="cue"><b id="cue-title"></b><p id="cue"></p><span class="next" id="nextcue"></span></div><p id="opening"></p><ul id="points"></ul><p class="bridge" id="bridge"></p><details><summary>Sources and claim boundaries</summary><ul id="sources"></ul></details></body></html>`);
    presenterWindow.document.close();
    const d = presenterWindow.document;
    d.getElementById('back').onclick = back;
    d.getElementById('forward').onclick = advance;
    d.getElementById('timer').onclick = () => { started = Date.now(); d.getElementById('timer').textContent = 'Restart timer'; };
    presenterWindow.addEventListener('keydown', keyboard);
    updatePresenter();
  }

  function updatePresenter() {
    if (!presenterWindow || presenterWindow.closed) return;
    const d = presenterWindow.document;
    if (!d.getElementById('meta')) return;
    const tl = TL[cur], beat = beatAt(tl, clock), n = notes[cur];
    d.getElementById('meta').textContent = `Chapter ${cur + 1}/${N} · Moment ${beat + 1}/${scenes[cur].length} · Suggested chapter time ${pages[cur].dataset.minutes} · Total about 14 minutes`;
    d.getElementById('heading').textContent = pages[cur].dataset.title;
    d.getElementById('cue-title').textContent = scenes[cur][beat][0];
    d.getElementById('cue').textContent = scenes[cur][beat][1];
    d.getElementById('nextcue').textContent = beat < scenes[cur].length - 1 ? `Next reveal: ${scenes[cur][beat + 1][0]}` : cur < N - 1 ? `Next chapter: ${pages[cur + 1].dataset.title}` : 'Next: live product demo';
    d.getElementById('opening').textContent = n.opening;
    for (const [id, arr] of [['points', n.points], ['sources', n.sources]]) {
      d.getElementById(id).replaceChildren(...arr.map((text) => { const li = d.createElement('li'); li.textContent = text; return li; }));
    }
    d.getElementById('bridge').textContent = n.bridge;
    d.getElementById('back').disabled = onCover;
    d.getElementById('forward').disabled = cur === N - 1 && isDone();
  }
  setInterval(() => {
    if (presenterWindow && !presenterWindow.closed && started) {
      const s = Math.floor((Date.now() - started) / 1000);
      presenterWindow.document.getElementById('clock').textContent = `${pad(Math.floor(s / 60))}:${pad(s % 60)}`;
    }
  }, 1000);

  /* ------------------------------------------------------------------ *
   * Input
   * ------------------------------------------------------------------ */
  function full() {
    if (document.fullscreenElement) document.exitFullscreen?.();
    else document.documentElement.requestFullscreen?.().catch(() => {});
  }
  const toggleHelp = (on) => $('#help').classList.toggle('on', on);

  function keyboard(e) {
    if (e.altKey || e.ctrlKey || e.metaKey || /INPUT|TEXTAREA|SELECT/.test(e.target.tagName)) return;
    if ($('#help').classList.contains('on')) { if (e.key === 'Escape' || e.key === '?') toggleHelp(false); return; }
    if (e.target.tagName === 'BUTTON' && (e.key === ' ' || e.key === 'Enter')) return;
    const k = e.key.length === 1 ? e.key.toLowerCase() : e.key;
    const map = {
      ArrowRight: advance, ' ': advance, ArrowDown: advance, PageDown: () => { if (onCover) begin(); else if (cur < N - 1) { skip(); goTo(cur + 1); } },
      ArrowLeft: back, ArrowUp: back, PageUp: () => { if (!onCover && cur > 0) goTo(cur - 1); },
      Home: restart, End: () => { goTo(N - 1, { beat: scenes[N - 1].length - 1, instant: true }); },
      s: skip, p: togglePause, m: toggleMode, r: replay, t: toggleToc, f: full, n: openPresenter, '?': () => toggleHelp(true),
    };
    if (/^[1-6]$/.test(k)) { e.preventDefault(); goTo(+k - 1); return; }
    if (map[k]) { e.preventDefault(); map[k](); }
  }

  addEventListener('keydown', keyboard);
  $('#next').onclick = advance;
  $('#prev').onclick = back;
  $('#skip').onclick = skip;
  $('#pause').onclick = togglePause;
  $('#replay').onclick = replay;
  $('#mode').onclick = toggleMode;
  $('#tocToggle').onclick = toggleToc;
  $('#notes').onclick = openPresenter;
  $('#full').onclick = full;
  $('#help-btn').onclick = () => toggleHelp(true);
  $('#coverStart').onclick = () => begin();
  $('#help').onclick = (e) => { if (e.target.id === 'help') toggleHelp(false); };

  TL.forEach((tl, i) => tl.tabBtns.forEach((btn, n) => {
    btn.onclick = () => {
      if (cur !== i) return;
      if (done.has(i)) { tl.tab = n; showTab(i, n); return; }
      // Mid-write: finish everything up to the end of that tab, then wait.
      const piece = [...tl.pieces].reverse().find((p) => p.kind === 'tab' && p.tab === n + 1);
      const end = piece ? tl.beatEnd[piece.beat - 1] : tl.end;
      halt(); held = true;
      setTime(Math.max(end, clock), { instant: true });
      afterStop();
    };
  }));

  TL.forEach((tl, i) => $$('[data-nav]', pages[i]).forEach((btn) => {
    btn.onclick = () => {
      if (cur !== i || (btn.classList.contains('lu') && !btn.classList.contains('in'))) return;
      tl.viewOverride[btn.dataset.nav] = +btn.dataset.v;
      showView(i, btn.dataset.nav, +btn.dataset.v);
    };
  }));

  $$('.radar').forEach((fig) => {
    const tip = $('.rd-tip', fig);
    let hot = null;
    const mark = (i, on) => $$(`[data-i="${i}"]`, fig).forEach((x) => x.classList.toggle('hot', on));
    const clear = () => { if (hot !== null) mark(hot, false); hot = null; fig.classList.remove('hovering'); tip.classList.remove('on'); };
    fig.addEventListener('pointermove', (e) => {
      const axis = fig.classList.contains('on') ? e.target.closest?.('.rz-axis,.rz-lab') : null;
      if (!axis) { clear(); return; }
      if (axis.dataset.i !== hot) {
        if (hot !== null) mark(hot, false);
        hot = axis.dataset.i; mark(hot, true); fig.classList.add('hovering');
        tip.innerHTML = '<b></b><span></span>';
        $('b', tip).textContent = `${axis.dataset.name}: ${axis.dataset.before} → ${axis.dataset.now}`;
        $('span', tip).textContent = axis.dataset.list;
        tip.classList.add('on');
      }
      const r = fig.getBoundingClientRect(), k = r.width / fig.offsetWidth || 1;
      tip.style.transform = `translate(${Math.min((e.clientX - r.left) / k + 12, fig.offsetWidth - 240)}px,${Math.min((e.clientY - r.top) / k + 12, fig.offsetHeight - 110)}px)`;
    });
    fig.addEventListener('pointerleave', clear);
  });

  addEventListener('resize', () => { fit(); $$('.lu.sk-on', pages[cur]).forEach(buildSkeleton); });
  narrow.addEventListener?.('change', () => { clearPageMotion(); fit(); });
  document.fonts?.ready.then(() => {
    fit();
    $$('.lu').forEach((el) => delete el.dataset.skw);
    $$('.lu.sk-on').forEach(buildSkeleton);
  });
  document.addEventListener('visibilitychange', () => {
    if (document.hidden && running) { resumeOnShow = true; halt(); placeWriter(null); syncChrome(); }
    else if (!document.hidden && resumeOnShow) { resumeOnShow = false; play(stopAt); }
  });
  addEventListener('beforeprint', () => { halt(); TL.forEach((tl, i) => applyPieces(i, tl.end, true)); TL.forEach((tl) => tl.tabs.forEach((s) => (s.inert = false))); });
  addEventListener('afterprint', () => { TL.forEach((tl, i) => applyPieces(i, i === cur ? clock : done.has(i) ? tl.end : tl.clock, true)); });

  let touch = null;
  $('#main').addEventListener('touchstart', (e) => { const t = e.changedTouches[0]; touch = [t.clientX, t.clientY]; }, { passive: true });
  $('#main').addEventListener('touchend', (e) => {
    if (touch) { const t = e.changedTouches[0], dx = t.clientX - touch[0], dy = t.clientY - touch[1]; if (Math.abs(dx) > 80 && Math.abs(dx) > Math.abs(dy) * 1.5) dx < 0 ? advance() : back(); }
    touch = null;
  }, { passive: true });

  /* ------------------------------------------------------------------ *
   * Boot: a direct link like #4.2 restores that exact moment.
   * ------------------------------------------------------------------ */
  TL.forEach((tl, i) => applyPieces(i, 0, true));
  fit();
  document.documentElement.classList.add('ready');
  const m = location.hash.match(/^#(\d+)(?:\.(\d+))?$/);
  if (m && !(m[1] === '1' && (m[2] ?? '1') === '1')) {
    const i = clamp(+m[1] - 1, 0, N - 1);
    onCover = false;
    $('#cover').classList.add('off');
    goTo(i, { beat: clamp(+(m[2] ?? 1) - 1, 0, scenes[i].length - 1), instant: true, hold: true });
    held = !isDone();
    syncChrome();
  } else {
    showCover();
  }

  window.deck = { goTo, advance, back, skip, restart, togglePause, toggleMode, state: () => ({ cur, clock, end: TL[cur].end, running, onCover, mode, held, done: [...done], beat: beatAt(TL[cur], clock), beats: TL.map((t) => t.beatEnd.length), durations: TL.map((t) => Math.round(t.end)) }) };
})();

</script>
</body>
</html>

```
