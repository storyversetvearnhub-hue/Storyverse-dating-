<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#e83e70">
<title>StoryVerse Love | Meet • Connect • Chat</title>
<style>
:root{--pink:#e83e70;--deep:#a91e50;--ink:#252334;--muted:#777487;--bg:#fff7fa;--card:#fff;--line:#f1dce5;--green:#159b70}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Arial,Helvetica,sans-serif}
header{background:linear-gradient(120deg,#e83e70,#9e2465);color:#fff;padding:18px 5%;display:flex;align-items:center;justify-content:space-between;gap:14px;position:sticky;top:0;z-index:5;box-shadow:0 4px 18px #7b174422}
.logo{font-size:22px;font-weight:800;letter-spacing:.2px}.logo span{color:#ffe2ec}.tag{font-size:12px;opacity:.9;margin-top:3px}
.header-right{display:flex;align-items:center;gap:10px}.coin-pill{background:#ffffff22;border:1px solid #ffffff55;padding:9px 13px;border-radius:30px;font-weight:bold}
button{border:0;cursor:pointer;font-weight:700;font-size:14px;border-radius:12px;padding:11px 15px;transition:.2s}button:hover{transform:translateY(-1px);filter:brightness(.97)}
.primary{background:var(--pink);color:#fff}.light{background:#fff;color:var(--deep)}.outline{background:#fff;border:1px solid var(--line);color:var(--deep)}.small{padding:8px 11px;font-size:12px}
.layout{max-width:1180px;margin:25px auto;padding:0 18px;display:grid;grid-template-columns:220px minmax(0,1fr);gap:22px}
.sidebar,.panel,.profile,.hero{background:var(--card);border:1px solid var(--line);border-radius:18px;box-shadow:0 7px 25px #9c31500b}
.sidebar{padding:14px;height:max-content;position:sticky;top:94px}.navbtn{display:flex;gap:12px;align-items:center;width:100%;background:transparent;color:#5d5869;text-align:left;padding:13px;margin:3px 0}.navbtn.active,.navbtn:hover{background:#fff0f5;color:var(--deep)}.navicon{width:22px;text-align:center;font-size:18px}
main{min-width:0}.hero{padding:25px;background:linear-gradient(115deg,#fff,#ffeaf1);margin-bottom:20px;display:flex;justify-content:space-between;align-items:center;gap:15px}.hero h1{font-size:27px;margin:0 0 8px}.hero p{color:var(--muted);margin:0;line-height:1.5}.hero-badge{font-size:45px}
.section-head{display:flex;align-items:center;justify-content:space-between;margin:20px 2px 13px;gap:10px}.section-head h2{font-size:19px;margin:0}.muted{color:var(--muted);font-size:13px}
.grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:15px}.profile{overflow:hidden}.avatar{height:175px;display:flex;align-items:center;justify-content:center;font-size:65px;background:linear-gradient(135deg,#ffe0eb,#f7c4d8)}.profile:nth-child(2) .avatar{background:linear-gradient(135deg,#d9f0e9,#a8d9c9)}.profile:nth-child(3) .avatar{background:linear-gradient(135deg,#e5e2ff,#c8c2f1)}.profile-body{padding:13px}.profile h3{font-size:16px;margin:0 0 5px}.profile p{font-size:12px;color:var(--muted);margin:0 0 12px}.actions{display:flex;gap:7px}.actions button{flex:1;padding:9px 5px;font-size:12px}
.panel{padding:20px;margin-bottom:18px}.hidden{display:none!important}.panel h2{margin:0 0 8px}.field{width:100%;padding:12px;border:1px solid var(--line);border-radius:10px;margin:7px 0 12px;font-size:14px;background:#fff}.chatbox{height:280px;overflow:auto;background:#fff8fb;border:1px solid var(--line);border-radius:13px;padding:13px;margin:14px 0}.bubble{max-width:78%;padding:10px 12px;border-radius:14px;margin:8px 0;font-size:13px;line-height:1.4;background:#f4e9ee}.bubble.me{margin-left:auto;background:#fbd6e3}.chat-send{display:flex;gap:8px}.chat-send input{flex:1;min-width:0}.statgrid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:15px 0}.stat{padding:15px;border-radius:13px;background:#fff4f7;border:1px solid var(--line)}.stat strong{display:block;font-size:22px;color:var(--deep);margin-bottom:5px}.stat span{font-size:12px;color:var(--muted)}
.stream-card{padding:18px;border-radius:15px;background:#292333;color:white;margin-top:12px}.live-dot{display:inline-block;width:8px;height:8px;background:#ff4e69;border-radius:50%;margin-right:6px}.notice{padding:12px;border-radius:12px;background:#fff6df;color:#76531a;font-size:13px;line-height:1.5;margin:13px 0}
footer{text-align:center;color:var(--muted);font-size:12px;padding:25px 15px 35px}.modal{position:fixed;inset:0;background:#21101dbb;display:flex;align-items:center;justify-content:center;padding:18px;z-index:10}.modal-box{background:#fff;border-radius:18px;padding:23px;max-width:420px;width:100%}.modal-box h2{margin-top:0}.modal-actions{display:flex;gap:8px;justify-content:flex-end;margin-top:15px}
@media(max-width:800px){.layout{grid-template-columns:1fr;margin:15px auto}.sidebar{position:static;display:flex;overflow:auto;padding:7px;gap:3px}.navbtn{width:auto;white-space:nowrap;margin:0;padding:10px}.navicon{display:none}.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.hero h1{font-size:22px}}
@media(max-width:480px){header{padding:14px}.logo{font-size:18px}.coin-pill{font-size:12px;padding:8px}.grid{grid-template-columns:1fr 1fr;gap:10px}.avatar{height:135px}.profile-body{padding:10px}.hero{padding:18px}.hero-badge{font-size:34px}.statgrid{grid-template-columns:1fr 1fr}}
</style>
</head>
<body>

<div id="registrationGate" style="position:fixed;inset:0;z-index:20;background:linear-gradient(135deg,#fff2f7,#fbe0ea);display:flex;align-items:center;justify-content:center;padding:18px;overflow:auto">
 <div style="background:#fff;max-width:470px;width:100%;padding:25px;border-radius:20px;box-shadow:0 12px 40px #8e244322">
  <div style="font-size:30px;text-align:center">❤️</div>
  <h1 style="text-align:center;margin:8px 0;color:#a91e50">Join StoryVerse Love</h1>
  <p style="text-align:center;color:#777487;font-size:14px;line-height:1.5">Register with your real mobile number. We will send a one-time SMS code to verify that you can receive messages on that number.</p>
  <label for="regName" style="font-size:13px;font-weight:bold">Your display name</label>
  <input id="regName" class="field" placeholder="Enter your name">
  <label for="regAge" style="font-size:13px;font-weight:bold">Your age (18+ only)</label>
  <input id="regAge" class="field" type="number" min="18" placeholder="Enter your age">
  <label for="phone" style="font-size:13px;font-weight:bold">Mobile phone number</label>
  <input id="phone" class="field" type="tel" autocomplete="tel" placeholder="Choose country and enter number">
  <div id="phoneHelp" style="font-size:12px;color:#777487;margin:-5px 0 12px">Select your country code. Include a number that can receive SMS.</div>
  <button id="sendOtpBtn" class="primary" style="width:100%" onclick="sendPhoneCode()">Send verification code</button>
  <div id="otpArea" class="hidden" style="margin-top:15px">
   <label for="otpCode" style="font-size:13px;font-weight:bold">SMS verification code</label>
   <input id="otpCode" class="field" inputmode="numeric" autocomplete="one-time-code" maxlength="6" placeholder="Enter the 6-digit code">
   <button class="primary" style="width:100%" onclick="verifyPhoneCode()">Verify number & continue</button>
  </div>
  <div id="recaptcha-container" style="margin-top:12px;display:flex;justify-content:center"></div>
  <div id="regStatus" role="status" style="font-size:13px;line-height:1.5;margin-top:12px;color:#a91e50"></div>
  <p style="font-size:11px;color:#888;text-align:center;line-height:1.5;margin:15px 0 0">18+ only. Your number is used for account verification and should not be displayed publicly. By continuing, you agree to follow our safety and privacy rules.</p>
 </div>
</div>

<header>
  <div><div class="logo">❤️ StoryVerse <span>Love</span></div><div class="tag">Meet • Connect • Chat • Grow Together</div></div>
  <div class="header-right"><div class="coin-pill">🪙 <span id="coinCount">100</span> coins</div><button class="light small" onclick="showPage('account')">My Account</button></div>
</header>
<div class="layout">
<aside class="sidebar">
  <button class="navbtn active" data-page="home" onclick="showPage('home')"><span class="navicon">🏠</span>Discover</button>
  <button class="navbtn" data-page="matches" onclick="showPage('matches')"><span class="navicon">💗</span>Likes & Matches</button>
  <button class="navbtn" data-page="messages" onclick="showPage('messages')"><span class="navicon">💬</span>Messages</button>
  <button class="navbtn" data-page="calls" onclick="showPage('calls')"><span class="navicon">📹</span>Video Calls</button>
  <button class="navbtn" data-page="live" onclick="showPage('live')"><span class="navicon">🔴</span>Live Streams</button>
  <button class="navbtn" data-page="wallet" onclick="showPage('wallet')"><span class="navicon">🪙</span>Wallet & VIP</button>
  <button class="navbtn" data-page="account" onclick="showPage('account')"><span class="navicon">👤</span>My Profile</button>
</aside>
<main>
<section id="home" class="page">
  <div class="hero"><div><h1>Meet someone special. 💕</h1><p>Discover people, make meaningful connections and start a conversation.</p></div><div class="hero-badge">💞</div></div>
  <div class="section-head"><h2>People you may like</h2><span class="muted">Sample profiles</span></div>
  <div class="grid" id="profiles">
    <article class="profile"><div class="avatar">👩🏽</div><div class="profile-body"><h3>Amara, 25</h3><p>📍 Abuja · Loves music and travel</p><div class="actions"><button class="primary" onclick="likeProfile('Amara')">❤️ Like</button><button class="outline" onclick="startChat('Amara')">Chat</button></div></div></article>
    <article class="profile"><div class="avatar">👨🏾</div><div class="profile-body"><h3>Daniel, 28</h3><p>📍 Lagos · Movies and football</p><div class="actions"><button class="primary" onclick="likeProfile('Daniel')">❤️ Like</button><button class="outline" onclick="startChat('Daniel')">Chat</button></div></div></article>
    <article class="profile"><div class="avatar">👩🏾</div><div class="profile-body"><h3>Chidinma, 24</h3><p>📍 Enugu · Food and adventures</p><div class="actions"><button class="primary" onclick="likeProfile('Chidinma')">❤️ Like</button><button class="outline" onclick="startChat('Chidinma')">Chat</button></div></div></article>
  </div>
</section>
<section id="matches" class="page hidden"><div class="panel"><h2>❤️ Likes & Matches</h2><p class="muted">Profiles you like will appear here in this demo.</p><div id="likesList">You haven't liked anyone yet.</div></div></section>
<section id="messages" class="page hidden"><div class="panel"><h2>💬 Messages</h2><p class="muted">Demo conversation — messages are not sent to other users.</p><div class="chatbox" id="chatbox"><div class="bubble">Welcome to StoryVerse Love! Say hello. 👋</div></div><div class="chat-send"><input class="field" id="chatInput" placeholder="Write a message..." onkeydown="if(event.key==='Enter')sendMessage()"><button class="primary" onclick="sendMessage()">Send</button></div></div></section>
<section id="calls" class="page hidden"><div class="panel"><h2>📹 Voice & Video Calls</h2><p>Connect face-to-face with people you match with.</p><div class="notice">Video and voice calling are interface previews only in this HTML demo. Real calls need a secure calling service such as WebRTC with a signaling server and TURN servers.</div><button class="primary" onclick="alert('Real video calling is not connected yet. It will be added when the backend and calling service are configured.')">Start a video call</button></div></section>
<section id="live" class="page hidden"><div class="panel"><h2>🔴 Live Streaming</h2><p>Watch creators, join conversations and send virtual gifts.</p><div class="stream-card"><span class="live-dot"></span> LIVE PREVIEW <h2>StoryVerse Live Lounge</h2><p style="color:#ddd">A sample live room. Streaming is not connected yet.</p><button class="light" onclick="giftStreamer()">🎁 Send a demo gift · 10 coins</button></div><div class="notice">Real live video requires a streaming provider, moderation tools, age checks and creator payout controls.</div></div></section>
<section id="wallet" class="page hidden"><div class="panel"><h2>🪙 Wallet & Membership</h2><div class="statgrid"><div class="stat"><strong id="walletCoins">100</strong><span>Demo coin balance</span></div><div class="stat"><strong>Free</strong><span>Membership status</span></div><div class="stat"><strong>₦0</strong><span>Demo spending</span></div></div><h3>Coin packages</h3><div class="grid">
  <div class="stat"><strong>100 coins</strong><span>Suggested: ₦500</span><p><button class="primary small" onclick="demoPurchase(100)">Select</button></p></div>
  <div class="stat"><strong>250 coins</strong><span>Suggested: ₦1,000</span><p><button class="primary small" onclick="demoPurchase(250)">Select</button></p></div>
  <div class="stat"><strong>500 coins</strong><span>Suggested: ₦2,000</span><p><button class="primary small" onclick="demoPurchase(500)">Select</button></p></div>
</div><h3>VIP membership</h3><p class="muted">Example offer: 30 days VIP — ₦3,000. Payment is not enabled in this demo.</p><button class="outline" onclick="alert('Payment gateway is not connected. Do not send money to this demo.')">View VIP plan</button><div class="notice">All balances and prices here are examples. No real payment, coin purchase or withdrawal takes place.</div></div></section>
<section id="account" class="page hidden"><div class="panel"><h2>👤 Create your profile</h2><p class="muted">This form is a front-end preview. Your information is not saved to a server.</p><label>Display name</label><input class="field" id="displayName" placeholder="Enter your name"><label>Age (18+ only)</label><input class="field" id="age" type="number" min="18" placeholder="Your age"><label>Country</label><select class="field"><option>Nigeria</option><option>Ghana</option><option>Kenya</option><option>Other</option></select><label>About me</label><textarea class="field" rows="3" placeholder="Tell people a little about yourself"></textarea><button class="primary" onclick="saveProfile()">Preview profile</button><div id="profilePreview" class="muted" style="margin-top:12px"></div></div></section>
</main>
</div>
<footer>© 2026 StoryVerse Love · 18+ only · Be respectful, protect your privacy and report suspicious accounts.<br>This is a front-end prototype, not a live dating service.</footer>
<div id="modal" class="modal hidden"><div class="modal-box"><h2 id="modalTitle">Welcome</h2><p id="modalText" class="muted"></p><div class="modal-actions"><button class="primary" onclick="closeModal()">Continue</button></div></div></div>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/intl-tel-input@25.3.1/build/css/intlTelInput.css">
<style>
#registrationGate .iti{width:100%;margin:7px 0 12px}
#registrationGate .iti input{width:100%;padding:12px;border:1px solid #f1dce5;border-radius:10px;font-size:14px}
#registrationGate .iti__country-list{max-width:min(340px,85vw);color:#252334}
</style>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script src="https://cdn.jsdelivr.net/npm/intl-tel-input@25.3.1/build/js/intlTelInput.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/intl-tel-input@25.3.1/build/js/utils.js"></script>

<script>

// PHONE AUTHENTICATION SETUP:
// Replace every placeholder below with your Firebase project's Web App configuration.
// In Firebase Console, enable Authentication > Sign-in method > Phone.
const firebaseConfig = {
  apiKey: "PASTE_YOUR_FIREBASE_API_KEY",
  authDomain: "PASTE_YOUR_PROJECT.firebaseapp.com",
  projectId: "PASTE_YOUR_PROJECT_ID",
  appId: "PASTE_YOUR_FIREBASE_APP_ID"
};
let phoneAuthReady = false, phoneConfirmation = null, recaptchaVerifier = null, phoneInput = null;
try {
  if (firebaseConfig.apiKey.startsWith("PASTE_")) {
    document.getElementById('regStatus').textContent =
      'Setup required: connect your Firebase project to activate real SMS verification.';
  } else {
    firebase.initializeApp(firebaseConfig);
    phoneAuthReady = true;
  }
} catch(e) {
  document.getElementById('regStatus').textContent = 'Firebase setup error: ' + e.message;
}
window.addEventListener('load', () => {
  const phoneEl = document.getElementById('phone');
  phoneInput = window.intlTelInput(phoneEl, {
    initialCountry: 'auto',
    separateDialCode: true,
    nationalMode: true,
    allowDropdown: true,
    autoPlaceholder: 'polite',
    utilsScript: 'https://cdn.jsdelivr.net/npm/intl-tel-input@25.3.1/build/js/utils.js'
  });
});
async function sendPhoneCode() {
  const name = document.getElementById('regName').value.trim();
  const age = Number(document.getElementById('regAge').value);
  const status = document.getElementById('regStatus');
  if (!name || age < 18) { status.textContent = 'Enter your name and confirm that you are at least 18.'; return; }
  if (!phoneInput || !phoneInput.isValidNumber()) {
    status.textContent = 'Enter a valid phone number for the selected country.'; return;
  }
  if (!phoneAuthReady) {
    status.textContent = 'Firebase is not connected yet. Add your Firebase Web App configuration and enable Phone sign-in.';
    return;
  }
  const fullNumber = phoneInput.getNumber();
  status.textContent = 'Preparing secure verification…';
  try {
    if (!recaptchaVerifier) {
      recaptchaVerifier = new firebase.auth.RecaptchaVerifier('recaptcha-container', {
        size: 'normal',
        callback: () => {}
      });
      await recaptchaVerifier.render();
    }
    phoneConfirmation = await firebase.auth().signInWithPhoneNumber(fullNumber, recaptchaVerifier);
    document.getElementById('otpArea').classList.remove('hidden');
    status.textContent = 'SMS code sent to ' + fullNumber + '. Enter the code to verify your number.';
    document.getElementById('sendOtpBtn').textContent = 'Resend verification code';
  } catch (err) {
    status.textContent = 'Could not send code: ' + (err.message || 'Please check the number and try again.');
    if (recaptchaVerifier) { try { recaptchaVerifier.clear(); } catch(e) {} recaptchaVerifier = null; }
  }
}
async function verifyPhoneCode() {
  const code = document.getElementById('otpCode').value.trim();
  const status = document.getElementById('regStatus');
  if (!phoneConfirmation || !/^[0-9]{6}$/.test(code)) {
    status.textContent = 'Enter the 6-digit SMS code sent to your phone.'; return;
  }
  try {
    const result = await phoneConfirmation.confirm(code);
    // Firebase has verified control of this phone number. Do not expose it on the public profile.
    const user = result.user;
    await user.updateProfile({ displayName: document.getElementById('regName').value.trim() });
    document.getElementById('registrationGate').style.display = 'none';
    popup('Phone number verified ✓', 'Your phone number has been verified. Welcome to StoryVerse Love!');
  } catch (err) {
    status.textContent = 'Verification failed. Check the code or request a new one. ' + (err.code || '');
  }
}

let coins=100,likes=[],chatPerson='StoryVerse Love';
function showPage(id){document.querySelectorAll('.page').forEach(p=>p.classList.add('hidden'));document.getElementById(id).classList.remove('hidden');document.querySelectorAll('.navbtn').forEach(b=>b.classList.toggle('active',b.dataset.page===id));window.scrollTo({top:0,behavior:'smooth'});}
function popup(title,msg){document.getElementById('modalTitle').textContent=title;document.getElementById('modalText').textContent=msg;document.getElementById('modal').classList.remove('hidden')}
function closeModal(){document.getElementById('modal').classList.add('hidden')}
function likeProfile(name){if(!likes.includes(name))likes.push(name);document.getElementById('likesList').textContent=likes.length?likes.join(' · '):"You haven't liked anyone yet.";popup('Like sent ❤️','You liked '+name+' in this demo. Matching with real members needs a backend.')}
function startChat(name){chatPerson=name;showPage('messages');document.getElementById('chatbox').innerHTML='<div class="bubble">You opened a sample chat with '+name+'. Say hello! 👋</div>'}
function sendMessage(){let input=document.getElementById('chatInput');let value=input.value.trim();if(!value)return;let b=document.createElement('div');b.className='bubble me';b.textContent=value;document.getElementById('chatbox').appendChild(b);input.value='';document.getElementById('chatbox').scrollTop=99999}
function updateCoins(){document.getElementById('coinCount').textContent=coins;document.getElementById('walletCoins').textContent=coins}
function giftStreamer(){if(coins<10){popup('Not enough demo coins','You need 10 coins.');return}coins-=10;updateCoins();popup('Gift sent 🎁','You sent a demo gift. No real streamer receives it.')}
function demoPurchase(amount){coins+=amount;updateCoins();popup('Demo coins added','This is a simulation only. No payment was made and no real coins were purchased.')}
function saveProfile(){let n=document.getElementById('displayName').value.trim(),a=Number(document.getElementById('age').value);if(!n||a<18){popup('Check your details','Enter a display name and confirm that you are at least 18.');return}document.getElementById('profilePreview').textContent='Preview: '+n+', '+a+' years old. Your profile has not been uploaded or saved.'}
</script>
</body>
</html>
