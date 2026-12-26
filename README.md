# wildlands-game
from pathlib import Path
p=Path("/mnt/data/wildlands_mobile_fps.html")
html=r'''<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="theme-color" content="#111a16">
<title>WILDLANDS FPS</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#111a16;color:#fff;font-family:system-ui,sans-serif;touch-action:none}#screen{position:fixed;inset:0;width:100%;height:100%;display:block}#hud{position:fixed;inset:0;pointer-events:none;text-shadow:0 2px 4px #000}#stats{position:absolute;top:10px;left:12px;right:12px;display:flex;justify-content:space-between;gap:8px;font-size:13px;font-weight:800}.badge{background:#07120dcc;border:1px solid #ffffff44;border-radius:10px;padding:7px 10px}#aim{position:absolute;left:50%;top:50%;width:20px;height:20px;transform:translate(-50%,-50%)}#aim:before,#aim:after{content:"";position:absolute;background:white;box-shadow:0 1px 3px #000}#aim:before{width:2px;height:20px;left:9px}#aim:after{height:2px;width:20px;top:9px}#stick{position:absolute;left:18px;bottom:18px;width:138px;height:138px;border:2px solid #ffffff77;border-radius:50%;background:#07121d88;pointer-events:auto}#knob{position:absolute;width:58px;height:58px;left:38px;top:38px;border-radius:50%;background:#dceeffcc;border:2px solid white}#fire{position:absolute;right:20px;bottom:28px;width:88px;height:88px;border-radius:50%;border:2px solid white;background:#d84939e8;color:white;font-size:15px;font-weight:900;pointer-events:auto}#message{position:absolute;left:50%;top:20%;transform:translateX(-50%);font-weight:900;font-size:18px;white-space:nowrap}#help{position:absolute;bottom:9px;left:50%;transform:translateX(-50%);font-size:10px;color:#ffffffbb;white-space:nowrap;text-align:center}#start{position:fixed;inset:0;z-index:10;display:flex;align-items:center;justify-content:center;padding:20px;background:#07120dec;text-align:center}#card{width:min(440px,100%);padding:24px;border-radius:20px;background:#172a23;border:1px solid #ffffff44}h1{font-size:30px;letter-spacing:2px;margin:0 0 8px}p{font-size:14px;line-height:1.5;color:#d0ded6}#go{border:0;border-radius:12px;padding:15px 25px;background:#63df91;color:#092013;font-size:17px;font-weight:900;touch-action:manipulation}#rotate{display:none;position:fixed;inset:0;z-index:5;background:#101820;align-items:center;justify-content:center;text-align:center;padding:25px}@media(orientation:portrait){#rotate{display:flex}}@media(orientation:landscape){#rotate{display:none}}
</style>
</head>
<body>
<canvas id="screen"></canvas>
<div id="hud">
 <div id="stats"><div class="badge">❤️ <span id="hp">100</span></div><div class="badge">УБИЙСТВА: <span id="kills">0</span></div><div class="badge">ПАТРОНЫ: ∞</div></div>
 <div id="aim"></div><div id="message"></div>
 <div id="stick"><div id="knob"></div></div>
 <button id="fire" type="button">ОГОНЬ</button>
 <div id="help">Джойстик — ходьба · Веди пальцем по правой части — обзор</div>
</div>
<div id="rotate">📱<br><br><b>Поверни телефон горизонтально</b></div>
<div id="start"><div id="card"><h1>WILDLANDS</h1><b>Мобильная стрелялка от первого лица</b><p>Открытая местность, враги, стрельба и сенсорное управление. Слева — движение, справа — обзор, красная кнопка — огонь.</p><p>Эта версия работает без загрузки внешних 3D-библиотек.</p><button id="go" type="button">НАЧАТЬ ИГРУ</button></div></div>
<script>
(()=>{
const canvas=document.getElementById('screen'),ctx=canvas.getContext('2d');
const $=id=>document.getElementById(id);
let W=0,H=0,started=false,last=0,player={x:0,y:0,a:0,hp:100},move={x:0,y:0},joy=null,look=null,shoot=false,kills=0,enemies=[],flash=0;
const mapW=32,mapH=32,world=Array.from({length:mapH},()=>Array(mapW).fill(0));
function rand(a,b){return a+Math.random()*(b-a)}
// Procedural open landscape: sparse tree trunks and rock clusters.
for(let y=2;y<30;y++)for(let x=2;x<30;x++)if(Math.random()<.055 && !(x>12&&x<19&&y>12&&y<20))world[y][x]=1;
function spawn(){let a=rand(0,Math.PI*2),d=rand(9,17);enemies.push({x:player.x+Math.cos(a)*d,y:player.y+Math.sin(a)*d,hp:2,cool:0})}
for(let i=0;i<9;i++)spawn();
function resize(){W=canvas.width=innerWidth;H=canvas.height=innerHeight}
addEventListener('resize',resize);resize();
function wall(x,y){let ix=Math.floor(x),iy=Math.floor(y);return ix<0||iy<0||ix>=mapW||iy>=mapH||world[iy][ix]===1}
function cast(a){let d=0;while(d<24){d+=.035;if(wall(player.x+Math.cos(a)*d,player.y+Math.sin(a)*d))return d}return 24}
function draw(){
 if(!started)return;
 const horizon=H*.48;
 let sky=ctx.createLinearGradient(0,0,0,horizon);sky.addColorStop(0,'#6ba4bd');sky.addColorStop(1,'#c7d7bd');ctx.fillStyle=sky;ctx.fillRect(0,0,W,horizon);
 let grd=ctx.createLinearGradient(0,horizon,0,H);grd.addColorStop(0,'#738e4d');grd.addColorStop(1,'#344a2a');ctx.fillStyle=grd;ctx.fillRect(0,horizon,W,H-horizon);
 // distant horizon silhouettes
 ctx.fillStyle='#526e4a';for(let i=0;i<18;i++){let x=i*W/17;ctx.beginPath();ctx.arc(x,horizon+rand(-12,10),rand(18,42),Math.PI,0);ctx.fill()}
 const fov= Math.PI/2.7,depth=[];
 for(let x=0;x<W;x+=2){let a=player.a+(x/W-.5)*fov,d=cast(a);depth[x]=d;let corrected=d*Math.cos(a-player.a),height=Math.min(H*1.5,H*.82/corrected);let shade=Math.max(45,135-corrected*5);ctx.fillStyle=`rgb(${shade*.65},${shade},${shade*.48})`;ctx.fillRect(x,horizon-height/2,2,height);ctx.fillStyle='rgba(20,30,18,.18)';ctx.fillRect(x,horizon-height/2,2,2)}
 // sprite-like enemies, nearest first
 const ordered=enemies.slice().sort((a,b)=>Math.hypot(b.x-player.x,b.y-player.y)-Math.hypot(a.x-player.x,a.y-player.y));
 for(const e of ordered){let dx=e.x-player.x,dy=e.y-player.y,dist=Math.hypot(dx,dy),ang=Math.atan2(dy,dx)-player.a;while(ang>Math.PI)ang-=2*Math.PI;while(ang< -Math.PI)ang+=2*Math.PI;if(Math.abs(ang)>fov*.62||dist<.25)continue;
 let sx=(.5+ang/fov)*W,sz=Math.min(H*.7,H*.7/dist),sy=horizon-sz*.48;
 let col=Math.floor(sx/2)*2;if(depth[col]!==undefined&&depth[col]<dist*.88)continue;
 ctx.fillStyle='#382a22';ctx.fillRect(sx-sz*.13,sy+sz*.52,sz*.1,sz*.38);ctx.fillRect(sx+sz*.03,sy+sz*.52,sz*.1,sz*.38);
 ctx.fillStyle='#9a493b';ctx.fillRect(sx-sz*.22,sy+sz*.22,sz*.44,sz*.4);
 ctx.fillStyle='#c99673';ctx.beginPath();ctx.arc(sx,sy+sz*.14,sz*.13,0,Math.PI*2);ctx.fill();
 ctx.fillStyle='#222';ctx.fillRect(sx-sz*.17,sy+sz*.1,sz*.34,sz*.045);
 ctx.fillStyle='#242a2c';ctx.fillRect(sx+sz*.05,sy+sz*.42,sz*.32,sz*.055);
 }
 // simple weapon silhouette
 ctx.fillStyle='#20272a';ctx.fillRect(W*.48,H*.82,W*.12,H*.18);ctx.fillStyle='#59636a';ctx.fillRect(W*.515,H*.78,W*.07,H*.12);
 if(flash>0){ctx.fillStyle='#ffe9a1';ctx.beginPath();ctx.arc(W*.55,H*.75,20+Math.random()*12,0,Math.PI*2);ctx.fill();flash--}
}
function shootNow(){let best=null,bestDist=1e9;for(const e of enemies){let dx=e.x-player.x,dy=e.y-player.y,d=Math.hypot(dx,dy),a=Math.atan2(dy,dx)-player.a;while(a>Math.PI)a-=2*Math.PI;while(a< -Math.PI)a+=2*Math.PI;if(Math.abs(a)<.09&&d<bestDist&&d<18&&cast(player.a+a)>.9*d){best=e;bestDist=d}}
 flash=5;if(best){best.hp--;if(best.hp<=0){enemies=enemies.filter(e=>e!==best);kills++;$('kills').textContent=kills;if(enemies.length<9)spawn();$('message').textContent='ПРОТИВНИК УСТРАНЁН';setTimeout(()=>$('message').textContent='',700)}}}
function update(dt){let speed=3.6,fx=-move.y,side=move.x;let nx=player.x+(Math.cos(player.a)*fx-Math.sin(player.a)*side)*speed*dt,ny=player.y+(Math.sin(player.a)*fx+Math.cos(player.a)*side)*speed*dt;if(!wall(nx,player.y))player.x=nx;if(!wall(player.x,ny))player.y=ny;
 for(const e of enemies){let dx=player.x-e.x,dy=player.y-e.y,d=Math.hypot(dx,dy);if(d>1.5){let vx=dx/d*dt*.65,vy=dy/d*dt*.65;if(!wall(e.x+vx,e.y))e.x+=vx;if(!wall(e.x,e.y+vy))e.y+=vy}else{e.cool-=dt;if(e.cool<=0){e.cool=1.2;player.hp=Math.max(0,player.hp-4);$('hp').textContent=player.hp;if(player.hp===0){started=false;$('start').style.display='flex';$('go').textContent='ИГРАТЬ СНОВА';$('message').textContent='ТЫ ПРОИГРАЛ'}}}}
}
function loop(t){let dt=Math.min((t-last)/1000||0,.05);last=t;if(started){update(dt);draw()}requestAnimationFrame(loop)}
requestAnimationFrame(loop);
function startGame(){player={x:16,y:16,a:0,hp:100};kills=0;enemies=[];for(let i=0;i<9;i++)spawn();$('hp').textContent='100';$('kills').textContent='0';$('go').textContent='НАЧАТЬ ИГРУ';$('start').style.display='none';started=true;last=performance.now();try{if(document.documentElement.requestFullscreen)document.documentElement.requestFullscreen().catch(()=>{})}catch(e){}}
$('go').addEventListener('click',e=>{e.preventDefault();startGame()});
const stick=$('stick'),knob=$('knob');
stick.addEventListener('pointerdown',e=>{joy=e.pointerId;stick.setPointerCapture(joy);joyMove(e)});
stick.addEventListener('pointermove',e=>{if(e.pointerId===joy)joyMove(e)});
function joyMove(e){let r=stick.getBoundingClientRect(),dx=e.clientX-r.left-r.width/2,dy=e.clientY-r.top-r.height/2,l=Math.hypot(dx,dy),m=40;if(l>m){dx*=m/l;dy*=m/l}move={x:dx/m,y:dy/m};knob.style.transform=`translate(${dx}px,${dy}px)`}
function joyEnd(e){if(e.pointerId===joy){joy=null;move={x:0,y:0};knob.style.transform=''}}
stick.addEventListener('pointerup',joyEnd);stick.addEventListener('pointercancel',joyEnd);
$('fire').addEventListener('pointerdown',e=>{e.preventDefault();shoot=true;shootNow()});$('fire').addEventListener('pointerup',()=>shoot=false);$('fire').addEventListener('pointercancel',()=>shoot=false);$('fire').addEventListener('pointerleave',()=>shoot=false);
document.addEventListener('pointerdown',e=>{if(started&&e.clientX>innerWidth*.36&&e.target!==$('fire')&&e.target!==stick){look=e.pointerId;lookX=e.clientX;lookY=e.clientY}});
let lookX=0,lookY=0;
document.addEventListener('pointermove',e=>{if(e.pointerId===look&&started){player.a+=(e.clientX-lookX)*.006;lookX=e.clientX;lookY=e.clientY}});
document.addEventListener('pointerup',e=>{if(e.pointerId===look)look=null});
})();
</script>
</body></html>'''
p.write_text(html,encoding="utf-8")
print("Создана автономная версия без внешних библиотек.")
