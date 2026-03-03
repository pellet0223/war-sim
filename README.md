<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>Web RTS - War of Dots</title>
    <style>
        body { margin: 0; background-color: #222; color: white; display: flex; flex-direction: column; align-items: center; }
        canvas { background-color: #111; border: 2px solid #555; cursor: crosshair; margin-top: 20px; }
        #info { margin-top: 10px; font-family: sans-serif; }
    </style>
</head>
<body>

    <h2>ブラウザRTSプロトタイプ</h2>
    <canvas id="gameCanvas" width="800" height="600"></canvas>
    <div id="info">左ドラッグで範囲選択 / 右クリックで移動（整列します） / 中央の紫のエリアは「沼地（速度低下）」</div>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

// --- ゲームデータ ---
let units = [];
let selectionBox = null;
let dragStart = null;

// 地形データ（沼地）
const swamp = { x: 300, y: 200, w: 200, h: 200 };

// 初期配置（青チーム15体、赤チーム15体）
for(let i=0; i<15; i++) {
    units.push(new Unit(50 + (i%5)*25, 50 + Math.floor(i/5)*25, "blue"));
    units.push(new Unit(700 - (i%5)*25, 500 - Math.floor(i/5)*25, "red"));
}

// --- ユニットのクラス ---
function Unit(x, y, team) {
    this.x = x; this.y = y;
    this.targetX = x; this.targetY = y;
    this.team = team; // "blue" or "red"
    this.isSelected = false;
    this.baseSpeed = 3.0;
    this.morale = 100;
    this.size = 12;

    this.update = function() {
        // ① 地形判定（沼地にいると速度が40%になる）
        let terrainMultiplier = 1.0;
        if (this.x > swamp.x && this.x < swamp.x + swamp.w && this.y > swamp.y && this.y < swamp.y + swamp.h) {
            terrainMultiplier = 0.4;
        }

        // ② 士気判定（周囲80px以内の味方と敵の数を比較）
        let allies = 0, enemies = 0;
        for (let other of units) {
            if (other === this) continue;
            let dist = Math.hypot(this.x - other.x, this.y - other.y);
            if (dist < 80) {
                if (other.team === this.team) allies++;
                else enemies++;
            }
        }
        // 味方が多いと強気、敵に囲まれると弱気（基準値50に増減を足す）
        this.morale = Math.max(0, Math.min(100, 50 + (allies - enemies) * 10));

        // 士気が30未満だと足がすくんでさらに遅くなる
        let currentSpeed = this.baseSpeed * terrainMultiplier;
        if (this.morale < 30) currentSpeed *= 0.5;

        // ③ 移動処理
        let dx = this.targetX - this.x;
        let dy = this.targetY - this.y;
        let dist = Math.hypot(dx, dy);

        if (dist > currentSpeed) {
            this.x += (dx / dist) * currentSpeed;
            this.y += (dy / dist) * currentSpeed;
        } else {
            this.x = this.targetX;
            this.y = this.targetY;
        }
    };

    this.draw = function() {
        // 選択中の緑枠
        if (this.isSelected) {
            ctx.strokeStyle = "lime";
            ctx.strokeRect(this.x - this.size/2 - 2, this.y - this.size/2 - 2, this.size + 4, this.size + 4);
        }
        // 本体
        ctx.fillStyle = this.team;
        ctx.fillRect(this.x - this.size/2, this.y - this.size/2, this.size, this.size);
        
        // 士気ゲージ（ユニットの下）
        ctx.fillStyle = "gray";
        ctx.fillRect(this.x - this.size/2, this.y + this.size/2 + 2, this.size, 3);
        ctx.fillStyle = this.morale < 30 ? "orange" : "white"; // 士気が低いとオレンジ色
        ctx.fillRect(this.x - this.size/2, this.y + this.size/2 + 2, this.size * (this.morale/100), 3);
    };
}

// --- マウス操作（イベントリスナー） ---
// 右クリックメニューを禁止
canvas.addEventListener('contextmenu', e => e.preventDefault());

canvas.addEventListener('mousedown', e => {
    const rect = canvas.getBoundingClientRect();
    const mouseX = e.clientX - rect.left;
    const mouseY = e.clientY - rect.top;

    if (e.button === 0) { // 左クリック（選択開始）
        dragStart = { x: mouseX, y: mouseY };
        selectionBox = { x: mouseX, y: mouseY, w: 0, h: 0 };
        units.forEach(u => u.isSelected = false);
    } 
    else if (e.button === 2) { // 右クリック（移動指示と整列）
        let selectedUnits = units.filter(u => u.isSelected);
        let count = selectedUnits.length;
        if (count === 0) return;

        // 【整列ロジック】ルート計算で正方形に近いグリッド（陣形）を作る
        let cols = Math.ceil(Math.sqrt(count)); 
        let spacing = 20; // ユニット間の隙間

        // クリックした場所が陣形の「中心」になるようにオフセットを計算
        let startX = mouseX - ((cols - 1) * spacing) / 2;
        let startY = mouseY - ((Math.ceil(count / cols) - 1) * spacing) / 2;

        selectedUnits.forEach((u, index) => {
            let col = index % cols;
            let row = Math.floor(index / cols);
            u.targetX = startX + col * spacing;
            u.targetY = startY + row * spacing;
        });
    }
});

canvas.addEventListener('mousemove', e => {
    if (dragStart && e.buttons === 1) { // 左ドラッグ中
        const rect = canvas.getBoundingClientRect();
        const mouseX = e.clientX - rect.left;
        const mouseY = e.clientY - rect.top;

        selectionBox.x = Math.min(dragStart.x, mouseX);
        selectionBox.y = Math.min(dragStart.y, mouseY);
        selectionBox.w = Math.abs(dragStart.x - mouseX);
        selectionBox.h = Math.abs(dragStart.y - mouseY);

        // 範囲内のユニットを選択状態にする（赤も青も選択可能）
        units.forEach(u => {
            u.isSelected = (u.x >= selectionBox.x && u.x <= selectionBox.x + selectionBox.w &&
                            u.y >= selectionBox.y && u.y <= selectionBox.y + selectionBox.h);
        });
    }
});

canvas.addEventListener('mouseup', e => {
    if (e.button === 0) { // 左クリック終了
        dragStart = null;
        selectionBox = null;
    }
});

// --- メインループ（描画と更新） ---
function gameLoop() {
    // 画面クリア
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // 沼地の描画
    ctx.fillStyle = "rgba(128, 0, 128, 0.3)"; // 半透明の紫
    ctx.fillRect(swamp.x, swamp.y, swamp.w, swamp.h);

    // ユニットの更新と描画
    units.forEach(u => {
        u.update();
        u.draw();
    });

    // 選択ボックスの描画
    if (selectionBox) {
        ctx.fillStyle = "rgba(0, 255, 0, 0.2)";
        ctx.fillRect(selectionBox.x, selectionBox.y, selectionBox.w, selectionBox.h);
        ctx.strokeStyle = "lime";
        ctx.strokeRect(selectionBox.x, selectionBox.y, selectionBox.w, selectionBox.h);
    }

    requestAnimationFrame(gameLoop); // 次のフレームを予約
}

// ゲーム開始
gameLoop();
</script>
</body>
</html>
