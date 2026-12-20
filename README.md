<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width,initial-scale=1">

<title>ChessMaster 2.1</title>

<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap"
rel="stylesheet">

<script src="https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js"></script>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>

<style>
:root{
 --bg:#0a100d;
 --panel:#151e18;
 --border:#29392d;
 --green:#95e76b;
 --muted:#95aa9b;
 --light:#e4edcf;
 --dark:#719653;
}

*{box-sizing:border-box}

[hidden]{display:none!important}

body{
 margin:0;
 min-height:100vh;
 color:#f5f8f5;
 font-family:Manrope,Arial,sans-serif;
 background:
 radial-gradient(ellipse at 85% 0%,#193923,transparent 42%),
 var(--bg);
}

button,input,select{font:inherit}

button{
 border:0;
 color:inherit;
 background:none;
 cursor:pointer;
 font-weight:700;
 transition:.22s;
}

button:hover{filter:brightness(1.13)}
button:active{transform:scale(.97)}
button:disabled{opacity:.4;cursor:not-allowed}

button:focus-visible{
 outline:3px solid var(--green);
 outline-offset:3px;
}

h1,h2,h3,p{margin:0}

h2{
 font-size:24px;
 letter-spacing:-.8px;
}

p{
 color:var(--muted);
 line-height:1.7;
 font-size:14px;
}

.green{color:var(--green)}
.full{width:100%}
.center{text-align:center}

.container{
 max-width:1350px;
 padding:0 35px 45px;
 margin:auto;
}

header{
 display:flex;
 justify-content:space-between;
 align-items:center;
 min-height:92px;
 border-bottom:1px solid #ffffff0c;
 margin-bottom:30px;
}

.logo{
 display:flex;
 align-items:center;
 font-size:27px;
 font-weight:800;
 letter-spacing:-1.4px;
}

.logo-icon{
 width:49px;
 height:49px;
 border-radius:15px;
 display:grid;
 place-items:center;
 background:linear-gradient(135deg,#bcfa8d,#66ba43);
 color:#152a0e;
 font-size:39px;
 font-family:Georgia,serif;
 margin-right:11px;
 box-shadow:0 5px 30px #83d65a25;
}

.actions{
 display:flex;
 align-items:center;
 gap:12px;
}

.icon{
 width:46px;
 height:46px;
 border-radius:14px;
 display:grid;
 place-items:center;
 background:var(--panel);
 border:1px solid var(--border);
 font-size:23px;
}

.icon:hover{
 background:#263a2a;
 transform:translateY(-3px);
}

.profile{
 display:flex;
 align-items:center;
 gap:12px;
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:15px;
 padding:7px 15px 7px 8px;
 text-align:left;
}

.profile small{
 display:block;
 color:var(--green);
 font-size:11px;
}

.avatar{
 display:grid;
 place-items:center;
 width:43px;
 height:43px;
 border-radius:13px;
 color:#cbffad;
 font-size:24px;
 background:linear-gradient(135deg,#416e42,#203b27);
 flex-shrink:0;
}

.screen{animation:appear .35s ease}

@keyframes appear{
 from{opacity:0;transform:translateY(14px)}
 to{opacity:1;transform:translateY(0)}
}

.hero{
 min-height:380px;
 border-radius:30px;
 position:relative;
 overflow:hidden;
 padding:55px;
 isolation:isolate;
 border:1px solid #36563b;
 background:
 radial-gradient(circle at 81% 50%,#447941,transparent 35%),
 linear-gradient(115deg,#15261a,#1b3923);
}

.hero:before{
 content:"";
 position:absolute;
 inset:0;
 background:
 conic-gradient(#ffffff09 25%,transparent 0 50%,
 #ffffff09 0 75%,transparent 0);
 background-size:105px 105px;
 transform:rotate(-18deg) scale(1.5);
 mask-image:linear-gradient(90deg,transparent 25%,black);
 z-index:-1;
}

.hero-copy{
 position:relative;
 z-index:2;
}

.badge{
 color:#adf28c;
 display:flex;
 align-items:center;
 gap:10px;
 font-weight:800;
 font-size:11px;
 letter-spacing:2.3px;
 margin-bottom:22px;
}

.dot{
 display:inline-block;
 width:8px;
 height:8px;
 border-radius:50%;
 background:var(--green);
 box-shadow:0 0 13px var(--green);
 animation:pulse 2s infinite;
}

@keyframes pulse{
 50%{opacity:.4}
}

.hero h1{
 font-size:clamp(47px,6vw,83px);
 font-weight:800;
 letter-spacing:-4px;
 line-height:1.04;
}

.hero p{
 color:#b2cbb8;
 font-size:16px;
 max-width:400px;
 margin:22px 0 30px;
}

.hero-art{
 position:absolute;
 right:5%;
 top:0;
 width:41%;
 height:100%;
 display:grid;
 place-items:center;
 pointer-events:none;
}

.hero-piece{
 font-family:Georgia,"DejaVu Sans",serif;
 font-size:clamp(270px,33vw,450px);
 line-height:1;
 background:linear-gradient(135deg,#efffe4,#a5de84,#3c7138);
 background-clip:text;
 -webkit-background-clip:text;
 color:transparent;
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
 border:1px solid #d5ffc223;
 border-radius:50%;
}

.ring.two{width:110%}

.primary,.secondary,.danger{
 display:inline-flex;
 align-items:center;
 justify-content:center;
 gap:10px;
 padding:15px 23px;
 border-radius:14px;
 font-weight:800;
 font-size:15px;
}

.primary{
 background:linear-gradient(135deg,#a9ef7d,#73ca4a);
 color:#14270e;
 box-shadow:0 6px 25px #83d65a15;
}

.primary:hover{
 transform:translateY(-3px);
 box-shadow:0 10px 30px #83d65a35;
}

.secondary{
 background:#223127;
 border:1px solid #34493a;
}

.danger{
 color:#ff9999;
 background:#3a2023;
 border:1px solid #5e3034;
}

.large{padding:18px 30px;font-size:16px}

.heading{
 display:flex;
 justify-content:space-between;
 align-items:center;
 margin:37px 0 20px;
}

.heading small{color:var(--muted)}

.cards{
 display:grid;
 grid-template-columns:repeat(3,minmax(0,1fr));
 gap:20px;
}

.cards.extra{
 grid-template-columns:repeat(2,minmax(0,1fr));
 margin-top:20px;
}

.card{
 position:relative;
 text-align:left;
 padding:28px;
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:23px;
 overflow:hidden;
}

.card:after{
 content:"";
 position:absolute;
 width:210px;
 height:210px;
 right:-70px;
 top:-75px;
 background:radial-gradient(circle,var(--accent),transparent 70%);
 opacity:.1;
 transition:.3s;
 pointer-events:none;
}

.card:hover{
 transform:translateY(-7px);
 background:#1a2820;
 border-color:var(--accent);
 box-shadow:0 15px 35px #0003;
}

.card:hover:after{opacity:.23}

.card-icon{
 width:59px;
 height:59px;
 border-radius:18px;
 display:grid;
 place-items:center;
 font-size:30px;
 color:var(--accent);
 background:color-mix(in srgb,var(--accent) 13%,transparent);
 margin-bottom:22px;
}

.card h3{font-size:21px;margin-bottom:7px}
.card p{font-weight:500}

.card-link{
 color:var(--accent);
 font-size:14px;
 margin-top:23px;
}

.live-badge{
 position:absolute;
 right:24px;
 top:25px;
 font-size:11px;
 color:#ff8888;
 background:#ff656519;
 border-radius:20px;
 padding:7px 13px;
 letter-spacing:1px;
 animation:pulse 2.5s infinite;
}

.stats{
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:16px;
}

.stat{
 padding:23px;
 background:var(--panel);
 border:1px solid var(--border);
 border-radius:19px;
}

.stat strong{
 display:block;
 font-size:35px;
 margin-top:10px;
}

footer{
 text-align:center;
 color:#647a69;
 font-size:12px;
 padding-top:35px;
}

dialog,.auth-card{
 width:min(530px,95vw);
 background:#141e17;
 border:1px solid #344b38;
 border-radius:25px;
 color:#f5faf5;
 padding:30px;
 box-shadow:0 30px 100px #0007;
}

dialog{
 max-height:92vh;
 overflow:auto;
}

dialog[open]{animation:appear .25s ease}

dialog::backdrop{
 background:#050a07ce;
 backdrop-filter:blur(9px);
}

.modal-title{
 display:flex;
 align-items:center;
 justify-content:space-between;
 margin-bottom:13px;
}

.close{
 font-size:22px;
 color:var(--muted);
 padding:6px;
}

label{
 display:block;
 margin:20px 0 9px;
 font-size:14px;
 font-weight:700;
}

input,select{
 display:block;
 width:100%;
 padding:15px;
 background:#0c1510;
 border:1px solid #304535;
 color:white;
 border-radius:13px;
 outline:none;
}

input:focus,select:focus{
 border-color:var(--green);
 box-shadow:0 0 0 4px #83d65a13;
}

.time-grid{
 display:grid;
 grid-template-columns:repeat(4,1fr);
 gap:9px;
 margin:12px 0 20px;
}

.option{
 background:#202e24;
 color:#bbccbf;
 padding:13px 7px;
 border-radius:12px;
 border:1px solid #304335;
 font-size:14px;
}

.option.selected{
 color:var(--green);
 border-color:var(--green);
 background:#83d65a1c;
}

.bot-grid{
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:10px;
}

.bot-option{
 display:flex;
 flex-direction:column;
 align-items:center;
 gap:5px;
 padding:15px 7px;
}

.bot-option span{font-size:32px}
.bot-option small{font-size:11px;color:var(--muted)}

.color-grid{
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:8px;
 margin-bottom:23px;
}

.checkbox{
 display:flex;
 gap:12px;
 align-items:center;
 margin:20px 0;
}

.checkbox input{
 width:20px;
 height:20px;
 accent-color:var(--green);
}

.room-code{
 font-size:32px;
 font-weight:800;
 text-align:center;
 letter-spacing:5px;
 margin:20px 0;
 padding:22px 8px;
 color:var(--green);
 background:#83d65a0c;
 border:1px dashed #5f9e52;
 border-radius:15px;
 user-select:all;
}

.divider{
 display:flex;
 align-items:center;
 gap:15px;
 font-size:12px;
 color:var(--muted);
 margin:23px 0;
}

.divider:before,.divider:after{
 content:"";
 height:1px;
 flex:1;
 background:var(--border);
}

.auth-screen{
 display:grid;
 min-height:100vh;
 place-items:center;
 padding:20px;
 background:
 radial-gradient(circle at 50% 30%,#23452d,transparent 48%),
 #080e0a;
}

.auth-card{
 width:min(440px,100%);
 animation:appear .5s;
}

.auth-logo{
 display:flex;
 justify-content:center;
 margin:5px 0 29px;
}

.auth-tabs{
 display:flex;
 background:#0b130e;
 padding:5px;
 border-radius:14px;
 margin:23px 0;
}

.auth-tabs button{
 flex:1;
 padding:13px 5px;
 color:var(--muted);
 border-radius:10px;
}

.auth-tabs .selected{
 color:var(--green);
 background:#263d2b;
}

.error{
 color:#ff8a8a;
 margin:15px 0;
 font-size:13px;
}

.auth-note{
 font-size:12px;
 margin-top:20px;
 text-align:center;
 color:#829b89;
}

.game-layout{
 display:grid;
 grid-template-columns:minmax(0,1fr) 320px;
 gap:28px;
 align-items:start;
}

.board-column{
 width:100%;
 max-width:min(780px,77vh);
 margin:auto;
}

.player{
 display:flex;
 align-items:center;
 gap:13px;
 padding:13px 0;
}

.player strong{font-size:16px;overflow-wrap:anywhere}
.player small{display:block;color:var(--muted);font-size:12px}

.clock{
 margin-left:auto;
 padding:9px 19px;
 font-size:27px;
 font-weight:800;
 font-variant-numeric:tabular-nums;
 background:#1d2b21;
 border-radius:13px;
}

.clock.active{
 background:#dcefd2;
 color:#192b17;
}

.clock.low{color:#f44b50}

.board{
 display:grid;
 grid-template-columns:repeat(8,1fr);
 width:100%;
 aspect-ratio:1;
 overflow:hidden;
 border-radius:15px;
 box-shadow:0 20px 55px #0005;
 user-select:none;
 touch-action:manipulation;
 container-type:inline-size;
}

.square{
 position:relative;
 aspect-ratio:1;
 display:grid;
 place-items:center;
 min-width:0;
 padding:0;
 border-radius:0;
 overflow:hidden;
}

.square:hover{filter:none}
.square:active{transform:none}
.square.light{background:var(--light)}
.square.dark{background:var(--dark)}

.square.last{
 box-shadow:inset 0 0 0 100px #e7ef4855;
}

.square.selected{
 box-shadow:inset 0 0 0 100px #c5f836a0;
}

.square.correct{
 box-shadow:inset 0 0 0 100px #39ef6166;
}

.square.check{
 background:radial-gradient(circle,#ff7171,#b52329)!important;
 animation:kingDanger 1.3s infinite;
}

@keyframes kingDanger{
 0%,100%{box-shadow:inset 0 0 12px #ff000044}
 50%{box-shadow:inset 0 0 30px #ff000099}
}

.symbol{
 font-family:"DejaVu Sans","Segoe UI Symbol",Georgia,serif;
 position:absolute;
 font-size:clamp(23px,5.5vw,75px);
 font-size:10cqw;
 line-height:1;
 pointer-events:none;
 filter:drop-shadow(0 3px 1px #0002);
 transition:transform .18s;
 z-index:2;
}

.white-piece{
 color:#fff;
 text-shadow:0 1px 3px #222;
 -webkit-text-stroke:.5px #303a2d;
}

.black-piece{
 color:#19221c;
 text-shadow:0 1px 1px #fff3;
}

.square:hover .symbol{transform:scale(1.08)}

.square.target:after{
 content:"";
 width:28%;
 aspect-ratio:1;
 border-radius:50%;
 background:#17392260;
 position:absolute;
 z-index:3;
}

.square.capture:after{
 content:"";
 position:absolute;
 inset:5%;
 border:5px solid #15372160;
 border-radius:50%;
 z-index:3;
}

.coord{
 position:absolute;
 font-size:clamp(8px,1vw,13px);
 font-weight:800;
 color:#40613c;
 pointer-events:none;
}

.dark .coord{color:#f1f7da}
.file{bottom:2px;right:5px}
.rank{top:2px;left:5px}

.game-panel{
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
 margin:20px 0;
 line-height:1.55;
 font-size:14px;
}

.check-warning{
 background:linear-gradient(135deg,#4a1e24,#32191d);
 color:#ff9292;
 border:1px solid #ff525280;
 animation:warningPulse 1.5s infinite;
}

@keyframes warningPulse{
 0%,100%{box-shadow:0 0 10px #ff383820}
 50%{box-shadow:0 0 25px #ff383855}
}

.history{
 height:250px;
 overflow:auto;
 margin:15px 0 20px;
 scrollbar-color:#45634a transparent;
}

.move{
 display:grid;
 grid-template-columns:40px 1fr 1fr;
 padding:10px;
 border-radius:8px;
 font-size:14px;
 font-weight:600;
}

.move:nth-child(odd){background:#ffffff05}
.move span:first-child{color:var(--muted)}

.controls{display:grid;gap:10px}

.wide{width:min(930px,95vw)}

.lesson-layout{
 display:grid;
 grid-template-columns:1.2fr 1fr;
 gap:27px;
 align-items:center;
}

.progress{
 background:#25352a;
 border-radius:20px;
 height:9px;
 overflow:hidden;
 margin:20px 0 25px;
}

.progress div{
 height:100%;
 border-radius:20px;
 background:linear-gradient(90deg,#66b943,#aff588);
 transition:width .4s;
}

.lesson-piece{
 color:#ddf9cb;
 font-size:80px;
 line-height:1;
 font-family:Georgia,"DejaVu Sans",serif;
 margin-bottom:15px;
}

.lesson-content h2{margin-bottom:14px;font-size:29px}

.lesson-number{
 color:var(--green);
 font-size:13px;
 font-weight:800;
}

.live-game{
 display:flex;
 align-items:center;
 gap:15px;
 flex-wrap:wrap;
 justify-content:space-between;
 background:#19261d;
 padding:20px;
 border:1px solid var(--border);
 border-radius:18px;
 margin:15px 0;
}

.live-game strong{overflow-wrap:anywhere}
.live-game p{margin-top:7px;font-size:13px}

.empty{text-align:center;padding:35px 10px}

.promotion{
 display:flex;
 justify-content:center;
 gap:10px;
 margin-top:22px;
}

.promotion button{
 flex:1;
 font-size:40px;
 background:#26372a;
 border-radius:12px;
 padding:10px;
}

#toast{
 position:fixed;
 bottom:24px;
 left:50%;
 transform:translateX(-50%);
 max-width:90vw;
 width:max-content;
 background:#25412b;
 border:1px solid #54835a;
 color:#e0ffda;
 padding:15px 22px;
 border-radius:14px;
 z-index:500;
 font-size:14px;
 box-shadow:0 15px 35px #0006;
}

#toast.bad{
 background:#472126;
 border-color:#a54c52;
 color:#ffd0d0;
}

@media(max-width:900px){
 .container{padding:0 20px 25px}
 .game-layout{grid-template-columns:minmax(0,1fr) 250px;gap:15px}
 .card{padding:20px}
 .hero{padding:40px}
 .hero-art{opacity:.65}
}

@media(max-width:720px){
 header{min-height:75px;margin-bottom:20px}
 .container{padding:0 14px 25px}
 .logo{font-size:21px}
 .logo-icon{width:39px;height:39px;font-size:29px}
 .profile{display:none}
 .icon{width:40px;height:40px}
 .hero{padding:30px 22px;min-height:320px}
 .hero h1{font-size:45px;letter-spacing:-2.5px}
 .hero p{font-size:14px;max-width:80%}
 .hero-art{opacity:.28;right:0}
 .hero-piece{font-size:260px}
 .cards,.cards.extra{grid-template-columns:1fr;gap:13px}
 .cards.extra{margin-top:13px}
 .card{padding:22px}
 .card-icon{margin-bottom:15px}
 .card-link{margin-top:17px}
 .stats{grid-template-columns:repeat(2,1fr)}
 .stat{padding:17px}
 .stat strong{font-size:29px}
 .game-layout,.lesson-layout{grid-template-columns:1fr}
 .board-column{max-width:100%}
 .clock{font-size:22px}
 .history{height:150px}
 .game-panel{padding:18px}
 .actions{gap:8px}
 dialog{padding:21px}
 .heading small{display:none}
 .lesson-piece{font-size:54px}
 .lesson-content h2{font-size:24px}
 .room-code{font-size:26px}
}

@media(prefers-reduced-motion:reduce){
 *{animation:none!important;transition:none!important}
}
</style>
</head>

<body>

<section class="auth-screen" id="authScreen">
<div class="auth-card">

<div class="auth-logo">
<div class="logo">
<span class="logo-icon">♞</span>
Chess<span class="green">Master</span>
</div>
</div>

<h2 class="center" id="authTitle">С возвращением!</h2>
<p class="center" style="margin-top:9px">
Твоё мастерство начинается здесь.
</p>

<div class="auth-tabs">
<button id="loginTab" class="selected">Вход</button>
<button id="registerTab">Регистрация</button>
</div>

<form id="authForm">

<label>Никнейм</label>
<input id="authName" maxlength="20"
autocomplete="username" placeholder="Введи никнейм" required>

<label>Пароль</label>
<input id="authPassword" type="password"
minlength="8" maxlength="128"
autocomplete="current-password"
placeholder="Минимум 8 символов" required>

<div id="confirmBlock" hidden>
<label>Подтверди пароль</label>
<input id="authConfirm" type="password"
autocomplete="new-password"
placeholder="Повтори пароль">
</div>

<p id="authError" class="error"></p>

<button id="authSubmit" class="primary full">Войти</button>
</form>

<p class="auth-note">
Локальный аккаунт сохраняется в этом браузере.
Используй отдельный игровой пароль.
</p>

</div>
</section>

<div class="container" id="application" hidden>

<header>

<button class="logo" id="homeButton">
<span class="logo-icon">♞</span>
Chess<span class="green">Master</span>
</button>

<div class="actions">
<button class="icon" id="fullscreen">⛶</button>
<button class="icon" id="settings">⚙</button>

<button class="profile" id="profile">
<span class="avatar">♟</span>
<span>
<strong id="profileName">Игрок</strong>
<small>Мой профиль</small>
</span>
</button>
</div>

</header>

<section id="home" class="screen">

<div class="hero">

<div class="hero-copy">
<div class="badge">
<span class="dot"></span>
CHESSMASTER • VERSION 2.1
</div>

<h1>Твой ход.<br>
<span class="green">Твоя победа.</span>
</h1>

<p>
Сражайся с друзьями, изучай шахматы
и совершенствуй своё мастерство.
</p>

<button class="primary large" id="heroPlay">
▶ Начать игру
</button>
</div>

<div class="hero-art">
<div class="ring"></div>
<div class="ring two"></div>
<div class="hero-piece">♞</div>
</div>

</div>

<div class="heading">
<h2>Выбери режим</h2>
<small>Играй так, как нравится тебе</small>
</div>

<div class="cards">

<button class="card" id="onlineCard"
style="--accent:#93e86d">
<div class="card-icon">⚔</div>
<h3>С другом</h3>
<p>Игра через интернет по коду комнаты</p>
<div class="card-link">Создать комнату ↗</div>
</button>

<button class="card" id="botCard"
style="--accent:#b99aff">
<div class="card-icon">🤖</div>
<h3>С компьютером</h3>
<p>Шесть уровней сложности</p>
<div class="card-link">Выбрать бота ↗</div>
</button>

<button class="card" id="localCard"
style="--accent:#f1c574">
<div class="card-icon">♟♙</div>
<h3>На двоих</h3>
<p>Играй с другом на одном устройстве</p>
<div class="card-link">Начать партию ↗</div>
</button>

</div>

<div class="cards extra">

<button class="card" id="learnCard"
style="--accent:#74d6ff">
<div class="card-icon">🎓</div>
<h3>Обучение</h3>
<p>Научись играть в шахматы с нуля</p>
<div class="card-link" id="learnLabel">
Начать обучение ↗
</div>
</button>

<button class="card" id="liveCard"
style="--accent:#ff8989">
<div class="live-badge">● LIVE</div>
<div class="card-icon">◉</div>
<h3>Открытые игры</h3>
<p>Наблюдай за партиями других игроков</p>
<div class="card-link">Смотреть партии ↗</div>
</button>

</div>

<div class="heading">
<h2>Твоя статистика</h2>
<small>На этом устройстве</small>
</div>

<div class="stats">

<div class="stat">
<p>🎮 Всего партий</p>
<strong id="totalGames">0</strong>
</div>

<div class="stat">
<p>🏆 Победы</p>
<strong id="wins" style="color:#94e86f">0</strong>
</div>

<div class="stat">
<p>🤝 Ничьи</p>
<strong id="draws" style="color:#a8c5fc">0</strong>
</div>

<div class="stat">
<p>⚔ Поражения</p>
<strong id="losses" style="color:#f18b8b">0</strong>
</div>

</div>

<footer>
♞ ChessMaster 2.1 • Играй. Думай. Побеждай.
</footer>

</section>

<section id="gameScreen" class="screen" hidden>

<div class="game-layout">

<div class="board-column">

<div class="player">
<div class="avatar" id="topAvatar">♚</div>

<div>
<strong id="topName">Соперник</strong>
<small id="topColor">Чёрные</small>
</div>

<div class="clock" id="topClock">10:00</div>
</div>

<div class="board" id="board"></div>

<div class="player">
<div class="avatar" id="bottomAvatar">♔</div>

<div>
<strong id="bottomName">Игрок</strong>
<small id="bottomColor">Белые</small>
</div>

<div class="clock" id="bottomClock">10:00</div>
</div>

</div>

<div class="game-panel">

<h2 id="gameTitle">Партия</h2>

<div class="status" id="status">Ход белых</div>

<p id="roomInfo" hidden></p>

<h3>История ходов</h3>

<div class="history" id="history"></div>

<div class="controls">

<button class="secondary" id="flip">
↻ Перевернуть доску
</button>

<button class="secondary" id="offerDraw">
🤝 Предложить ничью
</button>

<button class="danger" id="resign">
⚑ Сдаться
</button>

<button class="primary" id="rematch" hidden>
↻ Реванш
</button>

<button class="secondary" id="exit">
← Главное меню
</button>

</div>

</div>
</div>
</section>
</div>

<dialog id="setup">

<div class="modal-title">
<h2 id="setupTitle">Новая партия</h2>
<button class="close" data-close="setup">✕</button>
</div>

<div id="botOptions">
<label>Выбери соперника</label>
<div class="bot-grid" id="botGrid"></div>
</div>

<label>Контроль времени</label>
<div class="time-grid" id="timeGrid"></div>

<div id="colorOptions">
<label>Цвет фигур</label>
<div class="color-grid" id="colorGrid"></div>
</div>

<button class="primary full" id="startGame">
▶ Начать партию
</button>

</dialog>

<dialog id="onlineDialog">

<div class="modal-title">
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
Показывать партию в открытых играх
</label>

<button class="primary full" id="createRoom">
＋ Создать комнату
</button>

<div class="divider">ИЛИ</div>

<input id="joinCode" maxlength="8"
placeholder="Код комнаты"
style="text-transform:uppercase;text-align:center;letter-spacing:3px">

<br>

<button class="secondary full" id="joinRoom">
→ Присоединиться
</button>

</div>

<div id="waiting" hidden>

<p class="center" id="waitingText">
Создаём комнату...
</p>

<div class="room-code" id="roomCode">••••••••</div>

<button class="primary full" id="copyCode">
Копировать код
</button>

<br><br>

<p class="center">Не закрывай окно до начала партии.</p>

</div>

<p class="error" id="networkError"></p>

</dialog>

<dialog id="learnDialog" class="wide">

<div class="modal-title">
<h2>🎓 Школа шахмат</h2>
<button class="close" data-close="learnDialog">✕</button>
</div>

<div class="lesson-number" id="lessonNumber"></div>

<div class="progress">
<div id="lessonProgress"></div>
</div>

<div class="lesson-layout">

<div class="board" id="lessonBoard"></div>

<div class="lesson-content">

<div class="lesson-piece" id="lessonPiece"></div>

<h2 id="lessonTitle"></h2>
<p id="lessonDescription"></p>

<div class="status" id="lessonTip"></div>

<button class="primary full" id="nextLesson" disabled>
Следующий урок →
</button>

<br><br>

<button class="secondary full" id="repeatLesson">
↻ Повторить урок
</button>

</div>

</div>

</dialog>

<dialog id="liveDialog" class="wide">

<div class="modal-title">
<h2>🔴 Открытые игры</h2>
<button class="close" data-close="liveDialog">✕</button>
</div>

<p>Публичные онлайн-партии ChessMaster.</p>

<p id="directoryStatus"></p>

<div id="liveGames"></div>

<button class="secondary full" id="refreshLive">
↻ Обновить список
</button>

<div class="divider">СМОТРЕТЬ ПО КОДУ</div>

<input id="watchCode" maxlength="8"
placeholder="Код открытой комнаты"
style="text-align:center;text-transform:uppercase">

<br>

<button class="primary full" id="watchByCode">
👁 Наблюдать
</button>

<p class="error" id="watchError"></p>

</dialog>

<dialog id="settingsDialog">

<div class="modal-title">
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

<label class="checkbox">
<input type="checkbox" id="sounds" checked>
Звуковые эффекты
</label>

<button class="primary full" id="saveSettings">
Сохранить настройки
</button>

<br><br>

<button class="secondary full" id="clearStats">
Сбросить статистику
</button>

<br><br>

<button class="danger full" id="logout">
Выйти из аккаунта
</button>

</dialog>

<dialog id="promotionDialog">
<h2>Превращение пешки</h2>
<p>Выбери новую фигуру.</p>

<div class="promotion">
<button data-piece="q">♛</button>
<button data-piece="r">♜</button>
<button data-piece="b">♝</button>
<button data-piece="n">♞</button>
</div>
</dialog>

<div id="toast" hidden></div>

<script>

const $=id=>document.getElementById(id);

function read(key,fallback){
 try{
  return JSON.parse(
   localStorage.getItem("cm2_"+key)
  )??fallback;
 }catch{return fallback}
}

function save(key,value){
 try{
  localStorage.setItem(
   "cm2_"+key,JSON.stringify(value)
  );
  return true;
 }catch{return false}
}

function el(tag,cls="",text=""){
 const node=document.createElement(tag);
 if(cls)node.className=cls;
 node.textContent=text;
 return node;
}

let toastTimer;

function toast(text,bad=false){
 $("toast").textContent=text;
 $("toast").classList.toggle("bad",bad);
 $("toast").hidden=false;

 clearTimeout(toastTimer);

 toastTimer=setTimeout(()=>{
  $("toast").hidden=true;
 },3200);
}

document.querySelectorAll("[data-close]").forEach(b=>{
 b.onclick=()=>$(b.dataset.close).close();
});

const themes={
 green:["#e4edcf","#719653"],
 blue:["#dcebf2","#5481a0"],
 wood:["#f2d6ac","#a97148"],
 purple:["#e8d9f4","#8762aa"],
 black:["#c4ccc7","#454e49"],
 gold:["#f3e0b7","#a38443"]
};

const bots=[
 ["🐣","Птенец","Новичок"],
 ["🐺","Волк","Лёгкий"],
 ["⚡","Гроза","Средний"],
 ["🔥","Феникс","Сложный"],
 ["👑","Император","Эксперт"],
 ["💀","Титан","Максимум"]
];

const symbols={
 k:"♚",q:"♛",r:"♜",b:"♝",n:"♞",p:"♟"
};

const opposite=c=>c==="w"?"b":"w";

let nickname="Игрок";
let accountId="";
let registering=false;
let theme="green";
let sounds=true;
let stats={w:0,l:0,d:0};

let mode="bot";
let difficulty=2;
let minutes=10;
let chosenColor="w";
let myColor="w";
let flipped=false;

let game=null;
let active=false;
let result=null;
let selected=null;
let lastMove=null;
let promotion=null;

let names={w:"Белые",b:"Чёрные"};

let clocks={w:0,b:0};
let clockStart=0;
let botTimer;
let historyMoves=[];
let gameId="";

let drawPending=false;
let rematchPending=false;
let pendingMove=false;

let peer=null;
let connection=null;
let isHost=false;
let roomCode="";
let publicRoom=false;
let networkSession=0;
let connectionTimer;
let onlineStarted=false;

const spectators=new Set();

function userKey(key){
 return accountId+"_"+key;
}

// АВТОРИЗАЦИЯ

function authMode(value){
 registering=value;

 $("loginTab").classList.toggle("selected",!value);
 $("registerTab").classList.toggle("selected",value);

 $("confirmBlock").hidden=!value;
 $("authConfirm").required=value;

 $("authTitle").textContent=value?
  "Создай аккаунт":"С возвращением!";

 $("authSubmit").textContent=value?
  "Создать аккаунт":"Войти";

 $("authPassword").autocomplete=value?
  "new-password":"current-password";

 $("authError").textContent="";
}

$("loginTab").onclick=()=>authMode(false);
$("registerTab").onclick=()=>authMode(true);

async function passwordKey(password,salt){
 const base=await crypto.subtle.importKey(
  "raw",
  new TextEncoder().encode(password),
  "PBKDF2",
  false,
  ["deriveBits"]
 );

 const derived=await crypto.subtle.deriveBits({
  name:"PBKDF2",
  salt:new Uint8Array(salt),
  iterations:600000,
  hash:"SHA-256"
 },base,256);

 return Array.from(new Uint8Array(derived))
  .map(v=>v.toString(16).padStart(2,"0"))
  .join("");
}

$("authForm").onsubmit=async event=>{
 event.preventDefault();

 const name=$("authName").value.trim();
 const password=$("authPassword").value;
 const id=name.toLowerCase();

 if(!/^[a-zA-Zа-яА-ЯёЁ0-9_]{3,20}$/.test(name)){
  $("authError").textContent=
   "Никнейм: от 3 до 20 букв, цифр или символов _.";
  return;
 }

 if(registering&&password!==$("authConfirm").value){
  $("authError").textContent="Пароли не совпадают.";
  return;
 }

 if(!window.crypto?.subtle){
  $("authError").textContent=
   "Открой игру в современном браузере.";
  return;
 }

 $("authSubmit").disabled=true;
 $("loginTab").disabled=true;
 $("registerTab").disabled=true;
 $("authError").textContent="Подожди немного...";

 try{
  let account=read("account_"+id,null);

  if(registering){

   if(account){
    $("authError").textContent="Такой аккаунт уже существует.";
    return;
   }

   const salt=Array.from(
    crypto.getRandomValues(new Uint8Array(16))
   );

   const hash=await passwordKey(password,salt);

   account={name,salt,hash};

   if(!save("account_"+id,account)){
    throw new Error("Ошибка сохранения");
   }

  }else{
   if(!account||
      await passwordKey(password,account.salt)!==account.hash){
    $("authError").textContent="Неверный никнейм или пароль.";
    return;
   }
  }

  accountId=id;
  nickname=account.name;

  stats=read(userKey("stats"),{w:0,l:0,d:0});
  theme=read(userKey("theme"),"green");
  sounds=read(userKey("sounds"),true);

  $("authPassword").value="";
  $("authConfirm").value="";
  $("authError").textContent="";

  $("authScreen").hidden=true;
  $("application").hidden=false;

  applySettings();
  updateStats();

  $("learnLabel").textContent=read(userKey("learned"),false)?
   "✓ Обучение пройдено":"Начать обучение ↗";

  if(typeof Chess==="undefined"){
   toast("Не загрузились шахматные правила. Проверь интернет.",true);
  }

 }catch{
  $("authError").textContent=
   "Ошибка сохранения. Разреши браузеру сохранять данные.";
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

 $("profileName").textContent=nickname;
 $("nickname").value=nickname;
}

function updateStats(){
 $("wins").textContent=stats.w;
 $("losses").textContent=stats.l;
 $("draws").textContent=stats.d;
 $("totalGames").textContent=stats.w+stats.l+stats.d;

 if(accountId)save(userKey("stats"),stats);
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
 if(confirm("Сбросить статистику аккаунта?")){
  stats={w:0,l:0,d:0};
  updateStats();
 }
};

$("logout").onclick=()=>{
 if(active){
  alert("Сначала заверши партию.");
  return;
 }

 closeNetwork();
 stopDirectory();

 $("settingsDialog").close();
 $("application").hidden=true;
 $("authScreen").hidden=false;
 $("gameScreen").hidden=true;
 $("home").hidden=false;

 game=null;
 accountId="";
 authMode(false);
};

$("fullscreen").onclick=async()=>{
 try{
  if(document.fullscreenElement){
   await document.exitFullscreen();
  }else{
   await document.documentElement.requestFullscreen();
  }
 }catch{
  toast("Полноэкранный режим недоступен.");
 }
};

// ЗВУКОВЫЕ ЭФФЕКТЫ

let audio;

document.addEventListener("pointerdown",()=>{
 try{
  audio??=new AudioContext();
  audio.resume();
 }catch{}
});

function sound(frequency=470,duration=.1){
 if(!sounds||!audio)return;

 try{
  const osc=audio.createOscillator();
  const gain=audio.createGain();

  osc.type="sine";
  osc.frequency.value=frequency;

  gain.gain.setValueAtTime(.075,audio.currentTime);
  gain.gain.exponentialRampToValueAtTime(
   .001,audio.currentTime+duration
  );

  osc.connect(gain);
  gain.connect(audio.destination);

  osc.start();
  osc.stop(audio.currentTime+duration);
 }catch{}
}

function invalidMove(text){
 toast(text,true);
 sound(150,.18);
}

// НАСТРОЙКА ПАРТИИ

function options(container,items,value,callback){
 const box=$(container);
 box.replaceChildren();

 for(const [key,title] of items){
  const button=el(
   "button",
   "option"+(key===value?" selected":""),
   title
  );

  button.onclick=()=>{
   callback(key);
   options(container,items,key,callback);
  };

  box.append(button);
 }
}

function renderBots(){
 $("botGrid").replaceChildren();

 bots.forEach((bot,i)=>{
  const button=el(
   "button",
   "option bot-option"+
   (difficulty===i+1?" selected":"")
  );

  button.append(
   el("span","",bot[0]),
   el("strong","",bot[1]),
   el("small","",bot[2])
  );

  button.onclick=()=>{
   difficulty=i+1;
   renderBots();
  };

  $("botGrid").append(button);
 });
}

function setup(type){
 if(typeof Chess==="undefined"){
  toast("Проверь подключение к интернету.",true);
  return;
 }

 mode=type;

 $("setupTitle").textContent=type==="bot"?
  "🤖 Игра с компьютером":"♟ Игра на двоих";

 $("botOptions").hidden=type!=="bot";
 $("colorOptions").hidden=type==="local";

 renderBots();

 options("timeGrid",[
  [1,"1 мин"],[3,"3 мин"],[5,"5 мин"],
  [10,"10 мин"],[15,"15 мин"],
  [30,"30 мин"],[0,"∞"]
 ],minutes,n=>minutes=n);

 options("colorGrid",[
  ["w","♔ Белые"],
  ["b","♚ Чёрные"],
  ["random","🎲 Случайно"]
 ],chosenColor,c=>chosenColor=c);

 $("setup").showModal();
}

$("heroPlay").onclick=()=>setup("bot");
$("botCard").onclick=()=>setup("bot");
$("localCard").onclick=()=>setup("local");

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
   [opposite(myColor)]:bots[difficulty-1][1]
  };
 }

 newGame();
};

function randomCode(){
 const chars="ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
 const bytes=crypto.getRandomValues(new Uint8Array(8));

 return Array.from(
  bytes,n=>chars[n%chars.length]
 ).join("");
}

function newGame(){
 clearTimeout(botTimer);

 game=new Chess();
 gameId=randomCode();

 active=true;
 result=null;
 selected=null;
 lastMove=null;
 promotion=null;
 drawPending=false;
 rematchPending=false;
 pendingMove=false;

 historyMoves=[];
 flipped=myColor==="b";

 clocks={w:minutes*60000,b:minutes*60000};
 clockStart=Date.now();

 $("home").hidden=true;
 $("gameScreen").hidden=false;

 if($("promotionDialog").open){
  $("promotionDialog").close();
 }

 render();
 sound(660);

 if(mode==="bot")scheduleBot();

 if(mode==="online"&&isHost){
  sendState();
  publishGame();
 }
}

// ШАХМАТНЫЕ ЧАСЫ

function currentClocks(){
 const value={...clocks};

 if(active&&minutes&&game){
  value[game.turn()]=Math.max(
   0,
   value[game.turn()]-(Date.now()-clockStart)
  );
 }

 return value;
}

function clockText(ms){
 if(!minutes)return "∞";

 const seconds=Math.max(0,Math.ceil(ms/1000));

 return String(Math.floor(seconds/60)).padStart(2,"0")+
  ":"+String(seconds%60).padStart(2,"0");
}

function updateClocks(){
 if(!game)return;

 const value=currentClocks();
 const top=flipped?"w":"b";

 for(const [id,color] of [
  ["topClock",top],
  ["bottomClock",opposite(top)]
 ]){
  const clock=$(id);

  clock.textContent=clockText(value[color]);

  clock.classList.toggle(
   "active",active&&game.turn()===color
  );

  clock.classList.toggle(
   "low",!!minutes&&value[color]<30000
  );
 }

 if(active&&minutes&&value[game.turn()]<=0){
  if(mode==="local"||mode==="bot"||
     (mode==="online"&&isHost)){
   finish(opposite(game.turn()),"Время вышло");
  }
 }
}

setInterval(updateClocks,150);

// ЗАВЕРШЕНИЕ ПАРТИИ

function record(winner){
 if(mode==="watch"||mode==="local")return;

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
 selected=null;
 promotion=null;
 pendingMove=false;

 clearTimeout(botTimer);

 if($("promotionDialog").open){
  $("promotionDialog").close();
 }

 record(winner);
 render();

 sound(winner===myColor?790:270,.35);

 if(mode==="online"&&isHost){
  sendState();
  unpublishGame();
 }
}

function checkEnd(){
 if(game.in_checkmate()){
  finish(opposite(game.turn()),"Мат");
  return true;
 }

 if(game.in_stalemate()){
  finish(null,"Пат");
  return true;
 }

 if(game.in_threefold_repetition()){
  finish(null,"Повторение позиции");
  return true;
 }

 if(game.insufficient_material()){
  finish(null,"Недостаточно материала");
  return true;
 }

 if(game.in_draw()){
  finish(null,"Ничья");
  return true;
 }

 return false;
}

// ==========================================
// ОБНОВЛЁННАЯ ПРОВЕРКА ПРАВИЛ CHESSMASTER 2.1
// ==========================================

// Используем полный список законных ходов.
// Во время шаха chess.js исключает все ходы,
// которые оставляют своего короля под атакой.

function legalMoves(square=null){
 if(!game)return [];

 const moves=game.moves({
  verbose:true,
  legal:true
 });

 return square?
  moves.filter(move=>move.from===square):
  moves;
}

function findLegalMove(data){
 if(!game||!active||!data)return null;

 if(typeof data.from!=="string"||
    typeof data.to!=="string"||
    !/^[a-h][1-8]$/.test(data.from)||
    !/^[a-h][1-8]$/.test(data.to)){
  return null;
 }

 const piece=game.get(data.from);

 if(!piece||piece.color!==game.turn()){
  return null;
 }

 const promotionType=data.promotion||"q";

 return legalMoves(data.from).find(move=>
  move.to===data.to&&
  (!move.promotion||move.promotion===promotionType)
 )||null;
}

function makeMove(data){
 if(!game||!active||mode==="watch")return false;

 const time=currentClocks();

 if(minutes&&time[game.turn()]<=0){
  finish(opposite(game.turn()),"Время вышло");
  return false;
 }

 const legal=findLegalMove(data);

 if(!legal){
  invalidMove(
   game.in_check()?
   "⚠ Этот ход не защищает короля от шаха!":
   "Этот ход запрещён правилами шахмат."
  );

  return false;
 }

 let move;

 try{
  move=game.move({
   from:legal.from,
   to:legal.to,
   promotion:legal.promotion||"q"
  });
 }catch{
  return false;
 }

 if(!move)return false;

 clocks=time;
 clockStart=Date.now();

 selected=null;
 pendingMove=false;

 lastMove={
  from:move.from,
  to:move.to
 };

 historyMoves=game.history();

 sound(move.captured?270:490);

 if(checkEnd())return true;

 if(game.in_check()){
  setTimeout(()=>{
   if(active&&game?.in_check()){
    sound(220,.22);
   }
  },130);
 }

 render();

 if(mode==="bot")scheduleBot();

 if(mode==="online"&&isHost){
  sendState();
  publishGame();
 }

 return true;
}

function submitMove(data){
 if(!active||!game||mode==="watch"||pendingMove)return;

 if(mode!=="local"&&game.turn()!==myColor){
  invalidMove("Сейчас ход соперника!");
  return;
 }

 if(!findLegalMove(data)){
  invalidMove(
   game.in_check()?
   "⚠ Сначала необходимо защитить короля!":
   "Недопустимый ход."
  );

  selected=null;
  renderBoard();
  return;
 }

 if(mode==="online"&&!isHost){

  if(!connection?.open){
   invalidMove("Нет соединения с соперником.");
   return;
  }

  pendingMove=true;

  send({
   type:"move",
   gameId,
   data,
   ply:historyMoves.length
  });

  selected=null;
  renderBoard();

 }else{
  makeMove(data);
 }
}

function clickSquare(square){
 if(!game||!active||mode==="watch"||
    pendingMove||promotion)return;

 if(mode!=="local"&&game.turn()!==myColor){
  invalidMove("Сейчас ход соперника!");
  return;
 }

 const piece=game.get(square);
 const inCheck=game.in_check();

 if(selected){

  if(selected===square){
   selected=null;
   renderBoard();
   return;
  }

  const move=legalMoves(selected)
   .find(item=>item.to===square);

  if(move){
   const data={
    from:selected,
    to:square
   };

   selected=null;

   if(move.promotion){
    promotion=data;
    $("promotionDialog").showModal();
   }else{
    submitMove(data);
   }

   return;
  }

  if(!piece||piece.color!==game.turn()){
   invalidMove(
    inCheck?
    "⚠ Шах! Этот ход не спасает короля.":
    "Недопустимый ход!"
   );

   return;
  }
 }

 if(!piece||piece.color!==game.turn()){
  selected=null;
  renderBoard();
  return;
 }

 const available=legalMoves(square);

 if(!available.length){
  selected=null;

  invalidMove(
   inCheck?
   "⚠ Шах! Эта фигура не может защитить короля.":
   "Этой фигурой сейчас нельзя ходить."
  );

  renderBoard();
  return;
 }

 selected=square;
 renderBoard();
}

document.querySelectorAll("[data-piece]").forEach(button=>{
 button.onclick=()=>{
  const data=promotion;
  promotion=null;

  $("promotionDialog").close();

  if(data){
   submitMove({
    ...data,
    promotion:button.dataset.piece
   });
  }
 };
});

$("promotionDialog").oncancel=()=>{
 promotion=null;
 selected=null;
 renderBoard();
};

// ОТРИСОВКА ДОСКИ

function addPiece(cell,type,color){
 const piece=el(
  "span",
  "symbol "+(color==="w"?"white-piece":"black-piece"),
  symbols[type]
 );

 cell.append(piece);
}

function renderBoard(){
 if(!game)return;

 const board=$("board");

 board.replaceChildren();

 const files=flipped?"hgfedcba":"abcdefgh";

 const ranks=flipped?
  [1,2,3,4,5,6,7,8]:
  [8,7,6,5,4,3,2,1];

 const legal=selected?legalMoves(selected):[];
 const check=game.in_check();

 ranks.forEach((rank,row)=>{
  [...files].forEach((file,col)=>{
   const name=file+rank;
   const piece=game.get(name);

   const cell=el(
    "button",
    "square "+((row+col)%2?"dark":"light")
   );

   cell.setAttribute("aria-label",name);

   if(selected===name){
    cell.classList.add("selected");
   }

   if(lastMove?.from===name||lastMove?.to===name){
    cell.classList.add("last");
   }

   if(check&&piece?.type==="k"&&
      piece.color===game.turn()){
    cell.classList.add("check");
   }

   const target=legal.find(move=>move.to===name);

   if(target){
    cell.classList.add(
     target.captured?"capture":"target"
    );
   }

   if(piece)addPiece(cell,piece.type,piece.color);

   if(row===7){
    cell.append(el("span","coord file",file));
   }

   if(col===0){
    cell.append(el("span","coord rank",rank));
   }

   cell.onclick=()=>clickSquare(name);

   board.append(cell);
  });
 });
}

function render(){
 if(!game)return;

 const top=flipped?"w":"b";
 const bottom=opposite(top);

 for(const [position,color] of [
  ["top",top],["bottom",bottom]
 ]){
  $(position+"Name").textContent=names[color];

  $(position+"Color").textContent=
   color==="w"?"Белые":"Чёрные";

  $(position+"Avatar").textContent=
   color==="w"?"♔":"♚";
 }

 $("gameTitle").textContent={
  bot:"🤖 Против бота",
  online:"⚔ Онлайн-партия",
  local:"♟ На двоих",
  watch:"🔴 Наблюдение"
 }[mode];

 let status="";

 $("status").classList.remove("check-warning");

 if(result){

  if(result.interrupted){
   status=result.reason;
  }else{

   if(!result.winner){
    status="🤝 Ничья";

   }else if(mode==="local"||mode==="watch"){
    status=result.winner==="w"?
     "🏆 Победили белые":"🏆 Победили чёрные";

   }else{
    status=result.winner===myColor?
     "🏆 Ты победил!":"Поражение";
   }

   status+=" · "+result.reason;
  }

 }else if(game.in_check()){

  $("status").classList.add("check-warning");

  if(mode==="local"||mode==="watch"){
   status=game.turn()==="w"?
    "⚠ ШАХ БЕЛОМУ КОРОЛЮ!":
    "⚠ ШАХ ЧЁРНОМУ КОРОЛЮ!";

  }else if(game.turn()===myColor){
   status="⚠ ВАМ ПОСТАВИЛИ ШАХ! Защитите короля.";

  }else{
   status="♛ Вы поставили шах сопернику!";
  }

 }else if(mode==="local"||mode==="watch"){
  status=game.turn()==="w"?"Ход белых":"Ход чёрных";

 }else{
  status=game.turn()===myColor?
   "Твой ход":"Ход соперника";
 }

 $("status").textContent=status;

 $("resign").hidden=!active||mode==="watch";

 $("offerDraw").hidden=!active||
  mode==="bot"||mode==="watch";

 $("offerDraw").disabled=drawPending;

 $("rematch").hidden=active||mode==="watch"||
  !!result?.interrupted;

 $("rematch").disabled=rematchPending;

 $("roomInfo").hidden=
  mode!=="online"&&mode!=="watch";

 $("roomInfo").textContent=
  mode==="watch"?"Только просмотр":
  "Комната: "+roomCode;

 const history=$("history");
 history.replaceChildren();

 for(let i=0;i<historyMoves.length;i+=2){
  const row=el("div","move");

  row.append(
   el("span","",String(i/2+1)+"."),
   el("span","",historyMoves[i]),
   el("span","",historyMoves[i+1]||"")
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
 if(!active||mode==="watch")return;
 if(!confirm("Сдаться в этой партии?"))return;

 if(mode==="online"&&!isHost){
  send({type:"resign",gameId});
 }else{
  finish(
   opposite(mode==="local"?game.turn():myColor),
   "Сдача"
  );
 }
};

$("offerDraw").onclick=()=>{
 if(mode==="local"){

  if(confirm("Оба игрока согласны на ничью?")){
   finish(null,"По соглашению");
  }

 }else if(mode==="online"){
  drawPending=true;
  send({type:"drawOffer",gameId});
  render();
  toast("Предложение ничьей отправлено.");
 }
};

function restartMatch(){
 if(mode==="online"||mode==="bot"){
  myColor=opposite(myColor);

  [names.w,names.b]=[names.b,names.w];
 }

 newGame();
}

$("rematch").onclick=()=>{
 if(mode==="online"){
  rematchPending=true;

  send({type:"rematchOffer",gameId});

  render();
  toast("Реванш предложен.");

 }else{
  restartMatch();
 }
};

function goHome(){
 if(active&&mode!=="watch"&&
    !confirm("Завершить текущую партию?")){
  return;
 }

 if(active&&mode==="online"){
  if(isHost){
   finish(opposite(myColor),"Выход из игры");
  }else{
   send({type:"resign",gameId});
  }
 }

 if(active&&mode==="bot"){
  finish(opposite(myColor),"Выход из игры");
 }

 clearTimeout(botTimer);

 active=false;
 promotion=null;
 pendingMove=false;

 closeNetwork();

 game=null;
 result=null;

 $("home").hidden=false;
 $("gameScreen").hidden=true;
}

$("exit").onclick=goHome;
$("homeButton").onclick=goHome;

// ==========================================
// ШАХМАТНЫЕ БОТЫ
// ==========================================

const values={
 p:100,n:320,b:330,r:500,q:900,k:20000
};

function evaluate(position){
 let score=0;

 position.board().forEach((row,y)=>{
  row.forEach((piece,x)=>{
   if(!piece)return;

   let value=values[piece.type];

   const center=7-Math.abs(3.5-x)-Math.abs(3.5-y);

   if(piece.type==="n"||piece.type==="b"){
    value+=center*6;
   }

   if(piece.type==="q")value+=center*2;

   if(piece.type==="p"){
    value+=(piece.color==="w"?6-y:y-1)*8;
    value+=center*2;
   }

   score+=piece.color==="w"?value:-value;
  });
 });

 return score;
}

function botMove(){
 const position=new Chess(game.fen());

 const moves=position.moves({
  verbose:true,
  legal:true
 });

 if(!moves.length)return null;

 const random=()=>moves[
  Math.floor(Math.random()*moves.length)
 ];

 const mistakes=[1,.55,.25,.10,.025,0];

 if(Math.random()<mistakes[difficulty-1]){
  return random();
 }

 const maxDepth=[1,1,2,2,3,4][difficulty-1];

 const budget=[40,100,180,330,600,1000][difficulty-1];

 const end=performance.now()+budget;
 const color=position.turn();
 const sign=color==="w"?1:-1;

 function ordered(list){
  return list.sort((a,b)=>
   (values[b.captured]||0)-
   (values[a.captured]||0)
  );
 }

 function search(depth,alpha,beta){
  if(performance.now()>end){
   throw new Error("timeout");
  }

  if(depth===0)return evaluate(position)*sign;

  const available=ordered(
   position.moves({verbose:true,legal:true})
  );

  if(!available.length){
   if(!position.in_check())return 0;

   return position.turn()===color?
    -100000-depth:100000+depth;
  }

  const maximize=position.turn()===color;

  let best=maximize?-Infinity:Infinity;

  for(const move of available){
   position.move(move);

   let score;

   try{
    score=search(depth-1,alpha,beta);
   }finally{
    position.undo();
   }

   if(maximize){
    best=Math.max(best,score);
    alpha=Math.max(alpha,best);
   }else{
    best=Math.min(best,score);
    beta=Math.min(beta,best);
   }

   if(beta<=alpha)break;
  }

  return best;
 }

 let best=random();

 for(let depth=1;depth<=maxDepth;depth++){
  let candidate=best;
  let highest=-Infinity;

  try{
   for(const move of ordered([...moves])){
    if(performance.now()>end){
     throw new Error("timeout");
    }

    position.move(move);

    let score;

    try{
     score=position.in_checkmate()?
      100000:search(depth-1,-Infinity,Infinity);
    }finally{
     position.undo();
    }

    score+=Math.random()*(7-difficulty);

    if(score>highest){
     highest=score;
     candidate=move;
    }
   }

   best=candidate;

  }catch{
   break;
  }
 }

 return best;
}

function scheduleBot(){
 clearTimeout(botTimer);

 if(!active||mode!=="bot"||
    game.turn()===myColor)return;

 const id=gameId;

 botTimer=setTimeout(()=>{
  if(!active||gameId!==id||
     mode!=="bot"||game.turn()===myColor)return;

  const move=botMove();

  if(move&&active&&gameId===id){
   makeMove(move);
  }
 },350+Math.random()*350);
}

// ==========================================
// ИНТЕРАКТИВНОЕ ОБУЧЕНИЕ
// ==========================================

const lessons=[
 {
  piece:"♙",type:"p",name:"Пешка",x:3,y:6,
  description:
   "Пешка ходит вперёд на одну клетку. Со стартовой "+
   "позиции она может пройти две клетки. Бьёт пешка "+
   "по диагонали вперёд. Дойдя до края доски, "+
   "она превращается в другую фигуру.",
  tip:"Передвинь пешку вперёд на одну или две клетки."
 },
 {
  piece:"♖",type:"r",name:"Ладья",x:3,y:4,
  description:
   "Ладья ходит по горизонтали и вертикали "+
   "на любое количество свободных клеток. "+
   "Перепрыгивать другие фигуры нельзя.",
  tip:"Передвинь ладью по прямой."
 },
 {
  piece:"♗",type:"b",name:"Слон",x:3,y:4,
  description:
   "Слон передвигается по диагонали. Он всегда "+
   "остаётся на клетках одного цвета.",
  tip:"Сделай ход слоном по диагонали."
 },
 {
  piece:"♘",type:"n",name:"Конь",x:3,y:4,
  description:
   "Конь ходит буквой «Г»: две клетки в одном "+
   "направлении и одну в перпендикулярном. "+
   "Он может перепрыгивать другие фигуры.",
  tip:"Передвинь коня буквой «Г»."
 },
 {
  piece:"♕",type:"q",name:"Ферзь",x:3,y:4,
  description:
   "Ферзь объединяет возможности ладьи и слона. "+
   "Он передвигается по прямой и по диагонали "+
   "на любое количество свободных клеток.",
  tip:"Выбери любую подсвеченную клетку."
 },
 {
  piece:"♔",type:"k",name:"Король",x:3,y:4,
  description:
   "Король обычно ходит на одну клетку в любом "+
   "направлении. Нельзя ставить короля под удар. "+
   "Если королю объявлен шах и защититься "+
   "невозможно — это мат.",
  tip:"Передвинь короля на соседнюю клетку."
 }
];

let lessonIndex=0;
let lessonDone=false;

function correctLessonMove(type,dx,dy){
 const x=Math.abs(dx);
 const y=Math.abs(dy);

 if(!x&&!y)return false;

 switch(type){
  case "p":return dx===0&&(dy===-1||dy===-2);
  case "r":return dx===0||dy===0;
  case "b":return x===y;
  case "n":return x*y===2;
  case "q":return dx===0||dy===0||x===y;
  case "k":return Math.max(x,y)===1;
 }
}

function startLesson(){
 const lesson=lessons[lessonIndex];

 lessonDone=false;

 $("lessonNumber").textContent=
  `УРОК ${lessonIndex+1} ИЗ ${lessons.length}`;

 $("lessonProgress").style.width=
  `${lessonIndex/lessons.length*100}%`;

 $("lessonTitle").textContent=lesson.name;
 $("lessonPiece").textContent=lesson.piece;
 $("lessonDescription").textContent=lesson.description;
 $("lessonTip").textContent="💡 "+lesson.tip;

 $("nextLesson").disabled=true;

 $("nextLesson").textContent=
  lessonIndex===lessons.length-1?
  "🐣 Сыграть с Птенцом":
  "Следующий урок →";

 const board=$("lessonBoard");
 board.replaceChildren();

 for(let y=0;y<8;y++){
  for(let x=0;x<8;x++){
   const cell=el(
    "button",
    "square "+((x+y)%2?"dark":"light")
   );

   const source=x===lesson.x&&y===lesson.y;

   const valid=correctLessonMove(
    lesson.type,
    x-lesson.x,
    y-lesson.y
   );

   if(source){
    cell.classList.add("selected");
    addPiece(cell,lesson.type,"w");
   }

   if(valid)cell.classList.add("target");

   cell.onclick=()=>{
    if(lessonDone||source)return;

    if(!valid){
     $("lessonTip").textContent=
      "Попробуй ещё раз! Выбери клетку с зелёной точкой.";

     sound(170,.15);
     return;
    }

    lessonDone=true;

    board.querySelectorAll(".square").forEach(c=>{
     c.classList.remove("selected","target");
     c.replaceChildren();
    });

    addPiece(cell,lesson.type,"w");
    cell.classList.add("correct");

    $("lessonTip").textContent=lessonIndex===5?
     "🏆 Все фигуры изучены! Пора сыграть первую партию!":
     "✅ Молодец! Ты сделал правильный ход.";

    $("lessonProgress").style.width=
     `${(lessonIndex+1)/lessons.length*100}%`;

    $("nextLesson").disabled=false;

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

 if(lessonIndex<lessons.length-1){
  lessonIndex++;
  startLesson();
  return;
 }

 if(typeof Chess==="undefined"){
  $("lessonTip").textContent=
   "Не загрузились шахматные правила. Проверь интернет.";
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

 names={w:nickname,b:"🐣 Птенец"};

 newGame();

 toast("Тренировочная партия! Ты играешь белыми.");
};

// ==========================================
// ОНЛАЙН-ИГРА И НАБЛЮДЕНИЕ
// ==========================================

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
 onlineStarted=false;
 pendingMove=false;

 for(const viewer of spectators){
  try{viewer.close()}catch{}
 }

 spectators.clear();

 try{oldConnection?.close()}catch{}
 try{oldPeer?.destroy()}catch{}

 isHost=false;
 publicRoom=false;
 roomCode="";
}

function networkError(message){
 const watching=mode==="watch";

 closeNetwork();

 if(watching){
  $("watchError").textContent=message;
  return;
 }

 $("waiting").hidden=true;
 $("onlineOptions").hidden=false;
 $("networkError").textContent=message;
}

function disconnected(){
 if(onlineStarted&&game){
  if(active){
   clocks=currentClocks();
   active=false;

   result={
    interrupted:true,
    reason:"Соединение потеряно. Партия прервана."
   };
  }

  closeNetwork();

  render();

  $("rematch").hidden=true;
 }else{
  networkError("Соединение разорвано. Попробуй ещё раз.");
 }
}

$("onlineCard").onclick=()=>{
 if(typeof Peer==="undefined"||typeof Chess==="undefined"){
  toast("Не удалось загрузить библиотеки. Проверь интернет.",true);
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

function prepareOnline(host){
 closeNetwork();

 isHost=host;
 mode="online";
 game=null;

 $("networkError").textContent="";
 $("waiting").hidden=false;
 $("onlineOptions").hidden=true;
 $("copyCode").hidden=!host;
 $("roomCode").textContent="••••••••";

 $("waitingText").textContent=host?
  "Создаём комнату...":"Подключаемся к другу...";
}

function monitorPeer(p,session){
 p.on("error",error=>{
  if(session!==networkSession)return;

  const messages={
   "peer-unavailable":"Комната не найдена.",
   "unavailable-id":"Код занят. Создай другую комнату.",
   "network":"Ошибка сети. Проверь интернет.",
   "server-error":"Сервис соединения недоступен.",
   "browser-incompatible":"Открой игру через Chrome или Edge."
  };

  if(onlineStarted){
   if(!connection?.open)disconnected();
  }else{
   networkError(
    messages[error.type]||"Ошибка соединения."
   );
  }
 });
}

function snapshot(){
 return {
  type:"state",
  gameId,
  fen:game.fen(),
  history:historyMoves,
  last:lastMove,
  names,
  minutes,
  clocks:currentClocks(),
  result,
  hostColor:myColor
 };
}

function sendState(){
 if(!isHost||!game)return;

 const state=snapshot();

 send(state);

 for(const viewer of spectators){
  safeSend(viewer,state);
 }
}

function receiveState(data){
 if(isHost||typeof data.fen!=="string")return;

 if(!data.names||!data.clocks||
    !Array.isArray(data.history)||
    data.history.length>5000)return;

 const fresh=!onlineStarted||gameId!==data.gameId;

 const next=new Chess();

 // Восстанавливаем партию по законным ходам.
 // Это сохраняет историю рокировок и повторений.
 for(const notation of data.history){
  if(typeof notation!=="string"||
     notation.length>15||
     !next.move(notation)){
   return;
  }
 }

 if(next.fen()!==data.fen)return;

 if(!fresh){
  if(data.history.length<historyMoves.length)return;

  for(let i=0;i<historyMoves.length;i++){
   if(data.history[i]!==historyMoves[i])return;
  }
 }

 const wasActive=active;
 const oldCount=historyMoves.length;

 if(fresh){
  gameId=data.gameId;

  myColor=mode==="watch"?
   "w":opposite(data.hostColor);

  flipped=myColor==="b";

  drawPending=false;
  rematchPending=false;
 }

 clearTimeout(connectionTimer);

 onlineStarted=true;
 pendingMove=false;

 game=next;
 minutes=Number(data.minutes)||0;

 names={
  w:String(data.names.w||"Белые").slice(0,30),
  b:String(data.names.b||"Чёрные").slice(0,30)
 };

 clocks={
  w:Number(data.clocks.w)||0,
  b:Number(data.clocks.b)||0
 };

 clockStart=Date.now();

 lastMove=data.last;
 historyMoves=game.history();
 result=data.result||null;

 active=!result;
 selected=null;

 if(!fresh&&historyMoves.length>oldCount){
  sound(game.in_check()?220:490);
 }

 if(result&&(fresh||wasActive)&&mode!=="watch"){
  record(result.winner);
 }

 if($("onlineDialog").open){
  $("onlineDialog").close();
 }

 if($("liveDialog").open){
  $("liveDialog").close();
 }

 if(result&&$("promotionDialog").open){
  $("promotionDialog").close();
 }

 $("home").hidden=true;
 $("gameScreen").hidden=false;

 render();
}

function handleData(data){
 if(!data||typeof data!=="object")return;

 if(data.type==="hello"&&isHost&&!onlineStarted){

  const otherName=String(
   data.name||"Друг"
  ).slice(0,20);

  myColor=Math.random()<.5?"w":"b";

  names={
   [myColor]:nickname,
   [opposite(myColor)]:otherName
  };

  onlineStarted=true;
  clearTimeout(connectionTimer);

  $("onlineDialog").close();

  newGame();
  return;
 }

 if(data.type==="state"&&!isHost){
  receiveState(data);
  return;
 }

 if(data.type==="rejected"){
  networkError(
   "Комната недоступна или закрыта для наблюдения."
  );
  return;
 }

 if(!onlineStarted||!game||data.gameId!==gameId)return;

 if(data.type==="clock"&&!isHost&&active){

  clocks={
   w:Number(data.w)||0,
   b:Number(data.b)||0
  };

  clockStart=Date.now();
  return;
 }

 if(mode==="watch")return;

 if(data.type==="move"&&isHost&&active){

  if(game.turn()===myColor||
     data.ply!==historyMoves.length){
   sendState();
   return;
  }

  // Повторная проверка сетевого хода
  // непосредственно на стороне создателя комнаты.

  if(!findLegalMove(data.data)){
   send({
    type:"illegal",
    gameId
   });

   sendState();
   return;
  }

  makeMove(data.data);
 }

 if(data.type==="illegal"&&!isHost){
  pendingMove=false;

  invalidMove(
   "Ход отклонён: необходимо соблюдать правила шахмат."
  );
 }

 if(data.type==="resign"&&isHost&&active){
  finish(myColor,"Соперник сдался");
 }

 if(data.type==="drawOffer"&&active){
  const yes=confirm(
   "Соперник предлагает ничью. Согласиться?"
  );

  send({type:"drawAnswer",yes,gameId});

  if(yes&&isHost){
   finish(null,"По соглашению");
  }
 }

 if(data.type==="drawAnswer"&&drawPending&&active){

  drawPending=false;

  if(data.yes){
   if(isHost)finish(null,"По соглашению");
  }else{
   toast("Соперник отклонил ничью.");
   render();
  }
 }

 if(data.type==="rematchOffer"&&!active){
  const yes=confirm(
   "Соперник предлагает реванш. Принять?"
  );

  send({type:"rematchAnswer",yes,gameId});

  if(yes&&isHost)restartMatch();
 }

 if(data.type==="rematchAnswer"&&
    rematchPending&&!active){

  rematchPending=false;

  if(data.yes&&isHost){
   restartMatch();
  }else if(!data.yes){
   toast("Соперник отказался от реванша.");
   render();
  }
 }
}

function bindConnection(c,session){
 connection=c;

 c.on("open",()=>{
  if(session!==networkSession)return;

  if(!isHost&&mode!=="watch"){
   send({type:"hello",name:nickname});
  }
 });

 c.on("data",data=>{
  if(session!==networkSession)return;

  try{
   handleData(data);
  }catch{
   toast("Ошибка получения данных.",true);
  }
 });

 c.on("close",()=>{
  if(session===networkSession)disconnected();
 });

 c.on("error",()=>{
  if(session===networkSession)disconnected();
 });
}

function bindSpectator(c,session){
 c.on("open",()=>{
  if(session!==networkSession)return;

  if(!publicRoom||!active||
     !onlineStarted||spectators.size>=12){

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

 c.on("error",()=>{
  spectators.delete(c);
 });

 // От зрителей игровые команды не принимаются.
}

$("createRoom").onclick=()=>{
 prepareOnline(true);

 minutes=Number($("onlineTime").value);
 publicRoom=$("publicRoom").checked;

 roomCode=randomCode();

 const session=networkSession;

 try{
  peer=new Peer(
   "cm21-game-"+roomCode,
   {debug:0}
  );
 }catch{
  networkError("Браузер не разрешает соединение.");
  return;
 }

 monitorPeer(peer,session);

 peer.on("open",()=>{
  if(session!==networkSession)return;

  $("roomCode").textContent=roomCode;

  $("waitingText").textContent=
   "Комната создана! Ожидаем друга...";
 });

 peer.on("connection",c=>{
  if(session!==networkSession){
   c.close();
   return;
  }

  if(c.metadata?.role==="watch"){
   bindSpectator(c,session);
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
  toast("Не удалось подключиться к PeerJS.",true);
  return;
 }

 if(watching){
  closeNetwork();

  mode="watch";
  game=null;

  $("watchError").textContent=
   "Подключаемся к партии...";
 }else{
  prepareOnline(false);
  $("roomCode").textContent=code;
 }

 roomCode=code;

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

  const c=peer.connect("cm21-game-"+code,{
   reliable:true,
   metadata:{
    role:watching?"watch":"player"
   }
  });

  bindConnection(c,session);
 });

 connectionTimer=setTimeout(()=>{
  if(session===networkSession&&!onlineStarted){
   networkError(
    "Не удалось подключиться. Проверь код и сеть."
   );
  }
 },25000);
}

$("joinRoom").onclick=()=>{
 connectRoom(
  $("joinCode").value.trim().toUpperCase(),
  false
 );
};

$("copyCode").onclick=async()=>{
 if(!roomCode)return;

 try{
  await navigator.clipboard.writeText(roomCode);

  $("waitingText").textContent=
   "Код скопирован! Отправь его другу.";

 }catch{
  prompt("Скопируй код комнаты:",roomCode);
 }
};

setInterval(()=>{
 if(mode==="online"&&isHost&&active&&connection?.open){

  const t=currentClocks();

  const packet={
   type:"clock",
   gameId,
   w:t.w,
   b:t.b
  };

  send(packet);

  for(const viewer of spectators){
   safeSend(viewer,packet);
  }
 }
},2000);

// ==========================================
// ОТКРЫТЫЕ ИГРЫ
// Экспериментальный временный каталог PeerJS
// ==========================================

const DIRECTORY_ID="chessmaster-ru-v21-lobby-7319";

let directoryPeer=null;
let directoryConnection=null;
let directoryLeader=null;
let directoryConnecting=false;
let directoryReady=false;
let directoryGeneration=0;
let directoryRetry=null;

const directoryClients=new Set();
const registeredGames=new Map();

function directoryMessage(text){
 $("directoryStatus").textContent=text;
}

function stopDirectory(){
 directoryGeneration++;

 clearTimeout(directoryRetry);

 for(const c of directoryClients){
  try{c.close()}catch{}
 }

 directoryClients.clear();
 registeredGames.clear();

 try{directoryConnection?.close()}catch{}
 try{directoryPeer?.destroy()}catch{}
 try{directoryLeader?.destroy()}catch{}

 directoryPeer=null;
 directoryConnection=null;
 directoryLeader=null;
 directoryReady=false;
 directoryConnecting=false;
}

function broadcastDirectory(){
 const now=Date.now();

 for(const [client,entry] of registeredGames){
  if(!client.open||now-entry.updated>35000){
   registeredGames.delete(client);
  }
 }

 const games=[...registeredGames.values()]
  .map(item=>item.game)
  .slice(0,100);

 for(const client of directoryClients){
  safeSend(client,{type:"list",games});
 }
}

function handleDirectoryClient(c){
 let lastPublish=0;
 let lastRequest=0;

 c.on("open",()=>{
  if(directoryClients.size>=100){
   c.close();
   return;
  }

  directoryClients.add(c);
  broadcastDirectory();
 });

 c.on("data",data=>{
  if(!data||typeof data!=="object")return;

  const now=Date.now();

  if(now-lastRequest<250)return;
  lastRequest=now;

  if(data.type==="remove"){
   registeredGames.delete(c);
   broadcastDirectory();
   return;
  }

  if(data.type==="list"){
   broadcastDirectory();
   return;
  }

  if(data.type!=="publish")return;

  const g=data.game;

  if(!g||!/^[A-Z2-9]{8}$/.test(g.code))return;

  if(now-lastPublish<500)return;
  lastPublish=now;

  registeredGames.set(c,{
   updated:now,

   game:{
    code:g.code,
    white:String(g.white||"Белые").slice(0,20),
    black:String(g.black||"Чёрные").slice(0,20),
    minutes:Number(g.minutes)||0,
    moves:Math.max(0,Number(g.moves)||0),
    viewers:Math.max(0,Number(g.viewers)||0)
   }
  });

  broadcastDirectory();
 });

 c.on("close",()=>{
  directoryClients.delete(c);
  registeredGames.delete(c);
  broadcastDirectory();
 });

 c.on("error",()=>{
  directoryClients.delete(c);
  registeredGames.delete(c);
 });
}

function electDirectoryLeader(){
 if(directoryLeader||typeof Peer==="undefined")return;

 const generation=directoryGeneration;

 try{
  const candidate=new Peer(DIRECTORY_ID,{debug:0});

  directoryLeader=candidate;

  candidate.on("connection",handleDirectoryClient);

  candidate.on("open",()=>{
   if(generation!==directoryGeneration)return;

   directoryMessage("Каталог подключается...");

   setTimeout(ensureDirectory,300);
  });

  candidate.on("error",()=>{
   if(directoryLeader===candidate){
    directoryLeader=null;
   }

   try{candidate.destroy()}catch{}
  });

 }catch{
  directoryLeader=null;
 }
}

function scheduleDirectoryRetry(){
 clearTimeout(directoryRetry);

 if(!accountId)return;

 directoryRetry=setTimeout(()=>{
  ensureDirectory();
 },2500+Math.random()*2000);
}

function ensureDirectory(){
 if(!accountId||directoryConnecting||
    directoryConnection?.open)return;

 if(typeof Peer==="undefined"){
  directoryMessage("Сервис открытых игр недоступен.");
  return;
 }

 directoryConnecting=true;

 const generation=directoryGeneration;

 try{directoryPeer?.destroy()}catch{}

 let client;

 try{
  client=new Peer({debug:0});
  directoryPeer=client;
 }catch{
  directoryConnecting=false;
  return;
 }

 function failed(){
  if(generation!==directoryGeneration||
     directoryPeer!==client)return;

  directoryReady=false;
  directoryConnecting=false;

  directoryMessage(
   "Поиск каталога... Можно наблюдать по коду."
  );

  scheduleDirectoryRetry();
 }

 client.on("open",()=>{
  if(generation!==directoryGeneration)return;

  const c=client.connect(DIRECTORY_ID,{
   reliable:true
  });

  directoryConnection=c;

  c.on("open",()=>{
   if(generation!==directoryGeneration)return;

   directoryReady=true;
   directoryConnecting=false;

   directoryMessage("● Каталог подключён");

   if(isHost&&publicRoom&&active){
    publishGame();
   }else{
    safeSend(c,{type:"list"});
   }
  });

  c.on("data",data=>{
   if(generation!==directoryGeneration)return;

   if(data?.type==="list"&&Array.isArray(data.games)){
    renderLiveGames(data.games);
   }
  });

  c.on("close",failed);
  c.on("error",failed);

  setTimeout(()=>{
   if(directoryPeer===client&&!c.open){
    failed();
   }
  },12000);
 });

 client.on("error",error=>{
  if(generation!==directoryGeneration||
     directoryPeer!==client)return;

  if(error.type==="peer-unavailable"){
   electDirectoryLeader();
  }

  failed();
 });
}

function publishGame(){
 if(!isHost||!publicRoom||!active||
    mode!=="online"||!onlineStarted)return;

 if(!directoryReady){
  ensureDirectory();
  return;
 }

 safeSend(directoryConnection,{
  type:"publish",

  game:{
   code:roomCode,
   white:names.w,
   black:names.b,
   minutes,
   moves:historyMoves.length,
   viewers:spectators.size
  }
 });
}

function unpublishGame(){
 if(isHost&&directoryConnection?.open){
  safeSend(directoryConnection,{type:"remove"});
 }
}

function renderLiveGames(games){
 const area=$("liveGames");
 area.replaceChildren();

 const valid=games.filter(g=>
  g&&typeof g.code==="string"&&
  /^[A-Z2-9]{8}$/.test(g.code)
 );

 if(!valid.length){
  area.append(
   el(
    "p",
    "empty",
    "Сейчас нет доступных открытых партий. Начни игру с другом!"
   )
  );

  return;
 }

 for(const gameInfo of valid.slice(0,100)){

  const row=el("div","live-game");
  const info=el("div");

  const title=el(
   "strong","",
   `♔ ${String(gameInfo.white).slice(0,20)} VS `+
   `♚ ${String(gameInfo.black).slice(0,20)}`
  );

  const details=el(
   "p","",
   `🔴 LIVE · ${Number(gameInfo.minutes)||"∞"} мин · `+
   `Ход №${Math.floor((Number(gameInfo.moves)||0)/2)+1}`+
   ` · 👁 ${Number(gameInfo.viewers)||0}`
  );

  const button=el(
   "button","primary","👁 Смотреть"
  );

  button.onclick=()=>{
   connectRoom(gameInfo.code,true);
  };

  info.append(title,details);
  row.append(info,button);
  area.append(row);
 }
}

$("liveCard").onclick=()=>{
 if(typeof Chess==="undefined"||
    typeof Peer==="undefined"){
  toast("Для открытых игр нужен интернет.",true);
  return;
 }

 $("watchError").textContent="";
 $("watchCode").value="";

 $("liveDialog").showModal();

 if(!directoryReady){
  $("liveGames").replaceChildren();

  directoryMessage("Подключаемся к общему каталогу...");
  ensureDirectory();

 }else{
  safeSend(directoryConnection,{type:"list"});
 }
};

$("refreshLive").onclick=()=>{
 if(directoryReady){
  safeSend(directoryConnection,{type:"list"});
 }else{
  ensureDirectory();
 }
};

$("watchByCode").onclick=()=>{
 connectRoom(
  $("watchCode").value.trim().toUpperCase(),
  true
 );
};

$("liveDialog").onclose=()=>{
 if(mode==="watch"&&!onlineStarted&&peer){
  closeNetwork();
 }
};

setInterval(()=>{
 if(directoryLeader?.open){
  broadcastDirectory();
 }

 if(isHost&&publicRoom&&active){
  publishGame();
 }
},10000);

window.addEventListener("beforeunload",()=>{
 unpublishGame();
});

if(typeof Chess==="undefined"){
 $("authError").textContent=
  "Шахматная библиотека не загрузилась. Проверь интернет.";
}

</script>
</body>
</html>
