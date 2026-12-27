<!DOCTYPE html>
<html lang="ru"><head><meta charset="UTF-8"><title>Гномики и зомби</title>
<style>
  body{margin:0;background:#1c2418;font-family:Arial,sans-serif;color:#f2f2f2;overflow:hidden}
  #hud{position:fixed;top:10px;left:12px;font-size:16px;font-weight:bold;z-index:5}
  #msg{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);font-size:22px;font-weight:bold;z-index:5;text-align:center;display:none}
  canvas{display:block;cursor:crosshair}
</style></head><body>
<div id="hud">Убито зомби: <span id="sc">0</span> &nbsp;|&nbsp; Живые гномики: <span id="gn">8</span></div>
<div id="msg"></div>
<canvas id="c"></canvas>
<script>
const W=800,H=500,canvas=document.getElementById('c'),ctx=canvas.getContext('2d');
canvas.width=W;canvas.height=H;
const GNOM=8,ZOMBIE=6,GS=3,ZS=2,HIT=18;
let gnomes=[],zombies=[],score=0,over=false;

function mk(x,y,s){return {x,y,dx:s*(Math.random()>0.5?1:-1),dy:s*(Math.random()>0.5?1:-1),alive:true};}

function init(){
  gnomes=[];zombies=[];score=0;over=false;
  for(let i=0;i<GNOM;i++){const g=mk(40+Math.random()*(W-80),40+Math.random()*(H-80),GS);gnomes.push(g);}
  for(let i=0;i<ZOMBIE;i++){const z=mk(40+Math.random()*(W-80),40+Math.random()*(H-80),ZS);z.hp=3;zombies.push(z);}
  document.getElementById('sc').textContent=0;
}

function draw(){
  ctx.fillStyle='#2e3b2c';ctx.fillRect(0,0,W,H);
  for(const g of gnomes){
    if(!g.alive)continue;
    ctx.beginPath();ctx.arc(g.x,g.y,10,0,7);ctx.fillStyle='#5b8fb9';ctx.fill();
    ctx.beginPath();ctx.moveTo(g.x-6,g.y-12);ctx.lineTo(g.x+6,g.y-12);ctx.lineTo(g.x+3,g.y-20);ctx.lineTo(g.x-3,g.y-20);ctx.closePath();
    ctx.fillStyle='#7b3f2e';ctx.fill();
  }
  for(const z of zombies){
    if(z.hp<=0)continue;
    ctx.fillStyle='#6b7b4b';ctx.fillRect(z.x-11,z.y-11,22,22);
    ctx.fillStyle='#1b1b1b';ctx.fillRect(z.x-4,z.y-4,3,3);ctx.fillRect(z.x+1,z.y-4,3,3);
  }
  document.getElementById('gn').textContent=gnomes.filter(g=>g.alive).length;
}

function update(){
  if(over)return;
  for(const g of gnomes){
    if(!g.alive)continue;
    let flee=false;
    for(const z of zombies){
      if(z.hp<=0)continue;
      const dx=g.x-z.x,dy=g.y-z.y;
      if(dx*dx+dy*dy<14400){flee=true;g.dx=2.5*(dx>0?1:-1);g.dy=2.5*(dy>0?1:-1);break;}
    }
    if(!flee){g.dx+=Math.random()*0.8-0.4;g.dy+=Math.random()*0.8-0.4;
      g.dx=Math.max(-GS,Math.min(GS,g.dx));g.dy=Math.max(-GS,Math.min(GS,g.dy));}
    g.x+=g.dx;g.y+=g.dy;
    if(g.x<15){g.x=15;g.dx*=-1;}if(g.x>W-15){g.x=W-15;g.dx*=-1;}
    if(g.y<15){g.y=15;g.dy*=-1;}if(g.y>H-15){g.y=H-15;g.dy*=-1;}
  }
  for(const z of zombies){
    if(z.hp<=0)continue;
    let best=null,bd=1e9;
    for(const g of gnomes){if(!g.alive)continue;const dx=g.x-z.x,dy=g.y-z.y,d=dx*dx+dy*dy;if(d<bd){bd=d;best=g;}}
    if(best){const dx=best.x-z.x,dy=best.y-z.y,d=Math.hypot(dx,dy);if(d>0.5){z.dx=ZS*dx/d;z.dy=ZS*dy/d;}}
    z.x+=z.dx;z.y+=z.dy;
    if(z.x<15){z.x=15;z.dx*=-1;}if(z.x>W-15){z.x=W-15;z.dx*=-1;}
    if(z.y<15){z.y=15;z.dy*=-1;}if(z.y>H-15){z.y=H-15;z.dy*=-1;}
  }
  for(const z of zombies){
    if(z.hp<=0)continue;
    for(const g of gnomes){if(!g.alive)continue;const dx=g.x-z.x,dy=g.y-z.y;if(dx*dx+dy*dy<676)g.alive=false;}
  }
  zombies=zombies.filter(z=>z.hp>0);
  const alive=gnomes.filter(g=>g.alive).length;
  if(alive===0||zombies.length===0){over=true;
    const m=document.getElementById('msg');
    m.style.display='block';
    m.textContent=alive===0?'Зомби съели всех гномиков!':'Гномики спасены! Убито зомби: '+score+'  —  нажми R заново';}
  draw();
}

canvas.addEventListener('click',e=>{
  if(over)return;
  const r=canvas.getBoundingClientRect();
  const cx=e.clientX-r.left,cy=e.clientY-r.top;
  for(const z of zombies){
    if(z.hp<=0)continue;
    const dx=cx-z.x,dy=cy-z.y;
    if(dx*dx+dy*dy<HIT*HIT){z.hp--;if(z.hp<=0)score++;
      document.getElementById('sc').textContent=score;break;}
  }
});

document.addEventListener('keydown',e=>{if(e.key==='r'||e.key==='R'){init();document.getElementById('msg').style.display='none';}});

init();draw();setInterval(update,40);
</script></body></html>
