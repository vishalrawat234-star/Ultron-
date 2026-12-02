<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ULTRON AI — Advanced Voice & Command System</title>
    <style>
        :root {
            --primary: #00f3ff;
            --secondary: #ff2a5f;
            --bg-dark: #06090e;
            --panel-bg: rgba(13, 20, 31, 0.85);
            --border-glow: rgba(0, 243, 255, 0.35);
            --text-main: #e6f4f8;
            --text-muted: #7f9ba8;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background: radial-gradient(circle at 50% 15%, #0f2035 0%, var(--bg-dark) 75%);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 16px;
        }

        .app-shell {
            width: 100%;
            max-width: 480px;
            background: var(--panel-bg);
            border: 1px solid var(--border-glow);
            border-radius: 24px;
            padding: 22px;
            box-shadow: 0 0 40px rgba(0, 243, 255, 0.12), inset 0 0 20px rgba(0, 243, 255, 0.05);
            backdrop-filter: blur(14px);
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        /* Header */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255, 255, 255, 0.08);
            padding-bottom: 12px;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .brand h1 {
            font-size: 1.35rem;
            letter-spacing: 3px;
            color: var(--primary);
            text-shadow: 0 0 12px rgba(0, 243, 255, 0.5);
        }

        .status-pill {
            font-size: 0.72rem;
            font-weight: 700;
            padding: 4px 10px;
            border-radius: 999px;
            background: rgba(0, 243, 255, 0.12);
            color: var(--primary);
            border: 1px solid var(--border-glow);
            letter-spacing: 1px;
        }

        .status-pill.listening {
            background: rgba(255, 42, 95, 0.2);
            color: var(--secondary);
            border-color: var(--secondary);
            animation: blink 1s infinite;
        }

        @keyframes blink {
            50% { opacity: 0.5; }
        }

        /* Visualizer Core */
        .core-stage {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 10px 0;
            position: relative;
        }

        .orb-ring {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            border: 2px dashed var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            animation: spin 12s linear infinite;
            box-shadow: 0 0 25px rgba(0, 243, 255, 0.25);
            transition: all 0.3s ease;
        }

        .orb-ring.active {
            border-color: var(--secondary);
            box-shadow: 0 0 45px rgba(255, 42, 95, 0.6);
            transform: scale(1.08);
            animation-duration: 3s;
        }

        .orb-core {
            width: 78px;
            height: 78px;
            border-radius: 50%;
            background: radial-gradient(circle, #ffffff 0%, var(--primary) 45%, #004e59 100%);
            box-shadow: 0 0 30px var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            font-size: 1.5rem;
            color: #041017;
            animation: counterSpin 12s linear infinite;
            cursor: pointer;
            user-select: none;
        }

        .orb-ring.active .orb-core {
            background: radial-gradient(circle, #ffffff 0%, var(--secondary) 50%, #5c0018 100%);
            box-shadow: 0 0 35px var(--secondary);
            animation-duration: 3s;
        }

        @keyframes spin { 100% { transform: rotate(360deg); } }
        @keyframes counterSpin { 100% { transform: rotate(-360deg); } }

        /* Chat / Log Console */
        .console-box {
            background: rgba(0, 0, 0, 0.45);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 16px;
            height: 210px;
            overflow-y: auto;
            padding: 12px;
            display: flex;
            flex-direction: column;
            gap: 10px;
            scroll-behavior: smooth;
        }

        .msg {
            max-width: 85%;
            padding: 9px 13px;
            border-radius: 14px;
            font-size: 0.9rem;
            line-height: 1.4;
            word-wrap: break-word;
        }

        .msg.ai {
            align-self: flex-start;
            background: rgba(0, 243, 255, 0.12);
            border: 1px solid rgba(0, 243, 255, 0.25);
            color: #dffaff;
        }

        .msg.user {
            align-self: flex-end;
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.15);
            color: #ffffff;
        }

        /* Quick Command Chips */
        .chips {
            display: flex;
            gap: 8px;
            overflow-x: auto;
            padding-bottom: 4px;
            scrollbar-width: none;
        }
        .chips::-webkit-scrollbar { display: none; }

        .chip {
            white-space: nowrap;
            background: rgba(255, 255, 255, 0.06);
            border: 1px solid rgba(0, 243, 255, 0.25);
            color: var(--primary);
            padding: 6px 12px;
            border-radius: 999px;
            font-size: 0.78rem;
            cursor: pointer;
            transition: 0.2s;
        }

        .chip:hover {
            background: var(--primary);
            color: #000;
        }

        /* Controls */
        .controls-row {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 8px;
        }

        .btn {
            padding: 11px 8px;
            border-radius: 12px;
            border: 1px solid var(--border-glow);
            background: rgba(0, 243, 255, 0.1);
            color: var(--text-main);
            font-weight: 600;
            font-size: 0.82rem;
            cursor: pointer;
            transition: 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }

        .btn:hover {
            background: rgba(0, 243, 255, 0.25);
        }

        .btn-speak {
            background: linear-gradient(135deg, #00c6ff, #0072ff);
            border: none;
            color: #fff;
            box-shadow: 0 4px 15px rgba(0, 114, 255, 0.4);
        }

        .btn-stop {
            background: rgba(255, 42, 95, 0.18);
            border-color: rgba(255, 42, 95, 0.4);
            color: #ff8fa8;
        }

        /* Text Input Row */
        .input-row {
            display: flex;
            gap: 8px;
        }

        input[type="text"] {
            flex: 1;
            background: rgba(0, 0, 0, 0.5);
            border: 1px solid rgba(255, 255, 255, 0.15);
            border-radius: 12px;
            padding: 11px 14px;
            color: #fff;
            font-size: 0.9rem;
            outline: none;
        }

        input[type="text"]:focus {
            border-color: var(--primary);
        }

        .btn-send {
            background: var(--primary);
            color: #051017;
            border: none;
            padding: 0 18px;
            border-radius: 12px;
            font-weight: 700;
            cursor: pointer;
        }

        .footer-info {
            text-align: center;
            font-size: 0.72rem;
            color: var(--text-muted);
        }
    </style>
</head>
<body>

<div class="app-shell">
    <!-- Header -->
    <div class="header">
        <div class="brand">
            <h1>ULTRON</h1>
        </div>
        <div class="status-pill" id="statusBadge">STANDBY</div>
    </div>

    <!-- Animated Core -->
    <div class="core-stage">
        <div class="orb-ring" id="orbRing" onclick="startListening()">
            <div class="orb-core">U</div>
        </div>
    </div>

    <!-- Chat Console -->
    <div class="console-box" id="consoleBox">
        <div class="msg ai">नमस्ते! मैं ULTRON हूँ। बोलने के लिए माइक बटन दबाएं या नीचे कमांड लिखें।</div>
    </div>

    <!-- Quick Suggestions -->
    <div class="chips">
        <div class="chip" onclick="runQuick('अभी समय क्या है')">⏰ समय</div>
        <div class="chip" onclick="runQuick('आज की तारीख क्या है')">📅 तारीख</div>
        <div class="chip" onclick="runQuick('बैटरी कितनी है')">🔋 बैटरी</div>
        <div class="chip" onclick="runQuick('यूट्यूब खोलो')">▶️ YouTube</div>
        <div class="chip" onclick="runQuick('एक जोक सुनाओ')">😂 जोक</div>
        <div class="chip" onclick="runQuick('25 * 16 कितना होता है')">🧮 हिसाब</div>
    </div>

    <!-- Main Voice Buttons -->
    <div class="controls-row">
        <button class="btn btn-speak" onclick="startListening()">🎙️ बोलें</button>
        <button class="btn btn-stop" onclick="stopAll()">⏹️ रोकें</button>
        <button class="btn" id="langBtn" onclick="toggleLanguage()">🌐 हिंदी</button>
    </div>

    <!-- Text Command Input -->
    <div class="input-row">
        <input type="text" id="textInput" placeholder="यहाँ कमांड लिखें (जैसे: सर्च करो भारत)..." onkeypress="if(event.key==='Enter') sendText()">
        <button class="btn-send" onclick="sendText()">भेजें</button>
    </div>

    <div class="footer-info" id="diagText">सिस्टम तैयार है • Chrome में Mic Permission Allow रखें</div>
</div>

<script>
    const consoleBox = document.getElementById('consoleBox');
    const statusBadge = document.getElementById('statusBadge');
    const orbRing = document.getElementById('orbRing');
    const textInput = document.getElementById('textInput');
    const langBtn = document.getElementById('langBtn');
    const diagText = document.getElementById('diagText');

    let currentLang = 'hi-IN';
    let lastReply = "नमस्ते! मैं ULTRON हूँ।";

    // Speech Recognition Setup
    const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
    const recognition = SpeechRecognition ? new SpeechRecognition() : null;

    if (recognition) {
        recognition.lang = currentLang;
        recognition.interimResults = false;
        recognition.maxAlternatives = 1;

        recognition.onstart = () => {
            statusBadge.innerText = "LISTENING...";
            statusBadge.classList.add('listening');
            orbRing.classList.add('active');
            diagText.innerText = "सुन रहा हूँ... अब बोलिए";
        };

        recognition.onend = () => {
            statusBadge.innerText = "STANDBY";
            statusBadge.classList.remove('listening');
            orbRing.classList.remove('active');
            diagText.innerText = "सिस्टम तैयार है";
        };

        recognition.onerror = (e) => {
            statusBadge.innerText = "ERROR";
            orbRing.classList.remove('active');
            diagText.innerText = "माइक एरर: " + e.error + " (HTTPS और Mic Permission जांचें)";
        };

        recognition.onresult = (event) => {
            const transcript = event.results[0][0].transcript;
            addMessage(transcript, 'user');
            processCommand(transcript);
        };
    } else {
        diagText.innerText = "यह ब्राउज़र वॉइस इनपुट सपोर्ट नहीं करता, कृपया टाइप करें।";
    }

    function startListening() {
        window.speechSynthesis.cancel();
        if (!recognition) {
            alert("आपके ब्राउज़र में Speech Recognition उपलब्ध नहीं है। Google Chrome का उपयोग करें।");
            return;
        }
        try {
            recognition.lang = currentLang;
            recognition.start();
        } catch (err) {
            recognition.stop();
        }
    }

    function stopAll() {
        window.speechSynthesis.cancel();
        if (recognition) {
            try { recognition.stop(); } catch (e) {}
        }
        statusBadge.innerText = "STANDBY";
        statusBadge.classList.remove('listening');
        orbRing.classList.remove('active');
    }

    function toggleLanguage() {
        if (currentLang === 'hi-IN') {
            currentLang = 'en-US';
            langBtn.innerText = '🌐 English';
            speak("Language switched to English.");
        } else {
            currentLang = 'hi-IN';
            langBtn.innerText = '🌐 हिंदी';
            speak("भाषा हिंदी कर दी गई है।");
        }
    }

    function addMessage(text, sender) {
        const div = document.createElement('div');
        div.className = `msg ${sender}`;
        div.innerText = text;
        consoleBox.appendChild(div);
        consoleBox.scrollTop = consoleBox.scrollHeight;
    }

    function speak(text) {
        lastReply = text;
        addMessage(text, 'ai');
        window.speechSynthesis.cancel();
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = currentLang;
        utterance.rate = 1.02;
        utterance.pitch = 0.95;

        utterance.onstart = () => {
            statusBadge.innerText = "SPEAKING...";
            orbRing.classList.add('active');
        };
        utterance.onend = () => {
            statusBadge.innerText = "STANDBY";
            orbRing.classList.remove('active');
        };

        window.speechSynthesis.speak(utterance);
    }

    function sendText() {
        const val = textInput.value.trim();
        if (!val) return;
        addMessage(val, 'user');
        textInput.value = '';
        processCommand(val);
    }

    function runQuick(cmd) {
        addMessage(cmd, 'user');
        processCommand(cmd);
    }

    async function processCommand(rawInput) {
        const cmd = rawInput.toLowerCase().trim();

        // 1. Greeting
        if (cmd.includes('नमस्ते') || cmd.includes('हेलो') || cmd.includes('hello') || cmd.includes('hi ultron')) {
            speak("नमस्ते! बताइए मैं आपकी क्या सहायता कर सकता हूँ?");
        }
        // 2. Identity
        else if (cmd.includes('तुम कौन हो') || cmd.includes('आपका नाम') || cmd.includes('who are you') || cmd.includes('your name')) {
            speak("मैं ULTRON हूँ — आपका एडवांस पर्सनल एआई असिस्टेंट।");
        }
        // 3. Time
        else if (cmd.includes('समय') || cmd.includes('टाइम') || cmd.includes('time')) {
            const timeStr = new Date().toLocaleTimeString('hi-IN', { hour: '2-digit', minute: '2-digit' });
            speak(`अभी समय हो रहा है ${timeStr}`);
        }
        // 4. Date
        else if (cmd.includes('तारीख') || cmd.includes('आज क्या दिन') || cmd.includes('date') || cmd.includes('day')) {
            const dateStr = new Date().toLocaleDateString('hi-IN', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });
            speak(`आज ${dateStr} है।`);
        }
        // 5. Battery Status
        else if (cmd.includes('बैटरी') || cmd.includes('battery')) {
            if ('getBattery' in navigator) {
                const battery = await navigator.getBattery();
                const level = Math.round(battery.level * 100);
                const charging = battery.charging ? "और फ़ोन चार्ज हो रहा है" : "";
                speak(`आपके डिवाइस की बैटरी ${level} प्रतिशत है ${charging}।`);
            } else {
                speak("माफ़ कीजिए, यह ब्राउज़र बैटरी की जानकारी पढ़ने की अनुमति नहीं देता।");
            }
        }
        // 6. Open YouTube or Search on YouTube
        else if (cmd.includes('यूट्यूब') || cmd.includes('youtube')) {
            const query = cmd.replace(/यूट्यूब पर|यूट्यूब में|यूट्यूब|youtube|search|खोलो|ओपन|open|चलाओ/g, '').trim();
            if (query.length > 1) {
                speak(`YouTube पर "${query}" खोज रहा हूँ।`);
                window.open(`https://www.youtube.com/results?search_query=${encodeURIComponent(query)}`, '_blank');
            } else {
                speak("YouTube खोल रहा हूँ।");
                window.open('https://www.youtube.com', '_blank');
            }
        }
        // 7. Google Search
        else if (cmd.includes('सर्च') || cmd.includes('गूगल') || cmd.includes('search') || cmd.includes('google')) {
            const query = cmd.replace(/गूगल पर|सर्च करो|सर्च|गूगल|search|google|for/g, '').trim();
            if (query.length > 0) {
                speak(`Google पर "${query}" सर्च कर रहा हूँ।`);
                window.open(`https://www.google.com/search?q=${encodeURIComponent(query)}`, '_blank');
            } else {
                speak("Google खोल रहा हूँ।");
                window.open('https://www.google.com', '_blank');
            }
        }
        // 8. WhatsApp Web
        else if (cmd.includes('व्हाट्सएप') || cmd.includes('whatsapp')) {
            speak("WhatsApp खोल रहा हूँ।");
            window.open('https://web.whatsapp.com', '_blank');
        }
        // 9. Math Calculator
        else if (/[0-9]+\s*[\+\-\*\/x×÷]\s*[0-9]+/.test(cmd)) {
            try {
                const expr = cmd.replace(/[^0-9\+\-\*\/\.]/g, '').replace(/x|×/g, '*').replace(/÷/g, '/');
                const result = Function(`"use strict"; return (${expr})`)();
                speak(`इसका उत्तर ${result} है।`);
            } catch {
                speak("यह गणितीय समीकरण हल नहीं हो पाया।");
            }
        }
        // 10. Jokes
        else if (cmd.includes('जोक') || cmd.includes('चुटकुला') || cmd.includes('joke')) {
            const jokes = [
                "टीचर: बताओ, दुनिया का सबसे पुराना जानवर कौन सा है? पप्पू: ज़ेबरा! टीचर: वो कैसे? पप्पू: क्योंकि वो आज भी ब्लैक एंड व्हाइट है!",
                "मरीज़: डॉक्टर साहब, मुझे भूलने की बीमारी हो गई है। डॉक्टर: कब से? मरीज़: कब से क्या?",
                "एक आदमी ने AI से पूछा: क्या तुम मेरी तरह सोच सकते हो? AI बोला: नहीं, मैं लॉजिक से सोचता हूँ!"
            ];
            const randomJoke = jokes[Math.floor(Math.random() * jokes.length)];
            speak(randomJoke);
        }
        // 11. Clear Chat
        else if (cmd.includes('क्लियर') || cmd.includes('साफ करो') || cmd.includes('clear')) {
            consoleBox.innerHTML = '';
            speak("चैट स्क्रीन साफ़ कर दी गई है।");
        }
        // 12. Fallback -> Smart Google Search Offer
        else {
            speak(`मुझे "${rawInput}" का सीधा उत्तर नहीं मिला, इसलिए मैं इसे Google पर खोज रहा हूँ।`);
            setTimeout(() => {
                window.open(`https://www.google.com/search?q=${encodeURIComponent(rawInput)}`, '_blank');
            }, 1200);
        }
    }
</script>
</body>
</html>
