<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Controller Transporter</title>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;500;600;700&family=Big+Shoulders+Display:wght@700;800&display=swap" rel="stylesheet">
<style>
:root{--page:#d6d9d0;--body:#e8eae3;--edge:#a9aea2;--ink:#1d2023;--mute:#5d645a;--key:#2d3135;--key2:#464b50;--org:#ff6a13;--org2:#c94d05;--yel:#ffc928;--red:#d9362b;--red2:#9b241c;--lcd:#cfdcb8;--lcd2:#b9c9a0;--lcdink:#1f2a1c;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--page:#141617;--body:#25282a;--edge:#0c0d0e;--ink:#eceee8;--mute:#9aa093;--key:#383d41;--key2:#51575c}}
:root[data-theme="dark"]{--page:#141617;--body:#25282a;--edge:#0c0d0e;--ink:#eceee8;--mute:#9aa093;--key:#383d41;--key2:#51575c}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;min-height:100vh;display:grid;place-items:center;padding:26px 14px;font-family:Archivo,system-ui,sans-serif;color:var(--ink);background:radial-gradient(120% 90% at 50% 0,var(--page),color-mix(in srgb,var(--page) 80%,#000))}
.shell{position:relative;width:min(1000px,100%);background:var(--body);border-radius:34px;padding:34px 34px 22px;box-shadow:inset 0 2px 0 #fff7,inset 0 -3px 0 #0002,0 0 0 1px var(--edge),0 34px 50px -22px #0007}
.screw{position:absolute;width:11px;height:11px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#fff9,var(--edge));box-shadow:inset 0 0 0 1px #0003}
.screw:after{content:"";position:absolute;left:2px;right:2px;top:5px;height:1.5px;background:#0006;transform:rotate(35deg)}
.grid{display:grid;grid-template-columns:1fr minmax(290px,1.3fr) 1fr;gap:30px;align-items:center}
h2{font:800 28px/1 "Big Shoulders Display",sans-serif;margin:0;letter-spacing:.02em;text-transform:uppercase}
.sub{font-size:13px;color:var(--mute);margin:4px 0 18px;max-width:22ch}
.pad{display:grid;grid-template-columns:repeat(3,64px);grid-template-rows:repeat(3,64px);width:192px;margin:0 auto;filter:drop-shadow(0 6px 0 #0006) drop-shadow(0 10px 10px #0003)}
.dk{border:0;background:linear-gradient(var(--key2),var(--key));color:#e8eae3;cursor:pointer;display:grid;place-items:center;touch-action:none;user-select:none;position:relative;transition:filter .08s,transform .08s}
.dk svg{width:22px;height:22px;fill:currentColor;opacity:.9}
.dk.on,.dk:active{filter:brightness(.7);transform:translateY(2px)}
.dk:focus-visible{outline:3px solid var(--org);outline-offset:-3px;z-index:2}
.up{grid-area:1/2;border-radius:20px 20px 3px 3px}.lf{grid-area:2/1;border-radius:20px 3px 3px 20px}.rt{grid-area:2/3;border-radius:3px 20px 20px 3px}.dn{grid-area:3/2;border-radius:3px 3px 20px 20px}
.mid{grid-area:2/2;background:var(--key);display:grid;place-items:center}.mid i{width:26px;height:26px;border-radius:50%;background:radial-gradient(circle at 50% 70%,#0007,#0000 70%),var(--key);box-shadow:inset 0 2px 5px #000a}
.bezel{background:#1b1e20;border-radius:26px;padding:12px;box-shadow:inset 0 2px 8px #000,0 0 0 2px var(--edge),0 2px 0 3px #fff6}
.lcd{background:repeating-linear-gradient(0deg,#0000 0 2px,#0000000c 2px 3px),var(--lcd);color:var(--lcdink);border-radius:16px;padding:16px 16px 14px;box-shadow:inset 0 0 22px #4a5a3688,inset 0 2px 3px #0004}
.hd{display:flex;justify-content:space-between;align-items:flex-start;gap:10px}
.hd h1{font:800 34px/.9 "Big Shoulders Display",sans-serif;margin:0;text-transform:uppercase;letter-spacing:.02em}
.hd p{margin:4px 0 0;font-size:12px;opacity:.7}
.st{display:flex;align-items:center;gap:7px;font-weight:600;font-size:13px;border:2px solid var(--lcdink);border-radius:6px;padding:3px 8px;white-space:nowrap}
.led{width:9px;height:9px;border-radius:50%;background:var(--lcdink);opacity:.35}
.s-on .led,.s-demo .led{opacity:1;animation:bl 1.6s steps(2) infinite}.s-wait .led{opacity:1;animation:bl .5s steps(2) infinite}
@keyframes bl{50%{opacity:.15}}
.view{margin:12px 0 8px;background:var(--lcd2);border-radius:10px;padding:8px 6px 10px;text-align:center}
.view svg{width:178px;display:block;margin:0 auto;overflow:visible}
.rb{transition:transform .18s cubic-bezier(.3,1.7,.5,1)}
.m-F .rb{transform:translateY(-5px)}.m-B .rb{transform:translateY(4px)}.m-L .rb{transform:translateX(-8px) rotate(-3deg)}.m-R .rb{transform:translateX(8px) rotate(3deg)}
.eyes{transition:transform .18s}.m-F .eyes{transform:translateY(-4px)}.m-B .eyes{transform:translateY(4px)}.m-L .eyes{transform:translateX(-6px)}.m-R .eyes{transform:translateX(6px)}
.closed,.zz,.cargo,.oh{display:none}.off .closed,.off .zz{display:block}.off .open{display:none}.hold .cargo{display:block}.shock .oh{display:block}.shock .smile{display:none}
.ant{transform-box:fill-box;transform-origin:bottom;animation:wig 1.4s ease-in-out infinite}.off .ant{animation:none}@keyframes wig{50%{transform:rotate(14deg)}}
.zz{animation:bl 1.6s steps(2) infinite}
.say{font-weight:600;font-size:14px;min-height:20px;margin-top:4px}.say:after{content:"_";animation:bl 1s steps(2) infinite}
.msg{font-size:13px;opacity:.75;margin:8px 0 0}
.cta{margin-top:12px;width:100%;border:0;border-radius:14px;padding:14px;color:#1d1200;font:800 22px/1 "Big Shoulders Display",sans-serif;letter-spacing:.04em;text-transform:uppercase;cursor:pointer;background:linear-gradient(#ff8a3c,var(--org));box-shadow:0 1px 0 #fff6 inset,0 5px 0 var(--org2);transition:transform .08s,box-shadow .08s}
.cta:active{transform:translateY(5px);box-shadow:0 0 0 var(--org2)}.cta:focus-visible,.tool:focus-visible,.estop:focus-visible{outline:3px solid var(--ink);outline-offset:3px}
.tool{width:100%;height:92px;margin-bottom:16px;border:0;border-radius:22px;display:flex;align-items:center;gap:14px;padding:0 20px;cursor:pointer;font-family:inherit;touch-action:none;user-select:none;text-align:left;transition:transform .08s,box-shadow .08s}
.tool svg{width:38px;height:38px;fill:none;stroke:currentColor;stroke-width:2.2;stroke-linecap:round;stroke-linejoin:round;flex:none}
.tool b{font:800 30px/1 "Big Shoulders Display",sans-serif;text-transform:uppercase;display:block}
.tool kbd,.foot kbd{font:600 11px Archivo;border:1.5px solid currentColor;border-radius:5px;padding:1px 6px;opacity:.8}
.tool.grip{background:linear-gradient(#ff8a3c,var(--org));color:#1d1200;box-shadow:0 1px 0 #fff6 inset,0 6px 0 var(--org2),0 12px 14px #0003}
.tool.rel{background:linear-gradient(var(--key2),var(--key));color:#e8eae3;box-shadow:0 1px 0 #fff2 inset,0 6px 0 #0008,0 12px 14px #0003}
.tool.on,.tool:active{transform:translateY(6px);box-shadow:0 0 0 #0000}
.guard{margin-top:30px;padding:8px;border-radius:24px;background:repeating-linear-gradient(-45deg,var(--yel) 0 14px,#1d2023 14px 28px)}
.estop{width:100%;height:66px;border:0;border-radius:17px;cursor:pointer;color:#fff;display:flex;align-items:center;justify-content:center;gap:12px;font:800 30px/1 "Big Shoulders Display",sans-serif;letter-spacing:.06em;text-transform:uppercase;background:radial-gradient(120% 140% at 50% 0,#ff5b4d,var(--red));box-shadow:0 1px 0 #fff6 inset,0 5px 0 var(--red2);transition:transform .08s,box-shadow .08s}
.estop:active{transform:translateY(5px);box-shadow:0 0 0 var(--red2)}.estop svg{width:26px;height:26px;fill:#fff}
.foot{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;margin:20px 4px 0;font-size:12.5px;color:var(--mute)}
.tag{position:fixed;z-index:30;pointer-events:none;background:#fbfaf5;color:#1d2023;font:700 18px "Big Shoulders Display";text-transform:uppercase;padding:2px 10px 2px 14px;border-radius:4px 10px 10px 4px;box-shadow:0 3px 8px #0004;animation:fly .9s ease-out forwards}
.tag:before{content:"";position:absolute;left:4px;top:50%;width:5px;height:5px;margin-top:-2.5px;border-radius:50%;background:#aaa}
@keyframes fly{0%{opacity:0;transform:translateY(0) rotate(-6deg) scale(.6)}20%{opacity:1;transform:translateY(-12px) rotate(-4deg) scale(1)}100%{opacity:0;transform:translateY(-62px) rotate(4deg)}}
#toasts{position:fixed;top:calc(14px + env(safe-area-inset-top,0px));left:50%;transform:translateX(-50%);display:grid;gap:8px;z-index:40;width:min(340px,92vw)}
.toast{background:#1d2023;color:#eceee8;border-left:6px solid var(--org);border-radius:10px;padding:11px 14px;font-weight:600;font-size:14px;box-shadow:0 10px 24px #0006;animation:drop .4s cubic-bezier(.3,1.5,.5,1),out .3s 2.5s forwards}
.toast.ok{border-color:#6bd97a}.toast.bad{border-color:var(--red)}
@keyframes drop{from{transform:translateY(-50px);opacity:0}}@keyframes out{to{opacity:0;transform:translateY(-20px)}}
dialog{border:0;padding:0;width:min(390px,92vw);border-radius:20px;overflow:hidden;font-family:inherit;box-shadow:0 30px 60px #0008}
dialog[open]{animation:pop .35s cubic-bezier(.3,1.6,.5,1)}@keyframes pop{from{transform:translateY(24px) scale(.94);opacity:0}}
dialog::backdrop{background:#0d0f10b0;backdrop-filter:blur(3px)}
dialog h3{font:800 34px/1 "Big Shoulders Display",sans-serif;margin:0 0 8px;text-transform:uppercase}dialog p{margin:0 0 14px;font-size:15px;line-height:1.4}
.label{background:#fbfaf5;color:#1d2023;padding:26px 24px 0;border-top:8px solid var(--org)}
.label ol{list-style:none;counter-reset:n;margin:0 0 16px;padding:0;display:grid;gap:8px}
.label li{counter-increment:n;display:flex;gap:12px;align-items:center;font-weight:500}
.label li:before{content:counter(n);font:800 18px "Big Shoulders Display";width:28px;height:28px;border-radius:50%;background:#1d2023;color:#fbfaf5;display:grid;place-items:center;flex:none}
.bars{height:34px;margin:18px -24px 0;background:repeating-linear-gradient(90deg,#1d2023 0 2px,#0000 2px 5px,#1d2023 5px 6px,#0000 6px 11px,#1d2023 11px 15px,#0000 15px 17px);opacity:.85;-webkit-mask:linear-gradient(90deg,#0000,#000 12%,#000 88%,#0000)}
.plate{background:#1d2023;color:#eceee8}.haz{height:16px;background:repeating-linear-gradient(-45deg,var(--yel) 0 12px,#1d2023 12px 24px)}.plate .in{padding:22px 24px 24px}.plate h3{color:var(--yel)}
.plate{animation:pop .35s cubic-bezier(.3,1.6,.5,1),shake .35s .1s}@keyframes shake{25%{translate:-7px}50%{translate:7px}75%{translate:-3px}}
.b{width:100%;border:0;border-radius:12px;padding:13px;font:800 21px/1 "Big Shoulders Display";letter-spacing:.04em;text-transform:uppercase;cursor:pointer}
.b.pri{background:var(--org);color:#1d1200}.b.yel{background:var(--yel);color:#1d1200}.b.ghost{background:none;color:#5d645a;font:600 14px Archivo;text-transform:none;letter-spacing:0;margin-top:4px;padding:10px}
.b:focus-visible{outline:3px solid #1d2023;outline-offset:2px}.plate .b:focus-visible{outline-color:#fff}
.hd{flex-direction:column;align-items:flex-start;gap:10px}.hd h1{font-size:32px;line-height:.92}.guide{font-size:12.5px;line-height:1.35;opacity:.78;margin:10px 0 0}
.dk{display:flex;flex-direction:column;gap:3px;align-items:center;justify-content:center}.dk svg{width:18px;height:18px}.dk span{font:600 10px/1 Archivo;letter-spacing:.02em;opacity:.85}
.cta.out{margin-top:10px;padding:11px;font-size:18px;color:#e8eae3;background:linear-gradient(var(--key2),var(--key));box-shadow:0 1px 0 #fff2 inset,0 4px 0 #000a}.cta.out:active{box-shadow:0 0 0 #0000}
.shell:before,.shell:after{content:"";position:absolute;top:50%;width:6px;height:96px;margin-top:-48px;border-radius:3px;background:repeating-linear-gradient(0deg,var(--edge) 0 3px,#0000 3px 8px);opacity:.8}.shell:before{left:12px}.shell:after{right:12px}
.mdl{position:absolute;top:13px;left:38px;display:flex;gap:8px;align-items:center;font:800 15px/1 "Big Shoulders Display",sans-serif;letter-spacing:.06em;text-transform:uppercase;color:var(--mute)}
.mdl:before{content:"";width:18px;height:9px;border-radius:2px;background:repeating-linear-gradient(-45deg,var(--yel) 0 4px,#1d2023 4px 8px)}
.mdl small{font:500 11px Archivo;letter-spacing:0;text-transform:none;opacity:.85}
.vent{position:absolute;top:12px;right:38px;display:flex;gap:5px}
.vent i{width:5px;height:15px;border-radius:3px;background:#0003;box-shadow:inset 0 1px 2px #0006,0 1px 0 #fff6;transform:skewX(-20deg)}
.leds{display:flex;justify-content:center;gap:20px;margin-top:28px}
.leds div{display:grid;justify-items:center;gap:6px;font-size:11px;font-weight:600;color:var(--mute)}
.leds b{width:12px;height:12px;border-radius:50%;background:#0003;box-shadow:inset 0 1px 3px #0007,0 1px 0 #fff5;transition:background .25s,box-shadow .25s}
.leds .lit{background:var(--c);box-shadow:0 0 10px var(--c),inset 0 -2px 3px #0004}
.sticker{margin:8px auto 0;width:max-content;max-width:100%;transform:rotate(-2.5deg);background:#fbfaf5;color:#1d2023;border-radius:6px;padding:9px 12px 8px;box-shadow:0 3px 8px #0003;display:grid;gap:4px}
.sticker b{font:800 20px/1 "Big Shoulders Display",sans-serif;text-transform:uppercase}
.sticker span{font-size:11px;line-height:1.3;max-width:18ch}
.sticker i{display:block;height:15px;margin-top:2px;background:repeating-linear-gradient(90deg,#1d2023 0 2px,#0000 2px 4px,#1d2023 4px 5px,#0000 5px 9px,#1d2023 9px 12px,#0000 12px 14px)}
.hd{flex-direction:row;justify-content:space-between;align-items:flex-start}
.lo{flex:none;height:28px;padding:0 12px;border:0;border-radius:8px;font:600 12px Archivo,sans-serif;color:#e8eae3;background:#2d3135;cursor:pointer;box-shadow:0 3px 0 #000a;transition:transform .08s,box-shadow .08s}.lo:active{transform:translateY(3px);box-shadow:none}.lo:focus-visible{outline:3px solid var(--lcdink);outline-offset:2px}
.stt{margin-top:10px;width:max-content}
.spd{display:flex;align-items:center;justify-content:center;gap:4px;margin-top:8px;font:600 11px Archivo,sans-serif}.spd span{margin-right:4px}.spd i{width:15px;height:8px;border-radius:2px;background:#1f2a1c26;transition:background .2s}.spd i.on{background:var(--lcdink)}
body:not(.in) .shell{display:none}body.in #login{display:none}
.lg{position:relative;width:min(410px,100%);background:var(--body);border-radius:32px;padding:30px 28px 26px;box-shadow:inset 0 2px 0 #fff7,inset 0 -3px 0 #0002,0 0 0 1px var(--edge),0 34px 50px -22px #0007}
.lg .hz{height:10px;border-radius:5px;margin:0 0 18px;background:repeating-linear-gradient(-45deg,var(--yel) 0 10px,#1d2023 10px 20px)}
.lgl{text-align:center;padding:18px 16px 16px}.lgl svg{width:104px;display:block;margin:0 auto 8px}.lgl h1{font:800 34px/.92 "Big Shoulders Display",sans-serif;margin:0;text-transform:uppercase}.lgl p{margin:8px 0 0;font-size:13px;opacity:.78}
.lg label{display:block;margin-top:16px;font:600 13px Archivo,sans-serif;color:var(--mute)}
.lg input{display:block;width:100%;margin-top:6px;border:0;border-radius:12px;padding:14px;font:600 16px Archivo,sans-serif;color:var(--ink);background:var(--page);box-shadow:inset 0 2px 5px #0004,0 1px 0 #fff5;outline:none}.lg input:focus{box-shadow:inset 0 2px 5px #0004,0 0 0 3px var(--org)}
.err{min-height:20px;margin:10px 0 0;color:#c4281d;font:600 13px Archivo,sans-serif}.lg .cta{margin-top:6px}
.np{background:#1d2023;color:#eceee8;border-radius:22px;overflow:hidden;margin-bottom:16px;box-shadow:0 1px 0 #fff2 inset,0 6px 0 #0008,0 12px 14px #0003}
.npz{height:12px;background:repeating-linear-gradient(-45deg,var(--yel) 0 10px,#1d2023 10px 20px)}
.np small{display:block;font:600 11px Archivo,sans-serif;color:var(--yel);letter-spacing:.06em;text-transform:uppercase}
.np>small{margin:16px 20px 0}.np>b{display:block;margin:6px 20px 0;font:800 40px/.95 "Big Shoulders Display",sans-serif;text-transform:uppercase;overflow-wrap:anywhere}
.npo{margin:16px 20px 18px;padding-top:12px;border-top:1.5px dashed #ffffff40}.npo span{font:600 16px Archivo,sans-serif;overflow-wrap:anywhere}
@media (max-width:820px){.mdl small{display:none}.leds{gap:14px;margin-top:20px}.vent{right:34px}}
@media (max-width:820px){.grid{grid-template-columns:1fr 1fr;gap:24px 12px}.bezel{grid-column:1/-1;grid-row:1}.shell{padding:26px 16px 18px}.pad{transform:scale(.88)}.tool{height:78px;padding:0 14px}.tool b{font-size:24px}.tool svg{width:30px;height:30px}.sub{max-width:none}}
@media (prefers-reduced-motion:reduce){*,*:before{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<section id="login" class="lg" aria-label="Login">
 <i class="screw" style="left:14px;top:14px"></i><i class="screw" style="right:14px;top:14px"></i><i class="screw" style="left:14px;bottom:14px"></i><i class="screw" style="right:14px;bottom:14px"></i>
 <div class="hz"></div>
 <div class="lcd lgl">
  <svg class="off" viewBox="0 -16 160 140" aria-hidden="true"><line x1="36" y1="30" x2="30" y2="12" stroke="#1f2a1c" stroke-width="5" stroke-linecap="round"/><circle cx="29" cy="9" r="6" fill="#1f2a1c"/><rect x="22" y="26" width="116" height="76" rx="26" fill="#b9c9a0" stroke="#1f2a1c" stroke-width="5"/><rect x="34" y="38" width="92" height="44" rx="18" fill="#1f2a1c"/><g class="closed" stroke="#cfdcb8" stroke-width="4" fill="none" stroke-linecap="round"><path d="M50 62q10 8 20 0"/><path d="M90 62q10 8 20 0"/></g><path d="M68 92q12 8 24 0" stroke="#1f2a1c" stroke-width="5" fill="none" stroke-linecap="round"/><rect x="32" y="98" width="34" height="18" rx="9" fill="#1f2a1c"/><rect x="94" y="98" width="34" height="18" rx="9" fill="#1f2a1c"/><text class="zz" x="132" y="26" font-family="Big Shoulders Display" font-weight="800" font-size="26" fill="#1f2a1c">z</text></svg>
  <h1>Controller<br>Transporter</h1><p>Masuk dulu untuk mengendalikan robot.</p>
 </div>
 <form id="lf" autocomplete="off">
  <label for="iop">Nama operator</label><input id="iop" maxlength="24" placeholder="Nama kamu">
  <label for="igr">Nama kelompok</label><input id="igr" maxlength="28" placeholder="Contoh: Kelompok 3">
  <p class="err" id="err" role="alert"></p>
  <button class="cta" type="submit">Masuk</button>
 </form>
</section>
<div id="toasts" aria-live="polite"></div>
<main class="shell s-off" id="app">
 <i class="screw" style="left:14px;top:14px"></i><i class="screw" style="right:14px;top:14px"></i><i class="screw" style="left:14px;bottom:14px"></i><i class="screw" style="right:14px;bottom:14px"></i>
 <div class="mdl" aria-hidden="true">TR-01 <small>Remote robot angkut</small></div>
 <div class="vent" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i></div>
 <div class="grid">
  <section aria-label="Gerak">
   <h2>Gerak</h2><p class="sub">Tahan untuk jalan, lepas untuk berhenti.</p>
   <div class="pad">
    <button class="dk up" data-c="F" aria-label="Maju"><svg viewBox="0 0 24 24"><path d="M12 5l8 12H4z"/></svg><span>Forward</span></button>
    <button class="dk lf" data-c="L" aria-label="Kiri"><svg viewBox="0 0 24 24"><path d="M5 12l12-8v16z"/></svg><span>Left</span></button>
    <div class="mid"><i></i></div>
    <button class="dk rt" data-c="R" aria-label="Kanan"><svg viewBox="0 0 24 24"><path d="M19 12L7 4v16z"/></svg><span>Right</span></button>
    <button class="dk dn" data-c="B" aria-label="Mundur"><svg viewBox="0 0 24 24"><path d="M12 19L4 7h16z"/></svg><span>Backward</span></button>
   </div>
   <div class="leds" aria-hidden="true">
    <div><b id="l1" style="--c:#6bd97a"></b>Daya</div>
    <div><b id="l2" style="--c:#4aa8ff"></b>Bluetooth</div>
    <div><b id="l3" style="--c:#ff8a3c"></b>Gerak</div>
   </div>
  </section>

  <section class="bezel" id="screen">
   <div class="lcd">
    <div class="hd"><h1>Controller<br>Transporter</h1><button class="lo" id="logout">Logout</button></div><p class="guide">Hubungkan Bluetooth, lalu tahan tombol arah untuk menjalankan robot.</p><div class="st stt"><i class="led"></i>Status: <span id="state">Terputus</span></div>
    <div class="view">
     <svg id="bot" class="off" viewBox="0 -16 160 140" aria-hidden="true">
      <g class="rb">
       <g class="cargo"><rect x="56" y="-10" width="48" height="26" rx="4" fill="#b9c9a0" stroke="#1f2a1c" stroke-width="4"/><path d="M80 -10v26" stroke="#1f2a1c" stroke-width="4"/></g>
       <g class="ant"><line x1="36" y1="30" x2="30" y2="12" stroke="#1f2a1c" stroke-width="4" stroke-linecap="round"/></g><circle cx="29" cy="9" r="6" fill="#1f2a1c"/>
       <rect x="22" y="26" width="116" height="76" rx="26" fill="#b9c9a0" stroke="#1f2a1c" stroke-width="4"/>
       <rect x="34" y="38" width="92" height="44" rx="18" fill="#1f2a1c"/>
       <g class="eyes"><g class="open"><circle cx="60" cy="60" r="9" fill="#cfdcb8"/><circle cx="100" cy="60" r="9" fill="#cfdcb8"/></g>
       <g class="closed" stroke="#cfdcb8" stroke-width="4" fill="none" stroke-linecap="round"><path d="M50 62q10 8 20 0"/><path d="M90 62q10 8 20 0"/></g></g>
       <path class="smile" d="M68 92q12 8 24 0" stroke="#1f2a1c" stroke-width="4" fill="none" stroke-linecap="round"/>
       <ellipse class="oh" cx="80" cy="94" rx="5" ry="6" fill="#1f2a1c"/>
       <rect x="32" y="98" width="34" height="18" rx="9" fill="#1f2a1c"/><rect x="94" y="98" width="34" height="18" rx="9" fill="#1f2a1c"/>
       <circle cx="49" cy="107" r="3" fill="#cfdcb8"/><circle cx="111" cy="107" r="3" fill="#cfdcb8"/>
       <text class="zz" x="132" y="26" font-family="Big Shoulders Display" font-weight="800" font-size="26" fill="#1f2a1c">z</text>
      </g>
     </svg>
     <div class="say" id="action">Robot tidur. Hubungkan dulu</div>
     
    </div>
    <p class="msg" id="msg">Hubungkan Bluetooth untuk mulai.</p>
    <button class="cta" id="connect">Hubungkan Bluetooth</button>
   </div>
  </section>

  <section aria-label="Kelompok">
   <h2>Kelompok</h2><p class="sub">Tim operator robot ini.</p>
   <div class="np"><div class="npz"></div><small>Nama kelompok</small><b id="gname">–</b><div class="npo"><small>Operator</small><span id="oname">–</span></div></div>
   
   <div class="sticker" aria-hidden="true"><b>Cek area</b><span>Pastikan jalur kosong sebelum robot jalan.</span><i></i></div>
  </section>
 </div>
 <div class="guard"><button class="estop" id="estop"><svg viewBox="0 0 24 24"><path d="M8 2h8l6 6v8l-6 6H8l-6-6V8z"/></svg>Stop darurat</button></div>
 <div class="foot"><span><kbd>Panah</kbd> atau <kbd>WASD</kbd> gerak · <kbd>Spasi</kbd> henti darurat</span><span id="log">Perintah terakhir: –</span></div>
</main>

<dialog id="dConnect" class="label">
 <h3>Sambungkan robot</h3><p>Ikuti urutan ini sebelum mencari:</p>
 <ol><li>Nyalakan robot</li><li>Aktifkan Bluetooth di perangkatmu</li><li>Pilih robot dari daftar</li></ol>
 <button class="b pri" id="scan">Cari robot</button>
 <button class="b ghost" id="demo">Coba dulu tanpa robot</button>
 <div class="bars"></div>
</dialog>
<dialog id="dStop" class="plate">
 <div class="haz"></div><div class="in"><h3>Robot berhenti</h3><p>Perintah henti darurat sudah dikirim. Pastikan area di sekitar robot aman sebelum lanjut.</p><button class="b yel" id="resume">Aman, lanjutkan</button></div>
</dialog>

<script>
const $=s=>document.querySelector(s),app=$('#app'),screen=$('#screen'),bot=$('#bot');
const names={F:'Maju',B:'Mundur',L:'Belok kiri',R:'Belok kanan',S:'Berhenti','+':'Lebih cepat','-':'Lebih pelan',X:'Henti darurat'};
const says={F:'Maju, wuss!',B:'Mundur pelan',L:'Belok kiri',R:'Belok kanan','+':'Lebih cepat','-':'Lebih pelan'};
const pops={F:'Wuss!',B:'Beep beep',L:'Ngiing',R:'Ngiing','+':'Cepat!','-':'Pelan'};
const SVC='6e400001-b5a3-f393-e0a9-e50e24dcca9e',TX='6e400002-b5a3-f393-e0a9-e50e24dcca9e';
let spd=3,out=false,dev=null,chr=null,mode='off',act='',dir='',hold=false,shock=false,tm;
function render(){
  const off=mode==='off'||mode==='wait';
  $('#l1').classList.toggle('lit',mode!=='off');$('#l2').classList.toggle('lit',mode==='on'||mode==='wait');$('#l3').classList.toggle('lit',!!dir&&!off);document.querySelectorAll('#spd i').forEach((b,i)=>b.classList.toggle('on',i<spd));
  bot.setAttribute('class',(off?'off ':'')+(!off?'hold ':'')+(shock?'shock ':'')+(dir&&!off?'m-'+dir:''));
  $('#action').textContent=off?(mode==='wait'?'Mencari robot':'Robot tidur. Hubungkan dulu'):(act||'Siap jalan');
}
function toast(t,k){const d=document.createElement('div');d.className='toast '+(k||'');d.textContent=t;$('#toasts').append(d);setTimeout(()=>d.remove(),2900)}
function tag(el,t){const r=el.getBoundingClientRect(),s=document.createElement('span');s.className='tag';s.textContent=t;s.style.left=(r.left+r.width/2-28)+'px';s.style.top=(r.top-8)+'px';document.body.append(s);setTimeout(()=>s.remove(),950)}
function setState(s,label,msg){mode=s;act='';dir='';shock=false;
  for(const el of [app,screen]){el.classList.remove('s-on','s-off','s-wait','s-demo');el.classList.add('s-'+s)}
  $('#state').textContent={Offline:'Terputus',Online:'Terhubung'}[label]||label;$('#msg').textContent=msg;
  $('#connect').textContent=s==='on'?'Putuskan koneksi':s==='demo'?'Hubungkan robot asli':'Hubungkan Bluetooth';render()}
async function send(c){
  if(mode==='off'||mode==='wait'){act='';render();toast('Hubungkan robot dulu','bad');return}
  $('#log').textContent='Perintah terakhir: '+names[c];
  clearTimeout(tm);
  if('FBLR'.includes(c)){dir=c;act=says[c]}
  else if(c==='S'){dir='';act=''}
  else if(c==='X'){dir='';act='Henti darurat!';shock=true}
  else{spd=Math.max(1,Math.min(5,spd+(c==='+'?1:-1)));act=says[c]+' ('+spd+'/5)';tm=setTimeout(()=>{act='';render()},1700)}
  render();
  if(chr){try{await chr.writeValueWithoutResponse(new TextEncoder().encode(c))}catch(e){chr=null;setState('off','Offline','Koneksi terputus. Hubungkan lagi.');toast('Koneksi terputus','bad')}}
}
async function scan(){
  if(!navigator.bluetooth){$('#dConnect').close();toast('Browser belum mendukung Bluetooth. Pakai Chrome.','bad');return}
  try{
    $('#dConnect').close();setState('wait','Mencari','Pilih robot dari daftar perangkat.');
    dev=await navigator.bluetooth.requestDevice({filters:[{services:[SVC]}],optionalServices:[SVC]});
    dev.addEventListener('gattserverdisconnected',()=>{if(out){out=false;return}chr=null;setState('off','Offline','Koneksi terputus. Hubungkan lagi.');toast('Robot terputus','bad')});
    const srv=await dev.gatt.connect(),svc=await srv.getPrimaryService(SVC);
    chr=await svc.getCharacteristic(TX);
    setState('on','Online','Terhubung ke '+(dev.name||'robot')+'.');toast('Terhubung ke robot','ok')
  }catch(e){setState('off','Offline','Tidak jadi terhubung. Coba lagi.');toast('Belum terhubung','bad')}
}
$('#connect').onclick=()=>{if(chr&&dev){dev.gatt.disconnect();return}$('#dConnect').showModal()};
$('#scan').onclick=scan;
$('#logout').onclick=()=>{if(dev&&dev.gatt.connected){out=true;dev.gatt.disconnect()}chr=null;dev=null;hold=false;setState('off','Offline','Kamu sudah logout. Hubungkan lagi untuk mulai.');toast('Logout berhasil');document.body.classList.remove('in');$('#iop').value='';$('#igr').value='';$('#iop').focus()};
$('#demo').onclick=()=>{$('#dConnect').close();setState('demo','Mode coba','Belum ada robot. Perintah tidak dikirim.');toast('Mode coba aktif','ok')};
const mv='FBLR',locked=()=>document.querySelector('dialog[open]');
document.querySelectorAll('[data-c]').forEach(k=>{
  const c=k.dataset.c;
  k.addEventListener('pointerdown',e=>{e.preventDefault();if(locked())return;k.classList.add('on');if(mode!=='off'&&mode!=='wait')tag(k,pops[c]);send(c)});
  ['pointerup','pointerleave','pointercancel'].forEach(t=>k.addEventListener(t,()=>{if(k.classList.contains('on')){k.classList.remove('on');if(mv.includes(c)&&mode!=='off'&&mode!=='wait')send('S')}}));
});
function stop(){if($('#dStop').open)return;if(mode!=='off'&&mode!=='wait')send('X');$('#dStop').showModal()}
$('#estop').onclick=stop;
$('#resume').onclick=()=>{$('#dStop').close();shock=false;act='';dir='';render();if(chr)send('S');toast('Dilanjutkan. Hati-hati.','ok')};
const map={ArrowUp:'F',w:'F',ArrowDown:'B',s:'B',ArrowLeft:'L',a:'L',ArrowRight:'R',d:'R',' ':'X'},held=new Set();
const key=e=>map[e.key.length>1?e.key:e.key.toLowerCase()];
addEventListener('keydown',e=>{const c=key(e);if(!c||locked()||held.has(c)||!document.body.classList.contains('in')||e.target.matches('input'))return;e.preventDefault();held.add(c);
  if(c==='X')return stop();const b=document.querySelector(`[data-c="${c}"]`);b.classList.add('on');if(mode!=='off'&&mode!=='wait')tag(b,pops[c]);send(c)});
addEventListener('keyup',e=>{const c=key(e);if(!c||!held.has(c))return;held.delete(c);
  document.querySelector(`[data-c="${c}"]`)?.classList.remove('on');if(mv.includes(c)&&mode!=='off'&&mode!=='wait')send('S')});
render();$('#iop').focus();
$('#lf').addEventListener('submit',e=>{e.preventDefault();const op=$('#iop').value.trim(),gr=$('#igr').value.trim();
  if(!op||!gr){$('#err').textContent='Isi nama operator dan nama kelompok dulu.';return}
  $('#err').textContent='';$('#oname').textContent=op;$('#gname').textContent=gr;
  document.body.classList.add('in');toast('Selamat datang, '+op,'ok');setTimeout(()=>$('#dConnect').showModal(),500)});
</script>
</body>
</html>
