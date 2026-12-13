# ches
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>SUKUNA.chess</title>
<style>
:root{--red:#e01a2b;--red2:#ff2d55;--gold:#e8b544;--line:#232a2c;--txt:#ece6dc;
--dim:#8b938f;--lt:#e9d8b8;--dk:#6f4a3c}
*{box-sizing:border-box}
html,body{margin:0;min-height:100%}
body{background:radial-gradient(900px 520px at 20% -10%,#2a0a10,#07080a 70%),#07080a;
color:var(--txt);font:14px/1.45 system-ui,"Segoe UI",Roboto,Arial,sans-serif;
-webkit-tap-highlight-color:transparent}
button{font:inherit;color:inherit;cursor:pointer}
.top{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;
padding:10px 14px;border-bottom:1px solid var(--line);position:sticky;top:0;z-index:40;
background:#0a0b0ce6;backdrop-filter:blur(8px)}
.brand{font-family:Impact,"Arial Black",sans-serif;font-size:clamp(19px,4.4vw,30px);
letter-spacing:1.4px;color:var(--red);text-transform:uppercase;white-space:nowrap;
text-shadow:0 0 10px #ff2d5580,0 0 26px #ff2d5540}
.brand span{color:#f4e9dc;font-size:.7em;letter-spacing:0;text-shadow:none}
.hud{display:flex;align-items:center;gap:7px;flex-wrap:wrap;justify-content:flex-end}
.btn{border:1px solid #353c3d;background:#151a1b;border-radius:8px;padding:7px 11px;
font-size:12px;letter-spacing:.03em;transition:.15s}
.btn:hover{background:#1e2628;border-color:#59615f}
.btn.gold{border-color:#6b5420;color:var(--gold)}
.btn.danger{border-color:#7a2020;color:#ffb4a6}
.chip{display:flex;align-items:center;gap:8px;padding:4px 10px;border:1px solid var(--line);
border-radius:999px;background:#0d1011;max-width:250px}
.chip:hover{border-color:var(--red2)}
.cava{width:26px;height:26px;border-radius:50%;display:grid;place-items:center;font-size:16px;
background:#141a1b center/cover;overflow:hidden}
.cmeta{display:flex;flex-direction:column;line-height:1.15;min-width:0;text-align:left}
.cmeta b{font-size:12px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.cmeta small{font-size:10px;color:var(--dim)}
.cmedal{font-size:16px}
main{max-width:1180px;margin:0 auto;padding:14px 14px 44px}
.view{display:none}.view.on{display:block}
h2{font-family:Impact,"Arial Black",sans-serif;font-size:14px;letter-spacing:1.4px;
text-transform:uppercase;color:#c9d1cc;margin:18px 0 8px}
.hero{position:relative;border:1px solid var(--line);border-radius:14px;min-height:200px;
display:flex;align-items:flex-end;padding:14px;overflow:hidden;
background:radial-gradient(circle at 50% 30%,#3a0a10,#08090a 72%) center/cover;
box-shadow:0 20px 50px #000a}
.heroMask{position:absolute;inset:0;background:linear-gradient(180deg,#07080a22,#07080ae0 78%)}
.heroBody{position:relative;display:flex;align-items:center;gap:12px;z-index:2}
.hava{width:62px;height:62px;border-radius:14px;display:grid;place-items:center;font-size:34px;
background:#0b0e0fd0 center/cover;border:1px solid var(--red2);overflow:hidden}
.hnick{font-family:Impact,"Arial Black",sans-serif;font-size:clamp(17px,4vw,25px);letter-spacing:1px}
.hsub{font-size:12px;color:#c9bfae}
.modes{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:10px}
.mode{text-align:left;padding:13px;border-radius:12px;border:1px solid var(--line);
background:linear-gradient(160deg,#12181a,#0b0e0f);transition:.16s}
.mode:hover{border-color:var(--red2);transform:translateY(-2px);box-shadow:0 10px 26px #0008}
.mode b{display:block;font-size:14px;margin-bottom:3px}
.mode span{font-size:11.5px;color:var(--dim)}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:14px}
@media(max-width:760px){.cols{grid-template-columns:1fr}}
.panel{border:1px solid var(--line);border-radius:12px;background:#0c1011;padding:12px}
.pt{font-family:Impact,"Arial Black",sans-serif;letter-spacing:1px;text-transform:uppercase;
font-size:12px;color:#aab4ae;margin-bottom:8px}
.list{display:flex;flex-direction:column;gap:6px;max-height:280px;overflow:auto}
.it{display:flex;align-items:center;gap:8px;padding:7px 8px;border-radius:8px;
background:#101617;border:1px solid #1f2625;font-size:12.5px}
.it .ia{font-size:17px;width:22px;text-align:center}
.it .im{flex:1;min-width:0}
.it .im b{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.it .im small{color:var(--dim);font-size:10.5px}
.it .ie{color:var(--gold);font-variant-numeric:tabular-nums}
.dotOn{display:inline-block;width:7px;height:7px;border-radius:50%;background:#4ade80;
box-shadow:0 0 8px #4ade80;margin-right:5px;vertical-align:middle}
.row{display:flex;gap:6px}
.row.wrap{flex-wrap:wrap}
.in{flex:1;min-width:0;background:#0a0e0f;border:1px solid #343b3a;border-radius:8px;
color:var(--txt);padding:8px 10px;font-size:12.5px;font-family:inherit}
.in:focus{outline:none;border-color:var(--red2)}
.hint{font-size:10.5px;color:#6f7a74;margin-top:8px;line-height:1.4}
.game{display:grid;grid-template-columns:1fr 320px;gap:16px;align-items:start}
@media(max-width:880px){.game{grid-template-columns:1fr}}
.bwrap{position:relative;display:flex;justify-content:center}
.board{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));
grid-template-rows:repeat(8,minmax(0,1fr));width:min(92vw,560px);aspect-ratio:1/1;
border:2px solid #3a1a20;border-radius:10px;overflow:hidden;
box-shadow:0 0 40px #ff2d5526,0 20px 50px #000b}
.sq{position:relative;display:flex;align-items:center;justify-content:center;
min-width:0;min-height:0;overflow:hidden}
.sq.lt{background:var(--lt)}
.sq.dk{background:var(--dk)}
.sq.last{box-shadow:inset 0 0 0 3px #ffce5a99}
.sq.sel{box-shadow:inset 0 0 0 3px #35d2ff}
.sq.hint{box-shadow:inset 0 0 0 3px #6dff9b}
.pc{font-size:clamp(18px,7.2vmin,44px);line-height:1;user-select:none;pointer-events:none}
.pc.w{color:#fdfaf2;text-shadow:0 2px 3px #0007}
.pc.b{color:#14181a;text-shadow:0 1px 0 #ffffff30}
.dot{position:absolute;width:26%;height:26%;border-radius:50%;background:#16301f66}
.dot.cap{width:80%;height:80%;background:none;border:5px solid #c42b2b99;border-radius:50%}
.gp{position:absolute;inset:0;display:none;place-items:center;pointer-events:none;
background:radial-gradient(circle at 50% 45%,#000a,#0000 72%)}
.gp.on{display:grid}
.gpImg{width:min(62%,240px);aspect-ratio:1/1;border-radius:18px;object-fit:cover;
border:1px solid #ffffff22;box-shadow:0 0 40px #000c}
.gpFall{font-size:64px;line-height:1}
.diamond{position:absolute;top:11%;width:68px;height:68px;
clip-path:polygon(50% 0,100% 36%,50% 100%,0 36%);
background:linear-gradient(140deg,#e9feff,#5fd8f2 38%,#0b6f8a 70%,#e9feff);
animation:spinY 1.4s linear infinite;
filter:drop-shadow(0 0 14px #7fe9ff) drop-shadow(0 0 38px #2bb6d6)}
@keyframes spinY{from{transform:rotateY(0)}to{transform:rotateY(360deg)}}
.gpTxt{position:absolute;bottom:9%;font-family:Impact,"Arial Black",sans-serif;letter-spacing:2px;
font-size:clamp(12px,3.4vw,20px);color:#bff6ff;text-shadow:0 0 14px #2bb6d6;text-align:center;padding:0 8px}
.side{display:flex;flex-direction:column;gap:8px}
.pcard{display:flex;align-items:center;gap:8px;padding:8px;border:1px solid #202827;
border-radius:10px;background:#0d1112;font-size:12px}
.pcard .pa{width:30px;height:30px;border-radius:8px;display:grid;place-items:center;font-size:18px;
background:#141a1b center/cover;overflow:hidden}
.pcard b{display:block}
.pcard small{color:var(--dim);font-size:10.5px}
.status{padding:10px 12px;border-radius:10px;border:1px solid #4a1a20;background:#0f1416;
font-size:13px;min-height:42px}
.log{display:flex;flex-direction:column;gap:3px;max-height:190px;overflow:auto;font-size:11.5px;
padding:8px;border:1px solid #1d2423;border-radius:10px;background:#0a0d0e}
.log .L{color:#9aa5a0}.log .good{color:#7ef0b0}.log .bad{color:#ff9a8a}.log .norm{color:#cfc6b4}
.rt{width:100%;border-collapse:collapse;font-size:12.5px}
.rt th{text-align:left;font-size:10.5px;letter-spacing:.14em;text-transform:uppercase;
color:#7d8781;padding:6px 8px;border-bottom:1px solid var(--line)}
.rt td{padding:7px 8px;border-bottom:1px solid #161b1b}
.rt tr.me{background:#1b1214}
.rt .elo{color:var(--gold);font-variant-numeric:tabular-nums}
.modal{position:fixed;inset:0;z-index:90;display:none;place-items:center;padding:14px;
background:radial-gradient(circle at 50% 20%,#2a0a10cc,#040506f5)}
.modal.on{display:grid}
.mbox{width:min(96vw,560px);max-height:92vh;overflow:auto;border:1px solid #3a4241;border-radius:14px;
background:linear-gradient(180deg,#101618,#0a0d0e);padding:14px;display:flex;flex-direction:column;
gap:10px;box-shadow:0 30px 80px #000}
.mtop{display:flex;justify-content:space-between;align-items:center;gap:10px;
font-family:Impact,"Arial Black",sans-serif;letter-spacing:1.2px;text-transform:uppercase;color:var(--red2)}
.fl{font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:#8f998f;
display:flex;flex-direction:column;gap:6px}
.grid{display:grid;gap:6px}
.grid.av{grid-template-columns:repeat(8,1fr)}
.grid.voice{grid-template-columns:repeat(3,1fr)}
.grid.vid{grid-template-columns:repeat(2,1fr)}
.pick{border:1px solid #2a3130;background:#0d1213;border-radius:8px;padding:8px 6px;text-align:center;
font-size:16px;transition:.15s}
.pick:hover{border-color:#59615f}
.pick.on{border-color:var(--red2);box-shadow:0 0 16px #ff2d5540}
.pick small{display:block;font-size:9.5px;color:#9aa39d;margin-top:2px}
.pick b{display:block;font-size:12px}
.pick i{font-style:normal;font-size:10px;color:#8d978f}
.up{display:flex;align-items:center;gap:6px;flex-wrap:wrap}
.up input[type=file]{display:none}
.up label{border:1px dashed #4a5352;border-radius:8px;padding:7px 11px;font-size:11.5px;
color:#b9c2bb;cursor:pointer}
.up label:hover{border-color:var(--red2);color:#fff}
.rkStage{position:relative;height:280px;display:grid;place-items:center;overflow:hidden}
.rkOld{position:absolute;display:flex;flex-direction:column;align-items:center;gap:4px;font-size:64px;
transition:.4s}
.rkOld .rn{font-size:11px;letter-spacing:.1em;text-transform:uppercase;color:#c8cfc9}
.rkOld.shake{animation:shk .15s linear 4}
@keyframes shk{0%{transform:translate(0,0) rotate(0)}25%{transform:translate(-5px,2px) rotate(-4deg)}
50%{transform:translate(5px,-2px) rotate(4deg)}75%{transform:translate(-3px,1px) rotate(-2deg)}
100%{transform:translate(0,0)}}
.rkOld.gone{opacity:0;transform:scale(1.6);filter:blur(6px)}
.rkShards{position:absolute;inset:0;pointer-events:none}
.shard{position:absolute;left:50%;top:45%;width:9px;height:9px;border-radius:2px;
animation:fly .85s cubic-bezier(.2,.7,.3,1) forwards}
@keyframes fly{from{transform:translate(-50%,-50%) rotate(0);opacity:1}
to{transform:translate(calc(-50% + var(--x) * 180px),calc(-50% + var(--y) * 160px)) rotate(var(--r)) scale(.2);opacity:0}}
.rkBox{position:absolute;bottom:-240px;width:min(90%,340px);padding:14px;border-radius:14px;
background:linear-gradient(180deg,#161d1f,#0b0e0f);border:1px solid var(--gold);text-align:center;
transition:bottom .55s cubic-bezier(.2,1.5,.4,1);box-shadow:0 0 40px #e8b54444}
.rkBox.in{bottom:14px}
.rkBox .rm{font-size:56px;line-height:1}
.rkBox .rn{font-family:Impact,"Arial Black",sans-serif;letter-spacing:1px;font-size:17px;margin-top:6px}
.rkBox .rs{font-size:10px;letter-spacing:.14em;text-transform:uppercase;color:#8f998f;margin-top:2px}
.toast{position:fixed;left:50%;bottom:22px;transform:translateX(-50%) translateY(20px);
background:#151b1c;border:1px solid var(--red2);padding:10px 16px;border-radius:10px;
font-size:12.5px;opacity:0;transition:.25s;z-index:130;pointer-events:none;max-width:90vw;text-align:center}
.toast.on{opacity:1;transform:translateX(-50%)}
#videoBox{position:fixed;inset:0;z-index:140;display:none;background:#000;place-items:center}
#videoBox.on{display:grid}
#videoBox video{width:100%;height:100%;object-fit:contain;background:#000}
#videoBox .vclose{position:absolute;top:12px;right:12px;z-index:2}
</style>
</head>
<body>

<header class="top">
  <div class="brand">SUKUNA<span>.chess</span></div>
  <div class="hud">
    <button class="chip" id="chip">
      <span class="cava" id="cava">🎴</span>
      <span class="cmeta"><b id="cnick">Игрок</b><small id="celo">500 · Серебро I</small></span>
      <span class="cmedal" id="cmedal">🥈</span>
    </button>
    <button class="btn" id="bMenu">Меню</button>
    <button class="btn" id="bRate">Рейтинг</button>
    <button class="btn" id="bSet">Настройки</button>
  </div>
</header>

<main>
  <section class="view on" id="vMenu">
    <div class="hero" id="hero">
      <div class="heroMask"></div>
      <div class="heroBody">
        <div class="hava" id="hava">🎴</div>
        <div>
          <div class="hnick" id="hnick">Игрок</div>
          <div class="hsub" id="hsub">—</div>
        </div>
      </div>
    </div>

    <h2>Режимы</h2>
    <div class="modes">
      <button class="mode" data-mode="study"><b>Учёба</b><span>оценка позиции, подсказки, откат</span></button>
      <button class="mode" data-mode="bot"><b>С ботом</b><span>бот отвечает через 4–5 секунд</span></button>
      <button class="mode" data-mode="offline"><b>Офлайн с друзьями</b><span>двое за одним экраном</span></button>
      <button class="mode" data-mode="multi"><b>Мультиплеер</b><span>вызов друга по ID</span></button>
    </div>

    <div class="cols">
      <div class="panel">
        <div class="pt">Боты</div>
        <div class="list" id="botList"></div>
      </div>
      <div class="panel">
        <div class="pt">Друзья</div>
        <div class="row" style="margin-bottom:8px">
          <input class="in" id="fid" inputmode="numeric" maxlength="6" placeholder="ID друга, 6 цифр">
          <button class="btn" id="fadd">Добавить</button>
        </div>
        <div class="list" id="friendList"></div>
        <div class="hint">Зелёная точка — друг открыл игру в другой вкладке этого браузера.</div>
      </div>
    </div>
  </section>

  <section class="view" id="vGame">
    <div class="game">
      <div class="bwrap">
        <div class="board" id="board"></div>
        <div class="gp" id="gp">
          <img class="gpImg" id="gpImg" alt="" style="display:none">
          <div class="gpFall" id="gpFall" style="display:none">💎</div>
          <div class="diamond"></div>
          <div class="gpTxt">BRILLIANT, BUT WHY?</div>
        </div>
      </div>
      <aside class="side">
        <div class="pcard" id="pTop"></div>
        <div class="pcard" id="pBot"></div>
        <div class="status" id="status">Ход белых</div>
        <div class="row wrap">
          <button class="btn" id="bHint">Подсказка</button>
          <button class="btn" id="bUndo">Откат</button>
          <button class="btn danger" id="bResign">Сдаться</button>
          <button class="btn" id="bMenu2">В меню</button>
        </div>
        <div class="log" id="log"></div>
      </aside>
    </div>
  </section>

  <section class="view" id="vRate">
    <h2>Мировой рейтинг</h2>
    <div class="panel">
      <table class="rt">
        <thead><tr><th>#</th><th>Игрок</th><th>Звание</th><th>ELO</th><th>W/L</th><th></th></tr></thead>
        <tbody id="rateBody"></tbody>
      </table>
    </div>
    <div class="hint">ELO считается по ожидаемой победе: за сильного соперника дают больше, за слабого меньше.</div>
  </section>
</main>

<div class="modal" id="mSet">
  <div class="mbox">
    <div class="mtop"><span>Настройки профиля</span><button class="btn" data-close>Закрыть</button></div>
    <label class="fl">Ник<input class="in" id="setNick" maxlength="14"></label>
    <div class="fl">Аватар<div class="grid av" id="setAva"></div></div>
    <div class="up">
      <input type="file" id="fAva" accept="image/*"><label for="fAva">＋ свой аватар</label>
      <input type="file" id="fBg" accept="image/*"><label for="fBg">＋ фон меню</label>
      <input type="file" id="fGif" accept="image/*"><label for="fGif">＋ гифка хода</label>
      <input type="file" id="fVid" accept="video/*"><label for="fVid">＋ видео-эдит</label>
    </div>
    <div class="fl">Голос комментатора (5 женских, 4 мужских)<div class="grid voice" id="setVoice"></div></div>
    <div class="fl">Эдиты победы<div class="list" id="vidList"></div></div>
    <div class="hint">ID: <b id="setId">—</b> · админ: <b id="setAdm">—</b> · файлы хранятся в этом браузере</div>
  </div>
</div>

<div class="modal" id="mRank">
  <div class="mbox">
    <div class="mtop"><span>Новое звание</span></div>
    <div class="rkStage">
      <div class="rkOld" id="rkOld"></div>
      <div class="rkShards" id="rkShards"></div>
      <div class="rkBox" id="rkBox">
        <div class="rm" id="rkNewM">🥇</div>
        <div class="rn" id="rkNewN">—</div>
        <div class="rs">медаль прошлого звания разбита</div>
      </div>
    </div>
    <button class="btn gold" id="rkOk">Забрать медаль</button>
  </div>
</div>

<div class="modal" id="mWin">
  <div class="mbox">
    <div class="mtop"><span>Победа! Выбери эдит</span></div>
    <div class="grid vid" id="winGrid"></div>
    <div class="up">
      <input type="file" id="fVid2" accept="video/*"><label for="fVid2">＋ загрузить видео</label>
    </div>
    <div class="hint">Видео любого размера проиграется на весь экран со звуком.</div>
  </div>
</div>

<div class="modal" id="mPromo">
  <div class="mbox" style="width:min(94vw,340px)">
    <div class="mtop"><span>Превращение</span></div>
    <div class="grid" style="grid-template-columns:repeat(4,1fr)" id="promoGrid"></div>
  </div>
</div>

<div id="videoBox">
  <button class="btn vclose" id="vClose">Закрыть</button>
  <video id="vPlay" controls playsinline></video>
</div>
<div class="toast" id="toast"></div>

<script>
(function(){
'use strict';

var $=function(s){return document.querySelector(s);};
var $$=function(s){return Array.prototype.slice.call(document.querySelectorAll(s));};
function el(t,c,h){var d=document.createElement(t);if(c)d.className=c;if(h!=null)d.innerHTML=h;return d;}
function esc(s){return String(s==null?'':s).replace(/[&<>"']/g,function(c){
  return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
var toastT=null;
function toast(t){var d=$('#toast');d.textContent=t;d.classList.add('on');
  clearTimeout(toastT);toastT=setTimeout(function(){d.classList.remove('on');},2400);}
function logAdd(t,kind){var b=$('#log');if(!b)return;
  b.appendChild(el('div','L '+(kind||''),esc(t)));
  while(b.children.length>140)b.removeChild(b.firstChild);
  b.scrollTop=b.scrollHeight;}

/* ================= данные ================= */
var KEY='sukuna.chess.v4';

var RANKS=[
 {n:'Серебро I',e:0,m:'🥈',c:'#b9c4c9'},
 {n:'Серебро II',e:200,m:'🥈',c:'#c6d0d4'},
 {n:'Серебро III',e:400,m:'🥈',c:'#d3dde1'},
 {n:'Серебро IV',e:600,m:'🥈',c:'#e0eaee'},
 {n:'Золотая звезда I',e:800,m:'🥇',c:'#e8c15a'},
 {n:'Золотая звезда II',e:1000,m:'🥇',c:'#efcb68'},
 {n:'Золотая звезда III',e:1200,m:'🥇',c:'#f3d472'},
 {n:'Мастер-хранитель',e:1450,m:'🎖️',c:'#9ad0ff'},
 {n:'Мастер-элита',e:1700,m:'🎖️',c:'#7fb8ff'},
 {n:'Великий мастер',e:1950,m:'🏅',c:'#b48cff'},
 {n:'Легендарный орёл',e:2200,m:'🦅',c:'#ff9f6a'},
 {n:'Верховный',e:2500,m:'👑',c:'#ff4d6d'},
 {n:'ГЛОБАЛ',e:2800,m:'💎',c:'#ff2d55'}
];
function rankIdx(e){var k=0;for(var i=0;i<RANKS.length;i++){if(e>=RANKS[i].e)k=i;}return k;}
function rankOf(e){return RANKS[rankIdx(e)];}

var BOTS=[
 {id:'rekan',name:'РЁКАН',elo:400,depth:1,ava:'🩸'},
 {id:'maska',name:'МАСКА',elo:700,depth:1,ava:'🎭'},
 {id:'ten',name:'ТЕНЬ',elo:1000,depth:2,ava:'🌑'},
 {id:'sensei',name:'СЭНСЭЙ',elo:1300,depth:2,ava:'🀄'},
 {id:'kaiju',name:'КАЙДЗЮ',elo:1600,depth:3,ava:'🐉'}
];

var AVAS=['🎴','🩸','👁️','🐉','🦊','💀','⚔️','🀄','🔥','🌑','❄️','🌸','🧿','🦅','💎','🥷'];

var VOICES=[
 {id:'anna',name:'Аня',g:'f',pitch:1.35,rate:1.05},
 {id:'kira',name:'Кира',g:'f',pitch:1.15,rate:1.10},
 {id:'luna',name:'Луна',g:'f',pitch:1.50,rate:0.95},
 {id:'mira',name:'Мира',g:'f',pitch:1.25,rate:0.90},
 {id:'sora',name:'Сора',g:'f',pitch:1.05,rate:1.15},
 {id:'ren',name:'Рен',g:'m',pitch:0.80,rate:1.00},
 {id:'kaito',name:'Кайто',g:'m',pitch:0.60,rate:0.95},
 {id:'gen',name:'Гэн',g:'m',pitch:0.45,rate:0.88},
 {id:'hidan',name:'Хидан',g:'m',pitch:0.55,rate:1.12}
];

function DEFP(){return {id:'',nick:'Игрок',ava:'🎴',elo:500,wins:0,losses:0,admin:false,
  voice:'anna',bg:'',gif:'',edits:[],created:Date.now()};}

var DB={seq:0,players:{},friends:[]};
var ME=DEFP();

function saveDB(){
  try{localStorage.setItem(KEY,JSON.stringify({DB:DB,ME:ME}));return true;}
  catch(e){toast('Память браузера переполнена');return false;}
}
function loadDB(){
  var raw=null;
  try{raw=localStorage.getItem(KEY);}catch(e){}
  if(raw){
    try{
      var d=JSON.parse(raw);
      if(d.DB)DB=Object.assign({seq:0,players:{},friends:[]},d.DB);
      if(d.ME)ME=Object.assign(DEFP(),d.ME);
    }catch(e){}
  }
  if(!ME.id)register();
  syncMe();
}
function register(){
  DB.seq=(DB.seq||0)+1;
  var id=String(DB.seq);
  while(id.length<6)id='0'+id;
  ME=Object.assign(DEFP(),{id:id,admin:DB.seq===1});
  DB.players[id]={id:id,nick:ME.nick,elo:500,wins:0,losses:0,admin:ME.admin,banned:false,ava:ME.ava};
  saveDB();
}
function syncMe(){
  DB.players[ME.id]=Object.assign({banned:false},DB.players[ME.id]||{},{
    id:ME.id,nick:ME.nick,elo:ME.elo,wins:ME.wins,losses:ME.losses,admin:ME.admin,ava:ME.ava});
  saveDB();
}

/* ================= файлы ================= */
var IDB={db:null,ok:false};
var MEDIA={urls:{}};
function idbOpen(){
  return new Promise(function(res,rej){
    if(!window.indexedDB)return rej('no');
    var r=indexedDB.open('sukuna-media',1);
    r.onupgradeneeded=function(){r.result.createObjectStore('files');};
    r.onsuccess=function(){IDB.db=r.result;IDB.ok=true;res();};
    r.onerror=function(){rej(r.error);};
  });
}
function idbPut(k,blob){
  return new Promise(function(res,rej){
    var tx=IDB.db.transaction('files','readwrite');
    tx.objectStore('files').put(blob,k);
    tx.oncomplete=function(){res(k);};
    tx.onerror=function(){rej(tx.error);};
  });
}
function idbGet(k){
  return new Promise(function(res){
    try{
      var tx=IDB.db.transaction('files','readonly');
      var q=tx.objectStore('files').get(k);
      q.onsuccess=function(){res(q.result||null);};
      q.onerror=function(){res(null);};
    }catch(e){res(null);}
  });
}
function idbDel(k){
  return new Promise(function(res){
    try{
      var tx=IDB.db.transaction('files','readwrite');
      tx.objectStore('files').delete(k);
      tx.oncomplete=function(){res();};
    }catch(e){res();}
  });
}
function urlOf(k){return k?(MEDIA.urls[k]||''):'';}
function saveFile(file,prefix){
  var k=prefix+Date.now().toString(36)+Math.random().toString(36).slice(2,6);
  if(!IDB.ok){MEDIA.urls[k]=URL.createObjectURL(file);return Promise.resolve(k);}
  return idbPut(k,file).then(function(){
    MEDIA.urls[k]=URL.createObjectURL(file);return k;
  });
}
function loadMedia(){
  var keys=[],i;
  if(ME.bg)keys.push(ME.bg);
  if(ME.gif)keys.push(ME.gif);
  if(ME.ava&&ME.ava.indexOf('file:')===0)keys.push(ME.ava.slice(5));
  var ed=ME.edits||[];
  for(i=0;i<ed.length;i++)keys.push(ed[i]);
  return Promise.all(keys.map(function(k){
    return idbGet(k).then(function(b){if(b)MEDIA.urls[k]=URL.createObjectURL(b);});
  }));
}

/* ================= движок ================= */
var KN=[[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
var DIAG=[[-1,-1],[-1,1],[1,-1],[1,1]];
var ORTH=[[-1,0],[1,0],[0,-1],[0,1]];
var ALL8=DIAG.concat(ORTH);
var VAL={p:100,n:320,b:330,r:500,q:900,k:0};
var FILES='abcdefgh';
function idx(f,r){return r*8+f;}
function onb(f,r){return f>=0&&f<8&&r>=0&&r<8;}
function opp(c){return c==='w'?'b':'w';}
function fileOf(i){return FILES.charAt(i%8);}
function rowOf(i){return (i/8)|0;}

function newGame(){
  var b=new Array(64).fill(null);
  var back=['r','n','b','q','k','b','n','r'];
  for(var f=0;f<8;f++){
    b[idx(f,0)]={t:back[f],c:'b'};
    b[idx(f,1)]={t:'p',c:'b'};
    b[idx(f,6)]={t:'p',c:'w'};
    b[idx(f,7)]={t:back[f],c:'w'};
  }
  return {b:b,turn:'w',cas:{wK:1,wQ:1,bK:1,bQ:1},ep:-1,half:0};
}
function kingSq(st,c){
  for(var i=0;i<64;i++){var p=st.b[i];if(p&&p.t==='k'&&p.c===c)return i;}
  return -1;
}
function attacked(st,sq,by){
  if(sq<0)return false;
  var b=st.b,f=sq%8,r=rowOf(sq),i,p;
  var pr=by==='w'?r+1:r-1;
  for(i=-1;i<=1;i+=2){
    if(onb(f+i,pr)){p=b[idx(f+i,pr)];if(p&&p.c===by&&p.t==='p')return true;}
  }
  for(i=0;i<8;i++){
    var nr=r+KN[i][0],nc=f+KN[i][1];
    if(onb(nc,nr)){p=b[idx(nc,nr)];if(p&&p.c===by&&p.t==='n')return true;}
  }
  for(i=0;i<8;i++){
    var kr=r+ALL8[i][0],kc=f+ALL8[i][1];
    if(onb(kc,kr)){p=b[idx(kc,kr)];if(p&&p.c===by&&p.t==='k')return true;}
  }
  for(i=0;i<8;i++){
    var dr=ALL8[i][0],dc=ALL8[i][1],nf=f+dc,nr2=r+dr;
    while(onb(nf,nr2)){
      p=b[idx(nf,nr2)];
      if(p){
        if(p.c===by){
          if(p.t==='q')return true;
          if((dr===0||dc===0)&&p.t==='r')return true;
          if(dr!==0&&dc!==0&&p.t==='b')return true;
        }
        break;
      }
      nf+=dc;nr2+=dr;
    }
  }
  return false;
}
function inCheck(st,c){return attacked(st,kingSq(st,c),opp(c));}

function genPseudo(st,color){
  var out=[],b=st.b,i,f,r,p,k,m;
  for(i=0;i<64;i++){
    p=b[i];if(!p||p.c!==color)continue;
    f=i%8;r=rowOf(i);
    if(p.t==='p'){
      var dr=color==='w'?-1:1;
      var startR=color==='w'?6:1;
      var promoR=color==='w'?0:7;
      var r1=r+dr;
      if(onb(f,r1)&&!b[idx(f,r1)]){
        if(r1===promoR){
          out.push({from:i,to:idx(f,r1),promo:'q'});
          out.push({from:i,to:idx(f,r1),promo:'r'});
          out.push({from:i,to:idx(f,r1),promo:'b'});
          out.push({from:i,to:idx(f,r1),promo:'n'});
        }else{
          out.push({from:i,to:idx(f,r1)});
          if(r===startR&&!b[idx(f,r+2*dr)])out.push({from:i,to:idx(f,r+2*dr)});
        }
      }
      for(var df=-1;df<=1;df+=2){
        var nf=f+df;
        if(!onb(nf,r1))continue;
        var t=idx(nf,r1),q=b[t];
        if(q&&q.c!==color){
          if(r1===promoR){
            out.push({from:i,to:t,cap:1,promo:'q'});
            out.push({from:i,to:t,cap:1,promo:'r'});
            out.push({from:i,to:t,cap:1,promo:'b'});
            out.push({from:i,to:t,cap:1,promo:'n'});
          }else out.push({from:i,to:t,cap:1});
        }else if(!q&&t===st.ep){
          out.push({from:i,to:t,cap:1,ep:1});
        }
      }
    }else if(p.t==='n'||p.t==='k'){
      var dirs=p.t==='n'?KN:ALL8;
      for(k=0;k<8;k++){
        var nnf=f+dirs[k][1],nnr=r+dirs[k][0];
        if(!onb(nnf,nnr))continue;
        var tt=idx(nnf,nnr),qq=b[tt];
        if(!qq||qq.c!==color)out.push({from:i,to:tt,cap:qq?1:0});
      }
      if(p.t==='k'){
        var home=color==='w'?7:0;
        if(i===idx(4,home)&&!attacked(st,idx(4,home),opp(color))){
          var ck=color==='w'?st.cas.wK:st.cas.bK;
          var cq=color==='w'?st.cas.wQ:st.cas.bQ;
          if(ck&&!b[idx(5,home)]&&!b[idx(6,home)]&&
             !attacked(st,idx(5,home),opp(color))&&!attacked(st,idx(6,home),opp(color)))
            out.push({from:i,to:idx(6,home),cas:'K'});
          if(cq&&!b[idx(3,home)]&&!b[idx(2,home)]&&!b[idx(1,home)]&&
             !attacked(st,idx(3,home),opp(color))&&!attacked(st,idx(2,home),opp(color)))
            out.push({from:i,to:idx(2,home),cas:'Q'});
        }
      }
    }else{
      var dd=p.t==='b'?DIAG:(p.t==='r'?ORTH:ALL8);
      for(m=0;m<dd.length;m++){
        var f2=f+dd[m][1],r2=r+dd[m][0];
        while(onb(f2,r2)){
          var t2=idx(f2,r2),q2=b[t2];
          if(q2){if(q2.c!==color)out.push({from:i,to:t2,cap:1});break;}
          out.push({from:i,to:t2,cap:0});
          f2+=dd[m][1];r2+=dd[m][0];
        }
      }
    }
  }
  return out;
}

function applyMove(st,mv){
  var b=st.b,p=b[mv.from];
  var rec={piece:p,from:mv.from,to:mv.to,cap:b[mv.to]||null,
    ep:st.ep,cas:{wK:st.cas.wK,wQ:st.cas.wQ,bK:st.cas.bK,bQ:st.cas.bQ},
    half:st.half,capSq:-1,capPiece:null,rookFrom:-1,rookTo:-1,rookPiece:null};
  b[mv.from]=null;
  if(mv.ep){
    var cs=idx(mv.to%8,rowOf(mv.from));
    rec.capSq=cs;rec.capPiece=b[cs]||null;b[cs]=null;
  }
  b[mv.to]=mv.promo?{t:mv.promo,c:p.c}:p;
  if(mv.cas){
    var home=p.c==='w'?7:0;
    var rf=mv.cas==='K'?idx(7,home):idx(0,home);
    var rt=mv.cas==='K'?idx(5,home):idx(3,home);
    rec.rookFrom=rf;rec.rookTo=rt;rec.rookPiece=b[rf];
    b[rt]=b[rf];b[rf]=null;
  }
  if(p.t==='k'){
    if(p.c==='w'){st.cas.wK=0;st.cas.wQ=0;}else{st.cas.bK=0;st.cas.bQ=0;}
  }
  if(mv.from===idx(0,7))st.cas.wQ=0;
  if(mv.from===idx(7,7))st.cas.wK=0;
  if(mv.from===idx(0,0))st.cas.bQ=0;
  if(mv.from===idx(7,0))st.cas.bK=0;
  if(mv.to===idx(0,7))st.cas.wQ=0;
  if(mv.to===idx(7,7))st.cas.wK=0;
  if(mv.to===idx(0,0))st.cas.bQ=0;
  if(mv.to===idx(7,0))st.cas.bK=0;
  st.ep=(p.t==='p'&&Math.abs(rowOf(mv.to)-rowOf(mv.from))===2)
    ?idx(mv.from%8,(rowOf(mv.from)+rowOf(mv.to))/2):-1;
  st.half=(p.t==='p'||mv.cap||mv.ep)?0:st.half+1;
  st.turn=opp(st.turn);
  return rec;
}
function revertMove(st,rec){
  var b=st.b;
  b[rec.from]=rec.piece;
  b[rec.to]=rec.cap;
  if(rec.capSq>=0)b[rec.capSq]=rec.capPiece;
  if(rec.rookFrom>=0){b[rec.rookFrom]=rec.rookPiece;b[rec.rookTo]=null;}
  st.ep=rec.ep;
  st.cas.wK=rec.cas.wK;st.cas.wQ=rec.cas.wQ;
  st.cas.bK=rec.cas.bK;st.cas.bQ=rec.cas.bQ;
  st.half=rec.half;
  st.turn=opp(st.turn);
}
function legalMoves(st,color){
  var res=[],list=genPseudo(st,color),i,rec;
  for(i=0;i<list.length;i++){
    rec=applyMove(st,list[i]);
    if(!attacked(st,kingSq(st,color),opp(color)))res.push(list[i]);
    revertMove(st,rec);
  }
  return res;
}
function evalPos(st,color){
  var s=0,i,p,f,r,v;
  for(i=0;i<64;i++){
    p=st.b[i];if(!p)continue;
    f=i%8;r=rowOf(i);
    v=VAL[p.t];
    if(p.t==='p'){
      v+=(p.c==='w'?(6-r):(r-1))*12;
      v+=Math.round((3.5-Math.abs(3.5-f))*4);
    }else if(p.t!=='k'){
      v+=Math.round((3.5-Math.abs(3.5-f))*3+(3.5-Math.abs(3.5-r))*3);
    }
    s+=p.c===color?v:-v;
  }
  return s;
}
function mvv(st,m){
  var q=st.b[m.to];
  return (q?VAL[q.t]:0)+(m.promo?800:0);
}
function search(st,depth,alpha,beta,color){
  if(depth<=0)return evalPos(st,color);
  var moves=legalMoves(st,color);
  if(!moves.length)return inCheck(st,color)?-100000-depth:0;
  moves.sort(function(a,b){return mvv(st,b)-mvv(st,a);});
  var best=-1e9,i,rec,v;
  for(i=0;i<moves.length;i++){
    rec=applyMove(st,moves[i]);
    v=-search(st,depth-1,-beta,-alpha,opp(color));
    revertMove(st,rec);
    if(v>best)best=v;
    if(best>alpha)alpha=best;
    if(alpha>=beta)break;
  }
  return best;
}
function bestMove(st,color,depth){
  var moves=legalMoves(st,color);
  if(!moves.length)return null;
  moves.sort(function(a,b){return mvv(st,b)-mvv(st,a);});
  var best=null,bs=-1e9,i,rec,v;
  for(i=0;i<moves.length;i++){
    rec=applyMove(st,moves[i]);
    v=-search(st,depth-1,-1e9,1e9,opp(color));
    revertMove(st,rec);
    if(v>bs){bs=v;best=moves[i];}
  }
  return best;
}
function moveScore(st,mv,color){
  var rec=applyMove(st,mv);
  var v=evalPos(st,color);
  revertMove(st,rec);
  return v;
}

/* ================= озвучка ================= */
var sysV=[],Q=[],busy=false;
function refreshV(){try{sysV=speechSynthesis.getVoices()||[];}catch(e){sysV=[];}}
if('speechSynthesis' in window){
  refreshV();
  try{speechSynthesis.addEventListener('voiceschanged',refreshV);}catch(e){}
}
function voiceOf(){
  for(var i=0;i<VOICES.length;i++)if(VOICES[i].id===ME.voice)return VOICES[i];
  return VOICES[0];
}
function nextSay(){
  if(busy||!Q.length)return;
  var it=Q.shift();busy=true;
  try{
    var v=voiceOf();
    var u=new SpeechSynthesisUtterance(it.t);
    if(it.en){u.lang='en-US';}
    else{
      var ru=null;
      for(var i=0;i<sysV.length;i++){if(/^ru/i.test(sysV[i].lang)){ru=sysV[i];break;}}
      u.lang=ru?ru.lang:'ru-RU';
      if(ru)u.voice=ru;
    }
    u.pitch=v.pitch;u.rate=v.rate;u.volume=1;
    u.onend=function(){busy=false;nextSay();};
    u.onerror=function(){busy=false;nextSay();};
    speechSynthesis.speak(u);
  }catch(e){busy=false;nextSay();}
}
function say(t,en){
  if(!t||!('speechSynthesis' in window))return;
  Q.push({t:t,en:!!en});
  if(Q.length>4)Q.splice(0,Q.length-4);
  nextSay();
}
function sayStop(){Q.length=0;busy=false;try{speechSynthesis.cancel();}catch(e){}}

var RP={p:'Пешка',n:'Конь',b:'Слон',r:'Ладья',q:'Ферзь',k:'Король'};
var RF={a:'а',b:'бэ',c:'цэ',d:'дэ',e:'е',f:'эф',g:'жэ',h:'аш'};
function ruSq(i){return RF[fileOf(i)]+' '+(8-rowOf(i));}
function announce(mv,rec){
  var t;
  if(mv.cas)t=mv.cas==='K'?'Короткая рокировка':'Длинная рокировка';
  else{
    t=RP[rec.piece.t]+', '+ruSq(mv.from)+' на '+ruSq(mv.to);
    if(mv.promo)t+=', превращение в '+RP[mv.promo].toLowerCase();
    if(rec.cap||mv.ep)t+=', со взятием';
  }
  say(t,false);
}

/* ================= интерфейс ================= */
var GW={k:'♔',q:'♕',r:'♖',b:'♗',n:'♘',p:'♙'};
var GB={k:'♚',q:'♛',r:'♜',b:'♝',n:'♞',p:'♟'};

var S={game:null,mode:'',opp:null,color:'w',sel:-1,legal:[],last:null,over:false,
  thinking:false,stack:[],flip:false,room:null,hintTo:-1,both:false};

function show(v){
  $$('.view').forEach(function(x){x.classList.remove('on');});
  var t=$('#v'+v);if(t)t.classList.add('on');
  if(v==='Rate')renderRating();
  if(v==='Menu')renderMenu();
  window.scrollTo({top:0,behavior:'smooth'});
}
function openM(sel){var m=$(sel);if(m)m.classList.add('on');}
function closeM(sel){var m=$(sel);if(m)m.classList.remove('on');}

function avaHtml(ava,cls){
  var a=String(ava||'🎴');
  if(a.indexOf('file:')===0){
    var u=urlOf(a.slice(5));
    return '<span class="'+cls+'" style="background-image:url(\''+u+'\')"></span>';
  }
  return '<span class="'+cls+'">'+esc(a)+'</span>';
}
function paintAva(node,ava){
  if(!node)return;
  var a=String(ava||'🎴');
  if(a.indexOf('file:')===0){
    node.textContent='';
    node.style.backgroundImage='url(\''+urlOf(a.slice(5))+'\')';
  }else{
    node.style.backgroundImage='';
    node.textContent=a;
  }
}
function renderHud(){
  var r=rankOf(ME.elo);
  paintAva($('#cava'),ME.ava);
  $('#cnick').textContent=ME.nick;
  $('#celo').textContent=ME.elo+' · '+r.n;
  $('#cmedal').textContent=r.m;
}
function renderMenu(){
  var r=rankOf(ME.elo);
  var bg=urlOf(ME.bg);
  $('#hero').style.background=bg
    ?'url(\''+bg+'\') center/cover'
    :'radial-gradient(circle at 50% 30%,#3a0a10,#08090a 72%)';
  paintAva($('#hava'),ME.ava);
  $('#hnick').textContent=ME.nick;
  $('#hsub').textContent='#'+ME.id+' · '+ME.elo+' ELO · '+r.n+' · '+ME.wins+'W/'+ME.losses+'L';
  renderHud();renderBots();renderFriends();
}
function renderBots(){
  var box=$('#botList');box.innerHTML='';
  BOTS.forEach(function(b){
    var row=el('div','it',
      '<span class="ia">'+b.ava+'</span>'+
      '<span class="im"><b>'+b.name+'</b><small>'+rankOf(b.elo).n+' · глубина '+b.depth+'</small></span>'+
      '<span class="ie">'+b.elo+'</span>');
    var btn=el('button','btn','Играть');
    btn.onclick=function(){
      startGame('bot',{opp:{id:b.id,nick:b.name,elo:b.elo,ava:b.ava,depth:b.depth}});
    };
    row.appendChild(btn);
    box.appendChild(row);
  });
}

var MP={bc:null,online:{}};
function isOnline(id){
  return !!MP.online[id]&&(Date.now()-MP.online[id]<8000)&&id!==ME.id;
}
function renderFriends(){
  var box=$('#friendList');box.innerHTML='';
  if(!DB.friends.length){
    box.innerHTML='<div class="hint">Список пуст. Введи ID друга из шести цифр.</div>';
    return;
  }
  DB.friends.forEach(function(id){
    var p=DB.players[id];
    if(!p)return;
    var on=isOnline(id);
    var row=el('div','it',
      '<span class="ia">'+(p.ava&&p.ava.indexOf('file:')===0?'🎴':esc(p.ava||'🎴'))+'</span>'+
      '<span class="im"><b>'+(on?'<span class="dotOn"></span>':'')+esc(p.nick)+'</b>'+
      '<small>#'+id+' · '+p.elo+' ELO · '+rankOf(p.elo).n+'</small></span>');
    var call=el('button','btn','Вызвать');
    call.style.opacity=on?'1':'.45';
    call.onclick=function(){inviteFriend(id);};
    var del=el('button','btn danger','×');
    del.onclick=function(){
      DB.friends=DB.friends.filter(function(x){return x!==id;});
      saveDB();renderFriends();
    };
    row.appendChild(call);row.appendChild(del);
    box.appendChild(row);
  });
}
function renderRating(){
  var body=$('#rateBody');body.innerHTML='';
  var list=Object.keys(DB.players).map(function(k){return DB.players[k];})
    .sort(function(a,b){return b.elo-a.elo;});
  if(!list.length){
    body.innerHTML='<tr><td colspan="6" class="hint">Пока никого нет.</td></tr>';
    return;
  }
  list.forEach(function(p,i){
    var r=rankOf(p.elo);
    var tr=el('tr',p.id===ME.id?'me':'');
    tr.innerHTML='<td>'+(i+1)+'</td>'+
      '<td>'+esc(p.nick)+(p.admin?' 👑':'')+(p.banned?' 🚫':'')+
      '<br><small style="color:#7d8781">#'+p.id+'</small></td>'+
      '<td>'+r.m+' '+r.n+'</td>'+
      '<td class="elo">'+p.elo+'</td>'+
      '<td>'+(p.wins||0)+'/'+(p.losses||0)+'</td><td></td>';
    var cell=tr.lastChild;
    if(ME.admin&&p.id!==ME.id){
      var bb=el('button','btn',p.banned?'Разбан':'Бан');
      bb.onclick=function(){
        DB.players[p.id].banned=!p.banned;
        saveDB();renderRating();
      };
      cell.appendChild(bb);
    }
    body.appendChild(tr);
  });
}

/* ================= партия ================= */
function renderBoard(){
  var bd=$('#board');
  if(!S.game){bd.innerHTML='';return;}
  bd.innerHTML='';
  var order=[],i;
  for(i=0;i<64;i++)order.push(i);
  if(S.flip)order.reverse();
  for(var k=0;k<order.length;k++){
    var sqi=order[k];
    var r=rowOf(sqi),f=sqi%8;
    var sq=el('div','sq '+(((r+f)%2)?'dk':'lt'));
    sq.setAttribute('data-i',sqi);
    var p=S.game.b[sqi];
    if(p)sq.appendChild(el('span','pc '+p.c,(p.c==='w'?GW:GB)[p.t]));
    if(S.last&&(S.last.from===sqi||S.last.to===sqi))sq.classList.add('last');
    if(S.sel===sqi)sq.classList.add('sel');
    if(S.hintTo===sqi)sq.classList.add('hint');
    if(S.sel>=0){
      var found=null;
      for(var j=0;j<S.legal.length;j++){
        if(S.legal[j].from===S.sel&&S.legal[j].to===sqi){found=S.legal[j];break;}
      }
      if(found)sq.appendChild(el('span','dot'+((p||found.ep)?' cap':'')));
    }
    bd.appendChild(sq);
  }
}
function pcard(ava,nick,sub){
  return avaHtml(ava,'pa')+'<span><b>'+esc(nick||'—')+'</b><small>'+esc(sub||'')+'</small></span>';
}
function renderSide(){
  if(!S.game)return;
  if(S.mode==='bot'){
    var o=S.opp||{ava:'🤖',nick:'Бот',elo:600};
    $('#pTop').innerHTML=pcard(o.ava,o.nick,'бот · '+o.elo+' ELO');
    $('#pBot').innerHTML=pcard(ME.ava,ME.nick,ME.elo+' ELO · '+rankOf(ME.elo).n);
  }else if(S.mode==='multi'){
    var q=S.opp||{ava:'🎴',nick:'Соперник',elo:600};
    $('#pTop').innerHTML=pcard(q.ava,q.nick,(q.elo||600)+' ELO');
    $('#pBot').innerHTML=pcard(ME.ava,ME.nick,ME.elo+' ELO');
  }else{
    $('#pTop').innerHTML=pcard('♚','Чёрные',S.mode==='study'?'тоже ты':'игрок 2');
    $('#pBot').innerHTML=pcard('♔','Белые',S.mode==='study'?'ты':'игрок 1');
  }
}
function setStatus(){
  if(!S.game||S.over)return;
  if(S.thinking){$('#status').textContent='Соперник думает…';return;}
  var t='Ход '+(S.game.turn==='w'?'белых':'чёрных');
  if(inCheck(S.game,S.game.turn))t+=' · шах!';
  if(S.mode==='study')t+=' · оценка '+(evalPos(S.game,'w')/100).toFixed(1);
  if(S.mode==='multi')t+=S.game.turn===S.color?' · твой ход':' · соперник';
  if(S.mode==='bot'&&S.game.turn!==S.color)t='Ход бота';
  $('#status').textContent=t;
}

function startGame(mode,opt){
  opt=opt||{};
  sayStop();
  S.game=newGame();
  S.mode=mode;
  S.opp=opt.opp||null;
  S.color=opt.color||'w';
  S.sel=-1;S.last=null;S.over=false;S.thinking=false;
  S.stack=[];S.hintTo=-1;S.room=opt.room||null;
  S.both=(mode==='offline'||mode==='study');
  S.flip=(!S.both&&S.color==='b');
  S.legal=legalMoves(S.game,'w');
  pendingRank=null;
  $('#gp').classList.remove('on');
  $('#log').innerHTML='';
  show('Game');
  renderBoard();renderSide();setStatus();
  logAdd('Партия: '+({study:'Учёба',bot:'С ботом',offline:'Офлайн',multi:'Мультиплеер'}[mode]||mode),'');
  if(mode==='bot'&&S.game.turn!==S.color)botTurn();
}

function onSquare(i){
  if(!S.game||S.over||S.thinking)return;
  if(!S.both&&S.game.turn!==S.color){toast('Сейчас ход соперника');return;}
  var p=S.game.b[i];
  if(S.sel>=0){
    var cands=S.legal.filter(function(m){return m.from===S.sel&&m.to===i;});
    if(cands.length>1){askPromo(cands);return;}
    if(cands.length===1){doMove(cands[0]);return;}
  }
  if(p&&p.c===S.game.turn){
    S.sel=i;S.hintTo=-1;
    S.legal=legalMoves(S.game,S.game.turn);
  }else S.sel=-1;
  renderBoard();
}

function askPromo(cands){
  var g=$('#promoGrid');g.innerHTML='';
  ['q','r','b','n'].forEach(function(t){
    var d=el('button','pick',GW[t]+'<small>'+RP[t]+'</small>');
    d.onclick=function(){
      var pick=null,i;
      for(i=0;i<cands.length;i++)if(cands[i].promo===t)pick=cands[i];
      closeM('#mPromo');
      doMove(pick||cands[0]);
    };
    g.appendChild(d);
  });
  openM('#mPromo');
}

function doMove(mv,remote){
  if(!S.game||!mv)return;
  var mover=S.game.turn;
  var all=legalMoves(S.game,mover);
  var best=-1e9,i,v;
  for(i=0;i<all.length;i++){
    v=moveScore(S.game,all[i],mover);
    if(v>best)best=v;
  }
  var score=moveScore(S.game,mv,mover);
  var delta=score-best;

  var rec=applyMove(S.game,mv);
  S.stack.push(rec);
  S.last={from:mv.from,to:mv.to};
  S.sel=-1;S.hintTo=-1;
  S.legal=legalMoves(S.game,S.game.turn);

  renderBoard();renderSide();setStatus();
  announce(mv,rec);
  logAdd((mover==='w'?'Б':'Ч')+' '+fileOf(mv.from)+(8-rowOf(mv.from))+'→'+
    fileOf(mv.to)+(8-rowOf(mv.to))+
    (mv.promo?'='+mv.promo.toUpperCase():'')+((rec.cap||mv.ep)?' ×':''),'');
  judge(mover,mv,delta,rec);

  if(S.mode==='multi'&&!remote)
    mpSend({t:'move',room:S.room,from:mv.from,to:mv.to,promo:mv.promo||null});

  if(checkEnd())return;
  if(S.mode==='bot'&&S.game.turn!==S.color)botTurn();
}

function judge(mover,mv,delta,rec){
  var gain=rec.cap?VAL[rec.cap.t]:(mv.ep?VAL.p:0);
  var kind='norm';
  if(delta>=-30||gain>=300)kind='good';
  else if(delta<=-150)kind='bad';

  if(kind==='good'){
    say('Brilliant, but why?',true);
    logAdd('Оценка хода: brilliant but why','good');
    showGood();
  }else if(kind==='bad'){
    say('Бляя',false);
    logAdd('Оценка хода: бляя','bad');
  }else{
    say('Ещё посидим',false);
    logAdd('Оценка хода: ещё посидим','norm');
  }
  if(inCheck(S.game,S.game.turn))say('Шах',false);
}

var gpTimer=null;
function showGood(){
  var u=urlOf(ME.gif);
  var img=$('#gpImg'),fall=$('#gpFall');
  if(u){
    img.src=u;img.style.display='';fall.style.display='none';
  }else{
    img.style.display='none';fall.style.display='';
  }
  var box=$('#gp');
  box.classList.remove('on');
  void box.offsetWidth;
  box.classList.add('on');
  clearTimeout(gpTimer);
  gpTimer=setTimeout(function(){box.classList.remove('on');},2400);
}

function botTurn(){
  if(!S.game||S.over)return;
  S.thinking=true;setStatus();
  var depth=(S.opp&&S.opp.depth)||2;
  setTimeout(function(){
    if(!S.game||S.over){S.thinking=false;return;}
    var mv=bestMove(S.game,S.game.turn,depth);
    S.thinking=false;
    if(mv)doMove(mv);
    else checkEnd();
  },4000+Math.random()*1000);
}

function checkEnd(){
  if(!S.legal.length){
    if(inCheck(S.game,S.game.turn))finish(opp(S.game.turn),'мат');
    else finish('d','пат');
    return true;
  }
  if(S.game.half>=100){finish('d','правило 50 ходов');return true;}
  var ps=S.game.b.filter(Boolean);
  var heavy=ps.some(function(p){return p.t==='p'||p.t==='r'||p.t==='q';});
  if(ps.length<=3&&!heavy){finish('d','недостаточно материала');return true;}
  return false;
}

/* ================= ELO, победа, звание ================= */
var pendingRank=null;
function flushRank(){
  if(!pendingRank)return;
  var p=pendingRank;pendingRank=null;
  setTimeout(function(){showRankUp(p.old,p.now);},160);
}
function eloDelta(my,op,score){
  var K=32;
  var exp=1/(1+Math.pow(10,(op-my)/400));
  return Math.round(K*(score-exp));
}
function finish(res,reason){
  if(!S.game||S.over)return;
  S.over=true;S.thinking=false;
  $('#gp').classList.remove('on');

  var title='',score=null,winEdit=false;
  if(S.mode==='bot'||S.mode==='multi'){
    score=res==='d'?0.5:(res===S.color?1:0);
    winEdit=(score===1);
  }else{
    winEdit=(res!=='d');
  }

  if(score!==null){
    var opElo=(S.opp&&S.opp.elo)||600;
    var before=rankIdx(ME.elo);
    var d=eloDelta(ME.elo,opElo,score);
    ME.elo=Math.max(100,ME.elo+d);
    if(score===1)ME.wins++;
    else if(score===0)ME.losses++;
    var after=rankIdx(ME.elo);
    syncMe();renderHud();
    logAdd('ELO '+(d>=0?'+':'')+d+' → '+ME.elo,'');
    title=score===1?'Победа!':score===0?'Поражение':'Ничья';
    if(after>before)pendingRank={old:RANKS[before],now:RANKS[after]};
  }else{
    title=res==='d'?'Ничья':(res==='w'?'Победа белых':'Победа чёрных');
  }

  $('#status').textContent=title+' · '+reason;
  logAdd(title+' ('+reason+')',res==='d'?'norm':'good');
  say(title,false);

  if(S.mode==='multi')mpSend({t:'over',room:S.room,res:res,reason:reason});

  if(winEdit)openWin();
  else flushRank();
}

function openWin(){
  var g=$('#winGrid');g.innerHTML='';
  var list=ME.edits||[];
  if(!list.length){
    g.innerHTML='<div class="hint" style="grid-column:1/-1">Эдитов пока нет. '+
      'Загрузи видео, и оно проиграется на весь экран со звуком.</div>';
  }
  list.forEach(function(key,i){
    var d=el('button','pick','🎬<b>Эдит '+(i+1)+'</b><small>проиграть</small>');
    d.onclick=function(){
      closeM('#mWin');
      playVideo(key);
      flushRank();
    };
    g.appendChild(d);
  });
  var skip=el('button','btn','Позже');
  skip.onclick=function(){closeM('#mWin');flushRank();};
  g.appendChild(skip);
  openM('#mWin');
}
function playVideo(key){
  var u=urlOf(key);
  if(!u){toast('Видео не найдено');return;}
  var v=$('#vPlay');
  v.src=u;
  $('#videoBox').classList.add('on');
  try{v.play();}catch(e){}
}

function showRankUp(oldR,newR){
  $('#rkOld').innerHTML='<div>'+oldR.m+'</div><div class="rn">'+esc(oldR.n)+'</div>';
  $('#rkNewM').textContent=newR.m;
  $('#rkNewN').textContent=newR.n;
  $('#rkBox').classList.remove('in');
  var o=$('#rkOld');
  o.classList.remove('gone','shake');
  openM('#mRank');
  requestAnimationFrame(function(){o.classList.add('shake');});
  setTimeout(function(){
    o.classList.add('gone');
    shatter(oldR.c);
    setTimeout(function(){$('#rkBox').classList.add('in');},380);
  },700);
  logAdd('Новое звание: '+newR.n,'good');
}
function shatter(color){
  var box=$('#rkShards');box.innerHTML='';
  for(var i=0;i<20;i++){
    var s=el('i','shard');
    s.style.background=color||'#ccd3d6';
    var a=Math.random()*Math.PI*2,r=.35+Math.random();
    s.style.setProperty('--x',(Math.cos(a)*r).toFixed(2));
    s.style.setProperty('--y',(Math.sin(a)*r).toFixed(2));
    s.style.setProperty('--r',Math.round(Math.random()*720-360)+'deg');
    s.style.animationDelay=Math.round(Math.random()*90)+'ms';
    box.appendChild(s);
  }
  setTimeout(function(){box.innerHTML='';},1600);
}

/* ================= кнопки партии ================= */
function undoMove(){
  if(!S.game||S.thinking||!S.stack.length)return;
  var steps=S.mode==='bot'?Math.min(2,S.stack.length):1;
  for(var i=0;i<steps;i++){
    var rec=S.stack.pop();
    if(!rec)break;
    revertMove(S.game,rec);
  }
  S.over=false;S.sel=-1;S.hintTo=-1;
  var top=S.stack[S.stack.length-1];
  S.last=top?{from:top.from,to:top.to}:null;
  S.legal=legalMoves(S.game,S.game.turn);
  renderBoard();renderSide();setStatus();
  logAdd('Откат на '+steps+' полуход(а)','');
}
function hint(){
  if(!S.game||S.over||S.thinking)return;
  var mv=bestMove(S.game,S.game.turn,2);
  if(!mv)return;
  S.sel=mv.from;S.hintTo=mv.to;
  renderBoard();
  logAdd('Подсказка: '+fileOf(mv.from)+(8-rowOf(mv.from))+'→'+
    fileOf(mv.to)+(8-rowOf(mv.to)),'norm');
}

/* ================= настройки ================= */
function buildSettings(){
  var av=$('#setAva');av.innerHTML='';
  AVAS.forEach(function(a){
    var d=el('button','pick'+(ME.ava===a?' on':''),a);
    d.onclick=function(){
      ME.ava=a;syncMe();renderHud();renderMenu();buildSettings();
    };
    av.appendChild(d);
  });
  if(ME.ava&&ME.ava.indexOf('file:')===0){
    var cur=el('button','pick on','🖼<small>своя</small>');
    cur.onclick=function(){toast('Это твой загруженный аватар');};
    av.appendChild(cur);
  }

  var vc=$('#setVoice');vc.innerHTML='';
  VOICES.forEach(function(v){
    var d=el('button','pick'+(ME.voice===v.id?' on':''),
      '<b>'+v.name+'</b><i>'+(v.g==='f'?'женский':'мужской')+'</i>');
    d.onclick=function(){
      ME.voice=v.id;saveDB();buildSettings();
      say('Привет, я '+v.name,false);
    };
    vc.appendChild(d);
  });

  renderVideoList();
  $('#setNick').value=ME.nick;
  $('#setId').textContent='#'+ME.id;
  $('#setAdm').textContent=ME.admin?'да':'нет';
}
function renderVideoList(){
  var box=$('#vidList');if(!box)return;
  box.innerHTML='';
  var list=ME.edits||[];
  if(!list.length){
    box.innerHTML='<div class="hint">Видео нет. Загрузи файл, он появится в списке эдитов.</div>';
    return;
  }
  list.forEach(function(key,i){
    var row=el('div','it','<span class="ia">🎬</span>'+
      '<span class="im"><b>Эдит '+(i+1)+'</b><small>видео</small></span>');
    var play=el('button','btn','▶');
    play.onclick=function(){playVideo(key);};
    var del=el('button','btn danger','×');
    del.onclick=function(){
      ME.edits=ME.edits.filter(function(k){return k!==key;});
      saveDB();idbDel(key);renderVideoList();
    };
    row.appendChild(play);row.appendChild(del);
    box.appendChild(row);
  });
}

/* ================= друзья и сеть ================= */
function addFriend(){
  var raw=String($('#fid').value||'').replace(/\D/g,'');
  if(raw.length!==6){toast('Нужен ID из 6 цифр');return;}
  if(raw===ME.id){toast('Это твой собственный ID');return;}
  if(!DB.players[raw]){toast('Игрок #'+raw+' не найден');return;}
  if(DB.friends.indexOf(raw)>=0){toast('Уже в друзьях');return;}
  DB.friends.push(raw);saveDB();
  $('#fid').value='';
  renderFriends();
  toast('Друг добавлен');
}
function mpInit(){
  if(!('BroadcastChannel' in window))return;
  MP.bc=new BroadcastChannel('sukuna-chess-net');
  MP.bc.onmessage=function(e){mpRecv(e.data||{});};
  mpSend({t:'hi'});
  setInterval(function(){mpSend({t:'hi'});},2000);
  window.addEventListener('beforeunload',function(){mpSend({t:'bye'});});
}
function mpSend(msg){
  try{
    if(!MP.bc)return;
    msg.from=ME.id;
    MP.bc.postMessage(msg);
  }catch(e){}
}
function inviteFriend(id){
  if(!isOnline(id)){toast('Друг не в сети. Открой игру во второй вкладке.');return;}
  mpSend({t:'invite',to:id,nick:ME.nick,elo:ME.elo,ava:ME.ava});
  toast('Вызов отправлен');
}
function mpRecv(m){
  if(!m||!m.t)return;

  if(m.t==='hi'||m.t==='bye'){
    if(m.from===ME.id)return;
    if(m.t==='hi')MP.online[m.from]=Date.now();
    else delete MP.online[m.from];
    if($('#vMenu').classList.contains('on'))renderFriends();
    return;
  }

  if(m.t==='invite'){
    if(m.to!==ME.id)return;
    if(!DB.players[m.from]){
      DB.players[m.from]={id:m.from,nick:m.nick||'Игрок #'+m.from,elo:m.elo||600,
        wins:0,losses:0,admin:false,banned:false,ava:m.ava||'🎴'};
    }
    if(DB.friends.indexOf(m.from)<0){DB.friends.push(m.from);saveDB();}
    var p=DB.players[m.from];
    if(!window.confirm('Вызов на партию от '+p.nick+' (#'+m.from+'). Принять?')){
      mpSend({t:'decline',to:m.from});
      return;
    }
    var room='r'+Math.random().toString(36).slice(2,9);
    mpSend({t:'start',to:m.from,room:room,nick:ME.nick,elo:ME.elo,ava:ME.ava});
    startGame('multi',{opp:{id:m.from,nick:p.nick,elo:p.elo,ava:p.ava},color:'b',room:room});
    return;
  }

  if(m.t==='start'){
    if(m.to!==ME.id)return;
    startGame('multi',{
      opp:{id:m.from,nick:m.nick||'Соперник',elo:m.elo||600,ava:m.ava||'🎴'},
      color:'w',room:m.room
    });
    return;
  }

  if(m.t==='decline'){toast('Вызов отклонён');return;}

  if(m.t==='move'){
    if(S.mode!=='multi'||!S.room||m.room!==S.room||!S.game)return;
    if(S.game.turn===S.color)return;
    var all=legalMoves(S.game,S.game.turn),mv=null,i;
    for(i=0;i<all.length;i++){
      if(all[i].from===m.from&&all[i].to===m.to&&
         (all[i].promo||null)===(m.promo||null)){mv=all[i];break;}
    }
    if(!mv){
      for(i=0;i<all.length;i++){
        if(all[i].from===m.from&&all[i].to===m.to){mv=all[i];break;}
      }
    }
    if(mv)doMove(mv,true);
    return;
  }

  if(m.t==='over'){
    if(S.mode!=='multi'||m.room!==S.room)return;
    if(!S.over)finish(m.res,'соперник завершил партию');
    return;
  }
}

/* ================= запуск ================= */
var started=false;
function init(){
  if(started)return;
  started=true;

  loadDB();
  renderHud();
  renderMenu();

  if(IDB.ok||true){
    idbOpen().then(loadMedia).then(function(){
      renderHud();renderMenu();
    }).catch(function(){});
  }

  $('#board').addEventListener('click',function(e){
    var t=e.target.closest('.sq');
    if(!t)return;
    onSquare(+t.getAttribute('data-i'));
  });

  $('#bMenu').onclick=function(){show('Menu');};
  $('#bRate').onclick=function(){show('Rate');};
  $('#bSet').onclick=function(){buildSettings();openM('#mSet');};
  $('#chip').onclick=function(){buildSettings();openM('#mSet');};
  $('#bMenu2').onclick=function(){show('Menu');};

  $('#bHint').onclick=hint;
  $('#bUndo').onclick=undoMove;
  $('#bResign').onclick=function(){
    if(S.game&&!S.over)finish(opp(S.color),'сдача');
  };

  $('#rkOk').onclick=function(){closeM('#mRank');};

  $('#vClose').onclick=function(){
    var v=$('#vPlay');
    try{v.pause();}catch(e){}
    v.removeAttribute('src');
    try{v.load();}catch(e){}
    $('#videoBox').classList.remove('on');
  };

  $$('[data-close]').forEach(function(b){
    b.onclick=function(){
      b.closest('.modal').classList.remove('on');
      flushRank();
    };
  });

  $('#setNick').oninput=function(e){
    ME.nick=(e.target.value||'Игрок').slice(0,14);
    syncMe();renderHud();renderMenu();
  };

  $('#fadd').onclick=addFriend;
  $('#fid').addEventListener('keydown',function(e){
    if(e.key==='Enter')addFriend();
  });

  $('#fAva').onchange=function(){
    var f=this.files&&this.files[0];if(!f)return;
    saveFile(f,'a').then(function(k){
      ME.ava='file:'+k;syncMe();renderHud();renderMenu();buildSettings();
      toast('Аватар обновлён');
    });
    this.value='';
  };
  $('#fBg').onchange=function(){
    var f=this.files&&this.files[0];if(!f)return;
    saveFile(f,'b').then(function(k){
      ME.bg=k;saveDB();renderMenu();
      toast('Фон меню обновлён');
    });
    this.value='';
  };
  $('#fGif').onchange=function(){
    var f=this.files&&this.files[0];if(!f)return;
    saveFile(f,'g').then(function(k){
      ME.gif=k;saveDB();
      toast('Гифка хорошего хода сохранена');
    });
    this.value='';
  };
  $('#fVid').onchange=function(){
    var f=this.files&&this.files[0];if(!f)return;
    saveFile(f,'v').then(function(k){
      ME.edits.push(k);saveDB();renderVideoList();
      toast('Видео добавлено');
    });
    this.value='';
  };
  $('#fVid2').onchange=function(){
    var f=this.files&&this.files[0];if(!f)return;
    saveFile(f,'v').then(function(k){
      ME.edits.push(k);saveDB();
      openWin();
      toast('Видео добавлено');
    });
    this.value='';
  };

  $$('.mode').forEach(function(b){
    b.onclick=function(){
      var m=b.getAttribute('data-mode');
      if(m==='study'){startGame('study',{});return;}
      if(m==='offline'){
        startGame('offline',{opp:{nick:'Игрок 2',elo:ME.elo}});
        return;
      }
      if(m==='bot'){
        toast('Выбери бота в списке «Боты»');
        $('#botList').scrollIntoView({behavior:'smooth',block:'center'});
        return;
      }
      if(m==='multi'){
        toast('Добавь друга по ID и нажми «Вызвать»');
        $('#friendList').scrollIntoView({behavior:'smooth',block:'center'});
      }
    };
  });

  mpInit();

  document.addEventListener('pointerdown',function once(){
    document.removeEventListener('pointerdown',once);
    say('Добро пожаловать в Сукуна.шесс',false);
  });

  if(DB.players[ME.id]&&DB.players[ME.id].banned)
    toast('Аккаунт заблокирован администратором');
}

if(document.readyState==='loading')document.addEventListener('DOMContentLoaded',init);
else init();

})();
</script>
</body>
</html>
