<!-- Paintball: Single-file HTML5 game
     - Save this as paintball.html and open in a modern browser.
     - Controls:
         * WASD to move (or arrow keys)
         * Mouse to aim
         * Left-click to shoot (or Space)
         * R to restart
     - Features: player + AI bots, paintball projectiles, splatter decals, scoring, simple physics
-->

<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Paintball</title>
<style>
  html,body{height:100%;margin:0;background:#111;color:#eee;font-family:system-ui,Segoe UI,Roboto,Helvetica,Arial}
  #gameWrap{display:flex;flex-direction:column;align-items:center;padding:12px}
  canvas{background:linear-gradient(#2a2a2a,#111);border-radius:8px;box-shadow:0 6px 30px rgba(0,0,0,0.7)}
  #hud{width:100%;max-width:960px;display:flex;justify-content:space-between;align-items:center;margin-top:8px}
  #scoreboard{display:flex;gap:14px;align-items:center}
  .score{background:rgba(255,255,255,0.03);padding:6px 10px;border-radius:8px}
  #info{opacity:0.85;font-size:13px}
  button{background:#0b7;padding:8px 12px;border:none;border-radius:8px;cursor:pointer}
  small{opacity:0.7}
</style>
</head>
<body>
<div id="gameWrap">
  <canvas id="c" width="960" height="600"></canvas>
  <div id="hud">
    <div id="scoreboard"></div>
    <div id="info">WASD/arrows to move • Mouse to aim • Click/Space to shoot • R to restart</div>
  </div>
</div>

<script>
// --- Constants ---
const CANVAS = document.getElementById('c');
const ctx = CANVAS.getContext('2d');
let W = CANVAS.width, H = CANVAS.height;

const PLAYER_RADIUS = 14;
const BOT_COUNT = 4;
const PROJECTILE_SPEED = 700; // px/sec
const PROJECTILE_RADIUS = 5;
const RELOAD_TIME = 0.32; // seconds
const SPLAT_LIFETIME = 12; // seconds

// --- Utilities ---
function now(){return performance.now()/1000}
function clamp(v,a,b){return Math.max(a,Math.min(b,v));}
function rand(min,max){return Math.random()*(max-min)+min}
function dist(a,b){let dx=a.x-b.x, dy=a.y-b.y; return Math.hypot(dx,dy);} 

// --- Game state ---
let keys = {};
let mouse = {x:W/2,y:H/2,down:false};
let lastTime = now();
let running = true;
let entities = {players:[],projectiles:[],splats:[]};

// --- Classes ---
class Player{
  constructor(x,y,color,name='Player',isBot=false){
    this.x=x; this.y=y; this.vx=0; this.vy=0; this.color=color; this.name=name;
    this.radius=PLAYER_RADIUS; this.speed=220; this.health=100; this.score=0;
    this.reload=0; this.isBot=isBot; this.targetTimer=rand(0.5,1.5);
  }
  update(dt){
    if(this.isBot){ this._ai(dt); }
    // simple movement
    this.x += this.vx*dt; this.y += this.vy*dt;
    // friction
    this.vx *= 0.98; this.vy *= 0.98;
    // clamp to arena
    this.x = clamp(this.x, this.radius, W-this.radius);
    this.y = clamp(this.y, this.radius, H-this.radius);
    this.reload = Math.max(0, this.reload - dt);
  }
  tryShoot(targetX,targetY){
    if(this.reload>0) return false;
    this.reload = RELOAD_TIME;
    let ang = Math.atan2(targetY - this.y, targetX - this.x);
    let vx = Math.cos(ang)*PROJECTILE_SPEED;
    let vy = Math.sin(ang)*PROJECTILE_SPEED;
    entities.projectiles.push(new Projectile(this.x + Math.cos(ang)*(this.radius+PROJECTILE_RADIUS+2), this.y + Math.sin(ang)*(this.radius+PROJECTILE_RADIUS+2), vx,vy,this));
    return true;
  }
  hit(amount, by){
    // paintball doesn't kill instantly; just score and splat
    this.health -= amount;
    if(this.health <= 0){
      by.score += 1;
      spawnSplat(this.x,this.y,by.color);
      // respawn
      this.health = 100;
      this.x = rand(40,W-40); this.y = rand(40,H-40);
    }
  }
  _ai(dt){
    this.targetTimer -= dt;
    if(this.targetTimer<=0){
      // decide movement and shooting target
      this.targetTimer = rand(0.4,1.4);
      // move towards random point or nearest enemy
      let enemies = entities.players.filter(p=>p!==this);
      let nearest = enemies.sort((a,b)=>dist(this,a)-dist(this,b))[0];
      if(nearest && Math.random()<0.8){
        // approach with some strafe
        let ang = Math.atan2(nearest.y - this.y, nearest.x - this.x);
        this.vx += Math.cos(ang)*this.speed* (Math.random()*0.6+0.2);
        this.vy += Math.sin(ang)*this.speed* (Math.random()*0.6+0.2);
        // occasionally dodge
        if(Math.random()<0.5){
          let s = (Math.random()*2-1)*60;
          this.vx += Math.cos(ang+Math.PI/2)*s;
          this.vy += Math.sin(ang+Math.PI/2)*s;
        }
        // try to shoot
        if(Math.random()<0.9) this.tryShoot(nearest.x + rand(-10,10), nearest.y + rand(-10,10));
      } else {
        this.vx += rand(-1,1)*this.speed*0.7;
        this.vy += rand(-1,1)*this.speed*0.7;
      }
    }
  }
  draw(ctx){
    // body
    ctx.save();
    ctx.beginPath(); ctx.fillStyle=this.color; ctx.globalAlpha=0.95;
    ctx.arc(this.x,this.y,this.radius,0,Math.PI*2); ctx.fill();
    ctx.globalAlpha=1;
    // outline
    ctx.lineWidth=2; ctx.strokeStyle='rgba(0,0,0,0.45)'; ctx.stroke();
    // name
    ctx.fillStyle='rgba(255,255,255,0.9)'; ctx.font='12px system-ui'; ctx.textAlign='center';
    ctx.fillText(this.name, this.x, this.y - this.radius - 8);
    // health bar
    ctx.fillStyle='rgba(0,0,0,0.4)'; ctx.fillRect(this.x-20,this.y+this.radius+6,40,6);
    ctx.fillStyle='lime'; ctx.fillRect(this.x-20,this.y+this.radius+6,40*(this.health/100),6);
    ctx.restore();
  }
}

class Projectile{
  constructor(x,y,vx,vy,owner){this.x=x;this.y=y;this.vx=vx;this.vy=vy;this.owner=owner;this.r=PROJECTILE_RADIUS;this.alive=true;this.travel=0;}
  update(dt){
    this.x += this.vx*dt; this.y += this.vy*dt; this.travel += Math.hypot(this.vx*dt,this.vy*dt);
    // bounce off walls slightly (paintballs can bounce)
    if(this.x<=this.r || this.x>=W-this.r){ this.vx *= -0.6; this.x = clamp(this.x,this.r,W-this.r);} 
    if(this.y<=this.r || this.y>=H-this.r){ this.vy *= -0.6; this.y = clamp(this.y,this.r,H-this.r);} 
    // collision with players
    for(let p of entities.players){
      if(p===this.owner) continue; // no self-hit
      if(dist(this,p) < p.radius + this.r){
        // splat and damage
        spawnSplat(this.x,this.y,this.owner.color);
        p.hit(60, this.owner);
        this.alive=false; break;
      }
    }
    // lifetime
    if(this.travel > 2500) this.alive=false;
  }
  draw(ctx){
    ctx.save(); ctx.beginPath(); ctx.fillStyle='white'; ctx.globalAlpha=1; ctx.arc(this.x,this.y,this.r,0,Math.PI*2); ctx.fill();
    ctx.beginPath(); ctx.fillStyle='rgba(0,0,0,0.2)'; ctx.arc(this.x,this.y,this.r-1,0,Math.PI*2); ctx.fill();
    ctx.restore();
  }
}

class Splat{
  constructor(x,y,color){ this.x=x; this.y=y; this.color=color; this.radius=rand(12,40); this.time=now(); this.rot = rand(0,Math.PI*2); this.alpha=1; this.id=Math.random().toString(36).slice(2,8); }
  update(dt){
    let age = now()-this.time; if(age > SPLAT_LIFETIME) this.alpha = Math.max(0, 1 - (age-SPLAT_LIFETIME));
  }
  draw(ctx){
    ctx.save(); ctx.translate(this.x,this.y); ctx.rotate(this.rot);
    // draw blob with radial gradient
    let g = ctx.createRadialGradient(0,0, this.radius*0.1, 0,0,this.radius);
    g.addColorStop(0, this.color);
    g.addColorStop(1, 'rgba(0,0,0,0)');
    ctx.globalAlpha = Math.max(0, this.alpha*0.95);
    ctx.beginPath(); ctx.ellipse(0,0,this.radius,this.radius*0.6,0,0,Math.PI*2); ctx.fillStyle=g; ctx.fill();
    ctx.restore();
  }
}

// --- Helpers ---
function spawnSplat(x,y,color){ entities.splats.push(new Splat(x,y,color)); }

// --- Setup players ---
function resetGame(){
  entities.players = [];
  entities.projectiles = [];
  entities.splats = [];
  // main player
  let p = new Player(W/2, H/2, '#00AEEF', 'You', false);
  entities.players.push(p);
  // bots
  let colors = ['#FF3B30','#FF9500','#34C759','#AF52DE','#FFD60A'];
  for(let i=0;i<BOT_COUNT;i++){
    let b = new Player(rand(60,W-60), rand(60,H-60), colors[i%colors.length], 'Bot'+(i+1), true);
    entities.players.push(b);
  }
}

resetGame();

// --- Input ---
window.addEventListener('keydown', e=>{ keys[e.key.toLowerCase()] = true; if(e.key===' '){ mouse.down=true; } if(e.key.toLowerCase()==='r'){ resetGame(); } });
window.addEventListener('keyup', e=>{ keys[e.key.toLowerCase()] = false; if(e.key===' '){ mouse.down=false; } });
CANVAS.addEventListener('mousemove', e=>{ const r = CANVAS.getBoundingClientRect(); mouse.x = (e.clientX - r.left) * (CANVAS.width / r.width); mouse.y = (e.clientY - r.top) * (CANVAS.height / r.height); });
CANVAS.addEventListener('mousedown', e=>{ mouse.down = true; });
window.addEventListener('mouseup', e=>{ mouse.down = false; });

// resize handling
function fitCanvas(){ const wrap = document.getElementById('gameWrap'); let maxW = Math.min(window.innerWidth-40, 1100); let scale = Math.min(maxW / 960, (window.innerHeight-160)/600, 1); CANVAS.style.width = Math.round(960*scale)+'px'; CANVAS.style.height = Math.round(600*scale)+'px'; }
window.addEventListener('resize', fitCanvas); fitCanvas();

// --- Game loop ---
function update(dt){
  // player input -> first player
  let player = entities.players[0];
  let acc = player.speed;
  let mvx=0,mvy=0;
  if(keys['w'] || keys['arrowup']) mvy -= 1;
  if(keys['s'] || keys['arrowdown']) mvy += 1;
  if(keys['a'] || keys['arrowleft']) mvx -= 1;
  if(keys['d'] || keys['arrowright']) mvx += 1;
  let len = Math.hypot(mvx,mvy) || 1; mvx/=len; mvy/=len;
  player.vx += mvx*acc*dt*1.2; player.vy += mvy*acc*dt*1.2;
  // aim and shoot
  if(mouse.down){ player.tryShoot(mouse.x, mouse.y); }

  // update all
  for(let p of entities.players) p.update(dt);
  for(let pr of entities.projectiles) pr.update(dt);
  for(let s of entities.splats) s.update(dt);
  // remove dead projectiles
  entities.projectiles = entities.projectiles.filter(p=>p.alive);
  // trim old splats
  entities.splats = entities.splats.filter(s=> (now()-s.time) < (SPLAT_LIFETIME+2) );
}

function draw(){
  ctx.clearRect(0,0,W,H);
  // draw ground texture subtle
  drawGrid();
  // splats (under players)
  for(let s of entities.splats) s.draw(ctx);
  // projectiles
  for(let pr of entities.projectiles) pr.draw(ctx);
  // players
  for(let p of entities.players) p.draw(ctx);
  // crosshair
  drawCrosshair();
  // HUD scoreboard
  renderScoreboard();
}

function drawGrid(){
  ctx.save();
  ctx.globalAlpha=0.06; ctx.strokeStyle='#fff'; ctx.lineWidth=1;
  let step = 32;
  for(let x=0;x<W;x+=step){ ctx.beginPath(); ctx.moveTo(x,0); ctx.lineTo(x,H); ctx.stroke(); }
  for(let y=0;y<H;y+=step){ ctx.beginPath(); ctx.moveTo(0,y); ctx.lineTo(W,y); ctx.stroke(); }
  ctx.restore();
}

function drawCrosshair(){
  ctx.save(); ctx.beginPath(); ctx.lineWidth=2; ctx.strokeStyle='rgba(255,255,255,0.9)'; ctx.moveTo(mouse.x-8, mouse.y); ctx.lineTo(mouse.x+8, mouse.y); ctx.moveTo(mouse.x, mouse.y-8); ctx.lineTo(mouse.x, mouse.y+8); ctx.stroke(); ctx.restore();
}

function renderScoreboard(){
  const sb = document.getElementById('scoreboard'); sb.innerHTML='';
  // sort players by score
  let list = [...entities.players].sort((a,b)=>b.score-a.score);
  for(let p of list){
    let dom = document.createElement('div'); dom.className='score'; dom.style.borderLeft = `6px solid ${p.color}`;
    dom.innerHTML = `<strong>${p.name}</strong> <br><small>Score: ${p.score} • HP: ${Math.round(p.health)}</small>`;
    sb.appendChild(dom);
  }
}

function loop(){
  let t = now(); let dt = Math.min(0.033, t - lastTime); lastTime = t;
  update(dt); draw();
  requestAnimationFrame(loop);
}

requestAnimationFrame(loop);

// tweakable settings in console
window.PAINTBALL = { entities, reset: resetGame, addBot(){ entities.players.push(new Player(rand(60,W-60),rand(60,H-60), '#'+Math.floor(Math.random()*16777215).toString(16).padStart(6,'0'),'BotX', true)); } };

</script>
</body>
</html>
cordova build android

