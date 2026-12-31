from pathlib import Path
import zipfile, textwrap, json

root = Path("/mnt/data/optivox-ai")
(root / "public").mkdir(parents=True, exist_ok=True)

files = {}

files["package.json"] = r'''{
  "name": "optivox-ai",
  "version": "1.0.0",
  "private": true,
  "description": "Optivox.ai — secure, streaming AI chat application",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  },
  "engines": {
    "node": ">=20"
  },
  "dependencies": {
    "express": "^4.21.2",
    "express-rate-limit": "^7.5.0",
    "helmet": "^8.0.0",
    "dotenv": "^16.4.7"
  }
}'''

files[".env.example"] = r'''# Copy this file to .env and set your private Groq API key.
# Never put this key in public frontend code or commit your .env file.
GROQ_API_KEY=gsk_replace_with_your_private_key
GROQ_MODEL=openai/gpt-oss-20b
PORT=3000
NODE_ENV=development
'''

files[".gitignore"] = r'''.env
node_modules/
.DS_Store
npm-debug.log*
'''

files["server.js"] = r'''require("dotenv").config();

const express = require("express");
const helmet = require("helmet");
const rateLimit = require("express-rate-limit");
const path = require("path");

const app = express();
const PORT = Number(process.env.PORT || 3000);
const GROQ_API_KEY = process.env.GROQ_API_KEY;
const GROQ_MODEL = process.env.GROQ_MODEL || "openai/gpt-oss-20b";
const GROQ_URL = "https://api.groq.com/openai/v1/chat/completions";

const SYSTEM_PROMPT = `
You are Optivox.ai, a capable, thoughtful, precise AI assistant created by Chirag Parashar.
If asked who created or founded Optivox.ai, answer clearly: "Created by Chirag Parashar."
The founder is Chirag Parashar.
Help with coding, learning, writing, planning, analysis, and creative tasks.
Be honest about uncertainty and limitations. Never claim to have performed actions or accessed
information that you have not. Format answers clearly using Markdown when useful.
`;

app.disable("x-powered-by");
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "https://cdn.jsdelivr.net"],
      styleSrc: ["'self'", "'unsafe-inline'", "https://fonts.googleapis.com", "https://cdn.jsdelivr.net"],
      fontSrc: ["'self'", "https://fonts.gstatic.com", "data:"],
      imgSrc: ["'self'", "data:", "blob:"],
      connectSrc: ["'self'"],
      mediaSrc: ["'self'", "blob:"],
      objectSrc: ["'none'"],
      upgradeInsecureRequests: []
    }
  }
}));
app.use(express.json({ limit: "1mb" }));
app.use(express.static(path.join(__dirname, "public")));

const chatLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 20,
  standardHeaders: "draft-7",
  legacyHeaders: false,
  message: { error: "Too many requests. Please wait a minute and try again." }
});

app.get("/api/health", (_req, res) => {
  res.json({
    ok: true,
    configured: Boolean(GROQ_API_KEY),
    provider: "Groq",
    model: GROQ_MODEL
  });
});

app.post("/api/chat", chatLimiter, async (req, res) => {
  if (!GROQ_API_KEY) {
    return res.status(503).json({
      error: "The server is missing GROQ_API_KEY. Add it to the host's environment variables and restart."
    });
  }

  const incoming = req.body && Array.isArray(req.body.messages) ? req.body.messages : null;
  if (!incoming || incoming.length === 0) {
    return res.status(400).json({ error: "A non-empty messages array is required." });
  }
  if (incoming.length > 40) {
    return res.status(400).json({ error: "This conversation is too long. Start a new chat." });
  }

  // Explicitly whitelist fields. Browser-supplied images, tools, model names,
  // system prompts, and other properties are never forwarded to Groq.
  const messages = [];
  for (const item of incoming) {
    if (!item || !["user", "assistant"].includes(item.role) || typeof item.content !== "string") {
      return res.status(400).json({ error: "Each message must have a user/assistant role and text content." });
    }
    if (item.content.length > 30000) {
      return res.status(413).json({ error: "A message is too large (30,000 characters maximum)." });
    }
    messages.push({ role: item.role, content: item.content });
  }

  const controller = new AbortController();
  let clientClosed = false;
  req.on("close", () => {
    // IncomingMessage close can fire after request body is consumed; only abort
    // if the response has not completed and the client disconnected.
    if (!res.writableEnded) {
      clientClosed = true;
      controller.abort();
    }
  });

  try {
    const upstream = await fetch(GROQ_URL, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${GROQ_API_KEY}`,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        model: GROQ_MODEL,
        messages: [{ role: "system", content: SYSTEM_PROMPT }, ...messages],
        temperature: 0.7,
        max_tokens: 4096,
        stream: true
      }),
      signal: controller.signal
    });

    if (!upstream.ok) {
      const detail = await upstream.text();
      let message = "The AI provider returned an error.";
      try {
        const parsed = JSON.parse(detail);
        message = parsed?.error?.message || message;
      } catch (_) {}
      if (!res.headersSent) {
        return res.status(upstream.status).json({ error: message });
      }
      return res.end();
    }

    res.status(200);
    res.set({
      "Content-Type": "text/event-stream; charset=utf-8",
      "Cache-Control": "no-cache, no-transform",
      "Connection": "keep-alive",
      "X-Accel-Buffering": "no"
    });
    res.flushHeaders?.();

    if (!upstream.body) {
      return res.end("data: [DONE]\n\n");
    }

    const reader = upstream.body.getReader();
    try {
      while (true) {
        const { done, value } = await reader.read();
        if (done || clientClosed) break;
        if (!res.write(Buffer.from(value))) {
          await new Promise(resolve => res.once("drain", resolve));
        }
      }
    } finally {
      try { reader.releaseLock(); } catch (_) {}
    }
    if (!res.writableEnded) res.end();
  } catch (error) {
    if (error.name === "AbortError" || clientClosed) return;
    console.error("Chat request failed:", error.message);
    if (!res.headersSent) {
      res.status(502).json({ error: "Unable to reach the AI provider. Please try again." });
    } else if (!res.writableEnded) {
      res.write(`data: ${JSON.stringify({ error: { message: "The upstream connection failed." } })}\n\n`);
      res.end();
    }
  }
});

app.get("*", (_req, res) => {
  res.sendFile(path.join(__dirname, "public", "index.html"));
});

app.listen(PORT, () => {
  console.log(`Optivox.ai is running on http://localhost:${PORT}`);
  if (!GROQ_API_KEY) console.warn("GROQ_API_KEY is not set. Add it to .env before using chat.");
});
'''

