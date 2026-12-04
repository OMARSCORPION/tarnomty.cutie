<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#1F1030">
<title>Happy Birthday ♡</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;1,500;1,600&family=Jost:wght@300;400&display=swap" rel="stylesheet">
<style>
:root{--bg:#1F1030;--bg2:#3a1450;--rose:#E8A0BF;--gold:#E6C27A;--ink:#F6E9F0;--glass:rgba(255,255,255,.08)}
*{margin:0;padding:0;box-sizing:border-box}
html,body{height:100%}
body{font-family:'Jost',sans-serif;font-weight:300;color:var(--ink);overflow:hidden;
  background:radial-gradient(ellipse at 50% 0%,var(--bg2),var(--bg) 70%);}
h1,h2,.serif{font-family:'Cormorant Garamond',serif;font-weight:600;font-style:italic}
h1{font-size:clamp(2rem,7vw,3.4rem);line-height:1.15;margin-bottom:18px;color:var(--rose)}
p{line-height:1.8;font-size:1.05rem;max-width:34rem;margin:0 auto 14px}
.sub{color:var(--gold)} .tiny{font-size:.8rem;opacity:.6}
main{height:100%;position:relative}
.scr{position:absolute;inset:0;display:none;flex-direction:column;align-items:center;justify-content:center;text-align:center;
  padding:max(24px,env(safe-area-inset-top)) 24px max(24px,env(safe-area-inset-bottom));overflow-y:auto}
.scr.active{display:flex;animation:in 1s ease both}
@keyframes in{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:none}}
.btn,.ghost{font:inherit;font-weight:400;cursor:pointer;border-radius:40px;border:1px solid var(--gold);color:var(--ink);
  background:transparent;padding:13px 28px;margin-top:14px;transition:.3s}
