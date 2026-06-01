# pong-game
// Canvas and Context
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

// Game Variables
let gameRunning = false;
let playerScore = 0;
let computerScore = 0;

// Ball Object
const ball = {
    x: canvas.width / 2,
    y: canvas.height / 2,
    radius: 6,
    speedX: 5,
    speedY: 5,
    maxSpeed: 8
};

// Paddle Object
const paddleWidth = 15;
const paddleHeight = 80;

const player = {
    x: 20,
    y: canvas.height / 2 - paddleHeight / 2,
    width: paddleWidth,
    height: paddleHeight,
    speed: 6,
    dy: 0,
    mouseY: canvas.height / 2
};

const computer = {
    x: canvas.width - paddleWidth - 20,
    y: canvas.height / 2 - paddleHeight / 2,
    width: paddleWidth,
    height: paddleHeight,
    speed: 4.5
};

// Input Handling
const keys = {};

window.addEventListener('keydown', (e) => {
    keys[e.key] = true;
    if (!gameRunning && (e.key === 'ArrowUp' || e.key === 'ArrowDown' || e.key === ' ')) {
        startGame();
    }
});

window.addEventListener('keyup', (e) => {
    keys[e.key] = false;
});

canvas.addEventListener('mousemove', (e) => {
    const rect = canvas.getBoundingClientRect();
    player.mouseY = e.clientY - rect.top;
});

canvas.addEventListener('click', () => {
    if (!gameRunning) {
        startGame();
    }
});

// Start Game
function startGame() {
    gameRunning = true;
    document.getElementById('gameStatus').textContent = 'Game Running...';
    resetBall();
}

// Reset Ball
function resetBall() {
    ball.x = canvas.width / 2;
    ball.y = canvas.height / 2;
    ball.speedX = (Math.random() > 0.5 ? 1 : -1) * 5;
    ball.speedY = (Math.random() - 0.5) * 8;
}

// Update Game State
function update() {
    if (!gameRunning) return;

    // Player paddle - Move with mouse or arrow keys
    if (keys['ArrowUp'] && player.y > 0) {
        player.y -= player.speed;
    }
    if (keys['ArrowDown'] && player.y < canvas.height - player.height) {
        player.y += player.speed;
    }

    // Also support mouse movement
    const targetY = player.mouseY - player.height / 2;
    const diff = targetY - player.y;
    if (Math.abs(diff) > 5) {
        player.y += diff * 0.1;
    }

    // Keep player in bounds
    player.y = Math.max(0, Math.min(player.y, canvas.height - player.height));

    // Computer AI - Follow the ball
    const computerCenter = computer.y + computer.height / 2;
    const difficulty = 0.35; // AI aggressiveness (0-1)
    
    if (computerCenter < ball.y - 15) {
        computer.y += computer.speed * difficulty;
    } else if (computerCenter > ball.y + 15) {
        computer.y -= computer.speed * difficulty;
    }

    // Keep computer in bounds
    computer.y = Math.max(0, Math.min(computer.y, canvas.height - computer.height));

    // Ball movement
    ball.x += ball.speedX;
    ball.y += ball.speedY;

    // Ball collision with top and bottom walls
    if (ball.y - ball.radius < 0 || ball.y + ball.radius > canvas.height) {
        ball.speedY = -ball.speedY;
        ball.y = Math.max(ball.radius, Math.min(ball.y, canvas.height - ball.radius));
    }

    // Ball collision with paddles
    // Player paddle collision
    if (
        ball.x - ball.radius < player.x + player.width &&
        ball.y > player.y &&
        ball.y < player.y + player.height &&
        ball.speedX < 0
    ) {
        ball.speedX = -ball.speedX;
        ball.x = player.x + player.width + ball.radius;

        // Add spin based on where ball hits paddle
        const deltaY = ball.y - (player.y + player.height / 2);
        ball.speedY = deltaY * 0.15;

        // Increase speed slightly (cap at maxSpeed)
        ball.speedX = Math.min(Math.abs(ball.speedX) + 0.5, ball.maxSpeed);
    }

    // Computer paddle collision
    if (
        ball.x + ball.radius > computer.x &&
        ball.y > computer.y &&
        ball.y < computer.y + computer.height &&
        ball.speedX > 0
    ) {
        ball.speedX = -ball.speedX;
        ball.x = computer.x - ball.radius;

        // Add spin based on where ball hits paddle
        const deltaY = ball.y - (computer.y + computer.height / 2);
        ball.speedY = deltaY * 0.15;

        // Increase speed slightly (cap at maxSpeed)
        ball.speedX = -Math.min(Math.abs(ball.speedX) + 0.5, ball.maxSpeed);
    }

    // Scoring
    if (ball.x - ball.radius < 0) {
        computerScore++;
        document.getElementById('computerScore').textContent = computerScore;
        resetBall();
    }

    if (ball.x + ball.radius > canvas.width) {
        playerScore++;
        document.getElementById('playerScore').textContent = playerScore;
        resetBall();
    }
}

// Draw Functions
function drawPaddle(paddle) {
    ctx.fillStyle = '#fff';
    ctx.fillRect(paddle.x, paddle.y, paddle.width, paddle.height);
    ctx.shadowColor = 'rgba(255, 255, 255, 0.5)';
    ctx.shadowBlur = 10;
}

function drawBall() {
    ctx.fillStyle = '#ffd700';
    ctx.beginPath();
    ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
    ctx.fill();
    ctx.shadowColor = 'rgba(255, 215, 0, 0.8)';
    ctx.shadowBlur = 15;
}

function drawCenter() {
    ctx.strokeStyle = 'rgba(255, 255, 255, 0.2)';
    ctx.setLineDash([5, 5]);
    ctx.beginPath();
    ctx.moveTo(canvas.width / 2, 0);
    ctx.lineTo(canvas.width / 2, canvas.height);
    ctx.stroke();
    ctx.setLineDash([]);
}

function draw() {
    // Clear canvas
    ctx.fillStyle = '#1a1a1a';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.shadowColor = 'transparent';

    // Draw elements
    drawCenter();
    drawPaddle(player);
    drawPaddle(computer);
    drawBall();
}

// Game Loop
function gameLoop() {
    update();
    draw();
    requestAnimationFrame(gameLoop);
}

// Start the game loop
gameLoop();
