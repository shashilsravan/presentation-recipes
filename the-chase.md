# The Chase

> Reusable prompt for `the-chase.html`. This title matches the portfolio gallery and this complete HTML template.

## Your assignment

Return one complete, runnable HTML presentation using the exact template below. Reproduce this demonstration unless I supply replacement content. When adapting the subject, preserve the supplied theme, retained frames and animation behaviour.

## Story and visual direction

Tell a fictional pre-match cricket story. Tomorrow is Orchard XI’s cup final. The captain asks whether to sweep a slow left-arm spinner. Eighteen recent deliveries contain ten short and eight fuller balls. That small sample informs a six-ball net rehearsal; it does not predict the next ball. The answer is conditional: consider a sweep for a reachable fuller ball with a safe gap, stay back for a short ball, confirm the field at the toss, and let the batter decide after release.

Keep exactly 17 main beats in this order: particle title; captain’s question with ten observations; scouting map; preparation depth; two-shot decision diagram; shared observation board; one animated net delivery; length/response comparison; likely field clues; 18-ball sample; six-ball rehearsal; cue-to-evidence chain; conditional answer; notebook cue; four cycling what-if cases; practice-to-match ascent; particle close. The what-if cases are internal variations of one beat. Do not restore the removed context-layer, headspace-packing or practice-curve beats.

Preserve the original fixed 1600 × 900 stage, Instrument Serif / Inter / JetBrains Mono, seeded 760-particle engine, sampling, morphs, camera transforms, diagram geometry, right-hand chat, word reveals, hash navigation and light/dark mode. Make every label and message fit this same pre-match decision. Use ordinary cricket language and credible small numbers. Do not introduce API paths, camelCase field diffs, giant record counts, costs or token metrics.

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
<meta name="description" content="A fictional pre-match cricket story in seventeen particle-driven beats.">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>The Chase</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#07080b;--ink:#eef0f5;--muted:#8a90a0;--faint:#4b5161;--line:rgba(255,255,255,.09);--panel:#0e1015;--panel2:#161920;
  --accent:#8299ff;--red:#ff6b81;--green:#5be39a;--amber:#f5c15c;
  --dot-ink:#e8ebf2;--dot-muted:#3d4352;
  --serif:'Instrument Serif',Georgia,serif;--sans:'Inter',system-ui,sans-serif;--mono:'JetBrains Mono',ui-monospace,monospace;
  --ease:cubic-bezier(.65,0,.35,1);
}
:root[data-theme="light"]{
  --bg:#f4f1ea;--ink:#141418;--muted:#55524c;--faint:#86827a;--line:rgba(0,0,0,.09);--panel:#fbfaf6;--panel2:#ece8df;
  --accent:#2f47e6;--red:#d23a54;--green:#1d8a52;--amber:#b7791f;
  --dot-ink:#17171c;--dot-muted:#a29b8d;
}
::view-transition-old(root),::view-transition-new(root){animation:none;mix-blend-mode:normal}
::view-transition-new(root){animation:reveal 1s var(--ease)}
@keyframes reveal{from{clip-path:circle(0 at 94% 6%)}to{clip-path:circle(160% at 94% 6%)}}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;background:var(--bg);color:var(--ink);font-family:var(--sans);overflow:hidden}
button{font:inherit;color:inherit;background:none;border:0;cursor:pointer}
#wrap{position:fixed;inset:0;overflow:hidden}
#stage{position:absolute;left:50%;top:50%;width:1600px;height:900px;transform-origin:center}
#world{position:absolute;inset:0;transform-origin:565px 445px;transition:transform 1.8s var(--ease)}
canvas{position:absolute;inset:0;width:1600px;height:900px}

.brand{position:absolute;left:80px;top:48px;display:flex;align-items:baseline;gap:28px;z-index:5}
.brand b{font-family:var(--serif);font-style:italic;font-weight:400;font-size:30px}
.acts{display:flex;gap:22px;font-family:var(--mono);font-size:11px;letter-spacing:.16em;text-transform:uppercase;color:var(--faint)}
.acts span{transition:color .6s var(--ease)}
.acts span.on{color:var(--ink)}
.tools{position:absolute;right:60px;top:44px;display:flex;gap:8px;z-index:6}
.tools button{height:32px;padding:0 12px;border-radius:999px;border:1px solid var(--line);font-family:var(--mono);font-size:11px;color:var(--muted);transition:.3s var(--ease)}
.tools button:hover{color:var(--ink);border-color:var(--ink)}
.cap{position:absolute;left:80px;bottom:52px;width:1000px;z-index:5}
.cap small{display:block;font-family:var(--mono);font-size:11.5px;letter-spacing:.18em;text-transform:uppercase;color:var(--accent);margin-bottom:10px;min-height:14px}
.cap p{font-family:var(--serif);font-size:36px;line-height:1.1;letter-spacing:-.01em}
.cap p .w{display:inline-block;opacity:0;animation:win .9s var(--ease) both;animation-delay:calc(var(--i)*55ms + 250ms);white-space:pre}
.cap p .w.it{font-style:italic;color:var(--muted)}
@keyframes win{from{opacity:0;transform:translateY(14px);filter:blur(6px)}to{opacity:1;transform:none;filter:none}}
.count{position:absolute;right:60px;bottom:52px;font-family:var(--mono);font-size:11px;color:var(--faint);z-index:5;letter-spacing:.1em}
.prog{position:absolute;left:0;top:0;height:2px;background:var(--accent);transition:width 1s var(--ease);z-index:7}

.layer{position:absolute;inset:0;pointer-events:none;transition:opacity .7s var(--ease)}
.layer.out,.layer.pre{opacity:0}
.lb{position:absolute;transform:translate(-50%,-50%);white-space:nowrap;text-align:center}
.lb.l{transform:translate(0,-50%);text-align:left}
.lb.r{transform:translate(-100%,-50%);text-align:right}
.mono{font-family:var(--mono);font-size:12.5px;letter-spacing:.06em;color:var(--muted)}
.up{text-transform:uppercase;letter-spacing:.15em}
.num{font-family:var(--serif);font-size:42px;line-height:1}
.num.s{font-size:28px}
.txt{font-size:14px;color:var(--muted)}
.ink{color:var(--ink)}.acc{color:var(--accent)}.red{color:var(--red)}.grn{color:var(--green)}.amb{color:var(--amber)}
.tag{background:var(--bg);padding:6px 10px;border-radius:10px}
.gate{position:absolute;border-radius:3px;background:var(--accent);box-shadow:0 0 24px var(--accent)}
.gate.red{background:var(--red);box-shadow:0 0 24px var(--red)}
.sq{position:absolute;width:12px;height:12px;border:1px solid var(--faint);border-radius:3px}
.cell{position:absolute;width:86px;height:86px;margin:-43px 0 0 -43px;border:1px solid var(--line);border-radius:12px}
.cell span{position:absolute;left:8px;top:6px;font-family:var(--mono);font-size:10px;color:var(--faint)}
.cell.on{border-color:var(--accent)}.cell.on span{color:var(--accent)}
.cell.off{border-style:dashed;border-color:var(--red)}.cell.off span{color:var(--red)}
.code{position:absolute;font-family:var(--mono);font-size:12px;line-height:1.85;color:var(--muted);border-left:2px solid var(--accent);padding-left:16px}
.code b{color:var(--ink);font-weight:500}
.dash{position:absolute;border:1px dashed var(--red);border-radius:14px}
svg.ov{position:absolute;inset:0;overflow:visible}
svg.ov path,svg.ov line{fill:none;stroke:var(--faint);stroke-width:1}
svg.ov .am{stroke:var(--amber);stroke-dasharray:4 5}
.scan{position:absolute;width:2px;background:var(--green);box-shadow:0 0 20px var(--green);animation:scan 2.8s var(--ease) infinite}
@keyframes scan{0%{transform:translateX(0);opacity:0}10%{opacity:1}90%{opacity:1}100%{transform:translateX(760px);opacity:0}}
.leg{position:absolute;display:flex;gap:18px;font-family:var(--mono);font-size:11px;color:var(--muted)}
.leg i{display:inline-block;width:9px;height:9px;margin-right:7px;vertical-align:-1px;background:var(--ink)}
.leg i.c{border-radius:50%}.leg i.s{border-radius:1px;background:var(--accent)}.leg i.r{border-radius:50%;background:none;border:1.5px solid var(--muted)}
.leg i.t{background:none;width:0;height:0;border-left:5px solid transparent;border-right:5px solid transparent;border-bottom:9px solid var(--red)}

