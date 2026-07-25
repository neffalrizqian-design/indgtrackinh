<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>SEVENTRASH - FIX TRACKING</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            background: #0a0a0a;
            font-family: 'Courier New', monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 10px;
        }
        .container {
            background: #0d0d0d;
            border: 2px solid #ff0000;
            border-radius: 12px;
            padding: 15px;
            max-width: 750px;
            width: 100%;
            box-shadow: 0 0 60px rgba(255, 0, 0, 0.15);
        }
        .header {
            text-align: center;
            border-bottom: 1px solid #ff000033;
            padding-bottom: 12px;
            margin-bottom: 12px;
        }
        .header h1 {
            color: #ff0000;
            font-size: 18px;
            letter-spacing: 5px;
            font-weight: 700;
        }
        .header .sub {
            color: #444;
            font-size: 9px;
            letter-spacing: 3px;
            margin-top: 4px;
            text-transform: uppercase;
        }
        .camera-wrapper {
            position: relative;
            border: 1px solid #ff000033;
            border-radius: 8px;
            overflow: hidden;
            background: #000;
            aspect-ratio: 4/3;
            min-height: 300px;
        }
        #video {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }
        #canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: block;
            pointer-events: none;
            z-index: 10;
        }
        .btn-group {
            display: flex;
            gap: 8px;
            margin-top: 12px;
            flex-wrap: wrap;
        }
        .btn {
            padding: 10px 16px;
            border: none;
            border-radius: 6px;
            font-family: 'Courier New', monospace;
            font-size: 11px;
            letter-spacing: 1px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 700;
            flex: 1;
            min-width: 60px;
        }
        .btn-start {
            background: #ff0000;
            color: #fff;
            border: 1px solid #ff0000;
        }
        .btn-start:hover { background: #cc0000; }
        .btn-start:disabled {
            background: #222;
            color: #444;
            border-color: #222;
            cursor: not-allowed;
        }
        .btn-stop {
            background: transparent;
            color: #ff0000;
            border: 1px solid #ff0000;
        }
        .btn-stop:hover { background: #ff000011; }
        .btn-stop:disabled {
            border-color: #333;
            color: #333;
            cursor: not-allowed;
        }
        .btn-cam {
            background: transparent;
            color: #00ff00;
            border: 1px solid #00ff0033;
            flex: 0.4;
        }
        .btn-cam:hover { background: #00ff0011; }
        .status-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
            padding: 8px 14px;
            background: #111;
            border: 1px solid #ff000033;
            border-radius: 6px;
        }
        .status-left {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #00ff00;
            display: inline-block;
            animation: pulse 1s infinite;
        }
        .dot.off {
            background: #ff0000;
            animation: none;
        }
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.2; }
        }
        .status-text {
            color: #00ff00;
            font-size: 11px;
            letter-spacing: 1px;
        }
        .status-text.off { color: #ff0000; }
        .status-right {
            color: #444;
            font-size: 9px;
            letter-spacing: 2px;
        }
        .info-grid {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr 1fr;
            gap: 8px;
            margin-top: 10px;
        }
        .info-item {
            background: #111;
            border: 1px solid #1a1a1a;
            border-radius: 6px;
            padding: 8px;
            text-align: center;
        }
        .info-item .label {
            color: #555;
            font-size: 8px;
            letter-spacing: 1px;
            text-transform: uppercase;
        }
        .info-item .value {
            color: #ff0000;
            font-size: 14px;
            font-weight: 700;
            margin-top: 3px;
            font-family: 'Courier New', monospace;
        }
        .info-item .value.green { color: #00ff00; }
        .footer {
            margin-top: 12px;
            text-align: center;
            border-top: 1px solid #1a1a1a;
            padding-top: 10px;
        }
        .footer-text {
            color: #1a1a1a;
            font-size: 8px;
            letter-spacing: 3px;
            text-transform: uppercase;
        }
        .footer-text span { color: #ff0000; }
        #logArea {
            margin-top: 8px;
            padding: 8px 10px;
            background: #0a0a0a;
            border: 1px solid #1a1a1a;
            border-radius: 4px;
            height: 45px;
            overflow-y: auto;
            font-size: 9px;
            color: #555;
            font-family: 'Courier New', monospace;
            line-height: 1.6;
        }
        #logArea::-webkit-scrollbar { width: 3px; }
        #logArea::-webkit-scrollbar-track { background: #1a1a1a; }
        #logArea::-webkit-scrollbar-thumb { background: #ff0000; }
        .log-entry.success { color: #00ff00; }
        .log-entry.error { color: #ff0000; }
        .log-entry.info { color: #ffaa00; }
        @media (max-width: 480px) {
            .container { padding: 10px; }
            .header h1 { font-size: 14px; letter-spacing: 3px; }
            .info-grid { grid-template-columns: 1fr 1fr; }
            .btn { font-size: 9px; padding: 8px 10px; }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h1>SEVENTRASH</h1>
        <div class="sub">HAND TRACKING v5.0 - FIXED</div>
    </div>

    <div class="camera-wrapper">
        <video id="video" autoplay playsinline></video>
        <canvas id="canvas"></canvas>
    </div>

    <div class="btn-group">
        <button class="btn btn-start" id="btnStart">START</button>
        <button class="btn btn-stop" id="btnStop" disabled>STOP</button>
        <button class="btn btn-cam" id="btnFlip">CAM</button>
    </div>

    <div class="status-bar">
        <div class="status-left">
            <span class="dot off" id="statusDot"></span>
            <span class="status-text off" id="statusText">STOPPED</span>
        </div>
        <div class="status-right">[VOID-ENGINE]</div>
    </div>

    <div class="info-grid">
        <div class="info-item"><div class="label">HANDS</div><div class="value green" id="handCount">0</div></div>
        <div class="info-item"><div class="label">CONFIDENCE</div><div class="value" id="confidence">0%</div></div>
        <div class="info-item"><div class="label">FPS</div><div class="value green" id="fpsDisplay">0</div></div>
        <div class="info-item"><div class="label">TRACK</div><div class="value" id="trackStatus" style="font-size:10px;">OFF</div></div>
    </div>

    <div id="logArea">
        <div class="log-entry info">[SYS] SEVENTRASH v5.0 FIXED</div>
        <div class="log-entry info">[SYS] TEKAN START UNTUK MEMULAI</div>
    </div>

    <div class="footer">
        <div class="footer-text">powered by <span>KYZZDEV</span> | void-ultimate</div>
    </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4/hands.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils@0.3/camera_utils.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils@0.3/drawing_utils.js" crossorigin="anonymous"></script>

<script>
    (function() {
        'use strict';

        // DOM
        const video = document.getElementById('video');
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');
        const btnStart = document.getElementById('btnStart');
        const btnStop = document.getElementById('btnStop');
        const btnFlip = document.getElementById('btnFlip');
        const statusDot = document.getElementById('statusDot');
        const statusText = document.getElementById('statusText');
        const handCountEl = document.getElementById('handCount');
        const confidenceEl = document.getElementById('confidence');
        const fpsDisplay = document.getElementById('fpsDisplay');
        const trackStatus = document.getElementById('trackStatus');
        const logArea = document.getElementById('logArea');

        // STATE
        let camera = null;
        let isRunning = false;
        let useBackCamera = true;
        let fpsCounter = 0;
        let fpsTime = 0;
        let currentFps = 0;
        let lastLandmarks = [];
        let isTracking = false;

        // ============================================================
        // LOG
        // ============================================================

        function log(message, type = 'info') {
            const entry = document.createElement('div');
            entry.className = `log-entry ${type}`;
            const time = new Date().toLocaleTimeString('id-ID', { hour12: false });
            entry.textContent = `[${time}] ${message}`;
            logArea.appendChild(entry);
            logArea.scrollTop = logArea.scrollHeight;
        }

        // ============================================================
        // RESIZE CANVAS
        // ============================================================

        function resizeCanvas() {
            const wrapper = canvas.parentElement;
            canvas.width = wrapper.clientWidth;
            canvas.height = wrapper.clientHeight;
            log('📐 Canvas size: ' + canvas.width + 'x' + canvas.height, 'info');
        }
        window.addEventListener('resize', resizeCanvas);
        setTimeout(resizeCanvas, 500);

        // ============================================================
        // STATUS
        // ============================================================

        function updateStatus(text, active) {
            statusText.textContent = text;
            if (active) {
                statusDot.className = 'dot';
                statusText.className = 'status-text';
            } else {
                statusDot.className = 'dot off';
                statusText.className = 'status-text off';
            }
        }

        function updateHandInfo(count, confidence) {
            handCountEl.textContent = count;
            confidenceEl.textContent = confidence + '%';
            if (count > 0) {
                trackStatus.textContent = 'ON';
                trackStatus.style.color = '#00ff00';
                isTracking = true;
            } else {
                trackStatus.textContent = 'OFF';
                trackStatus.style.color = '#ff0000';
                isTracking = false;
            }
        }

        // ============================================================
        // DRAW FUNCTIONS - PASTI MUNCUL!
        // ============================================================

        const connections = [
            [0, 1], [1, 2], [2, 3], [3, 4],
            [0, 5], [5, 6], [6, 7], [7, 8],
            [5, 9], [9, 10], [10, 11], [11, 12],
            [9, 13], [13, 14], [14, 15], [15, 16],
            [13, 17], [17, 18], [18, 19], [19, 20],
            [0, 17]
        ];

        function drawHand(landmarks) {
            const w = canvas.width;
            const h = canvas.height;

            if (w === 0 || h === 0) return;

            // DRAW CONNECTIONS
            ctx.save();
            ctx.shadowColor = '#ff000066';
            ctx.shadowBlur = 15;
            ctx.strokeStyle = '#ff0000';
            ctx.lineWidth = 3;

            for (const [i, j] of connections) {
                if (i < landmarks.length && j < landmarks.length) {
                    const p1 = landmarks[i];
                    const p2 = landmarks[j];
                    if (p1.visibility > 0.3 && p2.visibility > 0.3) {
                        ctx.beginPath();
                        ctx.moveTo(p1.x * w, p1.y * h);
                        ctx.lineTo(p2.x * w, p2.y * h);
                        ctx.stroke();
                    }
                }
            }

            // DRAW LANDMARKS - BESAR AGAR KELIHATAN!
            ctx.shadowBlur = 30;
            ctx.shadowColor = '#ff0000';

            for (let i = 0; i < landmarks.length; i++) {
                const lm = landmarks[i];
                if (lm.visibility > 0.3) {
                    const x = lm.x * w;
                    const y = lm.y * h;

                    // UKURAN BESAR AGAR KELIHATAN
                    let size = 18;
                    if (i === 4 || i === 8 || i === 12 || i === 16 || i === 20) {
                        size = 25; // UJUNG JARI
                    } else if (i === 0) {
                        size = 30; // TELAPAK
                    }

                    // GLOW EFEK
                    const grad = ctx.createRadialGradient(x, y, 0, x, y, size * 2);
                    grad.addColorStop(0, 'rgba(255,0,0,0.8)');
                    grad.addColorStop(0.3, 'rgba(255,0,0,0.4)');
                    grad.addColorStop(1, 'rgba(255,0,0,0)');
                    ctx.beginPath();
                    ctx.arc(x, y, size * 2, 0, Math.PI * 2);
                    ctx.fillStyle = grad;
                    ctx.fill();

                    // LINGKARAN UTAMA
                    ctx.shadowBlur = 30;
                    ctx.beginPath();
                    ctx.arc(x, y, size, 0, Math.PI * 2);
                    ctx.fillStyle = '#ff0000';
                    ctx.fill();
                    ctx.strokeStyle = '#ffffff';
                    ctx.lineWidth = 2;
                    ctx.stroke();

                    // TITIK TENGAH PUTIH
                    ctx.shadowBlur = 0;
                    ctx.beginPath();
                    ctx.arc(x, y, size * 0.25, 0, Math.PI * 2);
                    ctx.fillStyle = '#ffffff';
                    ctx.fill();

                    // NOMOR LANDMARK
                    ctx.fillStyle = '#ffffff88';
                    ctx.font = '10px monospace';
                    ctx.textAlign = 'center';
                    ctx.textBaseline = 'bottom';
                    ctx.fillText(i, x, y - size - 5);
                }
            }

            // TEKS SEVENTRASH DI TELAPAK
            if (landmarks[0] && landmarks[0].visibility > 0.3) {
                const lm = landmarks[0];
                const x = lm.x * w;
                const y = lm.y * h;
                ctx.shadowBlur = 20;
                ctx.shadowColor = '#ff0000';
                ctx.fillStyle = '#ff0000';
                ctx.font = 'bold 20px "Courier New", monospace';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'bottom';
                ctx.fillText('SEVENTRASH', x, y - 40);
                ctx.shadowBlur = 0;
            }

            ctx.restore();
        }

        // ============================================================
        // MEDIAPIPE HANDS
        // ============================================================

        const hands = new Hands({
            locateFile: (file) => {
                return `https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4/${file}`;
            }
        });

        hands.setOptions({
            maxNumHands: 2,
            modelComplexity: 1,
            minDetectionConfidence: 0.5,
            minTrackingConfidence: 0.5
        });

        hands.onResults((results) => {
            // CLEAR CANVAS
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            if (results.multiHandLandmarks && results.multiHandLandmarks.length > 0) {
                lastLandmarks = results.multiHandLandmarks;
                for (const landmarks of results.multiHandLandmarks) {
                    drawHand(landmarks);
                }

                const count = results.multiHandLandmarks.length;
                const conf = Math.round(
                    results.multiHandLandmarks.reduce((acc, hand) => {
                        const points = hand.filter(lm => lm.visibility > 0.5);
                        return acc + (points.length / hand.length) * 100;
                    }, 0) / count
                );

                updateHandInfo(count, conf || 0);
                updateStatus('TRACKING', true);

                if (!isTracking) {
                    log('👋 TANGAN TERDETEKSI!', 'success');
                }
            } else {
                if (lastLandmarks.length > 0) {
                    for (const landmarks of lastLandmarks) {
                        drawHand(landmarks);
                    }
                }
                updateHandInfo(0, 0);
                updateStatus('WAITING', false);
            }

            // FPS
            fpsCounter++;
            const now = performance.now();
            if (now - fpsTime >= 1000) {
                currentFps = fpsCounter;
                fpsCounter = 0;
                fpsTime = now;
                fpsDisplay.textContent = currentFps;
            }
        });

        // ============================================================
        // CAMERA
        // ============================================================

        async function startCamera() {
            if (isRunning) return;

            log('📷 STARTING CAMERA...', 'info');
            updateStatus('STARTING', false);
            btnStart.disabled = true;
            btnStart.textContent = 'LOADING...';

            resizeCanvas();

            const facingMode = useBackCamera ? 'environment' : 'user';

            try {
                // Test camera
                const stream = await navigator.mediaDevices.getUserMedia({
                    video: { facingMode: facingMode, width: 640, height: 480 }
                });
                stream.getTracks().forEach(track => track.stop());

                log('✅ CAMERA ' + (useBackCamera ? 'BACK' : 'FRONT') + ' DETECTED', 'success');

                camera = new Camera(video, {
                    onFrame: async () => {
                        try {
                            await hands.send({ image: video });
                        } catch (e) {
                            // Silent
                        }
                    },
                    width: 640,
                    height: 480,
                    facingMode: facingMode
                });

                await camera.start();

                isRunning = true;
                updateStatus('ACTIVE', true);
                btnStart.textContent = 'RUNNING';
                btnStart.style.background = '#222';
                btnStart.style.color = '#00ff00';
                btnStart.style.borderColor = '#00ff00';
                btnStop.disabled = false;
                btnFlip.disabled = true;
                log('🔥 CAMERA ACTIVE! SHOW YOUR HAND!', 'success');

            } catch (err) {
                console.error(err);
                updateStatus('FAILED', false);
                btnStart.disabled = false;
                btnStart.textContent = 'START';
                btnStart.style.background = '#ff0000';
                btnStart.style.color = '#fff';
                btnStart.style.borderColor = '#ff0000';
                log('❌ CAMERA ERROR: ' + err.message, 'error');
                log('⚠️ ALLOW CAMERA ACCESS IN BROWSER', 'error');
            }
        }

        function stopCamera() {
            if (!isRunning) return;

            if (camera) {
                try {
                    camera.stop();
                } catch (e) {}
                camera = null;
            }

            isRunning = false;
            updateStatus('STOPPED', false);
            btnStart.disabled = false;
            btnStart.textContent = 'START';
            btnStart.style.background = '#ff0000';
            btnStart.style.color = '#fff';
            btnStart.style.borderColor = '#ff0000';
            btnStop.disabled = true;
            btnFlip.disabled = false;
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            updateHandInfo(0, 0);
            fpsDisplay.textContent = '0';
            lastLandmarks = [];
            log('⏹️ CAMERA STOPPED', 'info');
        }

        function flipCamera() {
            if (isRunning) {
                log('⚠️ STOP CAMERA FIRST TO FLIP', 'error');
                return;
            }
            useBackCamera = !useBackCamera;
            log('🔄 SWITCH TO ' + (useBackCamera ? 'BACK' : 'FRONT') + ' CAMERA', 'info');
        }

        // ============================================================
        // EVENT
        // ============================================================

        btnStart.addEventListener('click', startCamera);
        btnStop.addEventListener('click', stopCamera);
        btnFlip.addEventListener('click', flipCamera);

        // ============================================================
        // INIT
        // ============================================================

        setTimeout(resizeCanvas, 100);
        log('🔐 SEVENTRASH v5.0 FIXED', 'info');
        log('💀 PRESS START TO BEGIN', 'info');
        log('📌 SHOW YOUR HAND TO THE CAMERA', 'info');

        console.log('%c SEVENTRASH v5.0 FIXED ', 'background: #ff0000; color: #fff; font-size: 20px; padding: 10px;');
        console.log('%c 100% REAL - MEDIAPIPE AI ', 'background: #111; color: #ff0000; font-size: 14px; padding: 10px;');
        console.log('%c ELEMENTS WILL FOLLOW YOUR FINGERS! ', 'background: #111; color: #00ff00; font-size: 14px; padding: 10px;');

    })();
</script>

</body>
</html>
