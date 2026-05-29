<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Amma!</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #fff5f5;
            overflow: hidden;
            height: 100vh;
            width: 100vw;
        }

        .page {
            position: absolute;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.8s ease-in-out;
        }

        .page.active {
            opacity: 1;
            pointer-events: auto;
        }

        /* --- PAGE 1: CURTAINS --- */
        #page1 {
            background-color: #f7ebe1;
            z-index: 10;
        }

        .curtain-container {
            position: absolute;
            width: 100%;
            height: 100%;
            display: flex;
            z-index: 5;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background: linear-gradient(90deg, #e6d5c3 0%, #f3e6d7 50%, #e6d5c3 100%);
            background-size: 40px 100%; /* Creates a folded drape effect */
            transition: transform 1.5s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .curtain.left {
            transform-origin: left center;
            border-right: 2px solid #d4c0ab;
        }

        .curtain.right {
            transform-origin: right center;
            border-left: 2px solid #d4c0ab;
        }

        /* Curtain open states */
        .curtains-open .curtain.left {
            transform: scaleX(0);
        }

        .curtains-open .curtain.right {
            transform: scaleX(0);
        }

        .curtain-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 50px;
            height: 50px;
            background-color: #5c4033; /* Brown button */
            border: 4px solid #8b5a2b;
            border-radius: 50%;
            cursor: pointer;
            z-index: 6;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            transition: transform 0.3s, opacity 0.5s;
        }

        .curtain-button:hover {
            transform: translate(-50%, -50%) scale(1.1);
        }

        .curtains-open .curtain-button {
            opacity: 0;
            pointer-events: none;
        }

        .welcome-text {
            text-align: center;
            color: #8b4513;
            animation: fadeIn 2s ease-in-out;
        }

        .welcome-text h1 {
            font-size: 3rem;
            margin-bottom: 20px;
        }

        .next-btn {
            margin-top: 20px;
            padding: 12px 30px;
            background-color: #d2691e;
            color: white;
            border: none;
            border-radius: 25px;
            font-size: 1.1rem;
            cursor: pointer;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        /* --- PAGE 2: REVOLVING GIFT BOX & CAKES --- */
        #page2 {
            background: radial-gradient(circle, #fff0f5 0%, #ffe4e1 100%);
        }

        .gift-container {
            perspective: 1000px;
            width: 200px;
            height: 200px;
            cursor: pointer;
            position: relative;
        }

        .gift-box {
            width: 100%;
            height: 100%;
            position: absolute;
            transform-style: preserve-3d;
            animation: spin 6s infinite linear;
            transition: transform 0.5s;
        }

        /* Simple 3D Gift Box Layout */
        .gift-face {
            position: absolute;
            width: 200px;
            height: 200px;
            background: #ff4757;
            border: 4px solid #ff6b81;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Ribbon detailing */
        .gift-face::before {
            content: '';
            position: absolute;
            width: 40px;
            height: 100%;
            background: #ffa500;
        }
        .gift-face::after {
            content: '';
            position: absolute;
            width: 100%;
            height: 40px;
            background: #ffa500;
        }

        .face-front  { transform: rotateY(0deg) translateZ(100px); }
        .face-back   { transform: rotateY(180deg) translateZ(100px); }
        .face-left   { transform: rotateY(-90deg) translateZ(100px); }
        .face-right  { transform: rotateY(90deg) translateZ(100px); }
        .face-top    { transform: rotateX(90deg) translateZ(100px); background: #ff6b81;}
        .face-bottom { transform: rotateX(-90deg) translateZ(100px); }

        @keyframes spin {
            0% { transform: rotateX(-20deg) rotateY(0deg); }
            100% { transform: rotateX(-20deg) rotateY(360deg); }
        }

        /* Cake burst styles */
        .cake-particle {
            position: absolute;
            font-size: 3rem;
            pointer-events: none;
            opacity: 0;
            transition: transform 1.5s cubic-bezier(0.1, 0.8, 0.3, 1), opacity 1.5s;
            z-index: 2;
        }

        /* --- PAGE 3: TEMPLE & BLESSING --- */
        #page3 {
            background: linear-gradient(to bottom, #fff3e0, #ffe0b2);
            text-align: center;
        }

        .temple-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            max-width: 600px;
            padding: 20px;
        }

        /* SVG Traditional Temple Silhouette */
        .temple-image {
            width: 220px;
            height: auto;
            fill: #b71c1c;
            filter: drop-shadow(0px 5px 10px rgba(0,0,0,0.2));
        }

        .bell-wrapper {
            margin: 20px 0;
            transform-origin: top center;
        }

        .bell-wrapper.ringing {
            animation: ringBell 0.6s ease-in-out infinite alternate;
        }

        .bell-icon {
            font-size: 4rem;
            color: #d4af37; /* Gold */
            filter: drop-shadow(0 4px 5px rgba(0,0,0,0.2));
        }

        @keyframes ringBell {
            0% { transform: rotate(-25deg); }
            100% { transform: rotate(25deg); }
        }

        .bless-btn {
            background-color: #b71c1c;
            color: white;
            padding: 15px 40px;
            font-size: 1.3rem;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(183, 28, 28, 0.4);
            font-weight: bold;
            transition: background 0.3s;
        }

        .bless-btn:hover {
            background-color: #d32f2f;
        }

        .blessings-display {
            margin-top: 25px;
            font-size: 1.6rem;
            color: #4a148c;
            font-weight: bold;
            min-height: 80px;
            opacity: 0;
            transition: opacity 0.5s ease-in-out;
            padding: 0 15px;
            line-height: 1.6;
        }

        .translation {
            font-size: 1.1rem;
            color: #5d4037;
            display: block;
            margin-top: 5px;
            font-weight: normal;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
    </style>
</head>
<body>

    <!-- PAGE 1: THE CURTAINS -->
    <div id="page1" class="page active">
        <div class="curtain-container" id="curtainContainer">
            <div class="curtain left"></div>
            <div class="curtain-button" onclick="openCurtains()" title="Click to open"></div>
            <div class="curtain right"></div>
        </div>
        <div class="welcome-text">
            <h1>Happy Birthday, Dearest Mom! ❤️</h1>
            <p>You mean the absolute world to me.</p>
            <button class="next-btn" onclick="navigateTo(2)">Next Page ✨</button>
        </div>
    </div>

    <!-- PAGE 2: REVOLVING GIFT BOX -->
    <div id="page2" class="page">
        <h2 style="color: #ff4757; margin-bottom: 50px; font-size: 2rem;">Tap the Box to Open Your Surprise!</h2>
        <div class="gift-container" onclick="burstCakes(this)">
            <div class="gift-box" id="spinningBox">
                <div class="gift-face face-front"></div>
                <div class="gift-face face-back"></div>
                <div class="gift-face face-left"></div>
                <div class="gift-face face-right"></div>
                <div class="gift-face face-top"></div>
                <div class="gift-face face-bottom"></div>
            </div>
        </div>
        <div id="cakeZone"></div>
        <button class="next-btn" id="toPage3Btn" style="display:none; margin-top: 60px; background-color: #ff4757;" onclick="navigateTo(3)">Visit the Temple 🌟</button>
    </div>

    <!-- PAGE 3: TEMPLE & BLESSINGS -->
    <div id="page3" class="page">
        <div class="temple-container">
            <!-- Simplified vector artistic representation of a Indian Temple Gopuram Structure -->
            <svg class="temple-image" viewBox="0 0 100 100">
                <path d="M50 5 L35 25 L65 25 Z M38 25 L30 45 L70 45 L62 25 Z M33 45 L25 70 L75 70 L67 45 Z M28 70 L20 95 L80 95 L72 70 Z M45 75 L45 95 L55 95 L55 75 Z"/>
            </svg>

            <div class="bell-wrapper" id="templeBell">
                <div class="bell-icon">🔔</div>
            </div>

            <button class="bless-btn" onclick="giveBlessings()">Bless Amma 🙏</button>
            
            <div class="blessings-display" id="blessingText"></div>
        </div>
    </div>

    <script>
        // Page Navigation Utility
        function navigateTo(pageNumber) {
            document.querySelectorAll('.page').forEach(page => page.classList.remove('active'));
            document.getElementById(`page${pageNumber}`).classList.add('active');
        }

        // Scene 1: Curtain Logic
        function openCurtains() {
            document.getElementById('curtainContainer').classList.add('curtains-open');
        }

        // Scene 2: Gift Box and Cake Explosion Logic
        let cakeTriggered = false;
        function burstCakes(giftElement) {
            if (cakeTriggered) return; // Prevent multiple clicks causing clutter
            cakeTriggered = true;

            // Stop rotation and hide the box
            document.getElementById('spinningBox').style.animation = 'none';
            giftElement.style.transform = 'scale(0)';
            giftElement.style.transition = 'transform 0.5s ease';

            const cakeZone = document.getElementById('cakeZone');
            const cakeEmojis = ['🎂', '🍰', '🧁', '🍩', '✨'];

            // Generate 25 explosive floating cakes
            for (let i = 0; i < 25; i++) {
                const cake = document.createElement('div');
                cake.className = 'cake-particle';
                cake.innerText = cakeEmojis[Math.floor(Math.random() * cakeEmojis.length)];
                
                // Position in center initially
                cake.style.left = '50%';
                cake.style.top = '50%';
                cakeZone.appendChild(cake);

                // Math calculation for a radial scatter effect
                const angle = Math.random() * Math.PI * 2;
                const distance = 150 + Math.random() * 200;
                const x = Math.cos(angle) * distance;
                const y = Math.sin(angle) * distance;

                // Execute the visual burst
                setTimeout(() => {
                    cake.style.opacity = '1';
                    cake.style.transform = `translate(-50%, -50%) translate(${x}px, ${y}px) scale(1.2)`;
                }, 50);

                // Slowly clear out the floating components
                setTimeout(() => {
                    cake.style.opacity = '0';
                }, 1200);
            }

            // Bring out transition button seamlessly 
            setTimeout(() => {
                document.getElementById('toPage3Btn').style.display = 'block';
                document.getElementById('toPage3Btn').style.animation = 'fadeIn 1s forwards';
            }, 1000);
        }

        // Scene 3: Temple Sound Synthesizer & Traditional Blessings 
        function playBellSound() {
            // Generates an instant purely-synthetic divine metallic bell tone using Web Audio API
            try {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                const ctx = new AudioContext();
                
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                
                osc.type = 'sine';
                osc.frequency.setValueAtTime(880, ctx.currentTime); // High pitch resonance
                
                gain.gain.setValueAtTime(0.5, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 1.5); // Echo decay
                
                osc.connect(gain);
                gain.connect(ctx.destination);
                
                osc.start();
                osc.stop(ctx.currentTime + 1.5);
            } catch(e) {
                console.log("Audio playing not supported or blocked by browser policies.");
            }
        }

        function giveBlessings() {
            const bell = document.getElementById('templeBell');
            const display = document.getElementById('blessingText');
            
            // Activate the physical swinging bell animation
            bell.classList.add('ringing');
            playBellSound();

            setTimeout(() => {
                bell.classList.remove('ringing');
            }, 1800);

            // Sacred Telugu traditional birthday wishes
            display.innerHTML = `
                నూరేళ్ళు ఆయురారోగ్యాలతో వర్ధిల్లాలి! 🌸
                <span class="translation">(May you live a long life filled with infinite health and happiness!)</span>
                <br>
                అమ్మా! మీకు జన్మదిన శుభాకాంక్షలు! ❤️
                <span class="translation">(Happy Birthday to you, Mom!)</span>
            `;
            display.style.opacity = '1';
        }
    </script>
</body>
</html>
