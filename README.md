# MY_ASSISTANT
Personal AI Voice Assistant
index.html
\<!DOCTYPE html>

\<html lang="en"> \<head> \<meta charset="UTF-8"> \<meta name="viewport" content="width=device-width, initial-scale=1.0"> \<title>MY ASSISTANT\</title>

\<style> \* {     margin: 0;     padding: 0;     box-sizing: border-box; }  body {     background: #030916;     color: #00d9ff;     font-family: Arial, sans-serif;     min-height: 100vh;     display: flex;     flex-direction: column;     align-items: center;     justify-content: center;     padding: 20px; }  h1 {     letter-spacing: 5px;     text-shadow: 0 0 15px #00d9ff;     margin-bottom: 35px; }  .circle {     width: 190px;     height: 190px;     border: 3px solid #00d9ff;     border-radius: 50%;     box-shadow: 0 0 25px #00d9ff, inset 0 0 25px #00d9ff;     display: flex;     align-items: center;     justify-content: center;     font-size: 65px;     animation: pulse 2s infinite; }  @keyframes pulse {     50% {         box-shadow: 0 0 50px #008cff, inset 0 0 40px #008cff;     } }  .status {     margin: 30px;     font-size: 14px; }  button {     background: transparent;     border: 1px solid #00d9ff;     color: #00d9ff;     padding: 14px 35px;     border-radius: 30px;     font-size: 16px;     margin: 8px; }  button\:active {     background: #00d9ff;     color: #030916; }  #reply {     margin-top: 25px;     text-align: center;     color: white; } \</style>

\</head>

\<body>

\<h1>MY ASSISTANT\</h1>

\<div class="circle">AI\</div>

\<div class="status">SYSTEM ONLINE\</div>

\<button onclick="speak()">ACTIVATE VOICE\</button>

\<button onclick="listen()">TALK TO ME\</button>

\<div id="reply">Hello! I am your personal AI assistant.\</div>

\<script>
function speak() {
&#x20;   let speech = new SpeechSynthesisUtterance(
&#x20;       "Hello Sir. My Assistant is online. How may I help you?"
&#x20;   );
&#x20;   speech.lang = "en-US";
&#x20;   speechSynthesis.speak(speech);
}

function listen() {
&#x20;   const SpeechRecognition =
&#x20;       window\.SpeechRecognition ||
&#x20;       window\.webkitSpeechRecognition;

&#x20;   if (!SpeechRecognition) {
&#x20;       document.getElementById("reply").innerText =
&#x20;           "Voice recognition is not supported in this browser.";
&#x20;       return;
&#x20;   }

&#x20;   const recognition = new SpeechRecognition();
&#x20;   recognition.lang = "hi-IN";

&#x20;   recognition.onresult = function(event) {
&#x20;       let text = event.results[0][0].transcript;
&#x20;       document.getElementById("reply").innerText = text;
&#x20;       let speech = new SpeechSynthesisUtterance(
&#x20;           "आपने कहा " + text
&#x20;       );
&#x20;       speech.lang = "hi-IN";
&#x20;       speechSynthesis.speak(speech);
&#x20;   };

&#x20;   recognition.start();
}
\</script>

\</body>
\</html>