files["public/index.html"] = r'''<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="theme-color" content="#0f0f11">
  <meta name="description" content="Optivox.ai — a secure AI workspace. Created by Chirag Parashar.">
  <title>Optivox.ai — AI Workspace</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/highlight.js@11.10.0/styles/github-dark.min.css">
  <style>
    :root{color-scheme:dark;--bg:#0f0f11;--side:#171719;--surface:#1d1d20;--surface2:#242428;--line:#303035;--text:#f4f4f5;--muted:#a1a1aa;--accent:#a78bfa;--accent2:#7c3aed;--green:#86efac;--danger:#fb7185}
    *{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font:14px "DM Sans",sans-serif}button,input,textarea,select{font:inherit}button{cursor:pointer;color:inherit}button:focus-visible,input:focus-visible,textarea:focus-visible,select:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
    .app{min-height:100vh}.sidebar{position:fixed;inset:0 auto 0 0;width:270px;background:var(--side);border-right:1px solid var(--line);display:flex;flex-direction:column;padding:18px 13px;z-index:20;transition:transform .22s,width .22s}.brand{padding:7px 11px 22px;font:700 24px "Space Grotesk";letter-spacing:-1px}.brand span{color:#c4b5fd}.side-actions{display:grid;gap:7px}.side-btn,.history-item{border:1px solid transparent;background:transparent;color:#d4d4d8;text-align:left;border-radius:10px;padding:11px 12px;display:flex;align-items:center;gap:10px}.side-btn:hover,.history-item:hover{background:#252529}.side-btn.primary{background:#292331;border-color:#44344f}.history-label{font-size:11px;color:#71717a;text-transform:uppercase;letter-spacing:1px;padding:23px 11px 8px}.history{overflow:auto;display:grid;gap:3px}.history-item{width:100%;font-size:12px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;padding:9px 11px}.history-item.active{background:#2a2630;color:white}.history-item span{overflow:hidden;text-overflow:ellipsis}.history-item .delete{margin-left:auto;color:#777;opacity:0;padding:0 4px}.history-item:hover .delete{opacity:1}.sidebar-footer{margin-top:auto;border-top:1px solid var(--line);padding-top:13px}.founder{padding:12px 10px 3px;color:#a1a1aa;font-size:11px;line-height:1.7}.founder b{color:#e4d7ff;font-weight:600}
    .main{margin-left:270px;min-height:100vh;transition:margin .22s}.topbar{height:62px;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 24px;position:sticky;top:0;background:#0f0f11ed;backdrop-filter:blur(14px);z-index:10}.top-left{display:flex;align-items:center;gap:12px}.topbar strong{font:600 14px "Space Grotesk"}.muted{color:var(--muted)}.icon-btn,.btn{border:1px solid var(--line);background:var(--surface);border-radius:10px;padding:9px 12px;color:var(--text)}.icon-btn{width:37px;height:37px;padding:0;display:grid;place-items:center}.icon-btn:hover,.btn:hover{background:#2b2b30}.btn.primary{background:#f4f4f5;color:#171719;border-color:#f4f4f5;font-weight:700}.btn.primary:hover{background:#ddd6fe}.btn.danger{color:#fda4af}.model-pill{font-size:11px;color:#c4b5fd;background:#251d31;border:1px solid #43334f;border-radius:99px;padding:6px 10px}
    .content{width:min(900px,100%);margin:auto;padding:32px 25px 170px}.welcome{text-align:center;padding:76px 0 25px}.spark{font-size:28px;color:#c4b5fd}.welcome h1{font:600 clamp(30px,5vw,46px) "Space Grotesk";letter-spacing:-1.8px;margin:13px 0 8px}.welcome p{color:var(--muted);margin:0}.suggestions{max-width:680px;margin:30px auto 0;display:grid;grid-template-columns:repeat(2,1fr);gap:10px}.suggestion{background:#18181b;border:1px solid #303035;border-radius:13px;padding:14px;text-align:left}.suggestion:hover{border-color:#74618e;background:#201d25}.suggestion b{display:block;font-size:13px;margin-bottom:5px}.suggestion small{color:var(--muted)}
    #messages{max-width:820px;margin:0 auto}.message{display:flex;gap:13px;margin:26px 0;align-items:flex-start}.message.user{justify-content:flex-end}.message-body{min-width:0;max-width:calc(100% - 45px);line-height:1.72;font-size:14px}.message.user .message-body{background:#242428;border:1px solid #333338;padding:11px 15px;border-radius:17px 17px 5px 17px;max-width:80%;white-space:pre-wrap;overflow-wrap:anywhere}.message.assistant .message-body{flex:1}.avatar{width:29px;height:29px;flex:0 0 29px;border-radius:50%;display:grid;place-items:center;background:#292331;color:#d8b4fe;font-size:16px}.message p{margin:0 0 12px}.message p:last-child{margin-bottom:0}.message pre{position:relative;overflow:auto;background:#111113;border:1px solid #34343a;border-radius:12px;padding:15px;margin:12px 0}.message code{font-family:ui-monospace,SFMono-Regular,Consolas,monospace;font-size:12px}.message :not(pre)>code{background:#29292e;padding:2px 5px;border-radius:5px}.code-copy{position:absolute;right:8px;top:8px;background:#29292e;border:1px solid #45454b;border-radius:7px;padding:5px 8px;font-size:10px}.message a{color:#c4b5fd}.message ul,.message ol{padding-left:23px}.message table{border-collapse:collapse;display:block;overflow:auto}.message td,.message th{border:1px solid #414149;padding:7px 10px}.message-actions{display:flex;gap:5px;margin-top:8px}.message-actions button{font-size:11px;color:#999;background:transparent;border:0;padding:5px 7px;border-radius:6px}.message-actions button:hover{background:#242428;color:#fff}.attachment-preview{display:flex;align-items:center;gap:8px;margin-top:9px;font-size:11px;color:#c4b5fd}.attachment-preview img{width:64px;height:52px;object-fit:cover;border-radius:7px;border:1px solid #484052}
    .composer-wrap{position:fixed;bottom:0;left:270px;right:0;padding:22px 24px 14px;background:linear-gradient(transparent,#0f0f11 20%);z-index:9;transition:left .22s}.composer{max-width:850px;margin:auto;background:#1d1d20;border:1px solid #3b3b42;border-radius:18px;padding:10px 12px;box-shadow:0 15px 50px #0006}.composer textarea{display:block;width:100%;resize:none;max-height:180px;min-height:42px;background:transparent;border:0;outline:0;color:white;padding:7px 8px;line-height:1.5}.composer-bottom{display:flex;align-items:center;justify-content:space-between;gap:8px}.composer-tools{display:flex;align-items:center;gap:4px;flex-wrap:wrap}.tool{border:0;background:transparent;color:#a1a1aa;border-radius:8px;padding:8px 9px;font-size:12px}.tool:hover,.tool.active{background:#343039;color:#fff}.send-btn{width:37px;height:36px;border:0;border-radius:10px;background:#f4f4f5;color:#111;font-size:19px}.send-btn:disabled{opacity:.45;cursor:not-allowed}.stop-btn{border:1px solid #63323a;color:#fda4af;background:#28171b;border-radius:9px;padding:8px 11px;font-size:12px}.hint{text-align:center;color:#71717a;font-size:10px;margin-top:8px}.attachment-bar{display:flex;gap:8px;align-items:center;padding:2px 7px 7px;color:#c4b5fd;font-size:11px}.attachment-bar img{width:42px;height:35px;object-fit:cover;border-radius:6px}.attachment-bar button{border:0;background:transparent;color:#aaa}
    .modal-backdrop{position:fixed;inset:0;background:#000a;z-index:50;display:grid;place-items:center;padding:18px}.modal{width:min(520px,100%);background:#1b1b1f;border:1px solid #3a3a41;border-radius:17px;padding:21px;box-shadow:0 20px 80px #0009}.modal h2{font:600 19px "Space Grotesk";margin:0 0 15px}.field{display:grid;gap:7px;margin:13px 0}.field label{font-size:12px;color:#c4c4cc}.field input,.field select{width:100%;border:1px solid #3a3a41;background:#111114;color:white;border-radius:9px;padding:11px}.field small{color:#999;line-height:1.5}.modal-actions{display:flex;justify-content:flex-end;gap:8px;margin-top:18px}.hidden{display:none!important}.toast{position:fixed;z-index:100;bottom:105px;left:50%;transform:translateX(-50%);background:#eee7fb;color:#21172c;padding:10px 15px;border-radius:9px;box-shadow:0 8px 35px #0008;max-width:90%;text-align:center;font-size:12px}
    .sidebar-collapsed .sidebar{transform:translateX(-100%)}.sidebar-collapsed .main{margin-left:0}.sidebar-collapsed .composer-wrap{left:0}
    @media(max-width:760px){.sidebar{width:270px;transform:translateX(-100%);box-shadow:20px 0 60px #0008}.main{margin-left:0}.composer-wrap{left:0;padding:12px 10px 9px}.content{padding:20px 13px 160px}.topbar{padding:0 12px}.welcome{padding-top:55px}.suggestions{grid-template-columns:1fr}.message-body{max-width:calc(100% - 40px)}.model-pill{display:none}.mobile-open .sidebar{transform:translateX(0)}.mobile-open:after{content:"";position:fixed;inset:0;background:#0008;z-index:19}}
  </style>
</head>
<body>
<div class="app" id="app">
  <aside class="sidebar">
    <div class="brand">Optivox<span>.ai</span></div>
    <div class="side-actions">
      <button class="side-btn primary" id="newChat">＋ <span>New chat</span></button>
      <button class="side-btn" id="settingsOpen">⚙ <span>Settings</span></button>
    </div>
    <div class="history-label">Your conversations</div>
    <div class="history" id="historyList"></div>
    <div class="sidebar-footer">
      <button class="side-btn" id="aboutOpen">ⓘ <span>About Optivox.ai</span></button>
      <div class="founder"><b>Created by Chirag Parashar</b><br>Founder: Chirag Parashar</div>
    </div>
  </aside>
  <main class="main">
    <header class="topbar">
      <div class="top-left"><button class="icon-btn" id="toggleSidebar" aria-label="Toggle sidebar">☰</button><strong>Optivox.ai</strong></div>
      <div style="display:flex;align-items:center;gap:9px"><span class="model-pill" id="modelPill">Groq · default model</span><button class="icon-btn" id="topSettings" aria-label="Settings">⚙</button></div>
    </header>
    <section class="content">
      <div class="welcome" id="welcome">
        <div class="spark">✳</div>
        <h1>What can I help with?</h1>
        <p>Ask anything, build something, or explore an idea.</p>
        <div class="suggestions">
          <button class="suggestion" data-prompt="Explain a difficult concept in simple terms, with an example."><b>✧ Explain a concept</b><small>Make complex ideas easier to understand.</small></button>
          <button class="suggestion" data-prompt="Help me build a modern responsive website."><b>⌘ Build a website</b><small>Plan, code and improve a project.</small></button>
          <button class="suggestion" data-prompt="Give me five original creative project ideas."><b>◈ Brainstorm ideas</b><small>Explore possibilities and directions.</small></button>
          <button class="suggestion" data-prompt="Create a practical step-by-step learning plan for a new skill."><b>↗ Make a plan</b><small>Turn a goal into clear actions.</small></button>
        </div>
      </div>
      <div id="messages" aria-live="polite"></div>
    </section>
  </main>
</div>
<div class="composer-wrap">
  <div class="composer">
    <div class="attachment-bar hidden" id="attachmentBar"></div>
    <textarea id="prompt" rows="1" placeholder="Message Optivox.ai…" aria-label="Message"></textarea>
    <div class="composer-bottom">
      <div class="composer-tools">
        <button class="tool" id="attachBtn">＋ Attach</button><input type="file" id="imageInput" accept="image/*" hidden>
        <button class="tool" id="micBtn">🎙 <span id="micLabel">Voice</span></button>
        <select class="tool" id="languageSelect" aria-label="Speech language"><option value="en-US">EN</option><option value="hi-IN">हिंदी</option></select>
      </div>
      <div style="display:flex;gap:7px"><button class="stop-btn hidden" id="stopBtn">■ Stop</button><button class="send-btn" id="sendBtn" aria-label="Send message">↑</button></div>
    </div>
  </div>
  <div class="hint">Optivox.ai · Created by Chirag Parashar · AI responses may need verification</div>
</div>
<div class="modal-backdrop hidden" id="modalBackdrop"><div class="modal" id="modal"></div></div>
<script src="https://cdn.jsdelivr.net/npm/marked@12.0.2/marked.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/dompurify@3.1.6/dist/purify.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/highlight.js@11.10.0/lib/common.min.js"></script>
<script>
(() => {
  "use strict";
  const $ = s => document.querySelector(s);
  const STORAGE_KEY = "optivox_chats_v1";
  const SETTINGS_KEY = "optivox_settings_v1";
  const state = {
    chats: loadChats(), activeId: null, controller: null, generating: false,
    attachment: null, recognition: null, speaking: false, currentUtterance: null,
    voices: []
  };
  const uid = () => (crypto.randomUUID ? crypto.randomUUID() : Date.now().toString(36)+Math.random().toString(36).slice(2));
  function loadChats(){ try { const x=JSON.parse(localStorage.getItem(STORAGE_KEY)||"[]"); return Array.isArray(x)?x:[]; } catch { return []; } }
  function saveChats(){ localStorage.setItem(STORAGE_KEY,JSON.stringify(state.chats)); }
  function currentChat(){ return state.chats.find(c=>c.id===state.activeId)||null; }
  function escapeHtml(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
  function toast(msg){const el=document.createElement("div");el.className="toast";el.textContent=msg;document.body.append(el);setTimeout(()=>el.remove(),3300);}
  function openModal(html){$("#modal").innerHTML=html;$("#modalBackdrop").classList.remove("hidden");}
  function closeModal(){$("#modalBackdrop").classList.add("hidden");}
  $("#modalBackdrop").addEventListener("click",e=>{if(e.target===$("#modalBackdrop"))closeModal();});
  function settings(){const s=getSettings();openModal(`<h2>Settings</h2>
    <p class="muted" style="font-size:12px;line-height:1.6">Your API key is configured by the site owner on the server. Visitors never need to enter or see a key.</p>
    <div class="field"><label for="voiceSelect">Voice output</label><select id="voiceSelect"><option value="">System default</option></select><small>Available voices depend on your browser and operating system.</small></div>
    <div class="field"><label>Speech input language</label><select id="speechLang"><option value="en-US">English (US)</option><option value="hi-IN">Hindi (India)</option></select></div>
    <div class="modal-actions"><button class="btn" id="closeSettings">Close</button><button class="btn primary" id="saveSettings">Save</button></div>`);
    const voiceSel=$("#voiceSelect");populateVoices(voiceSel,s.voiceURI||"");$("#speechLang").value=s.lang||"en-US";
    $("#closeSettings").onclick=closeModal;
    $("#saveSettings").onclick=()=>{const selected=voiceSel.value;localStorage.setItem(SETTINGS_KEY,JSON.stringify({voiceURI:selected,lang:$("#speechLang").value}));$("#languageSelect").value=$("#speechLang").value;closeModal();toast("Settings saved");};
  }
  function getSettings(){try{return JSON.parse(localStorage.getItem(SETTINGS_KEY)||"{}")}catch{return {}}}
  function populateVoices(select,chosen){if(!("speechSynthesis" in window))return;const voices=speechSynthesis.getVoices();state.voices=voices;select.innerHTML='<option value="">System default</option>'+voices.map(v=>`<option value="${escapeHtml(v.voiceURI)}">${escapeHtml(v.name)} (${escapeHtml(v.lang)})</option>`).join("");select.value=chosen;}
  if("speechSynthesis" in window){speechSynthesis.onvoiceschanged=()=>{const s=getSettings();const sel=$("#voiceSelect");if(sel)populateVoices(sel,s.voiceURI||"");};}
  $("#settingsOpen").onclick=$("#topSettings").onclick=settings;
  $("#aboutOpen").onclick=()=>{openModal(`<h2>About Optivox.ai</h2><p><b>Created by Chirag Parashar</b></p><p class="muted">Founder: Chirag Parashar</p><p class="muted" style="line-height:1.7">Optivox.ai is a secure AI chat workspace with streaming responses, Markdown, browser voice features and image previews. The server keeps the Groq API key private and proxies chat requests.</p><div class="modal-actions"><button class="btn primary" id="closeAbout">Close</button></div>`);$("#closeAbout").onclick=closeModal;};
  function newChat(){const chat={id:uid(),title:"New chat",messages:[],updatedAt:Date.now()};state.chats.unshift(chat);state.activeId=chat.id;saveChats();renderAll();$("#prompt").focus();}
  function selectChat(id){state.activeId=id;renderAll();}
  function deleteChat(id){const i=state.chats.findIndex(c=>c.id===id);if(i<0)return;state.chats.splice(i,1);if(state.activeId===id)state.activeId=state.chats[0]?.id||null;saveChats();renderAll();}
  function renderHistory(){const host=$("#historyList");host.innerHTML="";state.chats.sort((a,b)=>b.updatedAt-a.updatedAt).forEach(c=>{const row=document.createElement("div");row.className="history-item"+(c.id===state.activeId?" active":"");const title=document.createElement("span");title.textContent=c.title||"New chat";title.onclick=()=>selectChat(c.id);const del=document.createElement("button");del.className="delete";del.textContent="×";del.title="Delete chat";del.onclick=e=>{e.stopPropagation();if(confirm("Delete this conversation?"))deleteChat(c.id);};row.append(title,del);host.append(row);});}
  function renderMarkdown(text){const raw=window.marked?marked.parse(text,{breaks:true,gfm:true}):escapeHtml(text).replace(/\n/g,"<br>");return window.DOMPurify?DOMPurify.sanitize(raw):raw;}
  function renderMessages(){const host=$("#messages"),chat=currentChat();host.innerHTML="";$("#welcome").classList.toggle("hidden",!!(chat&&chat.messages.length));if(!chat)return;
    chat.messages.forEach((m,index)=>{const wrap=document.createElement("article");wrap.className="message "+m.role;
      if(m.role==="assistant"){const avatar=document.createElement("div");avatar.className="avatar";avatar.textContent="✳";wrap.append(avatar);}
      const body=document.createElement("div");body.className="message-body";
      if(m.role==="assistant"){body.innerHTML=renderMarkdown(m.content||"");body.querySelectorAll("pre code").forEach(block=>{if(window.hljs)hljs.highlightElement(block);const copy=document.createElement("button");copy.className="code-copy";copy.textContent="Copy";copy.onclick=async()=>{try{await navigator.clipboard.writeText(block.textContent);copy.textContent="Copied";setTimeout(()=>copy.textContent="Copy",1200)}catch{toast("Clipboard access unavailable")}};block.parentElement.append(copy);});}
      else {body.textContent=m.content||"";if(m.imageName){const note=document.createElement("div");note.className="attachment-preview";note.textContent="▧ Image attached: "+m.imageName+" (preview only; not sent to the text model)";body.append(note);}}
      wrap.append(body);
      if(m.role==="assistant"){const actions=document.createElement("div");actions.className="message-actions";const speak=document.createElement("button");speak.textContent="🔊 Read aloud";speak.onclick=()=>speakText(m.content);const copy=document.createElement("button");copy.textContent="Copy";copy.onclick=async()=>{try{await navigator.clipboard.writeText(m.content);toast("Copied")}catch{toast("Clipboard unavailable")}};actions.append(speak,copy);body.append(actions);}
      host.append(wrap);
    });
    requestAnimationFrame(()=>window.scrollTo({top:document.body.scrollHeight,behavior:"smooth"}));
  }
  function renderAll(){renderHistory();renderMessages();}
  $("#newChat").onclick=newChat;
  $("#toggleSidebar").onclick=()=>{if(innerWidth<=760)document.body.classList.toggle("mobile-open");else document.body.classList.toggle("sidebar-collapsed");};
  document.addEventListener("click",e=>{if(document.body.classList.contains("mobile-open")&&!e.target.closest(".sidebar")&&!e.target.closest("#toggleSidebar"))document.body.classList.remove("mobile-open");});
  document.querySelectorAll("[data-prompt]").forEach(b=>b.onclick=()=>{$("#prompt").value=b.dataset.prompt;sendMessage();});
  $("#prompt").addEventListener("input",e=>{e.target.style.height="auto";e.target.style.height=Math.min(e.target.scrollHeight,180)+"px";});
  $("#prompt").addEventListener("keydown",e=>{if(e.key==="Enter"&&!e.shiftKey){e.preventDefault();sendMessage();}});
  $("#attachBtn").onclick=()=>$("#imageInput").click();
  $("#imageInput").onchange=e=>{const file=e.target.files?.[0];if(!file)return;if(!file.type.startsWith("image/")){toast("Please select an image file.");return;}if(file.size>10*1024*1024){toast("Image must be smaller than 10 MB.");e.target.value="";return;}const reader=new FileReader();reader.onload=()=>{state.attachment={name:file.name,data:reader.result};const bar=$("#attachmentBar");bar.classList.remove("hidden");bar.innerHTML="";const img=document.createElement("img");img.src=reader.result;const label=document.createElement("span");label.textContent=file.name+" · preview only";const remove=document.createElement("button");remove.textContent="Remove";remove.onclick=clearAttachment;bar.append(img,label,remove);toast("Image ready. This server is configured for text-only chat; the image will not be sent to the model.");};reader.readAsDataURL(file);};
  function clearAttachment(){state.attachment=null;$("#attachmentBar").classList.add("hidden");$("#attachmentBar").innerHTML="";$("#imageInput").value="";}
  function addMessage(role,content,extra={}){const chat=currentChat()||createChat();chat.messages.push({role,content,...extra});chat.updatedAt=Date.now();if(chat.title==="New chat"&&role==="user"){chat.title=content.slice(0,42)+(content.length>42?"…":"");}saveChats();renderAll();return chat.messages[chat.messages.length-1];}
  function createChat(){const c={id:uid(),title:"New chat",messages:[],updatedAt:Date.now()};state.chats.unshift(c);state.activeId=c.id;return c;}
  function setGenerating(value){state.generating=value;$("#sendBtn").disabled=value;$("#stopBtn").classList.toggle("hidden",!value);$("#sendBtn").classList.toggle("hidden",value);}
  async function sendMessage(){if(state.generating)return;const input=$("#prompt"),text=input.value.trim();if(!text&&!state.attachment)return;const imageName=state.attachment?.name||null;
    if(state.attachment&&!text){toast("Please add a text question. Image preview is available, but the current backend model is text-only.");return;}
    if(!currentChat())createChat();addMessage("user",text,{imageName});clearAttachment();input.value="";input.style.height="auto";
    const chat=currentChat();const payload=chat.messages.filter(m=>m.role==="user"||m.role==="assistant").map(m=>({role:m.role,content:m.content}));
    const assistant=addMessage("assistant","");let output="";
    state.controller=new AbortController();setGenerating(true);
    try{
      const response=await fetch("/api/chat",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({messages:payload}),signal:state.controller.signal});
      if(!response.ok){let data={};try{data=await response.json()}catch{}throw new Error(data.error||`Request failed (${response.status})`);}
      if(!response.body)throw new Error("Streaming is not supported by this browser.");
      const reader=response.body.getReader(),decoder=new TextDecoder();let buffer="";
      while(true){const {done,value}=await reader.read();if(done)break;buffer+=decoder.decode(value,{stream:true});const chunks=buffer.split("\n\n");buffer=chunks.pop()||"";for(const chunk of chunks){for(const line of chunk.split("\n")){if(!line.startsWith("data:"))continue;const raw=line.slice(5).trim();if(raw==="[DONE]")continue;let event;try{event=JSON.parse(raw)}catch{continue;}if(event.error)throw new Error(event.error.message||"The AI stream returned an error.");const token=event.choices?.[0]?.delta?.content;if(typeof token==="string"&&token){output+=token;assistant.content=output;renderMessages();}}}}
      if(!output.trim())throw new Error("The model returned an empty response. Please try again.");
    }catch(err){if(err.name==="AbortError"){assistant.content=output?output+"\n\n*Generation stopped.*":"*Generation stopped.*";}else{assistant.content=output?output+"\n\n**Connection issue:** "+err.message:"I couldn't complete that request: "+err.message;}}
    finally{state.controller=null;setGenerating(false);saveChats();renderAll();}
  }
  $("#sendBtn").onclick=sendMessage;
  $("#stopBtn").onclick=()=>{if(state.controller)state.controller.abort();};
  function startMic(){const Recognition=window.SpeechRecognition||window.webkitSpeechRecognition;if(!Recognition){toast("Speech recognition is not supported in this browser. Try Chrome or Edge.");return;}if(state.recognition){state.recognition.stop();return;}const r=new Recognition();state.recognition=r;r.lang=$("#languageSelect").value;r.interimResults=true;r.continuous=false;r.onresult=e=>{let transcript="";for(let i=e.resultIndex;i<e.results.length;i++)transcript+=e.results[i][0].transcript;$("#prompt").value=transcript;$("#prompt").dispatchEvent(new Event("input"));};r.onerror=e=>toast("Microphone: "+e.error);r.onend=()=>{state.recognition=null;$("#micBtn").classList.remove("active");};r.start();$("#micBtn").classList.add("active");}
  $("#micBtn").onclick=startMic;
  $("#languageSelect").onchange=()=>{const s=getSettings();s.lang=$("#languageSelect").value;localStorage.setItem(SETTINGS_KEY,JSON.stringify(s));};
  function speakText(text){if(!("speechSynthesis" in window)){toast("Text-to-speech is not supported.");return;}if(speechSynthesis.speaking){speechSynthesis.cancel();return;}const utterance=new SpeechSynthesisUtterance(text);const s=getSettings();const voice=state.voices.find(v=>v.voiceURI===s.voiceURI);if(voice)utterance.voice=voice;utterance.lang=s.lang||"en-US";utterance.rate=1;speechSynthesis.speak(utterance);}
  const settings=getSettings();$("#languageSelect").value=settings.lang||"en-US";
  if(!state.activeId&&state.chats.length)state.activeId=state.chats[0].id;
  renderAll();
  fetch("/api/health").then(r=>r.json()).then(data=>{$("#modelPill").textContent=data.configured?`Groq · ${data.model}`:"Server setup needed";if(!data.configured)toast("The site owner needs to configure GROQ_API_KEY on the server.");}).catch(()=>{$("#modelPill").textContent="Server offline";});
})();
</script>
</body>
</html>
'''

