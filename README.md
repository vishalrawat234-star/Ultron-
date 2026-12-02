<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#070b16">
<title>ULTRON Voice Assistant – Mic Fix</title>
<style>
:root{--red:#ff304f;--muted:#9bb0c4}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 50% 34%,#24101d 0,#0a1020 42%,#03060d 100%);color:#eaf8ff;font-family:Arial,sans-serif;min-height:100vh}
main{max-width:560px;margin:auto;padding:22px 16px 34px}
header{display:flex;justify-content:space-between;align-items:center;border:1px solid #ff304f66;padding:12px 14px;border-radius:14px;background:#090d18cc}
.brand{font-weight:800;letter-spacing:4px;color:#ff536a;font-size:22px}.status{font-size:11px;color:#8fffc4}
h1{text-align:center;font-size:13px;letter-spacing:3px;color:#9eb7cc;font-weight:500;margin:26px 0 8px}
.core-wrap{display:grid;place-items:center;margin:12px auto 20px;height:210px}
.core{width:175px;height:175px;border-radius:50%;border:2px solid var(--red);display:grid;place-items:center;position:relative;background:radial-gradient(circle,#ff536a 0,#8d1028 12%,#180b19 42%,#080d19 70%);box-shadow:0 0 22px var(--red),inset 0 0 25px #ff304f66;animation:pulse 3s infinite}
.core:before,.core:after{content:"";position:absolute;border:1px solid #ff536f;border-radius:50%;inset:-15px;opacity:.65}.core:after{inset:-29px;border-style:dashed;animation:spin 22s linear infinite}
.core span{font-size:31px;font-weight:900;letter-spacing:2px}
@keyframes pulse{50%{box-shadow:0 0 42px var(--red),inset 0 0 35px #ff304f99}}@keyframes spin{to{transform:rotate(360deg)}}
.panel{border:1px solid #ff304f55;background:#090e1bdd;border-radius:14px;padding:15px;margin:12px 0}
.small{font-size:11px;color:#ff8192;letter-spacing:2px}.reply{min-height:58px;line-height:1.5;margin-top:8px}
.controls{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px}
button{border:1px solid #ff536a;background:linear-gradient(135deg,#42101f,#160d19);color:#fff;border-radius:12px;padding:14px 10px;font-weight:700;font-size:14px}
button:active{transform:scale(.98)}button.primary{grid-column:1/-1;background:linear-gradient(135deg,#a91e3a,#4c1024)}
input{width:100%;margin-top:10px;padding:14px;border-radius:10px;border:1px solid #ff536a66;background:#050a14;color:white;font-size:15px}
.note{font-size:12px;color:var(--muted);line-height:1.55}.log{font-size:13px;white-space:pre-wrap;color:#c6d9e8;min-height:22px}
footer{text-align:center;color:#607b92;font-size:11px;margin-top:20px}
</style></head>
<body><main>
<header><div class="brand">ULTRON</div><div class="status" id="status">● STANDBY</div></header>
<h1>VOICE CONTROL SYSTEM</h1>
<div class="core-wrap"><div class="core"><span>U</span></div></div>
<section class="panel"><div class="small">ASSISTANT RESPONSE</div><div class="reply" id="reply">नमस्ते! मैं ULTRON हूँ। माइक बटन दबाकर बोलें या संदेश लिखें।</div></section>
<section class="panel"><div class="small">VOICE COMMAND</div>
<div class="controls">
<button class="primary" id="listen">🎙 बोलें / SPEAK</button><button id="stop">■ रोकें / STOP</button>
<button id="repeat">🔊 दोबारा सुनें</button><button id="lang">🌐 भाषा: हिंदी</button>
</div>
<input id="typed" placeholder="यहाँ संदेश लिखें / Type a message">
<div class="controls"><button class="primary" id="send">भेजें / SEND</button></div></section>
<section class="panel"><div class="small">MICROPHONE DIAGNOSTIC</div><div class="log" id="log">तैयार। माइक टेस्ट के लिए SPEAK दबाएँ।</div></section>
<p class="note">महत्वपूर्ण: इसे Android Chrome में HTTPS वेबसाइट के रूप में खोलें। फोन की Settings → Apps → Chrome → Permissions → Microphone में Allow करें। WhatsApp/ChatGPT जैसे दूसरे ऐप का माइक बंद करके दोबारा कोशिश करें। कुछ ब्राउज़र Speech Recognition सपोर्ट नहीं करते।</p>
<footer>ULTRON • PERSONAL VOICE ASSISTANT • MIC FIX DEMO</footer>
</main>
<script>
const $=id=>document.getElementById(id);
let lastReply=$('reply').textContent, langMode=0, recognition=null, listening=false;
function setStatus(s){$('status').textContent='● '+s}
function speak(t){lastReply=t;if(!('speechSynthesis'in window))return;speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(t);u.lang=langMode?'en-IN':'hi-IN';u.rate=.95;speechSynthesis.speak(u)}
function answer(raw){const q=raw.trim().toLowerCase();if(!q)return;let a;
if(/hello|hi|namaste|नमस्ते|हेलो/.test(q))a='नमस्ते! ULTRON सिस्टम तैयार है। बताइए, मैं आपकी क्या मदद करूँ?';
else if(/time|समय|टाइम/.test(q))a='इस डेमो में लाइव समय उपलब्ध नहीं है।';
else if(/who are you|तुम कौन|कौन हो/.test(q))a='मैं ULTRON हूँ, आपका शुरुआती voice assistant demo।';
else if(/help|मदद/.test(q))a='आप नमस्ते, तुम कौन हो, और मदद जैसे आसान सवाल पूछ सकते हैं।';
else a='आपने कहा: '+raw+'. इस demo में अभी सीमित commands हैं।';
$('reply').textContent=a;$('log').textContent='आपने कहा: '+raw+'\nULTRON: '+a;speak(a)}
function explainError(code){
const map={
'not-allowed':'माइक की अनुमति नहीं मिली। Chrome की Microphone permission को Allow करें और पेज reload करें।',
'permission-denied':'माइक की अनुमति बंद है। Android Settings → Apps → Chrome → Permissions → Microphone → Allow करें।',
'audio-capture':'फोन का माइक उपलब्ध नहीं है या किसी दूसरे ऐप में व्यस्त है। दूसरे ऐप बंद करके फिर कोशिश करें।',
'no-speech':'आवाज़ नहीं मिली। माइक के पास साफ़ बोलकर फिर कोशिश करें।',
'network':'Speech recognition की नेटवर्क सेवा उपलब्ध नहीं है। इंटरनेट चालू करके फिर कोशिश करें।',
'service-not-allowed':'इस पेज/ब्राउज़र को speech service इस्तेमाल करने की अनुमति नहीं है। HTTPS पर Chrome में खोलें।',
'aborted':'सुनना रोक दिया गया। दोबारा SPEAK दबाएँ.'
};
return map[code]||('माइक शुरू नहीं हो पाया ('+code+')। Chrome permission और HTTPS जाँचें।');
}
async function startListening(){
if(listening&&recognition){try{recognition.stop()}catch(e){}}
const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
if(!SR){setStatus('VOICE NOT SUPPORTED');$('log').textContent='इस ब्राउज़र में Speech Recognition उपलब्ध नहीं है। Android Chrome के नवीनतम संस्करण में HTTPS पेज खोलें।';return}
if(!window.isSecureContext){setStatus('HTTPS REQUIRED');$('log').textContent='यह पेज सुरक्षित context (HTTPS) में नहीं खुला है। file:// से माइक recognition काम नहीं कर सकता। इसे HTTPS लिंक से खोलें।';return}
if(!navigator.mediaDevices||!navigator.mediaDevices.getUserMedia){setStatus('MIC API UNAVAILABLE');$('log').textContent='ब्राउज़र microphone API उपलब्ध नहीं है। Chrome अपडेट करें और HTTPS इस्तेमाल करें।';return}
try{
$('log').textContent='माइक अनुमति माँगी जा रही है…';
const stream=await navigator.mediaDevices.getUserMedia({audio:true});
stream.getTracks().forEach(t=>t.stop());
recognition=new SR();recognition.lang=langMode?'en-IN':'hi-IN';recognition.interimResults=false;recognition.maxAlternatives=1;
recognition.onstart=()=>{listening=true;setStatus('LISTENING');$('log').textContent='सुन रहा हूँ… अब बोलें।'};
recognition.onerror=e=>{listening=false;setStatus('MIC ERROR');$('log').textContent=explainError(e.error)};
recognition.onend=()=>{listening=false;if($('status').textContent.includes('LISTENING'))setStatus('STANDBY')};
recognition.onresult=e=>{const spoken=e.results?.[0]?.[0]?.transcript||'';if(spoken)answer(spoken)};
recognition.start();
}catch(e){setStatus('MIC ERROR');const name=e&&e.name?e.name:'unknown';
$('log').textContent=(name==='NotAllowedError'||name==='SecurityError')?'माइक permission blocked है। Android Settings → Apps → Chrome → Permissions → Microphone → Allow करें।':name==='NotFoundError'?'कोई microphone नहीं मिला।':name==='NotReadableError'?'माइक दूसरे ऐप में व्यस्त है या इस्तेमाल नहीं हो पा रहा।':'माइक error: '+name+'. Chrome permission और HTTPS जाँचें।'}
}
$('listen').onclick=startListening;
$('stop').onclick=()=>{if(recognition){try{recognition.stop()}catch(e){}}if('speechSynthesis'in window)speechSynthesis.cancel();listening=false;setStatus('STANDBY');$('log').textContent='सुनना रोक दिया गया।'};
$('repeat').onclick=()=>speak(lastReply);
$('send').onclick=()=>{answer($('typed').value);$('typed').value=''};
$('typed').addEventListener('keydown',e=>{if(e.key==='Enter')$('send').click()});
$('lang').onclick=()=>{langMode=1-langMode;$('lang').textContent=langMode?'🌐 Language: English':'🌐 भाषा: हिंदी'};
</script></body></html>
