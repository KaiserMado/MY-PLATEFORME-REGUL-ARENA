<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>REGUL ARENA — Maîtrise de la réglementation bancaire UEMOA &amp; CEMAC · Fondé par Abdou NDAO · 2026</title>
<link rel="icon" type="image/svg+xml" href="../03_assets/logo/favicon.svg">
<link rel="icon" type="image/x-icon" href="../03_assets/logo/favicon.ico">
<link rel="apple-touch-icon" sizes="256x256" href="../03_assets/logo/logo_regul_arena_symbole_256.png">
<!-- CORRECTION — Preconnect avant fonts (performance) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=IBM+Plex+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --bceao:#002B5C;--bceao2:#003A7A;--bceao3:#004F9F;
  --gold:#C9991A;--gold2:#E8B520;--gold3:#FFD700;
  --gp:rgba(201,153,26,0.12);--gb:rgba(201,153,26,0.26);--gb2:rgba(201,153,26,0.52);
  --wh:#F5F3EE;--mu:rgba(245,243,238,0.52);--mu2:rgba(245,243,238,0.27);
  --card:rgba(0,55,120,0.36);--card2:rgba(0,55,120,0.56);
  --ok:#1EC87A;--er:#E04040;--ref:#A8C4FF;
  --ff-d:'Playfair Display',Georgia,serif;
  --ff-b:'IBM Plex Sans',system-ui,sans-serif;
}
body{background:var(--bceao);font-family:var(--ff-b);color:var(--wh);min-height:100vh;display:flex;flex-direction:column;align-items:center;padding:0;overflow-x:hidden}

/* ══ INTRO 5S ══ */
#intro{position:fixed;inset:0;z-index:999;background:var(--bceao);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:0;animation:iFade .6s ease 4.4s forwards}
@keyframes iFade{to{opacity:0;pointer-events:none;visibility:hidden}}
.i-seal{width:90px;height:90px;border-radius:50%;border:2px solid var(--gold);display:flex;align-items:center;justify-content:center;margin-bottom:22px;animation:iPulse 2s ease infinite}
@keyframes iPulse{0%,100%{box-shadow:0 0 0 0 rgba(201,153,26,0.3)}50%{box-shadow:0 0 0 18px rgba(201,153,26,0)}}
.i-seal span{font-family:var(--ff-d);font-size:38px;font-weight:900;color:var(--gold)}
.i-title{font-family:var(--ff-d);font-size:44px;font-weight:900;color:var(--wh);letter-spacing:.04em;text-align:center;line-height:1.05}
.i-title em{color:var(--gold3);font-style:normal}
.i-tag{font-size:12px;color:var(--mu);letter-spacing:.18em;text-transform:uppercase;text-align:center;margin-top:10px}
.i-bar{width:200px;height:2px;background:rgba(255,255,255,.1);border-radius:1px;margin:26px auto 0;overflow:hidden}
.i-fill{height:100%;background:linear-gradient(90deg,var(--gold),var(--gold3));animation:iBar 4s linear forwards}
@keyframes iBar{from{width:0}to{width:100%}}
.i-founder{margin-top:18px;font-size:10px;color:var(--mu);letter-spacing:.12em;text-transform:uppercase;text-align:center}
.i-founder b{color:var(--gold2)}

/* ══ APP SHELL ══ */
#app{width:100%;max-width:780px;min-height:100vh}
.ph{display:none;animation:pfIn .32s ease}.ph.on{display:block}
@keyframes pfIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}

/* ══ INSTITUTIONAL HEADER ══ */
.inst-hdr{background:linear-gradient(180deg,rgba(0,18,48,.98),rgba(0,43,92,.95));border-bottom:1px solid var(--gb);position:sticky;top:0;z-index:100}
.inst-banner{display:flex;align-items:center;justify-content:space-between;padding:7px 20px;border-bottom:1px solid rgba(255,255,255,.05);background:rgba(0,8,28,.4);flex-wrap:wrap;gap:6px}
.inst-left{display:flex;align-items:center;gap:9px}
.bceao-seal{width:32px;height:32px;border-radius:50%;border:1.5px solid var(--gold);display:flex;align-items:center;justify-content:center;font-size:10px;font-weight:700;color:var(--gold);background:rgba(201,153,26,.08)}
.inst-text h3{font-size:13px;font-weight:700;color:var(--wh);letter-spacing:.04em}
.inst-text p{font-size:10px;color:var(--mu);letter-spacing:.08em;text-transform:uppercase}
.inst-right{display:flex;align-items:center;gap:7px;flex-wrap:wrap}
.score-pill{padding:4px 12px;border-radius:16px;border:1px solid var(--gb);background:var(--gp);font-size:12px;font-weight:700;color:var(--gold2)}
.user-pill{display:flex;align-items:center;gap:6px;padding:4px 10px 4px 4px;border-radius:16px;border:1px solid var(--gb);background:var(--card);font-size:12px;color:var(--mu)}
.uav{width:22px;height:22px;border-radius:50%;background:var(--gold);display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:700;color:var(--bceao)}
.nav-bar{display:flex;align-items:center;justify-content:space-between;padding:10px 20px;flex-wrap:wrap;gap:8px}
.logo-area{display:flex;align-items:center;gap:9px}
.logo-mk{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;overflow:hidden}
.logo-nm{font-family:var(--ff-d);font-size:19px;font-weight:900;color:var(--gold);letter-spacing:.06em}
.logo-sb{font-size:9px;color:var(--mu);letter-spacing:.12em;text-transform:uppercase;display:block}
.nav-btns{display:flex;gap:6px;flex-wrap:wrap}
.btn-nav{padding:5px 12px;border-radius:8px;border:1px solid var(--gb);background:transparent;color:var(--gold2);font-size:11px;font-weight:600;cursor:pointer;font-family:var(--ff-b);transition:background .2s;white-space:nowrap}
.btn-nav:hover{background:rgba(201,153,26,.09)}
.btn-nav.active{background:rgba(201,153,26,.14);color:var(--gold3)}

/* ══ SHARED ELEMENTS ══ */
.s-lbl{font-size:10px;text-transform:uppercase;letter-spacing:.14em;color:var(--gold2);font-weight:700;margin-bottom:11px}
.sec-title{font-family:var(--ff-d);font-size:13px;font-weight:700;color:var(--gold);text-transform:uppercase;letter-spacing:.16em;margin-bottom:16px;display:flex;align-items:center;gap:10px}
.sec-title::after{content:'';flex:1;height:1px;background:var(--gb)}
.btn-launch{padding:13px 30px;border-radius:11px;background:linear-gradient(135deg,var(--gold),var(--gold3));border:none;color:var(--bceao);font-size:15px;font-weight:700;cursor:pointer;font-family:var(--ff-d);letter-spacing:.03em;transition:opacity .2s;white-space:nowrap}
.btn-launch:hover{opacity:.88}
.btn-launch:disabled{opacity:.28;cursor:not-allowed}
.btn-back2{padding:10px 20px;border-radius:9px;border:1px solid var(--gb);background:transparent;color:var(--gold2);font-size:13px;font-weight:600;cursor:pointer;font-family:var(--ff-b);transition:background .2s}
.btn-back2:hover{background:rgba(201,153,26,.07)}
.btn-full{width:100%;padding:11px;border-radius:10px;border:1px solid var(--gb);background:transparent;color:var(--gold2);font-size:13px;font-weight:600;cursor:pointer;font-family:var(--ff-b);transition:background .2s;margin-top:6px}
.btn-full:hover{background:rgba(201,153,26,.07)}
.foot-row{display:flex;gap:10px;justify-content:flex-end;flex-wrap:wrap;margin-top:4px}
.scroll-inner{overflow-y:auto;max-height:calc(100vh - 130px);-webkit-overflow-scrolling:touch}
.card-base{background:var(--card);border:1px solid var(--gb);border-radius:12px;padding:16px}

/* ══ HOME ══ */
.home{padding:0 20px 32px}
.hero{text-align:center;padding:30px 16px 22px;position:relative}
.hero-stripe{position:absolute;top:0;left:-20px;right:-20px;height:3px;background:linear-gradient(90deg,transparent,var(--gold),var(--gold3),var(--gold),transparent)}
.hero-eyebrow{font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--gold2);font-weight:600;margin-bottom:13px}
.hero-title{font-family:var(--ff-d);font-size:clamp(24px,5vw,36px);font-weight:900;line-height:1.08;color:var(--wh);margin-bottom:9px}
.hero-title span{color:var(--gold3)}
.hero-desc{font-size:13px;color:var(--mu);line-height:1.75;max-width:430px;margin:0 auto 20px}
.hero-badges{display:flex;gap:7px;justify-content:center;flex-wrap:wrap;margin-bottom:8px}
.hbdg{padding:3px 11px;border-radius:16px;border:1px solid var(--gb);background:var(--gp);font-size:10px;font-weight:600;color:var(--gold2);letter-spacing:.05em}
.arb-trigger{display:flex;align-items:center;gap:13px;padding:13px 16px;margin:0 0 20px;border-radius:12px;border:1px solid var(--gb);background:var(--card);cursor:pointer;transition:all .2s;text-align:left}
.arb-trigger:hover{border-color:var(--gb2);background:var(--card2)}
.arb-ico{width:44px;height:44px;border-radius:50%;border:2px solid var(--gold);display:flex;align-items:center;justify-content:center;font-size:20px;flex-shrink:0;background:rgba(201,153,26,.08)}
.arb-txt h4{font-size:13px;font-weight:700;color:var(--wh);margin-bottom:2px}
.arb-txt p{font-size:11px;color:var(--mu);line-height:1.5}
.arb-arrow{margin-left:auto;color:var(--gold);font-size:18px;flex-shrink:0}
.modes-g{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:20px}
.mc{border-radius:13px;border:1px solid var(--gb);background:var(--card);padding:15px 13px;cursor:pointer;transition:all .2s;position:relative;overflow:hidden}
.mc::before{content:'';position:absolute;top:0;left:0;right:0;height:2.5px;transform:scaleX(0);transform-origin:left;transition:transform .3s}
.mc:hover{border-color:var(--gb2);background:var(--card2)}.mc:hover::before{transform:scaleX(1)}
.mc.m-solo::before{background:var(--gold3)}.mc.m-duel::before{background:#FF6B6B}
.mc.m-intra::before{background:var(--ok)}.mc.m-inter::before{background:#6B9EFF}
.mc-ico{font-size:22px;margin-bottom:9px;display:block}
.mc-name{font-size:14px;font-weight:700;color:var(--wh);margin-bottom:3px;font-family:var(--ff-d)}
.mc-desc{font-size:11px;color:var(--mu);line-height:1.5}
.mc-tag{position:absolute;top:10px;right:10px;font-size:9px;font-weight:700;letter-spacing:.08em;padding:2px 7px;border-radius:4px}
.packs-g{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
@media(max-width:480px){.packs-g{grid-template-columns:repeat(2,1fr)}}
.pk{border-radius:10px;border:1px solid var(--gb);background:var(--card);padding:11px 9px;cursor:pointer;transition:all .2s;text-align:center;font-family:var(--ff-b)}
.pk:hover{border-color:var(--gb2);background:var(--card2)}
.pk.sel{border-color:var(--gold);background:rgba(201,153,26,.15);box-shadow:inset 0 0 0 1px rgba(201,153,26,.2)}
.pk.bourse{border-color:rgba(107,158,255,.3)}.pk.bourse.sel{border-color:#6B9EFF;background:rgba(107,158,255,.12)}
.pk-num{font-size:15px;font-weight:700;color:var(--gold2);display:block;line-height:1;font-family:var(--ff-d)}
.pk-num.blue{color:#A8C4FF}
.pk-lbl{font-size:9px;color:var(--mu);margin-top:3px;line-height:1.4}
.pk-cnt{font-size:10px;color:var(--gold);margin-top:4px;font-weight:600}
.count-row{display:flex;gap:8px;margin:13px 0 14px}
.cnt-btn{flex:1;padding:9px;border-radius:9px;border:1px solid var(--gb);background:transparent;color:var(--mu);font-size:13px;font-weight:600;cursor:pointer;font-family:var(--ff-b);transition:all .2s;text-align:center}
.cnt-btn:hover{border-color:var(--gb2);color:var(--wh)}
.cnt-btn.sel{border-color:var(--gold);background:var(--gp);color:var(--gold2)}
.home-foot{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:10px}
.rules-row{font-size:11px;color:var(--mu)}.rules-row b{color:var(--gold2)}

/* ══ ARBITRE ══ */
.arb-w{padding:22px 20px}
.arb-hero{text-align:center;padding:16px 0 20px;border-bottom:1px solid var(--gb);margin-bottom:18px}
.arb-av{width:68px;height:68px;border-radius:50%;border:2px solid var(--gold);display:flex;align-items:center;justify-content:center;font-size:28px;margin:0 auto 11px;background:rgba(201,153,26,.08)}
.arb-nm{font-family:var(--ff-d);font-size:21px;font-weight:900;color:var(--wh);margin-bottom:3px}
.arb-rl{font-size:12px;color:var(--mu)}
.arb-quote{font-size:13px;color:var(--mu);line-height:1.75;padding:14px 16px;border-radius:10px;border:1px solid var(--gb);background:var(--card);margin-bottom:16px;border-left:3px solid var(--gold);font-style:italic}
.rc-ttl{font-size:10px;text-transform:uppercase;letter-spacing:.14em;color:var(--gold2);font-weight:700;margin-bottom:11px}
.rl{display:flex;align-items:center;justify-content:space-between;padding:8px 0;border-bottom:1px solid rgba(255,255,255,.04)}
.rl:last-child{border:none}
.rl-k{font-size:12px;color:var(--mu)}.rl-v{font-size:13px;font-weight:700;color:var(--gold2)}.rl-bon{font-size:12px;font-weight:700;color:var(--ok)}
.snd-row{display:flex;align-items:center;gap:12px;padding:9px 0;border-bottom:1px solid rgba(255,255,255,.04)}
.snd-row:last-child{border:none}
.snd-ico{width:32px;height:32px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:14px;flex-shrink:0}
.snd-inf{flex:1}.snd-inf b{font-size:12px;font-weight:600;color:var(--wh);display:block}.snd-inf span{font-size:10px;color:var(--mu)}
.btn-snd{padding:5px 11px;border-radius:7px;border:1px solid var(--gb);background:transparent;color:var(--gold2);font-size:11px;cursor:pointer;font-family:var(--ff-b);transition:background .2s}
.btn-snd:hover{background:rgba(201,153,26,.1)}

/* ══ À PROPOS ══ */
.ap-w{padding:0 20px 36px}
.ap-band{padding:0;position:relative;overflow:hidden}
.ap-stripe{height:3px;background:linear-gradient(90deg,transparent,var(--gold),var(--gold3),var(--gold),transparent)}
.ap-inner{padding:36px 0 28px;text-align:center;position:relative}
.ap-watermark{position:absolute;right:-10px;top:-20px;font-family:var(--ff-d);font-size:160px;font-weight:900;color:rgba(255,255,255,.02);line-height:1;pointer-events:none;user-select:none}
.ap-eyebrow{font-size:10px;letter-spacing:.2em;text-transform:uppercase;color:var(--gold2);font-weight:600;margin-bottom:13px}
.ap-title{font-family:var(--ff-d);font-size:clamp(26px,5vw,40px);font-weight:900;line-height:1.08;color:var(--wh);margin-bottom:7px}
.ap-title span{color:var(--gold3)}
.ap-sub{font-size:12px;color:var(--mu);letter-spacing:.09em;text-transform:uppercase}
.founder-card{display:grid;grid-template-columns:auto 1fr;gap:24px;align-items:start;background:var(--card);border:1px solid var(--gb);border-radius:16px;padding:26px;margin-bottom:24px;position:relative;overflow:hidden}
@media(max-width:520px){.founder-card{grid-template-columns:1fr;text-align:center}}
.founder-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--gold),var(--gold3),var(--gold))}
.f-av{width:84px;height:84px;border-radius:50%;border:2.5px solid var(--gold);background:linear-gradient(135deg,rgba(201,153,26,.16),rgba(0,43,92,.8));display:flex;align-items:center;justify-content:center;flex-shrink:0;position:relative}
@media(max-width:520px){.f-av{margin:0 auto}}
.f-av-init{font-family:var(--ff-d);font-size:28px;font-weight:900;color:var(--gold)}
.f-badge{position:absolute;bottom:-3px;right:-3px;width:22px;height:22px;border-radius:50%;background:var(--gold);display:flex;align-items:center;justify-content:center;font-size:10px;border:2px solid var(--bceao)}
.f-name{font-family:var(--ff-d);font-size:26px;font-weight:900;color:var(--wh);line-height:1.1;margin-bottom:5px}
.f-role{font-size:13px;color:var(--gold2);font-weight:600;letter-spacing:.04em;margin-bottom:3px}
.f-org{font-size:11px;color:var(--mu);letter-spacing:.1em;text-transform:uppercase;margin-bottom:14px}
.f-tags{display:flex;gap:6px;flex-wrap:wrap}
@media(max-width:520px){.f-tags{justify-content:center}}
.f-tag{padding:4px 11px;border-radius:16px;border:1px solid var(--gb);background:var(--gp);font-size:10px;font-weight:600;color:var(--gold2);letter-spacing:.05em}
.vision-card{background:var(--card);border:1px solid var(--gb);border-radius:13px;padding:24px 26px;border-left:4px solid var(--gold);margin-bottom:24px}
.vision-quote{font-family:var(--ff-d);font-size:clamp(15px,3vw,20px);font-style:italic;font-weight:700;line-height:1.55;color:var(--wh);margin-bottom:14px}
.vision-quote::before{content:'"';font-size:44px;color:var(--gold);line-height:0;vertical-align:-18px;margin-right:3px;font-family:var(--ff-d)}
.vision-sub{font-size:12px;color:var(--mu);line-height:1.7}
.obj-grid{display:grid;grid-template-columns:1fr 1fr;gap:11px;margin-bottom:24px}
@media(max-width:460px){.obj-grid{grid-template-columns:1fr}}
.obj-card{background:var(--card);border:1px solid var(--gb);border-radius:12px;padding:17px 15px;display:flex;align-items:flex-start;gap:13px;transition:all .2s}
.obj-card:hover{border-color:var(--gb2);background:var(--card2)}
.obj-num{font-family:var(--ff-d);font-size:26px;font-weight:900;color:var(--gold);line-height:1;flex-shrink:0;min-width:28px}
.obj-text{font-size:13px;color:var(--wh);line-height:1.6}
.val-strip{display:grid;grid-template-columns:repeat(4,1fr);gap:9px;margin-bottom:24px}
@media(max-width:520px){.val-strip{grid-template-columns:repeat(2,1fr)}}
.val-card{background:var(--card);border:1px solid var(--gb);border-radius:11px;padding:18px 13px;text-align:center;transition:all .2s;position:relative;overflow:hidden}
.val-card::after{content:'';position:absolute;bottom:0;left:0;right:0;height:2px;background:var(--gold);transform:scaleX(0);transform-origin:center;transition:transform .3s}
.val-card:hover::after{transform:scaleX(1)}.val-card:hover{border-color:var(--gb2);background:var(--card2)}
.val-ico{font-size:22px;margin-bottom:9px;display:block}
.val-name{font-family:var(--ff-d);font-size:13px;font-weight:700;color:var(--wh);margin-bottom:4px}
.val-desc{font-size:10px;color:var(--mu);line-height:1.5}
.msg-card{background:linear-gradient(135deg,rgba(0,43,92,.7),rgba(0,58,122,.5));border:1px solid var(--gb);border-radius:15px;padding:28px 26px;margin-bottom:24px;text-align:center;position:relative;overflow:hidden}
.msg-card::before{content:'';position:absolute;top:-1px;left:20%;right:20%;height:2px;background:linear-gradient(90deg,transparent,var(--gold3),transparent)}
.msg-lbl{font-size:10px;text-transform:uppercase;letter-spacing:.18em;color:var(--gold2);font-weight:700;margin-bottom:14px}
.msg-text{font-family:var(--ff-d);font-size:clamp(14px,2.8vw,18px);font-style:italic;line-height:1.65;color:var(--wh);max-width:580px;margin:0 auto 16px}
.msg-sig{font-size:12px;color:var(--mu);letter-spacing:.05em}
.msg-sig strong{color:var(--gold2);font-weight:600;display:block;margin-top:4px;font-size:13px}
.ap-stats{display:grid;grid-template-columns:repeat(4,1fr);gap:9px;margin-bottom:24px}
@media(max-width:460px){.ap-stats{grid-template-columns:repeat(2,1fr)}}
.ap-stat{background:var(--card);border:1px solid var(--gb);border-radius:11px;padding:14px;text-align:center}
.ap-stat-v{font-family:var(--ff-d);font-size:24px;font-weight:900;color:var(--gold2);line-height:1;margin-bottom:4px}
.ap-stat-l{font-size:10px;color:var(--mu);text-transform:uppercase;letter-spacing:.1em;line-height:1.4}
.ap-cta{display:flex;gap:10px;justify-content:center;flex-wrap:wrap}
.btn-outline-gold{padding:12px 24px;border-radius:10px;border:1px solid var(--gb2);background:transparent;color:var(--gold2);font-size:13px;font-weight:600;cursor:pointer;font-family:var(--ff-b);letter-spacing:.02em;transition:background .2s}
.btn-outline-gold:hover{background:rgba(201,153,26,.1)}

/* ══ DUEL SETUP ══ */
.setup-w{padding:22px 20px}
.setup-ttl{font-family:var(--ff-d);font-size:23px;font-weight:900;color:var(--wh);margin-bottom:4px}
.setup-sub{font-size:13px;color:var(--mu);margin-bottom:18px}
.duel-vs{display:grid;grid-template-columns:1fr 36px 1fr;align-items:start;gap:9px;margin-bottom:16px}
@media(max-width:400px){.duel-vs{grid-template-columns:1fr;gap:8px}.vs-mid{display:none}}
.plyr{background:var(--card);border:1px solid var(--gb);border-radius:12px;padding:14px;text-align:center}
.plyr-lbl{font-size:9px;text-transform:uppercase;letter-spacing:.14em;color:var(--gold2);font-weight:700;margin-bottom:8px}
.plyr-av{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:15px;font-weight:800;margin:0 auto 8px}
.plyr-inp{width:100%;padding:8px 9px;border-radius:8px;border:1px solid rgba(255,255,255,.12);background:rgba(255,255,255,.06);color:var(--wh);font-size:13px;font-family:var(--ff-b);text-align:center;outline:none;transition:border-color .2s}
.plyr-inp:focus{border-color:var(--gb2)}
.vs-mid{width:36px;height:36px;border-radius:50%;border:1px solid var(--gb);display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:800;color:var(--gold);background:var(--card);margin-top:26px}
.pack-chosen{background:var(--card);border:1px solid var(--gb);border-radius:11px;padding:13px;margin-bottom:13px}
.pack-tag{padding:8px 12px;border-radius:8px;border:1px solid var(--gb);background:var(--gp);font-size:12px;color:var(--gold2);font-weight:600;text-align:left}

/* ══ INTER SETUP ══ */
.inter-w{padding:22px 20px}
.nat-g{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin:13px 0}
@media(max-width:420px){.nat-g{grid-template-columns:repeat(2,1fr)}}
.nat{background:var(--card);border:1px solid var(--gb);border-radius:10px;padding:11px 6px;text-align:center;cursor:pointer;transition:all .2s}
.nat:hover{border-color:var(--gb2);background:var(--card2)}.nat.sel{border-color:var(--gold);background:var(--gp)}
.nat-f{font-size:22px;display:block;margin-bottom:4px}.nat-n{font-size:10px;font-weight:600;color:var(--wh)}
.lb-list{display:flex;flex-direction:column;gap:7px;margin:13px 0}
.lb-r{display:flex;align-items:center;gap:10px;padding:10px 12px;border-radius:10px;border:1px solid rgba(255,255,255,.05);background:rgba(0,43,92,.5)}
.lb-r.r1{border-color:rgba(201,153,26,.45);background:rgba(201,153,26,.07)}.lb-r.r3{border-color:rgba(201,153,26,.2)}
.lb-rn{font-size:13px;font-weight:800;min-width:20px;text-align:center;color:var(--mu)}.lb-rn.g{color:var(--gold)}
.lb-flg{font-size:18px;flex-shrink:0}.lb-inf{flex:1}
.lb-inf b{font-size:13px;font-weight:700;color:var(--wh);display:block}.lb-inf span{font-size:11px;color:var(--mu)}
.lb-sc{font-size:15px;font-weight:800;color:var(--gold2)}
.btn-tournament{padding:12px 26px;border-radius:11px;background:linear-gradient(135deg,var(--bceao3),#1A5FAF);border:1px solid rgba(107,158,255,.3);color:var(--wh);font-size:14px;font-weight:700;cursor:pointer;font-family:var(--ff-d);letter-spacing:.03em;transition:opacity .2s}
.btn-tournament:hover{opacity:.88}

/* ══ QUIZ ══ */
.qz-topbar{display:flex;align-items:center;justify-content:space-between;padding:12px 20px;border-bottom:1px solid var(--gb);background:rgba(0,20,50,.95)}
.qz-tl{flex:1}.qz-ml{font-size:10px;text-transform:uppercase;letter-spacing:.14em;color:var(--gold2);font-weight:700}
.qz-pl{font-size:12px;color:var(--mu)}
.qz-pills{display:flex;gap:3px;margin-top:4px}
.qpill{width:17px;height:3px;border-radius:2px;background:rgba(255,255,255,.1);transition:background .3s}
.qpill.done{background:var(--gold)}.qpill.cur{background:var(--gold3)}
.timer-ring{position:relative;width:50px;height:50px;flex-shrink:0}
.timer-ring svg{width:100%;height:100%;transform:rotate(-90deg)}
.t-lbl{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-size:15px;font-weight:800;transition:color .3s}
.t-lbl.warn{color:#FF6B6B}.t-lbl.bonus-zone{color:var(--ok)}
.duel-bar{display:grid;grid-template-columns:1fr auto 1fr;align-items:center;padding:9px 20px;border-bottom:1px solid rgba(255,255,255,.05);background:rgba(0,30,70,.5)}
.dp{display:flex;align-items:center;gap:8px}.dp.right{flex-direction:row-reverse;text-align:right}
.dp-nm{font-size:12px;font-weight:700;color:var(--wh)}.dp-sc{font-size:18px;font-weight:800;color:var(--gold2)}.dp-vs{font-size:12px;font-weight:700;color:var(--mu)}
.qbody{padding:20px}
.q-meta{display:flex;align-items:center;justify-content:space-between;margin-bottom:9px;flex-wrap:wrap;gap:5px}
.q-num{font-size:11px;text-transform:uppercase;letter-spacing:.1em;color:var(--gold2);font-weight:700}
.bonus-badge{font-size:9px;font-weight:700;padding:3px 9px;border-radius:5px;background:rgba(30,200,122,.1);color:var(--ok);border:1px solid rgba(30,200,122,.25)}
.q-text{font-family:var(--ff-d);font-size:clamp(15px,3.5vw,19px);font-weight:700;line-height:1.42;color:var(--wh);margin-bottom:6px}
.q-hint{font-size:11px;color:var(--mu);display:flex;align-items:center;gap:5px;margin-bottom:5px;font-style:italic}
.hdot{width:4px;height:4px;border-radius:50%;background:var(--gold);flex-shrink:0}
.q-ref{font-size:10px;color:var(--ref);margin-bottom:13px;display:flex;align-items:center;gap:4px;letter-spacing:.02em}
.opts{display:flex;flex-direction:column;gap:8px;margin-bottom:13px}
.opt{padding:12px 15px;border-radius:10px;border:1px solid rgba(255,255,255,.08);background:rgba(0,43,92,.4);color:var(--wh);font-size:13px;font-family:var(--ff-b);cursor:pointer;text-align:left;line-height:1.5;transition:all .2s}
.opt:hover:not(:disabled){border-color:var(--gb2);background:rgba(201,153,26,.07);transform:translateX(3px)}
.opt.ok{border-color:var(--ok);background:rgba(30,200,122,.07);color:#6EEBB0;transform:translateX(0)}
.opt.er{border-color:var(--er);background:rgba(224,64,64,.07);color:#FF8080;transform:translateX(0)}
.opt:disabled{cursor:default;transform:translateX(0)}
.fb{padding:13px 15px;border-radius:10px;border-left:3px solid var(--ok);background:rgba(30,200,122,.055);font-size:13px;color:var(--mu);line-height:1.65;margin-bottom:13px;display:none;animation:fbSl .25s ease}
@keyframes fbSl{from{opacity:0;transform:translateY(-4px)}to{opacity:1;transform:translateY(0)}}
.fb.er{border-color:var(--er);background:rgba(224,64,64,.055)}.fb.show{display:block}
.fb strong{color:var(--wh);display:block;margin-bottom:3px}
.fb-ref{font-size:10px;color:var(--ref);margin-top:5px;letter-spacing:.03em}
.pts-flash{text-align:right;font-size:12px;font-weight:700;color:var(--ok);margin-bottom:8px;display:none;animation:ptsPop .3s ease}
@keyframes ptsPop{0%{transform:scale(.8)}60%{transform:scale(1.1)}100%{transform:scale(1)}}
.pts-flash.show{display:block}
.qfoot{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:8px}
.streak-row{display:flex;align-items:center;gap:6px;font-size:12px;color:var(--mu)}
.next-btn{padding:10px 22px;border-radius:10px;background:linear-gradient(135deg,var(--gold),var(--gold3));border:none;color:var(--bceao);font-size:13px;font-weight:700;cursor:pointer;font-family:var(--ff-d);display:none;letter-spacing:.02em}
.next-btn.show{display:block;animation:pfIn .25s ease}

/* ══ RESULTS ══ */
.res-w{padding:22px 20px}
.res-hero{text-align:center;padding:16px 0 18px;border-bottom:1px solid var(--gb);margin-bottom:16px}
.res-arc{width:90px;height:90px;margin:0 auto 13px;position:relative}
.res-arc svg{width:100%;height:100%;transform:rotate(-90deg)}
.arc-lbl{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.arc-big{font-family:var(--ff-d);font-size:22px;font-weight:900;color:var(--gold2)}
.arc-sm{font-size:10px;color:var(--mu)}
.res-ttl{font-family:var(--ff-d);font-size:20px;font-weight:900;margin-bottom:4px}
.res-sub{font-size:12px;color:var(--mu)}
.res-bdg{display:inline-block;margin-top:9px;padding:4px 14px;border-radius:20px;font-size:11px;font-weight:700;letter-spacing:.04em}
.stats-4{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:15px}
@media(max-width:380px){.stats-4{grid-template-columns:repeat(2,1fr)}}
.sc{background:var(--card);border:1px solid var(--gb);border-radius:10px;padding:11px;text-align:center}
.sc-v{font-family:var(--ff-d);font-size:19px;font-weight:900;color:var(--wh);line-height:1}
.sc-l{font-size:10px;color:var(--mu);margin-top:3px}
.res-cols{display:grid;grid-template-columns:1fr 1fr;gap:11px;margin-bottom:14px}
@media(max-width:480px){.res-cols{grid-template-columns:1fr}}
.rc{background:var(--card);border:1px solid var(--gb);border-radius:11px;padding:14px}
.col-t{font-size:10px;text-transform:uppercase;letter-spacing:.14em;color:var(--gold2);font-weight:700;margin-bottom:10px}
.lb-item{display:flex;align-items:center;gap:8px;padding:6px 0;border-bottom:1px solid rgba(255,255,255,.04)}
.lb-item:last-child{border:none}
.lb-rk{width:18px;font-size:11px;font-weight:800;color:var(--mu);text-align:center;flex-shrink:0}.lb-rk.g{color:var(--gold)}
.lb-av{width:25px;height:25px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:700;flex-shrink:0}
.lb-in{flex:1}.lb-in b{font-size:12px;font-weight:700;color:var(--wh);display:block}.lb-in span{font-size:10px;color:var(--mu)}
.lb-sc2{font-size:13px;font-weight:800;color:var(--gold2)}
.rv-row{padding:6px 0;border-bottom:1px solid rgba(255,255,255,.04);font-size:11px;color:var(--mu);line-height:1.5}
.rv-row:last-child{border:none}.rv-row b{color:var(--wh);display:block;margin-bottom:1px}
.rv-pass b::before{content:'✓ ';color:var(--ok)}.rv-fail b::before{content:'✗ ';color:var(--er)}
.rv-ref{font-size:10px;color:var(--ref)}
.exp-bar{display:flex;gap:8px;justify-content:center;flex-wrap:wrap}
.exp-btn{padding:9px 15px;border-radius:9px;border:1px solid var(--gb);background:transparent;color:var(--gold2);font-size:12px;font-weight:600;cursor:pointer;font-family:var(--ff-b);transition:background .2s}
.exp-btn:hover{background:rgba(201,153,26,.08)}
.replay-btn{padding:11px 24px;border-radius:10px;background:linear-gradient(135deg,var(--gold),var(--gold3));border:none;color:var(--bceao);font-size:13px;font-weight:700;cursor:pointer;font-family:var(--ff-d)}

/* ══ FOOTER ══ */
.app-footer{width:100%;max-width:780px;padding:16px 20px;border-top:1px solid var(--gb);display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:8px}
.footer-txt{font-size:11px;color:var(--mu);line-height:1.6}.footer-txt span{color:var(--gold2);font-weight:600}
.footer-bdgs{display:flex;gap:7px;flex-wrap:wrap}
.fbdg{padding:3px 9px;border-radius:12px;border:1px solid var(--gb);font-size:9px;color:var(--mu);letter-spacing:.06em;text-transform:uppercase}

/* ══ SOUND & VISUAL PACK ══ */
/* Floating music toggle */
#music-toggle{position:fixed;bottom:22px;right:22px;z-index:500;width:44px;height:44px;border-radius:50%;border:1.5px solid var(--gb2);background:rgba(0,43,92,0.92);display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:18px;transition:all .25s;box-shadow:0 4px 18px rgba(0,0,0,.4)}
#music-toggle:hover{background:rgba(201,153,26,.2);border-color:var(--gold);transform:scale(1.08)}
#music-toggle.playing{border-color:var(--gold);animation:mtPulse 2s ease infinite}
@keyframes mtPulse{0%,100%{box-shadow:0 0 0 0 rgba(201,153,26,.3)}50%{box-shadow:0 0 0 8px rgba(201,153,26,0)}}
/* Toast notification */
#toast{position:fixed;top:80px;right:16px;z-index:600;padding:10px 16px;border-radius:10px;border:1px solid var(--gb2);background:rgba(0,35,80,.97);font-size:12px;color:var(--wh);max-width:240px;line-height:1.5;transform:translateX(280px);transition:transform .35s cubic-bezier(.34,1.56,.64,1);pointer-events:none}
#toast.show{transform:translateX(0)}
#toast b{color:var(--gold2);display:block;margin-bottom:2px}
/* Badges panel */
#ph-badges .bdg-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:16px 0}
@media(max-width:480px){#ph-badges .bdg-grid{grid-template-columns:repeat(2,1fr)}}
.bdg-card{background:var(--card);border:1px solid var(--gb);border-radius:13px;padding:18px 12px;text-align:center;transition:all .25s;position:relative;overflow:hidden}
.bdg-card.unlocked{border-color:var(--gold);background:rgba(201,153,26,.08)}
.bdg-card.unlocked::before{content:"";position:absolute;inset:0;background:radial-gradient(ellipse at top,rgba(201,153,26,.07),transparent 70%);pointer-events:none}
.bdg-card.locked{opacity:.45;filter:grayscale(.8)}
.bdg-icon{font-size:28px;margin-bottom:8px;display:block;transition:transform .3s}
.bdg-card.unlocked:hover .bdg-icon{transform:scale(1.15) rotate(-5deg)}
.bdg-name{font-family:var(--ff-d);font-size:13px;font-weight:700;color:var(--wh);margin-bottom:3px}
.bdg-desc{font-size:10px;color:var(--mu);line-height:1.4}
.bdg-star{position:absolute;top:9px;right:9px;font-size:11px;color:var(--gold3)}
.bdg-locked-lbl{font-size:9px;color:var(--mu);text-transform:uppercase;letter-spacing:.1em;margin-top:6px}
/* Victory fanfare overlay */
#victory-overlay{position:fixed;inset:0;z-index:700;background:rgba(0,20,50,.92);display:flex;flex-direction:column;align-items:center;justify-content:center;opacity:0;pointer-events:none;transition:opacity .4s}
#victory-overlay.show{opacity:1;pointer-events:all}
.victory-inner{text-align:center;animation:victoryIn .5s cubic-bezier(.34,1.56,.64,1)}
@keyframes victoryIn{from{transform:scale(.7);opacity:0}to{transform:scale(1);opacity:1}}
.victory-trophy{font-size:72px;display:block;margin-bottom:16px;animation:trophySpin 1s ease .3s both}
@keyframes trophySpin{from{transform:rotateY(-90deg)}to{transform:rotateY(0)}}
.victory-title{font-family:var(--ff-d);font-size:32px;font-weight:900;color:var(--gold3);margin-bottom:8px;text-shadow:0 0 30px rgba(255,215,0,.4)}
.victory-sub{font-size:14px;color:var(--mu);margin-bottom:6px}
.victory-badge-earned{display:inline-block;margin:12px 0;padding:8px 20px;border-radius:20px;border:1px solid var(--gold);background:rgba(201,153,26,.15);font-size:13px;font-weight:700;color:var(--gold2);letter-spacing:.05em;animation:badgeShine 1.5s ease .8s both}
@keyframes badgeShine{0%{box-shadow:0 0 0 0 rgba(201,153,26,0)}50%{box-shadow:0 0 20px 4px rgba(201,153,26,.4)}100%{box-shadow:0 0 0 0 rgba(201,153,26,0)}}
.victory-stars{font-size:28px;letter-spacing:8px;margin:10px 0}
.btn-victory-close{padding:11px 28px;border-radius:10px;background:linear-gradient(135deg,var(--gold),var(--gold3));border:none;color:var(--bceao);font-size:14px;font-weight:700;cursor:pointer;font-family:var(--ff-d);margin-top:16px;letter-spacing:.03em}
/* Micro-animations on icons */
@keyframes iconPulse{0%,100%{transform:scale(1)}50%{transform:scale(1.12)}}
.pulse-anim{animation:iconPulse 2.5s ease infinite}
@keyframes shine{0%{left:-100%}100%{left:150%}}
/* Score counter animate */
@keyframes scoreUp{0%{transform:translateY(6px);opacity:0}100%{transform:translateY(0);opacity:1}}
.score-anim{animation:scoreUp .35s ease}
/* Pack selection pop */
@keyframes pkPop{0%{transform:scale(.96)}60%{transform:scale(1.03)}100%{transform:scale(1)}}
.pk-pop{animation:pkPop .25s ease}
/* Nav badge dot */
.nav-dot{position:absolute;top:-3px;right:-3px;width:8px;height:8px;border-radius:50%;background:var(--gold3);border:1.5px solid var(--bceao);animation:dotPop .4s cubic-bezier(.34,1.56,.64,1)}
@keyframes dotPop{from{transform:scale(0)}to{transform:scale(1)}}

/* ══ DISCLAIMER BANNER ══ */
#disclaimer-banner{background:#FFF3CD;color:#856404;border-bottom:2px solid #FFEEBA;padding:8px 16px;font-size:13px;text-align:center;position:sticky;top:0;z-index:200;font-family:var(--ff-b);line-height:1.5;font-weight:500}

/* ══ MODE SELECTION — état actif ══ */
/* !important justifié : surcharge le :hover et assure visibilité de la sélection active */
.mc.active{border-color:var(--gold) !important;background:rgba(201,153,26,.15) !important}
.mc.active::before{transform:scaleX(1) !important}

/* ══ ZONE RÉGLEMENTAIRE ══ */
.zone-bar{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:20px}
.zone-btn{display:flex;align-items:center;gap:10px;padding:11px 13px;border-radius:11px;border:1px solid var(--gb);background:var(--card);cursor:pointer;font-family:var(--ff-b);transition:all .2s;text-align:left;position:relative;color:var(--wh);width:100%}
.zone-btn:hover{border-color:var(--gb2);background:var(--card2)}
.zone-btn.active{border-color:var(--gold);background:rgba(201,153,26,.12)}
.zone-ico{font-size:20px;flex-shrink:0}
.zone-name{font-size:13px;font-weight:700;color:var(--wh);display:block}
.zone-sub{font-size:10px;color:var(--mu);display:block}
.zone-soon{position:absolute;top:7px;right:8px;font-size:9px;font-weight:700;padding:2px 7px;border-radius:4px;background:rgba(201,153,26,.18);color:var(--gold2);letter-spacing:.06em;text-transform:uppercase}

/* ══ QUOTA FREEMIUM ══ */
#quota-bar{margin:0 0 12px;padding:10px 12px;border-radius:10px;border:1px solid var(--gb);background:var(--card);display:none}
.quota-row{display:flex;align-items:center;justify-content:space-between;margin-bottom:5px}
.quota-txt{font-size:11px;color:var(--mu)}
.quota-lbl{font-size:10px;color:var(--gold2);font-weight:600;letter-spacing:.04em}
.quota-track{height:4px;background:rgba(255,255,255,.08);border-radius:2px;overflow:hidden}
#quota-fill{height:100%;background:var(--ok);transition:width .4s ease,background .3s;border-radius:2px;width:0%}

/* ══ OVERLAY MODAL (pseudo + quota) ══ */
.overlay-modal{position:fixed;inset:0;z-index:850;background:rgba(0,10,30,.9);display:flex;align-items:center;justify-content:center;padding:16px;opacity:0;pointer-events:none;transition:opacity .3s}
.overlay-modal.show{opacity:1;pointer-events:all}
.overlay-inner{background:linear-gradient(160deg,var(--bceao2),rgba(0,30,70,.98));border:1px solid var(--gb2);border-radius:18px;padding:28px 22px;width:100%;max-width:420px;text-align:center;animation:pfIn .3s ease}
.overlay-icon{font-size:44px;margin-bottom:12px;display:block}
.overlay-title{font-family:var(--ff-d);font-size:21px;font-weight:900;color:var(--wh);margin-bottom:6px}
.overlay-sub{font-size:13px;color:var(--mu);margin-bottom:18px;line-height:1.6}
.pseudo-inp{width:100%;padding:11px 14px;border-radius:10px;border:1px solid var(--gb2);background:rgba(255,255,255,.06);color:var(--wh);font-size:15px;font-family:var(--ff-b);text-align:center;outline:none;transition:border-color .2s;margin-bottom:4px}
.pseudo-inp:focus{border-color:var(--gold)}
.pseudo-inp::placeholder{color:rgba(245,243,238,.3)}

/* ══ OPTIONS DE PAIEMENT (quota modal) ══ */
.pay-opts{display:flex;flex-direction:column;gap:9px;margin:4px 0;text-align:left}
.pay-opt{background:rgba(0,43,92,.55);border:1px solid var(--gb);border-radius:12px;padding:13px 14px}
.pay-opt-head{display:flex;align-items:center;gap:10px;margin-bottom:4px}
.pay-ico{font-size:20px;flex-shrink:0}
.pay-opt-head b{font-size:13px;font-weight:700;color:var(--wh);display:block;line-height:1.2}
.pay-opt-head span{font-size:10px;color:var(--mu)}
.pay-price{font-family:var(--ff-d);font-size:18px;font-weight:900;color:var(--gold2);margin-bottom:8px}
.btn-pay{width:100%;padding:9px;border-radius:9px;border:none;font-size:12px;font-weight:700;cursor:pointer;font-family:var(--ff-b);transition:opacity .2s;letter-spacing:.02em}
.btn-pay:hover{opacity:.85}
.btn-pay-free{background:linear-gradient(135deg,var(--ok),#17A066);color:#fff}
.btn-pay-pro{background:linear-gradient(135deg,#3B82F6,#1D4ED8);color:#fff}
.btn-pay-inst{background:linear-gradient(135deg,#7C3AED,#5B21B6);color:#fff}

/* ══ PACKS CEMAC ══ */
.pk.locked{opacity:1;cursor:pointer}
/* .pk.locked déverrouillé — tous les packs accessibles */
/* !important justifié : empêche tout état hover sur les packs verrouillés */
.locked-lbl{color:var(--gold2) !important} /* déverrouillé */
/* Style packs CEMAC actifs */
.pk.cemac-pk{border-color:rgba(45,106,79,.45);background:rgba(45,106,79,.12)}
.pk.cemac-pk:hover{border-color:rgba(45,106,79,.75);background:rgba(45,106,79,.22)}
.pk.cemac-pk.sel{border-color:#2D6A4F;background:rgba(45,106,79,.25);box-shadow:inset 0 0 0 1px rgba(45,106,79,.35)}
.pk-num.cemac-c{color:#5CB884;font-family:var(--ff-d)}
.pk-cnt.cemac-cnt{color:#5CB884}
.cemac-badge{display:inline-block;padding:2px 7px;border-radius:4px;font-size:8px;font-weight:700;letter-spacing:.07em;background:rgba(45,106,79,.25);color:#5CB884;border:1px solid rgba(45,106,79,.35);text-transform:uppercase;margin-bottom:3px}
/* ══ FREEMIUM — SECTION PREMIUM ══ */
.premium-sep{text-align:center;margin:40px 0 20px;padding:0 12px}
.premium-sep h2{font-size:20px;color:var(--wh);font-weight:800;font-family:var(--ff-d);letter-spacing:.02em}
.premium-sep p{color:var(--mu);font-size:13px;max-width:480px;margin:8px auto 0;line-height:1.5}
.premium-pay-badges{display:flex;gap:10px;justify-content:center;margin-top:14px;flex-wrap:wrap}
.ppb{padding:4px 14px;border-radius:12px;font-size:11px;font-weight:700;letter-spacing:.04em}
.ppb-om{background:#F5A623;color:#fff}
.ppb-wave{background:#00B4D8;color:#fff}
.ppb-fm{background:#2ECC71;color:#fff}
.packs-g-premium{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-bottom:10px}
@media(min-width:520px){.packs-g-premium{grid-template-columns:repeat(4,1fr)}}
.pk.premium-pk{border:2px dashed rgba(255,255,255,.25);cursor:pointer;position:relative;opacity:.88;transition:transform .2s,box-shadow .2s,opacity .2s}
.pk.premium-pk:hover{transform:scale(1.03);box-shadow:0 4px 22px rgba(0,0,0,.22);opacity:1}
.pk-prem-overlay{display:none} /* verrous masqués — accès gratuit */
.pk-prem-inner{position:relative;z-index:1;width:100%}
.prem-badge{display:inline-block;padding:2px 7px;border-radius:4px;font-size:8px;font-weight:700;letter-spacing:.07em;text-transform:uppercase;margin-bottom:4px;color:#fff}
.pk-prem-icon{font-size:22px;margin:2px 0 4px}
.pk-prem-lbl{font-size:11px;font-weight:600;color:var(--wh);line-height:1.3;margin-bottom:4px}
.pk-prem-sub{font-size:10px;color:var(--mu);line-height:1.35}
.pk-prem-cnt{font-size:10px;color:rgba(255,255,255,.4);margin-top:4px}
.premium-gold-banner{background:linear-gradient(135deg,#C9991A,#F5C518);padding:20px;border-radius:16px;text-align:center;margin:24px 0 8px}
.pgb-title{font-size:17px;font-weight:800;color:#1D3557;font-family:var(--ff-d)}
.pgb-sub{font-size:13px;color:#333;margin:5px 0}
.pgb-price{font-size:12px;color:#555;margin-top:3px}

/* ══ CORRECTION 1 — .pk.bourse.sel (bloc tronqué complété) ══ */
.pk.bourse.sel{
  border-color:rgba(107,158,255,.55);
  background:rgba(107,158,255,.22);
  box-shadow:inset 0 0 0 1px rgba(107,158,255,.4);
}

/* ══ CORRECTION 2 — Contraste amélioré header ══ */
.inst-text p{
  color:#DDE7F5;
  font-size:10px;
  letter-spacing:.08em;
  text-transform:uppercase;
}

/* ══ CORRECTION 3 — Bouton skip intro ══ */
.intro-skip{
  position:absolute;
  bottom:28px;
  right:28px;
  padding:7px 18px;
  border-radius:9px;
  border:1px solid var(--gb);
  background:transparent;
  color:var(--gold2);
  font-size:12px;
  font-weight:600;
  cursor:pointer;
  font-family:var(--ff-b);
  transition:background .2s;
  z-index:1000;
}
.intro-skip:hover{background:rgba(201,153,26,.09)}
.intro-skip:focus-visible{outline:2px solid var(--gold);outline-offset:3px}

/* ══ CORRECTION 4 — Focus visible global (accessibilité WCAG 2.1) ══ */
:focus-visible{
  outline:2px solid var(--gold);
  outline-offset:3px;
}

/* ══ CORRECTION 5 — Réduction animations (prefers-reduced-motion) ══ */
@media(prefers-reduced-motion:reduce){
  *,*::before,*::after{
    animation-duration:.01ms !important;
    animation-iteration-count:1 !important;
    transition-duration:.01ms !important;
  }
}

/* ══ CORRECTION 6 — Scrollbar personnalisée ══ */
.scroll-inner::-webkit-scrollbar{width:4px}
.scroll-inner::-webkit-scrollbar-track{background:rgba(0,43,92,.4)}
.scroll-inner::-webkit-scrollbar-thumb{background:var(--gb2);border-radius:2px}
@keyframes slideUp{from{opacity:0;transform:translateX(-50%) translateY(30px)}to{opacity:1;transform:translateX(-50%) translateY(0)}}
/* ══ TOP SCOREURS WIDGET ══ */
#top-scores-widget {
  position:fixed;bottom:80px;right:0;
  width:min(240px,80vw);
  background:linear-gradient(180deg,rgba(0,20,55,.97) 0%,rgba(0,15,40,.99) 100%);
  border:1px solid rgba(201,153,26,.3);border-right:none;
  border-radius:10px 0 0 10px;
  z-index:100;
  transform:translateX(calc(100% - 34px));
  transition:transform .35s cubic-bezier(.34,1.3,.64,1);
  box-shadow:-4px 0 20px rgba(0,0,0,.4);
  overflow:hidden;
}
#top-scores-widget.open { transform:translateX(0); }
#tsw-tab {
  position:absolute;left:0;top:50%;transform:translateY(-50%);
  width:34px;height:80px;
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;
  cursor:pointer;
  background:linear-gradient(180deg,rgba(201,153,26,.15),rgba(201,153,26,.08));
  border-right:1px solid rgba(201,153,26,.2);
}
#tsw-tab-icon { font-size:1rem; }
#tsw-tab-lbl {
  font-size:.42rem;color:rgba(201,153,26,.7);
  letter-spacing:.1em;text-transform:uppercase;
  writing-mode:vertical-rl;text-orientation:mixed;
}
#tsw-body { padding:10px 10px 10px 44px; }
#tsw-title {
  font-family:'Playfair Display',serif;
  font-size:.7rem;color:rgba(255,215,0,.8);
  letter-spacing:.1em;text-transform:uppercase;
  margin-bottom:8px;padding-bottom:6px;
  border-bottom:1px solid rgba(201,153,26,.15);
  display:flex;align-items:center;gap:6px;
}
#tsw-title span { font-size:.9rem; }
.tsw-row {
  display:flex;align-items:center;gap:7px;
  padding:5px 0;border-bottom:1px solid rgba(255,255,255,.04);
}
.tsw-row:last-child { border:none; }
.tsw-rank {
  width:18px;height:18px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:.6rem;font-weight:800;flex-shrink:0;
}
.tsw-rank.r1 { background:rgba(255,215,0,.25);color:#FFD700; }
.tsw-rank.r2 { background:rgba(180,180,180,.18);color:#C0C0C0; }
.tsw-rank.r3 { background:rgba(205,127,50,.18);color:#CD7F32; }
.tsw-rank.rx { background:rgba(255,255,255,.06);color:rgba(255,255,255,.35); }
.tsw-av {
  width:22px;height:22px;border-radius:50%;
  background:rgba(0,43,92,.6);border:1px solid rgba(201,153,26,.2);
  display:flex;align-items:center;justify-content:center;
  font-size:.55rem;font-weight:700;color:rgba(255,215,0,.8);
  flex-shrink:0;
}
.tsw-info { flex:1;min-width:0; }
.tsw-name { font-size:.65rem;font-weight:700;color:rgba(245,243,238,.9);white-space:nowrap;overflow:hidden;text-overflow:ellipsis; }
.tsw-pack { font-size:.5rem;color:rgba(255,255,255,.35);white-space:nowrap;overflow:hidden;text-overflow:ellipsis; }
.tsw-score { font-size:.65rem;font-weight:800;color:#FFD700;flex-shrink:0;font-family:'Playfair Display',serif; }
#tsw-empty { font-size:.65rem;color:rgba(255,255,255,.3);text-align:center;padding:10px 0; }
#tsw-refresh {
  margin-top:8px;width:100%;padding:5px;
  background:rgba(201,153,26,.1);border:1px solid rgba(201,153,26,.2);
  color:rgba(255,215,0,.6);font-size:.6rem;letter-spacing:.1em;
  cursor:pointer;border-radius:4px;font-family:inherit;transition:all .2s;
}
#tsw-refresh:hover { background:rgba(201,153,26,.2);color:#FFD700; }


/* ══ TOP SCORES WIDGET ══ */
.top-scores-widget{
  margin:12px 0 6px;
  background:rgba(0,20,55,.6);
  border:1px solid rgba(201,153,26,.18);
  border-radius:10px;
  overflow:hidden;
  backdrop-filter:blur(6px);
}
.tsw-header{
  display:flex;align-items:center;justify-content:space-between;
  padding:8px 12px 6px;
  border-bottom:1px solid rgba(201,153,26,.12);
}
.tsw-title{
  font-size:11px;font-weight:700;color:var(--gold2);
  letter-spacing:.08em;text-transform:uppercase;
  display:flex;align-items:center;gap:6px;
}
.tsw-live{
  width:6px;height:6px;border-radius:50%;background:#1EC87A;
  animation:livePulse 1.5s ease-in-out infinite;display:inline-block;
}
@keyframes livePulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.4;transform:scale(.7)}}
.tsw-zone{font-size:9px;color:rgba(201,153,26,.45);letter-spacing:.1em}
.tsw-list{padding:4px 0}
.tsw-row{
  display:flex;align-items:center;gap:8px;
  padding:5px 12px;
  transition:background .2s;
}
.tsw-row:hover{background:rgba(201,153,26,.05)}
.tsw-rank{
  width:18px;height:18px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:9px;font-weight:800;flex-shrink:0;
}
.tsw-rank.r1{background:linear-gradient(135deg,#FFD700,#C9991A);color:#1D2B40}
.tsw-rank.r2{background:linear-gradient(135deg,#C0C0C0,#A0A0A0);color:#1D2B40}
.tsw-rank.r3{background:linear-gradient(135deg,#CD7F32,#A05C20);color:#fff}
.tsw-rank.rn{background:rgba(255,255,255,.07);color:rgba(255,255,255,.45);font-size:8px}
.tsw-av{
  width:22px;height:22px;border-radius:50%;
  background:rgba(201,153,26,.15);
  display:flex;align-items:center;justify-content:center;
  font-size:9px;font-weight:700;color:var(--gold2);flex-shrink:0;
  border:1px solid rgba(201,153,26,.2);
}
.tsw-info{flex:1;min-width:0}
.tsw-name{font-size:11px;font-weight:600;color:var(--wh);
  white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.tsw-pack{font-size:9px;color:var(--mu);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.tsw-score{
  font-size:12px;font-weight:800;color:var(--gold2);
  font-family:var(--ff-d);flex-shrink:0;
}
.tsw-empty{
  text-align:center;padding:14px;
  font-size:11px;color:var(--mu);
}
.tsw-you{background:rgba(201,153,26,.06)!important;border-left:2px solid var(--gold2)}

/* ══════════════════════════════════════════════════════════
   MODULE : PACK SELECTOR — Tournoi multi-sélection (1–5 packs)
   Composant réutilisable · Props : zone, maxPacks, onSelect
══════════════════════════════════════════════════════════ */
.ps-wrapper{margin-bottom:18px}
.ps-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;flex-wrap:wrap;gap:6px}
.ps-title{font-family:var(--ff-d);font-size:15px;font-weight:800;color:var(--wh)}
.ps-counter{
  display:flex;align-items:center;gap:6px;
  padding:5px 12px;border-radius:20px;
  border:1px solid var(--gb);background:var(--card);
  font-size:11px;font-weight:700;color:var(--gold2);
}
.ps-counter .ps-cnt-val{
  font-size:16px;font-weight:900;color:var(--gold3);font-family:var(--ff-d);
  min-width:18px;text-align:center;
}
.ps-counter .ps-cnt-max{color:var(--mu);font-size:10px}
.ps-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
@media(max-width:380px){.ps-grid{grid-template-columns:1fr}}

/* Carte de pack sélectionnable */
.ps-card{
  border-radius:12px;border:2px solid var(--gb);background:var(--card);
  padding:11px 12px;cursor:pointer;transition:all .22s;
  position:relative;overflow:hidden;
  display:flex;flex-direction:column;gap:5px;
}
.ps-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,var(--gold),var(--gold3));
  transform:scaleX(0);transform-origin:left;transition:transform .25s;
}
.ps-card:hover{border-color:var(--gb2);background:var(--card2)}
.ps-card:hover::before{transform:scaleX(1)}
.ps-card.ps-selected{
  border-color:var(--gold);background:rgba(201,153,26,.16);
}
.ps-card.ps-selected::before{transform:scaleX(1)}
.ps-card.ps-disabled{
  opacity:.38;cursor:not-allowed;filter:grayscale(.5);
}
.ps-card.ps-disabled:hover{border-color:var(--gb);background:var(--card)}
.ps-card.ps-cemac-card::before{background:linear-gradient(90deg,#4DA8FF,#6B9EFF)}
.ps-card.ps-cemac-card.ps-selected{border-color:#6B9EFF;background:rgba(107,158,255,.13)}

/* Éléments de la carte pack */
.ps-card-top{display:flex;align-items:center;gap:8px}
.ps-icon{
  width:34px;height:34px;border-radius:8px;flex-shrink:0;
  display:flex;align-items:center;justify-content:center;
  font-size:17px;background:rgba(201,153,26,.1);border:1px solid rgba(201,153,26,.2);
}
.ps-cemac-card .ps-icon{background:rgba(107,158,255,.1);border-color:rgba(107,158,255,.2)}
.ps-num{
  font-family:var(--ff-d);font-size:12px;font-weight:900;
  color:var(--gold2);letter-spacing:.04em;
}
.ps-cemac-card .ps-num{color:#8BB8FF}
.ps-name{font-size:12px;font-weight:600;color:var(--wh);line-height:1.35;flex:1}
.ps-theme{
  font-size:9px;font-weight:700;letter-spacing:.08em;
  color:var(--mu);text-transform:uppercase;
  padding:2px 6px;border-radius:4px;
  background:rgba(255,255,255,.05);
  display:inline-block;width:fit-content;
}
.ps-qcount{font-size:10px;color:var(--mu);margin-top:1px}
.ps-check{
  position:absolute;top:7px;right:8px;
  width:18px;height:18px;border-radius:50%;
  background:var(--gold);border:none;
  display:flex;align-items:center;justify-content:center;
  font-size:10px;color:#000;font-weight:900;
  opacity:0;transform:scale(0);transition:all .18s;
}
.ps-selected .ps-check{opacity:1;transform:scale(1)}
.ps-cemac-card.ps-selected .ps-check{background:#6B9EFF}

/* Message limite atteinte */
.ps-limit-msg{
  text-align:center;padding:8px 12px;border-radius:8px;
  background:rgba(224,64,64,.1);border:1px solid rgba(224,64,64,.25);
  color:#FF9090;font-size:11px;font-weight:600;
  display:none;margin-top:8px;
}
.ps-limit-msg.visible{display:block;animation:pfIn .2s ease}

/* Barre de sélection résumé */
.ps-selection-bar{
  margin-top:10px;padding:10px 14px;border-radius:10px;
  background:rgba(201,153,26,.07);border:1px solid rgba(201,153,26,.2);
  display:flex;align-items:center;gap:8px;flex-wrap:wrap;
}
.ps-sel-label{font-size:11px;color:var(--mu);font-weight:600;flex-shrink:0}
.ps-sel-tags{display:flex;flex-wrap:wrap;gap:5px;flex:1}
.ps-sel-tag{
  padding:3px 9px;border-radius:12px;
  background:rgba(201,153,26,.18);border:1px solid rgba(201,153,26,.35);
  color:var(--gold2);font-size:10px;font-weight:700;
  display:flex;align-items:center;gap:4px;
}
.ps-sel-tag .ps-tag-rm{
  cursor:pointer;color:var(--mu);font-size:10px;
  padding:0 2px;border-radius:2px;
  transition:color .15s;
}
.ps-sel-tag .ps-tag-rm:hover{color:var(--er)}
.ps-empty-sel{color:var(--mu);font-size:11px;font-style:italic}

/* ══════════════════════════════════════════════════════════
   MODULE : DUEL CHAT — Composant temps réel (WebSocket-ready)
   Chat contextuel duel + Salon tournoi
══════════════════════════════════════════════════════════ */
.chat-panel{
  position:fixed;bottom:0;right:0;z-index:200;
  width:100%;max-width:340px;
  background:rgba(0,18,48,.97);
  border-top:2px solid var(--gb);
  border-left:1px solid var(--gb);
  border-radius:14px 14px 0 0;
  display:flex;flex-direction:column;
  transform:translateY(calc(100% - 44px));
  transition:transform .3s cubic-bezier(.4,0,.2,1);
  box-shadow:0 -4px 30px rgba(0,0,0,.5);
  max-height:480px;
}
.chat-panel.chat-open{transform:translateY(0)}
@media(max-width:400px){.chat-panel{max-width:100%;border-radius:14px 14px 0 0;border-left:none}}

/* Header du chat */
.chat-header{
  display:flex;align-items:center;justify-content:space-between;
  padding:10px 14px;cursor:pointer;border-bottom:1px solid rgba(255,255,255,.06);
  flex-shrink:0;user-select:none;
}
.chat-header-left{display:flex;align-items:center;gap:8px}
.chat-mode-badge{
  font-size:9px;font-weight:800;letter-spacing:.1em;
  padding:2px 7px;border-radius:4px;
  background:rgba(224,64,64,.18);border:1px solid rgba(224,64,64,.3);color:#FF9090;
}
.chat-mode-badge.lounge{background:rgba(107,158,255,.15);border-color:rgba(107,158,255,.25);color:#8BB8FF}
.chat-title{font-size:13px;font-weight:700;color:var(--wh)}
.chat-unread{
  width:18px;height:18px;border-radius:50%;
  background:var(--er);color:#fff;
  font-size:9px;font-weight:800;
  display:flex;align-items:center;justify-content:center;
  display:none;
}
.chat-unread.has-unread{display:flex;animation:pfIn .2s ease}
.chat-toggle-icon{color:var(--mu);font-size:14px;transition:transform .3s}
.chat-open .chat-toggle-icon{transform:rotate(180deg)}
.chat-live-dot{
  width:7px;height:7px;border-radius:50%;background:var(--ok);
  animation:pulse-dot 2s ease infinite;
  box-shadow:0 0 0 0 rgba(30,200,122,.4);
}
@keyframes pulse-dot{
  0%,100%{box-shadow:0 0 0 0 rgba(30,200,122,.4)}
  50%{box-shadow:0 0 0 6px rgba(30,200,122,0)}
}

/* Onglets Duel / Salon */
.chat-tabs{
  display:flex;border-bottom:1px solid rgba(255,255,255,.06);flex-shrink:0;
}
.chat-tab{
  flex:1;padding:7px 0;font-size:11px;font-weight:700;
  color:var(--mu);cursor:pointer;text-align:center;
  border-bottom:2px solid transparent;transition:all .2s;
}
.chat-tab.active{color:var(--gold2);border-bottom-color:var(--gold)}
.chat-tab.tab-lounge.active{color:#8BB8FF;border-bottom-color:#6B9EFF}

/* Zone messages */
.chat-messages{
  flex:1;overflow-y:auto;padding:10px 12px;
  display:flex;flex-direction:column;gap:7px;
  min-height:160px;max-height:260px;
  scrollbar-width:thin;scrollbar-color:rgba(201,153,26,.2) transparent;
}
.chat-messages::-webkit-scrollbar{width:4px}
.chat-messages::-webkit-scrollbar-thumb{background:rgba(201,153,26,.2);border-radius:2px}

/* Bulles de message */
.chat-msg{display:flex;flex-direction:column;gap:2px;animation:pfIn .2s ease}
.chat-msg.own{align-items:flex-end}
.chat-msg-meta{
  display:flex;align-items:center;gap:5px;
  font-size:9px;color:var(--mu);
}
.chat-msg.own .chat-msg-meta{flex-direction:row-reverse}
.chat-msg-author{font-weight:700;color:var(--gold2)}
.chat-msg.own .chat-msg-author{color:#8BB8FF}
.chat-msg-author.moderator{color:#FF9090}
.chat-msg-author.moderator::after{content:'  ⚖';font-size:8px}
.chat-msg-time{color:var(--mu2);font-size:8px}
.chat-bubble{
  padding:7px 11px;border-radius:12px;
  max-width:82%;font-size:12px;line-height:1.45;
  word-break:break-word;
  background:rgba(0,55,120,.6);border:1px solid rgba(255,255,255,.07);
  color:var(--wh);
}
.chat-msg.own .chat-bubble{
  background:rgba(201,153,26,.18);border-color:rgba(201,153,26,.3);
}
.chat-bubble.private{
  background:rgba(107,158,255,.1);border:1px dashed rgba(107,158,255,.3);
  font-style:italic;
}
.chat-bubble.private::before{content:'🔒 ';font-style:normal;opacity:.7}
.chat-msg-deleted{
  font-size:10px;color:var(--mu2);font-style:italic;
  padding:4px 8px;
}

/* Réactions émojis */
.chat-reactions{display:flex;gap:4px;margin-top:2px}
.chat-reaction-btn{
  padding:2px 7px;border-radius:8px;
  background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.1);
  cursor:pointer;font-size:12px;transition:all .18s;
  display:flex;align-items:center;gap:3px;
}
.chat-reaction-btn:hover{background:rgba(255,255,255,.1);transform:scale(1.1)}
.chat-reaction-btn.reacted{background:rgba(201,153,26,.2);border-color:rgba(201,153,26,.35)}
.chat-reaction-count{font-size:9px;color:var(--mu);font-weight:700}

/* Barre de saisie */
.chat-input-area{
  padding:8px 10px;border-top:1px solid rgba(255,255,255,.06);
  display:flex;gap:6px;align-items:center;flex-shrink:0;
}
.chat-input{
  flex:1;background:rgba(0,55,120,.4);border:1px solid var(--gb);
  border-radius:20px;padding:7px 14px;
  color:var(--wh);font-size:12px;font-family:var(--ff-b);
  outline:none;transition:border-color .2s;
}
.chat-input:focus{border-color:var(--gold2)}
.chat-input::placeholder{color:var(--mu2)}
.chat-send-btn{
  width:34px;height:34px;border-radius:50%;border:none;
  background:linear-gradient(135deg,var(--gold),var(--gold3));
  color:#000;font-size:14px;cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  flex-shrink:0;transition:transform .15s,opacity .15s;
}
.chat-send-btn:hover{transform:scale(1.1)}
.chat-send-btn:disabled{opacity:.4;cursor:not-allowed;transform:none}

/* Private message toggle */
.chat-pm-toggle{
  padding:3px 8px;border-radius:8px;border:1px solid var(--gb);
  background:transparent;color:var(--mu);font-size:10px;cursor:pointer;
  transition:all .18s;flex-shrink:0;
}
.chat-pm-toggle.pm-active{background:rgba(107,158,255,.15);border-color:#6B9EFF;color:#8BB8FF}

/* Système modération */
.chat-mod-menu{
  position:absolute;right:10px;bottom:100%;
  background:rgba(0,18,48,.98);border:1px solid var(--gb);
  border-radius:10px;padding:6px 0;min-width:150px;
  box-shadow:0 4px 20px rgba(0,0,0,.5);z-index:300;
  display:none;
}
.chat-mod-menu.visible{display:block;animation:pfIn .15s ease}
.chat-mod-item{
  padding:7px 14px;font-size:11px;cursor:pointer;
  display:flex;align-items:center;gap:7px;
  transition:background .15s;color:var(--wh);
}
.chat-mod-item:hover{background:rgba(255,255,255,.07)}
.chat-mod-item.danger{color:#FF8080}
.chat-mod-item.danger:hover{background:rgba(224,64,64,.1)}

/* Toast discret in-chat */
.chat-system-msg{
  text-align:center;font-size:10px;color:var(--mu);
  padding:3px 8px;font-style:italic;
}

/* Bouton flottant d'accès chat */
.chat-fab{
  position:fixed;bottom:80px;right:14px;z-index:199;
  width:44px;height:44px;border-radius:50%;
  background:linear-gradient(135deg,rgba(0,55,120,.95),rgba(0,35,80,.95));
  border:2px solid var(--gb);
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;box-shadow:0 4px 16px rgba(0,0,0,.4);
  transition:all .2s;
}
.chat-fab:hover{transform:scale(1.08);border-color:var(--gold)}
.chat-fab-icon{font-size:20px}
.chat-fab-badge{
  position:absolute;top:-3px;right:-3px;
  width:16px;height:16px;border-radius:50%;
  background:var(--er);color:#fff;font-size:8px;font-weight:800;
  display:flex;align-items:center;justify-content:center;
  display:none;
}
.chat-fab-badge.visible{display:flex}

/* Screen Tournoi Lounge */
.lounge-header{
  padding:16px 20px 12px;
  border-bottom:1px solid var(--gb);
  background:linear-gradient(180deg,rgba(0,18,48,.98),var(--bceao));
}
.lounge-title{font-family:var(--ff-d);font-size:22px;font-weight:900;color:var(--wh)}
.lounge-sub{font-size:11px;color:var(--mu);margin-top:3px}
.lounge-meta{display:flex;gap:8px;margin-top:10px;flex-wrap:wrap}
.lounge-badge{
  padding:3px 10px;border-radius:12px;font-size:10px;font-weight:700;
  background:rgba(107,158,255,.12);border:1px solid rgba(107,158,255,.25);
  color:#8BB8FF;
}
.lounge-body{padding:14px 16px;display:flex;flex-direction:column;gap:14px}
.lounge-section-ttl{
  font-size:10px;font-weight:800;letter-spacing:.12em;
  color:var(--mu);text-transform:uppercase;margin-bottom:6px;
}

/* Participants Lounge */
.lounge-participants{display:flex;flex-direction:column;gap:6px}
.lounge-participant{
  display:flex;align-items:center;gap:10px;
  padding:8px 12px;border-radius:10px;
  background:var(--card);border:1px solid var(--gb);
}
.lp-av{
  width:32px;height:32px;border-radius:50%;
  background:rgba(201,153,26,.15);border:1px solid rgba(201,153,26,.25);
  display:flex;align-items:center;justify-content:center;
  font-size:12px;font-weight:800;color:var(--gold2);flex-shrink:0;
  font-family:var(--ff-d);
}
.lp-info{flex:1}
.lp-name{font-size:13px;font-weight:700;color:var(--wh)}
.lp-detail{font-size:10px;color:var(--mu);margin-top:1px}
.lp-status{
  font-size:9px;font-weight:700;padding:2px 7px;border-radius:8px;
}
.lp-status.online{background:rgba(30,200,122,.12);color:var(--ok)}
.lp-status.waiting{background:rgba(255,200,0,.1);color:#FFD700}
.lp-status.playing{background:rgba(224,64,64,.12);color:#FF8080}
.lp-role-mod{font-size:9px;color:#FF9090;font-weight:700;margin-left:4px}

  cursor:default !important;
  opacity:.55 !important;
  filter:grayscale(.3);
  position:relative;
}
.mc-soon-badge{
  position:absolute;top:6px;right:6px;
  background:rgba(255,200,0,.15);border:1px solid rgba(255,200,0,.3);
  color:rgba(255,200,0,.8);font-size:8px;font-weight:700;
  letter-spacing:.1em;padding:2px 7px;border-radius:3px;
}

/* ══ LANGUE BASCULE FR/EN ══ */
.lang-toggle{
  display:flex;align-items:center;gap:4px;
  padding:4px 10px;border-radius:16px;
  border:1px solid var(--gb);background:var(--card);
  cursor:pointer;transition:all .2s;
  font-size:11px;font-weight:700;color:var(--gold2);
  letter-spacing:.06em;
}
.lang-toggle:hover{border-color:var(--gb2);background:var(--card2)}
.lang-toggle .lang-flag{font-size:14px}
.lang-active{color:var(--gold3);border-color:var(--gold)}

/* ══ ZONE BLOCS UEMOA / CEMAC ══ */
.zones-dual{
  display:grid;grid-template-columns:1fr 1fr;gap:10px;
  margin-bottom:18px;
}
@media(max-width:400px){.zones-dual{grid-template-columns:1fr;gap:8px}}
.zone-block{
  border-radius:13px;border:2px solid var(--gb);background:var(--card);
  padding:14px 13px;cursor:pointer;transition:all .25s;
  text-align:center;position:relative;overflow:hidden;
}
.zone-block::before{
  content:'';position:absolute;top:0;left:0;right:0;height:3px;
  transform:scaleX(0);transform-origin:left;transition:transform .3s;
}
.zone-block.z-uemoa::before{background:linear-gradient(90deg,var(--gold),var(--gold3))}
.zone-block.z-cemac::before{background:linear-gradient(90deg,#4DA8FF,#6B9EFF)}
.zone-block:hover{border-color:var(--gb2);background:var(--card2)}
.zone-block:hover::before{transform:scaleX(1)}
.zone-block.active-zone{border-color:var(--gold);background:rgba(201,153,26,.13)}
.zone-block.active-zone.z-cemac{border-color:#6B9EFF;background:rgba(107,158,255,.1)}
.zone-block .zb-logo{
  width:48px;height:48px;border-radius:50%;border:2px solid var(--gold);
  display:flex;align-items:center;justify-content:center;
  font-size:13px;font-weight:800;color:var(--gold);
  background:rgba(201,153,26,.08);margin:0 auto 9px;
  font-family:var(--ff-d);
}
.zone-block.z-cemac .zb-logo{border-color:#6B9EFF;color:#8BB8FF;background:rgba(107,158,255,.08)}
.zone-block .zb-name{font-family:var(--ff-d);font-size:15px;font-weight:900;color:var(--wh);margin-bottom:3px}
.zone-block .zb-bank{font-size:10px;font-weight:700;color:var(--gold2);letter-spacing:.08em;margin-bottom:4px}
.zone-block.z-cemac .zb-bank{color:#8BB8FF}
.zone-block .zb-pays{font-size:10px;color:var(--mu);margin-bottom:6px}
.zone-block .zb-flags{font-size:14px;letter-spacing:1px}

/* ══ LOGOS RA (UEMOA · CEMAC · GLOBAL) ══ */
.ra-logo-badge{
  display:inline-flex;align-items:center;gap:7px;
  padding:5px 12px 5px 6px;border-radius:20px;
  border:1px solid var(--gb);background:var(--card);
  font-family:var(--ff-d);font-size:12px;font-weight:700;
  letter-spacing:.05em;
}
.ra-logo-circle{
  width:30px;height:30px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:11px;font-weight:900;font-family:var(--ff-d);
  border:1.5px solid currentColor;
}
.ra-logo-uemoa .ra-logo-circle{color:var(--gold2);background:rgba(201,153,26,.1)}
.ra-logo-cemac .ra-logo-circle{color:#8BB8FF;background:rgba(107,158,255,.1)}
.ra-logo-global .ra-logo-circle{color:var(--ok);background:rgba(30,200,122,.08)}
.ra-logo-uemoa .ra-logo-text{color:var(--gold2)}
.ra-logo-cemac .ra-logo-text{color:#8BB8FF}
.ra-logo-global .ra-logo-text{color:var(--ok)}

/* ══ MODE TOURNOI (FUTUR) ══ */
.mc.m-tournoi{position:relative}
.mc.m-tournoi::after{
  content:'2027';position:absolute;bottom:8px;right:8px;
  font-size:8px;font-weight:700;color:rgba(255,215,0,.5);
  letter-spacing:.1em;
}

/* ══ ZONE MINI BUTTONS (PackSelector switcher) ══ */
.zone-btn-mini{
  padding:5px 11px;border-radius:8px;
  border:1px solid var(--gb);background:var(--card);
  font-family:var(--ff-b);font-size:11px;font-weight:700;
  color:var(--mu);cursor:pointer;transition:all .2s;letter-spacing:.04em;
}
.zone-btn-mini:hover{border-color:var(--gb2);color:var(--wh);background:var(--card2)}
.zone-btn-mini.active{border-color:var(--gold);background:rgba(201,153,26,.14);color:var(--gold2)}
.zone-btn-mini[aria-pressed="true"]{border-color:var(--gold);background:rgba(201,153,26,.14);color:var(--gold2)}

/* ══ SOUND TOGGLE BUTTON ══ */
.sound-toggle-btn{
  display:flex;align-items:center;gap:8px;
  padding:9px 14px;border-radius:10px;
  border:1px solid var(--gb);background:var(--card);
  cursor:pointer;transition:all .2s;width:100%;
  font-family:var(--ff-b);font-size:12px;font-weight:600;
  color:var(--gold2);text-align:left;
}
.sound-toggle-btn:hover{border-color:var(--gb2);background:var(--card2)}
.sound-toggle-btn.snd-on{border-color:var(--ok);background:rgba(30,200,122,.07);color:var(--ok)}
.sound-toggle-btn.snd-off{border-color:var(--er);background:rgba(224,64,64,.06);color:#ff8888}
.sound-toggle-indicator{
  width:32px;height:18px;border-radius:9px;
  background:rgba(255,255,255,.1);border:1px solid var(--gb);
  position:relative;transition:background .25s;flex-shrink:0;
}
.sound-toggle-indicator::after{
  content:'';position:absolute;width:12px;height:12px;
  border-radius:50%;background:rgba(255,255,255,.3);
  top:2px;left:2px;transition:transform .25s,background .25s;
}
.snd-on .sound-toggle-indicator{background:rgba(30,200,122,.3);border-color:var(--ok)}
.snd-on .sound-toggle-indicator::after{transform:translateX(14px);background:var(--ok)}

</style>
</head>
<body>


<!-- ══ TOP SCOREURS WIDGET ══ -->
<div id="top-scores-widget">
  <div id="tsw-tab" onclick="tswToggle()">
    <div id="tsw-tab-icon">🏆</div>
    <div id="tsw-tab-lbl">Top 5</div>
  </div>
  <div id="tsw-body">
    <div id="tsw-title"><span>🏆</span> Top Scoreurs</div>
    <div id="tsw-list"></div>
    <button id="tsw-refresh" onclick="tswRender()">↻ Actualiser</button>
  </div>
</div>







<!-- ══ INTRO 5S ══ -->
<div id="intro"
  role="region"
  aria-label="Écran d'introduction"
  aria-live="polite">
  <div class="i-seal" aria-hidden="true"><span>R</span></div>
  <h1 class="i-title">REGUL<br><em>ARENA</em></h1>
  <p class="i-tag">Maîtrise de la réglementation bancaire UEMOA &amp; CEMAC</p>
  <div class="i-bar"
    role="progressbar"
    aria-valuemin="0"
    aria-valuemax="100"
    aria-label="Chargement en cours">
    <div class="i-fill"></div>
  </div>
  <p class="i-founder">Fondé par <b>Abdou NDAO</b> · BCEAO · BEAC · UMOA · COBAC · 2026</p>
  <!-- Bouton skip accessible (CORRECTION_2) -->
  <button
    class="intro-skip"
    onclick="skipIntro()"
    aria-label="Passer l'introduction">
    Passer →
  </button>
</div>

<!-- ══ DISCLAIMER — initiative privée, aucun lien institutionnel ══ -->
<div id="disclaimer-banner">⚠ Regul Arena est une initiative privée indépendante à vocation pédagogique. Elle n'a aucun lien institutionnel avec la BCEAO, la BEAC, l'UMOA, l'UEMOA, la COBAC ou la CEMAC.</div>

<!-- ══ MODAL PSEUDO — premier lancement ══ -->
<div id="pseudo-modal" class="overlay-modal">
  <div class="overlay-inner">
    <span class="overlay-icon">👤</span>
    <div class="overlay-title">Bienvenue sur REGUL ARENA</div>
    <div class="overlay-sub">Entre ton pseudo pour enregistrer tes scores localement et figurer dans le classement.</div>
    <input id="pseudo-input" class="pseudo-inp" placeholder="Ex : Kofi D., Fatou T…" maxlength="20"
      onkeydown="if(event.key==='Enter')setPseudo(this.value)"/>
    <button class="btn-launch" style="width:100%;margin-top:12px" onclick="setPseudo(document.getElementById('pseudo-input').value)">Confirmer →</button>
    <button class="btn-full" onclick="setPseudo('Joueur')">Continuer sans pseudo</button>
  </div>
</div>

<!-- ══ MODAL QUOTA FREEMIUM — 30 questions atteintes ══ -->
<div id="quota-modal" class="overlay-modal" style="display:none!important">
  <div class="overlay-inner">
    <span class="overlay-icon">🎯</span>
    <div class="overlay-title">30 questions atteintes</div>
    <div class="overlay-sub">Tu as épuisé ton quota gratuit. Choisis ta formule pour continuer :</div>
    <div class="pay-opts">
      <div class="pay-opt">
        <div class="pay-opt-head"><span class="pay-ico">🎓</span><div><b>Étudiant</b><span>Accès pédagogique gratuit</span></div></div>
        <div class="pay-price">Gratuit</div>
        <button class="btn-pay btn-pay-free" onclick="simulatePay('Étudiant')">Continuer gratuitement →</button>
      </div>
      <div class="pay-opt">
        <div class="pay-opt-head"><span class="pay-ico">💼</span><div><b>Professionnel</b><span>Accès individuel illimité</span></div></div>
        <div class="pay-price">500 F CFA<span style="font-size:11px;font-weight:400"> / accès</span></div>
        <button class="btn-pay btn-pay-pro" onclick="simulatePay('Professionnel')">Simuler le paiement →</button>
      </div>
      <div class="pay-opt">
        <div class="pay-opt-head"><span class="pay-ico">🏛</span><div><b>Institution</b><span>Abonnement équipe illimité</span></div></div>
        <div class="pay-price">10 000 F CFA<span style="font-size:11px;font-weight:400"> /mois</span></div>
        <button class="btn-pay btn-pay-inst" onclick="simulatePay('Institution')">Simuler l'abonnement →</button>
      </div>
    </div>
  </div>
</div>

<main id="app" aria-label="Contenu principal">
  <!-- ══ INSTITUTIONAL HEADER ══ -->
  <header class="inst-hdr" role="banner">
    <div class="inst-banner">
      <div class="inst-left">
        <div class="bceao-seal">RA</div>
        <div class="inst-text">
          <h2>REGUL ARENA</h2>
          <p>Maîtrise de la réglementation bancaire UEMOA &amp; CEMAC · Initiative pédagogique indépendante 2026</p>
        </div>
      </div>
      <div class="inst-right">
        <button class="lang-toggle" id="lang-toggle-btn" onclick="toggleLang()" title="Switch language / Changer de langue">
          <span class="lang-flag" id="lang-flag">🇫🇷</span>
          <span id="lang-code">FR</span>
        </button>
        <div class="score-pill" id="total-chip" role="status" aria-live="polite" aria-label="Score actuel">0 pts</div>
        <div class="user-pill" id="user-pill" aria-label="Utilisateur connecté"><div class="uav" id="user-av">?</div><span id="user-pseudo-display">—</span></div>
      </div>
    </div>
    <nav class="nav-bar" aria-label="Navigation principale">
      <div class="logo-area">
        <div class="logo-mk" role="img" aria-label="Logo REGUL ARENA">
          <svg viewBox="0 0 100 100" width="100%" height="100%" role="img" aria-hidden="true">
            <circle cx="50" cy="50" r="44" fill="none" stroke="#E8B520" stroke-width="3"/>
            <circle cx="50" cy="50" r="37" fill="none" stroke="#C9991A" stroke-width="0.6" opacity="0.55"/>
            <text x="50" y="62" text-anchor="middle" style="font-family:'Playfair Display',Georgia,serif;font-size:34px;font-weight:900;letter-spacing:-0.02em" fill="#E8B520">RA</text>
            <g fill="#C9991A">
              <circle cx="50" cy="10" r="1.6"/>
              <circle cx="78.28" cy="21.72" r="1.6"/>
              <circle cx="90" cy="50" r="1.6"/>
              <circle cx="78.28" cy="78.28" r="1.6"/>
              <circle cx="50" cy="90" r="1.6"/>
              <circle cx="21.72" cy="78.28" r="1.6"/>
              <circle cx="10" cy="50" r="1.6"/>
              <circle cx="21.72" cy="21.72" r="1.6"/>
            </g>
          </svg>
        </div>
        <div>
          <div class="logo-nm">REGUL ARENA</div>
          <span class="logo-sb" id="logo-subtitle-text">Réglementation bancaire UEMOA &amp; CEMAC</span>
        </div>
      </div>
      <div class="nav-btns">
        <button class="btn-nav active" id="nav-home" onclick="goHome()" data-i18n="nav.home">Accueil</button>
        <button class="btn-nav" id="nav-lb" onclick="goLeaderboard()" data-i18n="nav.ranking">🏆 Classement</button>
        <button class="btn-nav" id="nav-ap" onclick="goApropos()" data-i18n="nav.about">À propos</button>
        <button class="btn-nav" id="nav-arb" onclick="goArbitre()" data-i18n="nav.referee">Arbitre</button>
        <button class="btn-nav" id="nav-bdg" onclick="goBadges()" style="position:relative" data-i18n="nav.badges">Badges</button>
      </div>
    </nav>
  </header>

  <!-- ══ HOME ══ -->
  <div class="ph on" id="ph-home">
    <div class="home">
      <div class="hero">
        <div class="hero-stripe"></div>
        <div class="hero-eyebrow" data-i18n="hero.eyebrow">Quiz Réglementation bancaire UEMOA &amp; CEMAC · 2026</div>
        <div class="hero-title" data-i18n="hero.title">Maîtrisez la<br><span>réglementation bancaire</span><br>UEMOA &amp; CEMAC</div>
        <div class="hero-desc" data-i18n="hero.desc">Textes BCEAO/UMOA · BEAC/COBAC · Références officielles sur chaque question · 287+ questions · 22 packs accessibles · UEMOA &amp; CEMAC · 2 zones · 4 modes</div>
        <div class="hero-badges">
          <div class="hbdg">BCEAO · UEMOA</div><div class="hbdg">BEAC · CEMAC</div>
          <div class="hbdg">287+ questions</div><div class="hbdg">22 packs</div><div class="hbdg">8 packs Premium ⭐</div><div class="hbdg">Références officielles</div>
        </div>
      </div>
      <div class="arb-trigger" onclick="goArbitre()">
        <div class="arb-ico">⚖️</div>
        <div class="arb-txt">
          <h4>Arbitre REGUL</h4>
          <p>Guide officiel · Règles de la plateforme · Ambiance sonore · 25 pts + bonus rapidité</p>
        </div>
        <div class="arb-arrow">›</div>
      </div>
      <!-- ══ ZONE RÉGLEMENTAIRE — Deux blocs UEMOA & CEMAC ══ -->
      <div class="s-lbl" data-i18n="home.zone">Zone réglementaire</div>
      <div class="zones-dual">
        <div class="zone-block z-uemoa active-zone" id="zone-UEMOA" onclick="selectZone('UEMOA')" role="button" aria-label="Sélectionner Zone UEMOA">
          <div class="zb-logo">RA</div>
          <div class="zb-name">Zone UEMOA</div>
          <div class="zb-bank">BCEAO · Commission Bancaire</div>
          <div class="zb-pays">8 pays membres</div>
          <div class="zb-flags">🇸🇳🇨🇮🇧🇫🇲🇱🇧🇯🇳🇪🇹🇬🇬🇼</div>
        </div>
        <div class="zone-block z-cemac" id="zone-CEMAC" onclick="selectZone('CEMAC')" role="button" aria-label="Sélectionner Zone CEMAC">
          <div class="zb-logo" style="border-color:#6B9EFF;color:#8BB8FF;background:rgba(107,158,255,.08)">RA</div>
          <div class="zb-name">Zone CEMAC</div>
          <div class="zb-bank" style="color:#8BB8FF">BEAC · COBAC</div>
          <div class="zb-pays">6 pays membres</div>
          <div class="zb-flags">🇨🇲🇨🇫🇨🇬🇬🇦🇬🇶🇹🇩</div>
        </div>
      </div>

      <div class="s-lbl" data-i18n="home.mode">Mode de jeu</div>
      <div class="modes-g">
        <div class="mc m-solo" onclick="pickMode('solo')"><div class="mc-tag" style="background:rgba(201,153,26,.14);color:#E8C050;border:1px solid rgba(201,153,26,.25)" data-i18n="mode.individual">INDIVIDUEL</div><span class="mc-ico">▶</span><div class="mc-name" data-i18n="mode.solo">Solo</div><div class="mc-desc" data-i18n="mode.solo.desc">Maîtrisez la réglementation à votre rythme</div></div>
        <div class="mc m-duel" onclick="pickMode('duel')"><div class="mc-tag" style="background:rgba(224,64,64,.12);color:#FF8080;border:1px solid rgba(224,64,64,.22)">2 JOUEURS</div><span class="mc-ico">⚔</span><div class="mc-name" data-i18n="mode.duel">Duel</div><div class="mc-desc" data-i18n="mode.duel.desc">Affrontement réglementaire 1 contre 1</div></div>
        <div class="mc m-intra" onclick="pickMode('intra')" style="position:relative"><span class="mc-soon-badge">🚧 BIENTÔT</span><div class="mc-tag" style="background:rgba(120,120,120,.15);color:#999;border:1px solid rgba(120,120,120,.2)">BIENTÔT</div><span class="mc-ico">🏛</span><div class="mc-name">Intra-pays</div><div class="mc-desc">Tournoi intra-pays — disponible prochainement 🚧</div></div>
        <div class="mc m-tournoi" style="position:relative;cursor:default;opacity:.5;filter:grayscale(.4)"><span class="mc-soon-badge" style="background:rgba(107,158,255,.15);border-color:rgba(107,158,255,.35);color:rgba(107,158,255,.8)">🌐 2027</span><div class="mc-tag" style="background:rgba(107,158,255,.1);color:#8BB8FF;border:1px solid rgba(107,158,255,.2)">TOURNOI</div><span class="mc-ico">🌍</span><div class="mc-name" style="color:#8BB8FF">Tournoi Inter-Pays</div><div class="mc-desc">UEMOA × CEMAC · Compétition panafricaine · 2027</div></div>
      </div>
      <div class="s-lbl">Pack thématique</div>
      <div class="packs-g" style="margin-bottom:8px">
        <!-- Packs UEMOA (P1-P6 + B1) -->
        <div class="pk" id="pk0" data-zone="UEMOA" onclick="pickPack(0)"><span class="pk-num">P1</span><div class="pk-lbl">Textes fondateurs · Commission Bancaire · SFD</div><div class="pk-cnt">15 questions</div></div>
        <div class="pk" id="pk1" data-zone="UEMOA" onclick="pickPack(1)"><span class="pk-num">P2</span><div class="pk-lbl">Conditions banque · Agréments · Monnaie élect.</div><div class="pk-cnt">13 questions</div></div>
        <div class="pk" id="pk2" data-zone="UEMOA" onclick="pickPack(2)"><span class="pk-num">P3</span><div class="pk-lbl">LBC-FT · Titres publics · Politique monétaire</div><div class="pk-cnt">12 questions</div></div>
        <div class="pk" id="pk3" data-zone="UEMOA" onclick="pickPack(3)"><span class="pk-num">P4</span><div class="pk-lbl">Comptabilité · Prudentiel · Relations ext.</div><div class="pk-cnt">13 questions</div></div>
        <div class="pk" id="pk4" data-zone="UEMOA" onclick="pickPack(4)"><span class="pk-num">P5</span><div class="pk-lbl">Discipline · Finance islamique · Recours</div><div class="pk-cnt">15 questions</div></div>
        <div class="pk" id="pk5" data-zone="UEMOA" onclick="pickPack(5)"><span class="pk-num">P6</span><div class="pk-lbl">Relations financières ext. · Devises · Investissements</div><div class="pk-cnt">52 questions</div></div>
        <!-- CORRIGÉ : 27→15 questions (QS[6] contient 15 questions réelles) -->
        <div class="pk bourse" id="pk6" data-zone="UEMOA" onclick="pickPack(6)"><span class="pk-num blue">B1</span><div class="pk-lbl">BRVM · Marchés · Instruments · CREPMF</div><div class="pk-cnt" style="color:#A8C4FF">15 questions</div></div>
        <!-- Packs CEMAC — affichés quand zone=CEMAC (pk7 à pk13) -->
        <div class="pk cemac-pk" id="pk7" data-zone="CEMAC" style="display:none" onclick="pickPack(7)"><div class="cemac-badge">CEMAC</div><span class="pk-num cemac-c">C1</span><div class="pk-lbl">Supervision bancaire · COBAC · Capital</div><div class="pk-cnt cemac-cnt">15 questions</div></div>
        <div class="pk cemac-pk" id="pk8" data-zone="CEMAC" style="display:none" onclick="pickPack(8)"><div class="cemac-badge">CEMAC</div><span class="pk-num cemac-c">C2</span><div class="pk-lbl">Réglementation des changes · BEAC</div><div class="pk-cnt cemac-cnt">10 questions</div></div>
        <div class="pk cemac-pk" id="pk9" data-zone="CEMAC" style="display:none" onclick="pickPack(9)"><div class="cemac-badge">CEMAC</div><span class="pk-num cemac-c">C3</span><div class="pk-lbl">LBC/FT · GABAC · GAFI · Diligences</div><div class="pk-cnt cemac-cnt">10 questions</div></div>
        <div class="pk cemac-pk" id="pk10" data-zone="CEMAC" style="display:none" onclick="pickPack(10)"><div class="cemac-badge">CEMAC</div><span class="pk-num cemac-c">C4</span><div class="pk-lbl">Systèmes de paiement · SYGMA · e-CFA</div><div class="pk-cnt cemac-cnt">10 questions</div></div>
        <div class="pk cemac-pk" id="pk11" data-zone="CEMAC" style="display:none" onclick="pickPack(11)"><div class="cemac-badge">CEMAC</div><span class="pk-num cemac-c">C5</span><div class="pk-lbl">Institutions · BEAC · COBAC · COSUMAF</div><div class="pk-cnt cemac-cnt">10 questions</div></div>
        <div class="pk cemac-pk" id="pk12" data-zone="CEMAC" style="display:none" onclick="pickPack(12)"><div class="cemac-badge">CEMAC</div><span class="pk-num cemac-c">C6</span><div class="pk-lbl">Microfinance EMF · Catégories · Capital</div><div class="pk-cnt cemac-cnt">10 questions</div></div>
        <div class="pk cemac-pk" id="pk13" data-zone="CEMAC" style="display:none" onclick="pickPack(13)"><div class="cemac-badge">CEMAC</div><span class="pk-num cemac-c">CB1</span><div class="pk-lbl">Actualités BEAC/COBAC · 2025-2026</div><div class="pk-cnt cemac-cnt">10 questions</div></div>
      </div>

      <!-- ══ SECTION PACKS PREMIUM ══ -->
      <div class="premium-sep">
        <h2>⭐ Packs Premium — Accès libre</h2>
        <p>Tous les packs Premium sont accessibles gratuitement. Bonne exploration !</p>
      </div>
      <div class="packs-g-premium">
        <!-- PREM-CR : Conformité & Risques -->
        <div class="pk premium-pk" onclick="showComingSoon(this.getAttribute('aria-label').replace('Pack premium ',''))" aria-label="Pack premium Conformité et Risques">
          <div class="pk-prem-inner">
            <span class="prem-badge" style="background:#C0392B">PREMIUM</span>
            <div class="pk-prem-icon">🛡️</div>
            <div class="pk-prem-lbl">Conformité &amp; Risques</div>
            <div class="pk-prem-sub">LBC/FT · Risques opérationnels · Bâle</div>
            <div class="pk-prem-cnt">10 questions</div>
          </div>
        </div>
        <!-- PREM-COMPTA : Comptabilité & Réglementation -->
        <div class="pk premium-pk" onclick="showComingSoon(this.getAttribute('aria-label').replace('Pack premium ',''))" aria-label="Pack premium Comptabilité et Réglementation">
          <div class="pk-prem-inner">
            <span class="prem-badge" style="background:#27AE60">PREMIUM</span>
            <div class="pk-prem-icon">📊</div>
            <div class="pk-prem-lbl">Comptabilité &amp; Réglementation</div>
            <div class="pk-prem-sub">PCBS · IFRS · États financiers</div>
            <div class="pk-prem-cnt">Prochainement</div>
          </div>
        </div>
        <!-- PREM-PAY : Paiements & Digitalisation -->
        <div class="pk premium-pk" onclick="showComingSoon(this.getAttribute('aria-label').replace('Pack premium ',''))" aria-label="Pack premium Paiements et Digitalisation">
          <div class="pk-prem-inner">
            <span class="prem-badge" style="background:#E67E22">PREMIUM</span>
            <div class="pk-prem-icon">💳</div>
            <div class="pk-prem-lbl">Paiements &amp; Digitalisation</div>
            <div class="pk-prem-sub">Mobile money · Fintech · Interopérabilité</div>
            <div class="pk-prem-cnt">Prochainement</div>
          </div>
        </div>
        <!-- PREM-DEV : Développement & Inclusion -->
        <div class="pk premium-pk" onclick="showComingSoon(this.getAttribute('aria-label').replace('Pack premium ',''))" aria-label="Pack premium Développement et Inclusion">
          <div class="pk-prem-inner">
            <span class="prem-badge" style="background:#2980B9">PREMIUM</span>
            <div class="pk-prem-icon">🌍</div>
            <div class="pk-prem-lbl">Développement &amp; Inclusion</div>
            <div class="pk-prem-sub">Inclusion financière · Microfinance · Genre</div>
            <div class="pk-prem-cnt">Prochainement</div>
          </div>
        </div>
        <!-- PREM-MARCH : Marchés & Supervision -->
        <div class="pk premium-pk" onclick="showComingSoon(this.getAttribute('aria-label').replace('Pack premium ',''))" aria-label="Pack premium Marchés et Supervision">
          <div class="pk-prem-inner">
            <span class="prem-badge" style="background:#8E44AD">PREMIUM</span>
            <div class="pk-prem-icon">📈</div>
            <div class="pk-prem-lbl">Marchés &amp; Supervision</div>
            <div class="pk-prem-sub">Marché monétaire · Trade Asset Mgmt · Interbancaire</div>
            <div class="pk-prem-cnt">10 questions</div>
          </div>
        </div>
        <!-- PREM-INST : Institutions & Partenariats -->
        <div class="pk premium-pk" onclick="showComingSoon(this.getAttribute('aria-label').replace('Pack premium ',''))" aria-label="Pack premium Institutions et Partenariats">
          <div class="pk-prem-inner">
            <span class="prem-badge" style="background:#795548">PREMIUM</span>
            <div class="pk-prem-icon">🏛️</div>
            <div class="pk-prem-lbl">Institutions &amp; Partenariats</div>
            <div class="pk-prem-sub">Gouvernance · FMI/BM · Partenariats int.</div>
            <div class="pk-prem-cnt">Prochainement</div>
          </div>
        </div>
        <!-- PREM-INNO : Innovation & Avenir Bancaire -->
        <div class="pk premium-pk" onclick="showComingSoon(this.getAttribute('aria-label').replace('Pack premium ',''))" aria-label="Pack premium Innovation et Avenir Bancaire">
          <div class="pk-prem-inner">
            <span class="prem-badge" style="background:#E74C3C">PREMIUM</span>
            <div class="pk-prem-icon">🚀</div>
            <div class="pk-prem-lbl">Innovation &amp; Avenir Bancaire</div>
            <div class="pk-prem-sub">MNBC · Crypto · IA · Open Banking</div>
            <div class="pk-prem-cnt">10 questions</div>
          </div>
        </div>
        <!-- PREM-FORM : Formation & Culture Bancaire -->
        <div class="pk premium-pk" onclick="showComingSoon(this.getAttribute('aria-label').replace('Pack premium ',''))" aria-label="Pack premium Formation et Culture Bancaire">
          <div class="pk-prem-inner">
            <span class="prem-badge" style="background:#D4A017">PREMIUM</span>
            <div class="pk-prem-icon">🎓</div>
            <div class="pk-prem-lbl">Formation &amp; Culture Bancaire</div>
            <div class="pk-prem-sub">Culture bancaire · Déontologie · Carrière</div>
            <div class="pk-prem-cnt">Prochainement</div>
          </div>
        </div>
      </div>
      <!-- Bannière dorée -->
      <div class="premium-gold-banner">
        <div class="pgb-title">🏆 Accès complet — 100% Gratuit</div>
        <div class="pgb-sub">Tous les packs disponibles · Devenez un Expert Financier !</div>
        <div class="pgb-price" style="color:#555;font-size:11px">Regul Arena · Bientôt encore plus de contenu</div>
      </div>

      <div class="s-lbl" style="margin-top:14px">Nombre de questions</div>
      <div class="count-row">
        <div class="cnt-btn sel" id="c5" onclick="pickCount(5)">5 questions · 150 pts max</div>
        <div class="cnt-btn" id="c10" onclick="pickCount(10)">10 questions · 300 pts max</div>
      </div>
      <!-- Barre de quota — visible à partir de 20/30 questions ══ -->
      <div id="quota-bar" style="display:none">
        <div class="quota-row">
          <span class="quota-txt" id="quota-txt">0 / 30 questions gratuites utilisées</span>
          <span class="quota-lbl">Quota</span>
        </div>
        <div class="quota-track"><div id="quota-fill"></div></div>
      </div>

      <!-- ══ TOP 5 SCORES LIVE ══ -->
      <div class="s-lbl" style="margin-top:16px">🏆 Top 5 — Meilleurs scores</div>
      <div class="top-scores-widget" id="tsw-home">
        <div class="tsw-header">
          <span class="tsw-title"><span class="tsw-live"></span>Classement en direct</span>
          <span class="tsw-zone" id="tsw-home-zone">UEMOA</span>
        </div>
        <div class="tsw-list" id="tsw-home-list">
          <div class="tsw-empty">Soyez le premier à jouer !</div>
        </div>
      </div>
      <div class="home-foot">
        <div class="rules-row">Réglementation bancaire UEMOA · <b>25 pts</b>/réponse · <b>+5 pts</b> rapidité (&lt;10s)</div>
        <button class="btn-launch" id="btn-go" disabled onclick="launch()">Lancer le Quiz →</button>
      </div>
    </div>
  </div>

  <!-- ══ À PROPOS ══ -->
  <div class="ph" id="ph-apropos">
    <div class="ap-w">
      <div class="ap-band">
        <div class="ap-stripe"></div>
        <div class="ap-inner">
          <div class="ap-watermark">A</div>
          <div class="ap-eyebrow">À propos du fondateur</div>
          <div class="ap-title">La vision qui a<br>créé <span>REGUL ARENA</span></div>
          <div class="ap-sub">Maîtrise de la réglementation bancaire UEMOA &amp; CEMAC</div>
        </div>
      </div>
      <div class="founder-card">
        <div class="f-av">
          <div class="f-av-init">AN</div>
          <div class="f-badge">★</div>
        </div>
        <div>
          <div class="f-name">Abdou NDAO</div>
          <div class="f-role">Président &amp; Fondateur — REGUL ARENA</div>
          <div class="f-org">Plateforme de maîtrise réglementaire bancaire UEMOA &amp; CEMAC</div>
          <div class="f-tags">
            <div class="f-tag">Innovation</div>
            <div class="f-tag">Excellence</div>
            <div class="f-tag">Transparence</div>
            <div class="f-tag">Résilience</div>
          </div>
        </div>
      </div>
      <div class="sec-title">Vision fondatrice</div>
      <div class="vision-card">
        <div class="vision-quote">Faire de REGUL ARENA la plateforme de référence pour la maîtrise réglementaire bancaire dans l'espace UEMOA &amp; CEMAC.</div>
        <div class="vision-sub">Une vision portée par la conviction que la compétence réglementaire est un levier stratégique — pour les professionnels, les institutions et l'ensemble de l'écosystème financier de l'Afrique centrale et de l'Ouest.</div>
      </div>
      <div class="sec-title">Objectifs stratégiques</div>
      <div class="obj-grid">
        <div class="obj-card"><div class="obj-num">01</div><div class="obj-text">Renforcer les carrières des professionnels du secteur bancaire et financier UEMOA &amp; CEMAC grâce à la maîtrise réglementaire</div></div>
        <div class="obj-card"><div class="obj-num">02</div><div class="obj-text">Élever la culture générale financière et réglementaire à travers des formats engageants et accessibles</div></div>
        <div class="obj-card"><div class="obj-num">03</div><div class="obj-text">Valoriser la réputation des institutions bancaires en faisant de la conformité réglementaire un actif stratégique</div></div>
        <div class="obj-card"><div class="obj-num">04</div><div class="obj-text">Sécuriser l'écosystème bancaire dans un monde VUCA devenu BANI — face à la volatilité, l'anxiété et l'incompréhension</div></div>
      </div>
      <div class="sec-title">Valeurs fondatrices</div>
      <div class="val-strip">
        <div class="val-card"><span class="val-ico">💡</span><div class="val-name">Innovation</div><div class="val-desc">Réinventer la formation réglementaire par la gamification et la compétition</div></div>
        <div class="val-card"><span class="val-ico">🏅</span><div class="val-name">Excellence</div><div class="val-desc">Contenus alignés sur les textes officiels BCEAO, UMOA, BEAC et COBAC les plus exigeants</div></div>
        <div class="val-card"><span class="val-ico">🔍</span><div class="val-name">Transparence</div><div class="val-desc">Chaque question référencée à son texte officiel pour une traçabilité totale</div></div>
        <div class="val-card"><span class="val-ico">🛡</span><div class="val-name">Résilience</div><div class="val-desc">Former des professionnels capables de naviguer dans la complexité réglementaire</div></div>
      </div>
      <div class="msg-card">
        <div class="msg-lbl">Message du fondateur</div>
        <div class="msg-text">"La maîtrise des règles de la Commission Bancaire est une clé pour nos carrières, notre culture générale, la réputation de nos institutions et la sécurisation de notre écosystème."</div>
        <div class="msg-sig">Abdou NDAO<strong>Président &amp; Fondateur · REGUL ARENA</strong></div>
      </div>
      <div class="sec-title" style="margin-bottom:14px">La plateforme en chiffres</div>
      <div class="ap-stats">
        <div class="ap-stat"><div class="ap-stat-v">287+</div><div class="ap-stat-l">Questions réglementaires</div></div>
        <div class="ap-stat"><div class="ap-stat-v">14</div><div class="ap-stat-l">Packs gratuits</div></div>
        <div class="ap-stat"><div class="ap-stat-v">8</div><div class="ap-stat-l">Packs premium</div></div>
        <div class="ap-stat"><div class="ap-stat-v">2</div><div class="ap-stat-l">Zones (UEMOA &amp; CEMAC)</div></div>
        <div class="ap-stat"><div class="ap-stat-v">4</div><div class="ap-stat-l">Modes compétitifs</div></div>
      </div>
      <div class="ap-cta">
        <button class="btn-launch" onclick="goHome()">Accéder à la plateforme →</button>
        <button class="btn-outline-gold" onclick="goHome()">← Retour à l'accueil</button>
      </div>
    </div>
  </div>

  <!-- ══ ARBITRE ══ -->
  <div class="ph" id="ph-arb">
    <div class="arb-w scroll-inner">
      <div class="arb-hero">
        <div class="arb-av">⚖️</div>
        <div class="arb-nm">Arbitre REGUL</div>
        <div class="arb-rl">Guide pédagogique des compétitions REGUL ARENA</div>
      </div>
      <div class="arb-quote" data-i18n="arb.quote">"Bienvenue dans REGUL ARENA — plateforme de maîtrise de la réglementation bancaire UEMOA &amp; CEMAC, fondée par Abdou NDAO. Chaque question est référencée à un texte officiel BCEAO, UMOA, BEAC ou COBAC. Je supervise chaque match et garantis l'équité des compétitions."</div>
      <div class="card-base" style="margin-bottom:14px">
        <div class="rc-ttl" data-i18n="arb.rules">Règles du Quiz REGUL ARENA · Réglementation bancaire UEMOA &amp; CEMAC</div>
        <div class="rl"><span class="rl-k" data-i18n="arb.nq">Nombre de questions</span><span class="rl-v">5 ou 10 questions</span></div>
        <div class="rl"><span class="rl-k" data-i18n="arb.timer">Timer par question</span><span class="rl-v">30 secondes</span></div>
        <div class="rl"><span class="rl-k" data-i18n="arb.pts">Points par bonne réponse</span><span class="rl-v">25 pts</span></div>
        <div class="rl"><span class="rl-k" data-i18n="arb.bonus">Bonus réponse rapide (&lt;10s)</span><span class="rl-bon">+5 pts ⚡</span></div>
        <div class="rl"><span class="rl-k">Score max (5 questions)</span><span class="rl-v">150 pts</span></div>
        <div class="rl"><span class="rl-k">Score max (10 questions)</span><span class="rl-v">300 pts</span></div>
        <div class="rl"><span class="rl-k" data-i18n="arb.ref">Référence textuelle</span><span class="rl-v" data-i18n="arb.ref.val">Affichée sur chaque question</span></div>
        <div class="rl"><span class="rl-k" data-i18n="arb.texts">Textes de référence</span><span class="rl-v">BCEAO · UMOA · UEMOA · BEAC · COBAC · CEMAC</span></div>
      </div>
      <div class="card-base" style="margin-bottom:14px">
        <div class="rc-ttl" data-i18n="arb.sound">Ambiance sonore institutionnelle</div>
        <!-- ══ SOUND TOGGLE ══ -->
        <button class="sound-toggle-btn" id="sound-master-toggle" onclick="toggleSoundMaster()" style="margin-bottom:10px">
          <span id="sound-toggle-icon">🔊</span>
          <div style="flex:1">
            <b id="sound-toggle-label" data-i18n="arb.sound.on">Son activé</b>
            <div style="font-size:10px;color:var(--mu)" data-i18n="arb.sound.hint">Effets sonores lors des réponses et transitions</div>
          </div>
          <div class="sound-toggle-indicator"></div>
        </button>
        <div class="snd-row"><div class="snd-ico" style="background:rgba(201,153,26,.1)">🎺</div><div class="snd-inf"><b data-i18n="arb.snd.intro">Intro Arena</b><span data-i18n="arb.snd.intro.sub">Orchestral épique · 5s · À l'accueil</span></div><button class="btn-snd" onclick="playSound('intro')">▶ Écouter</button></div>
        <div class="snd-row"><div class="snd-ico" style="background:rgba(224,64,64,.08)">⏰</div><div class="snd-inf"><b data-i18n="arb.snd.alert">Signal Fin de Temps</b><span data-i18n="arb.snd.alert.sub">Crescendo orchestral · 5s · Avant la fin</span></div><button class="btn-snd" onclick="playSound('alert')">▶ Écouter</button></div>
        <div class="snd-row"><div class="snd-ico" style="background:rgba(107,158,255,.08)">🎼</div><div class="snd-inf"><b data-i18n="arb.snd.debrief">Transition Régulateur</b><span data-i18n="arb.snd.debrief.sub">Cordes + Piano · 10s · Avant débriefing</span></div><button class="btn-snd" onclick="playSound('debrief')">▶ Écouter</button></div>
      </div>
      <button class="btn-full" onclick="goHome()">← Retour à l'accueil</button>
    </div>
  </div>

  <!-- ══ DUEL SETUP ══ -->
  <div class="ph" id="ph-duel">
    <div class="setup-w scroll-inner">
      <div class="setup-ttl">⚔ Mode Duel</div>
      <div class="setup-sub">Défi 1 contre 1 — Quiz Réglementation bancaire UEMOA</div>
      <div class="duel-vs">
        <div class="plyr"><div class="plyr-lbl">Joueur 1</div><div class="plyr-av" style="background:rgba(107,158,255,.15);color:#8BB8FF">J1</div><input class="plyr-inp" id="p1n" value="Joueur 1" placeholder="Nom du joueur 1"/><div style="font-size:11px;color:var(--mu);margin-top:4px">Institution 1</div></div>
        <div class="vs-mid">VS</div>
        <div class="plyr"><div class="plyr-lbl">Joueur 2</div><div class="plyr-av" style="background:rgba(224,64,64,.13);color:#FF8080">J2</div><input class="plyr-inp" id="p2n" value="Joueur 2" placeholder="Nom du joueur 2"/><div style="font-size:11px;color:var(--mu);margin-top:4px">Institution 2</div></div>
      </div>
      <div class="pack-chosen"><div class="rc-ttl" style="margin-bottom:9px">Pack sélectionné</div><div class="pack-tag" id="duel-pack-tag">—</div></div>
      <div class="pack-chosen"><div class="rc-ttl" style="margin-bottom:8px">Questions</div>
        <div class="count-row" style="margin:0"><div class="cnt-btn sel" id="dc5" onclick="pickDCount(5)">5 questions</div><div class="cnt-btn" id="dc10" onclick="pickDCount(10)">10 questions</div></div>
      </div>
      <!-- TOP 5 dans duel setup -->
      <div class="top-scores-widget" id="tsw-duel" style="margin-top:10px">
        <div class="tsw-header">
          <span class="tsw-title"><span class="tsw-live"></span>Top duellistes</span>
          <span class="tsw-zone" id="tsw-duel-zone">UEMOA</span>
        </div>
        <div class="tsw-list" id="tsw-duel-list">
          <div class="tsw-empty">Aucun duel enregistré pour l'instant</div>
        </div>
      </div>
      <div class="foot-row"><button class="btn-back2" onclick="goHome()">← Retour</button><button class="btn-launch" onclick="startDuel()">Commencer le Duel ⚔</button></div>
    </div>
  </div>

  <!-- ══ INTER SETUP ══ -->
  <div class="ph" id="ph-inter">
    <div class="inter-w scroll-inner">
      <div class="setup-ttl">🌍 Compétition Inter-Pays</div>
      <div class="setup-sub">Tournoi Régional UEMOA — Quiz Réglementation bancaire</div>
      <div class="s-lbl" style="margin-top:14px">Sélectionnez votre pays</div>
      <div class="nat-g">
        <div class="nat" onclick="pickNat(this,'🇧🇯','Bénin')"><span class="nat-f">🇧🇯</span><div class="nat-n">Bénin</div></div>
        <div class="nat" onclick="pickNat(this,'🇧🇫','Burkina Faso')"><span class="nat-f">🇧🇫</span><div class="nat-n">Burkina Faso</div></div>
        <div class="nat" onclick="pickNat(this,'🇨🇮','Côte d\'Ivoire')"><span class="nat-f">🇨🇮</span><div class="nat-n">Côte d'Ivoire</div></div>
        <div class="nat" onclick="pickNat(this,'🇬🇼','Guinée-Bissau')"><span class="nat-f">🇬🇼</span><div class="nat-n">Guinée-Bissau</div></div>
        <div class="nat" onclick="pickNat(this,'🇲🇱','Mali')"><span class="nat-f">🇲🇱</span><div class="nat-n">Mali</div></div>
        <div class="nat" onclick="pickNat(this,'🇳🇪','Niger')"><span class="nat-f">🇳🇪</span><div class="nat-n">Niger</div></div>
        <div class="nat sel" onclick="pickNat(this,'🇸🇳','Sénégal')"><span class="nat-f">🇸🇳</span><div class="nat-n">Sénégal</div></div>
        <div class="nat" onclick="pickNat(this,'🇹🇬','Togo')"><span class="nat-f">🇹🇬</span><div class="nat-n">Togo</div></div>
      </div>
      <div class="s-lbl">Classement régional — Quiz Réglementation bancaire UEMOA</div>
      <div class="lb-list">
        <div class="lb-r r1"><span class="lb-rn g">#1</span><span class="lb-flg">🇸🇳</span><div class="lb-inf"><b>Sénégal</b><span>Société Générale Sénégal</span></div><span class="lb-sc">3 120</span></div>
        <div class="lb-r r3"><span class="lb-rn g">#2</span><span class="lb-flg">🇨🇮</span><div class="lb-inf"><b>Côte d'Ivoire</b><span>Ecobank Côte d'Ivoire</span></div><span class="lb-sc">2 980</span></div>
        <div class="lb-r r3"><span class="lb-rn g">#3</span><span class="lb-flg">🇧🇫</span><div class="lb-inf"><b>Burkina Faso</b><span>Coris Bank Burkina Faso</span></div><span class="lb-sc">2 840</span></div>
        <div class="lb-r"><span class="lb-rn">#4</span><span class="lb-flg">🇧🇯</span><div class="lb-inf"><b>Bénin</b><span>Bank of Africa Bénin</span></div><span class="lb-sc">2 700</span></div>
        <div class="lb-r"><span class="lb-rn">#5</span><span class="lb-flg">🇹🇬</span><div class="lb-inf"><b>Togo</b><span>Orabank Togo</span></div><span class="lb-sc">2 600</span></div>
        <div class="lb-r"><span class="lb-rn">#6</span><span class="lb-flg">🇨🇮</span><div class="lb-inf"><b>Côte d'Ivoire</b><span>NSIA Banque CI</span></div><span class="lb-sc">2 500</span></div>
        <div class="lb-r"><span class="lb-rn">#7</span><span class="lb-flg">🇳🇪</span><div class="lb-inf"><b>Niger</b><span>BOA Niger</span></div><span class="lb-sc">2 400</span></div>
        <div class="lb-r"><span class="lb-rn">#8</span><span class="lb-flg">🇬🇼</span><div class="lb-inf"><b>Guinée-Bissau</b><span>Banque Atlantique GB</span></div><span class="lb-sc">2 300</span></div>
      </div>
      <div class="foot-row"><button class="btn-back2" onclick="goHome()">← Retour</button><button class="btn-tournament" onclick="startInter()">🏆 Démarrer le Tournoi</button></div>
    </div>
  </div>

  <!-- ══ QUIZ ══ -->
  <div class="ph" id="ph-quiz">
    <div class="qz-topbar">
      <div class="qz-tl">
        <div class="qz-ml" id="qz-ml">Quiz Réglementation bancaire UEMOA</div>
        <div class="qz-pl" id="qz-pl">Pack</div>
        <div class="qz-pills" id="qz-pills"></div>
      </div>
      <div class="timer-ring">
        <svg viewBox="0 0 50 50"><circle cx="25" cy="25" r="21" fill="none" stroke="rgba(255,255,255,.08)" stroke-width="4"/><circle id="t-arc" cx="25" cy="25" r="21" fill="none" stroke="#C9991A" stroke-width="4" stroke-dasharray="131.9" stroke-dashoffset="0" stroke-linecap="round"/></svg>
        <div class="t-lbl" id="t-num">30</div>
      </div>
    </div>

      <!-- TOP 3 mini dans quiz -->
      <div style="padding:4px 12px 0;background:rgba(0,15,40,.5)">
        <div id="tsw-quiz-mini" style="display:flex;gap:6px;align-items:center;overflow:hidden"></div>
      </div>
    <div class="duel-bar" id="dbar" style="display:none">
      <div class="dp"><div class="uav" style="width:26px;height:26px;font-size:10px">J1</div><div><div class="dp-nm" id="dn1">J1</div><div class="dp-sc" id="ds1">0</div></div></div>
      <div class="dp-vs">VS</div>
      <div class="dp right"><div class="uav" style="width:26px;height:26px;font-size:10px;background:rgba(224,64,64,.2)">J2</div><div><div class="dp-nm" id="dn2">J2</div><div class="dp-sc" id="ds2">0</div></div></div>
    </div>
    <div class="qbody">
      <div class="q-meta"><span class="q-num" id="qn">Question 1/10</span><span class="bonus-badge" id="bb">⚡ Zone bonus +5 pts</span></div>
      <div class="q-text" id="qt"></div>
      <div class="q-hint"><div class="hdot"></div><span id="qh"></span></div>
      <div class="q-ref"><span>📋</span><span id="qref"></span></div>
      <div class="opts" id="qopts"></div>
      <div class="fb" id="qfb"></div>
      <div class="pts-flash" id="pf">+25 pts</div>
      <div class="qfoot">
        <div class="streak-row">⚡ Série : <b id="sv" style="color:var(--gold2);margin-left:4px">0</b></div>
        <button class="next-btn" id="nb" onclick="nextQ()">Question suivante →</button>
      </div>
    </div>
  </div>

  <!-- ══ RESULTS ══ -->
  <div class="ph" id="ph-res">
    <div class="res-w scroll-inner">
      <div class="res-hero">
        <div class="res-arc">
          <svg viewBox="0 0 90 90"><circle cx="45" cy="45" r="38" fill="none" stroke="rgba(255,255,255,.07)" stroke-width="8"/><circle id="arc-f" cx="45" cy="45" r="38" fill="none" stroke="#C9991A" stroke-width="8" stroke-dasharray="238.8" stroke-dashoffset="238.8" stroke-linecap="round"/></svg>
          <div class="arc-lbl"><div class="arc-big" id="ap2">0%</div><div class="arc-sm">réussite</div></div>
        </div>
        <div class="res-ttl" id="rttl">Résultats</div>
        <div class="res-sub" id="rsub">Quiz Réglementation bancaire UEMOA</div>
        <div class="res-bdg" id="rbdg"></div>
      </div>
      <div class="stats-4">
        <div class="sc"><div class="sc-v" id="rsc">0</div><div class="sc-l">Points</div></div>
        <div class="sc"><div class="sc-v" id="rok">0/10</div><div class="sc-l">Correctes</div></div>
        <div class="sc"><div class="sc-v" id="rbon">+0</div><div class="sc-l">Bonus rapid.</div></div>
        <div class="sc"><div class="sc-v" id="rrk">#—</div><div class="sc-l" id="rrk-label">Rang</div></div>
      </div>
      <!-- TOP 5 après résultats -->
      <div class="s-lbl" style="margin:14px 0 6px">🏆 Top 5 — Meilleurs scores</div>
      <div class="top-scores-widget" id="tsw-res">
        <div class="tsw-header">
          <span class="tsw-title"><span class="tsw-live"></span>Classement mis à jour</span>
          <span class="tsw-zone" id="tsw-res-zone">UEMOA</span>
        </div>
        <div class="tsw-list" id="tsw-res-list"></div>
      </div>
      <div class="res-cols">
        <div class="rc"><div class="col-t">Classement UEMOA</div><div id="rlb"></div></div>
        <div class="rc"><div class="col-t">Révision réglementaire</div><div id="rrv"></div></div>
      </div>
      <div class="exp-bar">
        <button class="exp-btn" onclick="exportCSV()">⬇ Export CSV</button>
        <button class="exp-btn" onclick="showToast('📄 Rapport PDF','Fonctionnalité disponible prochainement.')">⬇ Rapport PDF</button>
        <button class="replay-btn" onclick="goHome()">↩ Rejouer</button>
      </div>
    </div>
  </div>

  <!-- ══════════════════════════════════════════════════════
       MODULE : PACK SELECTOR — Tournoi multi-sélection
       Composant réutilisable · 1 à 5 packs simultanés
       Spec DUEL TOURNOI v1.0 — §1
  ══════════════════════════════════════════════════════ -->
  <div class="ph" id="ph-pack-selector">
    <div class="setup-w scroll-inner">

      <!-- En-tête -->
      <div style="display:flex;align-items:center;gap:10px;margin-bottom:4px">
        <button class="btn-back2" style="flex-shrink:0" onclick="goHome()">←</button>
        <div>
          <div class="setup-ttl" style="margin-bottom:2px">🗂 Sélection des Packs</div>
          <div class="setup-sub">Mode Tournoi · Choisissez 1 à 5 packs</div>
        </div>
      </div>

      <!-- Zone switcher UEMOA / CEMAC -->
      <div style="display:flex;gap:5px;margin-bottom:10px" role="group" aria-label="Zone réglementaire du tournoi">
        <button class="zone-btn-mini active" id="ps-zone-uemoa" onclick="PackSelector.setZone('UEMOA')" aria-pressed="true">🌍 UEMOA</button>
        <button class="zone-btn-mini" id="ps-zone-cemac" onclick="PackSelector.setZone('CEMAC')" aria-pressed="false">🌐 CEMAC</button>
      </div>

      <!-- Composant PackSelector -->
      <div class="ps-wrapper" id="pack-selector-component"
           data-max-packs="5"
           data-zone="UEMOA"
           role="group"
           aria-label="Sélection des packs du tournoi">

        <div class="ps-header">
          <div class="ps-title">Packs disponibles — <span id="ps-zone-label">UEMOA</span></div>
          <div class="ps-counter" aria-live="polite" aria-atomic="true" aria-label="Packs sélectionnés">
            <span class="ps-cnt-val" id="ps-count">0</span>
            <span class="ps-cnt-max">/ 5</span>
            <span style="font-size:10px;opacity:.7">packs</span>
          </div>
        </div>

        <!-- Grille des packs — rendue dynamiquement par JS -->
        <div class="ps-grid" id="ps-grid" role="listbox" aria-multiselectable="true" aria-label="Liste des packs disponibles"></div>

        <!-- Message limite atteinte — validation CLIENT -->
        <div class="ps-limit-msg" id="ps-limit-msg" role="alert" aria-live="assertive">
          ⚠ Maximum 5 packs sélectionnables par tournoi
        </div>

        <!-- Retour validation SERVEUR (POST /api/v1/tournaments) -->
        <div id="ps-server-msg" role="alert" aria-live="assertive"
             style="display:none;margin-top:6px;padding:8px 12px;border-radius:8px;font-size:11px;border:1px solid var(--er);background:rgba(224,64,64,.08);color:#FF8888"></div>

        <!-- Barre récapitulative sélection -->
        <div class="ps-selection-bar" id="ps-sel-bar" aria-live="polite" aria-label="Récapitulatif de la sélection">
          <span class="ps-sel-label">Sélection :</span>
          <div class="ps-sel-tags" id="ps-sel-tags">
            <span class="ps-empty-sel">Aucun pack sélectionné</span>
          </div>
        </div>
      </div>

      <!-- Boutons d'action -->
      <div class="foot-row" style="margin-top:16px">
        <button class="btn-back2" onclick="psReset()" title="Réinitialiser la sélection" aria-label="Réinitialiser">↺ Reset</button>
        <button class="btn-launch" id="ps-confirm-btn" onclick="psConfirm()" disabled
                aria-label="Confirmer la sélection et accéder au Salon du Tournoi"
                aria-describedby="ps-limit-msg">
          Confirmer <span id="ps-confirm-count">0</span> pack(s) →
        </button>
      </div>
    </div>
  </div>

  <!-- ══════════════════════════════════════════════════════
       MODULE : TOURNAMENT LOUNGE — Salon du tournoi
       Chat global · Participants · Modération Régulateur
       Spec DUEL TOURNOI v1.0 — §2
  ══════════════════════════════════════════════════════ -->
  <div class="ph" id="ph-lounge">
    <div class="lounge-header">
      <div style="display:flex;align-items:flex-start;justify-content:space-between;gap:10px">
        <div>
          <div class="lounge-title">🏟 Salon du Tournoi</div>
          <div class="lounge-sub" id="lounge-sub">Tournoi UEMOA &amp; CEMAC · En attente des participants</div>
        </div>
        <!-- Panneau modération — visible seulement si rôle régulateur -->
        <button id="lounge-mod-btn" onclick="TournamentLounge.toggleModPanel()"
                style="display:none;padding:5px 10px;border-radius:8px;border:1px solid rgba(224,64,64,.3);background:rgba(224,64,64,.1);color:#FF9090;font-size:11px;font-weight:700;cursor:pointer"
                aria-label="Ouvrir le panneau de modération" title="Modération Régulateur">
          ⚖ Modérer
        </button>
      </div>
      <div class="lounge-meta">
        <div class="lounge-badge" id="lounge-zone-badge">🌍 UEMOA</div>
        <div class="lounge-badge" id="lounge-status-badge">⏳ En attente</div>
        <div class="lounge-badge" id="lounge-players-badge">👥 0 participants</div>
      </div>
      <!-- Panneau modération dépliable -->
      <div id="lounge-mod-panel" style="display:none;margin-top:10px;padding:10px;border-radius:10px;border:1px solid rgba(224,64,64,.25);background:rgba(224,64,64,.07)">
        <div style="font-size:11px;font-weight:700;color:#FF9090;margin-bottom:8px">⚖ Panneau Régulateur</div>
        <div style="font-size:10px;color:var(--mu);margin-bottom:8px">Sélectionnez un participant pour agir</div>
        <div id="lounge-mod-list" style="display:flex;flex-direction:column;gap:4px">
          <!-- Rendu par TournamentLounge._renderModPanel() -->
        </div>
      </div>
    </div>
    <div class="lounge-body scroll-inner" style="height:calc(100vh - 300px);overflow-y:auto">

      <!-- Participants connectés -->
      <div>
        <div class="lounge-section-ttl">
          Participants connectés
          <span id="lounge-online-count" style="font-size:10px;color:var(--ok);margin-left:6px"></span>
        </div>
        <div class="lounge-participants" id="lounge-participants-list" role="list" aria-label="Liste des participants">
          <!-- Rendu par JS -->
        </div>
      </div>

      <!-- Packs sélectionnés pour ce tournoi -->
      <div>
        <div class="lounge-section-ttl">Packs du tournoi</div>
        <div id="lounge-packs-display" style="display:flex;flex-wrap:wrap;gap:6px" role="list" aria-label="Packs sélectionnés pour le tournoi">
          <!-- Rendu par JS -->
        </div>
      </div>

      <!-- Statistiques en attente -->
      <div id="lounge-stats" style="display:none">
        <div class="lounge-section-ttl">Statistiques du tournoi</div>
        <div id="lounge-stats-body" style="display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-top:6px"></div>
      </div>

      <!-- Actions tournoi -->
      <div class="foot-row" style="margin-top:14px">
        <button class="btn-back2" onclick="TournamentLounge.leave()" aria-label="Quitter le salon">← Quitter</button>
        <button class="btn-tournament" id="lounge-start-btn" onclick="TournamentLounge.startDuel()" disabled
                aria-label="Lancer le Tournoi — nécessite 2 participants minimum et au moins 1 pack">
          🚀 Lancer le Tournoi
        </button>
      </div>
    </div>
  </div>

</main><!-- #app -->

<!-- ══════════════════════════════════════════════════════
     MODULE : DUEL CHAT + TOURNAMENT LOUNGE CHAT
     Panneau rétractable · WebSocket-ready · Non-intrusif
     Spec DUEL TOURNOI v1.0 — §2
══════════════════════════════════════════════════════ -->

<!-- Bouton flottant d'accès au chat -->
<div class="chat-fab" id="chat-fab" onclick="chatTogglePanel()" title="Chat" style="display:none" aria-label="Ouvrir le chat">
  <span class="chat-fab-icon">💬</span>
  <span class="chat-fab-badge" id="chat-fab-badge">0</span>
</div>

<!-- Panneau chat principal -->
<div class="chat-panel" id="chat-panel" role="complementary" aria-label="Chat de la partie">

  <!-- ── En-tête rétractable ── -->
  <div class="chat-header" onclick="chatTogglePanel()" role="button" aria-expanded="false" aria-controls="chat-body">
    <div class="chat-header-left">
      <div class="chat-live-dot"></div>
      <span class="chat-mode-badge" id="chat-mode-badge">DUEL</span>
      <span class="chat-title" id="chat-panel-title">Chat de la partie</span>
      <span class="chat-unread" id="chat-unread-count" aria-label="Messages non lus">0</span>
    </div>
    <span class="chat-toggle-icon">▲</span>
  </div>

  <!-- ── Corps du chat ── -->
  <div id="chat-body">

    <!-- Onglets Duel / Salon -->
    <div class="chat-tabs" role="tablist" aria-label="Types de chat">
      <div class="chat-tab active" id="tab-duel" role="tab" aria-selected="true"
           onclick="chatSwitchTab('duel')">⚔ Duel</div>
      <div class="chat-tab tab-lounge" id="tab-lounge" role="tab" aria-selected="false"
           onclick="chatSwitchTab('lounge')">🏟 Salon</div>
    </div>

    <!-- Zone messages Duel -->
    <div class="chat-messages" id="chat-msgs-duel"
         role="log" aria-live="polite" aria-label="Messages du duel">
      <div class="chat-system-msg">⚔ Chat du duel — Les messages sont visibles par les deux joueurs</div>
    </div>

    <!-- Zone messages Salon -->
    <div class="chat-messages" id="chat-msgs-lounge" style="display:none"
         role="log" aria-live="polite" aria-label="Messages du salon">
      <div class="chat-system-msg">🏟 Salon du tournoi — Visible par tous les participants</div>
    </div>

    <!-- Réactions rapides -->
    <div style="display:flex;gap:6px;padding:6px 12px;border-top:1px solid rgba(255,255,255,.05)">
      <button class="chat-reaction-btn" onclick="chatSendReaction('👍')" aria-label="Réaction approbation">👍</button>
      <button class="chat-reaction-btn" onclick="chatSendReaction('🔥')" aria-label="Réaction enthousiasme">🔥</button>
      <button class="chat-reaction-btn" onclick="chatSendReaction('👏')" aria-label="Réaction félicitations">👏</button>
      <div style="flex:1"></div>
      <!-- Toggle message privé -->
      <button class="chat-pm-toggle" id="chat-pm-btn" onclick="chatTogglePrivate()"
              aria-label="Activer/désactiver message privé" title="Message privé">🔒 Privé</button>
    </div>

    <!-- Barre de saisie -->
    <div class="chat-input-area">
      <input class="chat-input" id="chat-input-field"
             type="text" maxlength="200"
             placeholder="Message…"
             aria-label="Écrire un message"
             onkeydown="if(event.key==='Enter')chatSend()"
             oninput="chatInputChanged(this)"/>
      <button class="chat-send-btn" id="chat-send-btn"
              onclick="chatSend()" disabled
              aria-label="Envoyer le message">➤</button>
    </div>
  </div><!-- #chat-body -->

</div><!-- .chat-panel -->

<!-- ══ FOOTER ══ -->
<footer class="app-footer" role="contentinfo" aria-label="Pied de page">
  <div class="footer-txt">© 2026 <span>REGUL ARENA</span> · Fondé par <span>Abdou NDAO</span><br>Maîtrise de la réglementation bancaire UEMOA &amp; CEMAC · Tous droits réservés</div>
  <div class="footer-bdgs"><div class="fbdg">BCEAO</div><div class="fbdg">UMOA</div><div class="fbdg">UEMOA</div><div class="fbdg">BEAC</div><div class="fbdg">COBAC</div><div class="fbdg">CEMAC</div><div class="fbdg">2026</div></div>
</footer>

<script>
/* ══════════════════════════════════════════════════════════
   i18n — Internationalisation FR / EN
   Bascule de langue avec persistance localStorage
   Utilisation : data-i18n="key" sur tout élément traduisible
══════════════════════════════════════════════════════════ */
const TRANSLATIONS={
  fr:{
    'nav.home':'Accueil','nav.ranking':'🏆 Classement','nav.about':'À propos',
    'nav.referee':'Arbitre','nav.badges':'Badges',
    'hero.eyebrow':'Quiz Réglementation bancaire UEMOA & CEMAC · 2026',
    'home.zone':'Zone réglementaire','home.mode':'Mode de jeu',
    'mode.individual':'INDIVIDUEL','mode.solo':'Solo',
    'mode.solo.desc':'Maîtrisez la réglementation à votre rythme',
    'mode.duel':'Duel','mode.duel.desc':'Affrontement réglementaire 1 contre 1',
    'arb.rules':'Règles du Quiz REGUL ARENA · Réglementation bancaire UEMOA & CEMAC',
    'arb.nq':'Nombre de questions','arb.timer':'Timer par question',
    'arb.pts':'Points par bonne réponse','arb.bonus':'Bonus réponse rapide (<10s)',
    'arb.ref':'Référence textuelle','arb.ref.val':'Affichée sur chaque question',
    'arb.texts':'Textes de référence',
    'arb.sound':'Ambiance sonore institutionnelle',
    'arb.sound.on':'Son activé','arb.sound.off':'Son désactivé',
    'arb.sound.hint':'Effets sonores lors des réponses et transitions',
    'arb.snd.intro':'Intro Arena','arb.snd.intro.sub':'Orchestral épique · 5s · À l\'accueil',
    'arb.snd.alert':'Signal Fin de Temps','arb.snd.alert.sub':'Crescendo orchestral · 5s · Avant la fin',
    'arb.snd.debrief':'Transition Régulateur','arb.snd.debrief.sub':'Cordes + Piano · 10s · Avant débriefing',
  },
  en:{
    'nav.home':'Home','nav.ranking':'🏆 Rankings','nav.about':'About',
    'nav.referee':'Referee','nav.badges':'Badges',
    'hero.eyebrow':'Banking Regulation Quiz UEMOA & CEMAC · 2026',
    'home.zone':'Regulatory zone','home.mode':'Game mode',
    'mode.individual':'INDIVIDUAL','mode.solo':'Solo',
    'mode.solo.desc':'Master banking regulation at your own pace',
    'mode.duel':'Duel','mode.duel.desc':'1v1 regulatory head-to-head',
    'arb.rules':'REGUL ARENA Quiz Rules · UEMOA & CEMAC Banking Regulation',
    'arb.nq':'Number of questions','arb.timer':'Timer per question',
    'arb.pts':'Points per correct answer','arb.bonus':'Speed bonus (<10s)',
    'arb.ref':'Regulatory reference','arb.ref.val':'Shown on each question',
    'arb.texts':'Reference texts',
    'arb.sound':'Institutional sound atmosphere',
    'arb.sound.on':'Sound ON','arb.sound.off':'Sound OFF',
    'arb.sound.hint':'Sound effects on answers and transitions',
    'arb.snd.intro':'Arena Intro','arb.snd.intro.sub':'Epic orchestral · 5s · On home',
    'arb.snd.alert':'Time\'s Up Signal','arb.snd.alert.sub':'Orchestral crescendo · 5s · Before end',
    'arb.snd.debrief':'Regulator Transition','arb.snd.debrief.sub':'Strings + Piano · 10s · Before debrief',
  }
};
let currentLang=localStorage.getItem('ra_lang')||'fr';
function t(key){return(TRANSLATIONS[currentLang]&&TRANSLATIONS[currentLang][key])||(TRANSLATIONS.fr[key])||key;}
function applyTranslations(){
  document.querySelectorAll('[data-i18n]').forEach(el=>{
    const v=t(el.getAttribute('data-i18n'));
    if(v)el.textContent=v;
  });
  const flag=document.getElementById('lang-flag');
  const code=document.getElementById('lang-code');
  if(flag)flag.textContent=currentLang==='fr'?'🇫🇷':'🇬🇧';
  if(code)code.textContent=currentLang==='fr'?'FR':'EN';
  document.documentElement.lang=currentLang;
}
function toggleLang(){
  currentLang=currentLang==='fr'?'en':'fr';
  localStorage.setItem('ra_lang',currentLang);
  applyTranslations();
  showToast(currentLang==='en'?'🇬🇧 Switched to English':'🇫🇷 Langue : Français','',2000);
}

/* ══════════════════════════════════════════════════════════
   SOUND MASTER TOGGLE — active/désactive tous les effets
══════════════════════════════════════════════════════════ */
let soundEnabled=localStorage.getItem('ra_sound')!=='off';
function toggleSoundMaster(){
  soundEnabled=!soundEnabled;
  localStorage.setItem('ra_sound',soundEnabled?'on':'off');
  updateSoundToggleUI();
  showToast(soundEnabled?(currentLang==='en'?'🔊 Sound ON':'🔊 Son activé'):(currentLang==='en'?'🔇 Sound OFF':'🔇 Son désactivé'),'',1800);
}
function updateSoundToggleUI(){
  const btn=document.getElementById('sound-master-toggle');
  const icon=document.getElementById('sound-toggle-icon');
  const lbl=document.getElementById('sound-toggle-label');
  if(!btn)return;
  btn.classList.toggle('snd-on',soundEnabled);
  btn.classList.toggle('snd-off',!soundEnabled);
  if(icon)icon.textContent=soundEnabled?'🔊':'🔇';
  if(lbl)lbl.textContent=t(soundEnabled?'arb.sound.on':'arb.sound.off');
}

const ML={solo:'Quiz Réglementation bancaire UEMOA — Solo',duel:'Quiz Réglementation bancaire UEMOA — Duel',intra:'Quiz Réglementation bancaire UEMOA — Intra-pays',inter:'Quiz Réglementation bancaire UEMOA — Inter-pays'};
const PN=['P1 · Fondements réglementaires','P2 · Conditions & Agréments','P3 · LBC-FT & Marché','P4 · Comptabilité & Prudentiel','P5 · Discipline & Finance isl.','P6 · Relations financières extérieures','B1 · Bourse BRVM',
          'C1 · Supervision bancaire CEMAC','C2 · Changes CEMAC','C3 · LBC/FT CEMAC','C4 · Paiements CEMAC','C5 · Institutions CEMAC','C6 · Microfinance CEMAC','CB1 · Actualités CEMAC 2025-2026'];
const PF=['Pack 1 — Textes fondateurs et risques','Pack 2 — Conditions, agréments, monnaie électronique, épargne, finance islamique','Pack 3 — LBC-FT, titres publics, politique monétaire, partage d\'information crédit, recours','Pack 4 — Comptabilité, prudentiel, relations extérieures, SFD, systèmes de paiement','Pack 5 — Discipline, circulaires, lettres-circulaires, reporting, dispositifs consolidés','Pack 6 — Relations financières extérieures (R06/2024) : devises, investissements, domiciliation, rapatriement, comptes en devises, or, voyageurs','Pack B1 — Bourse et Marché Financier UEMOA',
          'Pack C1 — Supervision bancaire CEMAC : COBAC, capital minimum, agrément unique, Plan OWALI','Pack C2 — Réglementation des changes CEMAC : Règlement n°2/18, BEAC, intermédiaires agréés','Pack C3 — LBC/FT CEMAC : Règlement R-2023/01, GABAC, GAFI, diligences renforcées','Pack C4 — Systèmes de paiement CEMAC : SYGMA, SYSTAC, GIMACPAY, e-CFA, crypto-actifs','Pack C5 — Institutions CEMAC : BEAC, COBAC, COSUMAF, protection consommateurs','Pack C6 — Microfinance EMF CEMAC : 3 catégories, capital minimum, gouvernance','Pack CB1 — Actualités réglementaires BEAC/COBAC 2025-2026'];
let mode='',pack=-1,cnt=5,dcnt=5,dsc=[0,0],natFlag='🇸🇳';
let pool=[],qi=0,score=0,bonus=0,streak=0,best=0,timerV=30,timerI=null,answered=false,hist=[],total=0;

/* ══ SOURCE DE VÉRITÉ — Barème (C4) ══ */
const SCORING={
  pointsParQuestion:25,
  bonusRapidite:5,
  questionsParMode:{sprint:5,endurance:10},
  maxParQuestion(){ return this.pointsParQuestion+this.bonusRapidite; },
  maxTotal(n){ return this.maxParQuestion()*n; }
};

/* ══ ZONE RÉGLEMENTAIRE ══
   QZ : zone par index de pack (même ordre que QS[]).
   Index 0-6 = UEMOA (P1-P6 + B1) · Index 7-13 = CEMAC (C1-C6 + CB1) */
const QZ=['UEMOA','UEMOA','UEMOA','UEMOA','UEMOA','UEMOA','UEMOA',
          'CEMAC','CEMAC','CEMAC','CEMAC','CEMAC','CEMAC','CEMAC'];
let selectedZone=localStorage.getItem('ra_zone')||'UEMOA';

function selectZone(z){
  selectedZone=z;
  localStorage.setItem('ra_zone',z);
  pack=-1;
  renderPacksForZone();
  checkReady();
  if(typeof window.refreshTopScores==='function') window.refreshTopScores();
}
function renderPacksForZone(){
  // Filtrage par attribut data-zone — chaque .pk déclare sa zone
  document.querySelectorAll('.pk[data-zone]').forEach(e=>{
    e.style.display=(e.dataset.zone===selectedZone)?'':'none';
    e.classList.remove('sel'); // réinitialise la sélection visuelle
  });
  // Highlight blocs de zone actifs (nouveau design dual)
  ['UEMOA','CEMAC'].forEach(z=>{
    const btn=document.getElementById('zone-'+z);
    if(!btn)return;
    if(z===selectedZone){
      btn.classList.add('active-zone');
    } else {
      btn.classList.remove('active-zone');
    }
  });
}

/* ══ QUOTA FREEMIUM ══
   30 questions gratuites pour tous.
   userHasPaid=true → quota illimité (simulé en localStorage).
   Prêt pour branchement API paiement réel en Phase 2. */
const QUOTA_FREE=Infinity; // Quota désactivé — accès illimité
const QUOTA_WARN=Infinity; // Avertissement désactivé
let questionsPlayed=parseInt(localStorage.getItem('ra_qplayed')||0);
let userHasPaid=true; // Accès illimité activé pour tous

function incrementQPlayed(){
  questionsPlayed++;
  localStorage.setItem('ra_qplayed',questionsPlayed);
  updateQuotaBar();
}
function updateQuotaBar(){
  const bar=document.getElementById('quota-bar');
  if(!bar)return;
  bar.style.display='none';return; // Quota désactivé
  if(userHasPaid){bar.style.display='none';return;}
  bar.style.display='block';
  const pct=Math.min(questionsPlayed/QUOTA_FREE*100,100);
  document.getElementById('quota-fill').style.width=pct+'%';
  document.getElementById('quota-fill').style.background=pct>=100?'var(--er)':pct>=80?'#F59E0B':'var(--ok)';
  document.getElementById('quota-txt').textContent=questionsPlayed+' / '+QUOTA_FREE+' questions gratuites utilisées';
}
function checkQuota(){
  if(questionsPlayed>=QUOTA_FREE&&!userHasPaid){
    clearInterval(timerI);
    document.getElementById('quota-modal').classList.add('show');
    return true; // bloque renderQ
  }
  return false;
}
function simulatePay(formule){
  userHasPaid=true;
  localStorage.setItem('ra_paid','true');
  document.getElementById('quota-modal').classList.remove('show');
  updateQuotaBar();
  showToast('✅ Accès débloqué','Formule '+formule+' activée — quiz illimités !',3000);
  // Reprend le quiz à la question courante (qi pointe déjà sur la bonne question)
  if(pool.length>0&&qi<pool.length)renderQ();
}

/* ══ PSEUDO & LEADERBOARD LOCAL ══
   Structure : {pseudo, score, pack, mode, date}
   Prête pour migration vers API classement global (Phase 2).
   Clé localStorage : 'ra_scores' — tableau trié, max 10 entrées. */
let userPseudo=localStorage.getItem('ra_pseudo')||null;

function setPseudo(pseudo){
  pseudo=(pseudo||'').trim();
  if(!pseudo)pseudo='Joueur';
  userPseudo=pseudo;
  localStorage.setItem('ra_pseudo',pseudo);
  document.getElementById('pseudo-modal').classList.remove('show');
  updateUserPill();
  showToast('👋 Bienvenue '+pseudo+' !','Tes scores seront enregistrés localement.',3000);
}
function updateUserPill(){
  if(!userPseudo)return;
  const av=document.getElementById('user-av');
  const disp=document.getElementById('user-pseudo-display');
  if(av)av.textContent=userPseudo.substring(0,2).toUpperCase();
  if(disp)disp.textContent=userPseudo.length>10?userPseudo.substring(0,9)+'…':userPseudo;
}
function loadScores(){try{return JSON.parse(localStorage.getItem('ra_scores')||'[]');}catch(e){return[];}}
function saveScore(scoreVal,packIdx){
  if(!userPseudo)return;
  const scores=loadScores();
  scores.push({pseudo:userPseudo,score:scoreVal,pack:PN[packIdx],mode:mode,date:new Date().toLocaleDateString('fr-FR',{day:'2-digit',month:'2-digit'})});
  scores.sort((a,b)=>b.score-a.score);
  localStorage.setItem('ra_scores',JSON.stringify(scores.slice(0,10)));
}
function renderLeaderboard(targetId){
  const scores=loadScores();
  const el=document.getElementById(targetId);
  if(!el)return;
  if(scores.length===0){el.innerHTML='<div style="text-align:center;color:var(--mu);padding:16px;font-size:13px">Aucun score enregistré — lance ton premier quiz !</div>';return;}
  const colors=['rgba(201,153,26,.18)','rgba(107,158,255,.12)','rgba(30,200,122,.1)'];
  const tcs=['#C9991A','#8BB8FF','#5ED9A0'];
  el.innerHTML=scores.map((s,i)=>`<div class="lb-item"><div class="lb-rk${i===0?' g':''}">#${i+1}</div><div class="lb-av" style="background:${colors[i]||'rgba(255,255,255,.05)'};color:${tcs[i]||'rgba(245,243,238,.52)'}">${s.pseudo.substring(0,2).toUpperCase()}</div><div class="lb-in"><b>${s.pseudo}</b><span>${s.pack} · ${s.date}</span></div><div class="lb-sc2">${s.score} pts</div></div>`).join('');
}
function goLeaderboard(){
  const lbl=document.getElementById('lb-pseudo-lbl');
  if(lbl)lbl.textContent=userPseudo?userPseudo:'tous';
  renderLeaderboard('lb-local-screen');
  showPh('ph-leaderboard');setActiveNav('nav-lb');playTransition();
}

const QS=[
[{q:"Quelle est la définition d'un établissement de crédit selon la loi bancaire UMOA ?",opts:["Entreprise offrant des services financiers","Entité habilitée à recevoir des dépôts du public et octroyer des crédits","Société anonyme opérant dans la finance","Institution agréée par le ministère des Finances"],ok:1,hint:"Cherche la notion de dépôts et crédits.",ref:"Loi uniforme portant réglementation bancaire UMOA, Art. 2",exp:"La loi bancaire UMOA définit l'établissement de crédit comme une entité habilitée à recevoir des dépôts du public et octroyer des crédits."},
{q:"Qui délivre l'agrément pour exercer en tant que banque dans l'UMOA ?",opts:["Ministère des Finances","BCEAO","Commission Bancaire","Conseil des Ministres de l'UMOA"],ok:3,hint:"C'est une décision communautaire.",ref:"Loi uniforme bancaire UMOA, Art. 15 — Procédure d'agrément",exp:"L'agrément bancaire est délivré par le Conseil des Ministres de l'UMOA sur avis conforme de la Commission Bancaire."},
{q:"Quel est le rôle principal de la Commission Bancaire de l'UMOA ?",opts:["Fixer les taux d'intérêt","Superviser les établissements de crédit","Émettre la monnaie","Gérer les systèmes de paiement"],ok:1,hint:"C'est un organe de supervision.",ref:"Convention portant création de la Commission Bancaire, Art. 3",exp:"La Commission Bancaire est chargée de superviser les établissements de crédit dans l'espace UMOA."},
{q:"Qui préside la Commission Bancaire de l'UMOA ?",opts:["Le Gouverneur de la BCEAO","Le Président du Conseil des Ministres","Un représentant des banques","Le Ministre des Finances du pays hôte"],ok:0,hint:"C'est lié à la BCEAO.",ref:"Convention Commission Bancaire UMOA, Art. 5 — Présidence",exp:"La Commission Bancaire est présidée par le Gouverneur de la BCEAO ou son représentant."},
{q:"Que signifie SFD dans le cadre réglementaire UMOA ?",opts:["Sociétés Financières Décentralisées","Systèmes Financiers Décentralisés","Services Financiers Diversifiés","Structures Financières Déléguées"],ok:1,hint:"C'est lié à la microfinance.",ref:"Loi portant réglementation des SFD, Art. 2 — Définitions",exp:"SFD signifie Systèmes Financiers Décentralisés — institutions de microfinance réglementées dans l'UMOA."},
{q:"Quelle sanction peut être appliquée en cas de non-respect de la loi bancaire ?",opts:["Suspension temporaire","Retrait d'agrément","Amende pécuniaire","Toutes les réponses ci-dessus"],ok:3,hint:"Il existe plusieurs types de sanctions.",ref:"Loi bancaire UMOA, Art. 78 à 85 — Sanctions",exp:"Les sanctions incluent l'avertissement, la suspension temporaire, le retrait d'agrément et les amendes pécuniaires."},
{q:"La Commission Bancaire est instituée par :",opts:["La BCEAO","La Convention de l'UMOA","Le Conseil des Ministres seul","Les banques commerciales"],ok:1,hint:"Cherche le texte fondateur.",ref:"Convention portant création de la Commission Bancaire de l'UMOA, 1990",exp:"La Commission Bancaire est instituée par la Convention régissant la Commission Bancaire de l'UMOA, signée en 1990."},
{q:"Les SFD doivent obtenir :",opts:["Un agrément de la BCEAO","Un agrément du Conseil des Ministres","Une autorisation du Ministère des Finances","Une simple déclaration"],ok:2,hint:"C'est une autorisation nationale.",ref:"Loi portant réglementation des SFD, Art. 6 — Autorisation d'exercice",exp:"Les SFD doivent obtenir une autorisation du Ministère des Finances, après avis de la Commission Bancaire."},
{q:"Qui gère la centrale des risques bancaires dans l'UMOA ?",opts:["La BCEAO","La Commission Bancaire","Le Ministère des Finances","Les banques elles-mêmes"],ok:0,hint:"C'est une mission de la BCEAO.",ref:"Instruction BCEAO n°019-2016 — Partage d'information crédit",exp:"La centrale des risques bancaires est gérée par la BCEAO, conformément à l'Instruction n°019-2016."},
{q:"Les décisions de la Commission Bancaire peuvent faire l'objet de recours devant :",opts:["Aucune instance","La BCEAO","Le Conseil des Ministres de l'UMOA","Les juridictions nationales uniquement"],ok:2,hint:"C'est un recours communautaire.",ref:"Convention Commission Bancaire UMOA, Art. 23 — Voies de recours",exp:"Les décisions de la Commission Bancaire peuvent faire l'objet d'un recours devant le Conseil des Ministres de l'UMOA."},
{q:"La loi bancaire UMOA fixe notamment :",opts:["Les ratios prudentiels","Les conditions de création et fonctionnement des établissements","Les modalités de supervision consolidée","Les règles de change extérieur"],ok:1,hint:"C'est lié à la création et au fonctionnement.",ref:"Loi uniforme portant réglementation bancaire UMOA, Art. 1",exp:"La loi bancaire UMOA fixe les conditions de création et de fonctionnement des établissements de crédit dans les 8 pays membres."},
{q:"La Commission Bancaire peut infliger :",opts:["Des sanctions disciplinaires uniquement","Des sanctions pécuniaires uniquement","Des retraits d'agrément uniquement","Des sanctions disciplinaires, pécuniaires et retraits d'agrément"],ok:3,hint:"Elle dispose d'un arsenal complet.",ref:"Convention Commission Bancaire UMOA, Art. 20 à 22",exp:"La Commission Bancaire peut infliger des sanctions disciplinaires, pécuniaires et procéder au retrait d'agrément."},
{q:"Les banques doivent déclarer leurs engagements à la centrale des risques :",opts:["Mensuellement","Trimestriellement","Annuellement","Aucune obligation réglementaire"],ok:0,hint:"C'est une obligation mensuelle.",ref:"Instruction BCEAO n°019-2016, Art. 8 — Périodicité",exp:"Les établissements de crédit déclarent mensuellement leurs engagements à la centrale des risques gérée par la BCEAO."},
{q:"Les SFD sont soumis à :",opts:["La réglementation bancaire classique","Une réglementation spécifique adaptée","Aucune réglementation formelle","La réglementation des assurances"],ok:1,hint:"C'est une réglementation spécifique.",ref:"Loi portant réglementation des SFD, Art. 1 — Champ d'application",exp:"Les SFD sont soumis à une réglementation spécifique adaptée à leur modèle de microfinance, distincte de la loi bancaire classique."},
{q:"Quelle obligation principale incombe aux banques vis-à-vis de la clientèle ?",opts:["Transparence des conditions de banque","Confidentialité des opérations seule","Publication des résultats financiers uniquement","Participation obligatoire au marché des titres publics"],ok:0,hint:"C'est lié aux conditions de banque.",ref:"Instruction BCEAO n°004-2018 — Conditions de banque, Art. 3",exp:"Les banques doivent assurer la transparence des conditions de banque pour garantir la protection des clients, conformément à l'Instruction BCEAO n°004-2018."}],
[{q:"Que doivent préciser les banques dans leurs conditions de banque ?",opts:["Les taux d'intérêt et frais","Les ratios prudentiels","Les règles de change","Les sanctions disciplinaires"],ok:0,hint:"C'est lié à la transparence envers la clientèle.",ref:"Instruction BCEAO n°004-2018 — Conditions de banque, Art. 5",exp:"Les conditions de banque doivent préciser les taux d'intérêt débiteurs et créditeurs, ainsi que les frais et commissions appliqués."},
{q:"Les conditions de banque doivent être :",opts:["Publiées au Journal Officiel","Communiquées aux clients","Validées par la Commission Bancaire","Approuvées par le Ministère des Finances"],ok:1,hint:"C'est une obligation vis-à-vis des clients.",ref:"Instruction BCEAO n°004-2018, Art. 7 — Obligation de communication",exp:"Les conditions de banque doivent être communiquées aux clients avant toute opération, par voie d'affichage et par remise d'un document."},
{q:"Avant d'ouvrir une banque, il faut obligatoirement :",opts:["Un agrément uniquement","Une autorisation préalable uniquement","Un avis de la BCEAO uniquement","Agrément, autorisation préalable et avis de la BCEAO"],ok:3,hint:"Plusieurs étapes sont nécessaires.",ref:"Loi bancaire UMOA, Art. 15 à 22 — Procédure d'agrément",exp:"L'ouverture d'une banque dans l'UMOA nécessite un agrément du Conseil des Ministres, une autorisation préalable et un avis favorable de la BCEAO."},
{q:"La monnaie électronique dans l'UEMOA est émise par :",opts:["Les banques exclusivement","Les établissements de monnaie électronique agréés","Les compagnies d'assurance","Les ministères des Finances"],ok:1,hint:"C'est lié à l'agrément spécifique.",ref:"Instruction BCEAO n°008/2015 — Monnaie électronique, Art. 6",exp:"La monnaie électronique est émise par des établissements de monnaie électronique (EME) spécifiquement agréés par la BCEAO."},
{q:"La monnaie électronique représente :",opts:["Un dépôt bancaire classique","Une valeur stockée électroniquement adossée à des fonds reçus","Une obligation de l'État","Un titre public"],ok:1,hint:"C'est une valeur stockée.",ref:"Instruction BCEAO n°008/2015, Art. 2 — Définition",exp:"La monnaie électronique est une valeur monétaire stockée électroniquement, adossée à des fonds reçus, représentant une créance sur l'émetteur."},
{q:"Les émetteurs de monnaie électronique doivent :",opts:["Être agréés uniquement","Respecter les règles prudentielles uniquement","Assurer la sécurité des systèmes uniquement","Être agréés, respecter les règles prudentielles et assurer la sécurité"],ok:3,hint:"C'est un cadre complet.",ref:"Instruction BCEAO n°008/2015, Art. 9 à 14 — Obligations des EME",exp:"Les EME doivent être agréés par la BCEAO, respecter les exigences prudentielles et garantir la sécurité des systèmes et des fonds."},
{q:"L'épargne réglementée est encadrée par :",opts:["La BCEAO","La Commission Bancaire","Le Conseil des Ministres","Les banques elles-mêmes"],ok:0,hint:"C'est une mission de la BCEAO.",ref:"Instruction BCEAO — Conditions de banque, volet épargne réglementée",exp:"L'épargne réglementée est encadrée par la BCEAO, qui fixe les conditions et les taux applicables aux produits d'épargne réglementée."},
{q:"Les taux de l'épargne réglementée dans l'UEMOA sont :",opts:["Fixés librement par les banques","Fixés par la BCEAO","Déterminés par le marché","Fixés par le Ministère des Finances"],ok:1,hint:"C'est une décision de la BCEAO.",ref:"Instruction BCEAO n°004-2018, Art. 4 — Taux réglementés",exp:"Les taux de l'épargne réglementée sont fixés par la BCEAO et s'imposent à tous les établissements de crédit de l'espace UEMOA."},
{q:"L'agrément bancaire dans l'UMOA vise à :",opts:["Assurer uniquement la solvabilité","Uniquement garantir la transparence","Uniquement protéger les clients","Assurer la solvabilité, la transparence et la protection des clients"],ok:3,hint:"C'est un objectif global.",ref:"Loi bancaire UMOA, Art. 15 — Objectifs de l'agrément",exp:"L'agrément bancaire vise à assurer la solvabilité des établissements, la transparence des opérations et la protection des clients."},
{q:"La modification des conditions de banque doit être :",opts:["Soumise à la BCEAO pour approbation","Soumise au Conseil des Ministres","Notifiée aux clients dans un délai raisonnable","Approuvée par la Commission Bancaire"],ok:2,hint:"C'est une obligation de notification.",ref:"Instruction BCEAO n°004-2018, Art. 8 — Modification des conditions",exp:"Toute modification des conditions de banque doit être notifiée aux clients dans un délai préalable suffisant."},
{q:"Les demandes d'agrément bancaire doivent inclure :",opts:["Le capital social uniquement","Le plan d'affaires uniquement","Les statuts uniquement","Capital social, plan d'affaires, statuts et autres pièces réglementaires"],ok:3,hint:"C'est un dossier complet.",ref:"Loi bancaire UMOA, Art. 17 — Dossier d'agrément",exp:"Le dossier d'agrément comprend le capital social, le plan d'affaires, les statuts, la composition de l'actionnariat et les CV des dirigeants."},
{q:"La monnaie électronique est utilisée pour :",opts:["Les paiements électroniques","Les crédits bancaires","Les dépôts à terme","Les souscriptions de titres publics"],ok:0,hint:"C'est lié aux paiements.",ref:"Instruction BCEAO n°008/2015, Art. 3 — Usages",exp:"La monnaie électronique est utilisée pour les paiements électroniques, transferts de fonds et services financiers mobiles."},
{q:"Les conditions de banque concernent :",opts:["Les opérations de crédit uniquement","Les opérations de dépôt uniquement","Les services bancaires uniquement","Toutes les opérations et services bancaires"],ok:3,hint:"Elles couvrent l'ensemble des services.",ref:"Instruction BCEAO n°004-2018, Art. 2 — Champ d'application",exp:"Les conditions de banque s'appliquent à l'ensemble des opérations et services bancaires : crédits, dépôts, services et produits."}],
[{q:"Quel est l'objectif principal de la réglementation LBC-FT ?",opts:["Protéger les clients","Prévenir l'utilisation du système financier à des fins criminelles","Assurer la solvabilité des banques","Encadrer les systèmes de paiement"],ok:1,hint:"C'est lié à la prévention des activités criminelles.",ref:"Directive UMOA n°001-2015 relative à la LBC-FT, Art. 1",exp:"La réglementation LBC-FT vise à prévenir et détecter le blanchiment de capitaux et le financement du terrorisme dans le système financier UMOA."},
{q:"Les déclarations de soupçon (DOS) sont adressées à :",opts:["La BCEAO","La Commission Bancaire","La CENTIF","Le Conseil des Ministres"],ok:2,hint:"C'est une cellule nationale de renseignement financier.",ref:"Directive UMOA n°001-2015, Art. 38 à 40 — Déclarations de soupçon",exp:"Les déclarations de soupçon doivent être adressées à la CENTIF (Cellule nationale de traitement des informations financières) dans les 48 heures."},
{q:"La réglementation LBC-FT impose en priorité :",opts:["La connaissance du client (KYC)","La transparence des conditions de banque","La fixation des taux d'intérêt","La supervision consolidée"],ok:0,hint:"C'est lié au KYC.",ref:"Directive UMOA n°001-2015, Art. 13 à 20 — Vigilance client (KYC)",exp:"La réglementation LBC-FT impose une vigilance basée sur la connaissance du client (KYC), adaptée au niveau de risque de chaque client."},
{q:"Les titres publics de l'UMOA sont émis par :",opts:["Les banques commerciales","Les États membres de l'UMOA","La BCEAO directement","Les compagnies financières"],ok:1,hint:"C'est lié aux États.",ref:"Cadre juridique UEMOA — Marché régional des titres publics",exp:"Les titres publics (bons du Trésor et obligations) sont émis par les États membres de l'UMOA pour financer leurs budgets."},
{q:"Le marché régional des titres publics de l'UMOA fonctionne par :",opts:["Appels d'offres (adjudications)","Transactions de gré à gré uniquement","Fixation administrative des taux","Ententes entre banques"],ok:0,hint:"C'est lié aux adjudications.",ref:"Instruction BCEAO — Marché des titres publics, Art. 12",exp:"Le marché fonctionne par appels d'offres (adjudications) organisés par la BCEAO sur le marché régional des titres publics de l'UMOA."},
{q:"La politique monétaire de l'UMOA est mise en œuvre par :",opts:["La Commission Bancaire","La BCEAO","Le Conseil des Ministres seul","Les banques commerciales"],ok:1,hint:"C'est une mission statutaire de la BCEAO.",ref:"Statuts de la BCEAO, Art. 8 — Mission principale",exp:"La politique monétaire est mise en œuvre par la BCEAO, dont la mission principale est la stabilité des prix dans l'UMOA."},
{q:"La politique monétaire de l'UMOA vise à :",opts:["Assurer la stabilité des prix","Protéger les clients bancaires","Encadrer les établissements de crédit","Fixer les conditions de banque"],ok:0,hint:"C'est lié à la stabilité des prix.",ref:"Statuts de la BCEAO, Art. 8 — Objectif de stabilité des prix",exp:"La politique monétaire vise à assurer la stabilité des prix dans l'espace UMOA, objectif principal de la BCEAO."},
{q:"Le partage d'information sur le crédit dans l'UMOA vise à :",opts:["Protéger les clients","Réduire l'asymétrie d'information entre prêteurs","Fixer les taux d'intérêt","Encadrer les SFD"],ok:1,hint:"C'est lié à l'information de crédit.",ref:"Instruction BCEAO n°019-2016 — BIC, Art. 1 — Objectif",exp:"Le partage d'information sur le crédit via le BIC vise à réduire l'asymétrie d'information et améliorer l'accès au crédit."},
{q:"Le non-respect des obligations LBC-FT entraîne :",opts:["Des sanctions disciplinaires uniquement","Des sanctions pécuniaires uniquement","Un retrait d'agrément uniquement","Sanctions disciplinaires, pécuniaires et éventuellement retrait d'agrément"],ok:3,hint:"Il existe plusieurs types de sanctions.",ref:"Directive UMOA n°001-2015, Art. 71 à 76 — Sanctions",exp:"Le non-respect des obligations LBC-FT entraîne des sanctions disciplinaires et pécuniaires, pouvant aller jusqu'au retrait d'agrément."},
{q:"Les titres publics servent à :",opts:["Financer les budgets des États membres","Assurer la solvabilité des banques","Encadrer les SFD","Fixer les taux d'intérêt"],ok:0,hint:"C'est lié au financement des États.",ref:"Cadre UEMOA — Marché des titres publics, objectif",exp:"Les titres publics servent à financer les besoins de trésorerie et les investissements des budgets des États membres de l'UMOA."},
{q:"Les interventions de la BCEAO sur le marché monétaire se font par :",opts:["Opérations d'open market","Sanctions disciplinaires","Conditions de banque","Comptes dormants"],ok:0,hint:"C'est lié aux opérations de marché.",ref:"Statuts BCEAO, Art. 30 — Instruments de politique monétaire",exp:"La BCEAO intervient principalement par des opérations d'open market (adjudications, prises en pension) pour réguler la liquidité."},
{q:"Les banques doivent transmettre leurs données de crédit à la BCEAO :",opts:["Mensuellement","Trimestriellement","Annuellement","Aucune obligation"],ok:0,hint:"C'est une obligation mensuelle.",ref:"Instruction BCEAO n°019-2016, Art. 8 — Périodicité de déclaration",exp:"Les établissements de crédit doivent transmettre mensuellement leurs données de crédit à la BCEAO pour la centrale des risques."}],
[{q:"La réglementation prudentielle dans l'UMOA fixe :",opts:["Les ratios de solvabilité","Les conditions de banque","Les sanctions disciplinaires","Les taux d'intérêt du marché"],ok:0,hint:"C'est lié aux ratios.",ref:"Instruction BCEAO n°026-2021 — Réglementation prudentielle",exp:"La réglementation prudentielle BCEAO fixe notamment les ratios de solvabilité, de liquidité et les normes de fonds propres."},
{q:"Le ratio de solvabilité minimum exigé dans l'UMOA est de :",opts:["5%","8%","10%","15%"],ok:1,hint:"C'est le standard international adapté.",ref:"Instruction BCEAO n°026-2021, Art. 14 — Ratio de solvabilité",exp:"Le ratio de solvabilité minimum est fixé à 8% des actifs pondérés par le risque, conformément à Bâle II/III adapté à l'UMOA."},
{q:"Les banques de l'UMOA doivent respecter :",opts:["Le ratio de liquidité uniquement","Le ratio de solvabilité uniquement","Le coussin de fonds propres uniquement","Ratio de liquidité, solvabilité et coussin de fonds propres"],ok:3,hint:"C'est un cadre prudentiel complet.",ref:"Instruction BCEAO n°026-2021, Art. 12 à 18 — Dispositif prudentiel",exp:"Le dispositif prudentiel BCEAO impose le respect simultané du ratio de liquidité, du ratio de solvabilité et du coussin de conservation des fonds propres."},
{q:"La supervision prudentielle dans l'UMOA est assurée par :",opts:["La BCEAO seule","La Commission Bancaire","Le Conseil des Ministres","Les banques elles-mêmes"],ok:1,hint:"C'est lié à la Commission Bancaire.",ref:"Convention Commission Bancaire UMOA, Art. 3 — Mission de supervision",exp:"La supervision prudentielle est assurée par la Commission Bancaire de l'UMOA, chargée du contrôle des établissements de crédit."},
{q:"Le contrôle des changes dans l'UEMOA est assuré par :",opts:["La BCEAO","La Commission Bancaire","Le Conseil des Ministres","Les banques commerciales"],ok:0,hint:"C'est une mission de la BCEAO.",ref:"Réglementation des relations financières extérieures UEMOA — Art. 4",exp:"Le contrôle des changes est assuré par la BCEAO, qui supervise les opérations de change et les transferts internationaux dans l'UEMOA."},
{q:"Les transferts de fonds à l'étranger dans l'UEMOA doivent être :",opts:["Libres sans contrainte","Déclarés selon la réglementation","Interdits sauf dérogation","Sans obligation formelle"],ok:1,hint:"C'est lié à la déclaration obligatoire.",ref:"Réglementation des relations financières extérieures UEMOA, Art. 12",exp:"Les transferts de fonds à l'étranger doivent être déclarés conformément à la réglementation des relations financières extérieures de l'UEMOA."},
{q:"Quel système de paiement la BCEAO gère-t-elle pour les règlements interbancaires de gros montants ?",opts:["STAR-UEMOA","SWIFT","Visa","GIM-UEMOA"],ok:0,hint:"C'est le système RTGS régional.",ref:"Cadre des systèmes de paiement BCEAO — STAR-UEMOA",exp:"STAR-UEMOA est le système de règlement brut en temps réel (RTGS) géré par la BCEAO pour les transactions interbancaires de gros montants."},
{q:"Un dysfonctionnement des systèmes de paiement peut générer :",opts:["Un risque systémique","Un risque de crédit isolé","Un risque de marché mineur","Un risque de liquidité uniquement"],ok:0,hint:"Il peut affecter tout le système financier.",ref:"Cadre de surveillance des systèmes de paiement BCEAO, Art. 8",exp:"Un dysfonctionnement des systèmes de paiement peut générer un risque systémique affectant l'ensemble du système financier régional."},
{q:"La réglementation des SFD dans l'UMOA fixe :",opts:["Des ratios prudentiels spécifiques adaptés","Les conditions de banque classiques","Les mêmes sanctions que les banques","Les taux d'intérêt du marché"],ok:0,hint:"C'est lié aux ratios spécifiques.",ref:"Loi portant réglementation des SFD, Art. 28 — Ratios prudentiels",exp:"La réglementation SFD fixe des ratios prudentiels spécifiques (solvabilité, liquidité, endettement) adaptés à la microfinance."},
{q:"Les normes comptables de l'UMOA pour les banques sont inspirées de :",opts:["IFRS","US GAAP","Normes locales exclusivement","Aucune norme internationale"],ok:0,hint:"C'est lié aux normes internationales.",ref:"Plan comptable bancaire UEMOA — Référentiel comptable",exp:"Le plan comptable bancaire de l'UMOA est inspiré des IFRS, adapté au contexte régional par la BCEAO et la Commission Bancaire."},
{q:"Quel instrument est utilisé pour les paiements internationaux transfrontaliers ?",opts:["SWIFT","SEPA","Mobile Money uniquement","STAR-UEMOA uniquement"],ok:0,hint:"C'est un réseau de messagerie financière mondial.",ref:"Convention BCEAO — Paiements transfrontaliers",exp:"SWIFT est le réseau de messagerie financière internationale utilisé pour les paiements transfrontaliers entre établissements de crédit."},
{q:"La réglementation comptable des établissements de crédit UMOA fixe :",opts:["Les ratios prudentiels","Les normes de présentation des états financiers","Les conditions de banque","Les sanctions disciplinaires"],ok:1,hint:"C'est lié aux états financiers.",ref:"Plan comptable bancaire de l'UMOA — Présentation",exp:"La réglementation comptable fixe les normes de présentation des états financiers, imposées à tous les établissements de crédit de l'UMOA."},
{q:"Quel organe supervise les systèmes de paiement dans l'UMOA ?",opts:["BCEAO","Commission Bancaire","Banque mondiale","Conseil des Ministres"],ok:0,hint:"C'est la banque centrale régionale.",ref:"Statuts BCEAO, Art. 34 — Surveillance des systèmes de paiement",exp:"La BCEAO supervise les systèmes de paiement dans l'UMOA pour garantir leur sécurité, leur efficacité et leur bon fonctionnement."}],
[{q:"Les circulaires de la Commission Bancaire de l'UMOA servent à :",opts:["Fixer les taux d'intérêt","Préciser l'application des textes réglementaires","Encadrer directement les clients","Publier les états financiers des banques"],ok:1,hint:"C'est lié à l'interprétation et l'application.",ref:"Procédure d'émission des circulaires — Commission Bancaire UMOA",exp:"Les circulaires précisent les modalités d'application des textes réglementaires et constituent une doctrine d'interprétation officielle."},
{q:"Les circulaires de la Commission Bancaire ont une valeur :",opts:["Indicative uniquement","Obligatoire pour les établissements assujettis","Optionnelle selon les établissements","Sans valeur légale formelle"],ok:1,hint:"C'est une obligation réglementaire.",ref:"Convention Commission Bancaire UMOA, Art. 8 — Pouvoirs normatifs",exp:"Les circulaires ont une valeur obligatoire pour tous les établissements assujettis à la supervision de la Commission Bancaire."},
{q:"Le canevas de reporting prudentiel de l'UMOA garantit :",opts:["La comparabilité des données entre établissements","La solvabilité des banques automatiquement","La fixation des taux d'intérêt","La protection des clients"],ok:0,hint:"C'est lié à la comparabilité et standardisation.",ref:"Instruction BCEAO — Canevas de reporting prudentiel, Art. 2",exp:"Le canevas de reporting prudentiel garantit la comparabilité et l'homogénéité des données transmises par l'ensemble des établissements."},
{q:"Le reporting prudentiel des établissements de crédit UMOA est transmis :",opts:["Mensuellement","Trimestriellement","Annuellement uniquement","Sans obligation périodique"],ok:1,hint:"C'est une obligation trimestrielle.",ref:"Instruction BCEAO — Reporting prudentiel, Art. 5 — Périodicité",exp:"Le reporting prudentiel est transmis trimestriellement à la Commission Bancaire pour permettre la surveillance de la situation financière des établissements."},
{q:"Quel principe fondamental distingue la finance islamique de la finance conventionnelle ?",opts:["Interdiction du riba (intérêt)","Utilisation libre des instruments dérivés","Taux d'usure plafonné uniquement","Liberté totale des taux d'intérêt"],ok:0,hint:"La finance islamique est fondée sur la charia.",ref:"Instruction BCEAO n°008/2017 — Finance islamique, Art. 1",exp:"L'interdiction du riba (intérêt) est le principe fondamental distinguant la finance islamique, conformément à l'Instruction BCEAO n°008/2017."},
{q:"Quel produit de finance islamique est un contrat de partenariat à partage de bénéfices ?",opts:["Murabaha","Mudaraba","Ijara","Sukuk"],ok:1,hint:"Il s'agit d'un financement participatif.",ref:"Instruction BCEAO n°008/2017 — Produits islamiques, Art. 8",exp:"La Mudaraba est un contrat de partenariat où l'investisseur fournit le capital (Rab al-Mal) et l'entrepreneur apporte son expertise (Mudarib)."},
{q:"Les Sukuk dans la finance islamique sont assimilables à :",opts:["Des certificats adossés à des actifs tangibles conformes à la charia","Des actions ordinaires","Des dépôts à terme conventionnels","Des produits dérivés"],ok:0,hint:"C'est l'équivalent islamique des obligations.",ref:"Instruction BCEAO n°008/2017 — Sukuk, Art. 12",exp:"Les Sukuk sont des certificats d'investissement adossés à des actifs réels ou des flux de revenus, conformes aux principes de la charia."},
{q:"Quel délai est imposé pour introduire un recours contre une décision de la Commission Bancaire ?",opts:["15 jours","30 jours","45 jours","60 jours"],ok:1,hint:"Le délai est d'un mois.",ref:"Convention Commission Bancaire UMOA, Art. 23 — Délai de recours",exp:"Les recours contre les décisions de la Commission Bancaire doivent être introduits dans les 30 jours suivant la notification de la décision."},
{q:"Le recours contre une décision de la Commission Bancaire a-t-il un effet suspensif ?",opts:["Oui, toujours","Non, la décision continue de s'appliquer","Seulement pour les sanctions pécuniaires","Seulement pour les retraits d'agrément"],ok:1,hint:"La décision reste applicable pendant le recours.",ref:"Convention Commission Bancaire UMOA, Art. 23 — Effet du recours",exp:"Le recours n'a pas d'effet suspensif : la décision de la Commission Bancaire continue de produire ses effets pendant l'examen du recours."},
{q:"Les procédures disciplinaires de la Commission Bancaire de l'UMOA visent à :",opts:["Encadrer les clients","Sanctionner les établissements en infraction réglementaire","Fixer les taux d'intérêt","Assurer la solvabilité automatique des banques"],ok:1,hint:"C'est lié aux infractions réglementaires.",ref:"Convention Commission Bancaire UMOA, Art. 18 — Procédures disciplinaires",exp:"Les procédures disciplinaires visent à sanctionner les établissements qui ne respectent pas la réglementation bancaire et prudentielle en vigueur."},
{q:"Quel organe valide la conformité charia des produits financiers islamiques ?",opts:["Conseil de la BCEAO","Sharia Board (Comité charia)","Commission Bancaire de l'UMOA","Banque mondiale"],ok:1,hint:"C'est un comité religieux spécialisé.",ref:"Instruction BCEAO n°008/2017, Art. 6 — Comité de conformité charia",exp:"Le Sharia Board (Comité de conformité charia) est chargé de vérifier que les produits financiers respectent les principes islamiques."},
{q:"Qu'entend-on par supervision bancaire sur base consolidée ?",opts:["Contrôle d'une seule filiale","Contrôle de l'ensemble du groupe bancaire et de ses filiales","Contrôle des clients uniquement","Contrôle des dépôts uniquement"],ok:1,hint:"Elle concerne les groupes bancaires avec filiales.",ref:"Instruction BCEAO n°005-2017 — Supervision consolidée, Art. 2",exp:"La supervision consolidée vise à contrôler l'ensemble du groupe bancaire, y compris ses filiales, pour évaluer les risques au niveau global."},
{q:"Les sanctions disciplinaires de la Commission Bancaire peuvent aller jusqu'à :",opts:["Un simple avertissement uniquement","Un retrait d'agrément","Une suspension temporaire uniquement","Avertissement, suspension, retrait d'agrément selon la gravité"],ok:3,hint:"Il existe plusieurs niveaux croissants.",ref:"Convention Commission Bancaire UMOA, Art. 20 — Échelle des sanctions",exp:"Les sanctions sont graduelles : avertissement, blâme, suspension de dirigeants, interdiction d'opérations, retrait partiel ou total d'agrément."},
{q:"Le canevas de reporting prudentiel UMOA fixe :",opts:["Les formats standardisés de transmission des états prudentiels","Les conditions de banque","Les sanctions disciplinaires","Les taux d'intérêt des crédits"],ok:0,hint:"C'est lié aux formats et modèles standardisés.",ref:"Instruction BCEAO — Canevas de reporting, Art. 3",exp:"Le canevas de reporting prudentiel fixe les formats, modèles et délais standardisés pour la transmission des états prudentiels à la Commission Bancaire."},
{q:"Le mécanisme islamique Takaful remplace :",opts:["Le crédit bancaire conventionnel","L'assurance classique","Les titres publics","Les dépôts à terme"],ok:1,hint:"C'est une assurance coopérative islamique.",ref:"Instruction BCEAO n°008/2017, Art. 14 — Takaful",exp:"Le Takaful est une forme d'assurance islamique fondée sur la mutualisation et la solidarité entre participants, conforme aux principes de la charia."}],
/* QS[5] — Pack P6 · Relations financières extérieures · R06/2024/CM/UEMOA */
[{q:"Le texte qui régit aujourd'hui les relations financières extérieures des États membres de l'UEMOA est :",opts:["Le Règlement n° 09/2010/CM/UEMOA du 1er octobre 2010","Le Règlement n° 06/2024/CM/UEMOA du 20 décembre 2024","La Loi portant réglementation bancaire UMOA","Les Statuts de la BCEAO"],ok:1,hint:"C'est un règlement adopté fin 2024 à Bamako.",ref:"R06/2024, Art. 35 — Disposition abrogatoire",exp:"Le Règlement n° 06/2024/CM/UEMOA, signé à Bamako le 20 décembre 2024 par le Président du Conseil des Ministres, abroge et remplace le Règlement n° 09/2010/CM/UEMOA du 1er octobre 2010."},
{q:"Concernant les mouvements de capitaux entre États membres de l'UEMOA, le Règlement R06/2024 dispose que :",opts:["Ils sont soumis à autorisation préalable du Ministre chargé des Finances","Ils nécessitent une domiciliation auprès d'un intermédiaire agréé","Ils sont libres et sans restriction, sous réserve de la réglementation LBC/FT","Ils sont plafonnés à 75% de l'opération"],ok:2,hint:"Liberté de circulation, mais avec une réserve liée à la lutte anti-blanchiment.",ref:"R06/2024, Art. 3 — Liberté des mouvements de capitaux",exp:"Les mouvements de capitaux entre États membres de l'UEMOA sont libres et sans restriction aucune, sans préjudice des dispositions de la réglementation relative à la lutte contre le blanchiment de capitaux, le financement du terrorisme et de la prolifération des armes de destruction massive."},
{q:"Selon le R06/2024, qu'est-ce qu'un investissement direct ?",opts:["Toute prise de participation dans une société, sans seuil minimum","Une prise de participation supérieure à 51% du capital","L'acquisition d'actifs non financiers ou la prise de participation d'au moins 10% du capital","Tout placement obligataire à plus d'un an"],ok:2,hint:"Le seuil distingue investissement direct et investissement de portefeuille.",ref:"R06/2024, Art. 2 (points 43 et 44) — Définitions",exp:"L'investissement direct est défini comme l'acquisition d'actifs non financiers ou la prise de participation d'au moins 10% du capital d'une société. En dessous de ce seuil, il s'agit d'un investissement de portefeuille."},
{q:"Au sens du R06/2024, combien de centres d'intérêt économique prédominant une personne peut-elle posséder ?",opts:["Un seul","Deux maximum","Autant qu'elle le souhaite, dans la limite des États UEMOA","La notion ne s'applique qu'aux personnes morales"],ok:0,hint:"Le règlement est très clair sur ce point — un seul lieu de référence.",ref:"R06/2024, Art. 2 (point 14) — Centre d'intérêt économique prédominant",exp:"Le centre d'intérêt économique prédominant est le lieu où une personne physique ou morale exerce sa principale activité économique. Le règlement précise expressément que nul ne peut posséder plus d'un centre d'intérêt économique prédominant."},
{q:"Qui peut conférer la qualité d'intermédiaire agréé à une banque dans l'UEMOA ?",opts:["La BCEAO seule, par décision interne","La Commission Bancaire UMOA","Le Conseil des Ministres de l'UEMOA","Le Ministre chargé des Finances par arrêté, après avis conforme de la BCEAO"],ok:3,hint:"Décision nationale, mais avec un avis communautaire obligatoire.",ref:"R06/2024, Annexe I, Art. 9 — Qualité d'intermédiaire agréé",exp:"La qualité d'intermédiaire agréé est conférée par arrêté du Ministre chargé des Finances de l'État membre concerné, après avis conforme de la BCEAO."},
{q:"Selon le R06/2024, quelles importations de biens doivent faire l'objet d'une domiciliation auprès d'un intermédiaire agréé ?",opts:["Toutes les importations sans exception","Toutes, sauf celles dont la valeur est inférieure ou égale au plafond fixé par la BCEAO, les importations sans paiement et certains biens listés en annexe","Uniquement les importations en provenance d'États non-membres de la CEDEAO","Uniquement les importations de biens d'équipement industriel"],ok:1,hint:"Le principe est large, avec trois catégories d'exceptions précises.",ref:"R06/2024, Annexe II, Art. 3 — Domiciliation des importations",exp:"Toute importation de biens doit faire l'objet d'une domiciliation, à l'exception : (1) des importations d'une valeur inférieure ou égale à un plafond fixé par la BCEAO, (2) des importations sans paiement soumises au visa préalable de la Structure chargée des finances extérieures, et (3) des importations des biens énumérés à l'Annexe IV du Règlement."},
{q:"Lorsqu'un opérateur économique résident exporte des biens vers l'étranger, à quoi est-il tenu concernant les recettes ?",opts:["À les conserver librement sur un compte à l'étranger","À les rapatrier uniquement si le montant excède 10 millions de FCFA","À les rapatrier dans un délai libre, sans contrainte","À encaisser et rapatrier l'intégralité des sommes auprès d'un intermédiaire agréé dans le pays d'exportation"],ok:3,hint:"Le règlement vise à préserver les réserves de change de l'Union — l'intégralité doit revenir.",ref:"R06/2024, Art. 11 et Annexe II, Art. 15 — Rapatriement des recettes",exp:"Les opérateurs économiques résidents sont tenus d'encaisser et de rapatrier dans le pays d'exportation, auprès d'un intermédiaire agréé, l'intégralité des sommes provenant des exportations de biens et services à l'étranger, dans les conditions et délais fixés par la BCEAO."},
{q:"L'ouverture d'un compte intérieur en devises ou d'un compte à l'étranger par un résident UEMOA est :",opts:["Libre, sans aucune formalité","Soumise à simple déclaration auprès de la BCEAO","Soumise à autorisation préalable du Ministre chargé des Finances, après avis conforme de la BCEAO","Interdite en toutes circonstances"],ok:2,hint:"Double validation : autorité nationale + avis communautaire.",ref:"R06/2024, Art. 7 — Détention de comptes en devises par les résidents",exp:"L'ouverture par les résidents de comptes intérieurs en devises ou de comptes à l'étranger est soumise à l'autorisation préalable du Ministre chargé des Finances, après avis conforme de la BCEAO. L'ouverture des comptes à l'étranger au nom des représentations diplomatiques nationales n'est toutefois soumise à aucune restriction."},
{q:"Pour les paiements au titre des opérations courantes, quelle est la règle concernant les pièces justificatives ?",opts:["Toujours obligatoires, quel que soit le montant","Obligatoires sauf en dessous d'un seuil fixé par la BCEAO, sans préjudice de la réglementation LBC/FT","Jamais exigées entre résidents UEMOA","Exigées uniquement pour les transferts en devises hors zone CFA"],ok:1,hint:"Le règlement prévoit une dispense pour les petits montants, mais avec une réserve LBC/FT.",ref:"R06/2024, Art. 9 — Paiements au titre des opérations courantes",exp:"Les paiements au titre des opérations courantes sont librement exécutés sur la base de pièces justificatives. Sont dispensés de cette exigence les transferts dont les montants n'excèdent pas un seuil fixé par la BCEAO, sans préjudice des dispositions relatives à la lutte contre le blanchiment de capitaux, le financement du terrorisme et de la prolifération des armes de destruction massive."},
{q:"Qui autorise l'ouverture de comptes étrangers libellés en francs CFA ou en devises au profit de non-résidents ?",opts:["Le Ministre chargé des Finances","La BCEAO, après autorisation préalable","La banque domiciliataire, sous sa propre responsabilité","L'AMF-UMOA pour les comptes en devises et la BCEAO pour les comptes en CFA"],ok:1,hint:"C'est l'autorité monétaire qui valide directement l'accueil de capitaux non-résidents.",ref:"R06/2024, Art. 6 et Annexe II, Art. 55 — Comptes étrangers",exp:"L'ouverture par les intermédiaires agréés de comptes étrangers libellés en francs CFA ou en devises au profit de non-résidents est soumise à l'autorisation préalable de la BCEAO, dans les conditions fixées à l'Annexe II du Règlement."},
{q:"Quelle proportion minimale d'un investissement à l'étranger réalisé par un résident UEMOA doit être financée par un emprunt ou une mobilisation de ressources à l'étranger ?",opts:["50%","60%","100%","75%"],ok:3,hint:"C'est une règle clé du dispositif, qui vise à protéger les réserves de change.",ref:"R06/2024, Art. 12, alinéa 2 — Quote-part de financement extérieur",exp:"L'opération d'investissement à l'étranger doit être financée à hauteur de 75% au moins par un emprunt ou toute autre forme de mobilisation de ressources à l'étranger. Cette règle vise à préserver les réserves de change de l'Union."},
{q:"Concernant la constitution d'investissements directs étrangers ou de portefeuille dans un État membre de l'UEMOA par un non-résident, le R06/2024 dispose que :",opts:["Elle est libre, sous réserve des formalités administratives nationales éventuelles","Elle est subordonnée à une autorisation préalable du Ministre chargé des Finances","Elle est soumise au plafond de 75% de financement extérieur","Elle est interdite dans le secteur bancaire"],ok:0,hint:"La logique du règlement est d'attirer les capitaux entrants, donc plus souple que pour les sorties.",ref:"R06/2024, Art. 15, alinéa 1 — Investissements étrangers entrants",exp:"La constitution d'investissements directs étrangers ou de portefeuille dans un État membre de l'UEMOA est libre, sous réserve, le cas échéant, des dispositions nationales régissant les formalités administratives particulières."},
{q:"Un résident UEMOA peut-il librement contracter un emprunt auprès d'un non-résident ?",opts:["Non, autorisation préalable obligatoire dans tous les cas","Oui, sans aucune obligation","Uniquement si le prêteur est domicilié dans la zone CEDEAO","Oui librement, mais avec obligation de déclaration statistique au Ministère chargé des Finances et à la BCEAO"],ok:3,hint:"Liberté principale + obligation déclarative à des fins statistiques.",ref:"R06/2024, Art. 16, alinéas 1 et 2 — Emprunts à l'étranger",exp:"Les résidents peuvent librement contracter des emprunts auprès de non-résidents. Tous les emprunts à l'étranger sont toutefois soumis à une obligation de déclaration statistique au Ministère chargé des Finances et à la BCEAO sous forme de lettre, dans un délai fixé par la Banque Centrale."},
{q:"L'importation et l'exportation d'or en provenance ou à destination de l'étranger sont :",opts:["Totalement libres","Soumises à autorisation préalable du Ministre chargé des Finances ou de l'Autorité nationale compétente, sauf exceptions limitées","Soumises à autorisation de la BCEAO uniquement","Réservées exclusivement au Trésor public"],ok:1,hint:"Régime d'autorisation, avec quelques dispenses très précises (Trésor, BCEAO, voyageurs).",ref:"R06/2024, Art. 20 — Importation et exportation d'or",exp:"L'importation et l'exportation d'or sont soumises à l'autorisation préalable du Ministre chargé des Finances ou de toute autre Autorité nationale compétente. Sont toutefois dispensées : les opérations effectuées par le Trésor public ou la BCEAO, certains articles plaqués ou tissés, et les objets en or transportés par des voyageurs dans la limite de 500 grammes."},
{q:"Un voyageur résident se rendant dans un État non-membre de l'UEMOA est tenu de déclarer les devises dont il est porteur :",opts:["Lorsque le montant excède un seuil fixé par la BCEAO, sans préjudice de la réglementation LBC/FT","Toujours, quel que soit le montant","Uniquement à l'entrée sur le territoire, pas à la sortie","Jamais, la déclaration ne concerne que les non-résidents"],ok:0,hint:"Pas systématique, mais déclenchée à partir d'un seuil défini par la BCEAO.",ref:"R06/2024, Annexe II, Art. 45 — Voyageurs résidents",exp:"Les voyageurs résidents se rendant dans les États non-membres de l'UEMOA sont tenus de déclarer les devises dont ils sont porteurs, lorsque leur montant excède un seuil fixé par la BCEAO, sans préjudice des dispositions relatives à la lutte contre le blanchiment de capitaux, le financement du terrorisme et de la prolifération des armes de destruction massive."},
{q:"Quel document n'est PAS utilisé pour l'apurement des exportations ?",opts:["Facture","Contrat","Document de transport","Carte d'identité"],ok:3,hint:"Seuls les documents commerciaux sont requis.",ref:"R06/2024, Annexe II, Art. 15-17 — Apurement des exportations",exp:"Les justificatifs requis pour l'apurement des exportations incluent la facture, le contrat et les documents de transport. La carte d'identité n'est pas un document commercial et n'est pas exigée."},
{q:"Quand une opération d'exportation est-elle considérée comme apurée ?",opts:["À la signature du contrat","À la réception du paiement","Quand la banque vérifie et clôture le dossier","À la livraison des biens"],ok:2,hint:"La banque joue un rôle central dans la clôture.",ref:"R06/2024, Annexe II, Art. 17 — Apurement des exportations",exp:"Une exportation est considérée comme apurée lorsque les devises ont été rapatriées, vérifiées et que le dossier a été clôturé par la banque domiciliataire."},
{q:"Que produit chaque exportation domiciliée selon le règlement ?",opts:["Un reçu bancaire","Une attestation d'exportation","Un certificat douanier","Un rapport fiscal"],ok:1,hint:"C'est un document officiel délivré par la banque à l'issue de l'opération.",ref:"R06/2024, Annexe II, Art. 21-24 — Attestation d'exportation",exp:"Chaque exportation domiciliée donne lieu à la délivrance d'une attestation d'exportation, qui permet de tracer et clôturer l'opération auprès de la banque domiciliataire."},
{q:"Que doit faire l'exportateur si des biens temporaires exportés sont finalement vendus à l'étranger ?",opts:["Les laisser sur place sans formalité","Les rapatrier sans déclaration","Appliquer les règles de l'exportation définitive","Demander une dispense à la BCEAO"],ok:2,hint:"La vente à l'étranger transforme l'opération en exportation classique.",ref:"R06/2024, Annexe II — Exportations temporaires et vente à l'étranger",exp:"Lorsque des biens exportés temporairement sont finalement vendus à l'étranger, les recettes doivent être rapatriées selon les règles normales applicables aux exportations définitives."},
{q:"Que doivent faire les résidents UEMOA avec les revenus générés par leurs investissements à l'étranger ?",opts:["Les conserver librement sur un compte étranger","Les rapatrier dans l'espace UEMOA","Les placer dans une banque étrangère agréée","Les déclarer uniquement, sans obligation de retour"],ok:1,hint:"Le règlement impose une obligation de retour des revenus.",ref:"R06/2024, Art. 33 Annexe II — Revenus des investissements à l'étranger",exp:"Les revenus générés par les investissements à l'étranger — dividendes, loyers, intérêts — doivent être rapatriés dans l'espace UEMOA dans les conditions fixées par la BCEAO."},
{q:"Par quel canal obligatoire doivent transiter les flux financiers liés aux emprunts internationaux ?",opts:["Directement entre les entreprises sans intermédiaire","Via une banque agréée","Par les services douaniers","Sans formalité particulière"],ok:1,hint:"Le circuit bancaire est la seule voie autorisée.",ref:"R06/2024, Art. 16 — Emprunts à l'étranger",exp:"Les flux financiers liés aux emprunts contractés à l'étranger doivent obligatoirement transiter par une banque agréée, afin d'assurer la traçabilité et la conformité réglementaire de l'opération."},
{q:"Qui autorise l'ouverture d'un compte à l'étranger par un résident UEMOA ?",opts:["La banque locale du résident","La BCEAO, par décision unilatérale","Le Ministre des Finances, après avis conforme de la BCEAO","Libre ouverture, sans autorisation préalable"],ok:2,hint:"Une double validation — nationale et communautaire — est requise.",ref:"R06/2024, Art. 7 — Détention de comptes en devises par les résidents",exp:"L'ouverture d'un compte à l'étranger par un résident est soumise à l'autorisation préalable du Ministre chargé des Finances, après avis conforme de la BCEAO. Seuls les comptes des représentations diplomatiques nationales sont dispensés de cette obligation."},
/* ══ 30 NOUVELLES QUESTIONS P6 — R06/2024 (Titres I-X + Annexes I-V) ══ */
/* BLOC 1 — Définitions (Art. 2) */
{q:"Selon le R06/2024, qu'est-ce qu'un investissement direct ?",opts:["Acquisition d'actifs ou prise de participation d'au moins 10 % du capital","Acquisition d'actifs ou prise de participation d'au moins 25 % du capital","Tout achat de valeurs mobilières étrangères","Tout placement financier supérieur à 100 millions FCFA"],ok:0,hint:"Le seuil est de 10 % du capital.",ref:"R06/2024, Art. 2, alinéa 43",exp:"Un investissement direct est défini comme l'acquisition d'actifs ou la prise de participation représentant au moins 10 % du capital d'une entité étrangère, permettant d'exercer une influence durable sur sa gestion."},
{q:"Quelle est la différence entre un investissement direct et un investissement de portefeuille selon le R06/2024 ?",opts:["Le seuil de 10 % du capital : direct ≥ 10 %, portefeuille < 10 %","La durée : direct > 5 ans, portefeuille < 5 ans","Le montant : direct > 1 milliard, portefeuille < 1 milliard","La nationalité de l'investisseur"],ok:0,hint:"C'est une question de seuil de participation.",ref:"R06/2024, Art. 2, alinéas 43-44",exp:"L'investissement direct implique une participation ≥ 10 % du capital (influence durable), tandis que l'investissement de portefeuille désigne toute participation < 10 % (logique de placement sans contrôle)."},
{q:"Qu'est-ce que le 'négoce international' au sens du R06/2024 ?",opts:["L'achat de biens à un non-résident et leur revente sans qu'ils transitent par le pays de l'acheteur","L'exportation de biens vers plusieurs pays simultanément","La vente de biens entre deux non-résidents dans l'UEMOA","Le commerce de matières premières sur les marchés à terme"],ok:0,hint:"Les biens ne transitent pas par le pays de l'acheteur.",ref:"R06/2024, Art. 2, alinéa 50",exp:"Le négoce international désigne l'achat de biens auprès d'un non-résident et leur revente à un autre non-résident, sans que les biens transitent physiquement par le territoire du pays de l'acheteur résidant dans l'UEMOA."},
{q:"Qui est considéré comme 'résident' au sens du R06/2024 ?",opts:["Toute personne ayant son centre d'intérêt économique prédominant dans un État UEMOA","Toute personne de nationalité d'un État UEMOA","Toute personne vivant depuis plus de 6 mois dans l'UEMOA","Toute personne titulaire d'un compte bancaire dans l'UEMOA"],ok:0,hint:"Le critère est économique, pas la nationalité.",ref:"R06/2024, Art. 2, alinéa 59",exp:"Est résidente toute personne physique ou morale dont le centre d'intérêt économique prédominant est situé dans un État membre de l'UEMOA. Ce critère économique prime sur la nationalité."},
{q:"Combien de centres d'intérêt économique prédominant une personne peut-elle avoir selon le R06/2024 ?",opts:["Un seul","Deux maximum","Un par zone monétaire","Aucune limite"],ok:0,hint:"Le règlement exige l'unicité du centre d'intérêt.",ref:"R06/2024, Art. 2, alinéa 14",exp:"Une personne ne peut avoir qu'un seul centre d'intérêt économique prédominant. Ce principe d'unicité permet de déterminer sans ambiguïté la résidence réglementaire d'une personne."},
/* BLOC 2 — Intermédiation et change (Art. 3-8) */
{q:"Quels intermédiaires sont habilités à exécuter les opérations financières avec l'étranger selon l'Art. 4 du R06/2024 ?",opts:["BCEAO, Administration/Postes, intermédiaires agréés, agréés de change manuel","Banques commerciales uniquement","BCEAO et Trésor public uniquement","Tout établissement financier agréé par la Commission Bancaire"],ok:0,hint:"Quatre catégories d'intermédiaires sont habilitées.",ref:"R06/2024, Art. 4",exp:"L'Art. 4 désigne quatre catégories habilitées : la BCEAO, l'Administration des Postes, les intermédiaires agréés (banques, établissements financiers) et les agréés de change manuel, chacun dans les limites de leur habilitation."},
{q:"L'ouverture de comptes étrangers au profit de non-résidents est soumise à quelle autorisation ?",opts:["Autorisation préalable de la BCEAO","Autorisation du Ministre chargé des Finances","Autorisation de la Commission Bancaire","Aucune autorisation requise"],ok:0,hint:"C'est la banque centrale qui donne l'aval.",ref:"R06/2024, Art. 6",exp:"L'ouverture de comptes étrangers (comptes en devises ou en FCFA) au profit de non-résidents est soumise à l'autorisation préalable de la BCEAO, qui supervise les flux de capitaux avec l'extérieur."},
{q:"Quelles opérations les agréés de change manuel peuvent-ils effectuer ?",opts:["Achats et ventes de billets de banque ou pièces en devises","Transferts électroniques internationaux","Opérations sur instruments dérivés","Émission de lettres de crédit"],ok:0,hint:"Uniquement les opérations en espèces.",ref:"R06/2024, Art. 8",exp:"Les agréés de change manuel sont limités aux opérations d'achat et de vente de billets de banque étrangers et de pièces de monnaie en devises. Ils ne sont pas habilités pour les virements ou autres opérations financières complexes."},
/* BLOC 3 — Opérations en capital (Art. 12-19) */
{q:"Quel pourcentage minimum d'un investissement à l'étranger par un résident doit être financé par emprunt extérieur ?",opts:["75 %","50 %","60 %","100 %"],ok:0,hint:"C'est une proportion nettement supérieure à la moitié.",ref:"R06/2024, Art. 12, alinéa 2",exp:"Au moins 75 % de tout investissement à l'étranger réalisé par un résident UEMOA doit être financé par emprunt ou toute autre mobilisation de ressources extérieures, afin de préserver les réserves de change de l'Union."},
{q:"Quelles opérations d'investissement à l'étranger sont dispensées d'autorisation préalable du Ministre ?",opts:["Les achats de valeurs mobilières étrangères autorisés par l'AMF-UMOA","Les investissements inférieurs à 100 millions FCFA","Les investissements dans les pays de la CEDEAO","Les investissements réalisés par des banques"],ok:0,hint:"L'AMF-UMOA peut accorder des dérogations.",ref:"R06/2024, Art. 12, alinéa 6",exp:"Les achats de valeurs mobilières étrangères expressément autorisés par l'AMF-UMOA sont dispensés de l'autorisation préalable du Ministre. Cette dispense vise à fluidifier les investissements de portefeuille encadrés par le régulateur de marché."},
{q:"Que doit faire un résident qui n'a pas obtenu l'autorisation de réinvestir à l'étranger le produit d'une liquidation d'investissement ?",opts:["Rapatrier intégralement le produit dans l'Union via un intermédiaire agréé","Maintenir les fonds sur un compte bloqué à l'étranger","Demander une autorisation exceptionnelle à la BCEAO","Transférer les fonds vers un autre État UEMOA"],ok:0,hint:"L'obligation de rapatriement s'applique.",ref:"R06/2024, Art. 12, dernier alinéa",exp:"En l'absence d'autorisation de réinvestissement, le produit de la liquidation d'un investissement à l'étranger doit être intégralement rapatrié dans l'UEMOA par le canal d'un intermédiaire agréé."},
{q:"La constitution d'investissements directs étrangers dans l'UEMOA est-elle libre ou soumise à autorisation ?",opts:["Libre, sous réserve des formalités administratives nationales","Soumise à l'autorisation du Ministre chargé des Finances","Soumise à l'autorisation de la BCEAO","Interdite sauf accord du Conseil des Ministres"],ok:0,hint:"Le règlement favorise l'attraction des capitaux entrants.",ref:"R06/2024, Art. 15, alinéa 1",exp:"La constitution d'investissements directs étrangers ou de portefeuille dans l'UEMOA est libre, sous réserve des formalités administratives nationales. Cette liberté vise à encourager les flux de capitaux entrants dans l'Union."},
{q:"Les résidents peuvent-ils librement contracter des emprunts auprès de non-résidents ?",opts:["Oui, librement, avec obligation de déclaration statistique","Non, autorisation préalable du Ministre requise","Oui, sans aucune formalité","Seulement pour des montants inférieurs à 500 millions FCFA"],ok:0,hint:"Liberté assortie d'une obligation déclarative.",ref:"R06/2024, Art. 16, alinéas 1-2",exp:"Les résidents peuvent librement contracter des emprunts auprès de non-résidents, mais doivent en faire la déclaration statistique au Ministère chargé des Finances et à la BCEAO, dans un délai fixé par la Banque Centrale."},
{q:"Quel type de couverture les résidents peuvent-ils constituer via des instruments dérivés de change ?",opts:["Couverture du risque de change, adossée à des opérations commerciales ou financières","Spéculation libre sur les marchés des changes","Couverture du risque politique","Arbitrage entre devises sans opération sous-jacente"],ok:0,hint:"La couverture doit être adossée à une opération réelle.",ref:"R06/2024, Art. 18",exp:"Les résidents peuvent utiliser des instruments dérivés de change uniquement pour couvrir un risque de change réel, adossé à des opérations commerciales ou financières existantes. La spéculation pure est exclue."},
/* BLOC 4 — Opérations sur l'or (Art. 20-21) */
{q:"L'importation et l'exportation d'or sont soumises à quelle autorisation ?",opts:["Autorisation préalable du Ministre chargé des Finances","Autorisation de la BCEAO","Déclaration simple aux Douanes","Aucune autorisation requise"],ok:0,hint:"C'est une compétence du Ministre des Finances.",ref:"R06/2024, Art. 20, alinéa 1",exp:"L'importation et l'exportation d'or sont soumises à l'autorisation préalable du Ministre chargé des Finances ou de toute autre Autorité nationale compétente, sauf exceptions limitées (Trésor, BCEAO, voyageurs jusqu'à 500 g)."},
{q:"Qui est dispensé de l'autorisation préalable pour l'importation/exportation d'or ?",opts:["Le Trésor public et la BCEAO","Les banques commerciales uniquement","Les sociétés minières agréées","Personne, l'autorisation est toujours requise"],ok:0,hint:"Ce sont les institutions publiques de gestion des réserves.",ref:"R06/2024, Art. 20, alinéa 3, point 1",exp:"Le Trésor public et la BCEAO sont expressément dispensés de l'autorisation préalable pour les opérations sur l'or, en raison de leur rôle dans la gestion des réserves de change de l'État et de l'Union."},
/* BLOC 5 — Déclarations, contrôle et sanctions (Art. 22-28) */
{q:"Qui collecte les données nécessaires à la déclaration des opérations financières avec l'étranger ?",opts:["Les intermédiaires agréés, sous le contrôle de la BCEAO","Les bureaux de douane uniquement","Le Ministère du Commerce","Les entreprises exportatrices elles-mêmes"],ok:0,hint:"C'est le canal bancaire qui centralise l'information.",ref:"R06/2024, Art. 22-23",exp:"La collecte des données statistiques relatives aux opérations financières avec l'étranger incombe aux intermédiaires agréés (banques notamment), sous le contrôle et la supervision de la BCEAO."},
{q:"Quelles sanctions risque un intermédiaire agréé qui viole le R06/2024 ?",opts:["Sanctions de la BCEAO et de la Commission Bancaire, pouvant aller jusqu'au retrait d'agrément","Amende financière uniquement","Avertissement sans conséquence","Suspension temporaire de 30 jours"],ok:0,hint:"La sanction la plus grave est la perte de l'agrément.",ref:"R06/2024, Art. 28, alinéas 1-2",exp:"Les intermédiaires agréés qui violent le R06/2024 s'exposent aux sanctions de la BCEAO et de la Commission Bancaire, pouvant aller jusqu'au retrait d'agrément, en plus des sanctions pénales prévues par les législations nationales."},
{q:"Les établissements de monnaie électronique et de paiement peuvent-ils émettre des paiements sur l'étranger ?",opts:["Non, ils ne sont pas habilités à émettre des paiements sur l'étranger","Oui, sans restriction","Oui, mais uniquement dans la CEDEAO","Oui, avec autorisation de la BCEAO"],ok:0,hint:"Leurs opérations sont limitées au territoire UEMOA.",ref:"R06/2024, Art. 26, alinéa 3",exp:"Les établissements de monnaie électronique et de paiement ne sont pas habilités à émettre des paiements sur l'étranger. Cette compétence est réservée aux intermédiaires agréés (banques et établissements financiers) disposant d'une autorisation de change."},
/* BLOC 6 — CEDEAO et dispositions diverses (Art. 29-36) */
{q:"Les opérations de change entre l'UEMOA et les autres pays de la CEDEAO sont-elles soumises à des règles spéciales ?",opts:["Oui, elles sont réalisées conformément aux textes régissant l'AMAO","Non, elles suivent les mêmes règles que tout autre pays","Elles sont totalement libres et sans formalité","Elles sont interdites"],ok:0,hint:"L'AMAO est l'agence monétaire de la CEDEAO.",ref:"R06/2024, Art. 29",exp:"Les opérations de change entre l'UEMOA et les autres pays de la CEDEAO sont régies par les textes de l'AMAO (Agence Monétaire de l'Afrique de l'Ouest), qui coordonne l'intégration monétaire régionale."},
{q:"Quel règlement le R06/2024 abroge-t-il ?",opts:["Le Règlement n°09/2010/CM/UEMOA du 1er octobre 2010","Le Règlement n°04/2007/CM/UEMOA","Le Règlement n°15/2012/CM/UEMOA","Aucun, c'est le premier règlement sur le sujet"],ok:0,hint:"Son prédécesseur date de 2010.",ref:"R06/2024, Art. 35",exp:"Le R06/2024 abroge et remplace le Règlement n°09/2010/CM/UEMOA du 1er octobre 2010 portant réglementation des relations financières extérieures des États membres de l'UEMOA."},
{q:"Qui peut proposer la modification du Règlement R06/2024 ?",opts:["La BCEAO et la Commission de l'UEMOA conjointement, à l'initiative de la BCEAO","Le Conseil des Ministres seul","Chaque État membre individuellement","L'AMF-UMOA"],ok:0,hint:"C'est la BCEAO qui prend l'initiative.",ref:"R06/2024, Art. 32",exp:"Toute proposition de modification du R06/2024 doit émaner conjointement de la BCEAO et de la Commission de l'UEMOA, à l'initiative de la BCEAO, garant de la cohérence du dispositif de change."},
/* BLOC 7 — Annexe I : Intermédiaires */
{q:"Qui confère la qualité d'intermédiaire agréé ?",opts:["Le Ministre chargé des Finances, par arrêté, après avis conforme de la BCEAO","La BCEAO directement","La Commission Bancaire de l'UMOA","Le Conseil des Ministres de l'UEMOA"],ok:0,hint:"L'agrément est national, mais la BCEAO donne son avis.",ref:"R06/2024, Annexe I, Art. 9",exp:"La qualité d'intermédiaire agréé est conférée par le Ministre chargé des Finances par voie d'arrêté, après avis conforme de la BCEAO. Ce double mécanisme assure la cohérence entre le niveau national et le niveau communautaire."},
{q:"Le Ministre chargé des Finances peut-il déléguer à la BCEAO le pouvoir d'autoriser les transferts sur l'étranger ?",opts:["Oui, avec obligation pour la BCEAO de rendre compte mensuellement","Non, c'est une compétence exclusive du Ministre","Oui, sans aucune condition","Seulement en cas d'urgence"],ok:0,hint:"La délégation est possible mais encadrée.",ref:"R06/2024, Annexe I, Art. 3",exp:"Le Ministre peut déléguer à la BCEAO le pouvoir d'autoriser les transferts sur l'étranger, mais la BCEAO est alors tenue de lui rendre compte mensuellement des autorisations accordées."},
/* BLOC 8 — Annexe II : Procédures exports/imports */
{q:"Dans quel délai le Bureau des Douanes doit-il transmettre l'attestation d'importation à la BCEAO ?",opts:["8 jours suivant la réalisation de l'opération","30 jours calendaires","48 heures","15 jours ouvrables"],ok:0,hint:"Le délai est court, exprimé en jours simples.",ref:"R06/2024, Annexe II, Art. 9",exp:"Le Bureau des Douanes dispose de 8 jours suivant la réalisation de l'opération d'importation pour transmettre l'attestation d'importation à la BCEAO, afin d'assurer le suivi statistique et réglementaire des flux."},
{q:"Qu'est-ce que l'engagement de change que doit fournir un exportateur de biens ?",opts:["Un document par lequel il s'engage à rapatrier le produit de la vente à l'étranger","Un contrat d'assurance contre le risque de change","Une garantie bancaire de couverture de change","Un formulaire fiscal de déclaration de revenus étrangers"],ok:0,hint:"C'est un engagement de rapatriement.",ref:"R06/2024, Art. 2 alinéa 23 + Annexe II, Art. 19",exp:"L'engagement de change est le document par lequel l'exportateur s'engage formellement à rapatrier dans l'UEMOA les recettes d'exportation dans les délais réglementaires fixés par la BCEAO."},
{q:"Qu'arrive-t-il si un exportateur d'or temporaire ne présente pas l'attestation de réimportation dans le délai prescrit ?",opts:["La valeur déclarée de l'or est considérée comme recette d'exportation à rapatrier","L'exportation est annulée rétroactivement","Une amende de 25 % de la valeur est appliquée","Le dossier est classé sans suite"],ok:0,hint:"Le défaut de retour déclenche les règles du rapatriement.",ref:"R06/2024, Annexe II, Art. 28",exp:"Si l'attestation de réimportation n'est pas présentée dans le délai prescrit, la valeur déclarée de l'or exporté temporairement est traitée comme une recette d'exportation définitive soumise à l'obligation de rapatriement."},
/* BLOC 9 — Comptes et voyageurs (Annexe II, Chap. VI et VIII) */
{q:"Sous quelle forme les allocations en devises sont-elles délivrées aux voyageurs résidents ?",opts:["Billets étrangers, cartes prépayées et/ou cartes classiques","Chèques de voyage uniquement","Virements sur compte étranger uniquement","Espèces en francs CFA uniquement"],ok:0,hint:"Plusieurs supports physiques et numériques sont possibles.",ref:"R06/2024, Annexe II, Art. 45",exp:"Les allocations en devises pour les voyageurs résidents peuvent être délivrées sous forme de billets étrangers, de cartes prépayées en devises et/ou de cartes bancaires classiques, offrant flexibilité et traçabilité."},
{q:"Un résident de l'UEMOA séjournant à l'étranger peut-il ouvrir un compte bancaire local ?",opts:["Oui, pour y recevoir les devises exportées et les revenus acquis à l'étranger","Non, c'est interdit en toutes circonstances","Oui, mais uniquement dans un pays de la CEDEAO","Seulement avec l'autorisation de la BCEAO"],ok:0,hint:"Le compte est autorisé pour faciliter le séjour.",ref:"R06/2024, Annexe II, Art. 61",exp:"Un résident peut ouvrir un compte bancaire dans le pays de son séjour à l'étranger pour y recevoir les devises exportées et les revenus acquis pendant ce séjour (salaires, honoraires, etc.)."},
{q:"Que doit faire un résident UEMOA à son retour concernant les avoirs détenus dans un compte ouvert à l'étranger pendant son séjour ?",opts:["Rapatrier les avoirs dans un délai fixé par la BCEAO","Les maintenir sans restriction","Les déclarer au Ministère des Finances dans les 90 jours","Les transférer vers un compte de non-résident"],ok:0,hint:"Le retour implique une obligation de rapatriement.",ref:"R06/2024, Annexe II, Art. 61, dernier alinéa",exp:"À son retour dans l'UEMOA, le résident doit rapatrier les avoirs détenus dans le compte ouvert à l'étranger pendant son séjour, dans le délai fixé par la BCEAO, conformément aux règles générales de rapatriement."}],
[{q:"Que signifie l'acronyme BRVM ?",opts:["Banque Régionale des Valeurs Mobilières","Bourse Régionale des Valeurs Mobilières","Bureau Régional des Valeurs Monétaires"],ok:1,hint:"C'est une bourse, pas une banque.",ref:"Acte additionnel portant création de la BRVM — UEMOA, 1996",exp:"La BRVM est la Bourse Régionale des Valeurs Mobilières commune aux 8 pays membres de l'UEMOA."},
{q:"Combien de pays membres composent la BRVM ?",opts:["5 pays","8 pays","10 pays"],ok:1,hint:"C'est le même nombre que l'UEMOA.",ref:"Acte additionnel UEMOA portant création de la BRVM, 1996",exp:"La BRVM regroupe les 8 pays de l'UEMOA : Bénin, Burkina Faso, Côte d'Ivoire, Guinée-Bissau, Mali, Niger, Sénégal, Togo."},
{q:"Où se trouve le siège de la BRVM ?",opts:["Dakar, Sénégal","Abidjan, Côte d'Ivoire","Lomé, Togo"],ok:1,hint:"C'est la principale capitale économique de l'Afrique de l'Ouest francophone.",ref:"Statuts de la BRVM, Art. 3 — Siège social",exp:"Le siège de la BRVM est situé à Abidjan en Côte d'Ivoire, avec des Antennes Nationales de Bourse (ANB) dans chaque pays membre."},
{q:"Qui est le régulateur officiel du marché financier régional UEMOA ?",opts:["BCEAO","CREPMF","BRVM"],ok:1,hint:"Le CREPMF n'est ni la banque centrale ni la bourse.",ref:"Règlement général du CREPMF — Art. 2",exp:"Le CREPMF (Conseil Régional de l'Épargne Publique et des Marchés Financiers) régule et supervise les marchés financiers de l'UEMOA."},
{q:"Quel acteur joue le rôle d'intermédiaire boursier agréé à la BRVM ?",opts:["Banque centrale","SGI (Société de Gestion et d'Intermédiation)","Ministère des finances"],ok:1,hint:"Les SGI exécutent les ordres de bourse pour le compte des clients.",ref:"Règlement général CREPMF, Art. 28 — SGI",exp:"Les SGI (Sociétés de Gestion et d'Intermédiation) sont les seuls intermédiaires agréés pour exécuter les ordres de bourse à la BRVM."},
{q:"Quel indice BRVM mesure la performance de l'ensemble du marché ?",opts:["BRVM 30","BRVM Prestige","BRVM Composite"],ok:2,hint:"C'est l'indice le plus représentatif.",ref:"Règles de calcul des indices BRVM — BRVM Composite",exp:"Le BRVM Composite est l'indice global regroupant toutes les valeurs cotées au marché des actions de la BRVM."},
{q:"Le BRVM 30 regroupe :",opts:["Toutes les sociétés cotées","Les 30 valeurs les plus liquides du marché","Les obligations d'État uniquement"],ok:1,hint:"C'est un indice de liquidité des 30 premières valeurs.",ref:"Règles de calcul des indices BRVM — BRVM 30",exp:"Le BRVM 30 regroupe les 30 sociétés cotées présentant la capitalisation et la liquidité les plus élevées du marché BRVM."},
{q:"L'introduction en bourse (IPO) se réalise sur :",opts:["Le marché secondaire","Le marché primaire","Le marché interbancaire"],ok:1,hint:"C'est là que les titres sont émis pour la première fois.",ref:"Règlement général CREPMF, Art. 12 — Marché primaire",exp:"Le marché primaire est le marché d'émission où les entreprises lèvent de nouveaux capitaux lors d'introductions en bourse ou augmentations de capital."},
{q:"Quel organisme assure la conservation des titres et le règlement-livraison à la BRVM ?",opts:["CREPMF","DC/BR (Dépositaire Central / Banque de Règlement)","SGI"],ok:1,hint:"C'est le dépositaire central.",ref:"Statuts DC/BR UEMOA — Art. 3",exp:"Le DC/BR (Dépositaire Central / Banque de Règlement) assure la conservation des titres et le règlement-livraison des transactions boursières."},
{q:"Diversifier son portefeuille boursier permet de :",opts:["Augmenter le risque global","Réduire le risque global sans éliminer les pertes","Supprimer toutes les pertes"],ok:1,hint:"La diversification répartit les risques.",ref:"Théorie de la gestion de portefeuille — CREPMF/Guide investisseur",exp:"La diversification réduit le risque idiosyncratique (propre à un actif) mais ne supprime pas le risque systématique de marché."},
{q:"Un OPCVM est :",opts:["Un produit bancaire classique","Un placement collectif géré pour le compte d'investisseurs","Une obligation d'État spéciale"],ok:1,hint:"Plusieurs investisseurs mettent leurs fonds en commun.",ref:"Règlement général CREPMF, Art. 55 — OPCVM",exp:"Les OPCVM regroupent les fonds de plusieurs investisseurs pour les placer en valeurs mobilières selon une politique définie, sous supervision du CREPMF."},
{q:"Une hausse des taux d'intérêt affecte la valeur des obligations existantes :",opts:["Positivement","Négativement","Sans effet notable"],ok:1,hint:"Le prix des obligations évolue en sens inverse des taux.",ref:"Principes de valorisation des obligations — BRVM/CREPMF",exp:"Quand les taux montent, les obligations existantes (à coupon fixe inférieur) perdent de la valeur relative sur le marché secondaire."},
{q:"L'analyse fondamentale des actions se base sur :",opts:["Les graphiques de cours boursiers","Les données économiques, financières et sectorielles de l'entreprise","Les rumeurs et informations non vérifiées"],ok:1,hint:"Elle évalue la valeur intrinsèque de l'entreprise.",ref:"Guide de l'investisseur CREPMF — Analyse fondamentale",exp:"L'analyse fondamentale évalue les données financières (résultats, dividendes, endettement), économiques et sectorielles pour estimer la valeur réelle d'un titre."},
{q:"La capitalisation boursière d'une société est calculée par :",opts:["Chiffre d'affaires / prix de l'action","Cours de l'action × nombre total d'actions en circulation","Bénéfice net × nombre d'actionnaires"],ok:1,hint:"Cours × nombre d'actions.",ref:"Glossaire BRVM — Capitalisation boursière",exp:"La capitalisation boursière = cours de l'action × nombre total d'actions en circulation. Elle mesure la valeur de marché totale d'une société cotée."},
{q:"La BRVM cotée en Franc CFA sert principalement à :",opts:["Financer les budgets des États","Permettre aux entreprises de lever des capitaux et aux investisseurs d'y accéder","Fixer les taux de change"],ok:1,hint:"C'est le rôle d'une bourse des valeurs.",ref:"Acte additionnel UEMOA — Rôle de la BRVM",exp:"La BRVM permet aux entreprises de lever des capitaux en émettant des titres (actions, obligations) et offre aux investisseurs un marché organisé pour y accéder."}],
/* ══ PACKS CEMAC — C1 à C6 + CB1 (75 questions) ══ */
/* C1 — Supervision bancaire CEMAC (15 questions) */
[{q:"Quelle institution est chargée de la supervision bancaire dans la CEMAC ?",opts:["BEAC","COBAC","Ministère des Finances","COSUMAF"],ok:1,hint:"C'est un organe prudentiel régional.",ref:"Convention du 16 octobre 1990 portant création de la COBAC",exp:"La COBAC (Commission Bancaire de l'Afrique Centrale) est chargée de la supervision bancaire dans la zone CEMAC depuis sa création en 1990."},
{q:"Quel est le capital social minimum exigé pour une nouvelle banque dans la CEMAC depuis le 1er janvier 2026 ?",opts:["10 milliards FCFA","15 milliards FCFA","20 milliards FCFA","25 milliards FCFA"],ok:3,hint:"C'est le nouveau seuil entré en vigueur en 2026.",ref:"Règlement COBAC R-2025/02 du 10 décembre 2025",exp:"Le Règlement COBAC R-2025/02 a relevé le capital minimum des banques à 25 milliards FCFA à compter du 1er janvier 2026."},
{q:"Quel était le capital minimum des banques CEMAC AVANT le relèvement de décembre 2025 ?",opts:["5 milliards FCFA","10 milliards FCFA","15 milliards FCFA","20 milliards FCFA"],ok:1,hint:"C'est le seuil du règlement COBAC de 2009.",ref:"Règlement COBAC R-2009/01 (abrogé par R-2025/02)",exp:"Le capital minimum antérieur était de 10 milliards FCFA, fixé par le Règlement COBAC R-2009/01, abrogé en décembre 2025."},
{q:"Quel est le capital minimum des établissements financiers dans la CEMAC depuis janvier 2026 ?",opts:["1 milliard FCFA","2 milliards FCFA","4 milliards FCFA","10 milliards FCFA"],ok:2,hint:"C'est un seuil distinct de celui des banques.",ref:"Règlement COBAC R-2025/02 du 10 décembre 2025",exp:"Le Règlement R-2025/02 fixe à 4 milliards FCFA le capital minimum des établissements financiers depuis janvier 2026."},
{q:"Quel délai les banques existantes ont-elles pour se conformer au nouveau capital minimum de 25 milliards ?",opts:["6 mois","12 mois (31 déc. 2026)","24 mois","48 mois (2029)"],ok:1,hint:"Les dispositions transitoires prévoient une date limite fin 2026.",ref:"Règlement COBAC R-2025/02, dispositions transitoires",exp:"Les banques existantes ont jusqu'au 31 décembre 2026 (12 mois) pour se conformer au nouveau capital minimum de 25 milliards FCFA."},
{q:"Quelle date limite est fixée pour soumettre un plan de relèvement du capital à la COBAC ?",opts:["31 mars 2026","30 juin 2026","30 septembre 2026","31 décembre 2026"],ok:1,hint:"C'est avant la mi-2026.",ref:"Règlement COBAC R-2025/02, article sur les plans de relèvement",exp:"Les banques non conformes doivent soumettre leur plan de relèvement du capital à la COBAC au plus tard le 30 juin 2026."},
{q:"Quel est le ratio minimum de couverture des risques exigé par la COBAC ?",opts:["8 %","9,5 %","10,5 %","12 %"],ok:2,hint:"Il dépasse le standard Bâle I de 8 %.",ref:"Normes prudentielles COBAC, Rapport annuel COBAC 2024",exp:"La COBAC exige un ratio minimum de couverture des risques de 10,5 % des actifs pondérés, supérieur au minimum Bâle I."},
{q:"Combien de banques commerciales sont agréées dans la zone CEMAC (données 2024) ?",opts:["32","45","56","72"],ok:2,hint:"Plus de 50 banques opèrent en CEMAC.",ref:"Rapport annuel COBAC 2024",exp:"Selon le Rapport COBAC 2024, 56 banques commerciales sont agréées et exercent dans la zone CEMAC."},
{q:"Quel règlement a instauré l'agrément unique permettant aux banques d'ouvrir des succursales dans tous les pays CEMAC ?",opts:["R-2023/01","R-2024/01","N°01/24/CEMAC/UMAC/COBAC","R-2025/02"],ok:2,hint:"C'est un règlement adopté fin 2024.",ref:"Règlement n°01/24/CEMAC/UMAC/COBAC, session du 20 décembre 2024",exp:"Le Règlement N°01/24/CEMAC/UMAC/COBAC, adopté le 20 décembre 2024, instaure l'agrément unique pour l'exercice transfrontalier en zone CEMAC."},
{q:"Combien de pays composent la zone CEMAC ?",opts:["4","5","6","8"],ok:2,hint:"La CEMAC regroupe 6 États d'Afrique Centrale.",ref:"Traité CEMAC (Cameroun, Congo, Gabon, Guinée éq., RCA, Tchad)",exp:"La CEMAC regroupe 6 pays : Cameroun, Congo, Gabon, Guinée équatoriale, RCA et Tchad."},
{q:"Quel plan stratégique la COBAC a-t-elle adopté fin 2024 pour la période 2025-2029 ?",opts:["Plan HORIZON","Plan OWALI","Plan VISION","Plan COBAC 2030"],ok:1,hint:"Le nom évoque un horizon ou une vision.",ref:"Plan Stratégique OWALI 2025-2029, adopté décembre 2024",exp:"La COBAC a adopté le Plan Stratégique OWALI 2025-2029 lors de sa session de décembre 2024, pour moderniser la supervision bancaire en CEMAC."},
{q:"En quelle année la COBAC a-t-elle été créée ?",opts:["1972","1985","1990","1994"],ok:2,hint:"C'est la même décennie que la Convention UMOA.",ref:"Convention du 16 octobre 1990, Yaoundé",exp:"La COBAC a été créée par la Convention du 16 octobre 1990, signée à Yaoundé."},
{q:"Qui préside la COBAC ?",opts:["Le Président de la CEMAC","Le Gouverneur de la BEAC","Le Secrétaire Général de la COBAC","Le Ministre des Finances du Cameroun"],ok:1,hint:"C'est le chef de la banque centrale de la zone.",ref:"Convention COBAC 1990, confirmé Rapport COBAC 2024",exp:"Le Gouverneur de la BEAC préside la COBAC, conformément à la Convention de 1990."},
{q:"Quel règlement COBAC encadre la gestion du risque informatique dans les établissements assujettis ?",opts:["R-2023/01","R-2024/01","R-2025/02","R-2020/06"],ok:1,hint:"Il a été adopté en décembre 2024.",ref:"Règlement COBAC R-2024/01 du 13 décembre 2024",exp:"Le Règlement COBAC R-2024/01 du 13 décembre 2024 encadre la gestion du risque informatique et de la cybersécurité dans les établissements de crédit."},
{q:"Depuis quand les holdings financières sont-elles assujetties à la supervision de la COBAC ?",opts:["2002","2010","2015","2020"],ok:2,hint:"C'est lié au règlement sur la supervision consolidée.",ref:"Règlement n°01/15/CEMAC/UMAC/COBAC/CM du 27 mars 2015",exp:"Depuis le Règlement n°01/15/CEMAC/UMAC/COBAC/CM du 27 mars 2015, les holdings financières sont assujetties à la supervision de la COBAC."}],
/* C2 — Réglementation des changes CEMAC (10 questions) */
[{q:"Quel règlement encadre la réglementation des changes dans la CEMAC ?",opts:["Règlement n°1/18","Règlement n°2/18/CEMAC/UMAC/CM","Règlement R-2020/01","Instruction BEAC 2019"],ok:1,hint:"C'est un règlement de 2018.",ref:"Règlement n°2/18/CEMAC/UMAC/CM portant réglementation des changes",exp:"Le Règlement n°2/18/CEMAC/UMAC/CM est le texte de référence de la réglementation des changes en zone CEMAC."},
{q:"Quelle est la monnaie ayant cours légal dans la CEMAC ?",opts:["Franc CFA BCEAO (XOF)","Franc CFA BEAC (XAF)","Euro","Dollar US"],ok:1,hint:"La BEAC émet la monnaie de la zone.",ref:"Règlement des changes CEMAC, Article 7",exp:"Le Franc CFA BEAC (XAF) est la monnaie légale de la CEMAC, émise par la BEAC."},
{q:"À quelle devise le Franc CFA CEMAC est-il rattaché par une parité fixe ?",opts:["Dollar US","Livre sterling","Euro","Yuan chinois"],ok:2,hint:"C'est la monnaie de l'Union européenne.",ref:"Règlement des changes CEMAC, Article 7",exp:"Le Franc CFA CEMAC (XAF) est rattaché à l'Euro par une parité fixe de 655,957 FCFA pour 1 Euro."},
{q:"Quelle institution conduit la politique de change de la CEMAC ?",opts:["Le Ministère des Finances","La COBAC","La BEAC","La COSUMAF"],ok:2,hint:"C'est la banque centrale de la zone.",ref:"Règlement des changes CEMAC, Article 13",exp:"La BEAC (Banque des États de l'Afrique Centrale) conduit la politique de change de la CEMAC."},
{q:"Quel est le seuil au-delà duquel l'importation de devises par les banques nécessite une autorisation UMAC ?",opts:["10 millions FCFA","25 millions FCFA","40 millions FCFA","100 millions FCFA"],ok:2,hint:"C'est un seuil de plusieurs dizaines de millions.",ref:"Règlement des changes CEMAC, Article 15",exp:"Au-delà de 40 millions FCFA, l'importation de devises par les intermédiaires agréés nécessite une autorisation de l'UMAC."},
{q:"Qui vérifie la conformité des transactions avec l'extérieur à la réglementation des changes ?",opts:["Les banques commerciales uniquement","La BEAC, avec le concours de la COBAC","Le Ministère du Commerce","La COSUMAF"],ok:1,hint:"C'est la banque centrale assistée de l'organe prudentiel.",ref:"Règlement des changes CEMAC, Article 16",exp:"La BEAC, avec le concours de la COBAC, est chargée de vérifier la conformité des transactions avec l'extérieur à la réglementation des changes."},
{q:"Que doivent faire les intermédiaires agréés avant d'exécuter une transaction avec l'extérieur ?",opts:["Informer le client des risques","Vérifier la conformité à la réglementation des changes","Obtenir l'accord de la BEAC","Publier un rapport mensuel"],ok:1,hint:"C'est une vérification préalable obligatoire.",ref:"Règlement des changes CEMAC, Article 25",exp:"Les intermédiaires agréés doivent vérifier la conformité de chaque transaction avec l'extérieur à la réglementation des changes avant son exécution."},
{q:"Que doit faire un intermédiaire agréé s'il a des doutes sur la régularité d'une opération ?",opts:["Refuser l'opération","Informer l'autorité compétente (LBC/FT)","Contacter le client","Attendre la validation BEAC"],ok:1,hint:"C'est une obligation LBC/FT.",ref:"Règlement des changes CEMAC, Article 27",exp:"L'intermédiaire agréé qui a des doutes sur la régularité d'une opération doit informer l'autorité compétente en matière de LBC/FT."},
{q:"Quelle institution peut infliger des sanctions administratives pour infractions à la réglementation des changes ?",opts:["La COBAC","La BEAC","Le Tribunal de Commerce","Le Ministère de la Justice"],ok:1,hint:"C'est la banque centrale de la zone.",ref:"Règlement des changes CEMAC, Article 18",exp:"La BEAC peut infliger des sanctions administratives aux établissements en infraction avec la réglementation des changes CEMAC."},
{q:"En quelle année la nouvelle réglementation des changes CEMAC est-elle entrée en vigueur ?",opts:["2016","2018","2019","2021"],ok:2,hint:"Adoptée fin 2018, elle est entrée en vigueur quelques mois plus tard.",ref:"Règlement n°2/18 adopté déc. 2018, entré en vigueur mars 2019",exp:"Le Règlement n°2/18 a été adopté en décembre 2018 et est entré en vigueur en mars 2019."}],
/* C3 — LBC/FT CEMAC (10 questions) */
[{q:"Quel règlement COBAC fixe les nouvelles diligences LBC/FT pour les établissements assujettis ?",opts:["R-2016/01","R-2020/06","R-2023/01","R-2025/02"],ok:2,hint:"Il a été adopté en décembre 2023.",ref:"Règlement COBAC R-2023/01 du 19 décembre 2023",exp:"Le Règlement COBAC R-2023/01 du 19 décembre 2023 fixe les nouvelles diligences LBC/FT applicables aux établissements assujettis en CEMAC."},
{q:"Quand le règlement COBAC R-2023/01 sur les diligences LBC/FT est-il entré en vigueur ?",opts:["1er janvier 2024","1er avril 2024","1er juillet 2024","1er janvier 2025"],ok:2,hint:"C'est mi-2024.",ref:"Règlement COBAC R-2023/01, entrée en vigueur",exp:"Le Règlement COBAC R-2023/01 est entré en vigueur le 1er juillet 2024, laissant 6 mois aux établissements pour se conformer."},
{q:"Combien de nouveaux articles le règlement COBAC R-2023/01 a-t-il ajouté par rapport au texte de 2005 ?",opts:["12","34","59","85"],ok:2,hint:"Plus de 50 nouveaux articles.",ref:"Règlement COBAC R-2023/01 vs Règlement COBAC 2005",exp:"Le Règlement R-2023/01 comprend 59 articles supplémentaires par rapport au texte de 2005, reflétant le renforcement des standards LBC/FT."},
{q:"Quelle obligation LBC/FT COBAC 2025 concerne spécifiquement les Personnes Politiquement Exposées (PPE) ?",opts:["Identification renforcée","Exemption de contrôle","Audit interne simplifié","Déclaration mensuelle"],ok:0,hint:"Les PPE font l'objet d'une vigilance accrue.",ref:"Lignes directrices COBAC, mars 2025",exp:"Les Personnes Politiquement Exposées (PPE) font l'objet d'une identification renforcée et d'une vigilance accrue, conformément aux Lignes directrices COBAC de mars 2025."},
{q:"Pendant combien d'années les établissements doivent-ils conserver les documents de vigilance clientèle ?",opts:["3 ans","5 ans","7 ans","10 ans"],ok:3,hint:"C'est une durée longue, alignée sur le GAFI.",ref:"Règlement COBAC R-2023/01, Article 38",exp:"Les établissements doivent conserver les documents de vigilance clientèle pendant 10 ans, conformément à l'Article 38 du Règlement R-2023/01."},
{q:"Quel règlement communautaire de 2016 encadre la prévention du blanchiment en Afrique Centrale ?",opts:["Règlement 01/CEMAC/UMAC/CM du 11 avril 2016","Règlement COBAC R-2016/02","Directive BEAC 2016","Instruction GABAC 2016"],ok:0,hint:"C'est un règlement communautaire de 2016.",ref:"Règlement 01/CEMAC/UMAC/CM du 11 avril 2016",exp:"Le Règlement 01/CEMAC/UMAC/CM du 11 avril 2016 constitue le cadre communautaire de prévention du blanchiment d'argent en Afrique Centrale."},
{q:"Quelles institutions la COBAC a-t-elle récemment intégrées dans le périmètre des diligences LBC/FT ?",opts:["Les compagnies d'assurance","Les OBNL (Organismes à but non lucratif)","Les administrations fiscales","Les opérateurs télécoms"],ok:1,hint:"Ce sont des entités sans but lucratif.",ref:"Règlement COBAC R-2023/01, nouveau périmètre d'assujettissement",exp:"Le Règlement R-2023/01 a étendu le périmètre des diligences LBC/FT aux OBNL (Organismes à but non lucratif) afin de réduire les risques d'abus."},
{q:"Avec quel organisme international les standards LBC/FT de la COBAC sont-ils alignés ?",opts:["FMI","Banque Mondiale","GAFI","ONU"],ok:2,hint:"C'est le groupe d'action international sur la lutte contre le blanchiment.",ref:"Lignes directrices COBAC mars 2025, alignement GAFI",exp:"Les standards LBC/FT de la COBAC sont alignés sur les recommandations du GAFI (Groupe d'Action Financière), organisme international de référence."},
{q:"Quel organisme régional coordonne la lutte anti-blanchiment en Afrique Centrale ?",opts:["COBAC","GABAC","COSUMAF","BEAC"],ok:1,hint:"Son nom contient 'Afrique Centrale'.",ref:"GABAC (Groupe d'Action contre le Blanchiment d'Argent en Afrique Centrale)",exp:"Le GABAC (Groupe d'Action contre le Blanchiment d'Argent en Afrique Centrale) coordonne la lutte LBC/FT dans la région CEMAC."},
{q:"Quel règlement COBAC encadre le traitement des comptes inactifs et avoirs en déshérence ?",opts:["Règlement 01/25","Règlement 02/25","Règlement 03/25","R-2024/01"],ok:1,hint:"C'est un règlement de 2025.",ref:"Règlement n°02/25/CEMAC/UMAC/CM/COBAC du 12 juillet 2025",exp:"Le Règlement n°02/25 du 12 juillet 2025 encadre le traitement des comptes inactifs et des avoirs en déshérence dans les établissements de crédit CEMAC."}],
/* C4 — Systèmes de paiement CEMAC (10 questions) */
[{q:"Comment s'appelle le système de règlement brut en temps réel de la CEMAC ?",opts:["SYSTAC","SYGMA","GIMACPAY","STAR-UEMOA"],ok:1,hint:"Ce n'est pas la télécompensation.",ref:"BEAC, Réforme des systèmes de paiement CEMAC",exp:"SYGMA est le système de règlement brut en temps réel (RTGS) de la CEMAC, géré par la BEAC pour les transactions de gros montants."},
{q:"Quel est le système net de paiement de masse (télécompensation) en CEMAC ?",opts:["SYGMA","SYSTAC","GIMACPAY","RTGS"],ok:1,hint:"Son nom contient 'Télé'.",ref:"BEAC, Système de Télécompensation de l'Afrique Centrale",exp:"SYSTAC (Système de Télécompensation de l'Afrique Centrale) est le système de compensation net pour les paiements de masse en zone CEMAC."},
{q:"Quel organisme administre le système monétique interbancaire GIMACPAY ?",opts:["La BEAC","La COBAC","Le GIMAC","La COSUMAF"],ok:2,hint:"Son nom est dans celui du système.",ref:"BEAC — Groupement Interbancaire Monétique de l'Afrique Centrale",exp:"Le GIMAC (Groupement Interbancaire Monétique de l'Afrique Centrale) administre le réseau monétique interbancaire GIMACPAY en zone CEMAC."},
{q:"Dans l'architecture des paiements CEMAC, quelle institution est à la fois centre de compensation ET banque de règlement ?",opts:["La COBAC","Le GIMAC","La BEAC","Les banques commerciales"],ok:2,hint:"C'est la banque centrale.",ref:"BEAC, principes du système de paiement CEMAC",exp:"La BEAC est à la fois le centre de compensation et la banque de règlement dans l'architecture des paiements CEMAC."},
{q:"Quel projet de monnaie numérique de banque centrale la BEAC explore-t-elle ?",opts:["e-CFA","CEMAC Coin","DigiXAF","CFA Digital"],ok:0,hint:"Son nom suggère une version électronique du CFA.",ref:"Séminaire BEAC-FMI, Yaoundé, 23-27 février 2026",exp:"La BEAC explore le projet e-CFA, une monnaie numérique de banque centrale, présentée lors du séminaire BEAC-FMI de février 2026."},
{q:"Quelle est la position de la COBAC sur l'utilisation du bitcoin par les établissements assujettis ?",opts:["Autorisée sous conditions","Autorisée pour compte propre uniquement","Interdite","Non réglementée"],ok:2,hint:"La COBAC a émis une circulaire claire à ce sujet.",ref:"Lettre circulaire COBAC, interdiction crypto-actifs dans la CEMAC",exp:"La COBAC interdit aux établissements assujettis d'utiliser le bitcoin et les crypto-actifs, par lettre circulaire."},
{q:"Quel règlement fixe les règles sur le Taux Effectif Global et la répression de l'usure en CEMAC ?",opts:["Règlement N°02/19","Règlement N°04/19/CEMAC/UMAC/CM","Règlement R-2020/01","Instruction BEAC 2021"],ok:1,hint:"C'est un règlement de 2019.",ref:"Règlement N°04/19/CEMAC/UMAC/CM relatif au TEG et à l'usure",exp:"Le Règlement N°04/19/CEMAC/UMAC/CM fixe les règles relatives au Taux Effectif Global (TEG) et à la répression de l'usure en zone CEMAC."},
{q:"Quel protocole de coopération la BEAC a-t-elle signé en février 2026 avec la Banque centrale du Congo (BCC) ?",opts:["Accord d'interopérabilité des paiements","Protocole de coopération multi-domaine","Accord de fusion monétaire","Convention de change commun"],ok:1,hint:"Il couvre plusieurs domaines.",ref:"Protocole BEAC-BCC, Kinshasa, 28 février 2026",exp:"La BEAC et la Banque Centrale du Congo ont signé un protocole de coopération multi-domaine à Kinshasa le 28 février 2026."},
{q:"En février 2026 à Yaoundé, quelles institutions ont co-organisé un séminaire sur les crypto-actifs et la MNBC en CEMAC ?",opts:["BEAC et Banque Mondiale","COBAC et GABAC","BEAC et FMI","COSUMAF et GAFI"],ok:2,hint:"Une institution internationale est co-organisatrice.",ref:"Séminaire BEAC-FMI, Yaoundé, 23-27 février 2026",exp:"La BEAC et le FMI ont co-organisé un séminaire sur les crypto-actifs et les monnaies numériques de banque centrale à Yaoundé du 23 au 27 février 2026."},
{q:"Le système de paiement CEMAC est qualifié de système 'en V'. Que signifie cette expression ?",opts:["Les flux passent par deux banques","Les flux d'information et de traitement se superposent","Les paiements sont validés deux fois","Le système fonctionne en mode double devise"],ok:1,hint:"Les deux types de flux suivent le même chemin.",ref:"BEAC, principes du système de paiement CEMAC",exp:"La qualification 'en V' signifie que les flux d'information et les flux de traitement se superposent dans le système de paiement CEMAC."}],
/* C5 — Institutions et gouvernance CEMAC (10 questions) */
[{q:"Quel organe adopte les textes réglementaires bancaires dans la CEMAC ?",opts:["La Conférence des Chefs d'État","Le Comité Ministériel de l'UMAC","La COBAC","La BEAC"],ok:1,hint:"C'est un comité de ministres.",ref:"Convention UMAC / Traité CEMAC",exp:"Le Comité Ministériel de l'UMAC adopte les textes réglementaires bancaires dans la CEMAC, sur proposition de la COBAC ou de la BEAC."},
{q:"En quelle année la BEAC a-t-elle été créée ?",opts:["1960","1966","1972","1990"],ok:2,hint:"C'est au début des années 1970.",ref:"Statuts BEAC, historique institutionnel",exp:"La BEAC (Banque des États de l'Afrique Centrale) a été créée en 1972, succédant à la Banque Centrale des États de l'Afrique Équatoriale et du Cameroun."},
{q:"Qui est le Gouverneur de la BEAC en exercice (2025-2026) ?",opts:["Abbas Mahamat Tolli","Lucas Abaga Nchama","Yvon Sana Bangui","Jean-Claude Masangu"],ok:2,hint:"Il a pris ses fonctions récemment.",ref:"BEAC, communiqués officiels 2025-2026",exp:"Yvon Sana Bangui est le Gouverneur de la BEAC en exercice pour la période 2025-2026."},
{q:"Quel est le rôle de la COSUMAF dans la CEMAC ?",opts:["Supervision bancaire","Régulation du marché financier","Contrôle des changes","Lutte anti-blanchiment"],ok:1,hint:"Elle surveille la bourse régionale.",ref:"COSUMAF — Commission de Surveillance du Marché Financier de l'Afrique Centrale",exp:"La COSUMAF (Commission de Surveillance du Marché Financier de l'Afrique Centrale) régule et supervise le marché financier de la CEMAC."},
{q:"Combien de commissaires composent la COBAC (hors Président) ?",opts:["6","8","11","15"],ok:2,hint:"Plus de 10 commissaires.",ref:"Convention COBAC 1990, composition",exp:"La COBAC est composée du Gouverneur de la BEAC (Président) et de 11 commissaires désignés par le Comité Ministériel de l'UMAC."},
{q:"Qui désigne les commissaires de la COBAC ?",opts:["Le Gouverneur de la BEAC","Le Comité Ministériel de l'UMAC","La Conférence des Chefs d'État","Les associations bancaires nationales"],ok:1,hint:"C'est le même organe qui adopte les textes réglementaires.",ref:"Convention COBAC 1990, article sur la désignation",exp:"Les commissaires de la COBAC sont désignés par le Comité Ministériel de l'UMAC, conformément à la Convention COBAC de 1990."},
{q:"Où est situé le siège de la COBAC ?",opts:["Yaoundé","Douala","Libreville","Brazzaville"],ok:2,hint:"C'est la capitale d'un pays CEMAC.",ref:"Convention COBAC — siège dans les locaux de la BEAC à Libreville",exp:"Le siège de la COBAC est établi à Libreville (Gabon), dans les locaux de la BEAC, conformément à la Convention de 1990."},
{q:"Quel règlement COBAC encadre la protection des consommateurs de produits bancaires en CEMAC ?",opts:["R-2018/01","N°01/20/CEMAC/UMAC/COBAC","R-2023/01","N°04/19/CEMAC/UMAC/CM"],ok:1,hint:"C'est un règlement de 2020.",ref:"Règlement n°01/20/CEMAC/UMAC/COBAC du 3 juillet 2020",exp:"Le Règlement n°01/20/CEMAC/UMAC/COBAC du 3 juillet 2020 encadre la protection des consommateurs de produits et services bancaires en zone CEMAC."},
{q:"Quel règlement COBAC encadre le traitement des réclamations des consommateurs bancaires ?",opts:["R-2019/03","R-2020/06","R-2023/01","R-2024/01"],ok:1,hint:"Il complète le dispositif de protection des consommateurs de 2020.",ref:"Règlement COBAC R-2020/06 du 30 juillet 2020",exp:"Le Règlement COBAC R-2020/06 du 30 juillet 2020 encadre le traitement des réclamations des consommateurs de produits bancaires en CEMAC."},
{q:"Quel règlement de décembre 2025 encadre la mise à l'index des clients pour non-remboursement de crédit ?",opts:["Règlement du 10 décembre 2025","Règlement du 19 décembre 2025","Règlement R-2025/02","Règlement N°01/25"],ok:1,hint:"C'est le second règlement de décembre 2025.",ref:"Règlement COBAC du 19 décembre 2025 relatif à la mise à l'index",exp:"Le Règlement du 19 décembre 2025 encadre la mise à l'index des clients pour non-remboursement de crédit dans les établissements de crédit CEMAC."}],
/* C6 — Microfinance CEMAC (10 questions) */
[{q:"Depuis quelle année la COBAC supervise-t-elle les Établissements de Microfinance (EMF) ?",opts:["1990","1996","2002","2010"],ok:2,hint:"C'est au début des années 2000.",ref:"Règlement n°01/02/CEMAC/UMAC/COBAC/CM du 13 avril 2002",exp:"Depuis 2002, la COBAC supervise les EMF grâce au Règlement n°01/02/CEMAC/UMAC/COBAC/CM du 13 avril 2002."},
{q:"En combien de catégories les EMF sont-ils classés dans la CEMAC ?",opts:["2","3","4","5"],ok:1,hint:"Trois niveaux selon le type d'activité.",ref:"Règlement EMF CEMAC, Article 5",exp:"Les EMF CEMAC sont classés en 3 catégories selon leur activité : 1ère (épargne-crédit mutuels), 2ème (crédit avec épargne du public) et 3ème (crédit sans épargne)."},
{q:"Que font les EMF de 1ère catégorie dans la CEMAC ?",opts:["Collecte d'épargne et crédit aux membres uniquement","Crédit sans collecte d'épargne","Transfert d'argent uniquement","Toutes les opérations bancaires"],ok:0,hint:"Ils servent exclusivement leurs membres.",ref:"Règlement EMF CEMAC, Article 5, 1ère catégorie",exp:"Les EMF de 1ère catégorie collectent l'épargne de leurs membres et leur accordent des crédits. Ils ne peuvent pas accueillir de clients extérieurs."},
{q:"Quel est le capital social minimum d'un EMF de 2ème catégorie depuis 2021 ?",opts:["50 millions FCFA","100 millions FCFA","200 millions FCFA","300 millions FCFA"],ok:3,hint:"C'est le seuil le plus élevé parmi les EMF.",ref:"COBAC, relèvement progressif du capital EMF 2e catégorie (2018-2021)",exp:"Depuis 2021, le capital minimum d'un EMF de 2ème catégorie est de 300 millions FCFA, après un relèvement progressif 2018-2021."},
{q:"Quel est le capital social minimum d'un EMF de 3ème catégorie depuis 2021 ?",opts:["25 millions FCFA","50 millions FCFA","100 millions FCFA","150 millions FCFA"],ok:3,hint:"C'est la moitié du capital des EMF de 2ème catégorie.",ref:"COBAC, relèvement progressif du capital EMF 3e catégorie (2018-2021)",exp:"Depuis 2021, le capital minimum d'un EMF de 3ème catégorie est de 150 millions FCFA, après relèvement progressif 2018-2021."},
{q:"Quel règlement de 2017 encadre les conditions d'exercice de la microfinance dans la CEMAC ?",opts:["Règlement N°01/02","Règlement N°01/17/CEMAC/UMAC/COBAC","Règlement R-2017/04","Règlement N°02/17"],ok:1,hint:"Il a remplacé le texte de 2002.",ref:"Règlement N°01/17/CEMAC/UMAC/COBAC relatif à l'activité de microfinance",exp:"Le Règlement N°01/17/CEMAC/UMAC/COBAC de 2017 encadre les conditions d'exercice de l'activité de microfinance dans la CEMAC, remplaçant le texte de 2002."},
{q:"Quel règlement COBAC de 2017 encadre la gouvernance des EMF ?",opts:["R-2017/01","R-2017/02","R-2017/04","R-2017/06"],ok:2,hint:"C'est le 4ème règlement de 2017.",ref:"Règlement COBAC EMF R-2017/04 relatif au gouvernement d'entreprise dans les EMF",exp:"Le Règlement COBAC EMF R-2017/04 encadre le gouvernement d'entreprise dans les Établissements de Microfinance de la CEMAC."},
{q:"L'ouverture d'un guichet ou d'une agence par un EMF de 2ème catégorie nécessite quelle autorisation ?",opts:["Aucune","Autorisation du Ministère des Finances","Autorisation de l'Autorité Monétaire après avis COBAC","Agrément BEAC"],ok:2,hint:"C'est l'autorité monétaire nationale, avec avis.",ref:"Règlement EMF CEMAC, Article 40",exp:"L'ouverture de tout guichet ou agence par un EMF de 2ème catégorie nécessite l'autorisation de l'Autorité Monétaire nationale, après avis favorable de la COBAC."},
{q:"Combien d'EMF étaient recensés dans la CEMAC en 2017 ?",opts:["320","540","840","1200"],ok:2,hint:"Plus de 800 établissements.",ref:"Ministère des Finances du Cameroun, données secteur microfinance CEMAC 2017",exp:"En 2017, 840 EMF étaient recensés dans la CEMAC, avec une forte concentration au Cameroun (plus de 500 établissements)."},
{q:"Le mot 'banque' peut-il être utilisé dans la dénomination d'un EMF ?",opts:["Oui, sans restriction","Oui, avec autorisation COBAC","Non, c'est interdit","Oui, pour la 3ème catégorie seulement"],ok:2,hint:"C'est une réserve légale.",ref:"Règlement EMF CEMAC, Article 5 (interdiction pour les EMF)",exp:"L'utilisation du mot 'banque' dans la dénomination d'un EMF est interdite par le Règlement EMF CEMAC, afin d'éviter toute confusion avec les établissements bancaires."}],
/* CB1 — Actualités réglementaires CEMAC 2025-2026 (10 questions) */
[{q:"Le relèvement du capital bancaire de 10 à 25 milliards FCFA représente une hausse de combien ?",opts:["100 %","125 %","150 %","200 %"],ok:2,hint:"De 10 à 25, c'est une hausse de 150 %.",ref:"Règlement COBAC R-2025/02 du 10 décembre 2025",exp:"Le relèvement de 10 à 25 milliards FCFA représente une hausse de 150 % du capital minimum exigé pour les banques CEMAC."},
{q:"Combien de banques CEMAC étaient en infraction sur le capital minimum fin 2024 ?",opts:["5","10","14","20"],ok:2,hint:"Plus de 10 banques.",ref:"Rapport annuel COBAC 2024",exp:"Selon le Rapport COBAC 2024, 14 banques de la zone CEMAC étaient en dessous du capital minimum réglementaire fin 2024."},
{q:"Quel est le déficit global en fonds propres des banques CEMAC non conformes fin 2024 ?",opts:["100 milliards FCFA","175 milliards FCFA","247,3 milliards FCFA","350 milliards FCFA"],ok:2,hint:"Près de 250 milliards FCFA.",ref:"Rapport annuel COBAC 2024",exp:"Le déficit global en fonds propres des 14 banques CEMAC non conformes s'élevait à 247,3 milliards FCFA fin 2024."},
{q:"Quel pays concentre environ 60 % des comptes bancaires de la CEMAC ?",opts:["Gabon","Congo","Cameroun","Guinée équatoriale"],ok:2,hint:"C'est le pays le plus peuplé de la zone.",ref:"Rapport COBAC 2024, données secteur bancaire",exp:"Le Cameroun concentre environ 60 % des comptes bancaires de la CEMAC, reflétant sa position de première économie de la zone."},
{q:"Quel coefficient net d'exploitation les banques CEMAC affichaient-elles en 2024 ?",opts:["35,4 %","42,8 %","46,4 %","52,1 %"],ok:2,hint:"Autour de 46 %.",ref:"Rapport annuel COBAC 2024, rentabilité des banques",exp:"Le coefficient net d'exploitation des banques CEMAC était de 46,4 % en 2024, selon le Rapport annuel COBAC 2024."},
{q:"Combien de comptes bancaires le Cameroun totalise-t-il dans les livres des banques CEMAC ?",opts:["1,2 million","2,1 millions","2,8 millions","3,5 millions"],ok:2,hint:"Près de 3 millions de comptes.",ref:"Rapport COBAC 2024",exp:"Le Cameroun totalise 2,8 millions de comptes bancaires dans les livres des banques agréées en CEMAC, selon le Rapport COBAC 2024."},
{q:"Quel événement majeur de la COBAC s'est tenu en avril 2026 concernant Société Générale Cameroun ?",opts:["Agrément d'une nouvelle filiale","Validation de la nationalisation","Sanction pour non-conformité","Fusion avec une autre banque"],ok:1,hint:"L'État camerounais a repris le contrôle.",ref:"COBAC, validation nationalisation SGC, avril 2026",exp:"En avril 2026, la COBAC a validé la nationalisation de Société Générale Cameroun (SGC), permettant à l'État camerounais d'en prendre le contrôle."},
{q:"Quel communiqué la BEAC a-t-elle publié le 27 avril 2026 ?",opts:["Nouveau taux directeur","Relèvement du taux de rapatriement des devises extractives","Interdiction des crypto-actifs","Nouveau billet de 10 000 FCFA"],ok:1,hint:"C'est lié aux ressources naturelles.",ref:"Communiqué BEAC du 27 avril 2026",exp:"Le 27 avril 2026, la BEAC a annoncé le relèvement du taux de rapatriement des devises extractives, mesure clé pour la gestion des réserves de change."},
{q:"Quelle session extraordinaire des Chefs d'État CEMAC s'est tenue le 22 janvier 2026 ?",opts:["Brazzaville","Yaoundé","Libreville","N'Djamena"],ok:0,hint:"C'est la capitale du Congo.",ref:"Communiqué final, Conférence des Chefs d'État, 22 janvier 2026",exp:"La session extraordinaire des Chefs d'État CEMAC s'est tenue à Brazzaville (Congo) le 22 janvier 2026."},
{q:"Quel nouveau logo la BEAC a-t-elle mis en utilisation fin 2025 ?",opts:["Nouveau logo institutionnel BEAC","Logo commémoratif 50 ans","Logo CEMAC unifié","Logo e-CFA"],ok:0,hint:"C'est le logo principal de l'institution.",ref:"Communiqué BEAC du 17 décembre 2025",exp:"La BEAC a mis en utilisation son nouveau logo institutionnel fin 2025, selon son communiqué du 17 décembre 2025, marquant une modernisation de son identité visuelle."}]
];

function setActiveNav(id){document.querySelectorAll('.btn-nav').forEach(b=>b.classList.remove('active'));if(id)document.getElementById(id).classList.add('active')}
function showPh(id){document.querySelectorAll('.ph').forEach(p=>p.classList.remove('on'));document.getElementById(id).classList.add('on')}
function goHome(){playTransition();
  return __goHome();}
function __goHome(){clearInterval(timerI);showPh('ph-home');setActiveNav('nav-home')}
function goApropos(){playTransition();
  return __goApropos();}
function __goApropos(){showPh('ph-apropos');setActiveNav('nav-ap')}
function goArbitre(){playTransition();
  return __goArbitre();}
function __goArbitre(){showPh('ph-arb');setActiveNav('nav-arb')}

/* Mémorise le mode, met en valeur la carte sélectionnée.
   Pas de alert() bloquant — si le pack n'est pas choisi, on reste sur home.
   Navigation vers écran setup (duel/inter) seulement quand les deux choix sont faits. */
function pickMode(m){
  if(m==='intra'){
    showToast('🚧 Prochainement','Le mode Tournoi Intra-pays arrive bientôt.',4500);
    return;
  }
  /* ── Tournoi Inter-Pays : ouvre le sélecteur de packs ── */
  if(m==='tournoi'){
    PackSelector.init({
      zone: selectedZone,
      maxPacks: 5,
      onConfirm: (packs) => {
        TournamentLounge.open(packs, selectedZone);
      }
    });
    showPh('ph-pack-selector'); setActiveNav(null);
    return;
  }
  mode=m;
  document.querySelectorAll('.mc').forEach(e=>e.classList.remove('active'));
  const card=document.querySelector('.mc.m-'+m);
  if(card) card.classList.add('active');
  checkReady();
  playTransition();
  /* Duel : si pack déjà sélectionné → aller direct à l'écran duel */
  if(m==='duel'&&pack>=0){
    document.getElementById('duel-pack-tag').textContent=PF[pack];
    showPh('ph-duel');setActiveNav(null);
    /* Ouvrir le chat duel automatiquement */
    DuelChat.open('duel', m==='duel'
      ? (document.getElementById('p1n').value||'J1')+' vs '+(document.getElementById('p2n').value||'J2')
      : 'Duel');
  }
}
function pickPack(i){
  document.querySelectorAll('.pk').forEach(e=>e.classList.remove('sel'));
  const pkEl=document.getElementById('pk'+i);
  if(pkEl){pkEl.classList.add('sel','pk-pop');setTimeout(()=>pkEl.classList.remove('pk-pop'),300);}
  pack=i; checkReady(); playTransition();
  const dtag=document.getElementById('duel-pack-tag');
  if(dtag) dtag.textContent=PF[pack];
  /* Duel : mode déjà sélectionné → go direct écran duel */
  if(mode==='duel'){
    showPh('ph-duel');setActiveNav(null);
  }
}
function pickCount(n){cnt=n;['c5','c10'].forEach(id=>document.getElementById(id).classList.remove('sel'));document.getElementById('c'+n).classList.add('sel');checkReady()}
function pickDCount(n){dcnt=n;['dc5','dc10'].forEach(id=>document.getElementById(id).classList.remove('sel'));document.getElementById('dc'+n).classList.add('sel')}
function checkReady(){
  const btn=document.getElementById('btn-go');
  if(!btn) return;
  /* Solo et Duel activent le bouton dès qu'un pack est choisi */
  const ready = (mode==='solo'||mode==='duel') && pack>=0;
  btn.disabled=!ready;
  /* Feedback visuel sur le bouton */
  btn.textContent = ready
    ? (mode==='duel' ? 'Configurer le Duel ⚔' : 'Lancer le Quiz →')
    : 'Lancer le Quiz →';
}
function pickNat(el,f){document.querySelectorAll('.nat').forEach(e=>e.classList.remove('sel'));el.classList.add('sel');natFlag=f}
function startDuel(){
  mode='duel';dsc=[0,0];cnt=dcnt;
  const n1=document.getElementById('p1n').value||'J1';
  const n2=document.getElementById('p2n').value||'J2';
  document.getElementById('dn1').textContent=n1;
  document.getElementById('dn2').textContent=n2;
  document.getElementById('ds1').textContent='0';
  document.getElementById('ds2').textContent='0';
  /* Ouvre le chat duel automatiquement */
  DuelChat.open('duel', n1+' ⚔ '+n2);
  beginQ();
}
function startTournamentDuel(){
  showToast('🏆 Tournoi','Le lancement du tournoi inter-pays est prévu pour 2027.',4000);
}

/* ══════════════════════════════════════════════════════════════
   MODULE : PackSelector
   Composant réutilisable de sélection multi-packs (1–5)
   Props : { zone, maxPacks, onConfirm }
   Validation côté client + structure prête pour API (côté serveur)
   Spec DUEL TOURNOI v1.0 — §1
══════════════════════════════════════════════════════════════ */
const PackSelector = (function(){
  'use strict';

  /* ── Catalogue des packs avec nom, thème, icône ── */
  const PACK_CATALOG = [
    /* UEMOA */
    {id:0,num:'P1',name:'Textes fondateurs · Commission Bancaire · SFD',     theme:'Fondements',        icon:'📜',zone:'UEMOA',q:15},
    {id:1,num:'P2',name:'Conditions banque · Agréments · Monnaie élect.',    theme:'Agrément',          icon:'🏦',zone:'UEMOA',q:13},
    {id:2,num:'P3',name:'LBC-FT · Titres publics · Politique monétaire',     theme:'Conformité',        icon:'🔍',zone:'UEMOA',q:12},
    {id:3,num:'P4',name:'Comptabilité · Prudentiel · Relations ext.',        theme:'Prudentiel',        icon:'📊',zone:'UEMOA',q:13},
    {id:4,num:'P5',name:'Discipline · Finance islamique · Recours',          theme:'Discipline',        icon:'⚖',zone:'UEMOA',q:15},
    {id:5,num:'P6',name:'Relations financières ext. · Devises · Invest.',    theme:'Devises & Changes', icon:'💱',zone:'UEMOA',q:52},
    {id:6,num:'B1',name:'BRVM · Marchés · Instruments · CREPMF',             theme:'Bourse & Marchés',  icon:'📈',zone:'UEMOA',q:15},
    /* CEMAC */
    {id:7, num:'C1', name:'Supervision bancaire · COBAC · Capital',           theme:'Supervision',       icon:'🏛',zone:'CEMAC',q:15},
    {id:8, num:'C2', name:'Réglementation des changes · BEAC',                theme:'Changes CEMAC',     icon:'💴',zone:'CEMAC',q:10},
    {id:9, num:'C3', name:'LBC/FT · GABAC · GAFI · Diligences',              theme:'LBC-FT CEMAC',      icon:'🔐',zone:'CEMAC',q:10},
    {id:10,num:'C4', name:'Systèmes de paiement · SYGMA · e-CFA',            theme:'Paiements',         icon:'💳',zone:'CEMAC',q:10},
    {id:11,num:'C5', name:'Institutions · BEAC · COBAC · COSUMAF',           theme:'Institutions',      icon:'🏢',zone:'CEMAC',q:10},
    {id:12,num:'C6', name:'Microfinance EMF · Catégories · Capital',          theme:'Microfinance',      icon:'🤝',zone:'CEMAC',q:10},
    {id:13,num:'CB1',name:'Actualités BEAC/COBAC · 2025-2026',               theme:'Actualités',        icon:'📰',zone:'CEMAC',q:10},
  ];

  /* ── État interne du composant ── */
  let _state = {
    selectedIds: [],   /* IDs packs sélectionnés */
    zone: 'UEMOA',
    maxPacks: 5,
    onConfirm: null,
  };

  /* ── Initialisation avec props ── */
  function init(props){
    _state.zone      = props.zone      || selectedZone || 'UEMOA';
    _state.maxPacks  = props.maxPacks  || 5;
    _state.onConfirm = props.onConfirm || null;
    _state.selectedIds = []; /* Réinitialise à chaque session */
    _render();
  }

  /* ── Rendu de la grille ── */
  function _render(){
    const grid = document.getElementById('ps-grid');
    const zoneLabel = document.getElementById('ps-zone-label');
    if(!grid) return;
    if(zoneLabel) zoneLabel.textContent = _state.zone;

    /* Filtre les packs par zone active */
    const packs = PACK_CATALOG.filter(p => p.zone === _state.zone);

    grid.innerHTML = packs.map(p => {
      const sel     = _state.selectedIds.includes(p.id);
      const limited = !sel && _state.selectedIds.length >= _state.maxPacks;
      const isCemac = p.zone === 'CEMAC';
      return `<div class="ps-card${sel?' ps-selected':''}${limited?' ps-disabled':''}${isCemac?' ps-cemac-card':''}"
                   id="ps-card-${p.id}"
                   role="option"
                   aria-selected="${sel}"
                   aria-disabled="${limited}"
                   onclick="PackSelector.toggle(${p.id})"
                   tabindex="${limited?-1:0}"
                   onkeydown="if(event.key==='Enter'||event.key===' ')PackSelector.toggle(${p.id})">
                <div class="ps-check" aria-hidden="true">✓</div>
                <div class="ps-card-top">
                  <div class="ps-icon" aria-hidden="true">${p.icon}</div>
                  <div style="flex:1;min-width:0">
                    <div class="ps-num">${p.num}</div>
                    <div class="ps-name">${p.name}</div>
                  </div>
                </div>
                <div class="ps-theme" aria-label="Thème : ${p.theme}">${p.theme}</div>
                <div class="ps-qcount">${p.q} questions</div>
              </div>`;
    }).join('');

    _updateCounter();
    _updateSelectionBar();
  }

  /* ── Toggle sélection d'un pack ──
     Validation côté client : max 5 packs.
     La validation serveur doit reproduire cette règle (voir regul_arena_backend.js)  */
  function toggle(id){
    const idx = _state.selectedIds.indexOf(id);
    if(idx >= 0){
      /* Désélection */
      _state.selectedIds.splice(idx, 1);
    } else {
      /* ── VALIDATION CLIENT : limite max ── */
      if(_state.selectedIds.length >= _state.maxPacks){
        const msg = document.getElementById('ps-limit-msg');
        if(msg){ msg.classList.add('visible'); setTimeout(()=>msg.classList.remove('visible'),2500); }
        if(soundEnabled) try{
          const ctx=getCtx();
          const o=ctx.createOscillator(),g=ctx.createGain();
          o.type='sine';o.frequency.value=220;
          o.connect(g);g.connect(ctx.destination);
          g.gain.setValueAtTime(.1,ctx.currentTime);
          g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.3);
          o.start();o.stop(ctx.currentTime+.3);
        }catch(e){}
        return;
      }
      _state.selectedIds.push(id);
      /* Micro-animation sur la carte */
      const card = document.getElementById('ps-card-'+id);
      if(card){ card.classList.add('pk-pop'); setTimeout(()=>card.classList.remove('pk-pop'),300); }
      if(soundEnabled) try{
        const ctx=getCtx();
        const o=ctx.createOscillator(),g=ctx.createGain();
        o.type='sine';o.frequency.value=660;
        o.connect(g);g.connect(ctx.destination);
        g.gain.setValueAtTime(.08,ctx.currentTime);
        g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.15);
        o.start();o.stop(ctx.currentTime+.15);
      }catch(e){}
    }
    _render();
  }

  /* ── Mise à jour du compteur ── */
  function _updateCounter(){
    const n = _state.selectedIds.length;
    const cnt = document.getElementById('ps-count');
    const btn = document.getElementById('ps-confirm-btn');
    const cntLabel = document.getElementById('ps-confirm-count');
    if(cnt) cnt.textContent = n;
    if(btn) btn.disabled = (n === 0);
    if(cntLabel) cntLabel.textContent = n;
    /* Mise à jour des états disabled sur les cartes */
    PACK_CATALOG.filter(p=>p.zone===_state.zone).forEach(p=>{
      const card = document.getElementById('ps-card-'+p.id);
      if(!card) return;
      const sel = _state.selectedIds.includes(p.id);
      const limited = !sel && n >= _state.maxPacks;
      card.classList.toggle('ps-selected', sel);
      card.classList.toggle('ps-disabled', limited);
      card.setAttribute('aria-selected', sel);
      card.setAttribute('aria-disabled', limited);
    });
  }

  /* ── Barre récapitulative ── */
  function _updateSelectionBar(){
    const container = document.getElementById('ps-sel-tags');
    if(!container) return;
    if(_state.selectedIds.length === 0){
      container.innerHTML = '<span class="ps-empty-sel">Aucun pack sélectionné</span>';
      return;
    }
    container.innerHTML = _state.selectedIds.map(id => {
      const p = PACK_CATALOG.find(x=>x.id===id);
      if(!p) return '';
      return `<span class="ps-sel-tag">
        ${p.icon} ${p.num}
        <span class="ps-tag-rm" onclick="PackSelector.toggle(${id})" title="Retirer ${p.num}" aria-label="Retirer ${p.num}">×</span>
      </span>`;
    }).join('');
  }

  /* ── Réinitialisation ── */
  function reset(){
    _state.selectedIds = [];
    _render();
  }

  /* ── Confirmation : valide et transmet au callback ── */
  function confirm(){
    /* ── VALIDATION CLIENT (double-check avant envoi) ── */
    if(_state.selectedIds.length === 0){
      showToast('⚠ Sélection vide','Choisissez au moins 1 pack pour continuer.',3000);
      return;
    }
    if(_state.selectedIds.length > _state.maxPacks){
      showToast('⚠ Limite dépassée','Maximum '+_state.maxPacks+' packs autorisés.',3000);
      return;
    }
    /* ── Données à envoyer au serveur (format API v1) ── */
    const payload = {
      packs: _state.selectedIds,
      zone: _state.zone,
      count: _state.selectedIds.length,
      maxPacks: _state.maxPacks,
      /* Prêt pour POST /api/v1/tournaments avec body { packs, zone } */
    };

    /* ── VALIDATION SERVEUR (simulée — double-check backend) ── */
    const serverResult = _serverValidate(payload);
    if(!serverResult.valid){
      _showServerMsg('⚠ ' + serverResult.error, true);
      showToast('⚠ Validation serveur', serverResult.error, 3500);
      return;
    }
    _showServerMsg('✓ Sélection validée — '+payload.count+' pack(s) · Zone '+payload.zone, false);

    if(typeof _state.onConfirm === 'function'){
      _state.onConfirm(_state.selectedIds, payload);
    }
  }

  /* ── setZone : bascule UEMOA / CEMAC avec réinitialisation ── */
  function setZone(zone){
    if(zone !== 'UEMOA' && zone !== 'CEMAC') return;
    _state.zone = zone;
    _state.selectedIds = []; /* Réinitialise la sélection lors du changement de zone */
    /* Mise à jour visuelle des boutons de zone */
    const btnU = document.getElementById('ps-zone-uemoa');
    const btnC = document.getElementById('ps-zone-cemac');
    if(btnU){ btnU.classList.toggle('active', zone==='UEMOA'); btnU.setAttribute('aria-pressed', zone==='UEMOA'); }
    if(btnC){ btnC.classList.toggle('active', zone==='CEMAC'); btnC.setAttribute('aria-pressed', zone==='CEMAC'); }
    /* Masque le message serveur si visible */
    const srv = document.getElementById('ps-server-msg');
    if(srv){ srv.style.display='none'; srv.textContent=''; }
    _render();
    showToast('Zone : '+zone, zone==='UEMOA'?'BCEAO · Commission Bancaire · 8 pays':'BEAC · COBAC · 6 pays', 2000);
  }

  /* ── Validation côté serveur (simulée — Phase 2 : POST /api/v1/tournaments) ──
     Reproduit exactement les règles de validation du backend :
     - count >= 1
     - count <= maxPacks (5)
     - packs appartiennent à la zone sélectionnée
     Retourne { valid: bool, error: string|null }                                */
  function _serverValidate(payload){
    /* Simulation d'une réponse serveur synchrone (remplacer par fetch en Phase 2) */
    if(!payload.packs || payload.packs.length === 0)
      return { valid: false, error: 'Erreur serveur : aucun pack fourni.' };
    if(payload.packs.length > payload.maxPacks)
      return { valid: false, error: 'Erreur serveur : limite de '+payload.maxPacks+' packs dépassée.' };
    const invalidPacks = payload.packs.filter(id => {
      const p = PACK_CATALOG.find(x=>x.id===id);
      return !p || p.zone !== payload.zone;
    });
    if(invalidPacks.length > 0)
      return { valid: false, error: 'Erreur serveur : certains packs ne correspondent pas à la zone '+payload.zone+'.' };
    return { valid: true, error: null };
  }

  function _showServerMsg(msg, isError){
    const el = document.getElementById('ps-server-msg');
    if(!el) return;
    el.textContent = msg;
    el.style.display = 'block';
    el.style.borderColor = isError ? 'var(--er)' : 'var(--ok)';
    el.style.background   = isError ? 'rgba(224,64,64,.08)' : 'rgba(30,200,122,.07)';
    el.style.color        = isError ? '#FF8888' : 'var(--ok)';
    setTimeout(()=>{ el.style.display='none'; el.textContent=''; }, 4000);
  }

  /* ── API publique du composant ── */
  return {
    init, toggle, reset, confirm, setZone,
    getSelected: ()=>[..._state.selectedIds],
    getZone: ()=>_state.zone,
    /* Exposé pour les tests unitaires */
    _serverValidate,
    _state: ()=>({..._state}),
  };
})();

/* Alias globaux pour onclick inline */
function psReset(){ PackSelector.reset(); }
function psConfirm(){ PackSelector.confirm(); }

/* ══════════════════════════════════════════════════════════════
   MODULE : DuelChat
   Chat temps réel contextuel (duel) + salon (lounge)
   WebSocket-ready — API surface : ws://host/chat?room=<id>
   Persistance : sessionStorage + DOM (survit aux changements de vue)
   Spec DUEL TOURNOI v1.0 — §2
══════════════════════════════════════════════════════════════ */
const DuelChat = (function(){
  'use strict';

  /* ── État ── */
  let _state = {
    open:      false,
    tab:       'duel',   /* 'duel' | 'lounge' */
    pmMode:    false,    /* message privé actif */
    muted:     [],       /* userIds mis en sourdine */
    userRole:  'player', /* 'player' | 'moderator' | 'regulateur' */
    userName:  '?',
    unread:    0,
    msgs: {
      duel:   [],
      lounge: [],
    },
  };

  /* ── WebSocket (stub — prêt pour connexion réelle) ──
     Pour activer : remplacer _ws par new WebSocket(WS_URL)
     Protocol : { type:'msg'|'reaction'|'mod', room, author, text, ts }  */
  let _ws = null;
  const WS_URL = 'wss://api.regulareana.com/chat'; /* Phase 2 */

  function _wsConnect(room){
    /* Stub : simule connexion WS */
    console.log('[DuelChat] WS stub connecté — room:', room, '(Phase 2 : connexion WS réelle)');
    /* Production :
    _ws = new WebSocket(WS_URL+'?room='+encodeURIComponent(room)+'&user='+encodeURIComponent(_state.userName));
    _ws.onmessage = (e) => {
      const data = JSON.parse(e.data);
      if(data.type==='msg') _receiveMessage(data.channel||'duel', data);
      if(data.type==='reaction') _receiveReaction(data);
      if(data.type==='mod') _handleModEvent(data);
    };
    _ws.onclose = () => setTimeout(()=>_wsConnect(room), 3000); // reconnect
    */
  }

  /* ── Ouvre le chat pour une session ── */
  function open(chatType, title){
    _state.tab = chatType || 'duel';
    _state.userName = document.getElementById('user-pseudo-display')?.textContent || userPseudo || 'Joueur';
    /* Détecte le rôle modérateur */
    _state.userRole = (localStorage.getItem('ra_role') === 'regulateur') ? 'regulateur' : 'player';
    _wsConnect(chatType+'-'+(Date.now()));
    /* Met à jour le badge de mode */
    const badge = document.getElementById('chat-mode-badge');
    const titleEl = document.getElementById('chat-panel-title');
    if(badge){ badge.textContent = chatType === 'lounge' ? 'SALON' : 'DUEL'; badge.className='chat-mode-badge'+(chatType==='lounge'?' lounge':''); }
    if(titleEl) titleEl.textContent = title || 'Chat';
    /* Message de bienvenue système */
    _addSystemMsg('duel', '⚔ Duel commencé — Bon courage !');
    _addSystemMsg('lounge', '🏟 Bienvenue dans le Salon du Tournoi');
    /* Affiche le FAB */
    const fab = document.getElementById('chat-fab');
    if(fab) fab.style.display = 'flex';
    /* Rend les messages */
    _renderMessages('duel');
    _renderMessages('lounge');
  }

  /* ── Bascule ouverture/fermeture ── */
  function togglePanel(){
    _state.open = !_state.open;
    const panel = document.getElementById('chat-panel');
    const header = panel?.querySelector('.chat-header');
    if(panel) panel.classList.toggle('chat-open', _state.open);
    if(header) header.setAttribute('aria-expanded', _state.open);
    /* Réinitialise le compteur non-lus à l'ouverture */
    if(_state.open){
      _state.unread = 0;
      _updateUnreadBadge();
      _scrollToBottom(_state.tab);
    }
    /* Toggle icon */
    const icon = panel?.querySelector('.chat-toggle-icon');
    if(icon) icon.textContent = _state.open ? '▼' : '▲';
  }

  /* ── Bascule d'onglet Duel / Lounge ── */
  function switchTab(tab){
    _state.tab = tab;
    document.getElementById('chat-msgs-duel').style.display   = tab==='duel'   ? 'flex' : 'none';
    document.getElementById('chat-msgs-lounge').style.display = tab==='lounge' ? 'flex' : 'none';
    document.getElementById('tab-duel').classList.toggle('active', tab==='duel');
    document.getElementById('tab-lounge').classList.toggle('active', tab==='lounge');
    document.getElementById('tab-lounge').setAttribute('aria-selected', tab==='lounge');
    document.getElementById('tab-duel').setAttribute('aria-selected', tab==='duel');
    _scrollToBottom(tab);
  }

  /* ── Toggle message privé ── */
  function togglePrivate(){
    _state.pmMode = !_state.pmMode;
    const btn = document.getElementById('chat-pm-btn');
    if(btn){ btn.classList.toggle('pm-active', _state.pmMode); btn.textContent = _state.pmMode ? '🔓 Public' : '🔒 Privé'; }
    _updateInputPlaceholder();
  }

  function _updateInputPlaceholder(){
    const inp = document.getElementById('chat-input-field');
    if(!inp) return;
    inp.placeholder = _state.pmMode ? '🔒 Message privé…' : 'Message…';
  }

  /* ── Envoi d'un message ── */
  function send(){
    const inp = document.getElementById('chat-input-field');
    if(!inp) return;
    const text = inp.value.trim();
    if(!text || text.length < 1) return;
    if(text.length > 200){ showToast('⚠ Message','Maximum 200 caractères.',2000); return; }

    const msg = {
      id:      Date.now()+Math.random(),
      author:  _state.userName,
      role:    _state.userRole,
      text:    text,
      ts:      new Date(),
      private: _state.pmMode,
      own:     true,
      deleted: false,
      reactions: { '👍':0, '🔥':0, '👏':0 },
      reactedBy: [],
    };

    /* Ajoute localement */
    _state.msgs[_state.tab].push(msg);
    /* Persistance sessionStorage */
    _persist();
    /* Rendu */
    _renderMessages(_state.tab);
    _scrollToBottom(_state.tab);
    inp.value = '';
    document.getElementById('chat-send-btn').disabled = true;
    /* Envoi WS (stub) */
    if(_ws && _ws.readyState === 1) _ws.send(JSON.stringify({ type:'msg', channel:_state.tab, author:_state.userName, text, private:_state.pmMode }));
  }

  /* ── Envoi d'une réaction ── */
  function sendReaction(emoji){
    const allowed = ['👍','🔥','👏'];
    if(!allowed.includes(emoji)) return; /* Whitelist */
    const msg = {
      id:      Date.now()+Math.random(),
      author:  _state.userName,
      role:    _state.userRole,
      text:    emoji,
      ts:      new Date(),
      private: false,
      own:     true,
      deleted: false,
      isReaction: true,
      reactions: {},
    };
    _state.msgs[_state.tab].push(msg);
    _persist();
    _renderMessages(_state.tab);
    _scrollToBottom(_state.tab);
    if(soundEnabled) try{
      const ctx=getCtx();
      const o=ctx.createOscillator(),g=ctx.createGain();
      o.type='sine';o.frequency.value=880;
      o.connect(g);g.connect(ctx.destination);
      g.gain.setValueAtTime(.05,ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.12);
      o.start();o.stop(ctx.currentTime+.12);
    }catch(e){}
  }

  /* ── Réception d'un message externe (WS) ── */
  function _receiveMessage(channel, data){
    const msg = {
      id: data.id || Date.now(),
      author: data.author,
      role: data.role || 'player',
      text: data.text,
      ts: new Date(data.ts||Date.now()),
      private: !!data.private,
      own: data.author === _state.userName,
      deleted: false,
      reactions:{'👍':0,'🔥':0,'👏':0},
      reactedBy:[],
    };
    _state.msgs[channel] = _state.msgs[channel]||[];
    _state.msgs[channel].push(msg);
    _persist();
    _renderMessages(channel);
    /* Compteur non-lus si panneau fermé */
    if(!_state.open || _state.tab !== channel){
      _state.unread++;
      _updateUnreadBadge();
    }
  }

  /* ── Modération : supprimer un message ── */
  function moderateDelete(msgId, channel){
    if(_state.userRole !== 'regulateur' && _state.userRole !== 'moderator') return;
    const ch = channel || _state.tab;
    const msg = (_state.msgs[ch]||[]).find(m=>m.id===msgId);
    if(msg){ msg.deleted=true; _persist(); _renderMessages(ch); }
    showToast('⚖ Modération','Message supprimé.',2000);
  }

  /* ── Modération : mute utilisateur ── */
  function moderateMute(userName){
    if(_state.userRole !== 'regulateur') return;
    if(!_state.muted.includes(userName)){ _state.muted.push(userName); }
    _addSystemMsg(_state.tab, '⚖ '+userName+' a été mis en sourdine par le Régulateur.');
    showToast('⚖ Modération',userName+' mis en sourdine.',2500);
  }

  /* ── Modération : expulsion ── */
  function moderateKick(userName){
    if(_state.userRole !== 'regulateur') return;
    _addSystemMsg(_state.tab, '⚖ '+userName+' a été expulsé du salon par le Régulateur.');
    showToast('⚖ Modération',userName+' expulsé.',2500);
  }

  /* ── Ajout message système ── */
  function _addSystemMsg(channel, text){
    _state.msgs[channel] = _state.msgs[channel]||[];
    _state.msgs[channel].push({
      id: Date.now()+Math.random(), author:'__system__',
      text, ts: new Date(), system:true, deleted:false, reactions:{}
    });
    _renderMessages(channel);
  }

  /* ── Rendu des messages dans le DOM ── */
  function _renderMessages(channel){
    const container = document.getElementById('chat-msgs-'+channel);
    if(!container) return;
    const msgs = (_state.msgs[channel]||[]);
    /* Garde le scroll si déjà en bas */
    const atBottom = container.scrollHeight - container.scrollTop - container.clientHeight < 40;
    container.innerHTML = msgs.map(m => {
      if(m.system) return `<div class="chat-system-msg">${_esc(m.text)}</div>`;
      if(m.deleted) return `<div class="chat-msg-deleted">🗑 Message supprimé</div>`;
      if(_state.muted.includes(m.author)) return ''; /* Messages d'utilisateurs mutés masqués */
      const ts = m.ts instanceof Date ? m.ts : new Date(m.ts);
      const timeStr = ts.getHours().toString().padStart(2,'0')+':'+ts.getMinutes().toString().padStart(2,'0');
      const isMod = m.role==='regulateur'||m.role==='moderator';
      const authorClass = isMod ? ' moderator' : '';
      if(m.isReaction){
        return `<div class="chat-msg${m.own?' own':''}">
          <div class="chat-msg-meta"><span class="chat-msg-author${authorClass}">${_esc(m.author)}</span><span class="chat-msg-time">${timeStr}</span></div>
          <div class="chat-bubble" style="font-size:22px;padding:4px 10px;background:transparent;border:none">${m.text}</div>
        </div>`;
      }
      /* Réactions */
      const reactHtml = Object.entries(m.reactions||{}).filter(([,v])=>v>0).map(([emoji,cnt])=>
        `<button class="chat-reaction-btn${(m.reactedBy||[]).includes('__me__')?' reacted':''}"
                 onclick="DuelChat.addReaction('${m.id}','${channel}','${emoji}')"
                 aria-label="${cnt} réaction ${emoji}">
          ${emoji}<span class="chat-reaction-count">${cnt}</span>
        </button>`
      ).join('');
      /* Menu modération (seulement si régulateur) */
      const modBtn = (_state.userRole==='regulateur'&&!m.own)
        ? `<button class="chat-mod-item danger" style="font-size:9px;padding:2px 6px;border:1px solid rgba(224,64,64,.3);border-radius:4px;background:transparent;color:#FF9090;cursor:pointer;margin-left:4px"
                   onclick="DuelChat.moderateDelete('${m.id}','${channel}')" title="Supprimer">🗑</button>`
        : '';
      return `<div class="chat-msg${m.own?' own':''}">
        <div class="chat-msg-meta">
          <span class="chat-msg-author${authorClass}">${_esc(m.author)}</span>
          <span class="chat-msg-time">${timeStr}</span>
          ${modBtn}
        </div>
        <div class="chat-bubble${m.private?' private':''}">${_esc(m.text)}</div>
        ${reactHtml ? '<div class="chat-reactions">'+reactHtml+'</div>' : ''}
      </div>`;
    }).join('');
    if(atBottom) setTimeout(()=>{container.scrollTop=container.scrollHeight;},10);
  }

  /* ── Ajout d'une réaction à un message ── */
  function addReaction(msgId, channel, emoji){
    const allowed=['👍','🔥','👏'];
    if(!allowed.includes(emoji)) return;
    const msg = (_state.msgs[channel]||[]).find(m=>String(m.id)===String(msgId));
    if(!msg||!msg.reactions) return;
    msg.reactions[emoji]=(msg.reactions[emoji]||0)+1;
    if(!msg.reactedBy) msg.reactedBy=[];
    if(!msg.reactedBy.includes('__me__')) msg.reactedBy.push('__me__');
    _persist();
    _renderMessages(channel);
  }

  /* ── Badge non-lus ── */
  function _updateUnreadBadge(){
    const badge = document.getElementById('chat-unread-count');
    const fab   = document.getElementById('chat-fab-badge');
    const n = _state.unread;
    if(badge){ badge.textContent=n; badge.classList.toggle('has-unread',n>0); }
    if(fab)  { fab.textContent=n;   fab.classList.toggle('visible',n>0); }
  }

  /* ── Scroll bas ── */
  function _scrollToBottom(channel){
    const container=document.getElementById('chat-msgs-'+channel);
    if(container) setTimeout(()=>{container.scrollTop=container.scrollHeight;},20);
  }

  /* ── Persistance sessionStorage (survit aux changements de vue) ── */
  function _persist(){
    try{
      sessionStorage.setItem('ra_chat', JSON.stringify({
        msgs: {
          duel:   (_state.msgs.duel||[]).slice(-60),   /* Max 60 messages conservés */
          lounge: (_state.msgs.lounge||[]).slice(-60),
        },
        tab: _state.tab,
      }));
    }catch(e){}
  }
  function _restore(){
    try{
      const d=JSON.parse(sessionStorage.getItem('ra_chat')||'null');
      if(d&&d.msgs){ _state.msgs.duel=d.msgs.duel||[]; _state.msgs.lounge=d.msgs.lounge||[]; }
    }catch(e){}
  }

  /* ── Fermeture propre (fin de partie) ── */
  function close(){
    _state.open=false;
    const panel=document.getElementById('chat-panel');
    const fab=document.getElementById('chat-fab');
    if(panel) panel.classList.remove('chat-open');
    if(fab)   fab.style.display='none';
    if(_ws) try{_ws.close();}catch(e){}
    _ws=null;
  }

  /* ── Validation input ── */
  function inputChanged(el){
    const btn=document.getElementById('chat-send-btn');
    if(btn) btn.disabled=(!el.value.trim());
  }

  /* ── Utilitaire : échappement HTML ── */
  function _esc(str){
    return String(str||'')
      .replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;')
      .replace(/"/g,'&quot;').replace(/'/g,'&#39;');
  }

  /* ── Restaure à l'init ── */
  _restore();

  /* ── API publique ── */
  return {
    open, togglePanel, switchTab, togglePrivate,
    send, sendReaction, addReaction,
    moderateDelete, moderateMute, moderateKick,
    inputChanged, close,
    isOpen: ()=>_state.open,
  };
})();

/* ── Aliases globaux pour onclick inline ── */
function chatTogglePanel(){ DuelChat.togglePanel(); }
function chatSwitchTab(t){ DuelChat.switchTab(t); }
function chatTogglePrivate(){ DuelChat.togglePrivate(); }
function chatSend(){ DuelChat.send(); }
function chatSendReaction(e){ DuelChat.sendReaction(e); }
function chatInputChanged(el){ DuelChat.inputChanged(el); }

/* ══════════════════════════════════════════════════════════════
   MODULE : TournamentLounge
   Salon d'attente du tournoi inter-pays
   Gestion des participants, packs, statut, modération
   Spec DUEL TOURNOI v1.0 — §2
══════════════════════════════════════════════════════════════ */
const TournamentLounge = (function(){
  'use strict';

  /* ── Participants simulés (Phase 2 : API /api/v1/tournaments/:id/participants) ── */
  const MOCK_PARTICIPANTS = [
    {id:'u1',name:'Abdou NDAO',   pays:'🇸🇳 Sénégal', institution:'BCEAO',           status:'waiting',  role:'regulateur'},
    {id:'u2',name:'Kofi Mensah',  pays:'🇨🇮 Côte d\'Ivoire',institution:'Ecobank CI',  status:'online',   role:'player'},
    {id:'u3',name:'Fatou Diallo', pays:'🇧🇫 Burkina Faso', institution:'Coris Bank',   status:'online',   role:'player'},
    {id:'u4',name:'Jean Mbarga',  pays:'🇨🇲 Cameroun',   institution:'COBAC',          status:'playing',  role:'player'},
  ];

  let _state = {
    participants: [],
    selectedPacks: [],
    zone: 'GLOBAL',
    status: 'waiting',
  };

  function open(packIds, zone){
    _state.selectedPacks = packIds || [];
    _state.zone = zone || 'GLOBAL';
    _state.participants = [...MOCK_PARTICIPANTS];
    _renderLounge();
    showPh('ph-lounge'); setActiveNav(null);
    /* Ouvre le chat en mode salon */
    DuelChat.open('lounge', 'Salon du Tournoi');
  }

  function _renderLounge(){
    /* Badge zone */
    const zb=document.getElementById('lounge-zone-badge');
    if(zb) zb.textContent = _state.zone==='GLOBAL'?'🌍 UEMOA & CEMAC':'🌍 '+_state.zone;
    /* Badge joueurs */
    const pb=document.getElementById('lounge-players-badge');
    if(pb) pb.textContent = '👥 '+_state.participants.length+' participants';
    /* Sous-titre */
    const sub=document.getElementById('lounge-sub');
    if(sub) sub.textContent = 'Tournoi '+_state.zone+' · '+_state.participants.length+' participants';
    /* Liste participants */
    const list=document.getElementById('lounge-participants-list');
    if(list) list.innerHTML = _state.participants.map(p=>{
      const statusLabel={online:'En ligne',waiting:'En attente',playing:'En jeu'}[p.status]||p.status;
      const isMod = p.role==='regulateur';
      return `<div class="lounge-participant">
        <div class="lp-av">${p.name.substring(0,2).toUpperCase()}</div>
        <div class="lp-info">
          <div class="lp-name">${p.name}${isMod?'<span class="lp-role-mod"> ⚖ Régulateur</span>':''}</div>
          <div class="lp-detail">${p.pays} · ${p.institution}</div>
        </div>
        <div class="lp-status ${p.status}">${statusLabel}</div>
      </div>`;
    }).join('');
    /* Packs sélectionnés */
    const PackCat=[
      {id:0,num:'P1',icon:'📜'},{id:1,num:'P2',icon:'🏦'},{id:2,num:'P3',icon:'🔍'},
      {id:3,num:'P4',icon:'📊'},{id:4,num:'P5',icon:'⚖'},{id:5,num:'P6',icon:'💱'},
      {id:6,num:'B1',icon:'📈'},{id:7,num:'C1',icon:'🏛'},{id:8,num:'C2',icon:'💴'},
      {id:9,num:'C3',icon:'🔐'},{id:10,num:'C4',icon:'💳'},{id:11,num:'C5',icon:'🏢'},
      {id:12,num:'C6',icon:'🤝'},{id:13,num:'CB1',icon:'📰'},
    ];
    const pd=document.getElementById('lounge-packs-display');
    if(pd) pd.innerHTML = _state.selectedPacks.length
      ? _state.selectedPacks.map(id=>{
          const p=PackCat.find(x=>x.id===id);
          return p?`<div class="hbdg">${p.icon} ${p.num}</div>`:'';
        }).join('')
      : '<span style="color:var(--mu);font-size:11px">Aucun pack sélectionné</span>';
    /* Bouton lancer */
    const btn=document.getElementById('lounge-start-btn');
    if(btn) btn.disabled=(_state.participants.filter(p=>p.status==='online'||p.status==='waiting').length<2||_state.selectedPacks.length===0);
  }

  /* ── Modération : panneau régulateur ── */
  function toggleModPanel(){
    const panel = document.getElementById('lounge-mod-panel');
    if(!panel) return;
    const visible = panel.style.display !== 'none';
    panel.style.display = visible ? 'none' : 'block';
    if(!visible) _renderModPanel();
  }

  function _renderModPanel(){
    const list = document.getElementById('lounge-mod-list');
    if(!list) return;
    const others = _state.participants.filter(p => p.role !== 'regulateur');
    if(others.length === 0){
      list.innerHTML = '<div style="font-size:10px;color:var(--mu)">Aucun participant à modérer</div>';
      return;
    }
    list.innerHTML = others.map(p => `
      <div style="display:flex;align-items:center;gap:6px;padding:5px 0;border-bottom:1px solid rgba(255,255,255,.05)">
        <span style="font-size:11px;font-weight:600;color:var(--wh);flex:1">${p.name}</span>
        <button onclick="TournamentLounge.modAction('mute','${p.id}')"
                style="padding:2px 7px;border-radius:5px;border:1px solid rgba(255,200,0,.3);background:transparent;color:#FFD060;font-size:10px;cursor:pointer"
                title="Mettre en sourdine">🔇</button>
        <button onclick="TournamentLounge.modAction('kick','${p.id}')"
                style="padding:2px 7px;border-radius:5px;border:1px solid rgba(224,64,64,.3);background:transparent;color:#FF8888;font-size:10px;cursor:pointer"
                title="Expulser du salon">⛔</button>
      </div>`).join('');
  }

  /* ── Action modération (mute / kick) ── */
  function modAction(action, userId){
    const p = _state.participants.find(x=>x.id===userId);
    if(!p) return;
    if(action === 'kick'){
      _state.participants = _state.participants.filter(x=>x.id!==userId);
      DuelChat.moderateKick(p.name);
      showToast('⚖ Expulsion', p.name+' expulsé du salon.', 2500);
    } else if(action === 'mute'){
      DuelChat.moderateMute(p.name);
    }
    _renderLounge();
    _renderModPanel();
  }

  /* ── Quitter le salon proprement ── */
  function leave(){
    DuelChat.close();
    showToast('Salon', 'Vous avez quitté le salon du tournoi.', 2000);
    goHome();
  }

  /* ── Lancer le tournoi (duel) ── */
  function startDuel(){
    const ready = _state.participants.filter(p=>p.status==='online'||p.status==='waiting');
    if(ready.length < 2){
      showToast('⚠ Tournoi','Il faut au minimum 2 participants prêts pour lancer.',3000);
      return;
    }
    if(_state.selectedPacks.length === 0){
      showToast('⚠ Packs','Aucun pack sélectionné pour ce tournoi.',3000);
      return;
    }
    /* Met à jour le statut */
    _state.status = 'in_progress';
    const sb = document.getElementById('lounge-status-badge');
    if(sb){ sb.textContent = '▶ En cours'; sb.style.background='rgba(30,200,122,.15)'; sb.style.borderColor='rgba(30,200,122,.3)'; sb.style.color='var(--ok)'; }
    DuelChat._addSystemMsg && DuelChat._addSystemMsg('lounge', '🚀 Le Tournoi a été lancé par le Régulateur !');
    showToast('🚀 Tournoi lancé !', ready.length+' joueurs · '+_state.selectedPacks.length+' pack(s)', 3000);
    /* Phase 2 : POST /api/v1/tournaments/:id/start */
  }

  /* ── Stats panel ── */
  function _updateStats(){
    const statsEl = document.getElementById('lounge-stats');
    const statsBody = document.getElementById('lounge-stats-body');
    if(!statsEl || !statsBody) return;
    const online = _state.participants.filter(p=>p.status==='online'||p.status==='waiting').length;
    const playing = _state.participants.filter(p=>p.status==='playing').length;
    if(_state.participants.length > 0) statsEl.style.display = 'block';
    const PackCat=[
      {id:0,num:'P1'},{id:1,num:'P2'},{id:2,num:'P3'},{id:3,num:'P4'},
      {id:4,num:'P5'},{id:5,num:'P6'},{id:6,num:'B1'},{id:7,num:'C1'},
      {id:8,num:'C2'},{id:9,num:'C3'},{id:10,num:'C4'},{id:11,num:'C5'},
      {id:12,num:'C6'},{id:13,num:'CB1'},
    ];
    const totalQ = _state.selectedPacks.reduce((acc,id)=>{
      const p=PackCat.find(x=>x.id===id); return acc+(p?10:0);
    }, 0);
    statsBody.innerHTML = [
      ['Participants',_state.participants.length],
      ['En ligne',online],
      ['En jeu',playing],
      ['Packs',_state.selectedPacks.length],
      ['Zone',_state.zone],
      ['Statut',_state.status==='in_progress'?'En cours':'En attente'],
    ].map(([k,v])=>`<div style="background:var(--card);border-radius:8px;padding:8px 10px;border:1px solid var(--gb)">
      <div style="font-size:9px;color:var(--mu);text-transform:uppercase;letter-spacing:.08em">${k}</div>
      <div style="font-size:14px;font-weight:700;color:var(--gold2)">${v}</div>
    </div>`).join('');
  }

  /* ── Participants en ligne counter ── */
  function _updateOnlineCount(){
    const el = document.getElementById('lounge-online-count');
    if(!el) return;
    const n = _state.participants.filter(p=>p.status==='online'||p.status==='waiting').length;
    el.textContent = n+' en ligne';
  }

  /* Override _renderLounge to include new panels */
  const _origRenderLounge = _renderLounge;
  function _renderLoungeAll(){
    _origRenderLounge();
    _updateOnlineCount();
    _updateStats();
    /* Affiche le bouton modération si rôle régulateur */
    const modBtn = document.getElementById('lounge-mod-btn');
    if(modBtn){
      const isReg = localStorage.getItem('ra_role') === 'regulateur';
      modBtn.style.display = isReg ? 'block' : 'none';
    }
  }

  return { open, toggleModPanel, modAction, leave, startDuel,
           /* exposé pour tests */ _state: ()=>({..._state}) };
})();

function startTournamentDuel(){ TournamentLounge.startDuel(); }

function launch(){
  if(!mode||pack<0){
    showToast('⚠ Incomplet','Choisis un mode de jeu (Solo ou Duel) ET un pack thématique pour commencer.',3500);
    return;
  }
  if(mode==='duel'){
    const dtag=document.getElementById('duel-pack-tag');
    if(dtag) dtag.textContent=PF[pack];
    showPh('ph-duel');setActiveNav(null);
    return;
  }
  beginQ();
}

/* ══ RANDOMISATION — Fisher-Yates (Étape 4) ══ */
function shuf(a){
  const s=[...a];
  for(let i=s.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[s[i],s[j]]=[s[j],s[i]];}
  return s;
}
/* Mélange les options d'une question sans casser la bonne réponse.
   La bonne réponse est identifiée par sa valeur texte (opts[ok]) AVANT le mélange. */
function prepareQuestion(q){
  const correctText=q.opts[q.ok];
  const shuffled=shuf(q.opts);
  return Object.assign({},q,{opts:shuffled,ok:shuffled.indexOf(correctText)});
}
function beginQ(){
  pool=shuf(QS[pack]).slice(0,cnt).map(prepareQuestion);
  qi=0;score=0;bonus=0;streak=0;best=0;hist=[];answered=false;
  document.getElementById('qz-ml').textContent=ML[mode]+(mode==='inter'?' · '+natFlag:'');
  document.getElementById('qz-pl').textContent=PN[pack];
  document.getElementById('dbar').style.display=mode==='duel'?'grid':'none';
  setActiveNav(null);showPh('ph-quiz');renderQ();
}
function renderQ(){
  if(checkQuota())return; // Bloque si quota épuisé et non payé
  const q=pool[qi];answered=false;
  document.getElementById('qn').textContent='Question '+(qi+1)+' / '+pool.length;
  document.getElementById('qt').textContent=q.q;
  document.getElementById('qh').textContent='Indice : '+q.hint;
  document.getElementById('qref').textContent=q.ref;
  document.getElementById('qfb').className='fb';
  document.getElementById('nb').className='next-btn';
  document.getElementById('pf').className='pts-flash';
  document.getElementById('bb').style.display='inline-block';
  document.getElementById('sv').textContent=streak;
  const pills=document.getElementById('qz-pills');pills.innerHTML='';
  for(let i=0;i<pool.length;i++){const p=document.createElement('div');p.className='qpill'+(i<qi?' done':i===qi?' cur':'');pills.appendChild(p)}
  const opts=document.getElementById('qopts');opts.innerHTML='';
  const L=['A','B','C','D'];
  q.opts.forEach((t,i)=>{const b=document.createElement('button');b.className='opt';b.textContent=L[i]+'. '+t;b.onclick=()=>pick(i);opts.appendChild(b)});
  startTimer();
}
function startTimer(){clearInterval(timerI);timerV=30;updateTimer();timerI=setInterval(()=>{timerV--;updateTimer();if(timerV<=0){clearInterval(timerI);timeout()}},1000)}
function updateTimer(){
  const arc=document.getElementById('t-arc'),lbl=document.getElementById('t-num');
  arc.style.strokeDashoffset=131.9*(1-timerV/30);
  arc.style.stroke=timerV<=10?'#E04040':'#C9991A';
  lbl.textContent=timerV;
  lbl.className='t-lbl'+(timerV<=10?' warn':timerV>20?' bonus-zone':'');
  if(timerV<=20)document.getElementById('bb').style.display='none';
}
function timeout(){
  if(answered)return;answered=true;streak=0;
  const q=pool[qi];
  document.querySelectorAll('.opt').forEach((b,i)=>{b.disabled=true;if(i===q.ok)b.classList.add('ok')});
  const fb=document.getElementById('qfb');fb.className='fb er show';
  playError();
  fb.innerHTML='<strong>⏱ Temps écoulé !</strong> '+q.exp+'<div class="fb-ref">📋 Réf. : '+q.ref+'</div>';
  document.getElementById('sv').textContent=streak;
  document.getElementById('nb').className='next-btn show';
  hist.push({q:q.q,ok:false,exp:q.exp,ref:q.ref,pts:0});
  incrementQPlayed(); // compteur quota
}
function pick(i){
  if(answered)return;clearInterval(timerI);answered=true;
  const q=pool[qi],isOk=i===q.ok,rapid=timerV>20;
  document.querySelectorAll('.opt').forEach((b,j)=>{b.disabled=true;if(j===q.ok)b.classList.add('ok');else if(j===i&&!isOk)b.classList.add('er')});
  const fb=document.getElementById('qfb');
  let pts=0;
  if(isOk){
    pts=25+(rapid?5:0);if(rapid)bonus++;
    score+=pts;streak++;if(streak>best)best=streak;
    playSuccess();
    fb.className='fb show';
    fb.innerHTML='<strong>'+(rapid?'⚡ Bonne réponse ! +'+pts+' pts (dont +5 bonus rapidité)':'✓ Bonne réponse ! +'+pts+' pts')+'</strong> '+q.exp+'<div class="fb-ref">📋 Réf. officielle : '+q.ref+'</div>';
    const pf=document.getElementById('pf');pf.textContent='+'+(rapid?pts+' pts ⚡':pts+' pts');pf.className='pts-flash show';pf.style.color=rapid?'var(--ok)':'var(--gold2)';
    if(mode==='duel'){dsc[qi%2]+=pts;document.getElementById('ds'+(qi%2+1)).textContent=dsc[qi%2]}
  } else {
    streak=0;playError();fb.className='fb er show';
    fb.innerHTML='<strong>✗ Incorrect.</strong> '+q.exp+'<div class="fb-ref">📋 Réf. officielle : '+q.ref+'</div>';
  }
  total+=pts;
  const chip=document.getElementById('total-chip');
  chip.textContent=total+' pts';
  chip.classList.remove('score-anim');void chip.offsetWidth;chip.classList.add('score-anim');
  document.getElementById('sv').textContent=streak;
  document.getElementById('nb').className='next-btn show';
  hist.push({q:q.q,ok:isOk,exp:q.exp,ref:q.ref,pts});
  incrementQPlayed(); // compteur quota
}
function nextQ(){qi++;if(qi>=pool.length){showResults();return}renderQ()}

function showResults(){
  clearInterval(timerI);
  const ok=hist.filter(h=>h.ok).length,pct=Math.round(ok/pool.length*100);
  document.getElementById('ap2').textContent=pct+'%';
  setTimeout(()=>{document.getElementById('arc-f').style.strokeDashoffset=238.8*(1-pct/100)},200);
  document.getElementById('rsc').textContent=score;
  document.getElementById('rok').textContent=ok+'/'+pool.length;
  document.getElementById('rbon').textContent='+'+bonus*5;
  document.getElementById('rrk').textContent=pct>=80?'#'+Math.floor(Math.random()*5+1):'#'+Math.floor(Math.random()*20+8);
  document.getElementById('rttl').textContent=PN[pack];
  document.getElementById('rsub').textContent='Quiz Réglementation bancaire '+selectedZone+' — '+ok+' correctes sur '+pool.length+' · '+bonus+' bonus rapidité';
  const bdg=document.getElementById('rbdg');
  if(pct>=80){bdg.textContent='Excellent ★';bdg.style.cssText='background:rgba(30,200,122,.12);color:#5ED9A0;border:1px solid rgba(30,200,122,.28)'}
  else if(pct>=60){bdg.textContent='Bien ✓';bdg.style.cssText='background:rgba(201,153,26,.14);color:#E8C050;border:1px solid rgba(201,153,26,.3)'}
  else{bdg.textContent='À améliorer';bdg.style.cssText='background:rgba(224,64,64,.1);color:#FF8080;border:1px solid rgba(224,64,64,.22)'}
  // Sauvegarde du score local puis affichage du classement
  saveScore(score,pack);
  const lb=document.getElementById('rlb');
  const colT=lb.closest('.rc')?.querySelector('.col-t');
  if(colT)colT.textContent='Classement local';
  renderLeaderboard('rlb');
  const rv=document.getElementById('rrv');
  rv.innerHTML=hist.slice(0,5).map(h=>`<div class="rv-row ${h.ok?'rv-pass':'rv-fail'}"><b>${h.q.length>48?h.q.substring(0,48)+'…':h.q}</b>${h.exp.substring(0,60)}…<div class="rv-ref">📋 ${h.ref}</div></div>`).join('');
    const newBdgs=checkAndAwardBadges(pct,score,bonus,best,pack,mode);
  if(newBdgs.length){
    setTimeout(()=>{showToast('🏅 Badge débloqué !',BADGES.find(b=>b.id===newBdgs[0])?.name||'');playNotification();},600);
  }
  setTimeout(()=>showVictory(pct,score,newBdgs),200);
  showPh('ph-res');
}
function exportCSV(){
  const rows=['\uFEFFQuestion,Résultat,Points,Référence officielle,Explication'];
  hist.forEach(h=>rows.push('"'+h.q.replace(/"/g,'""')+'","'+(h.ok?'Correct':'Incorrect')+'","'+h.pts+'","'+h.ref.replace(/"/g,'""')+'","'+h.exp.replace(/"/g,'""')+'"'));
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([rows.join('\n')],{type:'text/csv;charset=utf-8'}));
  a.download='regul_arena_'+PN[pack].replace(/[^a-z0-9]/gi,'_')+'.csv';a.click();
}
/* ══ AUDIO ENGINE COMPLET ══ */
let audioCtx=null;
function getCtx(){if(!audioCtx)audioCtx=new(window.AudioContext||window.webkitAudioContext)();return audioCtx;}

function playSound(t){
  if(!soundEnabled)return; // ← respect du toggle son
  try{
    const ctx=getCtx();
    const fn={
      intro:()=>{[261,329,392,523,659,784].forEach((f,i)=>{const o=ctx.createOscillator(),g=ctx.createGain();o.type='triangle';o.connect(g);g.connect(ctx.destination);o.frequency.value=f;g.gain.setValueAtTime(.18,ctx.currentTime+i*.2);g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+i*.2+.55);o.start(ctx.currentTime+i*.2);o.stop(ctx.currentTime+i*.2+.6);})},
      alert:()=>{const o=ctx.createOscillator(),g=ctx.createGain();o.type='sawtooth';o.connect(g);g.connect(ctx.destination);o.frequency.setValueAtTime(440,ctx.currentTime);o.frequency.exponentialRampToValueAtTime(880,ctx.currentTime+.5);g.gain.setValueAtTime(.16,ctx.currentTime);g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+1);o.start();o.stop(ctx.currentTime+1);},
      debrief:()=>{[523,659,784,659,523].forEach((f,i)=>{const o=ctx.createOscillator(),g=ctx.createGain();o.type='sine';o.connect(g);g.connect(ctx.destination);o.frequency.value=f;g.gain.setValueAtTime(.1,ctx.currentTime+i*.38);g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+i*.38+.7);o.start(ctx.currentTime+i*.38);o.stop(ctx.currentTime+i*.38+.75);})}
    };fn[t]&&fn[t]();
  }catch(e){}
  if(typeof window.refreshTopScores==="function") window.refreshTopScores();
}

function playSuccess(){
  if(!soundEnabled)return; // ← respect du toggle son
  try{
    const ctx=getCtx();
    [[523,0],[659,.13],[784,.26]].forEach(([f,t])=>{
      const o=ctx.createOscillator(),g=ctx.createGain();
      o.type='sine';o.connect(g);g.connect(ctx.destination);o.frequency.value=f;
      g.gain.setValueAtTime(.22,ctx.currentTime+t);
      g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+t+.45);
      o.start(ctx.currentTime+t);o.stop(ctx.currentTime+t+.5);
    });
  }catch(e){}
}

function playError(){
  if(!soundEnabled)return; // ← respect du toggle son
  try{
    const ctx=getCtx();
    const o=ctx.createOscillator(),g=ctx.createGain();
    o.type='sine';o.connect(g);g.connect(ctx.destination);
    o.frequency.setValueAtTime(220,ctx.currentTime);
    o.frequency.exponentialRampToValueAtTime(165,ctx.currentTime+.35);
    g.gain.setValueAtTime(.12,ctx.currentTime);
    g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.5);
    o.start();o.stop(ctx.currentTime+.55);
  }catch(e){}
}

function playTransition(){
  try{
    const ctx=getCtx();
    const o=ctx.createOscillator(),g=ctx.createGain();
    o.type='sine';o.connect(g);g.connect(ctx.destination);o.frequency.value=880;
    g.gain.setValueAtTime(.07,ctx.currentTime);
    g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.12);
    o.start();o.stop(ctx.currentTime+.15);
  }catch(e){}
}

function playVictory(){
  try{
    const ctx=getCtx();
    [[523,0],[659,.13],[784,.26],[1047,.4],[784,.56],[1047,.7]].forEach(([f,t])=>{
      const o=ctx.createOscillator(),g=ctx.createGain();
      o.type='triangle';o.connect(g);g.connect(ctx.destination);o.frequency.value=f;
      g.gain.setValueAtTime(.2,ctx.currentTime+t);
      g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+t+.35);
      o.start(ctx.currentTime+t);o.stop(ctx.currentTime+t+.4);
    });
    setTimeout(()=>{
      try{
        const buf=ctx.createBuffer(1,ctx.sampleRate*.2,ctx.sampleRate);
        const d=buf.getChannelData(0);
        for(let i=0;i<d.length;i++)d[i]=(Math.random()*2-1)*Math.exp(-i/(ctx.sampleRate*.04));
        const src=ctx.createBufferSource(),gv=ctx.createGain();
        src.buffer=buf;src.connect(gv);gv.connect(ctx.destination);gv.gain.value=.35;src.start();
      }catch(e){}
    },300);
  }catch(e){}
}

function playNotification(){
  try{
    const ctx=getCtx();
    [[880,0],[1047,.1]].forEach(([f,t])=>{
      const o=ctx.createOscillator(),g=ctx.createGain();
      o.type='sine';o.connect(g);g.connect(ctx.destination);o.frequency.value=f;
      g.gain.setValueAtTime(.14,ctx.currentTime+t);
      g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+t+.25);
      o.start(ctx.currentTime+t);o.stop(ctx.currentTime+t+.3);
    });
  }catch(e){}
}

/* ══ MUSIQUE DE FOND AMBIANTE ══ */
let bgNodes=[],bgOn=false,bgArpInt=null;
function startBgMusic(){
  try{
    const ctx=getCtx();bgNodes=[];
    [130.8,164.8,196,261.6].forEach(f=>{
      const o=ctx.createOscillator(),g=ctx.createGain();
      o.type='sine';o.connect(g);g.connect(ctx.destination);o.frequency.value=f;
      g.gain.value=.016;o.start();bgNodes.push({o,g});
    });
    const arp=[261,329,392,523,659,523,392,329];let ai=0;
    bgArpInt=setInterval(()=>{
      try{
        const o=ctx.createOscillator(),g=ctx.createGain();
        o.type='triangle';o.connect(g);g.connect(ctx.destination);
        o.frequency.value=arp[ai%arp.length];
        g.gain.setValueAtTime(.038,ctx.currentTime);
        g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+1.9);
        o.start();o.stop(ctx.currentTime+2);ai++;
      }catch(e){}
    },2200);
    bgOn=true;
    document.getElementById('music-toggle').textContent='🔊';
    document.getElementById('music-toggle').classList.add('playing');
    showToast('🎼 Ambiance activée','Musique institutionnelle en cours...');
  }catch(e){}
}
function stopBgMusic(){
  try{
    const ctx=getCtx();
    bgNodes.forEach(n=>{
      n.g.gain.setValueAtTime(n.g.gain.value,ctx.currentTime);
      n.g.gain.exponentialRampToValueAtTime(.001,ctx.currentTime+.8);
      n.o.stop(ctx.currentTime+.85);
    });
  }catch(e){}
  bgNodes=[];clearInterval(bgArpInt);bgArpInt=null;bgOn=false;
  document.getElementById('music-toggle').textContent='🎵';
  document.getElementById('music-toggle').classList.remove('playing');
  showToast('🔇 Musique','Musique de fond désactivée');
}
function toggleMusic(){if(bgOn)stopBgMusic();else startBgMusic();}

/* ══ TOAST ══ */
let toastT=null;
function showToast(title,msg,dur=2800){
  const el=document.getElementById('toast');
  document.getElementById('toast-title').textContent=title;
  document.getElementById('toast-msg').textContent=msg;
  el.classList.add('show');clearTimeout(toastT);
  toastT=setTimeout(()=>el.classList.remove('show'),dur);
}

/* ══ BADGES — ordonnés du plus facile au plus difficile (C5) ══ */
const BADGES=[
  {id:'first',   name:'Premier Pas',    icon:'🎓', desc:'Compléter son premier quiz'},
  {id:'faithful',name:'Assidu UEMOA',   icon:'📋', desc:'5 quiz complétés'},
  {id:'duelist', name:'Duelliste',      icon:'⚔️', desc:'Jouer en mode Duel'},
  {id:'champion',name:'Champion ITB',   icon:'🌍', desc:'Jouer en mode Inter-pays'},
  {id:'rapid',   name:'Éclair Régul',   icon:'⚡', desc:'5 bonus rapidité en un quiz'},
  {id:'series',  name:'Série dorée',    icon:'🔥', desc:'Série de 5 bonnes réponses'},
  {id:'expert',  name:'Expert UMOA',    icon:'⚖️', desc:'Terminer 3 packs différents'},
  {id:'master',  name:'Maître Régul',   icon:'🏆', desc:'Score de 250 pts ou plus'},
  {id:'perfect', name:'Sans faute',     icon:'💎', desc:'100% de réussite sur un quiz'},
];

/* ══ CORRECTION_2 — skipIntro() propre ══ */
function skipIntro(){
  const intro=document.getElementById('intro');
  if(intro){
    intro.style.opacity='0';
    intro.style.transition='opacity .3s ease';
    setTimeout(()=>{intro.style.display='none'},300);
  }
}

function loadBadges(){try{return JSON.parse(localStorage.getItem('ra_badges')||'[]');}catch(e){return[];}}
function loadCount(){try{return parseInt(localStorage.getItem('ra_qcount')||0);}catch(e){return 0;}}
function loadPacks(){try{return JSON.parse(localStorage.getItem('ra_packs')||'[]');}catch(e){return[];}}
let unlockedBadges=loadBadges();
let qCount=loadCount();
let usedPacks=loadPacks();

function saveBadgeState(){
  try{
    localStorage.setItem('ra_badges',JSON.stringify(unlockedBadges));
    localStorage.setItem('ra_qcount',qCount);
    localStorage.setItem('ra_packs',JSON.stringify(usedPacks));
  }catch(e){}
}

function checkAndAwardBadges(pct,scoreVal,bonusVal,bestStrk,packIdx,modeVal){
  qCount++;
  if(!usedPacks.includes(packIdx))usedPacks.push(packIdx);
  const newBadges=[];
  const checks=[
    ['first',qCount>=1],
    ['perfect',pct===100],
    ['rapid',bonusVal>=5],
    ['master',scoreVal>=250],
    ['expert',usedPacks.length>=3],
    ['champion',modeVal==='inter'],
    ['duelist',modeVal==='duel'],
    ['series',bestStrk>=5],
    ['faithful',qCount>=5],
  ];
  checks.forEach(([id,cond])=>{
    if(cond&&!unlockedBadges.includes(id)){
      unlockedBadges.push(id);newBadges.push(id);
    }
  });
  saveBadgeState();
  return newBadges;
}

function goBadges(){
  renderBadges();showPh('ph-badges');setActiveNav('nav-bdg');playTransition();
}
function renderBadges(){
  const cnt=document.getElementById('bdg-count');
  if(cnt)cnt.textContent=unlockedBadges.length+'/'+BADGES.length;
  const grid=document.getElementById('bdg-grid');
  if(!grid)return;
  grid.innerHTML=BADGES.map(b=>{
    const ul=unlockedBadges.includes(b.id);
    return '<div class="bdg-card '+(ul?'unlocked':'locked')+'">'+
      (ul?'<div class="bdg-star">★</div>':'')+
      '<span class="bdg-icon">'+b.icon+'</span>'+
      '<div class="bdg-name">'+b.name+'</div>'+
      '<div class="bdg-desc">'+b.desc+'</div>'+
      (!ul?'<div class="bdg-locked-lbl">🔒 Verrouillé</div>':'')+
      '</div>';
  }).join('');
}

/* ══ ÉCRAN VICTOIRE ══ */
function showVictory(pct,scoreVal,newBadgeIds){
  if(pct<60)return;
  const title=pct===100?'Sans faute ! Parfait !':pct>=80?'Excellent !':'Bien joué !';
  const bdg=newBadgeIds.length?BADGES.find(b=>b.id===newBadgeIds[0]):null;
  document.getElementById('victory-title').textContent=title;
  document.getElementById('victory-sub').textContent='Score : '+scoreVal+' pts — Quiz Réglementation bancaire UEMOA';
  const vb=document.getElementById('victory-badge');
  if(bdg){vb.textContent='★ '+bdg.name+' débloqué !';vb.style.display='inline-block';}
  else{vb.style.display='none';}
  document.getElementById('victory-stars').textContent=pct===100?'★★★':pct>=80?'★★☆':'★☆☆';
  document.getElementById('victory-overlay').classList.add('show');
  playVictory();
}
function closeVictory(){
  document.getElementById('victory-overlay').classList.remove('show');
}

/* ══ INITIALISATION ══ */
window.addEventListener('DOMContentLoaded',()=>{
  // i18n : applique les traductions dès le chargement
  applyTranslations();
  // Son : initialise l'UI du toggle
  updateSoundToggleUI();
  // Pseudo : afficher modal si absent (après la fin de l'intro 5s)
  if(!userPseudo){
    setTimeout(()=>document.getElementById('pseudo-modal').classList.add('show'),5600);
  } else {
    updateUserPill();
  }
  // Zone : restaure le dernier choix
  renderPacksForZone();
  // Quota bar : affiche si ≥ 20 questions jouées
  updateQuotaBar();
});

/* ══ PREMIUM — PACKS BIENTÔT DISPONIBLES (sans verrou) ══ */
function showPremiumToast(){ showComingSoon('ce pack'); }
function showComingSoon(packName){
  let t=document.getElementById('coming-soon-toast');
  if(!t){
    t=document.createElement('div');
    t.id='coming-soon-toast';
    t.style.cssText='position:fixed;bottom:30px;left:50%;transform:translateX(-50%);'+
      'background:linear-gradient(135deg,#C9991A,#F5C518);color:#1D3557;'+
      'padding:18px 26px;border-radius:14px;box-shadow:0 8px 30px rgba(0,0,0,.32);'+
      'z-index:9999;text-align:center;max-width:380px;width:90%;'+
      'font-family:inherit;animation:slideUp .4s ease;cursor:pointer;';
    t.onclick=function(){ t.style.display='none'; };
    document.body.appendChild(t);
  }
  t.style.display='block';
  const name = (packName||'').replace('Pack premium ','').replace('aria-label','');
  t.innerHTML=
    '<div style="font-size:24px;margin-bottom:8px">⭐</div>'+
    '<div style="font-weight:800;font-size:15px;margin-bottom:6px">Pack Premium : '+(name||'Contenu en préparation')+'</div>'+
    '<div style="font-size:12px;opacity:.85;line-height:1.6">'+
      'Ce pack est en cours de préparation.<br>'+
      'Les questions seront disponibles très bientôt.<br>'+
      '<b>Regul Arena</b> — Contenu 100% gratuit'+
    '</div>'+
    '<div style="font-size:10px;margin-top:10px;opacity:.7">Appuyer pour fermer</div>';
  setTimeout(function(){ t.style.display='none'; }, 5000);
};
</script>

<!-- ══ LEADERBOARD LOCAL ══ -->
<div class="ph" id="ph-leaderboard">
  <div class="setup-w scroll-inner">
    <div class="setup-ttl">🏆 Classement local</div>
    <div class="setup-sub">Tes 10 meilleurs scores — stockage localStorage</div>
    <div class="card-base" style="margin:16px 0">
      <div class="col-t" style="margin-bottom:12px">Top 10 scores · <span id="lb-pseudo-lbl" style="color:var(--gold2)"></span></div>
      <div id="lb-local-screen"></div>
    </div>
    <!-- Prêt pour migration API Phase 2 -->
    <div style="font-size:10px;color:var(--mu);text-align:center;margin-bottom:14px;font-style:italic;line-height:1.6">
      📍 Stockage local (localStorage) · Migration vers classement en ligne prévue en Phase 2<br>
      Structure : <code style="color:var(--ref);font-size:9px">{pseudo, score, pack, mode, date}</code>
    </div>
    <button class="btn-full" onclick="goHome()">← Retour à l'accueil</button>
  </div>
</div>

<!-- ══ TOAST NOTIFICATION ══ -->
<div id="toast"><b id="toast-title"></b><span id="toast-msg"></span></div>

<!-- ══ MUSIC TOGGLE ══ -->
<div id="music-toggle" onclick="toggleMusic()" title="Musique d'ambiance">🎵</div>

<!-- ══ VICTORY OVERLAY ══ -->
<div id="victory-overlay">
  <div class="victory-inner">
    <span class="victory-trophy">🏆</span>
    <div class="victory-title" id="victory-title">Excellent !</div>
    <div class="victory-sub" id="victory-sub">Quiz Réglementation bancaire UEMOA</div>
    <div class="victory-badge-earned" id="victory-badge">★ Expert UMOA</div>
    <div class="victory-stars" id="victory-stars">★★★</div>
    <button class="btn-victory-close" onclick="closeVictory()">Voir mes résultats →</button>
  </div>
</div>

<!-- ══ BADGES SCREEN ══ -->
<div class="ph" id="ph-badges">
  <div class="setup-w scroll-inner">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:6px;flex-wrap:wrap;gap:8px">
      <div>
        <div class="setup-ttl">🏅 Mes badges réglementaires</div>
        <div class="setup-sub" style="margin-bottom:0">Récompenses débloquées · Quiz Réglementation bancaire UEMOA</div>
      </div>
      <div style="font-size:12px;color:var(--gold2);font-weight:600" id="bdg-count">0/9</div>
    </div>
    <div class="bdg-grid" id="bdg-grid"></div>
    <button class="btn-full" onclick="goHome()">← Retour à l'accueil</button>
  </div>
</div>


<script>
/* ══ TOP SCOREURS WIDGET ══ */
var _tswOpen = false;
function tswToggle(){
  _tswOpen = !_tswOpen;
  document.getElementById('top-scores-widget').classList.toggle('open', _tswOpen);
  if(_tswOpen) tswRender();
}
function tswRender(){
  var list = document.getElementById('tsw-list');
  if(!list) return;
  var scores = [];
  try { scores = JSON.parse(localStorage.getItem('ra_scores')||'[]'); } catch(e){}
  // Top 5
  scores = scores.slice(0,5);
  if(scores.length === 0){
    list.innerHTML = '<div id="tsw-empty">Aucun score encore.<br>Lance ton premier quiz !</div>';
    return;
  }
  var rankClass = ['r1','r2','r3','rx','rx'];
  var rankMedal = ['🥇','🥈','🥉','#4','#5'];
  list.innerHTML = scores.map(function(s,i){
    var initials = (s.pseudo||'??').substring(0,2).toUpperCase();
    var packShort = (s.pack||'').replace(/Pack [0-9]+ — /,'').substring(0,22);
    return '<div class="tsw-row">'
      +'<div class="tsw-rank '+rankClass[i]+'">'+rankMedal[i]+'</div>'
      +'<div class="tsw-av">'+initials+'</div>'
      +'<div class="tsw-info">'
        +'<div class="tsw-name">'+(s.pseudo||'—')+'</div>'
        +'<div class="tsw-pack">'+packShort+'</div>'
      +'</div>'
      +'<div class="tsw-score">'+(s.score||0)+' pts</div>'
    +'</div>';
  }).join('');
}

/* Auto-refresh après chaque sauvegarde de score */
var _origSaveScore = null;
document.addEventListener('DOMContentLoaded', function(){
  // Affiche le widget sur tous les écrans sauf pendant le quiz
  tswRender();
  // Hook saveScore pour actualiser après chaque partie
  if(typeof window.saveScore === 'function'){
    _origSaveScore = window.saveScore;
    window.saveScore = function(){
      _origSaveScore.apply(this, arguments);
      setTimeout(tswRender, 200);
      // Auto-ouvre le widget pour montrer le nouveau score
      if(!_tswOpen){
        _tswOpen = true;
        var w = document.getElementById('top-scores-widget');
        if(w){ w.classList.add('open'); setTimeout(function(){ _tswOpen=false; w.classList.remove('open'); }, 5000); }
      }
    };
  }
  // Masque pendant le quiz, réaffiche ailleurs
  var origShowPh = window.showPh;
  if(typeof origShowPh === 'function'){
    window.showPh = function(id){
      origShowPh.apply(this, arguments);
      var w = document.getElementById('top-scores-widget');
      if(w) w.style.display = (id==='ph-quiz') ? 'none' : 'block';
      if(id==='ph-res'||id==='ph-home') tswRender();
    };
  }
});

/* ══════════════════════════════════════════════════════
   TOP SCORES ENGINE — REGUL ARENA
   Affiche les 5 (ou 3) meilleurs scores en temps réel
   sur chaque écran clé. Données : localStorage ra_scores.
══════════════════════════════════════════════════════ */
(function(){

  var MEDALS = ['r1','r2','r3','rn','rn'];
  var TROPHIES = ['🥇','🥈','🥉','',''];

  /* ── Charge les scores du localStorage ── */
  function loadScores(){
    try{ return JSON.parse(localStorage.getItem('ra_scores')||'[]'); }
    catch(e){ return []; }
  }

  /* ── Rend une liste de scores dans un conteneur ── */
  function renderTopList(containerId, maxN, currentPseudo, filterZone){
    var cont = document.getElementById(containerId);
    if(!cont) return;

    var scores = loadScores();

    /* Filtre par zone si demandé */
    if(filterZone){
      scores = scores.filter(function(s){ return !s.zone || s.zone === filterZone; });
    }

    /* Trie par score desc, garde top N */
    scores.sort(function(a,b){ return (b.score||0)-(a.score||0); });
    var top = scores.slice(0, maxN);

    if(top.length === 0){
      cont.innerHTML = '<div class="tsw-empty">Soyez le premier à jouer !</div>';
      return;
    }

    cont.innerHTML = top.map(function(s, i){
      var isYou = currentPseudo && s.pseudo === currentPseudo;
      var initials = (s.pseudo||'?').substring(0,2).toUpperCase();
      var packShort = (s.pack||'').replace(/Pack \d+ — /,'').replace(/Pack /,'').substring(0,22);
      var rankCls = MEDALS[i] || 'rn';
      var trophy = TROPHIES[i] || (i+1);
      var pts = (s.score||0).toLocaleString('fr-FR');
      var zoneFlag = s.zone==='CEMAC' ? '🌐' : '🌍';
      return '<div class="tsw-row'+(isYou?' tsw-you':'')+'">'
        +'<div class="tsw-rank '+rankCls+'">'+(i<3?trophy:(i+1))+'</div>'
        +'<div class="tsw-av">'+initials+'</div>'
        +'<div class="tsw-info">'
          +'<div class="tsw-name">'+(isYou?'⭐ ':'')+escHtml(s.pseudo||'Joueur')+'</div>'
          +'<div class="tsw-pack">'+zoneFlag+' '+escHtml(packShort)+'</div>'
        +'</div>'
        +'<div class="tsw-score">'+pts+'</div>'
      +'</div>';
    }).join('');
  }

  /* ── Mini widget quiz (top 3 compact) ── */
  function renderMiniQuiz(){
    var cont = document.getElementById('tsw-quiz-mini');
    if(!cont) return;
    var scores = loadScores().sort(function(a,b){return (b.score||0)-(a.score||0);}).slice(0,3);
    if(scores.length===0){ cont.style.display='none'; return; }
    cont.style.display='flex';
    cont.innerHTML = scores.map(function(s,i){
      var m=['🥇','🥈','🥉'][i];
      return '<span style="font-size:9px;color:rgba(201,153,26,.6);white-space:nowrap">'
        +m+' <b style="color:var(--gold2)">'+escHtml((s.pseudo||'?').substring(0,8))+'</b> '
        +'<span style="color:rgba(255,255,255,.4)">'+(s.score||0)+'pts</span></span>';
    }).join('<span style="color:rgba(255,255,255,.15);margin:0 4px">·</span>');
  }

  function escHtml(s){
    return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  }

  /* ── Met à jour le badge de zone dans chaque widget ── */
  function updateZoneLabel(){
    var zone = (typeof selectedZone !== 'undefined') ? selectedZone : 'UEMOA';
    ['tsw-home-zone','tsw-res-zone','tsw-duel-zone'].forEach(function(id){
      var el = document.getElementById(id);
      if(el) el.textContent = zone;
    });
  }

  /* ── Rafraîchit tous les widgets ── */
  function refreshAll(){
    var pseudo = (typeof userPseudo !== 'undefined') ? userPseudo : null;
    var zone   = (typeof selectedZone !== 'undefined') ? selectedZone : null;
    renderTopList('tsw-home-list', 5, pseudo, zone);
    renderTopList('tsw-res-list',  5, pseudo, zone);
    renderTopList('tsw-duel-list', 5, pseudo, null);
    renderMiniQuiz();
    updateZoneLabel();
  }

  /* ── Expose globalement pour que le jeu puisse appeler après save ── */
  window.refreshTopScores = refreshAll;

  /* ── Init au chargement ── */
  document.addEventListener('DOMContentLoaded', function(){
    setTimeout(refreshAll, 400);
  });

  /* ── Rafraîchit aussi quand on revient à l'accueil ── */
  var _origGoHome2 = window.goHome;
  window.goHome = function(){
    if(_origGoHome2) _origGoHome2.apply(this, arguments);
    setTimeout(refreshAll, 200);
  };

  /* ── Rafraîchit aussi à l'affichage des résultats ── */
  var _origShowRes = window.showResults;
  if(typeof window.showResults === 'function'){
    window.showResults = function(){
      _origShowRes.apply(this, arguments);
      setTimeout(refreshAll, 500);
    };
  }

  /* Observe showPh pour déclencher refresh quand ph-res ou ph-home s'affiche */
  var _origShowPh2 = window.showPh;
  window.showPh = function(id){
    if(_origShowPh2) _origShowPh2.apply(this, arguments);
    if(id==='ph-res'||id==='ph-home'||id==='ph-duel'){
      setTimeout(refreshAll, 300);
    }
  };

})();
</script>

</body>
</html>
# MY-PLATEFORME-REGUL-ARENA
VERSION DEFINITIVE EN LIGNE REGUL ARENA