.btn{background:linear-gradient(135deg,#c9558a,#8e2f6b);border-color:transparent;box-shadow:0 10px 28px rgba(201,85,138,.4)}
.btn:hover,.ghost:hover{transform:translateY(-2px)}
.btn:focus-visible,.ghost:focus-visible,input:focus-visible{outline:2px solid var(--gold);outline-offset:3px}
input{font:inherit;padding:13px 18px;border-radius:40px;border:1px solid var(--gold);background:var(--glass);color:var(--ink);text-align:center;width:min(260px,80vw)}
.asset-status{min-height:1.5em;margin:10px 0 0!important;font-size:.82rem!important;opacity:.8}
.slide{min-height:3.5em;display:flex;align-items:center;justify-content:center;color:var(--gold);font-family:'Cormorant Garamond',serif;font-size:1.4rem;font-style:italic}
.dialog{max-width:min(560px,92vw);border:1px solid rgba(255,255,255,.25);border-radius:24px;padding:30px;background:#2c1740;color:var(--ink);text-align:center;box-shadow:0 25px 80px #0008}
.dialog::backdrop{background:#100817bb;backdrop-filter:blur(8px)}
.dialog p{font-family:'Cormorant Garamond',serif;font-size:1.25rem}
.dialog h2{color:var(--rose);font-size:2rem;margin-bottom:12px}
.photo{width:150px;height:150px;border-radius:50%;object-fit:cover;border:3px solid var(--gold);margin-bottom:20px;box-shadow:0 0 40px rgba(232,160,191,.35)}
.bigheart{width:70px;height:64px;color:var(--rose);animation:beat 1.6s infinite;margin-bottom:18px}
@keyframes beat{0%,100%{transform:scale(1)}15%{transform:scale(1.18)}30%{transform:scale(1)}45%{transform:scale(1.12)}}
#fx{position:fixed;inset:0;pointer-events:none;z-index:50;overflow:hidden}
.fl{position:absolute;bottom:-40px;animation:up linear forwards;opacity:.7}
@keyframes up{to{transform:translateY(-112vh) rotate(300deg);opacity:0}}
.cf{position:absolute;top:-30px;animation:dn linear forwards}
@keyframes dn{to{transform:translateY(112vh) rotate(720deg);opacity:0}}
/* gift */
.gift{width:140px;height:110px;position:relative;margin:50px auto 30px;cursor:pointer;background:linear-gradient(135deg,#c9558a,#8e2f6b);border-radius:10px;
  animation:bob 1.6s infinite;box-shadow:0 18px 40px rgba(201,85,138,.4)}
.gift:before{content:'';position:absolute;left:56px;top:0;width:28px;height:100%;background:var(--gold)}
.gift .lid{position:absolute;top:-30px;left:-10px;width:160px;height:36px;border-radius:8px;background:linear-gradient(135deg,#e06aa0,#a23c78);transition:.7s;z-index:2}
.gift .lid:after{content:'';position:absolute;left:66px;top:0;width:28px;height:100%;background:var(--gold)}
.gift.open{animation:none}.gift.open .lid{transform:translate(-40px,-60px) rotate(-28deg);opacity:0}
@keyframes bob{50%{transform:translateY(-12px)}}
/* hearts game */
#arena{position:relative;width:min(420px,92vw);height:260px;border:1px dashed var(--gold);border-radius:22px;background:var(--glass);overflow:hidden;margin-top:10px}
#catch{position:absolute;font-size:2.8rem;background:none;border:none;cursor:pointer;transition:transform .15s}
#catch:active{transform:scale(1.4)}
/* cake */
.cake{position:relative;width:240px;height:240px;margin:0 auto}
.half{position:absolute;inset:0;transition:transform 1.4s cubic-bezier(.2,.9,.3,1.2)}
.half.l{clip-path:polygon(0 0,50% 0,50% 100%,0 100%)}
.half.r{clip-path:polygon(50% 0,100% 0,100% 100%,50% 100%)}
.cake.cut .l{transform:translateX(-40px) rotate(-4deg)}.cake.cut .r{transform:translateX(40px) rotate(4deg)}
.flame{transform-origin:100px 24px;animation:fl .12s infinite alternate}.cake.cut .flame{display:none}
.cake.blown .flame{display:none}
@keyframes fl{to{transform:scale(1.08) rotate(3deg)}}
.knife{position:absolute;left:50%;top:-140px;width:30px;height:150px;margin-left:-15px;opacity:0;z-index:5;font-size:3rem}
.cake.slash .knife{animation:slash 1.4s ease forwards}
@keyframes slash{0%{opacity:0;top:-140px}20%{opacity:1}60%{opacity:1;top:90px}100%{opacity:0;top:120px}}
/* lyrics */
#lyric{font-family:'Cormorant Garamond',serif;font-style:italic;font-size:clamp(1.6rem,6vw,2.6rem);line-height:1.4;max-width:30rem;min-height:9rem;color:var(--ink);transition:opacity .6s}
#dots{display:flex;gap:8px;justify-content:center;margin:18px 0}
#dots i{width:7px;height:7px;border-radius:50%;background:var(--ink);opacity:.25;transition:.4s}#dots i.on{opacity:1;background:var(--gold)}
.row{display:flex;flex-wrap:wrap;gap:10px;justify-content:center}
/* letter */
.letter{background:var(--glass);border:1px solid rgba(255,255,255,.15);border-radius:24px;padding:28px 24px;max-width:34rem;backdrop-filter:blur(12px)}
.letter p{text-align:left;font-family:'Cormorant Garamond',serif;font-size:1.25rem;line-height:1.7}
/* music */
#mus{position:fixed;top:max(14px,env(safe-area-inset-top));right:14px;z-index:60;width:42px;height:42px;border-radius:50%;border:1px solid var(--gold);background:var(--glass);color:var(--ink);cursor:pointer;font-size:1.1rem}
@media(prefers-reduced-motion:reduce){*{animation-duration:.01s!important;transition-duration:.01s!important}}
</style>
</head>
<body>
 
<div id="fx" aria-hidden="true"></div>
<audio id="bgm" loop preload="auto"></audio>
<button id="mus" hidden aria-label="Play or pause music">♪</button>
 
<main>
  <!-- 0. Lock (only shown if CONFIG.passcode is set) -->
  <section class="scr" id="lock">
    <h1>Just for you ♡</h1>
    <input id="pass" type="password" placeholder="Passcode" autocomplete="off">
    <button class="btn" id="unlock">Unlock</button>
    <p class="tiny" id="lockErr"></p>
  </section>
 
  <!-- 1. Intro -->
  <section class="scr" id="intro">
    <svg class="bigheart" viewBox="0 0 32 29"><path d="M16 28C5 20 0 14 0 8a8 8 0 0 1 16-3 8 8 0 0 1 16 3c0 6-5 12-16 20z" fill="currentColor"/></svg>
    <h1 id="t_intro"></h1>
    <p id="m_intro"></p>
    <button class="btn" data-go="gift">Open Your Surprise ✨</button>
    <p class="asset-status" id="assetStatus" aria-live="polite"></p>
  </section>
 
  <!-- 2. Gift -->
  <section class="scr" id="gift">
    <h1>A little gift</h1>
    <p>Tap the box.</p>
    <div class="gift" id="giftBox" role="button" tabindex="0" aria-label="Open gift"><div class="lid"></div></div>
    <p class="sub" id="giftMsg" style="opacity:0;transition:opacity 1s"></p>
  </section>
 
  <!-- 3. Hearts game -->
  <section class="scr" id="game">
    <h1>Catch my heart</h1>
    <p>Catch it <span id="need"></span> times. It's quick.</p>
    <div id="arena"><button id="catch" aria-label="Catch the heart">💖</button></div>
    <p class="sub" style="margin-top:14px">Caught: <span id="score">0</span></p>
  </section>
 
  <!-- 4. Lyrics / lines -->
  <section class="scr" id="lines">
    <p id="lyric" aria-live="polite"></p>
    <div id="dots"></div>
    <div class="row"><button class="ghost" id="replay">↺ Replay</button><button class="ghost" id="next">Next line →</button></div>
  </section>
 
  <!-- 5. Cake -->
  <section class="scr" id="cakeScr">
    <h1 id="cakeTitle">Make a wish</h1>
    <div class="cake" id="cake" aria-label="Birthday cake">
      <div class="knife">🔪</div>
      <div class="half l"></div><div class="half r"></div>
    </div>
    <p class="sub" id="cakeHint">Blow out the candles, then cut the cake.</p>
    <div class="row">
      <button class="ghost" id="blowCandles" type="button">Blow out candles 🕯️</button>
      <button class="btn" id="cutCake" type="button">Cut the cake 🎂</button>
    </div>
  </section>
 
  <!-- 6. Final letter -->
  <section class="scr" id="final">
    <img class="photo" id="photo" alt="" hidden>
    <h1 id="t_final"></h1>
    <div class="letter">
      <p class="slide" id="slideText" aria-live="polite"></p>
      <div class="row">
        <button class="ghost" id="prevSlide" type="button" aria-label="Previous message">←</button>
        <button class="ghost" id="nextSlide" type="button" aria-label="Next message">→</button>
      </div>
    </div>
    <div class="letter" id="letter"></div>
    <p class="sub" id="sign" style="margin-top:18px"></p>
    <button class="ghost" id="readMessage" type="button">Read my heart ♡</button>
    <button class="btn" id="again">Experience it again ↻</button>
  </section>
</main>
<dialog class="dialog" id="messageDialog" aria-labelledby="dialogTitle">
  <h2 id="dialogTitle">My Dearest,</h2>
  <p id="dialogText" aria-live="polite"></p>
  <button class="ghost" id="toggleDialogMessage" type="button">Read the second message →</button>
  <button class="btn" id="closeMessage" type="button">Close message</button>
</dialog>
<script>
/* ==========================================================
   ✏️  EDIT ONLY THIS BLOCK — everything else just works.
   ========================================================== */
const CONFIG = {
  name:     "TARNOMTY",                 // her/his name
  from:     "Yours, always ♡",          // signature at the end
  photo:    "99c3823ca20445ba3a34965e2c9c08c1~tplv-tiktokx-cropcenter_1080_1080.jpg",                         // optional file name beside this HTML
  music:    "love for you.mp3",         // optional audio file name beside this HTML
  passcode: "",                         // e.g. "0527" — leave "" for no lock (see note in chat)
  heartsToCatch: 5,
  introTitle: "To My Favourite Person ❤️",
  introText:  "Some people are so beautiful that words could never explain them. I made something small, just to remind you how precious you are to me.",
  giftText:   "Inside this gift is my love, my prayers, and my forever smile for you. 🥺❤️",
  cakeTitle:  "Make a wish…",
  finalTitle: "Happy Birthday, {name} 🎂",
 
  // One line at a time on the "lines" screen. Write your own words here.
  lines: [
    "Happy birthday to my favourite person.",
    "Every moment with you feels like magic.",
    "You make my world so beautiful.",
    "If I could choose again, it would still be you."
  ],
  // Paragraphs of the final letter
  letter: [
    "On your special day, I want you to know how deeply I love you. You are my safest place and my favourite adventure.",
    "May this year bring you health, peace, success and every dream your heart silently prays for. I'm so lucky to have you. ❤️"
  ],
  slides: [
    "Happy birthday to my favourite person.",
    "Every moment with you feels like magic.",
    "You make my world so beautiful.",
    "If I could choose again, it would still be you."
  ],
  message: "You are my greatest blessing, my safest place, and my favourite adventure. I cherish every smile, every laugh, and every quiet moment we share. May your days be full of joy, peace, and everything your heart wishes for. I love you, always. ❤️",
  message2:"أحبك   بحبك   I love you   Je t'aime   Te amo   Te quiero   Ich liebe dich   Ti amo   Eu te amo   Eu amo-te   Я тебя люблю   我爱你   愛してる   사랑해   मैं तुमसे प्यार करता हूँ   Seni seviyorum   Σ' αγαπώ   Ik hou van jou   Jag älskar dig   دوستت دارم   زه تا سره مینه لرم   Të dua   Ḥemmleɣ-k   T'estimo   Ես քեզ սիրում եմ   Mən səni sevirəm   আমি তোমায় ভালোবাসি   I love wunna   Я цябе кахаю   Ah love yuh   Un yí wǎn nú we   ང་ཁྱོད་ལུ་དགའ་   Kuyayki   Munsmawa   Volim te   Ke a go rata   Saya cintakan awak   Обичам те   M nonga foom   Ndagukunda   N kre-u   បងស្រលាញ់អូន   Mbi ye mo   Nisihupvendza   Nalingi yo   Mono ke zola nge   Miluji tě   Nakupenda   Jeg elsker dig   Waan ku jeclahay   Koo kicniyyoh   Mwen enmen'w   የፍቅረካ እየ   Ma armastan sind   Ngiyakutsandza   እወድሃለሁ   Sin jaalladha   Au domoni iko   Hum tumse pyaar karta hai   Minä rakastan sinua   Mbe i kanu   Dama la nob   მიყვარხარ   Me dɔ wo   Melɔ̃ wò   Misumɔ bo   Mi yidima   N'bi fe   N mistiu   Mwen renmen ou   Szeretlek   Ég elska þig   நான் உன்னை காதலிக்கிறேன்   నేను నిన్ను ప్రేమిస్తున్నాను   Aku cinta kamu   Aku tresno marang sliramu   خۆشم دەوێیت   Tá grá agam duit   אני אוהב אותך   Mi love yuh   大好き   Мен сені жақсы көремін   I tangiriko   Мен сени сүйөм   ຂ້ອຍຮັກເຈົ້າ   Es tevi mīlu   Ke a o rata   نحبك   Aš tave myliu   Ech hunn dech gär   Tiako ianao   Ndimakukonda   Saya cinta padamu   އަހަރެން ތިބާ ދެކެ ލޯބިވޭ   N'b'i fɛ   Inħobbok   Ij yokwe eok   Mo kontan twa   Nimitztlazohtla   Ua tongeiuk   Te iubesc   Te vœiyu ben   Би чамд хайртай   كنبغيك   ⵔⵉⵖ ⴽ   Kinnophenta   ချစ်တယ်   Ondi ku hole   Ek is lief vir jou   Aio eko   म तिमीलाई माया गर्छु   Ik hâld fan dei   Aroha ahau ki a koe   Ina son ki   Mo nifẹ rẹ   A hụrụ m gị n'anya   사랑합니다   Те сакам   Jeg elsker deg   میں تم سے پیار کرتا ہوں   Ak betik a renguk er kau   Mi laikim yu   Lau ura heniamu   Rohayhu   Mahal kita   Gihigugma tika   Kocham cię   A lɛk yu   Ľúbim ťa   Milujem ťa   Ljubim te   Mi laekem iu   Ngiyakuthanda   Ndiyakuthanda   Ayen nhiar yïn   Ɣän nhɔk ji̱   Quérote   Maite zaitut   මම ඔයාට ආදරෙයි   بريدك   Mi lobi yu   Jau t'am   我愛你   我愛汝   Ман туро дӯст медорам   ฉันรักคุณ   Ha'u hadomi ó   Ma-sɔɔlɩ-ŋ   Oku ou ofa atu   Men seni söýýärin   E alofa au ia te koe   Nkwagala   Я тебе кохаю   Rwy'n dy garu di   Tha gaol agam ort   Aloha wau iā ʻoe   Men seni sevaman   Mi lavem yu   Anh yêu em   Em yêu anh   Nalikutemwa   Ndinokuda",
};
/* ========================================================== */
 
const $ = s => document.querySelector(s), $$ = s => [...document.querySelectorAll(s)];
const fx = $('#fx'), bgm = $('#bgm'), mus = $('#mus');
const photo = $('#photo'), assetStatus = $('#assetStatus');
let slideshowTimer;
let cur = null;
 
function show(id){
  $$('.scr').forEach(s => s.classList.toggle('active', s.id === id));
  cur = id;
  if (id === 'game') startGame();
  if (id === 'lines') playLines();
  if (id === 'final'){
    confetti(120);
    showSlide();
    clearInterval(slideshowTimer);
    slideshowTimer = setInterval(() => { slideIndex++; showSlide(); }, 5000);
  } else {
    clearInterval(slideshowTimer);
  }
}
document.addEventListener('click', e => { const g = e.target.closest('[data-go]'); if (g){ startMusic(); show(g.dataset.go); } });
 
/* ---------- text from CONFIG ---------- */
const fill = s => s.replace('{name}', CONFIG.name);
$('#t_intro').textContent = CONFIG.introTitle;
$('#m_intro').textContent = CONFIG.introText;
$('#giftMsg').textContent = CONFIG.giftText;
$('#cakeTitle').textContent = CONFIG.cakeTitle;
$('#t_final').textContent = fill(CONFIG.finalTitle);
$('#sign').textContent = CONFIG.from;
$('#need').textContent = CONFIG.heartsToCatch;
$('#letter').innerHTML = CONFIG.letter.map(t => `<p></p>`).join('');
$$('#letter p').forEach((p,i) => p.textContent = CONFIG.letter[i]);
document.title = fill('Happy Birthday, {name} ♡');
let slideIndex = 0;
function showSlide(){
  const slides = CONFIG.slides.length ? CONFIG.slides : ['You are loved. Always. ♡'];
  slideIndex = (slideIndex + slides.length) % slides.length;
  $('#slideText').textContent = slides[slideIndex];
}
function setPhoto(src){
  if (!src){ photo.hidden = true; return; }
  photo.src = src;
  photo.hidden = false;
}
photo.onerror = () => {
  photo.hidden = true;
  assetStatus.textContent = 'Could not load the configured photo. Check the image file name.';
};
function setMusic(shouldPlay){
  bgm.pause();
  bgm.removeAttribute('src');
  if (CONFIG.music){
    bgm.src = CONFIG.music;
    bgm.load();
    mus.hidden = false;
    mus.textContent = '♫';
  } else {
    mus.hidden = true;
  }
  if (shouldPlay && CONFIG.music){
    bgm.dataset.off = '';
    bgm.play().catch(() => { assetStatus.textContent = 'This configured audio file could not be played. Check the song file.'; });
  }
}
setPhoto(CONFIG.photo);
setMusic(false);
showSlide();
$('#prevSlide').addEventListener('click', () => { slideIndex--; showSlide(); });
$('#nextSlide').addEventListener('click', () => { slideIndex++; showSlide(); });
const dialogMessages = [CONFIG.message, CONFIG.message2].filter(message => typeof message === 'string' && message.trim());
let dialogMessageIndex = 0;
function showDialogMessage(){
  $('#dialogText').textContent = dialogMessages[dialogMessageIndex] || '';
  $('#toggleDialogMessage').hidden = dialogMessages.length < 2;
  $('#toggleDialogMessage').textContent = dialogMessageIndex === 0 ? 'Read the second message →' : 'Read the first message ←';
}
$('#readMessage').addEventListener('click', () => {
  dialogMessageIndex = 0;
  showDialogMessage();
  $('#messageDialog').showModal();
});
$('#toggleDialogMessage').addEventListener('click', () => {
  dialogMessageIndex = (dialogMessageIndex + 1) % dialogMessages.length;
  showDialogMessage();
});
$('#closeMessage').addEventListener('click', () => $('#messageDialog').close());
$('#messageDialog').addEventListener('click', event => {
  if (event.target === $('#messageDialog')) $('#messageDialog').close();
});
 
/* ---------- music ---------- */
function startMusic(){
  if (!bgm.getAttribute('src') || !bgm.paused || bgm.dataset.off) return;
  bgm.play().catch(() => { assetStatus.textContent = 'Tap the music button to allow playback in your browser.'; });
}
mus.onclick = () => {
  if (bgm.paused){
    bgm.dataset.off = '';
    setMusic(true);
  } else {
    bgm.dataset.off = '1';
    bgm.pause();
  }
};
bgm.addEventListener('error', () => {
  if (bgm.getAttribute('src')) assetStatus.textContent = 'Could not play the configured song. Check its file name and format.';
});
 
/* ---------- floating hearts + confetti ---------- */
setInterval(() => {
  const f = document.createElement('div'); f.className = 'fl';
  f.textContent = CONFIG.floaters[Math.random()*CONFIG.floaters.length|0];
  f.style.left = Math.random()*100+'vw'; f.style.fontSize = 14+Math.random()*22+'px';
  f.style.animationDuration = 7+Math.random()*6+'s';
  fx.appendChild(f); setTimeout(() => f.remove(), 13000);
}, 900);
function confetti(n=80){
  const em = ['🎉','🎊','✨','💖','🎈','🎀','🦋'];
  for (let i=0;i<n;i++){
    const c = document.createElement('div'); c.className = 'cf';
    c.textContent = em[Math.random()*em.length|0]; c.style.left = Math.random()*100+'vw';
    c.style.fontSize = 14+Math.random()*16+'px'; c.style.animationDuration = 2.5+Math.random()*2.5+'s';
    c.style.animationDelay = Math.random()*1.2+'s'; fx.appendChild(c); setTimeout(() => c.remove(), 6500);
  }
}
 
/* ---------- gift ---------- */
const gift = $('#giftBox');
function openGift(){
  if (gift.classList.contains('open')) return;
  gift.classList.add('open'); $('#giftMsg').style.opacity = 1; confetti(50);
  setTimeout(() => show('game'), 2800);
}
gift.onclick = openGift; gift.onkeydown = e => { if (e.key==='Enter'||e.key===' ') openGift(); };
 
/* ---------- hearts game ---------- */
let score = 0;
function moveHeart(){
  const a = $('#arena'), h = $('#catch');
  h.style.left = Math.random()*(a.clientWidth-56)+'px'; h.style.top = Math.random()*(a.clientHeight-56)+'px';
}
function startGame(){ score = 0; $('#score').textContent = 0; moveHeart(); }
$('#catch').onclick = () => {
  $('#score').textContent = ++score;
  if (score >= CONFIG.heartsToCatch){ confetti(40); setTimeout(() => show('lines'), 600); } else moveHeart();
};
 
/* ---------- lines ---------- */
let li = 0, timer;
const lyric = $('#lyric'), dots = $('#dots');
function playLines(){ li = 0; dots.innerHTML = CONFIG.lines.map(() => '<i></i>').join(''); showLine(); }
function showLine(){
  clearTimeout(timer); lyric.style.opacity = 0;
  setTimeout(() => {
    lyric.textContent = CONFIG.lines[li]; lyric.style.opacity = 1;
    $$('#dots i').forEach((d,i) => d.classList.toggle('on', i===li));
  }, 400);
  timer = setTimeout(nextLine, 4200);
}
function nextLine(){ clearTimeout(timer); if (li < CONFIG.lines.length-1){ li++; showLine(); } else show('cakeScr'); }
$('#next').onclick = nextLine; $('#replay').onclick = playLines;
 
/* ---------- cake ---------- */
const flame = `<g class="flame"><path d="M100 8Q104 18 100 24Q96 18 100 8Z" fill="#ffeb3b"/></g>`;
const cakeSVG = `<svg viewBox="0 0 200 200" width="100%" height="100%"><ellipse cx="100" cy="180" rx="95" ry="18" fill="#ddd"/>
<path d="M30 120V170A70 18 0 0 0 170 170V120Z" fill="#b02566"/><ellipse cx="100" cy="120" rx="70" ry="18" fill="#dc3e8a"/>
<path d="M45 75V120A55 14 0 0 0 155 120V75Z" fill="#f4dbe4"/><ellipse cx="100" cy="75" rx="55" ry="14" fill="#fff"/>
<rect x="94" y="32" width="12" height="43" fill="#fff" rx="2"/><path d="M94 40l12 8M94 52l12 8M94 64l12 8" stroke="#ff4d4d" stroke-width="3"/>${flame}</svg>`;
$$('.half').forEach(h => h.innerHTML = cakeSVG);
const cake = $('#cake');
function cutCake(){
  if (cake.classList.contains('slash')) return;
  cake.classList.add('slash'); $('#cakeHint').textContent = '';
  setTimeout(() => { cake.classList.add('cut'); confetti(100); }, 900);
  setTimeout(() => show('final'), 4000);
}
$('#blowCandles').onclick = () => {
  cake.classList.add('blown');
  $('#cakeHint').textContent = 'The candles are out! Now cut the cake.';
  $('#blowCandles').disabled = true;
};
$('#cutCake').onclick = cutCake;
 
/* ---------- restart ---------- */
$('#again').onclick = () => {
  gift.classList.remove('open'); $('#giftMsg').style.opacity = 0;
  cake.classList.remove('slash','cut','blown');
  $('#cakeHint').textContent = 'Blow out the candles, then cut the cake.';
  $('#blowCandles').disabled = false;
  clearInterval(slideshowTimer);
  show('intro');
};
 
/* ---------- start (with optional passcode) ---------- */
if (CONFIG.passcode){
  show('lock');
  const tryUnlock = () => $('#pass').value === CONFIG.passcode ? (startMusic(), show('intro')) : $('#lockErr').textContent = 'Wrong passcode.';
  $('#unlock').onclick = tryUnlock; $('#pass').onkeydown = e => e.key==='Enter' && tryUnlock();
} else show('intro');
</script>
</body>
</html>
 
