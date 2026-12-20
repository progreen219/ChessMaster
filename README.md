<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ChessMaster 2.3</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<style>
:root{
 --bg:#09100c;
 --panel:#151f19;
 --border:#2c4031;
 --green:#9ae96e;
 --muted:#9aafa0;
 --light:#e4edcf;
 --dark:#719653;
}
*{box-sizing:border-box}
[hidden]{display:none!important}
body{
 margin:0;
 min-height:100vh;
 color:#f1f7f2;
 background:
 radial-gradient(ellipse at 85% 0%,#1b3a24,transparent 43%),
 var(--bg);
 font-family:Manrope,Arial,sans-serif;
}
button,input,select{font:inherit}
button{
 border:0;
 background:none;
 color:inherit;
 font-weight:800;
 cursor:pointer;
 transition:.22s;
}
button:hover{filter:brightness(1.13)}
button:active{transform:scale(.97)}
button:disabled{opacity:.4;cursor:not-allowed}
button:focus-visible{outline:3px solid var(--green)}
h1,h2,h3,p{margin:0}
h2{font-size:24px;letter-spacing:-.8px}
p{color:var(--muted);font-size:14px;line-height:1.7}
.green{color:var(--green)}
.full{width:100%}
.center{text-align:center}
.container{max-width:1350px;margin:auto;padding:0 32px 45px}
header{
 display:flex;
 align-items:center;
 justify-content:space-between;
 min-height:92px;
 margin-bottom:30px;
 border-bottom:1px solid #ffffff0d;
}
.logo{
 display:flex;
 align-items:center;
 font-size:27px;
 letter-spacing:-1.3px;
 font-weight:800;
}
.logoIcon{
 width:49px;
 height:49px;
 border-radius:15px;
 display:grid;
 place-items:center;
 margin-right:10px;
 font-size:37px;
 font-family:Georgia,serif;
 color:#14290d;
 background:linear-gradient(135deg,#caff9e,#67be44);
 box-shadow:0 5px 30px #83d65a25;
}
.actions{display:flex;align-items:center;gap:12px}
.icon,.profile{
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:14px;
 min-height:46px;
 padding:10px 15px;
}
.icon{font-size:21px}
.profile{color:var(--green)}
.icon:hover,.profile:hover{background:#273b2c}
.primary,.secondary,.danger{
 display:inline-flex;
 justify-content:center;
 align-items:center;
 gap:8px;
 padding:15px 22px;
 border-radius:14px;
 font-size:15px;
 font-weight:800;
}
.primary{
 color:#14270e;
 background:linear-gradient(135deg,#b2f488,#75cb4b);
 box-shadow:0 6px 25px #83d65a18;
}
.primary:hover{
 transform:translateY(-3px);
 box-shadow:0 10px 30px #83d65a40;
}
.secondary{
 background:#223127;
 border:1px solid #34493a;
}
.danger{
 background:#3a2023;
 color:#ff9999;
 border:1px solid #663337;
}
.screen{animation:appear .4s ease}
@keyframes appear{
 from{opacity:0;transform:translateY(15px)}
 to{opacity:1;transform:translateY(0)}
}
.hero{
 position:relative;
 isolation:isolate;
 overflow:hidden;
 padding:55px;
 min-height:385px;
 border-radius:30px;
 border:1px solid #3b5b40;
 background:
 radial-gradient(circle at 81% 50%,#447941,transparent 35%),
 linear-gradient(115deg,#15261a,#1b3923);
}
.hero:before{
 content:"";
 position:absolute;
 inset:0;
 z-index:-1;
 background:conic-gradient(
 #ffffff09 25%,transparent 0 50%,
 #ffffff09 0 75%,transparent 0
 );
 background-size:105px 105px;
 transform:rotate(-18deg) scale(1.5);
 mask-image:linear-gradient(90deg,transparent 25%,black);
}
.heroText{position:relative;z-index:2}
.badge{
 display:flex;
 align-items:center;
 gap:9px;
 color:#b4f894;
 font-size:11px;
 letter-spacing:2px;
 font-weight:800;
 margin-bottom:23px;
}
.dot{
 width:8px;height:8px;
 border-radius:50%;
 background:var(--green);
 box-shadow:0 0 15px var(--green);
 animation:pulse 2s infinite;
}
@keyframes pulse{50%{opacity:.35}}
.hero h1{
 font-size:clamp(45px,6vw,82px);
 line-height:1.04;
 letter-spacing:-4px;
 font-weight:800;
}
.hero p{
 max-width:430px;
 margin:22px 0 30px;
 color:#bbd2bf;
 font-size:16px;
}
.heroArt{
 position:absolute;
 right:4%;
 top:0;
 width:42%;
 height:100%;
 display:grid;
 place-items:center;
 pointer-events:none;
}
.heroPiece{
 font-size:clamp(270px,33vw,440px);
 font-family:Georgia,"DejaVu Sans",serif;
 background:linear-gradient(135deg,#efffe4,#a5de84,#3c7138);
 background-clip:text;
 -webkit-background-clip:text;
 color:transparent;
 line-height:1;
 filter:drop-shadow(20px 30px 16px #0005);
 animation:float 6s infinite ease-in-out;
}
@keyframes float{
 0%,100%{transform:translateY(0) rotate(-13deg)}
 50%{transform:translateY(-16px) rotate(-8deg)}
}
.ring{
 position:absolute;
 width:85%;
 aspect-ratio:1;
 border:1px solid #d5ffc225;
 border-radius:50%;
}
.ring.two{width:110%}
.heading{
 display:flex;
 justify-content:space-between;
 align-items:center;
 margin:36px 0 20px;
}
.heading small{color:var(--muted)}
.cards{
 display:grid;
 grid-template-columns:repeat(3,minmax(0,1fr));
 gap:19px;
}
.cards.extra{
 grid-template-columns:repeat(2,minmax(0,1fr));
 margin-top:19px;
}
.card{
 position:relative;
 overflow:hidden;
 border-radius:23px;
 text-align:left;
 padding:28px;
 border:1px solid var(--border);
 background:var(--panel);
}
.card:after{
 content:"";
 width:220px;height:220px;
 position:absolute;
 right:-75px;top:-75px;
 background:radial-gradient(circle,var(--accent),transparent 70%);
 opacity:.11;
 pointer-events:none;
 transition:.3s;
}
.card:hover{
 transform:translateY(-7px);
 border-color:var(--accent);
 background:#1a2820;
 box-shadow:0 15px 35px #0003;
}
.card:hover:after{opacity:.22}
.cardIcon{
 width:59px;height:59px;
 display:grid;
 place-items:center;
 background:color-mix(in srgb,var(--accent) 13%,transparent);
 color:var(--accent);
 border-radius:18px;
 font-size:29px;
 margin-bottom:22px;
}
.card h3{font-size:21px;margin-bottom:7px}
.card p{font-weight:500}
.link{color:var(--accent);margin-top:22px;font-size:14px}
.live{
 position:absolute;
 right:22px;top:24px;
 color:#ff9191;
 background:#ff656519;
 padding:7px 13px;
 border-radius:18px;
 font-size:11px;
 animation:pulse 2s infinite;
}
.stats{
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:16px;
}
.stat{
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:19px;
 padding:23px;
}
.stat strong{display:block;font-size:35px;margin-top:10px}
footer{text-align:center;color:#708b77;font-size:12px;padding-top:35px}
dialog,.authCard{
 background:#141e17;
 padding:29px;
 border:1px solid #344b38;
 border-radius:25px;
 color:white;
 box-shadow:0 30px 100px #0008;
 width:min(530px,95vw);
}
dialog{max-height:92vh;overflow:auto}
dialog[open]{animation:appear .25s ease}
dialog::backdrop{background:#050a07ce;backdrop-filter:blur(9px)}
.modalTitle{
 display:flex;
 justify-content:space-between;
 align-items:center;
 margin-bottom:15px;
}
.close{font-size:22px;color:var(--muted)}
label{display:block;font-size:14px;font-weight:700;margin:20px 0 9px}
input,select{
 width:100%;
 padding:15px;
 background:#0c1510;
 border:1px solid #304535;
 outline:none;
 border-radius:13px;
 color:white;
}
input:focus,select:focus{
 border-color:var(--green);
 box-shadow:0 0 0 4px #83d65a13;
}
.checkbox{display:flex;align-items:center;gap:12px}
.checkbox input{width:20px;height:20px;accent-color:var(--green)}
.authScreen{
 display:grid;
 place-items:center;
 min-height:100vh;
 padding:20px;
 background:radial-gradient(circle at 50% 30%,#23452d,transparent 48%),#080e0a;
}
.authCard{width:min(440px,100%);animation:appear .5s}
.authLogo{display:flex;justify-content:center;margin:5px 0 29px}
.tabs{
 display:flex;
 padding:5px;
 border-radius:14px;
 background:#0b130e;
 margin:23px 0;
}
.tabs button{flex:1;padding:13px 5px;color:var(--muted);border-radius:10px}
.tabs button.selected{background:#263d2b;color:var(--green)}
.error{color:#ff8a8a;margin:15px 0;font-size:13px}
.note{font-size:12px;margin-top:20px;text-align:center}
#setup{width:min(680px,95vw)}
.botGrid{
 display:grid;
 grid-template-columns:repeat(3,minmax(0,1fr));
 gap:12px;
 margin:14px 0 20px;
}
.bot{
 position:relative;
 display:flex;
 flex-direction:column;
 align-items:center;
 justify-content:center;
 min-height:195px;
 border:1px solid #354739;
 padding:20px 8px;
 border-radius:20px;
 background:linear-gradient(145deg,#203027,#152019);
 overflow:hidden;
}
.bot:before{
 content:"";
 position:absolute;
 top:0;
 width:70%;
 height:3px;
 background:var(--accent);
}
.bot.selected,.bot:hover{
 border-color:var(--accent);
 background:
 radial-gradient(circle at 50% 0%,var(--glow),transparent 80%),
 #18251d;
 box-shadow:0 0 22px var(--glow);
}
.bot:hover{transform:translateY(-5px)}
.robot{font-size:44px;margin-bottom:10px}
.bot strong,.stars{color:var(--accent)}
.stars{font-size:16px;margin:9px 0}
.bot small{color:var(--muted);font-size:11px}
.bot.selected:after{
 content:"✓";
 position:absolute;
 top:10px;right:10px;
 background:var(--accent);
 color:#14200f;
 width:21px;height:21px;
 border-radius:50%;
 display:grid;
 place-items:center;
}
.info{
 padding:15px;
 line-height:1.6;
 background:#1b3021;
 color:#b7d7bf;
 border:1px solid #345239;
 font-size:13px;
 border-radius:14px;
 margin:14px 0;
}
.timeGrid,.colorGrid{
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:9px;
 margin:12px 0 22px;
}
.colorGrid{grid-template-columns:repeat(3,1fr)}
.option{
 padding:13px 6px;
 border-radius:12px;
 background:#202e24;
 border:1px solid #304335;
 color:#bbccbf;
 font-size:14px;
}
.option.selected{
 color:var(--green);
 border-color:var(--green);
 background:#83d65a1c;
}
.gameLayout{
 display:grid;
 grid-template-columns:minmax(0,1fr) 320px;
 gap:28px;
 align-items:start;
}
.boardColumn{width:100%;max-width:min(780px,77vh);margin:auto}
.player{display:flex;align-items:center;gap:13px;padding:13px 0}
.avatar{
 display:grid;
 place-items:center;
 width:43px;height:43px;
 flex-shrink:0;
 font-size:25px;
 border-radius:13px;
 color:#cbffad;
 background:linear-gradient(135deg,#416e42,#203b27);
}
.player strong{overflow-wrap:anywhere}
.player small{display:block;color:var(--muted);font-size:12px}
.clock{
 margin-left:auto;
 padding:9px 17px;
 background:#1d2b21;
 border-radius:13px;
 font-size:27px;
 font-weight:800;
 font-variant-numeric:tabular-nums;
}
.clock.active{background:#dcefd2;color:#192b17}
.clock.low{color:#f44b50}
.boardStage{position:relative;isolation:isolate}
.board{
 width:100%;
 aspect-ratio:1;
 display:grid;
 grid-template-columns:repeat(8,1fr);
 grid-template-rows:repeat(8,1fr);
 overflow:hidden;
 border-radius:15px;
 box-shadow:0 20px 55px #0005;
 user-select:none;
 touch-action:manipulation;
 container-type:inline-size;
}
.square{
 position:relative;
 display:grid;
 place-items:center;
 padding:0;
 min-width:0;
 overflow:hidden;
}
.square:hover{filter:none}
.square:active{transform:none}
.light{background:var(--light)}
.dark{background:var(--dark)}
.square.last{box-shadow:inset 0 0 0 100px #e7ef4855}
.square.selected{box-shadow:inset 0 0 0 100px #c5f836a0}
.square.target:after{
 content:"";
 position:absolute;
 width:28%;
 aspect-ratio:1;
 background:#17392270;
 border-radius:50%;
 z-index:3;
}
.square.capture:after{
 content:"";
 position:absolute;
 inset:5%;
 border:5px solid #99282788;
 border-radius:50%;
 z-index:3;
}
.piece{
 position:absolute;
 pointer-events:none;
 font-family:"DejaVu Sans","Segoe UI Symbol",Georgia,serif;
 font-size:10cqw;
 line-height:1;
 z-index:2;
 transition:.15s;
 filter:drop-shadow(0 3px 1px #0002);
}
.whitePiece{color:white;-webkit-text-stroke:.55px #303a2d;text-shadow:0 1px 3px #222}
.blackPiece{color:#19221c;text-shadow:0 1px 1px #fff3}
.square:hover .piece{transform:scale(1.08)}
.coord{
 position:absolute;
 font-size:clamp(8px,1vw,13px);
 font-weight:800;
 color:#40613c;
 pointer-events:none;
}
.dark .coord{color:#eff9df}
.file{bottom:2px;right:5px}
.rank{top:2px;left:5px}
.square.check{
 background:radial-gradient(circle,#ffaaa1,#f64646 55%,#9f1721)!important;
 animation:dangerGlow 1.3s infinite;
}
.square.check.selected{outline:4px solid #eaff94;outline-offset:-4px}
@keyframes dangerGlow{
 50%{box-shadow:inset 0 0 30px #d70000bb}
}
#checkBanner{
 position:absolute;
 inset:0;
 display:grid;
 place-items:center;
 z-index:20;
 pointer-events:none;
 overflow:hidden;
 border-radius:15px;
}
.checkText{
 width:100%;
 padding:22px 0;
 background:linear-gradient(90deg,transparent,#37070de6 26%,#37070de6 74%,transparent);
 color:#fff5f5;
 font-size:clamp(42px,7vw,90px);
 letter-spacing:6px;
 font-weight:800;
 text-align:center;
 text-shadow:0 0 7px #ff6464,0 0 20px #ff3030,0 0 50px #e00000;
}
.checkText:before,.checkText:after{
 content:"";
 display:block;
 width:55%;
 height:2px;
 margin:9px auto;
 background:linear-gradient(90deg,transparent,#ff7777,#fff,transparent);
}
#checkBanner.show{animation:checkFade 1.5s ease both}
#checkBanner.show .checkText{animation:checkZoom 1.5s ease both}
@keyframes checkFade{
 0%{opacity:0}
 15%,68%{opacity:1}
 100%{opacity:0}
}
@keyframes checkZoom{
 0%{transform:scale(.55);filter:blur(10px)}
 20%{transform:scale(1.12);filter:blur(0)}
 37%,70%{transform:scale(1)}
 100%{transform:scale(1.18);filter:blur(4px)}
}
.panel{
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:23px;
 padding:23px;
}
.status{
 background:#83d65a12;
 border:1px solid #83d65a25;
 color:var(--green);
 padding:16px;
 border-radius:14px;
 font-weight:800;
 font-size:14px;
 margin:17px 0;
 line-height:1.55;
}
.thinking:after{
 content:"•••";
 margin-left:8px;
 letter-spacing:4px;
 animation:pulse .8s infinite;
}
.history{
 height:220px;
 overflow:auto;
 margin:14px 0 20px;
 scrollbar-color:#45634a transparent;
}
.move{
 display:grid;
 grid-template-columns:36px 1fr 1fr;
 padding:10px;
 border-radius:8px;
 font-size:14px;
 font-weight:600;
}
.move:nth-child(odd){background:#ffffff06}
.move span:first-child{color:var(--muted)}
.controls{display:grid;gap:10px}
.roomCode{
 color:var(--green);
 text-align:center;
 font-size:32px;
 font-weight:800;
 letter-spacing:5px;
 padding:22px 8px;
 margin:20px 0;
 border:1px dashed #5f9e52;
 border-radius:15px;
 background:#83d65a0c;
 user-select:all;
}
.divider{color:var(--muted);text-align:center;margin:22px 0;font-size:12px}
.wide{width:min(900px,95vw)}
.lessonLayout{
 display:grid;
 grid-template-columns:1.2fr 1fr;
 gap:25px;
 align-items:center;
}
.progress{height:9px;background:#25352a;border-radius:20px;overflow:hidden;margin:20px 0}
.progress div{height:100%;background:linear-gradient(90deg,#66b943,#aff588);transition:.4s}
.lessonPiece{font-size:75px;color:#ddf9cb;font-family:Georgia,serif}
.liveRow{
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:14px;
 flex-wrap:wrap;
 border:1px solid var(--border);
 border-radius:17px;
 padding:18px;
 margin:15px 0;
 background:#19261d;
 overflow-wrap:anywhere;
}
.promotion{display:flex;gap:10px;margin-top:20px}
.promotion button{flex:1;background:#26372a;font-size:39px;border-radius:12px;padding:10px}
#toast{
 position:fixed;
 bottom:24px;
 left:50%;
 transform:translateX(-50%);
 width:max-content;
 max-width:90vw;
 padding:15px 22px;
 border-radius:14px;
 background:#25412b;
 border:1px solid #54835a;
 color:#e0ffda;
 z-index:500;
 font-size:14px;
 box-shadow:0 15px 35px #0006;
}
@media(max-width:900px){
 .container{padding:0 20px 25px}
 .gameLayout{grid-template-columns:minmax(0,1fr) 250px;gap:15px}
 .hero{padding:40px}
 .heroArt{opacity:.6}
 .card{padding:20px}
}
@media(max-width:720px){
 .container{padding:0 13px 25px}
 header{min-height:75px;margin-bottom:19px}
 .logo{font-size:21px}
 .logoIcon{width:38px;height:38px;font-size:29px}
 .profile{display:none}
 .actions{gap:8px}
 .icon{padding:8px 12px}
 .hero{padding:30px 21px;min-height:320px}
 .hero h1{font-size:45px;letter-spacing:-2px}
 .hero p{font-size:14px;max-width:85%}
 .heroArt{opacity:.26;right:0}
 .heroPiece{font-size:250px}
 .cards,.cards.extra,.gameLayout,.lessonLayout{grid-template-columns:1fr;gap:13px}
 .cards.extra{margin-top:13px}
 .stats{grid-template-columns:repeat(2,1fr)}
 .stat{padding:16px}
 .heading small{display:none}
 .boardColumn{max-width:100%}
 .clock{font-size:21px;padding:9px 13px}
 .history{height:150px}
 .panel,dialog{padding:19px}
 .roomCode{font-size:24px}
 .botGrid{grid-template-columns:1fr}
 .bot{min-height:115px;padding:13px}
 .robot{font-size:29px;margin-bottom:5px}
 .stars{margin:5px 0}
}
@media(prefers-reduced-motion:reduce){
 *{animation:none!important;transition:none!important}
}
</style>
</head>
<body>

<section class="authScreen" id="auth">
<div class="authCard">
<div class="authLogo">
<div class="logo">
<span class="logoIcon">♞</span>
Chess<span class="green">Master</span>
</div>
</div>
<h2 class="center" id="authTitle">С возвращением!</h2>
<p class="center">Твоё мастерство начинается здесь.</p>
<div class="tabs">
<button id="loginTab" class="selected">Вход</button>
<button id="registerTab">Регистрация</button>
</div>
<form id="authForm">
<label>Никнейм</label>
<input id="authName" autocomplete="username" maxlength="20" required placeholder="Введи никнейм">
<label>Пароль</label>
<input id="password" type="password" autocomplete="current-password" minlength="8" maxlength="128" required placeholder="Минимум 8 символов">
<div id="confirmBlock" hidden>
<label>Подтверди пароль</label>
<input id="confirmPassword" type="password" autocomplete="new-password" placeholder="Повтори пароль">
</div>
<p class="error" id="authError"></p>
<button class="primary full" id="authSubmit">Войти</button>
</form>
<p class="note">Локальный аккаунт хранится в этом браузере. Используй отдельный игровой пароль.</p>
</div>
</section>

<div class="container" id="app" hidden>
<header>
<button class="logo" id="homeButton">
<span class="logoIcon">♞</span>
Chess<span class="green">Master</span>
</button>
<div class="actions">
<button class="icon" id="fullscreen">⛶</button>
<button class="icon" id="settings">⚙</button>
<button class="profile" id="profile">Игрок</button>
</div>
</header>

<section id="home" class="screen">
<div class="hero">
<div class="heroText">
<div class="badge">
<span class="dot"></span>
CHESSMASTER • VERSION 2.3
</div>
<h1>Твой ход.<br><span class="green">Твоя победа.</span></h1>
<p>Сражайся с друзьями, побеждай сильных ботов и захвати короля соперника.</p>
<button class="primary" id="heroPlay">▶ Начать игру</button>
</div>
<div class="heroArt">
<div class="ring"></div>
<div class="ring two"></div>
<div class="heroPiece">♞</div>
</div>
</div>

<div class="heading">
<h2>Выбери режим</h2>
<small>Играй так, как нравится тебе</small>
</div>

<div class="cards">
<button class="card" id="onlineCard" style="--accent:#93e86d">
<div class="cardIcon">⚔</div>
<h3>С другом</h3>
<p>Игра через интернет по коду комнаты</p>
<div class="link">Создать комнату ↗</div>
</button>

<button class="card" id="botCard" style="--accent:#b99aff">
<div class="cardIcon">🤖</div>
<h3>С компьютером</h3>
<p>Три уровня сложности и усиленный интеллект</p>
<div class="link">Выбрать сложность ↗</div>
</button>

<button class="card" id="localCard" style="--accent:#f1c574">
<div class="cardIcon">♟♙</div>
<h3>На двоих</h3>
<p>Играй с другом на одном устройстве</p>
<div class="link">Начать партию ↗</div>
</button>
</div>

<div class="cards extra">
<button class="card" id="learnCard" style="--accent:#74d6ff">
<div class="cardIcon">🎓</div>
<h3>Обучение</h3>
<p>Научись играть с нуля</p>
<div class="link" id="learnLabel">Начать обучение ↗</div>
</button>

<button class="card" id="liveCard" style="--accent:#ff8989">
<div class="live">● LIVE</div>
<div class="cardIcon">◉</div>
<h3>Открытые игры</h3>
<p>Наблюдай за партиями других игроков</p>
<div class="link">Смотреть партии ↗</div>
</button>
</div>

<div class="heading">
<h2>Твоя статистика</h2>
<small>На этом устройстве</small>
</div>
<div class="stats">
<div class="stat"><p>🎮 Всего партий</p><strong id="total">0</strong></div>
<div class="stat"><p>🏆 Победы</p><strong id="wins" class="green">0</strong></div>
<div class="stat"><p>🤝 Ничьи</p><strong id="draws" style="color:#a8c5fc">0</strong></div>
<div class="stat"><p>⚔ Поражения</p><strong id="losses" style="color:#f18b8b">0</strong></div>
</div>
<footer>♞ ChessMaster 2.3 • Играй. Думай. Побеждай.</footer>
</section>

<section id="gameScreen" class="screen" hidden>
<div class="gameLayout">
<div class="boardColumn">
<div class="player">
<div id="topAvatar" class="avatar">♚</div>
<div><strong id="topName"></strong><small id="topColor"></small></div>
<div class="clock" id="topClock">10:00</div>
</div>
<div class="boardStage">
<div class="board" id="board"></div>
<div id="checkBanner" hidden>
<div class="checkText">ШАХ!</div>
</div>
</div>
<div class="player">
<div id="bottomAvatar" class="avatar">♔</div>
<div><strong id="bottomName"></strong><small id="bottomColor"></small></div>
<div class="clock" id="bottomClock">10:00</div>
</div>
</div>

<div class="panel">
<h2 id="gameTitle">Партия</h2>
<div class="info">
<strong class="green">♚ Охота на короля</strong><br>
Шах можно игнорировать. Для победы возьми короля противника.
</div>
<div class="status" id="status">Ход белых</div>
<p id="roomInfo"></p>
<h3>История ходов</h3>
<div id="history" class="history"></div>
<div class="controls">
<button class="secondary" id="flip">↻ Перевернуть доску</button>
<button class="secondary" id="offerDraw">🤝 Предложить ничью</button>
<button class="danger" id="resign">⚑ Сдаться</button>
<button class="primary" id="rematch" hidden>↻ Реванш</button>
<button class="secondary" id="exit">← Главное меню</button>
</div>
</div>
</div>
</section>
</div>

<dialog id="setup">
<div class="modalTitle">
<h2 id="setupTitle">Новая партия</h2>
<button class="close" data-close="setup">✕</button>
</div>
<div id="botOptions">
<label>Выбери сложность бота</label>
<div id="botGrid" class="botGrid"></div>
<div class="info" id="botInfo"></div>
</div>
<label>Контроль времени</label>
<div id="timeGrid" class="timeGrid"></div>
<div id="colorOptions">
<label>Цвет фигур</label>
<div class="colorGrid" id="colorGrid"></div>
</div>
<button class="primary full" id="startGame">▶ Начать партию</button>
</dialog>

<dialog id="settingsDialog">
<div class="modalTitle">
<h2>⚙ Настройки</h2>
<button class="close" data-close="settingsDialog">✕</button>
</div>
<label>Твой аккаунт</label>
<input id="nickname" readonly>
<label>Оформление доски</label>
<select id="theme">
<option value="green">🌿 Изумрудная классика</option>
<option value="blue">🌊 Синий океан</option>
<option value="wood">🪵 Натуральное дерево</option>
<option value="purple">💜 Аметист</option>
<option value="black">🖤 Обсидиан</option>
<option value="gold">👑 Королевское золото</option>
</select>
<label class="checkbox"><input type="checkbox" id="sounds">Звуковые эффекты</label>
<button class="primary full" id="saveSettings">Сохранить настройки</button>
<br><br>
<button class="secondary full" id="clearStats">Сбросить статистику</button>
<br><br>
<button class="danger full" id="logout">Выйти из аккаунта</button>
</dialog>

<dialog id="promotionDialog">
<h2>Превращение пешки</h2>
<p>Выбери новую фигуру</p>
<div class="promotion">
<button data-piece="q">♛</button>
<button data-piece="r">♜</button>
<button data-piece="b">♝</button>
<button data-piece="n">♞</button>
</div>
</dialog>

<dialog id="learnDialog" class="wide">
<div class="modalTitle">
<h2>🎓 Школа шахмат</h2>
<button class="close" data-close="learnDialog">✕</button>
</div>
<strong class="green" id="lessonNumber"></strong>
<div class="progress"><div id="lessonProgress"></div></div>
<div class="lessonLayout">
<div class="board" id="lessonBoard"></div>
<div>
<div class="lessonPiece" id="lessonPiece"></div>
<h2 id="lessonTitle"></h2>
<p id="lessonDescription"></p>
<div class="status" id="lessonTip"></div>
<button class="primary full" id="nextLesson">Следующий урок →</button>
<br><br>
<button class="secondary full" id="repeatLesson">↻ Повторить урок</button>
</div>
</div>
</dialog>

<dialog id="onlineDialog">
<div class="modalTitle">
<h2>⚔ Игра с другом</h2>
<button class="close" id="closeOnline">✕</button>
</div>
<div id="onlineOptions">
<p>Создай комнату или введи код друга.</p>
<label>Контроль времени</label>
<select id="onlineTime">
<option value="1">1 минута — Пуля</option>
<option value="3">3 минуты — Блиц</option>
<option value="5">5 минут — Блиц</option>
<option value="10" selected>10 минут — Рапид</option>
<option value="15">15 минут — Рапид</option>
<option value="30">30 минут — Классика</option>
<option value="0">Без ограничения</option>
</select>
<label class="checkbox">
<input type="checkbox" id="publicRoom" checked>
Показывать в открытых играх
</label>
<button class="primary full" id="createRoom">＋ Создать комнату</button>
<div class="divider">ИЛИ</div>
<input id="joinCode" maxlength="8" placeholder="Код комнаты" style="text-align:center;text-transform:uppercase">
<br><br>
<button class="secondary full" id="joinRoom">→ Присоединиться</button>
</div>
<div id="waiting" hidden>
<p class="center" id="waitingText"></p>
<div class="roomCode" id="roomCode">••••••••</div>
<button class="primary full" id="copyCode">Копировать код</button>
</div>
<p class="error" id="networkError"></p>
</dialog>

<dialog id="liveDialog" class="wide">
<div class="modalTitle">
<h2>🔴 Открытые игры</h2>
<button class="close" data-close="liveDialog">✕</button>
</div>
<p id="directoryStatus">Поиск открытых игр...</p>
<div id="liveGames"></div>
<button class="secondary full" id="refreshLive">↻ Обновить список</button>
<div class="divider">СМОТРЕТЬ ПО КОДУ</div>
<input id="watchCode" maxlength="8" placeholder="Код открытой комнаты">
<br><br>
<button class="primary full" id="watchByCode">👁 Наблюдать</button>
<p class="error" id="watchError"></p>
</dialog>

<div id="toast" hidden></div>

<script>
"use strict";

const $=id=>document.getElementById(id);

function el(tag,cls="",text=""){
 const n=document.createElement(tag);
 n.className=cls;
 n.textContent=text;
 return n;
}

const other=c=>c==="w"?"b":"w";

const symbols={
 k:"♚",q:"♛",r:"♜",b:"♝",n:"♞",p:"♟"
};

const themes={
 green:["#e4edcf","#719653"],
 blue:["#dcebf2","#5481a0"],
 wood:["#f2d6ac","#a97148"],
 purple:["#e8d9f4","#8762aa"],
 black:["#c4ccc7","#454e49"],
 gold:["#f3e0b7","#a38443"]
};

const bots=[
 {
  name:"Бот лёгкий",
  color:"#96ed70",
  glow:"#81de5530",
  stars:"★★☆☆☆",
  text:"Развитие и атака",
  info:"Ищет выгодные взятия, развивает фигуры и старается защищать короля.",
  depth:3,budget:500
 },
 {
  name:"Бот средний",
  color:"#ffcc63",
  glow:"#ffbf3830",
  stars:"★★★★☆",
  text:"Тактика и комбинации",
  info:"Просчитывает ответные ходы, создаёт угрозы и борется за преимущество.",
  depth:5,budget:1500
 },
 {
  name:"Бот сложный",
  color:"#ff7777",
  glow:"#ff454530",
  stars:"★★★★★",
  text:"Углублённый расчёт",
  info:"Самый сильный уровень. Получает больше времени на поиск комбинаций и выгодных продолжений.",
  depth:7,budget:4000
 }
];

let toastTimer;

function toast(text){
 $("toast").textContent=text;
 $("toast").hidden=false;
 clearTimeout(toastTimer);
 toastTimer=setTimeout(()=>{
  $("toast").hidden=true;
 },3000);
}

document.querySelectorAll("[data-close]").forEach(b=>{
 b.onclick=()=>$(b.dataset.close).close();
});

function read(key,fallback){
 try{
  return JSON.parse(
   localStorage.getItem("cm2_"+key)
  )??fallback;
 }catch{return fallback}
}

function save(key,value){
 try{
  localStorage.setItem("cm2_"+key,JSON.stringify(value));
  return true;
 }catch{return false}
}

let account="";
let nickname="";
let registering=false;
let stats={w:0,l:0,d:0};
let theme="green";
let sounds=true;

const userKey=k=>account+"_"+k;

let audio;

document.addEventListener("pointerdown",()=>{
 try{
  audio??=new AudioContext();
  audio.resume();
 }catch{}
});

function sound(freq=480,duration=.1){
 if(!audio||!sounds)return;
 try{
  const o=audio.createOscillator();
  const g=audio.createGain();
  o.frequency.value=freq;
  g.gain.setValueAtTime(.065,audio.currentTime);
  g.gain.exponentialRampToValueAtTime(.001,audio.currentTime+duration);
  o.connect(g);
  g.connect(audio.destination);
  o.start();
  o.stop(audio.currentTime+duration);
 }catch{}
}

function authMode(value){
 registering=value;
 $("registerTab").classList.toggle("selected",value);
 $("loginTab").classList.toggle("selected",!value);
 $("confirmBlock").hidden=!value;
 $("confirmPassword").required=value;
 $("authTitle").textContent=value?"Создай аккаунт":"С возвращением!";
 $("authSubmit").textContent=value?"Создать аккаунт":"Войти";
 $("password").autocomplete=value?"new-password":"current-password";
 $("authError").textContent="";
}

$("registerTab").onclick=()=>authMode(true);
$("loginTab").onclick=()=>authMode(false);

async function passwordKey(password,salt){
 const key=await crypto.subtle.importKey(
  "raw",new TextEncoder().encode(password),
  "PBKDF2",false,["deriveBits"]
 );

 const result=await crypto.subtle.deriveBits({
  name:"PBKDF2",
  salt:new Uint8Array(salt),
  hash:"SHA-256",
  iterations:600000
 },key,256);

 return Array.from(new Uint8Array(result))
  .map(v=>v.toString(16).padStart(2,"0")).join("");
}

$("authForm").onsubmit=async event=>{
 event.preventDefault();

 const name=$("authName").value.trim();
 const pass=$("password").value;
 const id=name.toLowerCase();

 if(!/^[a-zA-Zа-яА-ЯёЁ0-9_]{3,20}$/.test(name)){
  $("authError").textContent="Никнейм: от 3 до 20 букв, цифр или символов _.";
  return;
 }

 if(registering&&pass!==$("confirmPassword").value){
  $("authError").textContent="Пароли не совпадают.";
  return;
 }

 $("authSubmit").disabled=true;
 $("loginTab").disabled=true;
 $("registerTab").disabled=true;
 $("authError").textContent="Подожди немного...";

 try{
  let user=read("account_"+id,null);

  if(registering){
   if(user)throw Error("Такой аккаунт уже существует.");

   const salt=Array.from(
    crypto.getRandomValues(new Uint8Array(16))
   );

   user={name,salt,hash:await passwordKey(pass,salt)};

   if(!save("account_"+id,user)){
    throw Error("Браузер запрещает сохранение данных.");
   }
  }else{
   if(!user||await passwordKey(pass,user.salt)!==user.hash){
    throw Error("Неверный никнейм или пароль.");
   }
  }

  account=id;
  nickname=user.name;
  stats=read(userKey("stats"),{w:0,l:0,d:0});
  theme=read(userKey("theme"),"green");
  sounds=read(userKey("sounds"),true);

  $("password").value="";
  $("confirmPassword").value="";
  $("authError").textContent="";
  $("auth").hidden=true;
  $("app").hidden=false;

  $("learnLabel").textContent=read(userKey("learned"),false)?
   "✓ Обучение пройдено":"Начать обучение ↗";

  applySettings();
  updateStats();
 }catch(e){
  $("authError").textContent=e.message||"Ошибка входа.";
 }finally{
  $("authSubmit").disabled=false;
  $("loginTab").disabled=false;
  $("registerTab").disabled=false;
 }
};

function applySettings(){
 const colors=themes[theme]||themes.green;
 document.documentElement.style.setProperty("--light",colors[0]);
 document.documentElement.style.setProperty("--dark",colors[1]);
 $("nickname").value=nickname;
 $("profile").textContent="♟ "+nickname;
}

function updateStats(){
 $("wins").textContent=stats.w;
 $("draws").textContent=stats.d;
 $("losses").textContent=stats.l;
 $("total").textContent=stats.w+stats.l+stats.d;
 if(account)save(userKey("stats"),stats);
}

function openSettings(){
 $("theme").value=theme;
 $("sounds").checked=sounds;
 $("settingsDialog").showModal();
}

$("settings").onclick=openSettings;
$("profile").onclick=openSettings;

$("saveSettings").onclick=()=>{
 theme=$("theme").value;
 sounds=$("sounds").checked;
 save(userKey("theme"),theme);
 save(userKey("sounds"),sounds);
 applySettings();
 $("settingsDialog").close();
 toast("Настройки сохранены");
};

$("clearStats").onclick=()=>{
 if(confirm("Сбросить статистику?")){
  stats={w:0,l:0,d:0};
  updateStats();
 }
};

$("fullscreen").onclick=async()=>{
 try{
  if(document.fullscreenElement){
   await document.exitFullscreen();
  }else{
   await document.documentElement.requestFullscreen();
  }
 }catch{toast("Полноэкранный режим недоступен.")}
};

/* ==========================================
   ДВИЖОК ОХОТЫ НА КОРОЛЯ
   ========================================== */

class ChessGame{
 constructor(){
  this.cells=[...
   ("rnbqkbnr"+"pppppppp"+
   ".".repeat(32)+"PPPPPPPP"+"RNBQKBNR")
  ].map(c=>c==="."?null:{
   color:c===c.toUpperCase()?"w":"b",
   type:c.toLowerCase()
  });

  this.side="w";
  this.rights="KQkq";
  this.ep=-1;
  this.half=0;
  this.log=[];
  this.positions=new Map([[this.key(),1]]);
 }

 static square(i){
  return "abcdefgh"[i%8]+(8-Math.floor(i/8));
 }

 static index(s){
  if(typeof s!=="string"||!/^[a-h][1-8]$/.test(s))return -1;
  return (8-Number(s[1]))*8+s.charCodeAt(0)-97;
 }

 key(){
  return this.cells.map(p=>!p?".":
   p.color==="w"?p.type.toUpperCase():p.type
  ).join("")+" "+this.side+" "+this.rights+" "+this.ep;
 }

 get(s){
  return this.cells[ChessGame.index(s)]||null;
 }

 king(c){
  return this.cells.findIndex(p=>p&&p.color===c&&p.type==="k");
 }

 clone(){
  const n=Object.create(ChessGame.prototype);
  n.cells=this.cells.slice();
  n.side=this.side;
  n.rights=this.rights;
  n.ep=this.ep;
  n.half=this.half;
  n.log=this.log.slice();
  n.positions=new Map(this.positions);
  return n;
 }

 attacked(i,color){
  if(i<0)return false;

  const x=i%8,y=Math.floor(i/8);

  for(let j=0;j<64;j++){
   const p=this.cells[j];

   if(!p||p.color!==color||j===i)continue;

   const sx=j%8,sy=Math.floor(j/8);
   const dx=x-sx,dy=y-sy;
   const ax=Math.abs(dx),ay=Math.abs(dy);

   if(p.type==="p"){
    if(ax===1&&dy===(color==="w"?-1:1))return true;
    continue;
   }

   if(p.type==="n"){
    if(ax*ay===2)return true;
    continue;
   }

   if(p.type==="k"){
    if(Math.max(ax,ay)===1)return true;
    continue;
   }

   const diagonal=ax===ay;
   const straight=!dx||!dy;

   if(p.type==="b"&&!diagonal)continue;
   if(p.type==="r"&&!straight)continue;
   if(p.type==="q"&&!straight&&!diagonal)continue;

   let cx=sx+Math.sign(dx);
   let cy=sy+Math.sign(dy);
   let blocked=false;

   while(cx!==x||cy!==y){
    if(this.cells[cy*8+cx]){
     blocked=true;
     break;
    }
    cx+=Math.sign(dx);
    cy+=Math.sign(dy);
   }

   if(!blocked)return true;
  }

  return false;
 }

 check(c=this.side){
  return this.attacked(this.king(c),c==="w"?"b":"w");
 }

 moves(from=-1){
  const result=[];
  const color=this.side;
  const inside=(x,y)=>x>=0&&x<8&&y>=0&&y<8;

  if(this.king("w")<0||this.king("b")<0)return result;

  const add=(a,b,extra={})=>{
   const p=this.cells[a];
   const t=this.cells[b];

   if(t&&t.color===color)return;

   const m={
    a,b,
    piece:p.type,
    captured:t?.type,
    ...extra
   };

   if(p.type==="p"&&(b<8||b>=56)){
    for(const promotion of ["q","r","b","n"]){
     result.push({...m,promotion});
    }
   }else{
    result.push(m);
   }
  };

  for(let i=0;i<64;i++){
   const p=this.cells[i];

   if(!p||p.color!==color||
      (from>=0&&i!==from))continue;

   const x=i%8,y=Math.floor(i/8);

   if(p.type==="p"){
    const d=color==="w"?-1:1;
    const ny=y+d;
    const start=color==="w"?6:1;

    if(inside(x,ny)){
     const one=ny*8+x;

     if(!this.cells[one]){
      add(i,one);

      const two=(y+2*d)*8+x;

      if(y===start&&!this.cells[two]){
       add(i,two,{double:true});
      }
     }

     for(const dx of [-1,1]){
      const nx=x+dx;
      if(!inside(nx,ny))continue;

      const to=ny*8+nx;
      const target=this.cells[to];

      if(target&&target.color!==color){
       add(i,to);
      }else if(!target&&to===this.ep){
       const victim=this.cells[y*8+nx];
       if(victim?.type==="p"&&victim.color!==color){
        add(i,to,{ep:true,captured:"p"});
       }
      }
     }
    }
    continue;
   }

   if(p.type==="n"){
    for(const [dx,dy] of [
     [1,2],[2,1],[-1,2],[-2,1],
     [1,-2],[2,-1],[-1,-2],[-2,-1]
    ]){
     if(inside(x+dx,y+dy)){
      add(i,(y+dy)*8+x+dx);
     }
    }
    continue;
   }

   if(p.type==="k"){
    for(let dx=-1;dx<=1;dx++){
     for(let dy=-1;dy<=1;dy++){
      if((dx||dy)&&inside(x+dx,y+dy)){
       add(i,(y+dy)*8+x+dx);
      }
     }
    }

    const home=color==="w"?60:4;

    if(i===home){
     const short=this.cells[i+3];
     const long=this.cells[i-4];

     if(this.rights.includes(color==="w"?"K":"k")&&
        short?.type==="r"&&short.color===color&&
        !this.cells[i+1]&&!this.cells[i+2]){
      add(i,i+2,{castle:1});
     }

     if(this.rights.includes(color==="w"?"Q":"q")&&
        long?.type==="r"&&long.color===color&&
        !this.cells[i-1]&&!this.cells[i-2]&&!this.cells[i-3]){
      add(i,i-2,{castle:-1});
     }
    }
    continue;
   }

   const directions=[];

   if(p.type==="r"||p.type==="q"){
    directions.push([1,0],[-1,0],[0,1],[0,-1]);
   }

   if(p.type==="b"||p.type==="q"){
    directions.push([1,1],[1,-1],[-1,1],[-1,-1]);
   }

   for(const [dx,dy] of directions){
    let nx=x+dx,ny=y+dy;

    while(inside(nx,ny)){
     const to=ny*8+nx;
     const target=this.cells[to];

     if(!target)add(i,to);
     else{
      if(target.color!==color)add(i,to);
      break;
     }
     nx+=dx;
     ny+=dy;
    }
   }
  }

  return result;
 }

 find(data){
  if(!data||!Number.isInteger(data.a)||
     !Number.isInteger(data.b)||
     data.a<0||data.a>63||data.b<0||data.b>63){
   return null;
  }

  return this.moves(data.a).find(m=>
   m.b===data.b&&
   (!m.promotion||m.promotion===(data.promotion||"q"))
  )||null;
 }

 play(data){
  const m=this.find(data);
  if(!m)return null;
  this.apply(m);
  return m;
 }

 apply(m){
  const p=this.cells[m.a];

  this.ep=-1;

  if(m.ep){
   this.cells[m.b+(p.color==="w"?8:-8)]=null;
  }

  if(m.castle===1){
   this.cells[m.a+1]=this.cells[m.a+3];
   this.cells[m.a+3]=null;
  }

  if(m.castle===-1){
   this.cells[m.a-1]=this.cells[m.a-4];
   this.cells[m.a-4]=null;
  }

  if(p.type==="k"){
   this.rights=p.color==="w"?
    this.rights.replace(/[KQ]/g,""):
    this.rights.replace(/[kq]/g,"");
  }

  const rookRights={0:"q",7:"k",56:"Q",63:"K"};

  for(const i of [m.a,m.b]){
   if(rookRights[i]){
    this.rights=this.rights.replace(rookRights[i],"");
   }
  }

  if(m.double)this.ep=(m.a+m.b)/2;

  this.cells[m.a]=null;

  this.cells[m.b]={
   type:m.promotion||p.type,
   color:p.color
  };

  this.half=p.type==="p"||m.captured?0:this.half+1;

  this.side=p.color==="w"?"b":"w";

  this.log.push({
   a:m.a,b:m.b,promotion:m.promotion||""
  });

  const key=this.key();
  this.positions.set(key,(this.positions.get(key)||0)+1);
 }

 outcome(){
  if(this.king("w")<0)return {winner:"b",reason:"Взят белый король"};
  if(this.king("b")<0)return {winner:"w",reason:"Взят чёрный король"};
  if(this.half>=100)return {winner:null,reason:"Правило 50 ходов"};
  if((this.positions.get(this.key())||0)>=3){
   return {winner:null,reason:"Повторение позиции"};
  }
  if(!this.moves().length)return {winner:null,reason:"Нет доступных ходов"};
  return null;
 }
}

/* ==========================================
   ИСКУССТВЕННЫЙ ИНТЕЛЛЕКТ
   ========================================== */

function calculateBot(position,level,depthLimit,budget){
 const value={p:100,n:325,b:335,r:510,q:950,k:100000};
 const WIN=1000000;
 const deadline=performance.now()+budget;
 const timeout={};
 let nodes=0;

 function center(x,y){
  return 7-Math.abs(3.5-x)-Math.abs(3.5-y);
 }

 function evaluate(pos){
  let total=0;
  let material=0;
  const pawns={w:Array(8).fill(0),b:Array(8).fill(0)};
  const bishops={w:0,b:0};

  for(let i=0;i<64;i++){
   const p=pos.cells[i];
   if(!p)continue;

   if(p.type!=="k")material+=value[p.type];
   if(p.type==="p")pawns[p.color][i%8]++;
   if(p.type==="b")bishops[p.color]++;
  }

  for(let i=0;i<64;i++){
   const p=pos.cells[i];
   if(!p)continue;

   const x=i%8,y=Math.floor(i/8);
   const c=center(x,y);
   const progress=p.color==="w"?6-y:y-1;
   let v=value[p.type];

   if(p.type==="p"){
    v+=progress*11+c*3;

    if(progress>=4)v+=progress*12;
    if(x===3||x===4)v+=12;
    if(pawns[p.color][x]>1)v-=17;

    if(!pawns[p.color][x-1]&&!pawns[p.color][x+1]){
     v-=12;
    }

    if(level>=2){
     let passed=true;
     const d=p.color==="w"?-1:1;

     for(let row=y+d;row>=0&&row<8;row+=d){
      for(let dx=-1;dx<=1;dx++){
       if(x+dx<0||x+dx>7)continue;

       const q=pos.cells[row*8+x+dx];

       if(q?.type==="p"&&q.color!==p.color){
        passed=false;
       }
      }
     }

     if(passed)v+=20+progress*12;
    }
   }

   if(p.type==="n"){
    v+=c*12;
    if(x===0||x===7)v-=23;
   }

   if(p.type==="b")v+=c*7;

   if(p.type==="r"){
    v+=c*2;
    if(!pawns[p.color][x])v+=20;
    if(!pawns.w[x]&&!pawns.b[x])v+=20;
   }

   if(p.type==="q")v+=c*3;

   if(p.type==="k"){
    if(material<2700)v+=c*8;
    else{
     v-=c*7;
     if(x===6||x===2)v+=33;
    }
   }

   total+=p.color==="w"?v:-v;
  }

  if(bishops.w>=2)total+=36;
  if(bishops.b>=2)total-=36;

  if(pos.check("w"))total-=100;
  if(pos.check("b"))total+=100;

  return pos.side==="w"?total:-total;
 }

 function order(list,best){
  function rating(m){
   let score=0;

   if(best&&m.a===best.a&&m.b===best.b){
    score+=2000000;
   }

   if(m.captured){
    score+=100000+value[m.captured]*12-value[m.piece];
   }

   if(m.promotion)score+=80000+value[m.promotion];
   if(m.castle)score+=4000;
   score+=center(m.b%8,Math.floor(m.b/8))*8;

   return score;
  }

  return list.sort((a,b)=>rating(b)-rating(a));
 }

 function search(pos,depth,alpha,beta,ply,extra){
  nodes++;

  if((nodes&15)===0&&performance.now()>=deadline){
   throw timeout;
  }

  if(pos.king(pos.side)<0)return -WIN+ply;
  if(pos.half>=100||(pos.positions.get(pos.key())||0)>=3)return 0;

  let moves=pos.moves();

  if(!moves.length)return 0;

  if(moves.some(m=>m.captured==="k")){
   return WIN-ply;
  }

  if(depth<=0){
   const staticScore=evaluate(pos);
   const danger=pos.check();

   if(extra<=0)return staticScore;

   if(!danger){
    if(staticScore>=beta)return beta;
    alpha=Math.max(alpha,staticScore);
    moves=moves.filter(m=>m.captured||m.promotion);
   }

   if(!moves.length)return staticScore;

   for(const m of order(moves)){
    const next=pos.clone();
    next.apply(m);

    const score=-search(next,0,-beta,-alpha,ply+1,extra-1);

    if(score>=beta)return beta;
    alpha=Math.max(alpha,score);
   }

   return alpha;
  }

  let highest=-Infinity;

  for(const m of order(moves)){
   const next=pos.clone();
   next.apply(m);

   const score=-search(
    next,depth-1,-beta,-alpha,ply+1,extra
   );

   highest=Math.max(highest,score);
   alpha=Math.max(alpha,score);

   if(alpha>=beta)break;
  }

  return highest;
 }

 const moves=position.moves();

 if(!moves.length)return null;

 const capture=moves.find(m=>m.captured==="k");

 if(capture)return capture;

 let best=moves[0];
 let high=-Infinity;

 for(const m of moves){
  const next=position.clone();
  next.apply(m);

  let score=-evaluate(next);

  if(next.check(position.side))score-=500000;

  if(score>high){
   high=score;
   best=m;
  }
 }

 for(let depth=1;depth<=depthLimit;depth++){
  let candidate=best;
  let highest=-Infinity;
  let alpha=-Infinity;

  try{
   for(const m of order([...moves],best)){
    if(performance.now()>=deadline)throw timeout;

    const next=position.clone();
    next.apply(m);

    const score=-search(
     next,depth-1,-Infinity,-alpha,1,level
    );

    if(score>highest){
     highest=score;
     candidate=m;
    }

    alpha=Math.max(alpha,score);
   }

   best=candidate;

   if(highest>=WIN-100)break;
  }catch(e){
   if(e!==timeout)throw e;
   break;
  }
 }

 return best;
}

let workerURL=null;

try{
 const source=ChessGame.toString()+"\n"+
  calculateBot.toString()+`
 self.onmessage=function(event){
  const data=event.data;
  const pos=Object.assign(
   Object.create(ChessGame.prototype),
   data.position
  );

  try{
   const move=calculateBot(
    pos,data.level,data.depth,data.budget
   );

   self.postMessage({move});
  }catch(e){
   self.postMessage({error:String(e)});
  }
 };`;

 workerURL=URL.createObjectURL(
  new Blob([source],{type:"text/javascript"})
 );
}catch{}

/* ==========================================
   СОСТОЯНИЕ ПАРТИИ
   ========================================== */

let mode="bot";
let game=null;
let active=false;
let result=null;
let selected=-1;
let promotion=null;
let difficulty=1;
let minutes=10;
let chosenColor="w";
let myColor="w";
let flipped=false;
let names={w:"Белые",b:"Чёрные"};
let clocks={w:0,b:0};
let clockStart=0;
let gameId="";
let botTimer=null;
let botTimeout=null;
let worker=null;
let botSession=0;
let checkTimer=null;
let pendingMove=false;
let drawPending=false;
let rematchPending=false;

let peer=null;
let connection=null;
let host=false;
let room="";
let publicRoom=false;
let started=false;
let networkSession=0;
let connectionTimer=null;
const spectators=new Set();

function randomCode(){
 const alphabet="ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
 return Array.from(
  crypto.getRandomValues(new Uint8Array(8)),
  n=>alphabet[n%alphabet.length]
 ).join("");
}

function options(id,items,value,callback){
 const box=$(id);
 box.replaceChildren();

 for(const [key,title] of items){
  const b=el("button","option"+(key===value?" selected":""),title);
  b.onclick=()=>{
   callback(key);
   options(id,items,key,callback);
  };
  box.append(b);
 }
}

function renderBots(){
 $("botGrid").replaceChildren();

 bots.forEach((b,i)=>{
  const button=el("button","bot"+(difficulty===i+1?" selected":""));

  button.style.setProperty("--accent",b.color);
  button.style.setProperty("--glow",b.glow);

  button.append(
   el("span","robot","🤖"),
   el("strong","",b.name),
   el("span","stars",b.stars),
   el("small","",b.text)
  );

  button.onclick=()=>{
   difficulty=i+1;
   renderBots();
   sound(480+i*100);
  };

  $("botGrid").append(button);
 });

 $("botInfo").textContent="💡 "+bots[difficulty-1].info;
}

function setupGame(type){
 mode=type;

 $("setupTitle").textContent=type==="bot"?
  "🤖 Игра с компьютером":"♟ Игра на двоих";

 $("botOptions").hidden=type!=="bot";
 $("colorOptions").hidden=type==="local";

 renderBots();

 options("timeGrid",[
  [1,"1 мин"],[3,"3 мин"],[5,"5 мин"],
  [10,"10 мин"],[15,"15 мин"],[30,"30 мин"],[0,"∞"]
 ],minutes,v=>minutes=v);

 options("colorGrid",[
  ["w","♔ Белые"],["b","♚ Чёрные"],["random","🎲 Случайно"]
 ],chosenColor,v=>chosenColor=v);

 $("setup").showModal();
}

$("botCard").onclick=()=>setupGame("bot");
$("heroPlay").onclick=()=>setupGame("bot");
$("localCard").onclick=()=>setupGame("local");

$("startGame").onclick=()=>{
 $("setup").close();

 myColor=chosenColor==="random"?
  (Math.random()<.5?"w":"b"):chosenColor;

 if(mode==="local"){
  myColor="w";
  names={w:"Игрок 1",b:"Игрок 2"};
 }else{
  names={
   [myColor]:nickname,
   [other(myColor)]:bots[difficulty-1].name
  };
 }

 newGame();
};

function stopBot(){
 botSession++;
 clearTimeout(botTimer);
 clearTimeout(botTimeout);
 if(worker)worker.terminate();
 worker=null;
}

function scheduleBot(){
 stopBot();

 if(!active||mode!=="bot"||game.side===myColor)return;

 const session=botSession;
 const id=gameId;
 const config=bots[difficulty-1];

 const valid=()=>active&&game&&mode==="bot"&&
  gameId===id&&game.side!==myColor&&session===botSession;

 function take(move){
  if(!valid())return;
  stopBot();

  let chosen=game.find(move);

  if(!chosen){
   chosen=calculateBot(game.clone(),1,2,70);
  }

  if(chosen)makeMove(chosen);
 }

 botTimer=setTimeout(()=>{
  if(!valid())return;

  let budget=config.budget;

  if(minutes){
   budget=Math.max(30,Math.min(
    budget,Math.floor(currentClocks()[game.side]/15)
   ));
  }

  try{
   if(!workerURL)throw Error();

   worker=new Worker(workerURL);

   worker.onmessage=e=>take(e.data.move);

   worker.onerror=e=>{
    e.preventDefault();
    take(null);
   };

   botTimeout=setTimeout(()=>take(null),budget+1500);

   worker.postMessage({
    position:game,
    level:difficulty,
    depth:config.depth,
    budget
   });
  }catch{
   take(null);
  }
 },minutes&&currentClocks()[game.side]<3000?40:320);
}

function hideCheck(){
 clearTimeout(checkTimer);
 $("checkBanner").hidden=true;
 $("checkBanner").classList.remove("show");
}

function showCheck(){
 hideCheck();

 const banner=$("checkBanner");
 banner.hidden=false;
 void banner.offsetWidth;
 banner.classList.add("show");
 sound(240,.3);
 checkTimer=setTimeout(hideCheck,1500);
}

function newGame(){
 stopBot();
 hideCheck();

 game=new ChessGame();
 gameId=randomCode();
 result=null;
 active=true;
 selected=-1;
 promotion=null;
 pendingMove=false;
 drawPending=false;
 rematchPending=false;
 flipped=myColor==="b";
 clocks={w:minutes*60000,b:minutes*60000};
 clockStart=Date.now();

 if($("promotionDialog").open)$("promotionDialog").close();

 $("home").hidden=true;
 $("gameScreen").hidden=false;

 render();
 sound(660);

 if(mode==="bot")scheduleBot();

 if(mode==="online"&&host){
  sendState();
  publishGame();
 }
}

function currentClocks(){
 const t={...clocks};

 if(active&&minutes&&game){
  t[game.side]=Math.max(
   0,t[game.side]-(Date.now()-clockStart)
  );
 }

 return t;
}

function clockText(ms){
 if(!minutes)return "∞";

 const s=Math.max(0,Math.ceil(ms/1000));

 return String(Math.floor(s/60)).padStart(2,"0")+
  ":"+String(s%60).padStart(2,"0");
}

function updateClocks(){
 if(!game)return;

 const t=currentClocks();
 const top=flipped?"w":"b";

 for(const [id,c] of [
  ["topClock",top],["bottomClock",other(top)]
 ]){
  $(id).textContent=clockText(t[c]);
  $(id).classList.toggle("active",active&&game.side===c);
  $(id).classList.toggle("low",!!minutes&&t[c]<30000);
 }

 if(active&&minutes&&t[game.side]<=0&&
    (mode==="local"||mode==="bot"||host)){
  finish(other(game.side),"Время вышло");
 }
}

setInterval(updateClocks,150);

function record(winner){
 if(mode==="local"||mode==="watch")return;

 if(!winner)stats.d++;
 else if(winner===myColor)stats.w++;
 else stats.l++;

 updateStats();
}

function finish(winner,reason){
 if(!active)return;

 clocks=currentClocks();
 active=false;
 result={winner,reason};
 selected=-1;
 promotion=null;
 pendingMove=false;

 stopBot();
 hideCheck();

 if($("promotionDialog").open)$("promotionDialog").close();

 record(winner);
 render();

 sound(winner===myColor?780:270,.35);

 if(mode==="online"&&host){
  sendState();
  unpublishGame();
 }
}

function makeMove(data){
 if(!game||!active||mode==="watch")return false;

 const time=currentClocks();

 if(minutes&&time[game.side]<=0){
  finish(other(game.side),"Время вышло");
  return false;
 }

 const threatened=game.check(other(game.side));
 const move=game.play(data);

 if(!move)return false;

 clocks=time;
 clockStart=Date.now();
 selected=-1;
 pendingMove=false;

 sound(move.captured?270:490);

 const end=game.outcome();

 if(end){
  finish(end.winner,end.reason);
  return true;
 }

 render();

 if(game.check()&&!threatened)showCheck();
 else if(!game.check("w")&&!game.check("b"))hideCheck();

 if(mode==="bot")scheduleBot();

 if(mode==="online"&&host){
  sendState();
  publishGame();
 }

 return true;
}

function submitMove(data){
 if(!active||!game||mode==="watch"||pendingMove)return;
 if(mode!=="local"&&game.side!==myColor)return;

 const move=game.find(data);
 if(!move)return;

 if(mode==="online"&&!host){
  if(!connection?.open)return;

  pendingMove=true;

  send({
   type:"move",
   id:gameId,
   move:{a:move.a,b:move.b,promotion:move.promotion||""},
   ply:game.log.length
  });

  selected=-1;
  renderBoard();
 }else{
  makeMove(move);
 }
}

function clickSquare(i){
 if(!active||!game||mode==="watch"||pendingMove||promotion)return;
 if(mode!=="local"&&game.side!==myColor)return;

 if(selected===i){
  selected=-1;
  renderBoard();
  return;
 }

 if(selected>=0){
  const move=game.moves(selected).find(m=>m.b===i);

  if(move){
   selected=-1;

   if(move.promotion){
    promotion={a:move.a,b:move.b};
    $("promotionDialog").showModal();
   }else{
    submitMove(move);
   }

   return;
  }
 }

 selected=game.cells[i]?.color===game.side?i:-1;
 renderBoard();
}

document.querySelectorAll("[data-piece]").forEach(b=>{
 b.onclick=()=>{
  const data=promotion;
  promotion=null;
  $("promotionDialog").close();

  if(data)submitMove({...data,promotion:b.dataset.piece});
 };
});

$("promotionDialog").oncancel=()=>{
 promotion=null;
 selected=-1;
 renderBoard();
};

function addPiece(cell,p){
 cell.append(el(
  "span",
  "piece "+(p.color==="w"?"whitePiece":"blackPiece"),
  symbols[p.type]
 ));
}

function renderBoard(){
 if(!game)return;

 const board=$("board");
 board.replaceChildren();

 const available=selected>=0?game.moves(selected):[];
 const last=game.log.at(-1);
 const danger={w:game.check("w"),b:game.check("b")};

 for(let j=0;j<64;j++){
  const i=flipped?63-j:j;
  const x=j%8,y=Math.floor(j/8);
  const cell=el("button","square "+((x+y)%2?"dark":"light"));
  const p=game.cells[i];
  const square=ChessGame.square(i);

  cell.setAttribute("aria-label",square);

  if(last&&(last.a===i||last.b===i))cell.classList.add("last");
  if(selected===i)cell.classList.add("selected");

  if(p?.type==="k"&&danger[p.color]){
   cell.classList.add("check");
  }

  const target=available.find(m=>m.b===i);

  if(target)cell.classList.add(target.captured?"capture":"target");

  if(p)addPiece(cell,p);

  if(y===7)cell.append(el("span","coord file",square[0]));
  if(x===0)cell.append(el("span","coord rank",square[1]));

  cell.onclick=()=>clickSquare(i);
  board.append(cell);
 }
}

function moveText(m){
 if(!m)return "";

 return ChessGame.square(m.a)+"–"+
  ChessGame.square(m.b)+
  (m.promotion?"="+symbols[m.promotion]:"");
}

function render(){
 if(!game)return;

 const top=flipped?"w":"b";

 for(const [position,c] of [
  ["top",top],["bottom",other(top)]
 ]){
  $(position+"Name").textContent=names[c];
  $(position+"Color").textContent=c==="w"?"Белые":"Чёрные";
  $(position+"Avatar").textContent=c==="w"?"♔":"♚";
 }

 $("gameTitle").textContent={
  local:"♟ На двоих",
  online:"⚔ Онлайн-партия",
  watch:"🔴 Наблюдение",
  bot:"🤖 "+bots[difficulty-1].name
 }[mode];

 let text="";

 $("status").classList.remove("thinking");

 if(result){
  if(result.interrupted)text=result.reason;
  else{
   if(!result.winner)text="🤝 Ничья";
   else if(mode==="local"||mode==="watch"){
    text=result.winner==="w"?"🏆 Победили белые":"🏆 Победили чёрные";
   }else{
    text=result.winner===myColor?"🏆 Ты победил!":"Поражение";
   }

   text+=" · "+result.reason;
  }
 }else if(mode==="local"||mode==="watch"){
  text=game.side==="w"?"Ход белых":"Ход чёрных";
 }else if(mode==="bot"&&game.side!==myColor){
  text="Бот думает";
  $("status").classList.add("thinking");
 }else{
  text=game.side===myColor?"Твой ход":"Ход соперника";
 }

 $("status").textContent=text;

 $("roomInfo").textContent=mode==="online"?
  "Комната: "+room:mode==="watch"?"Только просмотр":"";

 $("resign").hidden=!active||mode==="watch";
 $("offerDraw").hidden=!active||mode==="bot"||mode==="watch";
 $("offerDraw").disabled=drawPending;
 $("rematch").hidden=active||mode==="watch"||!!result?.interrupted||
  (mode==="online"&&!connection?.open);
 $("rematch").disabled=rematchPending;

 const history=$("history");
 history.replaceChildren();

 for(let i=0;i<game.log.length;i+=2){
  const row=el("div","move");

  row.append(
   el("span","",String(i/2+1)+"."),
   el("span","",moveText(game.log[i])),
   el("span","",moveText(game.log[i+1]))
  );

  history.append(row);
 }

 history.scrollTop=history.scrollHeight;

 renderBoard();
 updateClocks();
}

$("flip").onclick=()=>{
 flipped=!flipped;
 render();
};

$("resign").onclick=()=>{
 if(!active||!confirm("Сдаться в этой партии?"))return;

 if(mode==="online"&&!host){
  send({type:"resign",id:gameId});
 }else{
  finish(other(mode==="local"?game.side:myColor),"Сдача");
 }
};

$("offerDraw").onclick=()=>{
 if(mode==="local"){
  if(confirm("Оба игрока согласны на ничью?")){
   finish(null,"По соглашению");
  }
 }else if(mode==="online"){
  drawPending=true;
  send({type:"drawOffer",id:gameId});
  render();
  toast("Предложение ничьей отправлено.");
 }
};

function restart(){
 if(mode==="bot"||mode==="online"){
  myColor=other(myColor);
  [names.w,names.b]=[names.b,names.w];
 }

 newGame();
}

$("rematch").onclick=()=>{
 if(mode==="online"){
  rematchPending=true;
  send({type:"rematchOffer",id:gameId});
  render();
  toast("Реванш предложен.");
 }else{
  restart();
 }
};

function goHome(){
 if(active&&mode!=="watch"&&!confirm("Завершить текущую партию?"))return;

 if(active&&mode==="online"){
  if(host)finish(other(myColor),"Выход из игры");
  else{
   send({type:"resign",id:gameId});
   record(other(myColor));
  }
 }

 if(active&&mode==="bot"){
  finish(other(myColor),"Выход из игры");
 }

 active=false;
 promotion=null;
 selected=-1;
 result=null;

 stopBot();
 hideCheck();
 closeNetwork();

 game=null;

 $("home").hidden=false;
 $("gameScreen").hidden=true;
}

$("homeButton").onclick=goHome;
$("exit").onclick=goHome;

$("logout").onclick=()=>{
 if(active){
  alert("Сначала заверши партию.");
  return;
 }

 goHome();
 stopDirectory();

 $("settingsDialog").close();
 $("app").hidden=true;
 $("auth").hidden=false;

 account="";
 authMode(false);
};

/* ==========================================
   ИНТЕРАКТИВНОЕ ОБУЧЕНИЕ
   ========================================== */

const lessons=[
 ["p","Пешка","Пешка ходит вперёд на одну клетку. С начальной позиции может пройти две. Бьёт по диагонали вперёд. На последней горизонтали превращается в другую фигуру."],
 ["r","Ладья","Ладья ходит по горизонтали и вертикали на любое количество свободных клеток. Перепрыгивать фигуры нельзя."],
 ["b","Слон","Слон ходит по диагонали и всегда остаётся на клетках одного цвета."],
 ["n","Конь","Конь ходит буквой «Г»: две клетки в одном направлении и одну в перпендикулярном. Может перепрыгивать другие фигуры."],
 ["q","Ферзь","Ферзь сочетает возможности ладьи и слона. Ходит по прямой и диагонали."],
 ["k","Король","Король ходит на одну клетку в любом направлении. В нашем режиме шах можно игнорировать. Чтобы победить, возьми короля противника. В классических шахматах правила шаха другие."]
];

let lessonIndex=0;
let lessonDone=false;

function lessonMove(type,dx,dy){
 const x=Math.abs(dx),y=Math.abs(dy);

 if(!x&&!y)return false;

 switch(type){
  case "p":return !dx&&(dy===-1||dy===-2);
  case "r":return !x||!y;
  case "b":return x===y;
  case "n":return x*y===2;
  case "q":return !x||!y||x===y;
  case "k":return Math.max(x,y)===1;
 }
}

function startLesson(){
 const [type,title,description]=lessons[lessonIndex];

 lessonDone=false;

 $("lessonTitle").textContent=title;
 $("lessonDescription").textContent=description;
 $("lessonPiece").textContent=symbols[type];
 $("lessonNumber").textContent="УРОК "+(lessonIndex+1)+" ИЗ 6";
 $("lessonProgress").style.width=(lessonIndex/6*100)+"%";
 $("lessonTip").textContent="💡 Выбери клетку с зелёной точкой.";
 $("nextLesson").disabled=true;

 $("nextLesson").textContent=lessonIndex===5?
  "🤖 Сыграть с лёгким ботом":"Следующий урок →";

 const board=$("lessonBoard");
 board.replaceChildren();

 const sx=3,sy=type==="p"?6:4;

 for(let y=0;y<8;y++){
  for(let x=0;x<8;x++){
   const cell=el("button","square "+((x+y)%2?"dark":"light"));
   const source=x===sx&&y===sy;
   const valid=lessonMove(type,x-sx,y-sy);

   if(source){
    addPiece(cell,{type,color:"w"});
    cell.classList.add("selected");
   }

   if(valid)cell.classList.add("target");

   cell.onclick=()=>{
    if(lessonDone||source)return;

    if(!valid){
     $("lessonTip").textContent="Попробуй ещё раз!";
     sound(170);
     return;
    }

    lessonDone=true;

    board.querySelectorAll(".square").forEach(c=>{
     c.classList.remove("target","selected");
     c.replaceChildren();
    });

    addPiece(cell,{type,color:"w"});
    cell.classList.add("selected");

    $("lessonTip").textContent=lessonIndex===5?
     "🏆 Все фигуры изучены! Пора сыграть!":"✅ Отлично! Правильный ход.";

    $("nextLesson").disabled=false;
    $("lessonProgress").style.width=((lessonIndex+1)/6*100)+"%";

    sound(820,.25);
   };

   board.append(cell);
  }
 }
}

$("learnCard").onclick=()=>{
 lessonIndex=0;
 startLesson();
 $("learnDialog").showModal();
};

$("repeatLesson").onclick=startLesson;

$("nextLesson").onclick=()=>{
 if(!lessonDone)return;

 if(lessonIndex<5){
  lessonIndex++;
  startLesson();
  return;
 }

 $("learnDialog").close();

 save(userKey("learned"),true);
 $("learnLabel").textContent="✓ Обучение пройдено";

 mode="bot";
 difficulty=1;
 minutes=0;
 myColor="w";
 chosenColor="w";
 names={w:nickname,b:bots[0].name};

 newGame();

 toast("Тренировочная партия! Ты играешь белыми.");
};

/* ==========================================
   ОНЛАЙН ИГРА
   ========================================== */

function safeSend(c,data){
 try{
  if(c?.open)c.send(data);
 }catch{}
}

function send(data){
 safeSend(connection,data);
}

function closeNetwork(){
 unpublishGame();

 networkSession++;
 clearTimeout(connectionTimer);

 const oldPeer=peer;
 const oldConnection=connection;

 peer=null;
 connection=null;

 started=false;
 pendingMove=false;
 host=false;
 publicRoom=false;
 room="";

 for(const viewer of spectators){
  try{viewer.close()}catch{}
 }

 spectators.clear();

 try{oldConnection?.close()}catch{}
 try{oldPeer?.destroy()}catch{}
}

function networkError(message){
 const watching=mode==="watch";

 closeNetwork();

 if(watching){
  $("watchError").textContent=message;
 }else{
  $("waiting").hidden=true;
  $("onlineOptions").hidden=false;
  $("networkError").textContent=message;
 }
}

function disconnect(){
 if(started&&game){
  if(active){
   clocks=currentClocks();
   active=false;
   result={interrupted:true,reason:"Соединение потеряно. Партия прервана."};
  }

  promotion=null;

  if($("promotionDialog").open)$("promotionDialog").close();

  hideCheck();
  closeNetwork();
  render();
 }else{
  networkError("Соединение разорвано. Попробуй ещё раз.");
 }
}

function snapshot(){
 return {
  type:"state",
  id:gameId,
  log:game.log,
  key:game.key(),
  names,
  minutes,
  clocks:currentClocks(),
  result,
  hostColor:myColor
 };
}

function sendState(){
 if(!host||!game)return;

 const state=snapshot();

 send(state);

 for(const viewer of spectators){
  safeSend(viewer,state);
 }
}

function receiveState(data){
 if(host||!Array.isArray(data.log)||data.log.length>5000||
    !data.names||!data.clocks||
    !["w","b"].includes(data.hostColor)||
    typeof data.id!=="string")return;

 const fresh=!started||gameId!==data.id;

 if(!fresh&&data.log.length<game.log.length)return;

 const next=new ChessGame();

 for(let i=0;i<data.log.length;i++){
  const m=data.log[i];

  if(!fresh&&i<game.log.length){
   const old=game.log[i];

   if(!m||old.a!==m.a||old.b!==m.b||
      old.promotion!==(m.promotion||""))return;
  }

  if(!next.play(m))return;
 }

 if(next.key()!==data.key)return;

 const wasActive=active;
 const oldLength=fresh?0:game.log.length;
 const previousDanger=fresh?false:game.check(next.side);

 if(fresh){
  gameId=data.id;
  myColor=mode==="watch"?"w":other(data.hostColor);
  flipped=myColor==="b";
  drawPending=false;
  rematchPending=false;
  hideCheck();
 }

 clearTimeout(connectionTimer);

 game=next;
 started=true;
 pendingMove=false;
 selected=-1;
 promotion=null;

 names={
  w:String(data.names.w||"Белые").slice(0,30),
  b:String(data.names.b||"Чёрные").slice(0,30)
 };

 minutes=Number(data.minutes)||0;
 clocks={
  w:Math.max(0,Number(data.clocks.w)||0),
  b:Math.max(0,Number(data.clocks.b)||0)
 };

 clockStart=Date.now();

 result=data.result||null;
 active=!result;

 if(result&&(fresh||wasActive)&&mode!=="watch"){
  record(result.winner);
 }

 for(const id of ["onlineDialog","liveDialog","promotionDialog"]){
  if($(id).open)$(id).close();
 }

 $("home").hidden=true;
 $("gameScreen").hidden=false;

 render();

 if(!fresh&&game.log.length>oldLength){
  sound(490);

  if(active&&game.check()&&!previousDanger){
   showCheck();
  }
 }

 if(!active||(!game.check("w")&&!game.check("b"))){
  hideCheck();
 }
}

function handleNetwork(data){
 if(!data||typeof data!=="object")return;

 if(data.type==="rejected"){
  networkError("Комната занята или недоступна.");
  return;
 }

 if(data.type==="hello"&&host&&!started){
  myColor=Math.random()<.5?"w":"b";

  names={
   [myColor]:nickname,
   [other(myColor)]:String(data.name||"Друг").slice(0,20)
  };

  started=true;
  $("onlineDialog").close();
  newGame();
  return;
 }

 if(data.type==="state"&&!host){
  receiveState(data);
  return;
 }

 if(!started||!game||data.id!==gameId)return;

 if(data.type==="clock"&&!host&&active){
  clocks={
   w:Math.max(0,Number(data.w)||0),
   b:Math.max(0,Number(data.b)||0)
  };

  clockStart=Date.now();
  return;
 }

 if(mode==="watch")return;

 if(data.type==="move"&&host&&active){
  if(game.side===myColor||data.ply!==game.log.length||
     !game.find(data.move)){
   sendState();
   return;
  }

  makeMove(data.move);
  return;
 }

 if(data.type==="resign"&&host&&active){
  finish(myColor,"Соперник сдался");
 }

 if(data.type==="drawOffer"&&active){
  const yes=confirm("Соперник предлагает ничью. Согласиться?");
  send({type:"drawAnswer",id:gameId,yes});

  if(yes&&host)finish(null,"По соглашению");
 }

 if(data.type==="drawAnswer"&&active&&drawPending){
  drawPending=false;

  if(data.yes&&host)finish(null,"По соглашению");
  else if(!data.yes)toast("Соперник отклонил ничью.");

  render();
 }

 if(data.type==="rematchOffer"&&!active){
  const yes=confirm("Соперник предлагает реванш. Согласиться?");

  send({type:"rematchAnswer",id:gameId,yes});

  if(yes&&host)restart();
 }

 if(data.type==="rematchAnswer"&&!active&&rematchPending){
  rematchPending=false;

  if(data.yes&&host)restart();
  else if(!data.yes)toast("Соперник отказался от реванша.");

  render();
 }
}

function bindConnection(c,session){
 connection=c;

 c.on("open",()=>{
  if(session!==networkSession)return;

  if(!host&&mode!=="watch"){
   send({type:"hello",name:nickname});
  }
 });

 c.on("data",data=>{
  if(session!==networkSession)return;

  try{
   handleNetwork(data);
  }catch{
   toast("Ошибка получения данных.");
  }
 });

 c.on("close",()=>{
  if(session===networkSession)disconnect();
 });

 c.on("error",()=>{
  if(session===networkSession)disconnect();
 });
}

function bindViewer(c,session){
 c.on("open",()=>{
  if(session!==networkSession)return;

  if(!publicRoom||!active||!started||spectators.size>=12){
   safeSend(c,{type:"rejected"});
   setTimeout(()=>c.close(),300);
   return;
  }

  spectators.add(c);
  safeSend(c,snapshot());
  publishGame();
 });

 c.on("close",()=>{
  spectators.delete(c);
  publishGame();
 });

 c.on("error",()=>spectators.delete(c));
}

function monitorPeer(p,session){
 p.on("error",e=>{
  if(session!==networkSession)return;

  if(started){
   if(!connection?.open)disconnect();
   return;
  }

  networkError(
   e.type==="peer-unavailable"?
   "Комната не найдена. Проверь код.":
   "Не удалось установить соединение."
  );
 });
}

function prepareOnline(isHost){
 closeNetwork();

 host=isHost;
 mode="online";
 game=null;

 $("networkError").textContent="";
 $("onlineOptions").hidden=true;
 $("waiting").hidden=false;
 $("copyCode").hidden=!isHost;
 $("roomCode").textContent="••••••••";

 $("waitingText").textContent=isHost?
  "Создаём комнату...":"Подключаемся к другу...";
}

$("onlineCard").onclick=()=>{
 if(typeof Peer==="undefined"){
  toast("Для онлайн-игры нужен интернет.");
  return;
 }

 mode="online";

 $("onlineOptions").hidden=false;
 $("waiting").hidden=true;
 $("networkError").textContent="";
 $("joinCode").value="";

 $("onlineDialog").showModal();
};

$("closeOnline").onclick=()=>{
 closeNetwork();
 $("onlineDialog").close();
};

$("onlineDialog").oncancel=()=>closeNetwork();

$("createRoom").onclick=()=>{
 prepareOnline(true);

 minutes=Number($("onlineTime").value);
 publicRoom=$("publicRoom").checked;
 room=randomCode();

 const session=networkSession;

 try{
  peer=new Peer("cm23-game-"+room,{debug:0});
 }catch{
  networkError("Не удалось создать комнату.");
  return;
 }

 monitorPeer(peer,session);

 peer.on("open",()=>{
  if(session!==networkSession)return;

  $("roomCode").textContent=room;
  $("waitingText").textContent="Комната создана! Ожидаем друга...";
 });

 peer.on("connection",c=>{
  if(session!==networkSession){
   c.close();
   return;
  }

  if(c.metadata?.role==="watch"){
   bindViewer(c,session);
   return;
  }

  if(connection){
   c.on("open",()=>{
    safeSend(c,{type:"rejected"});
    setTimeout(()=>c.close(),300);
   });
   return;
  }

  bindConnection(c,session);
 });
};

function connectRoom(code,watching){
 if(!/^[A-Z2-9]{8}$/.test(code)){
  $(watching?"watchError":"networkError").textContent=
   "Введи код из восьми символов.";
  return;
 }

 if(typeof Peer==="undefined"){
  toast("Сервис соединения недоступен.");
  return;
 }

 if(watching){
  closeNetwork();
  mode="watch";
  game=null;
  $("watchError").textContent="Подключаемся к партии...";
 }else{
  prepareOnline(false);
  $("roomCode").textContent=code;
 }

 room=code;

 const session=networkSession;

 try{
  peer=new Peer({debug:0});
 }catch{
  networkError("Ошибка запуска соединения.");
  return;
 }

 monitorPeer(peer,session);

 peer.on("open",()=>{
  if(session!==networkSession)return;

  const c=peer.connect("cm23-game-"+code,{
   reliable:true,
   metadata:{role:watching?"watch":"player"}
  });

  bindConnection(c,session);
 });

 connectionTimer=setTimeout(()=>{
  if(session===networkSession&&!started){
   networkError("Не удалось подключиться. Проверь код и сеть.");
  }
 },25000);
}

$("joinRoom").onclick=()=>{
 connectRoom($("joinCode").value.trim().toUpperCase(),false);
};

$("copyCode").onclick=async()=>{
 if(!room)return;

 try{
  await navigator.clipboard.writeText(room);
  $("waitingText").textContent="Код скопирован! Отправь его другу.";
 }catch{
  prompt("Скопируй код комнаты:",room);
 }
};

setInterval(()=>{
 if(mode==="online"&&host&&active&&connection?.open){
  const t=currentClocks();

  const packet={type:"clock",id:gameId,w:t.w,b:t.b};

  send(packet);

  for(const viewer of spectators){
   safeSend(viewer,packet);
  }
 }
},2000);

/* ==========================================
   ОТКРЫТЫЕ ИГРЫ
   ========================================== */

const DIRECTORY="chessmaster-ru-v23-lobby-7319";

let directoryPeer=null;
let directoryConnection=null;
let leader=null;
let connecting=false;
let retryTimer=null;
let directoryGeneration=0;

const clients=new Set();
const games=new Map();

function stopDirectory(){
 directoryGeneration++;
 clearTimeout(retryTimer);

 for(const c of clients){
  try{c.close()}catch{}
 }

 clients.clear();
 games.clear();

 try{directoryConnection?.close()}catch{}
 try{directoryPeer?.destroy()}catch{}
 try{leader?.destroy()}catch{}

 directoryPeer=null;
 directoryConnection=null;
 leader=null;
 connecting=false;
}

function broadcast(){
 const now=Date.now();

 for(const [c,g] of games){
  if(!c.open||now-g.updated>35000){
   games.delete(c);
  }
 }

 const list=[...games.values()].map(g=>g.data).slice(0,100);

 for(const c of clients){
  safeSend(c,{type:"list",games:list});
 }
}

function directoryClient(c){
 let last=0;

 c.on("open",()=>{
  if(clients.size>=100){
   c.close();
   return;
  }

  clients.add(c);
  broadcast();
 });

 c.on("data",d=>{
  if(!d||typeof d!=="object"||!clients.has(c))return;

  if(d.type==="remove"){
   games.delete(c);
   broadcast();
   return;
  }

  if(Date.now()-last<250)return;
  last=Date.now();

  if(d.type==="list"){
   broadcast();
   return;
  }

  if(d.type!=="publish"||!d.game)return;

  const g=d.game;

  if(typeof g.code!=="string"||
     !/^[A-Z2-9]{8}$/.test(g.code))return;

  games.set(c,{
   updated:Date.now(),
   data:{
    code:g.code,
    white:String(g.white||"Белые").slice(0,20),
    black:String(g.black||"Чёрные").slice(0,20),
    minutes:Number(g.minutes)||0,
    moves:Math.max(0,Number(g.moves)||0),
    viewers:Math.max(0,Number(g.viewers)||0)
   }
  });

  broadcast();
 });

 function remove(){
  clients.delete(c);
  games.delete(c);
  broadcast();
 }

 c.on("close",remove);
 c.on("error",remove);
}

function electLeader(){
 if(leader||typeof Peer==="undefined"||!account)return;

 try{
  const candidate=new Peer(DIRECTORY,{debug:0});
  leader=candidate;

  candidate.on("connection",directoryClient);

  candidate.on("open",()=>{
   setTimeout(ensureDirectory,400);
  });

  candidate.on("error",()=>{
   if(leader===candidate)leader=null;
   try{candidate.destroy()}catch{}
  });
 }catch{
  leader=null;
 }
}

function ensureDirectory(){
 if(!account||connecting||directoryConnection?.open)return;

 if(typeof Peer==="undefined"){
  $("directoryStatus").textContent="Сервис открытых игр недоступен.";
  return;
 }

 connecting=true;

 const generation=directoryGeneration;

 try{directoryPeer?.destroy()}catch{}

 let client;

 try{
  client=new Peer({debug:0});
  directoryPeer=client;
 }catch{
  connecting=false;
  return;
 }

 function failed(){
  if(generation!==directoryGeneration||client!==directoryPeer)return;

  connecting=false;
  directoryConnection=null;

  $("directoryStatus").textContent=
   "Поиск каталога... Можно наблюдать по коду.";

  clearTimeout(retryTimer);

  retryTimer=setTimeout(ensureDirectory,3000+Math.random()*1500);
 }

 client.on("open",()=>{
  if(generation!==directoryGeneration||client!==directoryPeer)return;

  const c=client.connect(DIRECTORY,{reliable:true});
  directoryConnection=c;

  c.on("open",()=>{
   if(generation!==directoryGeneration||client!==directoryPeer)return;

   connecting=false;

   $("directoryStatus").textContent="● Каталог подключён";

   if(host&&publicRoom&&active)publishGame();
   else safeSend(c,{type:"list"});
  });

  c.on("data",data=>{
   if(generation!==directoryGeneration||client!==directoryPeer)return;

   if(data?.type==="list"&&Array.isArray(data.games)){
    renderGames(data.games);
   }
  });

  c.on("close",failed);
  c.on("error",failed);

  setTimeout(()=>{
   if(client===directoryPeer&&!c.open)failed();
  },12000);
 });

 client.on("error",e=>{
  if(generation!==directoryGeneration||client!==directoryPeer)return;

  if(e.type==="peer-unavailable")electLeader();

  failed();
 });
}

function publishGame(){
 if(!host||!publicRoom||!active||mode!=="online"||!started)return;

 if(!directoryConnection?.open){
  ensureDirectory();
  return;
 }

 safeSend(directoryConnection,{
  type:"publish",
  game:{
   code:room,
   white:names.w,
   black:names.b,
   minutes,
   moves:game.log.length,
   viewers:spectators.size
  }
 });
}

function unpublishGame(){
 if(host&&directoryConnection?.open){
  safeSend(directoryConnection,{type:"remove"});
 }
}

function renderGames(list){
 const area=$("liveGames");
 area.replaceChildren();

 const valid=list.filter(g=>
  g&&typeof g.code==="string"&&
  /^[A-Z2-9]{8}$/.test(g.code)
 ).slice(0,100);

 if(!valid.length){
  area.append(el("p","info","Сейчас нет доступных открытых партий."));
  return;
 }

 for(const g of valid){
  const row=el("div","liveRow");
  const box=el("div");

  box.append(
   el("strong","",
    "♔ "+String(g.white).slice(0,20)+
    " VS ♚ "+String(g.black).slice(0,20)
   ),
   el("p","",
    "🔴 LIVE · "+(Number(g.minutes)||"∞")+
    " мин · Ход №"+(Math.floor((Number(g.moves)||0)/2)+1)+
    " · 👁 "+(Number(g.viewers)||0)
   )
  );

  const button=el("button","primary","👁 Смотреть");

  button.onclick=()=>connectRoom(g.code,true);

  row.append(box,button);
  area.append(row);
 }
}

$("liveCard").onclick=()=>{
 $("watchError").textContent="";
 $("watchCode").value="";
 $("liveDialog").showModal();

 if(directoryConnection?.open){
  safeSend(directoryConnection,{type:"list"});
 }else{
  $("liveGames").replaceChildren();
  $("directoryStatus").textContent="Подключаемся к каталогу...";
  ensureDirectory();
 }
};

$("refreshLive").onclick=()=>{
 if(directoryConnection?.open){
  safeSend(directoryConnection,{type:"list"});
 }else{
  ensureDirectory();
 }
};

$("watchByCode").onclick=()=>{
 connectRoom($("watchCode").value.trim().toUpperCase(),true);
};

$("liveDialog").onclose=()=>{
 if(mode==="watch"&&!started&&peer)closeNetwork();
};

setInterval(()=>{
 if(leader?.open)broadcast();
 if(host&&publicRoom&&active)publishGame();
},10000);

window.addEventListener("beforeunload",()=>{
 unpublishGame();
 stopBot();
 if(workerURL)URL.revokeObjectURL(workerURL);
});
</script>
</body>
</html>
