# Dodge-the-blocks
A game which played by us
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Vatboss Games - Dodge Game</title>

<style>
    body {
        margin: 0;
        overflow: hidden;
        background: #000;
        font-family: Arial, sans-serif;
        color: white;
    }

    #player {
        width: 40px;
        height: 40px;
        background: #00eaff;
        position: absolute;
        bottom: 20px;
        left: 50%;
        transform: translateX(-50%);
        border-radius: 8px;
    }

    .block {
        width: 40px;
        height: 40px;
        background: red;
        position: absolute;
        top: -50px;
        border-radius: 8px;
    }

    #score {
        position: absolute;
        top: 15px;
        left: 15px;
        font-size: 22px;
    }
</style>
</head>

<body>

<div id="player"></div>
<div id="score">Score: 0</div>

<script>
    const player = document.getElementById("player");
    const scoreText = document.getElementById("score");

    let score = 0;
    let playerX = window.innerWidth / 2;

    // Move player with mouse
    document.addEventListener("mousemove", (e) => {
        playerX = e.clientX;
        player.style.left = playerX + "px";
    });

    function createBlock() {
        const block = document.createElement("div");
        block.classList.add("block");
        block.style.left = Math.random() * (window.innerWidth - 40) + "px";
        document.body.appendChild(block);

        let fall = setInterval(() => {
            let blockTop = parseInt(block.style.top || -40);
            block.style.top = blockTop + 6 + "px";

            // Collision check
            if (blockTop > window.innerHeight - 80) {
                const blockLeft = block.offsetLeft;
                const playerLeft = player.offsetLeft;

                if (blockLeft > playerLeft - 40 && blockLeft < playerLeft + 40) {
                    alert("Game Over!\nYour Score: " + score);
                    location.reload();
                }
            }

            // If block goes off screen
            if (blockTop > window.innerHeight) {
                clearInterval(fall);
                block.remove();
                score++;
                scoreText.innerText = "Score: " + score;
            }
        }, 16);
    }

    // Create a falling block every 700ms
    setInterval(createBlock, 700);
</script>

</body>
</html>
