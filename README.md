# escape-forest
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Escape Forest – Shadow Rebirth</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Escape Forest – Shadow Rebirth</h1>
    <div id="hud">
        <span id="hp">HP: 3</span>
        <span id="level">Level: 1</span>
        <span id="exp">EXP: 0 / 30</span>
        <span id="damage">Damage: 2</span>
        <span id="bossHp">Boss HP: N/A</span>
    </div>
    <canvas id="gameCanvas" width="700" height="450"></canvas>
    <p>Controls: ← → = Move | ↑ = Jump | Shift = Dash | A = Slash | S = Shadow Break</p>
    <script src="game.js"></script>
</body>
</html>
🎨 2. style.css
css
Sao chép mã
body {
    background: #0e0f18;
    color: #fff;
    text-align: center;
    font-family: Arial, sans-serif;
}

#hud {
    margin-top: 10px;
    font-size: 18px;
    display: flex;
    justify-content: space-around;
}

canvas {
    background: linear-gradient(#141722, #090a10);
    border: 3px solid #555;
    margin-top: 20px;
}
🎮 3. game.js (FULL)
javascript
Sao chép mã
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

// ===== PLAYER =====
let player = {
    x: 330,
    y: 400,
    w: 30,
    h: 30,
    speed: 4,
    dy: 0,
    jumping: false,
    hp: 3,
    shield: false,
    dashReady: true,
    level: 1,
    exp: 0,
    expToLevel: 30,
    damage: 2,
    skills: { slash: false, shadowBreak: false }
};

// ===== GAME STATE =====
let score = 0;
let level = 1;
let obstacles = [];
let items = [];
let enemy = null;
let bossAttacks = [];
let maxLevel = 100;

// ===== KEYS =====
let keys = {};
document.addEventListener("keydown", e => {
    keys[e.key] = true;
    if (e.key === "a" || e.key === "A") useSlash();
    if (e.key === "s" || e.key === "S") useShadowBreak();
});
document.addEventListener("keyup", e => keys[e.key] = false);

// ===== SPAWN =====
function spawnObstacle() {
    if (level >= maxLevel) return;
    obstacles.push({ x: Math.random() * 660, y: -20, w: 20, h: 20, speed: 2 + level/10 });
}

function spawnItem() {
    items.push({ x: Math.random() * 660, y: -20, w: 15, h: 15, speed: 1.5, type: Math.random() > 0.7 ? "shield" : "light" });
}

function spawnBoss() {
    if (enemy) return;
    let baseHP = level * 300 + level * level * 10;
    if (level === maxLevel) baseHP = 100000000;
    enemy = { x: 300, y: 80, w: 70, h: 70, hp: baseHP, maxHp: baseHP, speed: 2 + Math.floor(level/10), damage: 1 + Math.floor(level/5), dir: 1, attackCooldown: 0 };
}

// ===== GAME LOOP =====
function update() {
    ctx.clearRect(0,0,canvas.width,canvas.height);

    handlePlayer();
    drawPlayer();
    updateObstacles();
    updateItems();
    updateBoss();
    updateBossAttacks();

    updateHUD();
    requestAnimationFrame(update);
}

// ===== PLAYER =====
function handlePlayer() {
    if (keys["ArrowLeft"]) player.x -= player.speed;
    if (keys["ArrowRight"]) player.x += player.speed;
    if (keys["ArrowUp"] && !player.jumping) { player.jumping = true; player.dy = -10; }

    // Dash
    if (keys["Shift"] && player.dashReady) {
        player.x += keys["ArrowRight"] ? 60 : keys["ArrowLeft"] ? -60 : 0;
        player.dashReady = false;
        setTimeout(()=>player.dashReady=true,1500);
    }

    if (player.jumping) {
        player.dy += 0.5;
        player.y += player.dy;
        if (player.y >= 400) { player.y = 400; player.jumping = false; player.dy = 0; }
    }
}

function drawPlayer() {
    ctx.fillStyle = player.shield ? "cyan" : "lightgreen";
    ctx.fillRect(player.x, player.y, player.w, player.h);
}

// ===== OBSTACLES =====
function updateObstacles() {
    obstacles.forEach((o,i)=>{
        o.y += o.speed;
        ctx.fillStyle = "red";
        ctx.fillRect(o.x,o.y,o.w,o.h);
        if (collide(player,o)){
            if(player.shield) player.shield=false; else player.hp--;
            obstacles.splice(i,1);
            if(player.hp<=0) gameOver();
        }
        if(o.y>450) obstacles.splice(i,1);
    });
}

// ===== ITEMS =====
function updateItems() {
    items.forEach((it,i)=>{
        it.y += it.speed;
        ctx.fillStyle = it.type==="shield"?"cyan":"yellow";
        ctx.fillRect(it.x,it.y,it.w,it.h);
        if(collide(player,it)){
            if(it.type==="shield") player.shield=true;
            else gainExp(10);
            items.splice(i,1);
        }
        if(it.y>450) items.splice(i,1);
    });
}

// ===== BOSS =====
function updateBoss() {
    if(!enemy) { if(Math.random()<0.01) spawnBoss(); return; }
    enemy.x += enemy.dir*enemy.speed;
    if(enemy.x<0 || enemy.x>canvas.width-enemy.w) enemy.dir*=-1;

    enemy.attackCooldown--;
    if(enemy.attackCooldown<=0){
        enemy.attackCooldown = Math.max(60-Math.floor(level/1),10);
        bossAttacks.push({ x:enemy.x+enemy.w/2-10, y:enemy.y+enemy.h, w:20, h:20, speed:5+Math.floor(level/8)});
    }

    ctx.fillStyle = "purple";
    ctx.fillRect(enemy.x,enemy.y,enemy.w,enemy.h);
    drawBossHP();

    if(collide(player,enemy)){ if(player.shield) player.shield=false; else player.hp--; if(player.hp<=0) gameOver();}
    if(enemy.hp<=0){ gainExp(100+level*20); enemy=null; levelUp();}
}

// ===== BOSS ATTACK =====
function updateBossAttacks(){
    bossAttacks.forEach((b,i)=>{
        b.y+=b.speed;
        ctx.fillStyle="orange";
        ctx.fillRect(b.x,b.y,b.w,b.h);
        if(collide(player,b)){ if(player.shield) player.shield=false; else player.hp--; bossAttacks.splice(i,1); if(player.hp<=0) gameOver();}
        if(b.y>450) bossAttacks.splice(i,1);
    });
}

// ===== PLAYER EXP / LEVEL =====
function gainExp(amount){
    player.exp+=amount;
    if(player.exp>=player.expToLevel){
        player.exp-=player.expToLevel;
        levelUpPlayer();
    }
}

function levelUpPlayer(){
    player.level++;
    player.expToLevel=Math.floor(player.expToLevel*1.8);
    if(player.level===2){ player.damage=4; alert("🎉 Level 2! Damage tăng 4"); }
    if(player.level===3){ player.skills.slash=true; alert("⚔ Skill SLASH mở!"); }
    if(player.level===4){ player.damage=7; alert("💥 Damage tăng 7"); }
    if(player.level===5){ player.skills.shadowBreak=true; alert("🌑 Skill SHADOW BREAK mở!"); }
}

// ===== PLAYER SKILLS =====
function useSlash(){
    if(!player.skills.slash) return;
    ctx.fillStyle="orange";
    ctx.fillRect(player.x+30,player.y+5,25,20);
    if(enemy && collide({x:player.x+30,y:player.y,w:25,h:20},enemy)){
        enemy.hp-=player.damage;
        gainExp(5);
    }
}

function useShadowBreak(){
    if(!player.skills.shadowBreak) return;
    let hit={x:player.x+60,y:player.y,w:40,h:30};
    ctx.fillStyle="purple";
    ctx.fillRect(hit.x,hit.y,hit.w,hit.h);
    if(enemy && collide(hit,enemy)){ enemy.hp-=player.damage+3; gainExp(10); }
}

// ===== COLLISION =====
function collide(a,b){
    return a.x<b.x+b.w && a.x+a.w>b.x && a.y<b.y+b.h && a.y+a.h>b.y;
}

// ===== HUD =====
function updateHUD(){
    document.getElementById("hp").innerText="HP: "+player.hp;
    document.getElementById("level").innerText="Level: "+player.level;
    document.getElementById("exp").innerText="EXP: "+player.exp+" / "+player.expToLevel;
    document.getElementById("damage").innerText="Damage: "+player.damage;
    document.getElementById("bossHp").innerText=enemy?`Boss HP: ${enemy.hp.toLocaleString()}`:"Boss HP: N/A";
}

// ===== BOSS HP BAR =====
function drawBossHP(){
    if(!enemy) return;
    let barWidth=500;
    let hpPercent=enemy.hp/enemy.maxHp;
    ctx.fillStyle="black";
    ctx.fillRect(100,20,barWidth,20);
    ctx.fillStyle="red";
    ctx.fillRect(100,20,barWidth*hpPercent,20);
}

// ===== GAME STATES =====
function levelUp(){ level++; if(level>maxLevel) winGame();}
function gameOver(){ alert("Game Over! Điểm: "+score); location.reload();}
function winGame(){ alert("🎉 Bạn đã thoát khỏi khu rừng!"); location.reload();}

// ===== SPAWN TIMERS =====
setInterval(spawnObstacle,1000);
setInterval(spawnItem,3000);

update();
