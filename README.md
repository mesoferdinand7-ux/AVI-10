<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Autobot Extender System - Aviator Predictor</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #000000;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            color: #ffffff;
            padding: 20px 0;
        }

        .container {
            width: 100%;
            max-width: 420px;
            background: linear-gradient(180deg, #0a0a0a 0%, #111111 50%, #0a0a0a 100%);
            border: 1px solid #2a2a2a;
            border-radius: 20px;
            padding: 30px 25px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .container::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, transparent, #7b2ff7, transparent);
        }

        .title {
            font-size: 36px;
            font-weight: 900;
            color: #ffffff;
            letter-spacing: 3px;
            margin-bottom: 5px;
            text-shadow: 0 0 10px rgba(255, 255, 255, 0.3);
        }

        .subtitle {
            font-size: 14px;
            font-weight: 600;
            color: #00e676;
            letter-spacing: 4px;
            margin-bottom: 20px;
            text-transform: uppercase;
        }

        .time-display {
            background: linear-gradient(135deg, #1a0a2e, #2d1b4e);
            border: 1px solid #7b2ff7;
            border-radius: 10px;
            padding: 10px;
            margin-bottom: 15px;
            font-size: 13px;
        }

        .time-display .label {
            color: #00e676;
            font-weight: 700;
            letter-spacing: 2px;
            font-size: 11px;
        }

        .time-display .time {
            color: #ffffff;
            font-size: 20px;
            font-weight: 900;
            letter-spacing: 2px;
            margin-top: 3px;
        }

        .status-box {
            background: linear-gradient(135deg, #1a0a2e, #2d1b4e);
            border: 1px solid #7b2ff7;
            border-radius: 12px;
            padding: 14px 18px;
            margin-bottom: 12px;
        }

        .status-text {
            color: #ffffff;
            font-size: 14px;
            font-weight: 700;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .status-text .highlight {
            color: #7b2ff7;
        }

        .status-text .green {
            color: #00e676;
        }

        .warning-box {
            background: linear-gradient(135deg, #0d1a0d, #1a2e1a);
            border: 1px solid #00e676;
            border-radius: 12px;
            padding: 14px 18px;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 12px;
            text-align: left;
        }

        .warning-icon {
            font-size: 22px;
            color: #00e676;
            flex-shrink: 0;
        }

        .warning-text {
            color: #00e676;
            font-size: 13px;
            font-weight: 600;
            line-height: 1.4;
        }

        .history-box {
            background: #0a0a0a;
            border: 1px solid #2a2a2a;
            border-radius: 10px;
            padding: 10px;
            margin-bottom: 15px;
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 6px;
        }

        .history-item {
            background: #1a0a2e;
            border: 1px solid #7b2ff7;
            border-radius: 6px;
            padding: 4px 8px;
            font-size: 11px;
            font-weight: 700;
            color: #00e676;
            min-width: 50px;
        }

        .history-item.low {
            border-color: #ff4444;
            color: #ff6666;
        }

        .engine-circle {
            width: 240px;
            height: 240px;
            border-radius: 50%;
            background: radial-gradient(circle at 40% 40%, #7b2ff7, #4a1a8a, #2d0f5e);
            border: 4px solid #00e676;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            margin: 0 auto 20px;
            box-shadow:
                0 0 30px rgba(123, 47, 247, 0.5),
                0 0 60px rgba(123, 47, 247, 0.3),
                0 0 90px rgba(0, 230, 118, 0.2),
                inset 0 0 30px rgba(0, 0, 0, 0.5);
            position: relative;
            cursor: pointer;
            transition: all 0.3s ease;
            padding: 20px;
        }

        .engine-circle:hover {
            box-shadow:
                0 0 40px rgba(123, 47, 247, 0.7),
                0 0 80px rgba(123, 47, 247, 0.4),
                0 0 120px rgba(0, 230, 118, 0.3),
                inset 0 0 30px rgba(0, 0, 0, 0.5);
            transform: scale(1.02);
        }

        .engine-circle.active {
            background: radial-gradient(circle at 40% 40%, #00e676, #00c853, #009624);
            border-color: #7b2ff7;
            box-shadow:
                0 0 30px rgba(0, 230, 118, 0.5),
                0 0 60px rgba(0, 230, 118, 0.3),
                0 0 90px rgba(123, 47, 247, 0.2),
                inset 0 0 30px rgba(0, 0, 0, 0.5);
            animation: pulse-active 1.5s ease-in-out infinite;
        }

        @keyframes pulse-active {
            0%, 100% {
                box-shadow:
                    0 0 30px rgba(0, 230, 118, 0.5),
                    0 0 60px rgba(0, 230, 118, 0.3),
                    0 0 90px rgba(123, 47, 247, 0.2),
                    inset 0 0 30px rgba(0, 0, 0, 0.5);
            }
            50% {
                box-shadow:
                    0 0 50px rgba(0, 230, 118, 0.8),
                    0 0 100px rgba(0, 230, 118, 0.5),
                    0 0 150px rgba(123, 47, 247, 0.4),
                    inset 0 0 30px rgba(0, 0, 0, 0.5);
            }
        }

        .engine-circle::before {
            content: '';
            position: absolute;
            top: -8px;
            left: -8px;
            right: -8px;
            bottom: -8px;
            border-radius: 50%;
            border: 2px solid rgba(0, 230, 118, 0.3);
            animation: pulse-ring 2s ease-in-out infinite;
        }

        @keyframes pulse-ring {
            0%, 100% {
                transform: scale(1);
                opacity: 1;
            }
            50% {
                transform: scale(1.05);
                opacity: 0.5;
            }
        }

        .signal-label {
            font-size: 11px;
            font-weight: 700;
            color: rgba(255, 255, 255, 0.8);
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 5px;
        }

        .signal-value {
            font-size: 42px;
            font-weight: 900;
            color: #ffffff;
            letter-spacing: 2px;
            text-shadow: 0 0 15px rgba(255, 255, 255, 0.7);
            line-height: 1;
        }

        .signal-confidence {
            font-size: 12px;
            font-weight: 700;
            color: rgba(255, 255, 255, 0.9);
            margin-top: 8px;
            letter-spacing: 1px;
        }

        .countdown-box {
            margin-top: 15px;
            padding: 10px 20px;
            background: rgba(0, 0, 0, 0.6);
            border-radius: 10px;
            border: 2px solid #7b2ff7;
        }

        .countdown-label {
            font-size: 10px;
            font-weight: 700;
            color: #7b2ff7;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 5px;
        }

        .countdown-timer {
            font-size: 28px;
            font-weight: 900;
            color: #00e676;
            letter-spacing: 3px;
            text-shadow: 0 0 10px rgba(0, 230, 118, 0.5);
        }

        .countdown-timer.warning {
            color: #ffaa00;
            animation: blink-warning 1s infinite;
        }

        .countdown-timer.danger {
            color: #ff4444;
            animation: blink-danger 0.5s infinite;
        }

        @keyframes blink-warning {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.6; }
        }

        @keyframes blink-danger {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.7; transform: scale(1.05); }
        }

        .engine-status-text {
            font-size: 22px;
            font-weight: 900;
            color: #ffffff;
            letter-spacing: 3px;
            text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
        }

        .analysis-box {
            background: #0a0a0a;
            border: 1px solid #2a2a2a;
            border-radius: 10px;
            padding: 10px;
            margin-bottom: 15px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }

        .analysis-item {
            background: #111;
            border-radius: 6px;
            padding: 8px;
        }

        .analysis-item .a-label {
            font-size: 9px;
            color: #7b2ff7;
            font-weight: 700;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .analysis-item .a-value {
            font-size: 14px;
            color: #00e676;
            font-weight: 900;
            margin-top: 2px;
        }

        .start-btn {
            width: 100%;
            padding: 18px;
            background: linear-gradient(135deg, #00e676, #00c853);
            color: #000000;
            font-size: 18px;
            font-weight: 800;
            letter-spacing: 3px;
            text-transform: uppercase;
            border: none;
            border-radius: 14px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 20px rgba(0, 230, 118, 0.4);
        }

        .start-btn:hover {
            background: linear-gradient(135deg, #00c853, #00e676);
            box-shadow: 0 6px 30px rgba(0, 230, 118, 0.6);
            transform: translateY(-2px);
        }

        .start-btn:active {
            transform: translateY(1px);
            box-shadow: 0 2px 10px rgba(0, 230, 118, 0.3);
        }

        .start-btn.stop {
            background: linear-gradient(135deg, #7b2ff7, #5a1fbf);
            color: #ffffff;
            box-shadow: 0 4px 20px rgba(123, 47, 247, 0.4);
        }

        .start-btn.stop:hover {
            background: linear-gradient(135deg, #5a1fbf, #7b2ff7);
            box-shadow: 0 6px 30px rgba(123, 47, 247, 0.6);
        }

        .bad-hour-indicator {
            display: inline-block;
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 10px;
            font-weight: 800;
            letter-spacing: 1px;
            margin-top: 5px;
        }

        .bad-hour-indicator.active {
            background: #ff4444;
            color: #ffffff;
            animation: blink 1s infinite;
        }

        .bad-hour-indicator.safe {
            background: #00e676;
            color: #000000;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        .signal-history {
            background: #0a0a0a;
            border: 1px solid #2a2a2a;
            border-radius: 10px;
            padding: 10px;
            margin-bottom: 15px;
            max-height: 100px;
            overflow-y: auto;
        }

        .signal-history-title {
            font-size: 10px;
            color: #7b2ff7;
            font-weight: 700;
            letter-spacing: 2px;
            margin-bottom: 6px;
            text-transform: uppercase;
        }

        .signal-history-item {
            display: flex;
            justify-content: space-between;
            padding: 4px 8px;
            border-bottom: 1px solid #1a1a1a;
            font-size: 11px;
        }

        .signal-history-item:last-child {
            border-bottom: none;
        }

        .signal-history-item .sh-time {
            color: #888;
        }

        .signal-history-item .sh-value {
            color: #00e676;
            font-weight: 700;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1 class="title">AUTOBOT</h1>
        <p class="subtitle">Aviator Predictor Engine</p>

        <div class="time-display">
            <div class="label">CENTRAL AFRICA TIME (CAT • UTC+2)</div>
            <div class="time" id="catTime">--:--:--</div>
        </div>

        <div class="status-box">
            <div class="status-text">
                SYSTEM STATUS: <span class="highlight" id="statusText">BAD HOUR RUNTIME</span>
            </div>
            <div class="bad-hour-indicator active" id="badHourIndicator">⚡ BAD HOUR ACTIVE ⚡</div>
        </div>

        <div class="warning-box">
            <span class="warning-icon">⚠</span>
            <span class="warning-text">Apply Bad Hour Rules before you Attack. Max signal: 2.89X</span>
        </div>

        <div class="analysis-box">
            <div class="analysis-item">
                <div class="a-label">Pattern Avg</div>
                <div class="a-value" id="patternAvg">--</div>
            </div>
            <div class="analysis-item">
                <div class="a-label">Trend</div>
                <div class="a-value" id="trendValue">--</div>
            </div>
            <div class="analysis-item">
                <div class="a-label">Volatility</div>
                <div class="a-value" id="volatility">--</div>
            </div>
            <div class="analysis-item">
                <div class="a-label">Seed Hash</div>
                <div class="a-value" id="seedHash">--</div>
            </div>
        </div>

        <div class="history-box" id="historyBox">
            <div class="history-item low">--</div>
            <div class="history-item low">--</div>
            <div class="history-item low">--</div>
            <div class="history-item low">--</div>
            <div class="history-item low">--</div>
        </div>

        <div class="engine-circle" id="engineCircle">
            <div class="signal-label" id="signalLabel" style="display:none;">NEXT SIGNAL</div>
            <div class="signal-value" id="signalValue" style="display:none;">--</div>
            <div class="signal-confidence" id="signalConfidence" style="display:none;">--</div>
            
            <div class="countdown-box" id="countdownBox" style="display:none;">
                <div class="countdown-label">Next Signal In</div>
                <div class="countdown-timer" id="countdownTimer">30:00</div>
            </div>
            
            <div class="engine-status-text" id="engineText">ENGINE OFF</div>
        </div>

        <div class="signal-history" id="signalHistoryBox" style="display:none;">
            <div class="signal-history-title">Signal Log</div>
            <div id="signalHistoryList"></div>
        </div>

        <button class="start-btn" id="startBtn" onclick="toggleEngine()">START ENGINE</button>
    </div>

    <script>
        // ===================== AVIATOR PREDICTOR ALGORITHM =====================
        
        const MAX_SIGNAL = 2.89;
        const BAD_HOUR_THRESHOLD = 2.0;
        const HISTORY_SIZE = 10;
        const SIGNAL_INTERVAL = 30; // 30 seconds between signals (2 signals per minute)

        // Seeded pseudo-random number generator (Mulberry32)
        function mulberry32(seed) {
            return function() {
                seed |= 0;
                seed = seed + 0x6D2B79F5 | 0;
                let t = seed;
                t = Math.imul(t ^ t >>> 15, t | 1);
                t ^= t + Math.imul(t ^ t >>> 7, t | 61);
                return ((t ^ t >>> 14) >>> 0) / 4294967296;
            }
        }

        // Generate a deterministic seed from CAT time + pattern
        function generateSeed(history) {
            const now = new Date();
            const catOffset = 2 * 60 * 60 * 1000;
            const catTime = new Date(now.getTime() + catOffset);
            
            const timeHash = catTime.getHours() * 3600 + 
                            catTime.getMinutes() * 60 + 
                            catTime.getSeconds();
            
            const patternHash = history.reduce((acc, val, idx) => {
                return acc + (val * (idx + 1) * 7);
            }, 0);
            
            return (timeHash * 9301 + patternHash * 49297) % 233280;
        }

        // Simulate Aviator multiplier using provably-fair-like distribution
        function simulateAviatorMultiplier(rng) {
            const r = rng();
            const houseEdge = 0.04;
            const raw = (1 - houseEdge) / (1 - r);
            return Math.min(raw, 50);
        }

        // Generate pattern history (simulated past rounds)
        function generatePatternHistory() {
            const seed = Date.now() % 100000;
            const rng = mulberry32(seed);
            const history = [];
            
            for (let i = 0; i < HISTORY_SIZE; i++) {
                const m = simulateAviatorMultiplier(rng);
                const badHourBias = rng() < 0.7 ? 0.3 : 1;
                history.push(Math.min(m * badHourBias, 10));
            }
            return history;
        }

        // Analyze pattern - detect bad hour
        function analyzePattern(history) {
            const avg = history.reduce((a, b) => a + b, 0) / history.length;
            
            const firstHalf = history.slice(0, Math.floor(history.length / 2));
            const secondHalf = history.slice(Math.floor(history.length / 2));
            const firstAvg = firstHalf.reduce((a, b) => a + b, 0) / firstHalf.length;
            const secondAvg = secondHalf.reduce((a, b) => a + b, 0) / secondHalf.length;
            const trend = secondAvg - firstAvg;
            
            const variance = history.reduce((acc, val) => acc + Math.pow(val - avg, 2), 0) / history.length;
            const volatility = Math.sqrt(variance);
            
            const isBadHour = avg < BAD_HOUR_THRESHOLD;
            
            return { avg, trend, volatility, isBadHour };
        }

        // Generate signal based on pattern analysis
        function generateSignal(history, analysis) {
            const seed = generateSeed(history);
            const rng = mulberry32(seed);
            
            let baseSignal = analysis.avg * 0.85;
            const noise = (rng() - 0.5) * 0.4;
            let signal = baseSignal + noise;
            
            signal = Math.min(signal, MAX_SIGNAL);
            signal = Math.max(signal, 1.10);
            signal = Math.floor(signal * 100) / 100;
            
            const confidence = Math.min(95, Math.max(60, 
                100 - (analysis.volatility * 10) + (analysis.isBadHour ? 15 : 0)
            ));
            
            return { signal, confidence: Math.round(confidence) };
        }

        // Format CAT time
        function getCATTime() {
            const now = new Date();
            const catOffset = 2 * 60 * 60 * 1000;
            const catTime = new Date(now.getTime() + catOffset);
            
            const h = String(catTime.getUTCHours()).padStart(2, '0');
            const m = String(catTime.getUTCMinutes()).padStart(2, '0');
            const s = String(catTime.getUTCSeconds()).padStart(2, '0');
            return `${h}:${m}:${s}`;
        }

        // Format countdown timer
        function formatCo
