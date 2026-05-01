# Task-3
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Star & Bubble Live Calculator</title>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@600;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-gradient: linear-gradient(-45deg, #0f172a, #1e293b, #334155, #020617);
            --star-color: #fff;
            --bubble-color: rgba(255, 255, 255, 0.1);
        }

        [data-theme="sunset"] {
            --bg-gradient: linear-gradient(-45deg, #4c0519, #881337, #be123c, #4c0519);
            --star-color: #ffd700;
            --bubble-color: rgba(255, 200, 200, 0.15);
        }

        [data-theme="ocean"] {
            --bg-gradient: linear-gradient(-45deg, #082f49, #0c4a6e, #075985, #082f49);
            --star-color: #7dd3fc;
            --bubble-color: rgba(125, 211, 252, 0.1);
        }

        /* 1. BACKGROUND ANIMATIONS */
        @keyframes gradientMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        body {
            margin: 0; height: 100vh; overflow: hidden;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
            font-family: 'Plus Jakarta Sans', sans-serif;
            background: var(--bg-gradient);
            background-size: 400% 400%;
            animation: gradientMove 15s ease infinite;
            position: relative;
        }

        /* 2. STAR SYSTEM */
        .star {
            position: absolute;
            background: var(--star-color);
            border-radius: 50%;
            opacity: 0.3;
            animation: twinkle var(--duration) infinite ease-in-out;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; transform: scale(1); }
            50% { opacity: 1; transform: scale(1.2); box-shadow: 0 0 10px var(--star-color); }
        }

        /* 3. BUBBLE SYSTEM */
        .bubble {
            position: absolute;
            bottom: -100px;
            background: var(--bubble-color);
            border-radius: 50%;
            backdrop-filter: blur(4px);
            animation: floatUp 20s linear infinite;
        }

        @keyframes floatUp {
            0% { transform: translateY(0) scale(1); opacity: 0.8; }
            100% { transform: translateY(-120vh) scale(1.5); opacity: 0; }
        }

        /* 4. CALCULATOR (GLASSMORPHISM) */
        .calculator {
            position: relative; z-index: 10;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(25px);
            width: 340px; padding: 30px; border-radius: 40px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 50px 100px rgba(0,0,0,0.5);
        }

        .theme-panel { display: flex; gap: 15px; margin-bottom: 25px; z-index: 20; }
        .dot { width: 22px; height: 22px; border-radius: 50%; cursor: pointer; border: 2px solid #fff; }

        .display {
            background: rgba(0, 0, 0, 0.2);
            padding: 25px; border-radius: 20px; margin-bottom: 25px; text-align: right;
        }

        #result { font-size: 2.8rem; font-weight: 800; color: #fff; }

        /* 5. BUTTONS */
        .grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; }

        button {
            aspect-ratio: 1; border: none; border-radius: 16px;
            font-size: 1.2rem; font-weight: 700; cursor: pointer;
            background: rgba(255, 255, 255, 0.1); color: #fff;
            transition: 0.2s;
        }

        button:hover { background: rgba(255, 255, 255, 0.2); transform: translateY(-3px); }
        .op { color: #7dd3fc; background: rgba(125, 211, 252, 0.1); }
        .ac { color: #f87171; background: rgba(248, 113, 113, 0.1); }
        .eq { background: #fff; color: #000; grid-column: span 2; aspect-ratio: auto; }

    </style>
</head>
<body data-theme="dark">

    <div class="theme-panel">
        <div class="dot" style="background: #334155;" onclick="setTheme('dark')"></div>
        <div class="dot" style="background: #be123c;" onclick="setTheme('sunset')"></div>
        <div class="dot" style="background: #0ea5e9;" onclick="setTheme('ocean')"></div>
    </div>

    <div class="calculator">
        <div class="display">
            <div id="result">0</div>
        </div>
        <div class="grid">
            <button class="ac" onclick="reset()">AC</button>
            <button class="op" onclick="press('(')">(</button>
            <button class="op" onclick="press(')')">)</button>
            <button class="op" onclick="press('/')">÷</button>
            <button onclick="press('7')">7</button><button onclick="press('8')">8</button><button onclick="press('9')">9</button>
            <button class="op" onclick="press('*')">×</button>
            <button onclick="press('4')">4</button><button onclick="press('5')">5</button><button onclick="press('6')">6</button>
            <button class="op" onclick="press('-')">-</button>
            <button onclick="press('1')">1</button><button onclick="press('2')">2</button><button onclick="press('3')">3</button>
            <button class="op" onclick="press('+')">+</button>
            <button onclick="press('0')">0</button><button onclick="press('.')">.</button>
            <button class="eq" onclick="solve()">=</button>
        </div>
    </div>

    <script>
        // Generate Stars Dynamically
        function createStars() {
            for (let i = 0; i < 100; i++) {
                const star = document.createElement('div');
                star.className = 'star';
                const size = Math.random() * 3 + 'px';
                star.style.width = size;
                star.style.height = size;
                star.style.top = Math.random() * 100 + 'vh';
                star.style.left = Math.random() * 100 + 'vw';
                star.style.setProperty('--duration', Math.random() * 3 + 2 + 's');
                document.body.appendChild(star);
            }
        }

        // Generate Bubbles Dynamically
        function createBubbles() {
            for (let i = 0; i < 15; i++) {
                const bubble = document.createElement('div');
                bubble.className = 'bubble';
                const size = Math.random() * 60 + 20 + 'px';
                bubble.style.width = size;
                bubble.style.height = size;
                bubble.style.left = Math.random() * 100 + 'vw';
                bubble.style.animationDelay = Math.random() * 10 + 's';
                document.body.appendChild(bubble);
            }
        }

        createStars();
        createBubbles();

        let input = "";
        function press(v) { input += v; document.getElementById('result').innerText = input; }
        function reset() { input = ""; document.getElementById('result').innerText = "0"; }
        function setTheme(t) { document.body.setAttribute('data-theme', t); }
        function solve() {
            try { input = eval(input).toString(); document.getElementById('result').innerText = input; }
            catch { document.getElementById('result').innerText = "Error"; input = ""; }
        }
    </script>
</body>
</html>
