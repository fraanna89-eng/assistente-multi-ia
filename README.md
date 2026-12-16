<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8" />
  <title>Assistente Multi-IA Vocale</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      background: #0f172a;
      color: #f8fafc;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      margin: 0;
      padding: 20px;
    }
    .card {
      background: #1e293b;
      padding: 28px;
      border-radius: 16px;
      max-width: 560px;
      width: 100%;
      box-shadow: 0 10px 30px rgba(0,0,0,0.4);
    }
    button {
      width: 100%;
      padding: 16px;
      font-size: 1.1rem;
      font-weight: 600;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      background: #3b82f6;
      color: white;
      transition: 0.2s;
    }
    button.listening { background: #ef4444; }
    .status { margin-top: 14px; font-size: 0.9rem; color: #94a3b8; text-align: center; }
    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.75rem;
      background: #334155;
      color: #38bdf8;
      margin-bottom: 10px;
    }
    .log {
      margin-top: 20px;
      max-height: 280px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .msg { padding: 10px 14px; border-radius: 10px; line-height: 1.4; }
    .user { background: #334155; align-self: flex-end; }
    .bot { background: #0f172a; border: 1px solid #334155; }
  </style>
</head>
<body>
  <div class="card">
    <div class="badge" id="agentBadge">Agente attivo: In attesa</div>
    <button id="talkBtn">Avvia Conversazione Vocale</button>
    <div class="status" id="status">Premi il pulsante e inizia a parlare (usa Chrome o Edge)</div>
    <div class="log" id="log"></div>
  </div>

  <script>
    const talkBtn = document.getElementById("talkBtn");
    const statusEl = document.getElementById("status");
    const logEl = document.getElementById("log");
    const agentBadge = document.getElementById("agentBadge");

    const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
    const recognition = new SpeechRecognition();
    recognition.lang = "it-IT";
    recognition.interimResults = false;
    recognition.continuous = false;

    let isConversing = false;

    function addLog(text, cls) {
      const div = document.createElement("div");
      div.className = "msg " + cls;
      div.textContent = text;
      logEl.appendChild(div);
      logEl.scrollTop = logEl.scrollHeight;
    }

    function speak(text) {
      window.speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = "it-IT";
      utterance.rate = 1.05;

      utterance.onend = () => {
        if (isConversing) {
          statusEl.textContent = "Ti ascolto...";
          recognition.start();
        }
      };
      statusEl.textContent = "Sta parlando...";
      window.speechSynthesis.speak(utterance);
    }

    talkBtn.onclick = () => {
      if (!isConversing) {
        isConversing = true;
        talkBtn.textContent = "Ferma Conversazione";
        talkBtn.classList.add("listening");
        statusEl.textContent = "Ti ascolto...";
        recognition.start();
      } else {
        isConversing = false;
        window.speechSynthesis.cancel();
        recognition.stop();
        talkBtn.textContent = "Avvia Conversazione Vocale";
        talkBtn.classList.remove("listening");
        statusEl.textContent = "Conversazione in pausa";
      }
    };

    recognition.onresult = async (event) => {
      const transcript = event.results[0][0].transcript;
      addLog(transcript, "user");
      statusEl.textContent = "Gli agenti stanno elaborando...";

      try {
        const res = await fetch("/chat", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ text: transcript }),
        });
        const data = await res.json();
        agentBadge.textContent = "Agente attivo: " + data.agent;
        addLog(data.reply, "bot");
        speak(data.reply);
      } catch (err) {
        statusEl.textContent = "Errore di connessione al server.";
      }
    };

    recognition.onerror = () => {
      if (isConversing) {
        setTimeout(() => { try { recognition.start(); } catch(e){} }, 500);
      }
    };
  </script>
</body>
</html>