files["README.md"] = r'''# Optivox.ai

A dark, responsive AI chat app with server-side Groq credentials, streaming responses, local chat history, Markdown/code rendering, browser speech input/output, and image previews.

**Created by Chirag Parashar**  
**Founder: Chirag Parashar**

## Folder structure

```text
optivox-ai/
├── public/
│   └── index.html
├── .env.example
├── .gitignore
├── package.json
├── server.js
└── README.md
```

## Requirements

- Node.js 20 or newer
- A Groq API key from https://console.groq.com/keys
- A modern browser (Chrome or Edge recommended for speech recognition)

## Run locally

1. Extract the project and open a terminal in the `optivox-ai` folder.
2. Install packages:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env`.
4. Put your private key in `.env`:

   ```env
   GROQ_API_KEY=gsk_your_real_key_here
   GROQ_MODEL=openai/gpt-oss-20b
   PORT=3000
   NODE_ENV=development
   ```

5. Start the app:

   ```bash
   npm start
   ```

6. Open http://localhost:3000

The browser never receives the API key. The frontend calls your own `/api/chat` endpoint, and `server.js` adds the key server-side.

## Model configuration

Set `GROQ_MODEL` in the server environment. The starter default is `openai/gpt-oss-20b`. Confirm currently available model IDs in the Groq Console / model documentation before deployment. No model ID is guaranteed to remain available forever.

## Deploy on Render (free tier availability may change)

1. Push this folder to a GitHub repository.
2. In Render, create a **Web Service** and connect the repository.
3. Set:
   - Build Command: `npm install`
   - Start Command: `npm start`
4. Add environment variables in Render:
   - `GROQ_API_KEY` = your private Groq key
   - `GROQ_MODEL` = `openai/gpt-oss-20b`
   - `NODE_ENV` = `production`
5. Deploy. Open the Render URL.

Do not add the real key to GitHub, `index.html`, or any client-side environment variable. Render's free service policies, sleep behavior and availability can change.

## Deploy on Railway

1. Create a Railway project from the GitHub repository.
2. Add `GROQ_API_KEY`, `GROQ_MODEL`, and `NODE_ENV=production` in the service Variables panel.
3. Railway detects the Node app from `package.json`; set the start command to `npm start` if needed.
4. Generate a public domain and open it.

Railway pricing/free credits can change; check its current plan before deploying.

## Deploy on Vercel

This project is an Express server, not a static GitHub Pages site. For Vercel, either deploy it as a Node server using a supported Express deployment configuration, or convert `server.js` to a Vercel function. Add `GROQ_API_KEY` and `GROQ_MODEL` under Project Settings → Environment Variables, then redeploy. Do not deploy only the `public` directory, because that would remove the secure backend.

## Image attachment behavior

Image files are previewed in the browser and their filenames are retained in local chat history. This starter deliberately does **not** send image bytes to Groq. The server whitelists only `{ role, content }` for each message, so it cannot accidentally forward an `images` property. The UI tells users that the current configured model/backend is text-only.

To add actual vision later, implement a separate, explicit image-capable model path on the server and validate image size/type there. Do not simply pass arbitrary browser `images` properties through.

## Production notes

- Use HTTPS in production.
- Add authentication and per-user quotas before opening a public service to the internet.
- Rate limiting here is IP-based and in-memory; use a shared store for multi-instance production.
- Chat history is stored in browser `localStorage`, not a database.
- Speech recognition and speech synthesis are browser/OS capabilities and vary by platform.
- Groq free-tier quotas and model availability can change.
- Keep `.env` private. If a key is accidentally committed, revoke/rotate it immediately.
'''

for name, content in files.items():
    p = root / name
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content, encoding="utf-8")

zip_path = Path("/mnt/data/optivox-ai-fullstack.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root.parent))

print("Created project files:")
for p in sorted(root.rglob("*")):
    if p.is_file():
        print(f"- {p.relative_to(root)} ({p.stat().st_size:,} bytes)")
print(f"\nZIP: {zip_path} ({zip_path.stat().st_size:,} bytes)")
