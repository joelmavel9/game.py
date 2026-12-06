<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>Block Drop Blast — Gem Worlds</title>
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#8c50ff">
<link rel="apple-touch-icon" href="icon-192.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<style>
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  html,body{margin:0;padding:0;height:100%;overflow:hidden;
    font-family:-apple-system,'Segoe UI',system-ui,sans-serif;
    background:#0d0d1a;color:#fff;user-select:none;touch-action:manipulation}
  #app{position:fixed;inset:0;display:flex;flex-direction:column;
    align-items:center;justify-content:center;transition:background .6s}
  #startScreen{position:fixed;inset:0;z-index:20;display:flex;flex-direction:column;
    align-items:center;padding:20px 16px;text-align:center;overflow-y:auto;
    background:radial-gradient(circle at 50% 20%,#3a1a6a,#0d0d1a 70%)}
  #startScreen h1{font-size:clamp(24px,7vw,40px);margin:8px 0 4px;letter-spacing:2px;
    background:linear-gradient(90deg,#ff50b4,#8c50ff,#00e5ff);
    -webkit-background-clip:text;background-clip:text;color:transparent;
    filter:drop-shadow(0 0 12px rgba(140,80,255,.6))}
  .sub{color:#b8a0ff;font-size:13px;margin-bottom:14px;letter-spacing:1px}
  #profileBar{display:flex;gap:10px;align-items:center;background:rgba(255,255,255,.06);
    border:1px solid rgba(255,255,255,.12);padding:8px 14px;border-radius:30px;
    margin-bottom:14px;font-size:13px}
  #profileBar .pill{display:flex;gap:5px;align-items:center}
  #profileBar b{color:#ffe500}
  .chapter-title{font-size:13px;letter-spacing:3px;color:#ffe500;margin:10px 0}
  #chapters{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;
    width:100%;max-width:400px;margin-bottom:16px}
  .chapter-btn{padding:14px 10px;border-radius:16px;border:2px solid rgba(255,255,255,.15);
    background:rgba(255,255,255,.06);color:#fff;font-size:14px;font-weight:600;
    cursor:pointer;display:flex;flex-direction:column;align-items:center;gap:4px;
    transition:transform .15s,box-shadow .15s,border-color .15s}
  .chapter-btn:active{transform:scale(.95)}
  .chapter-btn .emoji{font-size:26px}
  .chapter-btn.locked{opacity:.5}
  .chapter-btn.active{border-color:#ff50b4;box-shadow:0 0 20px rgba(255,80,180,.6);
    background:rgba(255,80,180,.12)}
  .chapter-btn .lock{font-size:11px;color:#ff8080}
  .chapter-btn .best{font-size:10px;color:#4ecca3;font-weight:400}
  #playBtn{padding:16px 55px;font-size:20px;font-weight:800;letter-spacing:2px;
    border:none;border-radius:50px;cursor:pointer;
    background:linear-gradient(90deg,#ff50b4,#8c50ff);color:#fff;
    box-shadow:0 8px 30px rgba(255,80,180,.5)}
  #playBtn:active{transform:scale(.95)}
  #startBtns{display:flex;gap:10px;margin-top:10px;flex-wrap:wrap;justify-content:center}
  .miniBtn{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.2);
    color:#fff;padding:9px 16px;border-radius:20px;font-size:13px;cursor:pointer}
  #gameScreen{position:fixed;inset:0;display:none;flex-direction:column;
    align-items:center;padding:8px;gap:6px}
  #gameScreen.show{display:flex}
  #topBar{width:100%;max-width:500px;display:flex;justify-content:space-between;
    align-items:center;padding:4px 8px;font-size:12px}
  #topBar .stat{display:flex;flex-direction:column;align-items:center;line-height:1.1}
  #topBar .stat b{font-size:16px;color:#fff}
  #topBar .stat span{font-size:9px;color:#9a8ac0;letter-spacing:1px}
  #midBar{width:100%;max-width:500px;display:flex;justify-content:space-between;
    align-items:center;padding:0 8px;font-size:11px}
  #themeName{color:#ffe500;letter-spacing:1px;font-weight:600}
  #pauseBtn{background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);
    color:#fff;padding:4px 12px;border-radius:14px;font-size:12px;cursor:pointer}
  #gemBarWrap{width:100%;max-width:500px;height:6px;background:rgba(255,255,255,.08);
    border-radius:4px;overflow:hidden;margin:2px 0}
  #gemBarFill{height:100%;width:0%;border-radius:4px;
    background:linear-gradient(90deg,#00e5ff,#8c50ff,#ff50b4);transition:width .4s ease}
  #boardWrap{position:relative;width:min(94vw,460px);aspect-ratio:1/1;max-height:60vh}
  #board{width:100%;height:100%;border-radius:14px;
    border:2px solid rgba(255,255,255,.15);
    box-shadow:0 0 30px rgba(140,80,255,.4);display:block;touch-action:none}
  #popup{position:absolute;left:50%;top:38%;transform:translate(-50%,-50%) scale(.6);
    font-size:clamp(18px,5vw,30px);font-weight:800;color:#ffe500;
    text-shadow:0 0 16px #ff50b4,0 0 8px #8c50ff;pointer-events:none;opacity:0;
    white-space:nowrap;z-index:5;transition:opacity .25s,transform .25s}
  #popup.show{opacity:1;transform:translate(-50%,-50%) scale(1.05)}
  #popup.fade{opacity:0;transform:translate(-50%,-80%) scale(1)}
  #powerBar{width:100%;max-width:500px;display:flex;justify-content:center;gap:8px;padding:2px}
  .power-btn{flex:1;max-width:110px;padding:8px 4px;border-radius:12px;
    border:2px solid rgba(255,255,255,.15);background:rgba(255,255,255,.06);
    color:#fff;font-size:11px;font-weight:600;cursor:pointer;
    display:flex;flex-direction:column;align-items:center;gap:2px}
  .power-btn:active{transform:scale(.94)}
  .power-btn .icon{font-size:18px}
  .power-btn .count{font-size:10px;color:#ffe500}
  .power-btn.armed{border-color:#ffe500;box-shadow:0 0 14px rgba(255,229,0,.7);
    background:rgba(255,229,0,.15)}
  #bottomBar{width:100%;max-width:500px;display:flex;justify-content:space-between;
    align-items:flex-end;gap:8px;padding:0 6px}
  #nextWrap{display:flex;flex-direction:column;align-items:center}
  #nextWrap .label{font-size:9px;color:#9a8ac0;letter-spacing:1px;margin-bottom:2px}
  #next{width:56px;height:56px;border-radius:10px;border:2px solid #ff50b4;background:#1a0a18}
  #hint{font-size:9px;color:#776;text-align:center;flex:1;padding-bottom:6px;line-height:1.4}
  .floatGift{position:absolute;font-size:28px;pointer-events:none;
    animation:giftFly 1.1s ease-out forwards;z-index:6}
  @keyframes giftFly{0%{transform:translateY(0) scale(.4) rotate(-20deg);opacity:0}
    30%{transform:translateY(-15px) scale(1.3) rotate(10deg);opacity:1}
    100%{transform:translateY(-80px) scale(.7);opacity:0}}
  #overlay{position:fixed;inset:0;background:rgba(5,5,15,.9);display:none;
    flex-direction:column;align-items:center;justify-content:center;
    z-index:30;padding:20px;text-align:center}
  #overlay.show{display:flex}
  #overlay h2{font-size:32px;margin:0 0 6px;color:#ff50b4;text-shadow:0 0 18px #ff50b4}
  #overlay p{margin:4px 0;color:#ccc;font-size:15px}
  #overlay .big{font-size:30px;color:#ffe500;margin:12px 0;text-shadow:0 0 16px #ffe500}
  #overlay .stars{font-size:34px;margin:6px 0;letter-spacing:4px}
  #overlay button{margin:8px 4px 0;padding:14px 36px;font-size:16px;font-weight:700;
    border:none;border-radius:40px;background:linear-gradient(90deg,#ff50b4,#8c50ff);
    color:#fff;cursor:pointer;box-shadow:0 6px 24px rgba(255,80,180,.5)}
  #overlay button:active{transform:scale(.94)}
  #overlay .ghost{background:transparent;border:2px solid rgba(255,255,255,.25);box-shadow:none}
  #toast{position:fixed;top:14px;left:50%;transform:translateX(-50%) translateY(-120px);
    background:linear-gradient(90deg,#8c50ff,#ff50b4);padding:12px 22px;border-radius:30px;
    font-size:14px;font-weight:600;z-index:50;box-shadow:0 8px 30px rgba(140,80,255,.7);
    transition:transform .4s ease;display:flex;gap:8px;align-items:center;white-space:nowrap}
  #toast.show{transform:translateX(-50%) translateY(0)}
</style>
</head>
<body>
<div id="app">
  <div id="startScreen">
    <h1>BLOCK DROP BLAST</h1>
    <div class="sub">💎 GEM WORLDS 💎</div>
    <div id="profileBar">
      <div class="pill">🏆 Best <b id="totalBest">0</b></div>
      <div class="pill">💎 <b id="totalGems">0</b></div>
    </div>
    <div class="chapter-title">CHOOSE YOUR WORLD</div>
    <div id="chapters"></div>
    <div id="startBtns">
      <button id="playBtn">▶ PLAY</button>
      <button class="miniBtn" id="soundToggle">🔊 ON</button>
      <button class="miniBtn" id="installBtn" style="display:none;">📲 Install</button>
    </div>
    <div style="margin-top:18px;">
      <a href="https://www.paypal.com/paypalme/YOURNAME" target="_blank" rel="noopener"
         style="display:inline-block;padding:12px 28px;border-radius:30px;
         background:linear-gradient(90deg,#0070ba,#003087);color:#fff;
         text-decoration:none;font-weight:700;font-size:14px;
         box-shadow:0 6px 20px rgba(0,112,186,.5);">
        💙 Support the Developer
      </a>
    </div>
  </div>

  <div id="gameScreen">
    <div id="topBar">
      <div class="stat"><b id="score">0</b><span>SCORE</span></div>
      <div class="stat"><b id="combo">x1</b><span>COMBO</span></div>
      <div class="stat"><b id="lines">0</b><span>LINES</span></div>
      <div class="stat"><b id="level">1</b><span>LEVEL</span></div>
      <div class="stat"><b id="gems">0</b><span>💎 GEMS</span></div>
    </div>
    <div id="midBar">
      <span id="themeName">🍩 BAKERY</span>
      <button id="pauseBtn">⏸ Pause</button>
    </div>
    <div id="gemBarWrap"><div id="gemBarFill"></div></div>
    <div id="boardWrap">
      <canvas id="board" width="480" height="480"></canvas>
      <div id="popup"></div>
    </div>
    <div id="powerBar">
      <button class="power-btn" id="pwBomb" data-power="bomb">
        <span class="icon">💣</span><span>Bomb</span><span class="count" id="cntBomb">0</span>
      </button>
      <button class="power-btn" id="pwRotate" data-power="rotate">
        <span class="icon">🔄</span><span>Rotate</span><span class="count" id="cntRotate">0</span>
      </button>
      <button class="power-btn" id="pwSwap" data-power="swap">
        <span class="icon">🔀</span><span>Swap</span><span class="count" id="cntSwap">0</span>
      </button>
    </div>
    <div id="bottomBar">
      <div id="nextWrap">
        <div class="label">NEXT</div>
        <canvas id="next" width="56" height="56"></canvas>
      </div>
      <div id="hint">Swipe to move • Tap to rotate • Swipe down to drop</div>
    </div>
  </div>

  <div id="overlay">
    <h2 id="ovTitle">GAME OVER</h2>
    <div class="stars" id="ovStars"></div>
    <p id="ovLine1"></p>
    <div class="big" id="ovLine2"></div>
    <p id="ovLine3"></p>
    <div>
      <button id="ovRestart">PLAY AGAIN</button>
      <button id="ovHome" class="ghost">HOME</button>
    </div>
  </div>

  <div id="toast"></div>
</div>

<script>
/* ============ CORE ============ */
const COLS=8,ROWS=8;
const CHAPTERS=[
  {id:'bakery',name:'Bakery',emoji:'🍩',need:0,
   palette:['#ff9ecf','#ffd36e','#b8e986','#7ecbff','#c9a0ff','#ff8a65'],
   melodies:[523.25,587.33,659.25,783.99,880]},
  {id:'winter',name:'Winter',emoji:'❄️',need:0,
   palette:['#bfe9ff','#8fd4ff','#e0f4ff','#b0c4ff','#d8e8ff','#7ecbff'],
   melodies:[523.25,659.25,783.99,1046.5,880]},
  {id:'ice',name:'Ice',emoji:'🧊',need:500,
   palette:['#a0fff0','#70ffe0','#d0ffff','#b0e0ff','#e0fff8','#50ffd0'],
   melodies:[587.33,739.99,880,1174.66,987.77]},
  {id:'sponge',name:'Sponge',emoji:'🧽',need:1500,
   palette:['#ffe500','#ffd000','#fff176','#ffeb3b','#fff59d','#ffc107'],
   melodies:[659.25,783.99,987.77,1318.51,1046.5]},
  {id:'candy',name:'Candy',emoji:'🍬',need:3000,
   palette:['#ff6ec7','#ffb3e6','#ffd1dc','#c850ff','#ffe500','#ff50b4'],
   melodies:[698.46,880,1046.5,1318.51,1174.66]},
  {id:'space',name:'Space',emoji:'🚀',need:5000,
   palette:['#8c50ff','#50b4ff','#b48cff','#00e5ff','#e0d0ff','#c850ff'],
   melodies:[440,554.37,659.25,880,739.99]}
];
const SHAPES={
  I:{cells:[[0,1],[1,1],[2,1],[3,1]],w:4},
  O:{cells:[[1,0],[2,0],[1,1],[2,1]],w:3},
  T:{cells:[[1,0],[0,1],[1,1],[2,1]],w:3},
  S:{cells:[[1,0],[2,0],[0,1],[1,1]],w:3},
  Z:{cells:[[0,0],[1,0],[1,1],[2,1]],w:3},
  J:{cells:[[0,0],[0,1],[1,1],[2,1]],w:3},
  L:{cells:[[2,0],[0,1],[1,1],[2,1]],w:3}
};
const KEYS=Object.keys(SHAPES);
const WORDS=['GOOD!','NICE!','GREAT!','SWEET!','BLAST!','WOW!','PERFECT!',
  'FANTASTIC!','AWESOME!','BRILLIANT!','SUPERB!','GEMTASTIC!','ON FIRE!',
  'UNSTOPPABLE!','MAGICAL!','DELICIOUS!','FROSTY!','SPONGY!','LEGENDARY!'];

let grid,cur,nextPiece,score,lines,level,combo,gems,maxCombo;
let dropTimer,dropInterval,paused,gameOver,chapter,best;
let lastTime=0,rafId=null,soundOn=true,audioCtx=null;
let powers,armedPower,totalLinesThisGame;

const board=document.getElementById('board');
const bctx=board.getContext('2d');
const nextCv=document.getElementById('next');
const nctx=nextCv.getContext('2d');
const $=id=>document.getElementById(id);

/* ============ AUDIO ============ */
function initAudio(){
  if(!audioCtx){try{audioCtx=new(window.AudioContext||window.webkitAudioContext)();}catch(e){audioCtx=null;}}
  if(audioCtx&&audioCtx.state==='suspended')audioCtx.resume();
}
function tone(f,d=0.18,t='sine',v=0.18,dl=0){
  if(!soundOn||!audioCtx)return;
  const t0=audioCtx.currentTime+dl;
  const o=audioCtx.createOscillator(),g=audioCtx.createGain();
  o.type=t;o.frequency.setValueAtTime(f,t0);
  g.gain.setValueAtTime(0,t0);
  g.gain.linearRampToValueAtTime(v,t0+0.02);
  g.gain.exponentialRampToValueAtTime(0.0001,t0+d);
  o.connect(g).connect(audioCtx.destination);
  o.start(t0);o.stop(t0+d+0.02);
}
function playMove(){tone(320,0.05,'square',0.05);}
function playRotate(){tone(480,0.06,'triangle',0.06);}
function playDrop(){tone(180,0.12,'sine',0.12);}
function playClear(n){
  const b=chapter.melodies;
  const s=n>=3?[0,1,2,3]:n===2?[0,2,3]:[0,2];
  s.forEach((i,k)=>{
    tone(b[i%b.length],0.22,'sine',0.16,k*0.06);
    tone(b[i%b.length]*2,0.18,'triangle',0.08,k*0.06+0.02);
  });
}
function playComboUp(n){const f=440+n*55;tone(f,0.15,'sine',0.16);tone(f*1.5,0.18,'triangle',0.1,0.05);}
function playGameOver(){[523.25,466.16,415.3,349.23].forEach((n,i)=>tone(n,0.35,'sine',0.18,i*0.15));}
function playPower(){tone(880,0.1,'square',0.1);tone(1320,0.15,'sine',0.1,0.05);}

let menuTimer=null;
function startMenuMelody(){
  if(!soundOn)return;initAudio();if(!audioCtx)return;
  const notes=[523.25,659.25,783.99,1046.5,783.99,659.25];let i=0;
  stopMenuMelody();
  menuTimer=setInterval(()=>{
    if(!soundOn)return;
    tone(notes[i%notes.length],0.4,'sine',0.1);
    tone(notes[i%notes.length]*0.5,0.5,'triangle',0.05,0.01);i++;
  },380);
}
function stopMenuMelody(){if(menuTimer){clearInterval(menuTimer);menuTimer=null;}}

/* ============ HELPERS ============ */
function makeGrid(){return Array.from({length:ROWS},()=>Array(COLS).fill(null));}
function randomPiece(){
  const k=KEYS[Math.floor(Math.random()*KEYS.length)];
  const s=SHAPES[k];
  return{key:k,color:chapter.palette[Math.floor(Math.random()*chapter.palette.length)],
    cells:s.cells.map(c=>[c[0],c[1]]),
    x:Math.floor((COLS-s.w)/2),y:0};
}
function rotateCells(cells){
  const r=cells.map(([x,y])=>[-y,x]);
  const mx=Math.min(...r.map(c=>c[0])),my=Math.min(...r.map(c=>c[1]));
  return r.map(([x,y])=>[x-mx,y-my]);
}
function collides(p,gx=p.x,gy=p.y,cells=p.cells){
  for(const[cx,cy]of cells){
    const x=gx+cx,y=gy+cy;
    if(x<0||x>=COLS||y>=ROWS)return true;
    if(y>=0&&grid[y][x])return true;
  }
  return false;
}
function roundRect(c,x,y,w,h,r){
  r=Math.min(r,w/2,h/2);c.beginPath();c.moveTo(x+r,y);
  c.arcTo(x+w,y,x+w,y+h,r);c.arcTo(x+w,y+h,x,y+h,r);
  c.arcTo(x,y+h,x,y,r);c.arcTo(x,y,x+w,y,r);c.closePath();
}
function drawCell(c,px,py,size,color,rad=5){
  c.fillStyle=color;roundRect(c,px+1.5,py+1.5,size-3,size-3,rad);c.fill();
  c.fillStyle='rgba(255,255,255,0.35)';roundRect(c,px+3,py+3,size-6,size*0.22,rad*0.6);c.fill();
  c.fillStyle='rgba(0,0,0,0.22)';roundRect(c,px+3,py+size-6,size-6,size*0.14,rad*0.6);c.fill();
}

/* ============ SPAWN/LOCK/CLEAR ============ */
function spawn(){
  cur=nextPiece||randomPiece();
  nextPiece=randomPiece();
  cur.x=Math.floor((COLS-SHAPES[cur.key].w)/2);cur.y=0;
  if(collides(cur)){endGame();return;}
  drawNext();
}
function lockPiece(){
  for(const[cx,cy]of cur.cells){
    const x=cur.x+cx,y=cur.y+cy;
    if(y>=0)grid[y][x]=cur.color;
  }
  clearLines();spawn();playDrop();
}
function clearLines(){
  let rows=[];
  for(let y=ROWS-1;y>=0;y--)if(grid[y].every(c=>c))rows.push(y);
  if(!rows.length){combo=0;updateStats();return;}
  rows.sort((a,b)=>a-b).forEach(y=>{grid.splice(y,1);grid.unshift(Array(COLS).fill(null));});
  combo++;maxCombo=Math.max(maxCombo,combo);
  const base=[0,10,30,60,100];
  score+=(base[Math.min(rows.length,4)]||150)*level*Math.max(1,combo);
  lines+=rows.length;totalLinesThisGame+=rows.length;
  const newLevel=Math.floor(lines/8)+1;
  if(newLevel>level){level=newLevel;showPopup('LEVEL '+level+'!','#ffe500');}
  gems+=rows.length*(1+Math.floor(combo/2));
  if(combo>=2){playComboUp(combo);showPopup('COMBO x'+combo+'!','#ff50b4');}
  if(rows.length>=2){setTimeout(()=>showPopup(WORDS[Math.floor(Math.random()*WORDS.length)],'#4ecca3'),250);}
  spawnGift(rows.length,combo);
  playClear(rows.length);
  if(Math.random()<0.35){powers.bomb++;updatePowerUI();showToast('💣 Bomb earned!');}
  updateStats();saveBest();
}
function showPopup(text,color){
  const el=$('popup');
  el.textContent=text;el.style.color=color||'#ffe500';
  el.classList.remove('fade');el.classList.add('show');
  clearTimeout(showPopup._t);
  showPopup._t=setTimeout(()=>{el.classList.remove('show');el.classList.add('fade');},900);
}
function spawnGift(rows,c){
  const wrap=$('boardWrap');
  const em=['🎁','💎','⭐','🏆','🎀','✨','💝','🍬'];
  const n=Math.min(6,rows+Math.floor(c/2));
  for(let i=0;i<n;i++){
    const el=document.createElement('div');
    el.className='floatGift';
    el.textContent=em[Math.floor(Math.random()*em.length)];
    el.style.left=(20+Math.random()*60)+'%';
    el.style.top=(30+Math.random()*40)+'%';
    el.style.animationDelay=(i*0.08)+'s';
    wrap.appendChild(el);
    setTimeout(()=>el.remove(),1200);
  }
}
function showToast(text){
  const t=$('toast');
  t.textContent=text;t.classList.add('show');
  clearTimeout(showToast._t);
  showToast._t=setTimeout(()=>t.classList.remove('show'),2200);
}

/* ============ DRAW ============ */
function draw(){
  const W=board.width,H=board.height,cell=W/COLS;
  bctx.fillStyle='rgba(10,8,22,0.92)';bctx.fillRect(0,0,W,H);
  bctx.strokeStyle='rgba(255,255,255,0.05)';bctx.lineWidth=1;
  for(let x=1;x<COLS;x++){bctx.beginPath();bctx.moveTo(x*cell,0);bctx.lineTo(x*cell,H);bctx.stroke();}
  for(let y=1;y<ROWS;y++){bctx.beginPath();bctx.moveTo(0,y*cell);bctx.lineTo(W,y*cell);bctx.stroke();}
  for(let y=0;y<ROWS;y++)for(let x=0;x<COLS;x++)
    if(grid[y][x])drawCell(bctx,x*cell,y*cell,cell,grid[y][x]);
  if(!cur)return;
  let gy=cur.y;
  while(!collides(cur,cur.x,gy+1))gy++;
  bctx.globalAlpha=0.22;
  for(const[cx,cy]of cur.cells){
    if(gy+cy>=0)drawCell(bctx,(cur.x+cx)*cell,(gy+cy)*cell,cell,cur.color);
  }
  bctx.globalAlpha=1;
  for(const[cx,cy]of cur.cells){
    if(cur.y+cy>=0)drawCell(bctx,(cur.x+cx)*cell,(cur.y+cy)*cell,cell,cur.color);
  }
  if(paused||gameOver){
    bctx.fillStyle='rgba(0,0,0,0.72)';bctx.fillRect(0,0,W,H);
    bctx.fillStyle=paused?'#8c50ff':'#ff50b4';
    bctx.font='bold 34px system-ui,sans-serif';bctx.textAlign='center';
    bctx.fillText(paused?'PAUSED':'GAME OVER',W/2,H/2);
  }
}
function drawNext(){
  const W=nextCv.width,H=nextCv.height;
  nctx.fillStyle='#1a0a18';nctx.fillRect(0,0,W,H);
  if(!nextPiece)return;
  const cells=nextPiece.cells;
  const w=Math.max(...cells.map(c=>c[0]))+1;
  const h=Math.max(...cells.map(c=>c[1]))+1;
  const size=Math.min((W-8)/w,(H-8)/h);
  const ox=(W-w*size)/2,oy=(H-h*size)/2;
  for(const[cx,cy]of cells)
    drawCell(nctx,ox+cx*size,oy+cy*size,size,nextPiece.color,3);
}

/* ============ LOOP ============ */
function loop(time){
  const dt=time-lastTime;lastTime=time;
  if(!paused&&!gameOver){
    dropTimer+=dt;
    dropInterval=Math.max(90,750-(level-1)*55);
    if(dropTimer>dropInterval){
      dropTimer=0;
      if(!collides(cur,cur.x,cur.y+1))cur.y++;
      else lockPiece();
    }
  }
  draw();
  rafId=requestAnimationFrame(loop);
}

/* ============ ACTIONS ============ */
function move(dx){
  if(paused||gameOver||!cur)return;
  if(!collides(cur,cur.x+dx,cur.y)){cur.x+=dx;playMove();}
}
function softDrop(){
  if(paused||gameOver||!cur)return;
  if(!collides(cur,cur.x,cur.y+1))cur.y++;
  else lockPiece();
  dropTimer=0;
}
function hardDrop(){
  if(paused||gameOver||!cur)return;
  while(!collides(cur,cur.x,cur.y+1))cur.y++;
  lockPiece();dropTimer=0;
}
function rotate(){
  if(paused||gameOver||!cur)return;
  const r=rotateCells(cur.cells);
  for(const k of[0,-1,1,-2,2]){
    if(!collides(cur,cur.x+k,cur.y,r)){
      cur.cells=r;cur.x+=k;playRotate();return;
    }
  }
}

/* ============ POWERS ============ */
function useBomb(){
  if(paused||gameOver||!cur||powers.bomb<=0)return;
  powers.bomb--;updatePowerUI();
  let targetY=cur.y;
  while(!collides(cur,cur.x,targetY+1))targetY++;
  const cx=cur.x+1,cy=targetY+1;
  for(let y=cy-1;y<=cy+1;y++)
    for(let x=cx-1;x<=cx+1;x++)
      if(x>=0&&x<COLS&&y>=0&&y<ROWS)grid[y][x]=null;
  playPower();showPopup('💥 BOOM!','#ff5050');
  for(let x=0;x<COLS;x++){
    const col=[];
    for(let y=0;y<ROWS;y++)if(grid[y][x])col.push(grid[y][x]);
    for(let y=0;y<ROWS;y++)grid[y][x]=null;
    for(let i=0;i<col.length;i++)grid[ROWS-col.length+i][x]=col[i];
  }
  clearLines();
}
function useSwap(){
  if(paused||gameOver||!cur||powers.swap<=0)return;
  powers.swap--;updatePowerUI();
  const tmp=cur;cur=nextPiece;nextPiece=tmp;
  cur.x=Math.floor((COLS-SHAPES[cur.key].w)/2);cur.y=0;
  if(collides(cur)){end