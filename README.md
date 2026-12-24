# DX-Starg
Новый конфедицальный месенджер. С шифрованием чатов. Изменения профиля и много другое. 
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Dxstarg</title>
<style>
:root{--bg:#120a24;--bg2:#1a1030;--card:#241742;--card2:#2e1d52;--acc:#8b5cf6;--acc2:#a78bfa;--txt:#f3eefc;--mut:#a99cc7;--red:#f87171}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--bg);color:var(--txt);font-family:system-ui,'Segoe UI',Roboto,sans-serif;height:100vh;overflow:hidden}
button{font:inherit;cursor:pointer;border:none;background:none;color:inherit}
input,textarea{font:inherit;background:var(--bg2);border:1px solid #3d2a66;border-radius:12px;color:var(--txt);padding:12px 14px;width:100%;outline:none}
input:focus,textarea:focus{border-color:var(--acc)}
.hidden{display:none!important}
.screen{position:fixed;inset:0;display:flex;flex-direction:column}
#auth{align-items:center;justify-content:center;padding:20px;background:radial-gradient(900px 500px at 50% -10%,#3b1f6e,transparent),var(--bg)}
.auth-box{width:100%;max-width:380px;background:var(--card);border-radius:24px;padding:28px;text-align:center}
.logo{font-size:34px;font-weight:800;letter-spacing:1px;background:linear-gradient(90deg,#a78bfa,#e879f9);-webkit-background-clip:text;background-clip:text;color:transparent}
.sub{color:var(--mut);font-size:14px;margin-bottom:20px}
.field{margin-bottom:12px;text-align:left}
.field label{display:block;font-size:12px;color:var(--mut);margin-bottom:5px}
.btn{width:100%;padding:13px;border-radius:14px;background:linear-gradient(90deg,#7c3aed,#a855f7);font-weight:600;font-size:15px;transition:.15s}
.btn:active{transform:scale(.97)}
.btn.ghost{background:var(--card2)}
.link{color:var(--acc2);font-size:14px;margin-top:14px;display:inline-block;cursor:pointer}
.avatar{border-radius:50%;object-fit:cover;background:linear-gradient(135deg,#7c3aed,#ec4899);display:flex;align-items:center;justify-content:center;font-weight:700;color:#fff;flex:none}
.topbar{padding:12px 16px;display:flex;align-items:center;gap:10px;border-bottom:1px solid #2a1b4d;background:var(--bg2)}
.content{flex:1;overflow-y:auto;padding:14px}
.tabs{display:flex;border-top:1px solid #2a1b4d;background:var(--bg2)}
.tab{flex:1;padding:10px 0;text-align:center;font-size:12px;color:var(--mut);display:flex;flex-direction:column;gap:3px;align-items:center;cursor:pointer}
.tab.active{color:var(--acc2)}
.tab .ic{font-size:20px}
.card{background:var(--card);border-radius:16px;padding:14px;margin-bottom:10px}
.row{display:flex;align-items:center;gap:12px}
.muted{color:var(--mut);font-size:13px}
.chat-item{padding:10px;border-radius:14px;display:flex;gap:12px;align-items:center;cursor:pointer}
.chat-item:active{background:var(--card2)}
.msgs{flex:1;overflow-y:auto;padding:14px;display:flex;flex-direction:column;gap:8px}
.msg{max-width:78%;padding:9px 12px;border-radius:16px;font-size:15px;word-break:break-word}
.msg.me{align-self:flex-end;background:linear-gradient(135deg,#7c3aed,#9333ea);border-bottom-right-radius:5px}
.msg.them{align-self:flex-start;background:var(--card2);border-bottom-left-radius:5px}
.msg img,.msg video{max-width:230px;border-radius:12px;display:block;max-height:320px}
.circle{width:160px;height:160px;border-radius:50%;object-fit:cover;border:2px solid var(--acc2)}
.file-chip{display:flex;align-items:center;gap:8px;background:rgba(0,0,0,.25);padding:8px 10px;border-radius:10px}
.file-chip a{color:var(--acc2)}
.gift-msg{text-align:center;min-width:120px}
.composer{display:flex;gap:8px;padding:10px;align-items:center;border-top:1px solid #2a1b4d;background:var(--bg2)}
.composer input{flex:1;padding:11px 14px;border-radius:22px}
.icon-btn{width:42px;height:42px;border-radius:50%;background:var(--card2);display:flex;align-items:center;justify-content:center;font-size:19px;flex:none}
.send-btn{background:linear-gradient(135deg,#7c3aed,#a855f7)}
#call-view{background:#0d0619}
.remote{width:100%;flex:1;object-fit:cover;display:flex;align-items:center;justify-content:center;background:#1a0f33;border-radius:0 0 30px 30px}
.local{position:fixed;right:14px;bottom:150px;width:110px;border-radius:16px;border:2px solid var(--acc)}
.call-btns{display:flex;gap:18px;justify-content:center;margin:24px 0 40px}
.modal{position:fixed;inset:0;background:rgba(10,5,20,.7);backdrop-filter:blur(4px);display:flex;align-items:flex-end;justify-content:center;z-index:50}
.sheet{background:var(--card);width:100%;max-width:480px;border-radius:22px 22px 0 0;padding:20px;max-height:82vh;overflow-y:auto;margin:0 auto}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.tile{background:var(--card2);border-radius:14px;padding:14px 6px;text-align:center;cursor:pointer;font-size:26px}
.tile div{font-size:13px;margin-top:4px}
.gift-tile{background:var(--card2);border-radius:14px;padding:14px 6px;text-align:center;cursor:pointer}
.gift-tile .em{font-size:30px}
.gift-tile .nm{font-size:13px;margin-top:4px}
.switch{width:46px;height:26px;border-radius:13px;background:#3d2a66;position:relative;transition:.2s;cursor:pointer;flex:none}
.switch.on{background:var(--acc)}
.switch::after{content:'';position:absolute;width:20px;height:20px;border-radius:50%;background:#fff;top:3px;left:3px;transition:.2s}
.switch.on::after{left:23px}
.toggle{display:flex;justify-content:space-between;align-items:center;padding:12px 0;border-bottom:1px solid #2f2049}
.story-ring{border:3px solid var(--acc)}
.story-img{width:64px;height:86px;border-radius:12px;object-fit:cover;display:block}
.toast{position:fixed;top:16px;left:50%;transform:translateX(-50%);background:var(--acc);padding:10px 18px;border-radius:12px;font-size:14px;z-index:99;animation:fade 2.6s forwards}
@keyframes fade{0%{opacity:0;transform:translate(-50%,-10px)}15%{opacity:1;transform:translate(-50%,0)}80%{opacity:1}100%{opacity:0}}
audio{width:100%;margin-top:6px}
h3{margin-bottom:12px}
</style>
</head>
<body>

<!-- ЭКРАН ВХОДА / РЕГИСТРАЦИИ -->
<div id="auth" class="screen">
  <div class="auth-box">
    <div class="logo">Dxstarg</div>
    <div class="sub">мессенджер нового поколения 💜</div>
    <form id="login-form" onsubmit="event.preventDefault();doLogin()">
      <div class="field"><label>Юзернейм</label><input id="l-username" placeholder="username" autocapitalize="off"></div>
      <div class="field"><label>Пароль</label><input id="l-pass" type="password"></div>
      <button class="btn" type="submit">Войти</button>
      <span class="link" onclick="switchAuth('reg')">Нет аккаунта? Зарегистрироваться</span>
    </form>
    <form id="reg-form" class="hidden" onsubmit="event.preventDefault();doRegister()">
      <div class="field"><label>Юзернейм (латиница, 3–20 символов)</label><input id="r-username" placeholder="username" autocapitalize="off"></div>
      <div class="field"><label>Ник (отображаемое имя)</label><input id="r-nick" placeholder="Мой ник"></div>
      <div class="field"><label>Пароль</label><input id="r-pass" type="password"></div>
      <div class="field"><label>Повторите пароль</label><input id="r-pass2" type="password"></div>
      <div class="field"><label>Аватар (необязательно)</label><input type="file" id="r-avatar" accept="image/*"></div>
      <button class="btn" type="submit">Создать аккаунт</button>
      <span class="link" onclick="switchAuth('login')">Уже есть аккаунт? Войти</span>
    </form>
  </div>
</div>

<!-- ГЛАВНОЕ ПРИЛОЖЕНИЕ -->
<div id="app" class="screen hidden">
  <div class="topbar"><span class="logo" style="font-size:22px">Dxstarg</span></div>
  <div class="content" id="tab-chats">
    <div class="row" style="justify-content:flex-end;margin-bottom:8px">
      <button class="icon-btn send-btn" onclick="newChatModal()">➕</button>
    </div>
    <div id="chat-list"></div>
  </div>
  <div class="content hidden" id="tab-calls"><div id="call-list"></div></div>
  <div class="content hidden" id="tab-settings"><div id="settings-box"></div></div>
  <div class="content hidden" id="tab-profile"><div id="profile-box"></div></div>
  <div class="tabs">
    <div class="tab active" data-t="chats" onclick="setTab('chats')"><span class="ic">💬</span><span>Чаты</span></div>
    <div class="tab" data-t="calls" onclick="setTab('calls')"><span class="ic">📞</span><span>Звонки</span></div>
    <div class="tab" data-t="profile" onclick="setTab('profile')"><span class="ic">👤</span><span>Профиль</span></div>
    <div class="tab" data-t="settings" onclick="setTab('settings')"><span class="ic">⚙️</span><span>Настройки</span></div>
  </div>
</div>

<!-- ОКНО ЧАТА -->
<div id="chat-view" class="screen hidden">
  <div class="topbar">
    <button class="icon-btn" onclick="backToChats()">←</button>
    <span id="chat-avatar" style="cursor:pointer" onclick="openUserProfile(curOther)"></span>
    <div id="chat-title" style="font-size:17px;flex:1;cursor:pointer" onclick="openUserProfile(curOther)"></div>
    <button class="icon-btn" id="chat-lock" title="Зашифровать чат" onclick="toggleEncrypt()">🔓</button>
  </div>
  <div class="msgs" id="msgs"></div>
  <div class="composer">
    <button class="icon-btn" onclick="attachMenu()">📎</button>
    <input id="msg-input" placeholder="Сообщение…" onkeydown="if(event.key==='Enter')sendText()">
    <button class="icon-btn" title="Видео-кружок" onclick="recordCircle()">⭕</button>
    <button class="icon-btn send-btn" onclick="sendText()">➤</button>
  </div>
</div>

<!-- ЭКРАН ЗВОНКА -->
<div id="call-view" class="screen hidden">
  <div class="remote"><div id="call-remote-av"></div></div>
  <video id="call-local" class="local" autoplay muted playsinline></video>
  <div style="text-align:center;margin-top:12px">
    <div id="call-name" style="font-size:20px;font-weight:700"></div>
    <div id="call-time" class="muted">00:00</div>
  </div>
  <div class="call-btns">
    <button class="icon-btn" id="mute-btn" onclick="toggleMute()">🎤</button>
    <button class="icon-btn" id="cam-btn" onclick="toggleCam()">📷</button>
    <button class="icon-btn" style="background:var(--red)" onclick="endCall()">📵</button>
  </div>
</div>

<!-- МОДАЛЬНОЕ ОКНО -->
<div id="modal" class="modal hidden" onclick="if(event.target===this)closeSheet()"><div class="sheet" id="sheet-body"></div></div>
<input type="file" id="file-input" class="hidden">

<script>
/* ================= Dxstarg — демо-мессенджер (один файл) =================
   Данные хранятся в localStorage браузера. Бот @dxbot всегда на связи,
   чтобы можно было сразу всё попробовать. */

const $ = s => document.querySelector(s);
const $$ = s => document.querySelectorAll(s);
const DB = {
  get(k, d){ try { const v = JSON.parse(localStorage.getItem(k)); return v == null ? d : v; } catch(e){ return d; } },
  set(k, v){ localStorage.setItem(k, JSON.stringify(v)); }
};
const esc = s => String(s).replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const fmtTime = ts => new Date(ts).toLocaleTimeString('ru-RU', {hour:'2-digit', minute:'2-digit'});
const today = () => new Date().toISOString().slice(0,10);
function hash(s){ let h = 5381; for (let i=0;i<s.length;i++) h = ((h<<5)+h+s.charCodeAt(i))>>>0; return 'h'+h; }
function toast(t){ const d=document.createElement('div'); d.className='toast'; d.textContent=t; document.body.appendChild(d); setTimeout(()=>d.remove(),2600); }

/* --- Шифрование (XOR-поток + base64). Ключ создаётся при включении шифрования чата --- */
function xorCrypt(str, key){ let out=''; for (let i=0;i<str.length;i++) out += String.fromCharCode(str.charCodeAt(i) ^ key.charCodeAt(i % key.length)); return out; }
function encStr(t, k){ return btoa(xorCrypt(unescape(encodeURIComponent(t)), k)); }
function decStr(b, k){ return decodeURIComponent(escape(xorCrypt(atob(b), k))); }

/* --- База --- */
let users = DB.get('dx_users', null);
if (!users){ users = {}; seedBot(); }
else if (!users['dxbot']) seedBot();
function seedBot(){
  users['dxbot'] = { username:'dxbot', nickname:'Dxstarg Bot', bio:'Официальный бот Dxstarg. Напишите мне что-нибудь ✨', avatar:'', pass:hash('bot'), stars:0, privacy:{online:false,lastSeen:false}, music:[], stories:[{ts:Date.now()-3600e3, media:'', isVideo:false, text:'Добро пожаловать в Dxstarg 💜'}], lastBonus:'' };
  DB.set('dx_users', users);
}
let me = null, curChat = null, curOther = null, activeTab = 'chats';
let chats = DB.get('dx_chats', {});
let callsLog = DB.get('dx_calls', {});
const chatId = (a,b) => [a,b].sort().join('|');
const myChats = () => Object.values(chats).filter(c => c.users.includes(me.username));
function saveAll(){ DB.set('dx_chats', chats); DB.set('dx_calls', callsLog); DB.set('dx_users', users); }
function saveUsers(){ DB.set('dx_users', users); }

/* --- Аватары --- */
function avatarHTML(u, size){
  const st = 'width:'+size+'px;height:'+size+'px;font-size:'+Math.round(size*0.42)+'px';
  if (u && u.avatar) return '<img class="avatar" style="'+st+'" src="'+u.avatar+'">';
  const L = (u && u.nickname ? u.nickname : '?')[0].toUpperCase();
  return '<div class="avatar" style="'+st+'">'+esc(L)+'</div>';
}
const getUser = n => users[n];

/* --- Вход и регистрация --- */
function switchAuth(m){ $('#reg-form').classList.toggle('hidden', m!=='reg'); $('#login-form').classList.toggle('hidden', m!=='login'); }
function doRegister(){
  const un = $('#r-username').value.trim().toLowerCase();
  const nk = $('#r-nick').value.trim();
  const p1 = $('#r-pass').value, p2 = $('#r-pass2').value;
  if (!/^[a-z0-9_]{3,20}$/.test(un)) return toast('Юзернейм: 3–20 символов, латиница, цифры и _');
  if (!nk) return toast('Введите ник');
  if (p1.length < 4) return toast('Пароль — минимум 4 символа');
  if (p1 !== p2) return toast('Пароли не совпадают');
  if (users[un]) return toast('Такой юзернейм уже занят');
  const finish = av => {
    users[un] = { username:un, nickname:nk, bio:'', avatar:av||'', pass:hash(p1), stars:0,
      privacy:{online:true, lastSeen:true}, music:[], stories:[], lastBonus:'' };
    saveUsers(); loginAs(un); toast('Аккаунт создан! Добро пожаловать 💜');
  };
  const f = $('#r-avatar').files[0];
  if (f){ const fr = new FileReader(); fr.onload = () => finish(fr.result); fr.readAsDataURL(f); } else finish('');
}
function doLogin(){
  const un = $('#l-username').value.trim().toLowerCase(), p = $('#l-pass').value;
  const u = users[un];
  if (!u || u.pass !== hash(p)) return toast('Неверный юзернейм или пароль');
  loginAs(un);
}
function loginAs(un){
  me = users[un];
  localStorage.setItem('dx_session', un);   /* автосохранение сессии: вход один раз */
  dailyBonus();
  $('#auth').classList.add('hidden'); $('#app').classList.remove('hidden');
  setTab('chats');
}
function dailyBonus(){
  if (me.lastBonus !== today()){ me.lastBonus = today(); me.stars = (me.stars||0) + 5; saveUsers(); toast('Ежедневный бонус: +5 ⭐'); }
}
function logout(){ localStorage.removeItem('dx_session'); location.reload(); }
window.onload = () => {
  const s = localStorage.getItem('dx_session');
  if (s && users[s]){ me = users[s]; $('#auth').classList.add('hidden'); $('#app').classList.remove('hidden'); dailyBonus(); setTab('chats'); }
};

/* --- Вкладки --- */
function setTab(t){
  activeTab = t;
  $$('.tab').forEach(e => e.classList.toggle('active', e.dataset.t === t));
  ['chats','calls','settings','profile'].forEach(x => $('#tab-'+x).classList.toggle('hidden', x !== t));
  if (t === 'chats') renderChats();
  if (t === 'calls') renderCalls();
  if (t === 'profile') renderProfile();
  if (t === 'settings') renderSettings();
}

/* --- Список чатов --- */
function prevText(m, ch){
  if (m.type === 'system') return m.data;
  const d = m.enc ? decStr(m.data, ch.key) : m.data;
  return {text:d, img:'🖼 Фото', video:'🎬 Видео', circle:'⭕ Кружок', file:'📎 Файл', gift:'🎁 Подарок'}[m.type] || '';
}
function renderChats(){
  const c = $('#chat-list');
  const list = myChats().sort((a,b) => (b.msgs[b.msgs.length-1]?.ts||0) - (a.msgs[a.msgs.length-1]?.ts||0));
  if (!list.length){ c.innerHTML = '<div class="card" style="text-align:center;color:var(--mut)">Чатов пока нет.<br>Нажмите ➕ и напишите боту <b>@dxbot</b></div>'; return; }
  c.innerHTML = list.map(ch => {
    const other = ch.users.find(u => u !== me.username);
    const u = getUser(other);
    const last = ch.msgs[ch.msgs.length-1];
    return '<div class="chat-item" onclick="openChat(\''+other+'\')">' + avatarHTML(u,48) +
      '<div style="flex:1;min-width:0"><div class="row" style="justify-content:space-between"><b>'+esc(u?u.nickname:other)+'</b>'+(ch.enc?'<span>🔐</span>':'')+'</div>'+
      '<div class="muted" style="white-space:nowrap;overflow:hidden;text-overflow:ellipsis">'+esc(last?prevText(last,ch):'Нет сообщений')+'</div></div></div>';
  }).join('');
}
function newChatModal(){
  openSheet('<h3>Новый чат</h3><div class="muted" style="margin-bottom:12px">Введите юзернейм собеседника:</div>'+
  '<input id="nc-user" placeholder="например, dxbot"><button class="btn" style="margin-top:14px" onclick="startChat()">Открыть чат</button>'+
  '<div class="muted" style="margin-top:10px">Подсказка: @dxbot — демо-бот Dxstarg, он всегда отвечает.</div>');
}
function startChat(){
  const un = $('#nc-user').value.trim().toLowerCase().replace('@','');
  if (!users[un]) return toast('Пользователь не найден');
  const id = chatId(me.username, un);
  if (!chats[id]) chats[id] = { users:[me.username,un], enc:false, key:'', msgs:[] };
  saveAll(); closeSheet(); openChat(un);
}

/* --- Окно чата --- */
function openChat(other){
  const id = chatId(me.username, other);
  if (!chats[id]) chats[id] = { users:[me.username,other], enc:false, key:'', msgs:[] };
  curChat = chats[id]; curOther = other;
  $('#app').classList.add('hidden'); $('#chat-view').classList.remove('hidden');
  $('#chat-title').textContent = getUser(other) ? getUser(other).nickname : other;
  $('#chat-lock').textContent = curChat.enc ? '🔒' : '🔓';
  $('#chat-avatar').innerHTML = avatarHTML(getUser(other), 36);
  renderMsgs();
}
function backToChats(){ curChat = null; curOther = null; $('#chat-view').classList.add('hidden'); $('#app').classList.remove('hidden'); setTab('chats'); saveAll(); }
function decOr(m){ return m.enc ? decStr(m.data, curChat.key) : m.data; }
function renderMsgs(){
  if (!curChat) return;
  const box = $('#msgs');
  box.innerHTML = curChat.msgs.map(m => {
    if (m.type === 'system') return '<div style="align-self:center;background:var(--card2);padding:5px 12px;border-radius:12px;font-size:12px;color:var(--mut)">'+esc(m.data)+'</div>';
    const mine = m.from === me.username;
    let body = '';
    if (m.type === 'text') body = esc(decOr(m));
    else if (m.type === 'img') body = '<img src="'+decOr(m)+'" onclick="viewMedia(this.src)">';
    else if (m.type === 'video') body = '<video src="'+decOr(m)+'" controls></video>';
    else if (m.type === 'circle') body = '<video class="circle" src="'+decOr(m)+'" autoplay loop muted playsinline></video>';
    else if (m.type === 'file'){ const f = JSON.parse(decOr(m)); body = '<div class="file-chip"><span>📎</span><div><div>'+esc(f.name)+'</div><a href="'+f.data+'" download="'+esc(f.name)+'">Скачать</a></div></div>'; }
    else if (m.type === 'gift'){ const g = JSON.parse(decOr(m)); body = '<div class="gift-msg"><div style="font-size:44px">'+g.emoji+'</div><b>Подарок: '+esc(g.name)+'</b><div class="muted">'+g.cost+' ⭐</div></div>'; }
    return '<div class="msg '+(mine?'me':'them')+'">'+body+'<div class="muted" style="font-size:11px;text-align:right;margin-top:2px">'+(m.enc?'🔐 ':'')+fmtTime(m.ts)+'</div></div>';
  }).join('');
  box.scrollTop = box.scrollHeight;
}
function addMsg(m){
  if (curChat.enc && m.type !== 'system'){ m.data = encStr(m.data, curChat.key); m.enc = true; }
  curChat.msgs.push(m); saveAll(); renderMsgs(); renderChats();
}
function sendText(){
  const t = $('#msg-input').value.trim();
  if (!t || !curChat) return;
  addMsg({ from:me.username, type:'text', data:t, ts:Date.now(), enc:curChat.enc });
  $('#msg-input').value = '';
  botReply();
}
function sendFile(kind){
  const inp = $('#file-input');
  inp.accept = kind === 'photo' ? 'image/*' : kind === 'video' ? 'video/*' : '*/*';
  inp.onchange = () => {
    const f = inp.files[0];
    if (!f) return;
    if (f.size > 6*1024*1024) return toast('В демо — файлы до 6 МБ');
    const fr = new FileReader();
    fr.onload = () => {
      const type = kind === 'photo' ? 'img' : kind;
      const data = kind === 'file' ? JSON.stringify({name:f.name, data:fr.result}) : fr.result;
      addMsg({ from:me.username, type, data, ts:Date.now(), enc:curChat.enc });
      botReply();
    };
    fr.readAsDataURL(f);
    inp.value = '';
  };
  inp.click();
}
function attachMenu(){
  openSheet('<h3>Что отправить?</h3><div class="grid">'+
    '<div class="tile" onclick="closeSheet();sendFile(\'photo\')">🖼<div>Фото</div></div>'+
    '<div class="tile" onclick="closeSheet();sendFile(\'video\')">🎬<div>Видео</div></div>'+
    '<div class="tile" onclick="closeSheet();sendFile(\'file\')">📎<div>Файл</div></div>'+
    '<div class="tile" onclick="closeSheet();recordCircle()">⭕<div>Кружок</div></div>'+
    '<div class="tile" onclick="closeSheet();attachGift()">🎁<div>Подарок</div></div>'+
    '<div class="tile" onclick="closeSheet();openUserProfile(curOther)">👤<div>Профиль</div></div></div>');
}
function attachGift(){ openGifts(curOther); }

/* --- Видео-кружки --- */
let circleStream = null, circleRec = null, recActive = false;
async function recordCircle(){
  if (!curChat) return;
  try { circleStream = await navigator.mediaDevices.getUserMedia({ video:{facingMode:'user'}, audio:true }); }
  catch(e){ return toast('Нет доступа к камере'); }
  openSheet('<h3>Видео-кружок</h3><video id="circ-prev" autoplay muted playsinline style="width:200px;height:200px;border-radius:50%;object-fit:cover;border:3px solid var(--acc);margin:0 auto;display:block"></video>'+
    '<div class="row" style="justify-content:center;margin-top:16px"><button class="icon-btn send-btn" id="circ-btn" onclick="toggleRec()">⏺</button></div>'+
    '<div class="muted" style="text-align:center;margin-top:10px">Нажмите ⏺, чтобы записать (до 60 сек)</div>');
  $('#circ-prev').srcObject = circleStream;
}
function toggleRec(){
  const btn = $('#circ-btn');
  if (!recActive){
    const chunks = [];
    const rec = new MediaRecorder(circleStream);
    rec.ondataavailable = e => chunks.push(e.data);
    rec.onstop = () => {
      const blob = new Blob(chunks, { type: rec.mimeType || 'video/webm' });
      const fr = new FileReader();
      fr.onload = () => {
        addMsg({ from:me.username, type:'circle', data:fr.result, ts:Date.now(), enc:curChat.enc });
        botReply();
        circleStream.getTracks().forEach(t => t.stop());
      };
      fr.readAsDataURL(blob);
    };
    rec.start(); circleRec = rec; recActive = true; btn.textContent = '⏹';
    setTimeout(() => { if (recActive) toggleRec(); }, 60000);
  } else {
    circleRec.stop(); recActive = false; closeSheet();
  }
}

/* --- Шифрование чата --- */
function toggleEncrypt(){
  if (!curChat) return;
  if (curChat.enc) return toast('Чат уже зашифрован 🔐');
  openSheet('<h3>🔐 Зашифровать чат</h3><p style="color:var(--mut);margin-bottom:16px">После включения все сообщения в этом чате будут шифроваться. Отключить шифрование в этой версии нельзя.</p><button class="btn" onclick="doEncrypt()">Зашифровать</button>');
}
function doEncrypt(){
  curChat.enc = true;
  curChat.key = Array.from(crypto.getRandomValues(new Uint8Array(16))).map(b => b.toString(16).padStart(2,'0')).join('');
  curChat.msgs.push({ from:'system', type:'system', data:'🔐 Чат зашифрован. Новые сообщения защищены шифрованием.', ts:Date.now() });
  saveAll(); closeSheet();
  $('#chat-lock').textContent = '🔒';
  renderMsgs(); renderChats();
  toast('Чат зашифрован 🔐');
}

/* --- Бот --- */
const REPLIES = ['Привет! 👋 Я бот Dxstarg.','Как дела?','Попробуй отправить мне кружок ⭕','Нажми 🔓 сверху, чтобы зашифровать этот чат','Подарки со звёздами — в меню 📎 → Подарок 🎁','Загляни в Профиль: там музыка и истории ✨','Dxstarg — лучший мессенджер 💜'];
function botReply(){
  if (!curChat || !curChat.users.includes('dxbot')) return;
  const ch = chats[chatId(me.username, 'dxbot')];
  setTimeout(() => {
    const t = REPLIES[Math.floor(Math.random()*REPLIES.length)];
    ch.msgs.push({ from:'dxbot', type:'text', data: ch.enc ? encStr(t, ch.key) : t, ts:Date.now(), enc:ch.enc });
    saveAll();
    if (curChat === ch && !$('#chat-view').classList.contains('hidden')) renderMsgs();
  }, 900 + Math.random()*900);
}

/* --- Звонки --- */
let callState = null;
async function startCall(other, video){
  const u = getUser(other);
  if (!u) return toast('Пользователь не найден');
  try { const s = await navigator.mediaDevices.getUserMedia({ video, audio:true }); initCall(other, video, s); }
  catch(e){
    if (video) return toast('Нет доступа к камере');
    try { initCall(other, video, await navigator.mediaDevices.getUserMedia({ audio:true })); }
    catch(e2){ toast('Нет доступа к микрофону'); }
  }
}
function initCall(other, video, stream){
  callState = { other, video, start:Date.now(), stream };
  $('#call-view').classList.remove('hidden');
  $('#call-local').style.display = video ? 'block' : 'none';
  $('#call-local').srcObject = stream;
  $('#call-name').textContent = getUser(other).nickname;
  $('#call-remote-av').innerHTML = avatarHTML(getUser(other), 120);
  $('#mute-btn').textContent = '🎤'; $('#cam-btn').textContent = '📷';
  callState.timer = setInterval(() => {
    const d = Math.floor((Date.now()-callState.start)/1000);
    $('#call-time').textContent = String(Math.floor(d/60)).padStart(2,'0')+':'+String(d%60).padStart(2,'0');
  }, 1000);
  setTimeout(() => toast('Демо-режим: звонок между устройствами требует сервера'), 700);
}
function endCall(){
  if (!callState) return;
  clearInterval(callState.timer);
  callState.stream.getTracks().forEach(t => t.stop());
  const dur = Math.max(1, Math.floor((Date.now()-callState.start)/1000));
  (callsLog[me.username] = callsLog[me.username] || []).unshift({ with:callState.other, video:callState.video, ts:Date.now(), dur });
  saveAll(); callState = null;
  $('#call-view').classList.add('hidden');
}
function toggleMute(){ if (!callState) return; const t = callState.stream.getAudioTracks()[0]; t.enabled = !t.enabled; $('#mute-btn').textContent = t.enabled ? '🎤' : '🔇'; }
function toggleCam(){ if (!callState || !callState.video) return; const t = callState.stream.getVideoTracks()[0]; if (t){ t.enabled = !t.enabled; $('#cam-btn').textContent = t.enabled ? '📷' : '🚫'; } }
function fmtDur(s){ return Math.floor(s/60) + ':' + String(s%60).padStart(2,'0'); }
function renderCalls(){
  const log = callsLog[me.username] || [];
  $('#call-list').innerHTML = log.length ? log.map(c =>
    '<div class="card row"><span style="font-size:22px">'+(c.video?'📹':'📞')+'</span>'+
    '<div style="flex:1"><b>'+esc(getUser(c.with)?getUser(c.with).nickname:c.with)+'</b>'+
    '<div class="muted">'+new Date(c.ts).toLocaleString('ru-RU')+' · '+fmtDur(c.dur)+'</div></div>'+
    '<button class="icon-btn" onclick="startCall(\''+c.with+'\','+c.video+')">📞</button></div>').join('')
    : '<div class="card" style="text-align:center;color:var(--mut)">История звонков пуста</div>';
}

/* --- Профиль --- */
function renderProfile(){
  $('#profile-box').innerHTML =
    '<div class="card" style="text-align:center">'+avatarHTML(me,96)+
    '<div style="font-size:20px;font-weight:700;margin-top:8px">'+esc(me.nickname)+'</div>'+
    '<div class="muted">@'+esc(me.username)+'</div>'+
    '<div style="margin-top:6px">'+esc(me.bio||'')+'</div>'+
    '<div class="row" style="justify-content:center;gap:16px;margin-top:12px"><div><b>'+(me.stars||0)+'</b><div class="muted">⭐ звёзд</div></div></div>'+
    '<div class="row" style="gap:8px;margin-top:14px"><button class="btn ghost" onclick="editProfile()">Редактировать</button></div></div>'+
    '<div class="card"><div class="row" style="justify-content:space-between"><b>🎵 Музыка</b><span class="link" onclick="addMusic()">Добавить</span></div><div id="music-list"></div></div>'+
    '<div class="card"><div class="row" style="justify-content:space-between"><b>📸 Истории</b><span class="link" onclick="addStory()">Добавить</span></div><div id="stories-row" class="row" style="gap:8px;flex-wrap:wrap"></div></div>';
  renderMusic(); renderStories();
}
function editProfile(){
  openSheet('<h3>Редактировать профиль</h3>'+
    '<div class="field"><label>Ник</label><input id="ep-nick" value="'+esc(me.nickname)+'"></div>'+
    '<div class="field"><label>Описание</label><textarea id="ep-bio" rows="3">'+esc(me.bio||'')+'</textarea></div>'+
    '<div class="field"><label>Аватар</label><input type="file" id="ep-av" accept="image/*"></div>'+
    '<button class="btn" onclick="saveProfile()">Сохранить</button>');
}
function saveProfile(){
  me.nickname = $('#ep-nick').value.trim() || me.nickname;
  me.bio = $('#ep-bio').value;
  const fin = () => { users[me.username] = me; saveUsers(); closeSheet(); renderProfile(); toast('Сохранено'); };
  const f = $('#ep-av').files[0];
  if (f){ const fr = new FileReader(); fr.onload = () => { me.avatar = fr.result; fin(); }; fr.readAsDataURL(f); } else fin();
}
let curAudio = null, curTrack = -1;
function renderMusic(){
  const l = $('#music-list');
  l.innerHTML = (me.music||[]).length ? me.music.map((m,i) =>
    '<div class="row" style="padding:8px 0;border-bottom:1px solid #2f2049"><span>🎵</span>'+
    '<div style="flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap">'+esc(m.name)+'</div>'+
    '<button class="icon-btn" style="width:36px;height:36px" onclick="playMusic('+i+')">'+(curTrack===i?'⏸':'▶')+'</button></div>').join('')
    : '<div class="muted">Пока пусто</div>';
}
function addMusic(){
  const inp = document.createElement('input');
  inp.type = 'file'; inp.accept = 'audio/*';
  inp.onchange = () => {
    const f = inp.files[0]; if (!f) return;
    if (f.size > 6*1024*1024) return toast('Трек слишком большой (до 6 МБ)');
    const fr = new FileReader();
    fr.onload = () => { (me.music = me.music||[]).push({ name:f.name, data:fr.result }); saveUsers(); renderMusic(); toast('Трек добавлен 🎵'); };
    fr.readAsDataURL(f);
  };
  inp.click();
}
function playMusic(i){
  if (curAudio){ curAudio.pause(); curAudio = null; if (curTrack === i){ curTrack = -1; renderMusic(); return; } }
  curTrack = i;
  curAudio = new Audio(me.music[i].data);
  curAudio.onended = () => { curTrack = -1; renderMusic(); };
  curAudio.play(); renderMusic();
}
function addStory(){
  const inp = document.createElement('input');
  inp.type = 'file'; inp.accept = 'image/*,video/*';
  inp.onchange = () => {
    const f = inp.files[0]; if (!f) return;
    if (f.size > 6*1024*1024) return toast('История слишком большая (до 6 МБ)');
    const fr = new FileReader();
    fr.onload = () => { (me.stories = me.stories||[]).unshift({ ts:Date.now(), media:fr.result, isVideo:f.type.startsWith('video'), text:'' }); saveUsers(); renderStories(); toast('История опубликована 📸'); };
    fr.readAsDataURL(f);
  };
  inp.click();
}
function renderStories(){
  const row = $('#stories-row');
  me.stories = (me.stories||[]).filter(s => Date.now() - s.ts < 86400e3);
  saveUsers();
  row.innerHTML = me.stories.length ? me.stories.map((s,i) =>
    '<div class="story-ring" style="border-radius:14px;overflow:hidden;cursor:pointer" onclick="viewStory('+i+')">'+
    (s.isVideo ? '<div class="story-img" style="display:flex;align-items:center;justify-content:center;background:var(--card2)">🎬</div>'
               : '<img class="story-img" src="'+s.media+'">') + '</div>').join('')
    : '<div class="muted">Нет активных историй (живут 24 часа)</div>';
}
function viewStory(i){
  const s = me.stories[i]; if (!s) return;
  openSheet((s.isVideo ? '<video src="'+s.media+'" controls style="width:100%;max-height:50vh;border-radius:14px;background:#000"></video>'
                       : '<img src="'+s.media+'" style="width:100%;max-height:50vh;border-radius:14px">') +
    (s.text ? '<p style="margin-top:10px;text-align:center">'+esc(s.text)+'</p>' : '') +
    '<button class="btn ghost" style="margin-top:14px" onclick="delStory('+i+')">Удалить историю</button>');
}
function delStory(i){ me.stories.splice(i,1); saveUsers(); closeSheet(); renderStories(); }

/* --- Профиль другого пользователя (со звонками) --- */
function openUserProfile(other){
  const u = getUser(other);
  if (!u) return toast('Пользователь не найден');
  const st = (u.stories||[]).filter(s => Date.now() - s.ts < 86400e3);
  openSheet('<div style="text-align:center">'+avatarHTML(u,84)+
    '<div style="font-size:19px;font-weight:700;margin-top:8px">'+esc(u.nickname)+'</div>'+
    '<div class="muted">@'+esc(other)+(u.privacy && u.privacy.online ? ' · в сети' : '')+'</div>'+
    '<div style="margin-top:6px">'+esc(u.bio||'')+'</div></div>'+
    '<div class="row" style="gap:8px;margin-top:16px"><button class="btn" onclick="closeSheet();startCall(\''+other+'\',true)">📹 Видеозвонок</button>'+
    '<button class="btn ghost" onclick="closeSheet();startCall(\''+other+'\',false)">📞 Звонок</button></div>'+
    (st.length ? '<div class="muted" style="margin-top:16px;margin-bottom:8px">📸 Истории ('+st.length+')</div><div class="row" style="gap:8px;flex-wrap:wrap">'+st.map((s,i) =>
      '<div class="story-ring" style="border-radius:14px;overflow:hidden;cursor:pointer" onclick="viewOtherStory(\''+other+'\','+i+')">'+
      (s.isVideo ? '<div class="story-img" style="display:flex;align-items:center;justify-content:center;background:var(--card2)">🎬</div>' : '<img class="story-img" src="'+s.media+'">')+'</div>').join('')+'</div>' : ''));
}
function viewOtherStory(owner, i){
  const s = (getUser(owner).stories||[]).filter(x => Date.now()-x.ts < 86400e3)[i];
  if (!s) return;
  openSheet(s.isVideo ? '<video src="'+s.media+'" controls style="width:100%;max-height:50vh;border-radius:14px;background:#000"></video>'
                      : '<img src="'+s.media+'" style="width:100%;max-height:50vh;border-radius:14px">');
}

/* --- Подарки и звёзды --- */
const GIFTS = [
  {e:'💀', n:'Череп', c:25}, {e:'💐', n:'Букет', c:50}, {e:'💎', n:'Алмаз', c:250},
  {e:'🧸', n:'Мишка', c:100}, {e:'🎂', n:'Торт', c:150}, {e:'👑', n:'Корона', c:1000},
  {e:'🚀', n:'Ракета', c:500}, {e:'🎆', n:'Фейерверк', c:300}, {e:'🏆', n:'Кубок', c:750}
];
function openGifts(to){
  openSheet('<h3>🎁 Отправить подарок</h3><div class="muted" style="margin-bottom:12px">Ваш баланс: '+(me.stars||0)+' ⭐</div>'+
    '<div class="grid">'+GIFTS.map((g,i) =>
      '<div class="gift-tile" onclick="sendGift('+i+',\''+to+'\')"><div class="em">'+g.e+'</div><div class="nm">'+g.n+'</div><div class="muted">'+g.c+' ⭐</div></div>').join('')+'</div>'+
    '<div class="muted" style="margin-top:12px">⭐ Звёзды: +5 каждый день при входе.</div>');
}
function sendGift(i, to){
  const g = GIFTS[i];
  if ((me.stars||0) < g.c) return toast('Не хватает звёзд ⭐ Заходите каждый день за бонусом!');
  me.stars -= g.c; saveUsers();
  const wasCur = curChat && curChat.users.includes(to);
  const payload = { from:me.username, type:'gift', data:JSON.stringify({emoji:g.e, name:g.name, cost:g.c}), ts:Date.now() };
  if (wasCur){ addMsg(payload); }
  else {
    const id = chatId(me.username, to);
    const ch = chats[id] || (chats[id] = { users:[me.username,to], enc:false, key:'', msgs:[] });
    const bak = curChat; curChat = ch; addMsg(payload); curChat = bak;
  }
  closeSheet(); renderChats();
  toast('Подарок отправлен 🎁');
}

/* --- Настройки --- */
function renderSettings(){
  $('#settings-box').innerHTML =
    '<div class="card row">'+avatarHTML(me,52)+'<div><b>'+esc(me.nickname)+'</b><div class="muted">@'+esc(me.username)+' · '+(me.stars||0)+' ⭐</div></div></div>'+
    '<div class="card"><b style="display:block;margin-bottom:6px">Конфиденциальность</b>'+
    '<div class="toggle"><div>Показывать статус «в сети»</div><div class="switch'+(me.privacy.online?' on':'')+'" onclick="togglePriv(\'online\')"></div></div>'+
    '<div class="toggle"><div>Показывать время визита</div><div class="switch'+(me.privacy.lastSeen?' on':'')+'" onclick="togglePriv(\'lastSeen\')"></div></div>'+
    '<div class="muted" style="margin-top:10px">🔐 В любом чате включите шифрование кнопкой 🔓 вверху — сообщения в нём будут зашифрованы.</div></div>'+
    '<div class="card"><b>⭐ Звёзды</b><div class="muted">Баланс: '+(me.stars||0)+' · ежедневный вход даёт +5 ⭐</div></div>'+
    '<div class="card"><button class="btn ghost" style="margin-bottom:8px" onclick="logout()">Выйти из аккаунта</button>'+
    '<button class="btn ghost" style="color:var(--red)" onclick="wipeAll()">Удалить все данные</button></div>'+
    '<div class="muted" style="text-align:center;font-size:12px">Dxstarg v1.0 · демо-версия · данные хранятся локально</div>';
}
function togglePriv(k){ me.privacy[k] = !me.privacy[k]; saveUsers(); renderSettings(); }
function wipeAll(){ if (confirm('Удалить все данные Dxstarg (аккаунты, чаты, настройки)?')){ localStorage.clear(); location.reload(); } }

/* --- Прочее --- */
function viewMedia(src){ openSheet('<img src="'+src+'" style="width:100%;border-radius:14px">'); }
function openSheet(html){ $('#sheet-body').innerHTML = html; $('#modal').classList.remove('hidden'); }
function closeSheet(){ $('#modal').classList.add('hidden'); }
</script>
</body>
</html>
