<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>XOX Player vs AI</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background: #0f172a;
        color: white;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        height: 100vh;
    }

    h1 {
        margin-bottom: 10px;
    }

    .scoreboard {
        display: flex;
        gap: 30px;
        margin-bottom: 15px;
        font-size: 18px;
    }

    .board {
        display: grid;
        grid-template-columns: repeat(3, 100px);
        gap: 10px;
    }

    .cell {
        width: 100px;
        height: 100px;
        background: #1e293b;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 48px;
        cursor: pointer;
        border-radius: 10px;
    }

    .cell:hover {
        background: #334155;
    }

    button {
        margin-top: 15px;
        padding: 10px 20px;
        font-size: 16px;
        border: none;
        border-radius: 8px;
        cursor: pointer;
        background: #38bdf8;
    }

    button:hover {
        background: #0ea5e9;
    }

    .message {
        margin-top: 10px;
        font-size: 18px;
        min-height: 24px;
    }
</style>
</head>
<body>

<h1>XOX – Player vs Bot</h1>

<div class="scoreboard">
    <div>Player (X): <span id="playerScore">0</span></div>
    <div>Bot (O): <span id="botScore">0</span></div>
</div>

<div class="board" id="board"></div>

<div class="message" id="message"></div>

<button onclick="resetMatch()">Reset Match</button>

<script>
const boardEl = document.getElementById("board");
const messageEl = document.getElementById("message");
const playerScoreEl = document.getElementById("playerScore");
const botScoreEl = document.getElementById("botScore");

let board = ["","","","","","","","",""];
const human = "X";
const ai = "O";

let playerScore = 0;
let botScore = 0;
let gameOver = false;

const wins = [
    [0,1,2],[3,4,5],[6,7,8],
    [0,3,6],[1,4,7],[2,5,8],
    [0,4,8],[2,4,6]
];

function drawBoard() {
    boardEl.innerHTML = "";
    board.forEach((cell, i) => {
        const div = document.createElement("div");
        div.className = "cell";
        div.textContent = cell;
        div.onclick = () => playerMove(i);
        boardEl.appendChild(div);
    });
}

function playerMove(i) {
    if (board[i] || gameOver) return;
    board[i] = human;
    drawBoard();

    let result = checkWinner();
    if (!result) setTimeout(aiMove, 300);
}

function aiMove() {
    let bestScore = -Infinity;
    let move;

    for (let i = 0; i < board.length; i++) {
        if (board[i] === "") {
            board[i] = ai;
            let score = minimax(board, false);
            board[i] = "";
            if (score > bestScore) {
                bestScore = score;
                move = i;
            }
        }
    }

    board[move] = ai;
    drawBoard();
    checkWinner();
}

function minimax(boardState, isMax) {
    let result = getWinner(boardState);
    if (result !== null) {
        return scores[result];
    }

    if (isMax) {
        let best = -Infinity;
        for (let i = 0; i < 9; i++) {
            if (boardState[i] === "") {
                boardState[i] = ai;
                best = Math.max(best, minimax(boardState, false));
                boardState[i] = "";
            }
        }
        return best;
    } else {
        let best = Infinity;
        for (let i = 0; i < 9; i++) {
            if (boardState[i] === "") {
                boardState[i] = human;
                best = Math.min(best, minimax(boardState, true));
                boardState[i] = "";
            }
        }
        return best;
    }
}

const scores = {
    X: -1,
    O: 1,
    tie: 0
};

function getWinner(b) {
    for (let combo of wins) {
        let [a,b1,c] = combo;
        if (b[a] && b[a] === b[b1] && b[a] === b[c]) {
            return b[a];
        }
    }
    if (!b.includes("")) return "tie";
    return null;
}

function checkWinner() {
    let result = getWinner(board);
    if (!result) return false;

    if (result === human) {
        playerScore++;
        messageEl.textContent = "You won this round!";
    } else if (result === ai) {
        botScore++;
        messageEl.textContent = "Bot won this round!";
    } else {
        messageEl.textContent = "Draw!";
    }

    updateScore();

    if (playerScore === 5 || botScore === 5) {
        gameOver = true;
        messageEl.textContent = playerScore === 5 
            ? "🎉 YOU WON THE MATCH!" 
            : "🤖 BOT WON THE MATCH!";
        return true;
    }

    setTimeout(resetBoard, 1000);
    return true;
}

function updateScore() {
    playerScoreEl.textContent = playerScore;
    botScoreEl.textContent = botScore;
}

function resetBoard() {
    board = ["","","","","","","","",""];
    drawBoard();
}

function resetMatch() {
    playerScore = 0;
    botScore = 0;
    gameOver = false;
    messageEl.textContent = "";
    updateScore();
    resetBoard();
}

drawBoard();
</script>

</body>
</html>