#chat{position:absolute;left:1110px;top:118px;width:430px;height:690px;border-radius:22px;background:var(--panel);border:1px solid var(--line);z-index:4;display:flex;flex-direction:column;overflow:hidden;transition:transform 1.1s var(--ease),opacity 1.1s var(--ease)}
#chat.hide{transform:translateX(80px) scale(.97);opacity:0;pointer-events:none}
#chat.pulse{animation:cpulse 1.4s var(--ease)}
@keyframes cpulse{0%{box-shadow:0 0 0 0 color-mix(in srgb,var(--accent) 50%,transparent)}100%{box-shadow:0 0 0 30px transparent}}
#chat header{display:flex;justify-content:space-between;align-items:center;padding:15px 20px;border-bottom:1px solid var(--line);font-family:var(--mono);font-size:12px;color:var(--muted)}
#chat header b{color:var(--ink);font-weight:500}
#thread{flex:1;padding:18px 20px;display:flex;flex-direction:column;gap:14px;overflow:hidden}
.msg{display:grid;grid-template-columns:34px 1fr;gap:12px}
.msg.hide{display:none}
.msg.enter{animation:msgin .8s var(--ease) both}
@keyframes msgin{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
.av{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;font-family:var(--mono);font-size:11px;background:var(--panel2);color:var(--muted)}
.av.at{background:var(--accent);color:var(--bg);font-family:var(--serif);font-style:italic;font-size:19px}
.who{font-size:13px;font-weight:600}
.who span{font-weight:400;color:var(--faint);font-family:var(--mono);font-size:11px;margin-left:8px}
.body{font-size:14px;line-height:1.5;margin-top:3px}
.body .men{color:var(--accent)}
.body em{font-style:normal;color:var(--accent)}
.body b{font-family:var(--serif);font-weight:400;font-size:21px}
.body code{font-family:var(--mono);font-size:11.5px}
.body ol{margin:6px 0 0 18px}.body li{margin:3px 0}
.body .pl{margin-top:8px;font-size:13px;color:var(--muted)}
.st{font-family:var(--mono);font-size:12px;color:var(--muted);margin-top:4px;display:flex;justify-content:space-between}
.st b{color:var(--ink);font-weight:500}
.trace{margin-top:10px;display:flex;flex-wrap:wrap;gap:5px}
.trace span{font-family:var(--mono);font-size:10.5px;padding:3px 7px;border-radius:6px;background:var(--panel2);color:var(--faint);transition:.4s var(--ease)}
.trace span.done{color:var(--ink)}
.trace span.now{background:var(--accent);color:var(--bg)}
.btns{display:flex;gap:8px;margin-top:10px}
.btn{font-size:12.5px;padding:6px 11px;border-radius:9px;border:1px solid var(--line)}
.btn.pri{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.btn.ok{background:var(--green);color:var(--bg);border-color:var(--green)}
.meta{display:block;font-family:var(--mono);font-size:10.5px;color:var(--faint);margin-top:8px}
.caret{display:inline-block;width:2px;height:15px;background:var(--accent);vertical-align:-3px;animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.title{position:absolute;left:0;right:0;top:640px;text-align:center;z-index:5;transition:opacity .9s var(--ease)}
.title p{font-family:var(--serif);font-size:32px;color:var(--muted)}
.title small{display:block;margin-top:14px;font-family:var(--mono);font-size:11.5px;letter-spacing:.2em;text-transform:uppercase;color:var(--faint)}
.title.hide{opacity:0}
.badge{width:26px;height:26px;margin:0 auto;border-radius:50%;border:1px solid var(--accent);display:grid;place-items:center;font-family:var(--mono);font-size:11px;color:var(--accent);background:var(--bg);box-shadow:0 0 18px color-mix(in srgb,var(--accent) 40%,transparent)}
.gate.tier{animation:tierflash 3.2s var(--ease) infinite}
@keyframes tierflash{0%,70%,100%{background:var(--accent);box-shadow:0 0 24px var(--accent)}80%{background:var(--red);box-shadow:0 0 30px var(--red)}}
.board{position:absolute;border:1px solid var(--line);border-radius:18px;background:color-mix(in srgb,var(--panel) 70%,transparent)}
.fcard{position:absolute;width:212px;height:92px;padding:12px 14px;opacity:0;transform:translateY(6px) scale(.97);transition:opacity .6s var(--ease),transform .6s var(--ease)}
.fcard.on{opacity:1;transform:none}
.fcard b{display:block;font-family:var(--mono);font-size:11px;letter-spacing:.08em;color:var(--accent);font-weight:500}
.fcard span{display:block;font-family:var(--serif);font-size:19px;line-height:1.15;margin-top:5px;color:var(--ink)}
.fcard i{display:block;font-style:normal;font-family:var(--mono);font-size:10px;color:var(--faint);margin-top:5px}
.hbb{opacity:0;transition:opacity .7s var(--ease)}.hbb.on{opacity:1}
.gwh{position:absolute;top:138px;width:140px;text-align:center;transition:.4s var(--ease)}
.gwh em{display:block;font-style:normal;font-family:var(--serif);font-size:30px;line-height:1;color:var(--faint);transition:.4s var(--ease)}
.gwh b{display:block;font-family:var(--mono);font-size:11.5px;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);font-weight:500;margin-top:4px;transition:.4s var(--ease)}
.gwh span{display:block;font-size:12px;color:var(--faint);margin-top:2px}
.gwh.on em,.gwh.on b{color:var(--accent)}.gwh.done em{color:var(--ink)}.gwh.bad em,.gwh.bad b{color:var(--red)}
.gwdv{position:absolute;left:300px;top:455px;width:530px;border-top:1px dashed var(--line)}
.tk{position:absolute;width:250px;padding:9px 12px 10px;border-radius:12px;background:var(--panel);border:1px solid var(--line);font-family:var(--mono);font-size:11px;line-height:1.45;opacity:0;transform:translateY(6px);transition:opacity .45s var(--ease),transform .45s var(--ease);box-shadow:0 10px 30px rgba(0,0,0,.18)}
.tk.on{opacity:1;transform:none}
.tk small{display:block;font-size:9.5px;letter-spacing:.14em;text-transform:uppercase;color:var(--faint)}
.tk b{display:block;font-weight:500;color:var(--ink)}
.tk i{display:block;font-style:normal;color:var(--muted)}
.tk .sp{display:inline-block;margin:5px 5px 0 0;padding:1px 7px;border:1.5px solid var(--accent);border-radius:4px;color:var(--accent);font-size:10.5px;letter-spacing:.06em;text-transform:uppercase;opacity:0;transform:rotate(-4deg) scale(1.8);transition:opacity .25s var(--ease),transform .35s cubic-bezier(.2,1.6,.4,1)}
.tk .sp.on{opacity:1;transform:rotate(-4deg) scale(1)}
.tk .sp.g{border-color:var(--green);color:var(--green)}.tk .sp.r{border-color:var(--red);color:var(--red)}
.tk.bad{border-color:color-mix(in srgb,var(--red) 55%,transparent)}.tk.bad b{color:var(--red)}
.gwf{position:absolute;left:100px;top:598px;width:320px;padding:10px 14px;border-left:2px solid var(--green);background:var(--panel);border-radius:0 12px 12px 0;opacity:0;transform:translateX(-10px);transition:.6s var(--ease)}
.gwf.on{opacity:1;transform:none}
.gwf b{display:block;font-family:var(--mono);font-size:10.5px;letter-spacing:.08em;color:var(--green);font-weight:500}
.gwf span{display:block;font-family:var(--serif);font-size:24px;line-height:1.1;margin-top:3px}
.gwf i{display:block;font-style:normal;font-family:var(--mono);font-size:10px;color:var(--faint);margin-top:4px}
.gwpop{position:absolute;transform:translate(-50%,-50%);opacity:0;transition:opacity .35s var(--ease);white-space:nowrap}
.gwpop.on{opacity:1}
</style>
</head>
<body>
<div class="prog" id="prog"></div>
<div id="wrap"><div id="stage">
  <div id="world"><canvas id="cv"></canvas><div id="layers"></div></div>
  <div class="brand"><b>Crease Chase</b><div class="acts" id="acts"><span>I · The dressing room</span><span>II · Reading the field</span><span>III · Holding our nerve</span></div></div>
  <div class="tools"><button id="theme" aria-label="Toggle light and dark">light / dark</button></div>
  <div class="title" id="title"><p>Tomorrow’s final. One shot to think through.</p><small>→ to begin</small></div>
  <aside id="chat" class="hide">
    <header><b>#pre-match-dressing-room</b><span>thread</span></header>
    <div id="thread">
      <div class="msg hide" id="mU"><div class="av">OC</div><div><div class="who">Orchard Cricket Club<span>Before practice</span></div><div class="body" id="mUt"></div></div></div>
      <div class="msg hide" id="mS"><div class="av at">c</div><div><div class="who">Chase<span id="mSs"></span></div><div class="st"><span id="mSv"></span><b id="clock">00:00.0</b></div><div class="trace" id="trace"></div></div></div>
      <div class="msg hide" id="mR"><div class="av at">c</div><div><div class="who">Chase<span>Plan agreed</span></div><div class="body" id="mRt"></div></div></div>
      <div class="msg hide" id="mW1"><div class="av">OC</div><div><div class="who">Orchard Cricket Club<span>what if</span></div><div class="body" id="mW1t"></div></div></div>
      <div class="msg hide" id="mW2"><div class="av at">c</div><div><div class="who">Chase</div><div class="body" id="mW2t"></div></div></div>
    </div>
  </aside>
  <div class="cap" id="cap"><small id="capk"></small><p id="capl"></p></div>
  <div class="count" id="count"></div>
</div></div>

<script>
(function(){
'use strict';
var $=function(s){return document.querySelector(s)};
var W=1600,H=900,N=760,DPR=Math.min(2,window.devicePixelRatio||1.5);
var cv=$('#cv'),cx=cv.getContext('2d');cv.width=W*DPR;cv.height=H*DPR;cx.scale(DPR,DPR);

function rng(s){return function(){s|=0;s=s+0x6D2B79F5|0;var t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
var R=rng(11),P=[],perm=[],PI_=[];
for(var i=0;i<N;i++){P.push({a:R(),b:R(),c:R(),d:R(),x:R()*W,y:-30-R()*700,r:1.6,al:.9,col:[160,160,170],sx:0,sy:0,sr:0,sa:0,sc:[0,0,0],dl:0});perm.push(i)}
for(i=N-1;i>0;i--){var j=Math.floor(R()*(i+1)),t=perm[i];perm[i]=perm[j];perm[j]=t}
perm.forEach(function(p,k){PI_[p]=k});

/* theme */
var TH={};
function hex(h){h=(h||'').trim();if(h[0]!=='#')return[128,128,128];if(h.length===4)h='#'+h[1]+h[1]+h[2]+h[2]+h[3]+h[3];return[parseInt(h.substr(1,2),16),parseInt(h.substr(3,2),16),parseInt(h.substr(5,2),16)]}
function readTheme(){var s=getComputedStyle(document.documentElement);TH.ink=hex(s.getPropertyValue('--dot-ink'));TH.muted=hex(s.getPropertyValue('--dot-muted'));['accent','red','green','amber','bg'].forEach(function(k){TH[k]=hex(s.getPropertyValue('--'+k))});TH.light=document.documentElement.getAttribute('data-theme')==='light'}
function applyTheme(t){document.documentElement.setAttribute('data-theme',t);try{localStorage.setItem("chase-theme",t)}catch(e){}readTheme()}
var saved=null;try{saved=localStorage.getItem("chase-theme")}catch(e){}
applyTheme(saved||(window.matchMedia&&matchMedia('(prefers-color-scheme: light)').matches?'light':'dark'));
$('#theme').onclick=function(){var n=document.documentElement.getAttribute('data-theme')==='light'?'dark':'light';if(document.startViewTransition)document.startViewTransition(function(){applyTheme(n)});else applyTheme(n)};

/* helpers */
var GC={};
function groups(key,ws){if(GC[key])return GC[key];var tot=ws.reduce(function(a,b){return a+b},0),c=ws.map(function(w){return Math.floor(w/tot*N)}),s=c.reduce(function(a,b){return a+b},0);c[0]+=N-s;
  var g=new Array(N),jj=new Array(N),k=0;for(var q=0;q<c.length;q++)for(var m=0;m<c[q];m++){g[perm[k]]=q;jj[perm[k]]=m;k++}return GC[key]={g:g,j:jj,c:c}}
function sun(x,y,j,sp){var a=j*2.39996,r=sp*Math.sqrt(j+.5);return[x+Math.cos(a)*r,y+Math.sin(a)*r]}
function grid(x,y,j,cols,sp){return[x+(j%cols)*sp,y+Math.floor(j/cols)*sp]}
function ease(k){return k<.5?4*k*k*k:1-Math.pow(-2*k+2,3)/2}
var SH={};
var TXT={};
function paintText(o,key){var T=TXT[key];o.textAlign='center';o.textBaseline='middle';if(T.font)o.font=T.font;
  T.lines.forEach(function(l,i){if(Array.isArray(l)){o.font=l[1];o.fillText(l[0],T.cx,l[2])}else o.fillText(l,T.cx,T.cy+(i-(T.lines.length-1)/2)*T.lh)})}
function textPts(key,lines,font,cxp,cyp,lh){TXT[key]={lines:lines,font:font,cx:cxp,cy:cyp,lh:lh};var oc=document.createElement('canvas');oc.width=W;oc.height=H;var o=oc.getContext('2d');o.fillStyle='#000';paintText(o,key);
  var d=o.getImageData(0,0,W,H).data,pts=[],m=function(x,y){return x>=0&&y>=0&&x<W&&y<H&&d[(y*W+x)*4+3]>128};
  for(var y=0;y<H;y+=2)for(var x=0;x<W;x+=2)if(m(x,y)&&(!m(x-3,y)||!m(x+3,y)||!m(x,y-3)||!m(x,y+3)))pts.push([x,y]);
  for(var q=pts.length-1;q>0;q--){var z=Math.floor(R()*(q+1)),tt=pts[q];pts[q]=pts[z];pts[z]=tt}SH[key]=pts}
function shp(key,i){var s=SH[key];return s&&s.length?s[Math.floor(PI_[i]*s.length/N)]:null}

/* Fictional pre-match scouting data */
var MSG="tomorrow’s final: should we sweep their slow left-armer?";
var GN=[[400,360],[700,320],[600,575],[880,530]],GR=rng(42);
while(GN.length<58){var x=110+GR()*900,y=170+GR()*560,ok=true;for(var q=0;q<GN.length;q++)if(Math.hypot(GN[q][0]-x,GN[q][1]-y)<70){ok=false;break}if(ok)GN.push([x,y])}
var GE=[];GN.forEach(function(a,ia){var ds=GN.map(function(b,ib){return[Math.hypot(a[0]-b[0],a[1]-b[1]),ib]}).sort(function(p,q){return p[0]-q[0]});for(var k=1;k<=(ia<4?5:2);k++)GE.push([ia,ds[k][1]])});
var DN=[[150,445],[380,280],[380,445],[380,610],[650,360],[650,560],[920,445]],DE=[[0,1],[0,2],[0,3],[1,4],[3,4],[1,5],[2,6],[4,6],[5,6],[3,6]];
var PV={S:[[180,270],[180,380],[180,490],[180,600],[180,700]],F:[[420,250],[420,330],[420,410],[420,490],[420,570],[420,650]],C:[[660,290],[660,410],[660,530],[660,640]],X:[[900,290],[900,410],[900,530],[900,640]]};
var PE=[['S0','F0'],['S0','F1'],['S1','F2'],['S2','F3'],['S2','F4'],['S3','F5'],['F0','C0'],['F1','C0'],['F2','C1'],['F3','C2'],['F4','C2'],['F5','C3'],['C0','X1'],['C1','X0'],['C2','X2'],['C3','X3']];
function pvp(k){return PV[k[0]][+k.slice(1)]}
var EDGES={gr:GE.map(function(e){return[GN[e[0]],GN[e[1]]]}),dag:DE.map(function(e){return[DN[e[0]],DN[e[1]]]}),pv:PE.map(function(e){return[pvp(e[0]),pvp(e[1])]})};
var C7=[[150,295,"Captain","1","question to settle"],[340,295,"Pitch","Dry","surface at practice"],[530,295,"Recent length","56%","short in our sample"],[720,295,"Batter","6","balls to rehearse"],[910,295,"Video","18","recent deliveries"],[150,600,"Length sample","10 / 18","balls pitched short"],[340,600,"Scoring area","Square","look for the open side"],[530,600,"Field sketch","TBC","confirm at the toss"],[720,600,"Shot choice","Wait","decide from the length"],[910,600,"Net plan","2","practice bowlers"]];
var GWA=[[160,300],[160,445],[160,590]],GWAN=["Batting Coach","Form Analyst","Fitness Coach"],GWL=[392,508],GWG=[340,490,640,790],GWM=[240,298,356,414,472,530,588,646],GWN=["Batting Coach","Pitch Reader","Form Analyst","Fitness Coach","Video Analyst","Shot Tracker","Ball Archive","Practice Nets"];
var HBA=[[190,300],[190,445],[190,590],[940,300],[940,445],[940,590]],HBS=[[450,300],[450,445],[450,590],[680,300],[680,445],[680,590]],HBW=[0,.7,1.4,2.1,2.8,4.7],HBN=["Batting Coach","Video Analyst","Length Analyst","Batting Partner","Field Observer","Net Coach"];
var HBF=[["F1","Shot options","sweep or play back"],["F2","Recent video","18 deliveries reviewed"],["F3","Length split","10 short · 8 fuller"],["F4","Batter cue","wait for the length"],["F5","Field sketch","confirm square leg"],["F6","Net plan","six balls · mixed lengths"]];
function rectPt(cx,cy,w,h,k,n){var per=2*(w+h),d=k/n*per;if(d<w)return[cx-w/2+d,cy-h/2];d-=w;if(d<h)return[cx+w/2,cy-h/2+d];d-=h;if(d<w)return[cx+w/2-d,cy+h/2];d-=w;return[cx-w/2,cy+h/2-d]}
var GX=[370,505,640,770],GWLP=24,REQX=[[0,150],[1.4,150],[2.4,370],[4.6,370],[5.4,505],[7.4,505],[8,572],[11,572],[11.5,640],[13,640],[14,985]],RESX=[[15,985],[15.2,985],[16,770],[17.4,770],[18.4,210]],ROGX=[[8.3,150],[9.3,478]];
var GWSC=[[0,""],[2.4,"Set a balanced stance. <i>Keep both shots available.</i>"],[5.4,"Watch the release. <i>Wait until the length becomes clear.</i>"],[8,"A short ball arrives. <i>Let the pre-decided sweep go.</i>"],[11,"The next ball is fuller. <i>Check the gap, then choose.</i>"],[13,"Get low without losing sight of the ball. <i>Make controlled contact.</i>"],[15,"Finish in balance. <i>The partner watches where it went.</i>"],[18.4,"One controlled sweep. <i>A useful rehearsal, not a guarantee.</i>"]],gwLast=0;
function kf(K,T){if(T<=K[0][0])return K[0][1];for(var q=1;q<K.length;q++)if(T<K[q][0]){var a=K[q-1],b=K[q];return a[1]+(b[1]-a[1])*ease((T-a[0])/(b[0]-a[0]))}return K[K.length-1][1]}
function pkt(x,y,j,cols,sp){var rows=Math.ceil(60/cols);return[x+((j%cols)-(cols-1)/2)*sp,y+(Math.floor(j/cols)-1.5)*sp]}
function gwT(){return(performance.now()-bStart)/1000-1.4}
function gwGate(k,ph){if(ph<0)return'idle';var A=[[2.4,4.6],[5.4,7.4],[11,13],[16,17.4]][k];if(k===1&&ph>=9.3&&ph<10.6)return'bad';if(k===0&&ph>=8.7&&ph<9.05)return'on';if(ph>=A[0]&&ph<A[1])return'on';return ph>=A[1]?'done':'idle'}
var TICK={
  gateway:function(){var T=gwT(),ph=T<0?-1:T%GWLP,on=function(id,c,v){var e=document.getElementById(id);if(e)e.classList.toggle(c,v);return e};
    if(T<0)gwLast=0;else{var sc=0;GWSC.forEach(function(s,k){if(ph>=s[0])sc=k});if(sc!==gwLast){gwLast=sc;caption(B[cur].k,sc?GWSC[sc][1]:B[cur].l)}}
    for(var k=0;k<4;k++){var s=gwGate(k,ph);on('gwh'+k,'on',s==='on');on('gwh'+k,'done',s==='done');on('gwh'+k,'bad',s==='bad')}
    var tk=on('gwt','on',ph>=.6&&ph<14.1);if(tk)tk.style.left=(kf(REQX,ph)-125)+'px';[2.8,5.8,11.6].forEach(function(s,k){on('gwts'+k,'on',ph>=s)});
    var rt=on('gwr','on',ph>=15.2&&ph<18.4);if(rt)rt.style.left=(kf(RESX,ph)-125)+'px';on('gwrs','on',ph>=16.4);
    var d=on('gwd','on',ph>=8&&ph<9.35);if(d)d.style.left=kf(ROGX,ph)+'px';
    on('gwx','on',ph>=9.4&&ph<13);on('gwxs','on',ph>=9.6);on('gwok','on',ph>=14.1&&ph<15.6);on('gwf','on',ph>=19&&ph<23.2)},
  hub:function(T){HBW.forEach(function(w,k){var c=document.getElementById('hbc'+k);if(c)c.classList.toggle('on',T>=w+.7)});var b=document.getElementById('hbb');if(b)b.classList.toggle('on',T>=3.5)}
};
var HUB=["Batting Coach","Pitch Reader","Form Analyst","Fitness Coach","Video Analyst","Practice Nets"];
var DIFF=[["Fuller length","Sweep if safe","m"],["Short length","Play back","m"],["Wider line","Reach is risky","m"],["Field up","Look behind square","m"],["Field back","Find another gap","m"],["Pre-decided sweep","","x"],["Blind slog","","x"],["","Decide after release","n"]];
var LEAK=["square leg","fine leg","midwicket","cover","deep square","bowling arm","line","length","release","pace","bounce","turn","sight screen","non-striker","scoreboard","boundary","crease","keeper","slip"],LEAKR=["deep square","line","length","turn","bounce"];
var LEAKP=LEAK.map(function(f,k){return sun(500,440,k*1.0,62)});

var AGP=[["Ca",1,1],["Bt",1,10],["Pr",2,1],["Fo",2,2],["Le",2,3],["Sp",2,4],["Ba",2,5],["Fi",2,8],["Bo",2,9],["Ne",2,10],["Vi",3,1],["Sh",3,2],["Sq",3,3],["Tu",3,4],["Sc",3,5],["St",3,6],["Pa",3,7],["Re",3,8],["Co",3,9]];
function cellXY(r,c){return[118+(c-1)*94,262+(r-1)*94]}

/* ---------- formations: (i,t) -> [x,y,r,color,alpha,shape] ---------- */
var F={
field:function(i,t){var p=P[i];return[90+p.a*960+Math.sin(t*.25+p.b*6.28)*14,170+p.b*560+Math.cos(t*.2+p.c*6.28)*14,1.3,'muted',.9,'c']},
title:function(i,t){var s=shp('title',i),p=P[i];return s?[s[0]+Math.sin(t*.9+p.a*9)*.6,s[1]+Math.cos(t*.8+p.b*9)*.6,1.5,p.c<.35?'accent':'ink',1,'c']:F.field(i,t)},
end:function(i,t){var s=shp('end',i),p=P[i];return s?[s[0],s[1],1.5,p.c<.35?'accent':'ink',1,'c']:F.field(i,t)},
nf:function(i,t){var s=shp('nf',i),p=P[i];return s?[s[0]+Math.sin(t+p.a*9)*.5,s[1],1.5,p.c<.4?'red':'ink',1,'c']:F.field(i,t)},
isl:function(i,t){var G=groups('isl',[1,1,1,1,1,1,1,1,1,1]),c=C7[G.g[i]],s=sun(c[0],c[1],G.j[i],3.7),p=P[i];return[s[0]+Math.sin(t*.7+p.a*6)*1.2,s[1]+Math.cos(t*.6+p.b*6)*1.2,1.7,'ink',.85,'c']},
graph:function(i,t){var G=groups('gr',[9,9,9,9].concat(new Array(54).fill(1.15))),n=G.g[i],c=GN[n],s=sun(c[0],c[1],G.j[i],n<4?3.2:2.6),p=P[i];return[s[0]+Math.sin(t+p.a*6)*.5,s[1]+Math.cos(t+p.b*6)*.5,n<4?2:1.5,n<4?'accent':'ink',n<4?1:.5,'c']},
dag:function(i,t){var Wt=[6,10,10,10,10,8,14],G=groups('dg',Wt),g=G.g[i],c=DN[g],s=sun(c[0],c[1],G.j[i],3);return[s[0],s[1],1.8,['ink','accent','accent','accent','green','muted','ink'][g],1,'c']},
hub:function(i,t){var G=groups('hb2',[14,14,14,14,14,14,58,58,58,58,58,58,20,308]),g=G.g[i],j=G.j[i],p=P[i],T=(performance.now()-bStart)/1000-1.4;
    if(g<6){var s=sun(HBA[g][0],HBA[g][1],j,2.6);return[s[0],s[1],2,'accent',1,'c']}
    if(g<12){var k=g-6,e=Math.min(1,Math.max(0,(T-HBW[k])/.75)),ee=ease(e),a=HBA[k],sl=HBS[k],tg=rectPt(sl[0],sl[1],212,92,j,G.c[g]),sx=a[0]+(p.a-.5)*14,sy=a[1]+(p.b-.5)*14,mx=(sx+tg[0])/2,my=(sy+tg[1])/2-60*(k<3?1:1);
      var x=(1-ee)*(1-ee)*sx+2*(1-ee)*ee*mx+ee*ee*tg[0],y=(1-ee)*(1-ee)*sy+2*(1-ee)*ee*my+ee*ee*tg[1];return[x,y,e>=1?1.9:2.3,'accent',e>0?1:0,'s']}
    if(g===12){var e2=Math.min(1,Math.max(0,(T-3.7)/.9)),src=HBS[j%2?3:1],dst=HBA[5],x2=src[0]+(dst[0]-src[0])*ease(e2),y2=src[1]+(dst[1]-src[1])*ease(e2)+Math.sin(e2*Math.PI)*-40;return[x2,y2,2.2,'ink',e2>0&&e2<1?1:0,'c']}
    return[340+p.a*450+Math.sin(t*.3+p.b*6)*10,238+p.b*410+Math.cos(t*.25+p.c*6)*10,1.1,'muted',.35,'c']},
gateway:function(i,t){var G=groups('gw5',[40,60,120,64,40,36,60,340]),g=G.g[i],j=G.j[i],p=P[i],T=gwT(),ph=T<0?-1:T%GWLP,fade=ph>=23?Math.max(0,1-(ph-23)/.8):1;
    if(g===0){var s=sun(150,455,j,2.6),pu=(ph>=1.2&&ph<2.2)||(ph>=8&&ph<8.4)?.5:0;return[s[0],s[1],2+pu,'accent',1,'c']}
    if(g===1){var s1=sun(985,455,j,2.6),fl=ph>=14&&ph<15.2,ex=fl?1+.3*Math.sin((ph-14)/1.2*Math.PI):1;return[985+(s1[0]-985)*ex,455+(s1[1]-455)*ex,fl?2.3:1.8,fl?'accent':'ink',fl?1:.8,'c']}
    if(g===2){var r2=rectPt(565,455,530,180,j,120);return[r2[0],r2[1],1.4,'muted',.85,'c']}
    if(g===3){var k=Math.floor(j/16),m=j%16,st=gwGate(k,ph),S={idle:[1.5,'muted',.55],on:[2.3,'accent',1],done:[1.6,'accent',.5],bad:[2.5,'red',1]}[st];return[GX[k]+(st==='bad'?Math.sin(t*40+m)*2.5:0),(k<3?368:458)+m*5.6,S[0],S[1],S[2],'c']}
    if(g===4){if(ph<0)return[150,455,1.8,'ink',0,'c'];var q=pkt(kf(REQX,ph),410,j,10,6.2);
      if(ph<1.4){var u=ease(Math.min(1,Math.max(0,(ph-.3)/1.1))),s4=sun(150,455,j,2.6);return[s4[0]+(q[0]-s4[0])*u,s4[1]+(q[1]-s4[1])*u,1.9,'ink',u,'c']}
      if(ph>=14){var u2=Math.min(1,(ph-14)/.4);return[q[0]+(985-q[0])*u2,q[1]+(455-q[1])*u2,1.9,'accent',1-u2,'s']}
      return[q[0],q[1],ph>=11.6?2.2:2.1,ph>=2.8?'accent':'ink',1,ph>=11.6?'s':'c']}
    if(g===5){if(ph<8||ph>=10.8)return[150,455,1.8,'amber',0,'s'];var q5=pkt(kf(ROGX,ph),410,j,9,6.2);
      if(ph<8.3){var u5=(ph-8)/.3;return[150+(q5[0]-150)*u5,455+(q5[1]-455)*u5,1.9,'amber',u5,'s']}
      if(ph<9.3)return[q5[0],q5[1],2,'amber',1,'s'];var sh=ph-9.3,an=p.a*6.283,dd=sh*150*(.4+p.b);return[q5[0]-sh*40+Math.cos(an)*dd,q5[1]+Math.sin(an)*dd*.8,2,'red',Math.max(0,1-sh/1.3),'c']}
    if(g===6){if(ph<15)return[985,455,1.8,'ink',0,'s'];var q6=pkt(kf(RESX,ph),500,j,12,6.2),sec=j%12<3,msk=sec&&ph>=16.4+p.a*.4,c6=sec?(msk?'muted':'amber'):'ink',h6=msk?'r':'s';
      if(ph<15.3){var u6=(ph-15)/.3;return[985+(q6[0]-985)*u6,455+(q6[1]-455)*u6,1.9,c6,u6,h6]}
      if(ph<18.4)return[q6[0],q6[1],msk?1.5:2.1,c6,1,h6];var u7=ease(Math.min(1,(ph-18.4)/.7)),ic=pkt(66,642,j,12,3.8);return[q6[0]+(ic[0]-q6[0])*u7,q6[1]+(ic[1]-q6[1])*u7,msk?1.3:1.6,msk?'muted':u7>.5?'green':'ink',fade,h6]}
    var ln=p.b<.5,u8=((p.a+t*(ln?.04:-.04))%1+1)%1;return[305+u8*520,(ln?410:500)+(p.c-.5)*60,1.1,'muted',TH.light?.04:.1,'c']},
diff:function(i,t){var bars=[];DIFF.forEach(function(d,r){if(d[0])bars.push([r,0,d[0].length,d[2]]);if(d[1])bars.push([r,1,d[1].length,d[2]])});
    var G=groups('df',bars.map(function(b){return b[2]+4})),b=bars[G.g[i]],cols=Math.round((b[2]+4)*1.6),pt=grid(b[1]?640:150,232+b[0]*60,G.j[i]%(cols*2),cols,8.6);
    var col=b[3]==='m'?'amber':b[3]==='x'?'red':'green';return[pt[0],pt[1],1.9,col,1,'s']},
leak:function(i,t){var G=groups('lk',LEAK.map(function(){return 1})),g=G.g[i],bad=LEAKR.indexOf(LEAK[g])>=0,c=LEAKP[g],s=sun(c[0],c[1],G.j[i],2.6),dx=bad?(Math.sin(t*1.3+g)*.5+.5)*70:0;
    return[s[0]+dx,s[1],bad?2.1:1.6,bad?'red':'ink',bad?1:.55,'s']},
run:function(i,t){var p=P[i],u=(p.a+t*.07)%1,x=130+u*880,yb=445+(p.b-.5)*70,off=p.c<.558,ty=off?575:315,k=Math.min(1,Math.max(0,(x-480)/180)),e=ease(k),y=yb+(ty+(p.b-.5)*60-yb)*e;
    var col=x<480?'ink':off?(p.d<.5?'red':'amber'):'green';return[x,y,1.8,col,x<480?.7:1,'c']},
lab:function(i,t){var G=groups('lb',[62,10,10,18]),g=G.g[i],p=P[i];
    if(g===0){var q=grid(120,232,G.j[i],40,11),lit=G.j[i]%120===7&&G.j[i]<480;return[q[0],q[1],lit?2.6:1.5,lit?'accent':'muted',lit?1:.9,lit?'s':'c']}
    if(g===1){var s=sun(730,580,G.j[i],3.2);return[s[0],s[1],1.9,'green',1,'c']}
    if(g===2){var s2=sun(960,580,G.j[i],3.2);return[s2[0],s2[1],1.9,'accent',1,'c']}
    var u=(p.a+t*.3)%1,e=ease(u<.5?u*2:(1-u)*2),x=960+(760-960)*e,y=560+Math.sin(u*Math.PI)*-120+(p.b-.5)*20;return[x,y,2,u>.5?'red':'accent',1,'s']},
prov:function(i,t){var keys=[];['S','F','C','X'].forEach(function(k){PV[k].forEach(function(_,q){keys.push(k+q)})});var G=groups('pv',keys.map(function(k){return k[0]==='S'?6:4})),k=keys[G.g[i]],c=pvp(k),s=sun(c[0],c[1],G.j[i],2.6),p=P[i];
    if(k==='S4'){var fall=Math.min(1,Math.max(0,((performance.now()-bStart)/1000-1.6)*.6));return[s[0]+p.a*40*fall,s[1]+fall*30,1.8,'red',1-fall*.85,'c']}
    return[s[0],s[1],1.9,k[0]==='S'?'green':k[0]==='F'?'accent':k[0]==='C'?'ink':'muted',1,k[0]==='F'?'s':'c']},
mem:function(i,t){var G=groups('mm',[30,70]),g=G.g[i],p=P[i];
    if(g===0){var q=grid(150,700,G.j[i],90,9.5);return[q[0],q[1]-Math.floor(G.j[i]/90)*19,2.2,G.j[i]%7===0?'green':'accent',1,'s']}
    var u=(p.a+t*.14)%1,y=225+u*230,x=130+p.b*880;return[x,y,1.6,'ink',Math.max(0,1-u*1.1),'c']},
amb:function(i,t){var G=groups('am',[1,1,1,1,1,1]),C=[[300,330],[565,300],[830,330],[300,580],[565,610],[830,580]],c=C[G.g[i]],s=sun(c[0],c[1],G.j[i],4.2);return[s[0],s[1],1.8,G.g[i]===1?'accent':'ink',.9,'c']},
inject:function(i,t){var G=groups('in',[86,14]),g=G.g[i],p=P[i];if(g===0){var s=sun(420,445,G.j[i],4.6);return[s[0],s[1],1.8,'ink',.85,'c']}var q=sun(860,445,G.j[i],5.6);return[q[0]+Math.sin(t*3+p.a*9)*2,q[1]+Math.cos(t*3+p.b*9)*2,3.2,'red',1,'t']},
slow:function(i,t){var lit=["Ca","Sp","Pr","Fi","Ne"],ws=AGP.map(function(a){return a[0]==="Fo"?10:lit.indexOf(a[0])>=0?10:1.4}),G=groups('sl',ws),a=AGP[G.g[i]],c=cellXY(a[1],a[2]),off=a[0]==="Fo",on=lit.indexOf(a[0])>=0,s=sun(c[0],c[1],G.j[i],2.5);
    return[s[0],s[1],on||off?1.9:1.4,off?'red':on?'accent':'muted',off?.45:1,'c']},
rails:function(i,t){var G=groups('rl',[1,1,1]),g=G.g[i],p=P[i],x=130+((p.a+t*.06)%1)*880;return[x,320+g*125,1.9,'ink',.9,'c']},
depth:function(i,t){var G=groups('dp',[38,15,17,30]),g=G.g[i],j=G.j[i],p=P[i],O=[140,445],RR=[200,390,580],COL=['green','accent','amber'];
    if(g===0){var ring=j%3,rr=RR[ring],am=Math.min(.95,Math.asin(Math.min(1,290/(rr*.85)))),n=G.c[0]/3,a=-am+(Math.floor(j/3)/n)*2*am;return[O[0]+Math.cos(a)*rr,O[1]+Math.sin(a)*rr*.85,1.3,'muted',.95,'c']}
    var q=g-1,ang=[-.55,0,.5][q],stop=RR[q],hd=j<(q===2?24:12);
    if(hd){var aa=ang+(q===2?((j%3)-1)*.13:0),s=sun(O[0]+Math.cos(aa)*stop,O[1]+Math.sin(aa)*stop*.85,Math.floor(j/(q===2?3:1)),2.8);return[s[0],s[1],2.3,COL[q],1,'s']}
    var u=(p.a+t*(q===2?.18:.45))%1,r=ease(u)*stop;return[O[0]+Math.cos(ang)*r+(p.b-.5)*7,O[1]+Math.sin(ang)*r*.85+(p.c-.5)*7,1.7,COL[q],1-u*.4,'c']},
ascent:function(i,t){var k=PI_[i]/N,x=120+k*1360,y=720-Math.pow(k,1.6)*520+Math.sin(k*9)*10;return[x,y,1.8,'accent',.95,'c']}
};

/* ---------- labels ---------- */
function L(x,y,h,c){return '<div class="lb '+(c||'')+'" style="left:'+x+'px;top:'+y+'px">'+h+'</div>'}
var LAB={
isl:function(){return C7.map(function(d){return L(d[0],d[1]-74,'<div class="mono up" style="font-size:11px">'+d[2]+'</div>')+L(d[0],d[1]+74,'<div class="num s">'+d[3]+'</div><div class="txt">'+d[4]+'</div>')}).join('')},
graph:function(){return L(400,312,'<div class="tag"><div class="mono up acc">Orchard XI</div><div class="txt">Tomorrow’s fictional cup final</div></div>')+L(700,272,'<div class="tag"><div class="mono up acc">The bowler</div><div class="txt">Opponent · slow left-arm spin</div></div>')+L(600,628,'<div class="tag"><div class="mono up acc">Recent footage</div><div class="txt">18 deliveries · last three overs</div></div>')+L(880,585,'<div class="tag"><div class="mono up acc">Today’s nets</div><div class="txt">Six balls to test the choice</div></div>')+L(1030,715,'<span class="mono">A small scouting sample. A practical rehearsal.</span>','r')},
dag:function(){var T=[['The question','Sweep against slow left-arm?'],['Length','Fuller or shorter?'],['Field','Where is the gap?'],['Batter','Can we reach it in balance?'],['Six-ball drill','Mix lengths; avoid pre-deciding'],['One cue','Watch · read · check · commit'],['Match plan','Keep two shots available']];return DN.map(function(d,k){return L(d[0],d[1]-44,'<div class="tag"><div class="mono up '+(k&&k<4?'acc':k===4?'grn':'')+'">'+T[k][0]+'</div><div class="txt">'+T[k][1]+'</div></div>')}).join('')+L(565,715,'<span class="mono">Prepare today. Confirm the field tomorrow.</span>')},
hub:function(){var s='<div class="board" style="left:330px;top:228px;width:470px;height:432px"></div>'+L(345,244,"<span class=\"mono up acc\">observed for tomorrow’s final</span>",'l');
    HBF.forEach(function(f,k){var sl=HBS[k];s+='<div class="fcard" id="hbc'+k+'" style="left:'+(sl[0]-106)+'px;top:'+(sl[1]-46)+'px"><b>'+f[0]+' · '+f[1]+'</b><span>'+f[2]+'</span><i>by '+HBN[k]+'</i></div>'});
    HBN.forEach(function(n,k){var a=HBA[k];s+=L(a[0],a[1]-32,'<span class="mono up" style="font-size:10.5px">'+n+'</span>')+L(a[0],a[1]+30,'<span class="mono" style="font-size:10.5px">'+(k===5?"tests F2 · F4":"observed "+HBF[k][1])+'</span>')});
    s+="<div class=\"code hbb\" id=\"hbb\" style=\"left:330px;top:676px;width:640px;font-size:11.5px;line-height:1.6\"><b>six-ball rehearsal</b> · vary full and short lengths · use <b>video + batter cue</b> · 6 balls · watch the balance<br>short cues, clear calls · everyone watches a different detail</div>";
    return s},
gateway:function(){var H=[["set the stance","weight over the front knee"],["read the wrist","watch the seam"],["find the gap","square leg is inside"],["finish balanced","eyes over the ball"]],s='';
    GX.forEach(function(x,k){s+='<div class="gwh" id="gwh'+k+'" style="left:'+(x-70)+'px"><em>'+(k+1)+'</em><b>'+H[k][0]+'</b><span>'+H[k][1]+'</span></div>'});
    s+='<div class="gwdv"></div>'+L(690,455,"<span class=\"mono up tag\" style=\"font-size:10px;padding:2px 8px\">the sweep sequence</span>")+L(310,388,"<span class=\"mono\" style=\"font-size:10.5px\">set →</span>",'l')+L(310,524,"<span class=\"mono\" style=\"font-size:10.5px\">← reset</span>",'l');
    s+=L(150,505,"<div class=\"mono up\" style=\"font-size:10.5px\">Batting Coach</div><div class=\"txt\" style=\"font-size:12px\">pre-match practice</div>")+L(985,505,"<div class=\"mono up\" style=\"font-size:10.5px\">Form Analyst</div><div class=\"txt\" style=\"font-size:12px\">net session · demo</div>");
    s+="<div class=\"tk\" id=\"gwt\" style=\"top:208px\"><small>net ball · fuller length</small><b>READ THE LENGTH</b><i>asks: is it full and reachable?</i><span class=\"sp\" id=\"gwts0\">for · Orchard Cricket Club</span><span class=\"sp\" id=\"gwts1\">gap · checked</span><span class=\"sp\" id=\"gwts2\">rehearsal · ball 04</span></div>";
    s+="<div class=\"gwpop\" id=\"gwd\" style=\"top:386px\"><span class=\"mono amb\" style=\"font-size:10.5px\">SHORT BALL → PLAY BACK</span></div>";
    s+="<div class=\"tk bad\" id=\"gwx\" style=\"left:380px;top:566px\"><small>another option · same delivery</small><b>SHORT BALL → PLAY BACK</b><i>risk: deep fielder in position</i><span class=\"sp r\" id=\"gwxs\">left alone · no wicket lost</span></div>";
    s+="<div class=\"gwpop\" id=\"gwok\" style=\"left:985px;top:402px\"><span class=\"mono grn\" style=\"font-size:11px\">CONTROLLED CONTACT</span></div>";
    s+="<div class=\"tk\" id=\"gwr\" style=\"top:556px\"><small>outcome · clean contact</small><b>one rehearsal · one observation</b><span class=\"sp g\" id=\"gwrs\">eyes ●●●●● level</span></div>";
    s+="<div class=\"gwf\" id=\"gwf\"><b>Note · fuller ball, controlled sweep</b><span>Shorter ball? Keep the other shot available.</span><i>Orchard XI · fictional six-ball rehearsal</i></div>";
    return s},
diff:function(){var s='<svg class="ov" width="1600" height="900">';DIFF.forEach(function(d,r){if(d[0]&&d[1])s+='<path class="am" d="M'+(150+(d[0].length+4)*1.6*8.6+10)+' '+(236+r*60)+' L630 '+(236+r*60)+'"/>'});s+='</svg>';
    return s+L(150,200,"<span class=\"mono up\">what arrives</span>",'l')+L(640,200,"<span class=\"mono up\">our response</span>",'l')+DIFF.map(function(d,r){return (d[0]?L(150,222+r*60,'<span class="mono '+(d[2]==='x'?'red':'amb')+'">'+d[0]+'</span>','l'):'')+(d[1]?L(640,222+r*60,'<span class="mono '+(d[2]==='n'?'grn':'amb')+'">'+d[1]+'</span>','l'):'')}).join('')+
      L(1030,715,"<span class=\"mono\">Same bowler. Different lengths. Choose each ball afresh.</span>",'r')},
leak:function(){return LEAK.map(function(f,k){var bad=LEAKR.indexOf(f)>=0,c=LEAKP[k];return L(c[0],c[1]-27,'<span class="mono '+(bad?'red':'')+'" style="font-size:'+(bad?12.5:11)+'px">'+f+'</span>')}).join('')+L(1030,300,"<div class=\"mono up red\">→ field sketch to confirm</div><div class=\"txt\">a likely gap can disappear after one move</div>",'r')+L(1030,715,"<span class=\"mono\">Evening Cup Final · illustrative scouting notes</span>",'r')},
run:function(){return L(130,330,"<div class=\"mono up\">last three overs reviewed</div><div class=\"num s\">18</div><div class=\"txt\">recent deliveries</div>",'l')+L(1030,262,"<div class=\"num s grn\">44%</div><div class=\"txt\">8 fuller balls</div>",'r')+L(1030,640,"<div class=\"num s amb\">10 / 18 · 56%</div><div class=\"txt\">short balls in this small sample</div>",'r')+L(560,715,"<span class=\"mono red\">18 deliveries cannot tell us what the next ball will be.</span>")},
lab:function(){return L(120,205,"<span class=\"mono up\">Six-ball net session · before tomorrow’s final</span>",'l')+L(120,395,"<span class=\"mono red\">Goal: choose from length, then finish balanced</span>",'l')+L(730,640,"<span class=\"mono up grn\">practice bowler A</span>")+L(960,640,"<span class=\"mono up acc\">practice bowler B</span>")+L(845,690,"<span class=\"mono\">Three fuller balls + three short balls · mixed order</span>")},
prov:function(){var s=L(180,215,"<span class=\"mono up grn\">shot choice</span>")+L(420,205,"<span class=\"mono up acc\">observation</span>")+L(660,245,"<span class=\"mono up\">delivery</span>")+L(900,245,"<span class=\"mono up\">match clip</span>");
    ["Matchday Board · cup final","Batting Coach","Form Analyst","Practice Nets"].forEach(function(n,k){s+=L(925,PV.X[k][1],'<span class="mono">'+n+'</span>','l')});
    return s+'<div class="scan" style="left:150px;top:236px;height:460px"></div>'+L(220,740,"<span class=\"mono red\">no clear sight of the ball → leave it</span>",'l')},
mem:function(){return '<div class="gate red" style="left:130px;top:470px;width:880px;height:2px"></div>'+L(130,215,"<span class=\"mono up\">the cue we take to the match</span>",'l')+L(1030,500,"<span class=\"mono red\">leave behind · certainty about the next ball</span>",'r')+L(130,610,"<span class=\"mono up grn\">watch release · read length · check gap · commit</span>",'l')+L(1030,610,"<span class=\"mono\">confirm the field at the toss; review after the first over</span>",'r')},
amb:function(){return L(565,445,"<span class=\"mono\">6 bowling options · 3 field settings</span>")},
inject:function(){return '<div class="dash" style="left:770px;top:355px;width:180px;height:180px"></div>'+L(860,335,"<span class=\"mono up red\">distraction · ignored</span>")+L(420,630,"<span class=\"mono\">the next ball</span>")},
slow:function(){return AGP.map(function(a){var c=cellXY(a[1],a[2]),cl=a[0]==="Fo"?'off':["Ca","Sp","Pr","Fi","Ne"].indexOf(a[0])>=0?'on':'';return '<div class="cell '+cl+'" style="left:'+c[0]+'px;top:'+c[1]+'px"><span>'+a[0]+'</span></div>'}).join('')+L(212,410,"<span class=\"mono red\">Far fielder · unconfirmed · check from the crease</span>",'l')},
rails:function(){return L(130,290,"<span class=\"mono up\">practised routine · steady under pressure</span>",'l')},
depth:function(){var O=[140,445];function at(a,r){return[O[0]+Math.cos(a)*r,O[1]+Math.sin(a)*r*.85]}
    var r1=at(-.55,200),r2=at(0,390),r3=at(.5,580);
    return L(O[0],O[1],"<span class=\"mono up\" style=\"background:var(--bg);padding:4px 8px;border-radius:8px\">match question</span>")+
      L(r1[0]+26,r1[1]-6,"<div class=\"tag\"><div class=\"mono\">“who is the slow left-armer?”</div><div class=\"txt grn\">team sheet · a quick check</div><div class=\"txt ink\">→ opponent’s slow left-arm bowler</div></div>",'l')+
      L(r2[0]+30,r2[1],"<div class=\"tag\"><div class=\"mono\">“is square leg inside the circle?”</div><div class=\"txt acc\">field observer · confirm at the toss</div><div class=\"txt ink\">→ if yes, check the gap behind square</div></div>",'l')+
      L(r3[0]+34,r3[1]-34,"<div class=\"tag\"><div class=\"mono\">“use the sweep in tomorrow’s final?”</div><div class=\"txt amb\">coach + analyst + partner · six net balls</div><div class=\"txt ink\">→ the chase</div></div>",'l')+
      L(242,200,"<span class=\"mono up grn\">Matchday Board</span>")+L(390,152,"<span class=\"mono up acc\">one observer</span>")+L(620,210,"<span class=\"mono up amb\">many observers · nets · notes</span>")+
      L(1030,715,"<span class=\"mono\">Match the preparation to the decision.</span>",'r')},
ascent:function(){var D=[[.12,"A · watch","notice the length","review the 18-ball sample"],[.42,"B · rehearse","mix the lengths","six balls · two practice bowlers"],[.7,"C · agree","share one cue","watch, read, check, commit"],[.95,"D · adapt","trust the batter","confirm the field; choose each ball"]];
    return D.map(function(d){var x=120+d[0]*1360,y=720-Math.pow(d[0],1.6)*520+Math.sin(d[0]*9)*10;return L(x-(d[0]>.9?30:0),y+(d[0]>.9?-96:-84),'<div class="tag"><div class="mono up acc">'+d[1]+'</div><div class="num s">'+d[2]+'</div><div class="txt">'+d[3]+'</div></div>',d[0]>.9?'r':'')}).join('')}
};

/* ---------- beats (17) ---------- */
var STEPS=["question","scope","options","evidence","rehearse","compare","field","sample","nets","review"];
var VERB=["watching the recent spell","scoping the decision","comparing two shots","collecting the observations","following one net ball","sorting by length","checking the likely field","counting recent deliveries","planning a six-ball rehearsal","checking each cue"];
var WI=[{"f":"amb","k":"III · what if - the field changes","w":["@chase what if square leg goes back?","Recheck the gap. A useful sweep in one field may be a poor choice in the next."]},{"f":"inject","k":"III · what if - someone shouts “sweep”","w":["@chase everyone is calling for the sweep","The call cannot choose the length. Watch the release and let the ball decide."]},{"f":"slow","k":"III · what if - the far fielder is unclear","w":["@chase can we trust the sketch?","Treat it as unconfirmed. Check the field from the crease before choosing the gap."]},{"f":"rails","k":"III · what if - video is unavailable","w":["@chase the video will not load","Use the scorebook, the field and the six-ball rehearsal. Keep uncertainty in the plan."]}];
var B=[
{act:0,f:'title',chat:'hide',title:1,k:"",l:""},
{act:0,f:'isl',chat:'msg',lab:'isl',k:"I · 01 - the question before the final",l:"The final is tomorrow. <i>Do we add the sweep to our plan against slow left-arm spin?</i>"},
{act:1,f:'graph',chat:'run',st:0,clk:.3,via:[1112,250],edges:'gr',cam:'scale(1.06)',lab:'graph',k:"II · 01 - start with what we know",l:"Eighteen recent deliveries, one likely field, and a dry practice pitch. <i>Enough to ask a better question.</i>"},
{act:1,f:'depth',chat:'run',st:1,clk:.5,lab:'depth',k:"II · 02 - give the question enough time",l:"A name needs a glance. A field position needs a look. <i>A shot we have not practised needs a net session.</i>"},
{act:1,f:'dag',chat:'run',st:2,clk:1.4,edges:'dag',lab:'dag',k:"II · 03 - keep two options open",l:"Fuller and reachable: consider the sweep. <i>Shorter: stay back and find another shot.</i>"},
{act:1,f:'hub',chat:'run',st:3,clk:2.0,lab:'hub',k:"II · 04 - collect the evidence",l:"The coach, analyst, partner and field observer each bring <i>one useful piece of the plan.</i>"},
{act:1,f:'gateway',chat:'run',st:4,clk:8.7,clkd:3200,cam:'scale(1.1)',lab:'gateway',k:"II · 05 - rehearse one delivery",l:"Watch the release, read the length, find the gap. <i>Follow one controlled sweep through the nets.</i>"},
{act:1,f:'diff',chat:'run',st:5,clk:9.4,lab:'diff',k:"II · 06 - let length decide",l:"The same bowler can ask two different questions. <i>One pre-decided shot cannot answer both.</i>"},
{act:1,f:'leak',chat:'run',st:6,clk:10.2,cam:'scale(1.04)',lab:'leak',k:"II · 07 - the field changes the answer",l:"A gap behind square may invite the sweep. <i>A boundary fielder may take it away.</i>"},
{act:1,f:'run',chat:'run',st:7,clk:12.9,lab:'run',k:"II · 08 - count the sample honestly",l:"Ten short balls. Eight fuller balls. <i>Recent footage suggests variety, not certainty.</i>"},
{act:1,f:'lab',chat:'run',st:8,clk:96.0,clkd:2600,lab:'lab',k:"II · 09 - try six mixed balls",l:"Two practice bowlers vary the length. <i>The batter chooses after release, not before.</i>"},
{act:1,f:'prov',chat:'run',st:9,clk:101.3,edges:'pv',lab:'prov',k:"II · 10 - trace each cue",l:"A shot choice should point back to <i>a length, a field position and something we actually saw.</i>"},
{act:1,f:'nf',chat:'reply',via:[1112,330],k:"II · 11 - a conditional answer",l:"Keep the sweep available. <i>Use it only when the ball and the gap agree.</i>"},
{act:1,f:'mem',chat:'approved',lab:'mem',k:"II · 12 - one cue to carry",l:"Write the cue in the notebook. <i>Confirm the field at the toss and review after the first over.</i>"},
{act:2,f:'amb',chat:'w',cyc:WI,k:"III · adapt when it changes",l:"A useful plan makes room <i>for what tomorrow’s match reveals.</i>"},
{act:2,f:'ascent',chat:'hide',lab:'ascent',k:"III · from practice to trust",l:"Rehearse the choice, share the cue, then trust the batter’s eye. <i>The next ball still gets its own decision.</i>"},
{act:2,f:'end',chat:'hide',k:"",l:""}
];

/* ---------- chat ---------- */
var mU=$('#mU'),mS=$('#mS'),mR=$('#mR'),mW1=$('#mW1'),mW2=$('#mW2'),chat=$('#chat'),typed=false,typeT;
var USER="<span class=\"men\">@chase</span> "+MSG;
var REPLY="<b>Keep the sweep as an option.</b><ol><li>Use it for a reachable, fuller ball when the field offers a safe gap.</li><li>For a short ball, stay back and choose another shot.</li><li>Our small sample has <em>10 short balls out of 18</em>. It is a clue, not a prediction.</li><li>Rehearse six mixed-length balls with two practice bowlers before agreeing the cue.</li></ol><div class=\"pl\">Cue: watch the release → read the length → check the gap → commit.</div><div class=\"btns\"><span class=\"btn pri\" id=\"apb\">Agree the rehearsal</span><span class=\"btn\">18 deliveries reviewed</span></div><span class=\"meta\" id=\"rmeta\">Fictional scouting example · field to be confirmed at the toss</span>";
function show(el,on){var was=!el.classList.contains('hide');el.classList.toggle('hide',!on);if(on&&!was){el.classList.remove('enter');void el.offsetWidth;el.classList.add('enter')}}
function typeUser(){clearTimeout(typeT);var plain="@chase "+MSG,k=0,el=$('#mUt');(function f(){k+=2;el.innerHTML=plain.slice(0,k).replace("@chase","<span class=\"men\">@chase</span>")+(k<plain.length?'<span class="caret"></span>':'');if(k<plain.length)typeT=setTimeout(f,24);else typed=true})()}
function renderChat(b,fwd,w){var m=b.chat;chat.classList.toggle('hide',m==='hide');
  var userOn=['msg','run','reply','approved'].indexOf(m)>=0;show(mU,userOn);
  if(userOn){if(!typed&&fwd&&m==='msg')typeUser();else{clearTimeout(typeT);$('#mUt').innerHTML=USER;typed=true}}
  show(mS,m==='run');
  if(m==='run'){$('#mSs').textContent=STEPS[b.st];$('#mSv').textContent=VERB[b.st]+'…';$('#trace').innerHTML=STEPS.map(function(s,i){return '<span class="'+(i<b.st?'done':i===b.st?'now':'')+'">'+(i<b.st?'✓ ':'')+s+'</span>'}).join('')}
  var rep=m==='reply'||m==='approved';show(mR,rep);
  if(rep){$('#mRt').innerHTML=REPLY;if(m==='approved'){var ap=$('#apb');ap.className='btn ok';ap.textContent="Agreed · rehearse six balls";$('#rmeta').textContent="rehearsal agreed · field to confirm · both batters share the cue"}}
  if(m==='reply'){chat.classList.remove('pulse');void chat.offsetWidth;chat.classList.add('pulse')}
  var wi=m==='w';show(mW1,wi);show(mW2,wi);
  if(wi&&w){$('#mW1t').innerHTML=w[0].replace("@chase","<span class=\"men\">@chase</span>");$('#mW2t').textContent=w[1];[mW1,mW2].forEach(function(e,i){e.classList.remove('enter');void e.offsetWidth;e.style.animationDelay=(i*.45)+'s';e.classList.add('enter')})}
}

/* clock */
var clk={v:0,from:0,to:0,t0:0,d:900};
function fmt(s){var m=Math.floor(s/60),r=s-m*60;return(m<10?'0':'')+m+':'+(r<10?'0':'')+r.toFixed(1)}
function setClock(v,d){clk.from=clk.v;clk.to=v;clk.t0=performance.now();clk.d=d||900}

/* caption with word reveal */
function caption(k,l){$('#capk').textContent=k;var out='',n=0,parts=l.split(/(<i>.*?<\/i>)/);parts.forEach(function(p){if(!p)return;var it=/^<i>/.test(p),txt=p.replace(/<\/?i>/g,'');txt.split(/(\s+)/).forEach(function(w){if(!w)return;if(/^\s+$/.test(w)){out+=' ';return}out+='<span class="w'+(it?' it':'')+'" style="--i:'+(n++)+'">'+w+'</span>'})});$('#capl').innerHTML=out}

/* labels */
var layers=$('#layers');
function setLabels(key){[].forEach.call(layers.children,function(c){c.classList.add('out');setTimeout(function(){c.remove()},800)});if(!key||!LAB[key])return;var d=document.createElement('div');d.className='layer pre';d.innerHTML=LAB[key]();layers.appendChild(d);setTimeout(function(){d.classList.remove('pre')},500)}

/* ---------- engine ---------- */
var cur=-1,t0=performance.now(),bStart=performance.now(),form='title',via=null,fo=[565,445],cycT=null,sub=0;
var edge={cur:null,tgt:null,a:0};
function capture(){P.forEach(function(p){p.sx=p.x;p.sy=p.y;p.sr=p.r;p.sa=p.al;p.sc=p.col.slice();var o=via||fo,dd=Math.hypot(p.x-o[0],p.y-o[1]);p.dl=(via?p.a*220:dd/1700*700)+p.d*260});bStart=performance.now()}
function morph(f){form=f;capture()}
function go(n){n=Math.max(0,Math.min(B.length-1,n));if(n===cur)return;var fwd=n>cur;cur=n;var b=B[n];clearInterval(cycT);
  via=b.via||null;edge.tgt=b.edges||null;morph(b.f);
  $('#world').style.transform=b.cam||'none';
  caption(b.k,b.l);$('#title').classList.toggle('hide',!b.title);
  [].forEach.call(document.querySelectorAll('#acts span'),function(s,i){s.classList.toggle('on',i===b.act&&!b.title)});
  setLabels(b.cyc?b.cyc[0].f:b.lab);renderChat(b,fwd,b.cyc?b.cyc[0].w:null);
  if(b.clk!=null)setClock(b.clk,b.clkd);else if(b.chat==='msg'||b.title){clk.v=clk.to=clk.from=0}
  if(b.cyc){sub=0;cycT=setInterval(function(){sub=(sub+1)%b.cyc.length;var c=b.cyc[sub];via=null;morph(c.f);setLabels(c.f);$('#capk').textContent=c.k;renderChat(b,true,c.w)},4800)}
  $('#count').textContent=String(n+1).padStart(2,'0')+' / '+B.length;$('#prog').style.width=((n+1)/B.length*100)+'%';
  try{history.replaceState(null,'','#'+(n+1))}catch(e){}
}
var DUR=1500;
function drawShape(s,x,y,r){if(s==='s'){cx.fillRect(x-r,y-r,r*2,r*2)}else if(s==='t'){cx.beginPath();cx.moveTo(x,y-r*1.2);cx.lineTo(x+r*1.1,y+r*.8);cx.lineTo(x-r*1.1,y+r*.8);cx.closePath();cx.fill()}else{cx.beginPath();cx.arc(x,y,r,0,6.283);cx.fill()}}
var lastF=performance.now(),ghost={key:null,a:0};
function frame(now){var t=(now-t0)/1000,el=now-bStart,moving=el<DUR+1000,bg=TH.bg||[7,8,11],dt=Math.min(1000,now-lastF);lastF=now;
  if(moving){var fa=1-Math.pow(1-(TH.light?0.5:0.3),dt/16.7);cx.fillStyle='rgba('+bg[0]+','+bg[1]+','+bg[2]+','+Math.min(1,fa).toFixed(3)+')';cx.fillRect(0,0,W,H)}else cx.clearRect(0,0,W,H);
  if(edge.cur!==edge.tgt){edge.a-=.05;if(edge.a<=0){edge.a=0;edge.cur=edge.tgt}}else if(edge.cur){edge.a+=(1-edge.a)*.04}
  if(edge.cur&&edge.a>.01){var c=TH.ink;cx.strokeStyle='rgba('+c[0]+','+c[1]+','+c[2]+','+(edge.a*(edge.cur==='gr'?(TH.light?.22:.13):(TH.light?.42:.3)))+')';cx.lineWidth=1;cx.beginPath();EDGES[edge.cur].forEach(function(e){cx.moveTo(e[0][0],e[0][1]);if(edge.cur==='gr')cx.lineTo(e[1][0],e[1][1]);else cx.bezierCurveTo((e[0][0]+e[1][0])/2,e[0][1],(e[0][0]+e[1][0])/2,e[1][1],e[1][0],e[1][1])});cx.stroke()}
  var gk=TXT[form]?form:null;if(gk)ghost.key=gk;var gt=(gk&&el>1300)?1:0;ghost.a+=(gt-ghost.a)*Math.min(1,dt/(gt?700:220));
  if(ghost.key&&ghost.a>.01){var gc=TH.ink;cx.save();cx.globalAlpha=ghost.a*(TH.light?.92:.9);cx.fillStyle='rgb('+gc[0]+','+gc[1]+','+gc[2]+')';paintText(cx,ghost.key);cx.restore()}
  var f=F[form];
  for(var i=0;i<N;i++){var p=P[i],tg=f(i,t),k=Math.min(1,Math.max(0,(el-p.dl)/DUR)),e=ease(k),col=TH[tg[3]]||TH.ink,ie=1-e;
    var mx=(p.sx+tg[0])/2,my=(p.sy+tg[1])/2,dx=tg[0]-p.sx,dy=tg[1]-p.sy,sw=(p.c-.5)*.7,cxp,cyp;
    if(via){cxp=via[0]+(p.a-.5)*60;cyp=via[1]+(p.b-.5)*60}else{cxp=mx-dy*sw;cyp=my+dx*sw}
    p.x=ie*ie*p.sx+2*ie*e*cxp+e*e*tg[0];p.y=ie*ie*p.sy+2*ie*e*cyp+e*e*tg[1];
    p.r=p.sr+(tg[2]-p.sr)*e;p.al=p.sa+(tg[4]-p.sa)*e;for(var q=0;q<3;q++)p.col[q]=p.sc[q]+(col[q]-p.sc[q])*e;
    var a=Math.max(0,Math.min(1,TH.light?p.al*1.3+.12:p.al)),rgb='rgba('+(p.col[0]|0)+','+(p.col[1]|0)+','+(p.col[2]|0)+','+a.toFixed(3)+')',sh=e>.5?tg[5]:'c';
    if(sh==='r'){cx.strokeStyle=rgb;cx.lineWidth=1.2;cx.beginPath();cx.arc(p.x,p.y,p.r+1.3,0,6.283);cx.stroke()}else{cx.fillStyle=rgb;drawShape(sh,p.x,p.y,TH.light?p.r+.25:p.r)}}
  if(TICK[form])TICK[form]((now-bStart)/1000-1.4);
  if(clk.from!==clk.to){var kk=Math.min(1,(now-clk.t0)/clk.d);clk.v=clk.from+(clk.to-clk.from)*ease(kk);if(kk>=1)clk.from=clk.to}
  $('#clock').textContent=fmt(clk.v);requestAnimationFrame(frame)}

var st=$('#stage');function fit(){var k=Math.min(innerWidth/W,innerHeight/H);st.style.transform='translate(-50%,-50%) scale('+k+')'}
addEventListener('resize',fit);fit();
addEventListener('keydown',function(e){if(['ArrowRight','PageDown',' ','Enter'].indexOf(e.key)>=0){e.preventDefault();go(cur+1)}else if(['ArrowLeft','PageUp'].indexOf(e.key)>=0){e.preventDefault();go(cur-1)}else if(e.key==='Home')go(0);else if(e.key==='End')go(B.length-1);else if(e.key==='t'||e.key==='T')$('#theme').click()});
$('#wrap').addEventListener('click',function(e){if(e.target.closest('button'))return;go(e.clientX>innerWidth*.25?cur+1:cur-1)});

function start(){textPts('title',[["Crease",'104px "Instrument Serif", Georgia, serif',250],["Chase",'italic 300px "Instrument Serif", Georgia, serif',440]],null,800,0,0);textPts('end',["Read the field.","Play your shot."],'136px "Instrument Serif", Georgia, serif',800,420,150);textPts('nf',["Read first."],'italic 168px "Instrument Serif", Georgia, serif',565,440,0);
  var h=parseInt(location.hash.slice(1),10);go(h>0?h-1:0);requestAnimationFrame(frame)}
var started=false;function once(){if(started)return;started=true;start()}
if(document.fonts&&document.fonts.load){Promise.all([document.fonts.load('italic 330px "Instrument Serif"'),document.fonts.load('136px "Instrument Serif"')]).then(once,once);setTimeout(once,2500)}else once();
})();
</script>
</body>
</html>
```
