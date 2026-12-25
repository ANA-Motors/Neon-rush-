# Neon-rush-

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NEON RUSH</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#080b19;color:white;
 font-family:Arial,sans-serif;text-align:center;
}
header{padding:18px}
h1{font-size:35px;color:#9d73ff;text-shadow:0 0 18px #763dff}
.panel{
 max-width:440px;margin:12px auto;padding:15px;
 background:#151b33;border-radius:15px;
}
input{
 background:#090e20;color:white;border:1px solid #555;
 padding:12px;border-radius:8px;width:65%;
}
button{
 border:0;border-radius:9px;padding:12px 18px;
 background:#743cff;color:white;font-weight:bold;
 cursor:pointer;margin:4px;
}
button:active{transform:scale(.96)}
.stats{display:flex;justify-content:space-around}
canvas{
 width:100%;max-width:360px;height:auto;
 background:#090e20;border:2px solid #414b79;
 border-radius:14px;touch-action:pan-y;
}
#gameover{display:none}
.controls button{font-size:25px;width:100px}
li{padding:7px;border-bottom:1px solid #343b58}
small{color:#aeb7d5}
</style>
</head>
<body>

<header>
<h1>⚡ NEON RUSH</h1>
<p>DODGE • COLLECT • SURVIVE</p>
</header>

<div class="panel">
<input id="username" maxlength="16" placeholder="Enter username">
<button onclick="saveName()">SAVE</button>
</div>

<div class="panel stats">
<div>SCORE<br><b id="score">0</b></div>
<div>TIME<br><b id="time">30</b></div>
<div>BEST<br><b id="best">0</b></div>
</div>

<div class="panel">
<canvas id="game" width="360" height="440"></canvas>
<div id="welcome">
<h2>READY?</h2>
<p>Collect ⭐ and avoid 🟥</p>
<button onclick="startGame()">PLAY NOW ▶</button>
</div>
<div id="gameover">
<h2>GAME OVER!</h2>
<h3 id="finalscore">Score: 0</h3>
<button onclick="startGame()">PLAY AGAIN ↻</button>
</div>
</div>

<div class="controls">
<button id="left">⬅</button>
<button id="right">➡</button>
</div>

<div class="panel">
<h3>🏆 LEADERBOARD</h3>
<ol id="leaderboard"></ol>
<button onclick="shareScore()">SHARE SCORE ↗</button>
</div>

<div class="panel">
<h3>🎯 CHALLENGE MODE</h3>
<p>Target: 100 points</p>
<button onclick="startGame(true)">START CHALLENGE</button>
<p id="challengeResult"></p>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

let player={x:180,y:400};
let objects=[];
let score=0;
let time=30;
let best=Number(localStorage.getItem("nr_best")||0);
let username=localStorage.getItem("nr_name")||"Player";
let scores=JSON.parse(localStorage.getItem("nr_scores")||"[]");
let running=false;
let challenge=false;
let target=100;
let elapsed=0;
let last=0;
let spawn=0;
let keys={left:false,right:false};

document.getElementById("username").value=username;
document.getElementById("best").textContent=best;

function saveName(){
 username=document.getElementById("username").value.trim()||"Player";
 username=username.slice(0,16);
 localStorage.setItem("nr_name",username);
 alert("Username saved!");
}

function startGame(isChallenge=false){
 challenge=isChallenge;
 score=0;
 time=30;
 elapsed=0;
 spawn=0;
 objects=[];
 player.x=180;
 last=0;
 running=true;

 document.getElementById("score").textContent=0;
 document.getElementById("time").textContent=30;
 document.getElementById("welcome").style.display="none";
 document.getElementById("gameover").style.display="none";

 requestAnimationFrame(loop);
}

function createObject(){
 let star=Math.random()<0.5;
 objects.push({
  x:20+Math.random()*320,
  y:-20,
  star:star,
  speed:star?150+Math.random()*100:180+Math.random()*100
 });
}

function draw(){
 ctx.clearRect(0,0,360,440);

 ctx.strokeStyle="#172344";
 for(let i=0;i<360;i+=30){
  ctx.beginPath();ctx.moveTo(i,0);
  ctx.lineTo(i,440);ctx.stroke();
 }
 for(let i=0;i<440;i+=30){
  ctx.beginPath();ctx.moveTo(0,i);
  ctx.lineTo(360,i);ctx.stroke();
 }

 objects.forEach(o=>{
  ctx.shadowBlur=15;
  ctx.shadowColor=o.star?"#ffdf36":"#ff315b";
  if(o.star){
   ctx.font="24px Arial";
   ctx.fillStyle="#ffdf36";
   ctx.fillText("★",o.x-11,o.y+8);
  }else{
   ctx.fillStyle="#ff315b";
   ctx.fillRect(o.x-12,o.y-12,24,24);
  }
 });

 ctx.shadowBlur=20;
 ctx.shadowColor="#22ddff";
 ctx.fillStyle="#22ddff";
 ctx.beginPath();
 ctx.moveTo(player.x,player.y-17);
 ctx.lineTo(player.x-14,player.y+13);
 ctx.lineTo(player.x+14,player.y+13);
 ctx.closePath();
 ctx.fill();
 ctx.shadowBlur=0;
}

function loop(now){
 if(!running)return;

 let dt=Math.min((now-last)/1000||0,0.04);
 last=now;

 elapsed+=dt;
 time=Math.max(0,30-Math.floor(elapsed));
 document.getElementById("time").textContent=time;

 let direction=(keys.right?1:0)-(keys.left?1:0);
 player.x=Math.max(15,Math.min(345,player.x+direction*270*dt));

 spawn+=dt;
 if(spawn>Math.max(0.20,0.55-score/1000)){
  spawn=0;
  createObject();
 }

 for(let i=objects.length-1;i>=0;i--){
  let o=objects[i];
  o.y+=o.speed*dt;

  let distance=Math.hypot(o.x-player.x,o.y-player.y);

  if(distance<23){
   if(o.star){
    score+=10;
    document.getElementById("score").textContent=score;
    objects.splice(i,1);
   }else{
    finishGame();
    return;
   }
  }else if(o.y>460){
   objects.splice(i,1);
  }
 }

 draw();

 if(time<=0){
  finishGame();
  return;
 }

 requestAnimationFrame(loop);
}

function finishGame(){
 running=false;

 if(score>best){
  best=score;
  localStorage.setItem("nr_best",best);
  document.getElementById("best").textContent=best;
 }

 scores.push({name:username,score:score});
 scores.sort((a,b)=>b.score-a.score);
 scores=scores.slice(0,10);

 localStorage.setItem("nr_scores",JSON.stringify(scores));

 document.getElementById("finalscore").textContent="Score: "+score;
 document.getElementById("gameover").style.display="block";

 document.getElementById("challengeResult").textContent=
 challenge?(score>=target?"🏆 CHALLENGE WON!":"TRY AGAIN!"):"";

 renderLeaderboard();
 draw();
}

function renderLeaderboard(){
 let list=document.getElementById("leaderboard");
 list.innerHTML="";

 scores.forEach((s,i)=>{
  let li=document.createElement("li");
  li.textContent=(i+1)+". "+s.name+" — "+s.score;
  list.appendChild(li);
 });
}

function shareScore(){
 let message="⚡ NEON RUSH ⚡\n"+
 username+" scored "+score+" points!\n"+
 "Can you beat my score?";

 if(navigator.share){
  navigator.share({title:"NEON RUSH",text:message})
  .catch(()=>{});
 }else if(navigator.clipboard){
  navigator.clipboard.writeText(message)
  .then(()=>alert("Score copied!"));
 }else{
  alert(message);
 }
}

function holdButton(id,key){
 let button=document.getElementById(id);
 button.addEventListener("pointerdown",e=>{
  e.preventDefault();
  keys[key]=true;
 });
 ["pointerup","pointerleave","pointercancel"].forEach(event=>{
  button.addEventListener(event,()=>keys[key]=false);
 });
}

holdButton("left","left");
holdButton("right","right");

window.addEventListener("keydown",e=>{
 if(e.key==="ArrowLeft")keys.left=true;
 if(e.key==="ArrowRight")keys.right=true;
});
window.addEventListener("keyup",e=>{
 if(e.key==="ArrowLeft")keys.left=false;
 if(e.key==="ArrowRight")keys.right=false;
});

renderLeaderboard();
draw();
</script>
</body>
</html>
