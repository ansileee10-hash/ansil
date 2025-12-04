<!DOCTYPE html>
<html>
<head>
    <title>Enemies Coming Shooting Game</title>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background: #111;
            font-family: Arial;
        }

        #game {
            width: 100vw;
            height: 100vh;
            position: relative;
            background: #222;
        }

        #player {
            width: 40px;
            height: 40px;
            background: #0f0;
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            border-radius: 5px;
        }

        .bullet {
            width: 6px;
            height: 15px;
            background: yellow;
            position: absolute;
            border-radius: 3px;
        }

        .enemy {
            width: 40px;
            height: 40px;
            background: red;
            position: absolute;
            top: 0;
            border-radius: 5px;
        }

        #score {
            position: absolute;
            top: 10px;
            left: 10px;
            color: white;
            font-size: 24px;
        }
    </style>
</head>
<body>

<div id="game">
    <div id="player"></div>
    <div id="score">Score: 0</div>
</div>

<script>
    const game = document.getElementById("game");
    const player = document.getElementById("player");
    const scoreDisplay = document.getElementById("score");

    let playerX = window.innerWidth / 2;
    let score = 0;

    // Move player with mouse
    document.addEventListener("mousemove", e => {
        playerX = e.clientX;
        player.style.left = playerX - 20 + "px";
    });

    // Shooting function
    function shoot() {
        const bullet = document.createElement("div");
        bullet.classList.add("bullet");
        bullet.style.left = (playerX + 17) + "px";
        bullet.style.bottom = "60px";
        game.appendChild(bullet);

        const bulletInterval = setInterval(() => {
            bullet.style.bottom = parseInt(bullet.style.bottom) + 10 + "px";

            document.querySelectorAll(".enemy").forEach(enemy => {
                const b = bullet.getBoundingClientRect();
                const e = enemy.getBoundingClientRect();

                if (
                    b.top < e.bottom &&
                    b.bottom > e.top &&
                    b.left < e.right &&
                    b.right > e.left
                ) {
                    score++;
                    scoreDisplay.innerText = "Score: " + score;
                    bullet.remove();
                    enemy.remove();
                }
            });

            if (parseInt(bullet.style.bottom) > window.innerHeight) {
                bullet.remove();
                clearInterval(bulletInterval);
            }
        }, 20);
    }

    document.addEventListener("click", shoot);
    document.addEventListener("keydown", e => {
        if (e.code === "Space") shoot();
    });

    // Create falling enemies
    function spawnEnemy() {
        const enemy = document.createElement("div");
        enemy.classList.add("enemy");
        enemy.style.left = Math.random() * (window.innerWidth - 40) + "px";
        enemy.style.top = "0px";
        game.appendChild(enemy);

        const speed = 2 + Math.random() * 3;

        const enemyInterval = setInterval(() => {
            enemy.style.top = parseInt(enemy.style.top) + speed + "px";

            if (parseInt(enemy.style.top) > window.innerHeight - 40) {
                alert("Game Over! Final Score: " + score);
                window.location.reload();
            }
        }, 20);
    }

    setInterval(spawnEnemy, 1500);
</script>

</body>
</html>
Please confirm you want Copilot to make this change in the ansileee10-hash/salman repository on branch main, using the "create_or_update_file" tool.

