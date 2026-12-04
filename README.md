<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#087b4e">
<link rel="manifest" href="./manifest.json">
<link rel="apple-touch-icon" href="./icon-192.png">
<title>FN Telecom</title>
<style>
:root{--g:#087b4e;--d:#063d2b;--mint:#eaf7ef;--ink:#173629;--muted:#718078;--line:#e3eee7}
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,Arial,sans-serif;background:#E4F1E9;color:var(--ink);padding-bottom:85px}
header{background:linear-gradient(120deg,#053b29,#087b4e);color:white;padding:23px 16px;text-align:center;border-radius:0 0 23px 23px}
header h1{margin:0;font-size:25px}header p{margin:4px 0 0;color:#d6f3e2;font-size:13px}
#installBtn{display:none;background:white;color:#087b4e;margin-top:14px;font-weight:700}
main{max-width:680px;margin:auto;padding:15px}
.card{background:white;padding:17px;border:1px solid var(--line);border-radius:17px;margin-bottom:14px;box-shadow:0 8px 24px #073d2810}
h2{font-size:17px;color:var(--d);margin:0 0 13px}
input,select,textarea{width:100%;padding:12px 13px;margin:6px 0;border:1px solid #dce8df;border-radius:11px;font:inherit;background:white;color:var(--ink)}
textarea{min-height:95px;resize:vertical}
button{border:0;padding:11px 15px;border-radius:11px;background:var(--g);color:white;font-weight:700;font:inherit;cursor:pointer}
button.secondary{background:#eaf5ee;color:var(--d)}button.red{background:#c93636}button.orange{background:#d97706}button:disabled{opacity:.55}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.operator{min-height:120px;padding:13px 6px;text-align:center;border:1px solid #d9eee0;border-radius:15px;background:white;cursor:pointer;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:9px;box-shadow:0 4px 12px #073d2809;transition:.2s}
.operator:active{transform:scale(.96);background:var(--mint)}
.operator-logo{width:100px;height:57px;object-fit:contain;display:block}.operator-name{font-size:14px;font-weight:750;color:#173629}
.notice-box{width:100%;overflow:hidden;white-space:nowrap;background:#eaf7ef;border:1px solid #cce9d7;border-radius:10px;padding:11px 0;margin-bottom:12px}
.notice-text{display:inline-block;white-space:nowrap;padding-left:100%;animation:noticeMove 18s linear infinite;font-size:14px;font-weight:700;color:#087b4e}
@keyframes noticeMove{from{transform:translateX(0)}to{transform:translateX(-100%)}}
.offer-list{display:flex;flex-direction:column;gap:13px;margin-top:13px}
.offer{position:relative;overflow:hidden;min-height:165px;padding:15px;border-radius:19px;color:white;box-shadow:0 5px 13px #062b3b35;border:1px solid #ffffff25;line-height:1.5;background:#167db5}
.offer::before{content:"";position:absolute;left:0;right:0;bottom:0;height:43%;background:rgba(0,0,0,.30);transform:skewY(-4deg);transform-origin:right;pointer-events:none}
.offer-content{position:relative;z-index:1;padding-right:76px;padding-bottom:43px}
.offer strong{display:block;font-size:17px;font-weight:800;color:white;margin-bottom:3px;line-height:1.45}
.offer-operator{font-size:14px;opacity:.95}
.offer-price-area{position:absolute;left:14px;bottom:13px;z-index:2;display:flex;align-items:baseline;gap:9px;flex-wrap:wrap}
.offer-old-price{font-size:14px;font-weight:700;color:#ffe2e2;text-decoration:line-through;text-decoration-thickness:2px}
.offer-price{font-size:23px;font-weight:900;color:white}
.offer-type{position:absolute;right:10px;top:9px;z-index:2;background:#ffffff55;color:white;padding:5px 12px;border-radius:22px;font-weight:800;font-size:13px}
.offer-logo-box{position:absolute;right:11px;bottom:11px;width:67px;height:67px;background:white;border-radius:15px;display:flex;align-items:center;justify-content:center;z-index:2;padding:7px}
.offer-logo-box img{width:100%;height:100%;object-fit:contain}
.offer-buy{position:absolute;left:14px;bottom:53px;z-index:3;padding:7px 15px;font-size:13px;border-radius:9px;background:white;color:#063d2b;font-weight:800}
.offer.gp{background:linear-gradient(115deg,#087acb,#49a9ff 65%,#4d91c7)}
.offer.banglalink{background:linear-gradient(115deg,#e85b00,#ff9b31 65%,#b66b35)}
.offer.robi{background:linear-gradient(115deg,#bd0029,#ed315d 65%,#9b3450)}
.offer.airtel{background:linear-gradient(115deg,#5722a7,#9b55e9 65%,#673b9d)}
.entry{background:white;color:var(--ink);padding:13px 0;border-bottom:1px solid #edf2ee;line-height:1.9;overflow-wrap:anywhere}
.tag{display:inline-block;padding:3px 9px;border-radius:20px;background:var(--mint);color:var(--g);font-size:12px;font-weight:700}
.tag.processing{background:#fff3d8;color:#996000}.tag.success{background:#e2f7e9;color:#087b4e}.tag.cancel{background:#fde8e8;color:#b42323}
nav{position:fixed;bottom:0;left:0;width:100%;display:flex;gap:3px;background:#ffffffed;padding:8px 3px calc(8px + env(safe-area-inset-bottom));box-shadow:0 -5px 20px #0001;z-index:5}
nav button{flex:1;background:transparent;color:#365747;font-size:11px;padding:7px 2px}
.page{display:none}.page.active{display:block}
.hint{font-size:12px;color:var(--muted)}.hidden{display:none!important}
.payment-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:15px 0}
.pay-option{border:2px solid #e5ece7;border-radius:14px;padding:15px 5px;text-align:center;background:white;cursor:pointer;color:var(--ink)}
.pay-option.selected{border-color:var(--g);background:var(--mint)}
.pay-logo{width:53px;height:43px;margin:auto auto 8px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-weight:900;font-size:16px;color:white}
.bkash{background:#d92770}.nagad{background:#f07824}.rocket{background:#8a2b91}
.receiver{background:#eaf7ef;padding:14px;border-radius:12px;margin:12px 0;line-height:1.9}
.receiver strong{font-size:20px;color:#087b4e}.copy-btn{padding:7px 12px;font-size:12px}
.payment-note{background:#fff7e8;border:1px solid #f2dfb8;padding:12px;border-radius:11px;font-size:13px;line-height:1.7;margin:12px 0}
#authScreen{max-width:500px;margin:25px auto;padding:15px}#authScreen .card{padding:22px}#authScreen h2{font-size:20px}#authMessage{line-height:1.7}
.google-btn{width:100%;margin-top:15px;padding:14px;background:white;color:#333;border:1px solid #ddd;font-weight:700;box-shadow:0 2px 6px #0001}.google-btn:active{background:#f5f5f5}
#welcomeSplash{position:fixed;inset:0;z-index:99999;background:radial-gradient(circle at center,#147d55 0%,#075238 48%,#032d20 100%);display:flex;align-items:center;justify-content:center;text-align:center;color:#fff;overflow:hidden;opacity:1;visibility:visible;transition:opacity .8s ease,visibility .8s ease}
#welcomeSplash::before{content:"";position:absolute;inset:18px;border:2px solid rgba(231,197,111,.65);border-radius:22px;pointer-events:none}
#welcomeSplash::after{content:"✦";position:absolute;top:12%;color:#f4d68b;font-size:42px;text-shadow:0 0 20px #f4d68b;animation:starGlow 1.8s ease-in-out infinite alternate}
#welcomeSplash.hide{opacity:0;visibility:hidden}
.welcomeContent{position:relative;z-index:2;padding:25px 15px;width:100%;animation:welcomeIn 1.1s ease}
.welcomeLine{font-family:"Traditional Arabic","Noto Naskh Arabic",serif;font-size:clamp(39px,10vw,65px);font-weight:900;line-height:1.9;color:#ffe7a6;text-shadow:0 3px 2px #553b12,0 0 12px rgba(255,220,130,.55);letter-spacing:1px}
.welcomeDivider{width:120px;height:3px;margin:8px auto;border-radius:10px;background:linear-gradient(90deg,transparent,#f4d68b,transparent)}
.welcomeSub{color:#e4f8e9;font-size:14px;letter-spacing:3px;margin-top:20px;font-weight:600}
@keyframes welcomeIn{from{opacity:0;transform:translateY(30px) scale(.88)}to{opacity:1;transform:translateY(0) scale(1)}}
@keyframes starGlow{from{opacity:.5;transform:scale(.85) rotate(0deg)}to{opacity:1;transform:scale(1.15) rotate(25deg)}}
hr{border:0;border-top:1px solid var(--line);margin:18px 0}
</style>
</head>
<body>
<div id="welcomeSplash"><div class="welcomeContent">
<div class="welcomeLine" dir="rtl">السَّلَامُ عَلَيْكُمْ</div><div class="welcomeDivider"></div>
<div class="welcomeLine" dir="rtl">أَهْلًا وَسَهْلًا</div><div class="welcomeLine" dir="rtl">مَرْحَبًا</div>
<div class="welcomeSub">WELCOME TO FN TELECOM</div></div></div>
<header><h1>🟢 FN Telecom</h1><p>আপনার বিশ্বস্ত টেলিকম সেবা</p><button id="installBtn" type="button">📲 অ্যাপ ইনস্টল করুন</button></header>

<section id="authScreen" class="hidden"><div class="card">
<h2>🔐 FN Telecom অ্যাকাউন্ট</h2><p class="hint">Google অ্যাকাউন্ট দিয়ে লগইন অথবা নতুন অ্যাকাউন্ট তৈরি করুন।</p>
<button id="googleLoginBtn" class="google-btn" onclick="googleLogin()">🌐 Google দিয়ে লগইন / রেজিস্ট্রেশন</button><p id="authMessage" class="hint"></p>
</div></section>

<div id="appShell" class="hidden"><main>
<section id="home" class="page active">
<div class="notice-box"><div id="notice" class="notice-text">FN Telecom-এ আপনাকে স্বাগতম।</div></div>
<div class="card"><h2>📱 মোবাইল নম্বর</h2><input id="mobile" type="tel" maxlength="11" placeholder="01XXXXXXXXX">
<h2 style="margin-top:13px">📡 অপারেটর নির্বাচন</h2><div class="grid">
<div class="operator" onclick="pickOperator('GP')"><img class="operator-logo" src="./operator-logos/gp.svg" alt="Grameenphone"><span class="operator-name">গ্রামীণফোন</span></div>
<div class="operator" onclick="pickOperator('Banglalink')"><img class="operator-logo" src="./operator-logos/banglalink.svg" alt="Banglalink"><span class="operator-name">বাংলালিংক</span></div>
<div class="operator" onclick="pickOperator('Robi')"><img class="operator-logo" src="./operator-logos/robi.svg" alt="Robi"><span class="operator-name">রবি</span></div>
<div class="operator" onclick="pickOperator('Airtel')"><img class="operator-logo" src="./operator-logos/airtel.svg" alt="Airtel"><span class="operator-name">এয়ারটেল</span></div>
</div></div>
<div class="card"><h2>🔥 জনপ্রিয় অফার</h2><div id="homeOffers">অফার লোড হচ্ছে...</div></div>
</section>

<section id="offers" class="page"><div class="card"><h2>📦 সকল অফার</h2>
<select id="filter" onchange="renderOffers()"><option value="all">সকল অপারেটর</option><option value="GP">GP</option><option value="Banglalink">Banglalink</option><option value="Robi">Robi</option><option value="Airtel">Airtel</option></select>
<div id="offerList"></div></div></section>

<section id="orders" class="page"><div class="card"><h2>📋 আমার অর্ডার ও পেমেন্টের অবস্থা</h2><div id="orderStatus">অর্ডার লোড হচ্ছে...</div></div>
<div id="paymentPanel" class="card hidden"><h2>💳 পেমেন্ট মাধ্যম নির্বাচন করুন</h2><div id="selectedOfferInfo"></div>
<div class="payment-grid">
<div class="pay-option" onclick="selectPayment('bKash')"><div class="pay-logo bkash">bKash</div>বিকাশ</div>
<div class="pay-option" onclick="selectPayment('Nagad')"><div class="pay-logo nagad">Nagad</div>নগদ</div>
<div class="pay-option" onclick="selectPayment('Rocket')"><div class="pay-logo rocket">Rocket</div>রকেট</div>
</div><div id="paymentDetails" class="hidden"><div class="receiver"><div>Send Money করুন এই নম্বরে:</div><strong id="receiverNumber"></strong>
<button class="copy-btn secondary" onclick="copyReceiver()">নম্বর কপি</button><br>পেমেন্টের পরিমাণ: <strong id="paymentAmount"></strong></div>
<div class="payment-note">⚠️ অনুগ্রহ করে নির্বাচিত মাধ্যমে উপরের নম্বরে ঠিক পরিমাণ টাকা Send Money করুন। তারপর নিচের তথ্য পূরণ করুন।</div>
<input id="senderLast4" type="text" inputmode="numeric" maxlength="4" placeholder="টাকা পাঠানো নম্বরের শেষ ৪ সংখ্যা">
<button id="submitPayment" onclick="submitPayment()" style="width:100%">পেমেন্ট তথ্য জমা দিন</button></div></div>
</section>

<section id="contact" class="page"><div class="card"><h2>✉️ FN Telecom-এ মেসেজ পাঠান</h2>
<input id="customerName" placeholder="আপনার নাম"><input id="customerPhone" type="tel" maxlength="11" placeholder="আপনার মোবাইল নম্বর">
<textarea id="customerMessage" maxlength="2000" placeholder="আপনার মেসেজ লিখুন..."></textarea>
<button onclick="sendCustomerMessage()">মেসেজ পাঠান</button><div id="sendStatus" class="hint"></div></div>
<div class="card"><h2>💬 অ্যাডমিনের উত্তর</h2><div id="myReplies">আপনার পাঠানো মেসেজের উত্তর এখানে দেখা যাবে।</div></div></section>

<section id="admin" class="page"><div class="card"><h2>🔐 অ্যাডমিন প্যানেল</h2>
<div id="adminGate"><p class="hint">অ্যাডমিন PIN দিন।</p><input id="adminPin" type="password" placeholder="Admin PIN">
<button onclick="unlockAdmin()">প্রবেশ করুন</button><p id="pinError" class="hint"></p></div>
<div id="adminArea" class="hidden"><h2>📩 কাস্টমার মেসেজ</h2><div id="adminMessages">লোড হচ্ছে...</div><hr>
<h2>💳 পেমেন্টসহ কাস্টমার অর্ডার</h2><div id="adminOrders">লোড হচ্ছে...</div><hr>
<h2>➕ নতুন অফার যোগ করুন</h2><select id="newOperator"><option value="GP">GP</option><option value="Banglalink">Banglalink</option><option value="Robi">Robi</option><option value="Airtel">Airtel</option></select>
<input id="newOfferName" placeholder="অফারের নাম"><label class="hint">মূল প্রাইস (টাকা)</label><input id="newOfferOriginalPrice" type="number" min="1" placeholder="যেমন: 500">
<label class="hint">অফার প্রাইস (টাকা)</label><input id="newOfferPrice" type="number" min="1" placeholder="যেমন: 399">
<input id="newOfferValidity" placeholder="মেয়াদ"><button onclick="addOffer()">অফার যোগ করুন</button>
<h2 style="margin-top:18px">📦 অফার পরিচালনা</h2><div id="adminOfferList"></div>
<h2 style="margin-top:18px">📢 নোটিশ পরিবর্তন</h2><input id="newNotice" placeholder="নতুন নোটিশ"><button onclick="saveNotice()">নোটিশ প্রকাশ</button>
</div></div></section>
</main>
<nav><button onclick="showPage('home')">🏠<br>হোম</button><button onclick="showPage('offers')">📦<br>অফার</button><button onclick="showPage('orders')">📋<br>অর্ডার</button><button onclick="showPage('contact')">✉️<br>মেসেজ</button><button id="adminNav" class="hidden" onclick="showPage('admin')">⚙️<br>Admin</button></nav>
</div>

<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/13.4.0/firebase-app.js";
import {getAuth,onAuthStateChanged,GoogleAuthProvider,signInWithPopup,setPersistence,browserLocalPersistence} from "https://www.gstatic.com/firebasejs/13.4.0/firebase-auth.js";
import {getFirestore,collection,addDoc,getDoc,query,orderBy,onSnapshot,doc,setDoc,updateDoc,deleteDoc,where,serverTimestamp} from "https://www.gstatic.com/firebasejs/13.4.0/firebase-firestore.js";

const firebaseConfig={
apiKey:"AIzaSyCxCr4NkVhnFi2cFRcvA9v8Djr1Df9_76Y",
authDomain:"fahim-ahmad-telecom.firebaseapp.com",
projectId:"fahim-ahmad-telecom",
storageBucket:"fahim-ahmad-telecom.firebasestorage.app",
messagingSenderId:"965841120853",
appId:"1:965841120853:web:7fc6a75769a0fdfbd0eedc",
measurementId:"G-N325EFWEXN"
};
const TELEGRAM_WEB_APP_URL="https://script.google.com/macros/s/AKfycbzTZv00f1p-upXOolQWMX5NI5HgHbf6hfxd5ZrDhSaZuybpYumCFatfBL6thK4siU9LNA/exec";
const app=initializeApp(firebaseConfig),auth=getAuth(app),db=getFirestore(app);
const googleProvider=new GoogleAuthProvider();googleProvider.setCustomParameters({prompt:"select_account"});
const $=id=>document.getElementById(id);
let uid=null,offers=[],adminUnlocked=false,isAdmin=false,pendingOffer=null,pendingPhone="",selectedPaymentMethod="",unsubs=[],appStarted=false;
const ADMIN_PIN="FN2026",ADMIN_EMAIL="faiyaazfahim608@gmail.com";
const allowedOperators=["GP","Banglalink","Robi","Airtel"];
const paymentNumbers={bKash:"01327335497",Nagad:"01640592773",Rocket:"01327335497"};
const operatorLogos={GP:"./operator-logos/gp.svg",Banglalink:"./operator-logos/banglalink.svg",Robi:"./operator-logos/robi.svg",Airtel:"./operator-logos/airtel.svg"};
const esc=v=>String(v??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const money=v=>Number(v||0).toFixed(2);
function originalPrice(o){return Number(o.originalPrice??o.price??0)}
function watch(ref,cb){const unsub=onSnapshot(ref,cb,e=>{console.error(e);alert("Firebase সমস্যা: "+e.message)});unsubs.push(unsub);return unsub}
function statusLabel(s){return({Pending:"অপেক্ষমাণ",Processing:"প্রসেসিং হচ্ছে",Successful:"সম্পন্ন",Cancelled:"বাতিল"})[s]||s||"অপেক্ষমাণ"}
function statusClass(s){return s==="Successful"?"success":s==="Cancelled"?"cancel":s==="Processing"?"processing":""}
window.googleLogin=async()=>{const btn=$("googleLoginBtn"),msg=$("authMessage");btn.disabled=true;btn.innerText="Google দিয়ে প্রবেশ করা হচ্ছে...";msg.innerText="";
try{const result=await signInWithPopup(auth,googleProvider),user=result.user,userRef=doc(db,"users",user.uid),userSnap=await getDoc(userRef);
const profile={name:user.displayName||"",email:user.email||"",photoURL:user.photoURL||"",lastLogin:serverTimestamp()};
await setDoc(userRef,profile,{merge:true});msg.innerText="লগইন সফল হয়েছে।";
}catch(e){console.error(e);let t=e.message;if(e.code==="auth/popup-closed-by-user")t="লগইন সম্পন্ন হওয়ার আগেই উইন্ডো বন্ধ হয়েছে। আবার চেষ্টা করুন।";else if(e.code==="auth/unauthorized-domain")t="Firebase Authentication-এ আপনার ওয়েবসাইটের ডোমেইন অনুমোদন করতে হবে।";else if(e.code==="auth/popup-blocked")t="ব্রাউজার পপআপ বন্ধ করেছে। পপআপ অনুমোদন করে আবার চেষ্টা করুন।";msg.innerText="Google লগইন করা যায়নি: "+t;btn.disabled=false;btn.innerText="🌐 Google দিয়ে লগইন / রেজিস্ট্রেশন";}};
await setPersistence(auth,browserLocalPersistence);
onAuthStateChanged(auth,user=>{
const ok=!!user&&!user.isAnonymous&&user.providerData.some(p=>p.providerId==="google.com");
if(ok){uid=user.uid;isAdmin=user.email?.toLowerCase()===ADMIN_EMAIL.toLowerCase()&&user.emailVerified===true;$("adminNav").classList.toggle("hidden",!isAdmin);$("authScreen").classList.add("hidden");$("appShell").classList.remove("hidden");if(!appStarted){appStarted=true;startApp()}}
else{uid=null;isAdmin=false;adminUnlocked=false;$("adminNav").classList.add("hidden");$("appShell").classList.add("hidden");$("authScreen").classList.remove("hidden");appStarted=false;unsubs.forEach(f=>f());unsubs=[];$("adminGate").classList.remove("hidden");$("adminArea").classList.add("hidden")}
});
function startApp(){
watch(collection(db,"offers"),s=>{offers=s.docs.map(d=>({id:d.id,...d.data()})).filter(o=>allowedOperators.includes(o.operator));renderOffers();renderHomeOffers();renderAdminOffers()});
watch(doc(db,"settings","notice"),s=>{$("notice").innerText=s.exists()?s.data().text:"FN Telecom-এ আপনাকে স্বাগতম।"});
watch(query(collection(db,"orders"),where("sessionId","==",uid)),s=>{const list=s.docs.map(d=>({id:d.id,...d.data()}));list.sort((a,b)=>(b.createdAt?.seconds||0)-(a.createdAt?.seconds||0));$("orderStatus").innerHTML=list.map(x=>`<div class="entry"><b>📦 ${esc(x.offer)}</b> <span class="tag ${statusClass(x.status)}">${esc(statusLabel(x.status))}</span><br><span class="hint">অর্ডার আইডি: ${esc(x.id)}</span><br>মোবাইল নম্বর: ${esc(x.phone)}<br>অপারেটর: ${esc(x.operator)}<br>মূল প্রাইস: ৳${money(x.originalPrice??x.price)}<br>অফার প্রাইস: <b>৳${money(x.price)}</b><br>পেমেন্ট মাধ্যম: ${esc(x.paymentMethod||"-")}<br>পেমেন্ট নম্বরের শেষ ৪ সংখ্যা: ${esc(x.senderLast4||"-")}<br>পেমেন্ট যাচাই: ${esc(x.paymentStatus||"যাচাই অপেক্ষমাণ")}</div>`).join("")||"এখনো কোনো অর্ডার করা হয়নি"});
watch(query(collection(db,"messages"),where("userId","==",uid)),s=>{const list=s.docs.map(d=>({id:d.id,...d.data()}));list.sort((a,b)=>(b.createdAt?.seconds||0)-(a.createdAt?.seconds||0));$("myReplies").innerHTML=list.map(m=>`<div class="entry"><b>আপনার মেসেজ:</b><br>${esc(m.message)}<br><span class="hint">${esc(m.createdAt?.toDate?.().toLocaleString("bn-BD")||"")}</span><br><b>অ্যাডমিনের উত্তর:</b><br>${m.reply?esc(m.reply):"এখনো উত্তর দেওয়া হয়নি।"}</div>`).join("")||"এখনো কোনো মেসেজ পাঠানো হয়নি।"});
}
function operatorName(op){return({GP:"গ্রামীণফোন",Banglalink:"বাংলালিংক",Robi:"রবি",Airtel:"এয়ারটেল"})[op]||op}
function offerCard(o){const cls=String(o.operator||"").toLowerCase(),old=originalPrice(o),price=Number(o.price||0);return `<div class="offer ${cls}"><span class="offer-type">${esc(operatorName(o.operator))}</span><div class="offer-content"><strong>${esc(o.name||"ডাটা অফার")}</strong><div class="offer-operator">${esc(o.validity||"")}</div></div><button class="offer-buy" onclick="buyOffer('${esc(o.id)}')">অর্ডার করুন</button><div class="offer-price-area">${old>price?`<span class="offer-old-price">৳${money(old)}</span>`:""}<span class="offer-price">৳${money(price)}</span></div><div class="offer-logo-box"><img src="${operatorLogos[o.operator]||""}" alt=""></div></div>`}
window.renderOffers=()=>{const f=$("filter")?.value||"all",list=offers.filter(o=>f==="all"||o.operator===f);$("offerList").innerHTML=`<div class="offer-list">${list.map(offerCard).join("")||"এই অপারেটরের কোনো অফার নেই।"}</div>`};
function renderHomeOffers(){const list=offers.slice(0,4);$("homeOffers").innerHTML=`<div class="offer-list">${list.map(offerCard).join("")||"এখনো কোনো অফার যোগ করা হয়নি।"}</div>`}
function renderAdminOffers(){if(!$("adminOfferList"))return;$("adminOfferList").innerHTML=offers.map(o=>`<div class="entry"><b>${esc(o.name)}</b> — ${esc(o.operator)}<br>মূল: ৳${money(originalPrice(o))} | অফার: ৳${money(o.price)}<br><button class="red" onclick="removeOffer('${esc(o.id)}')">মুছে ফেলুন</button></div>`).join("")||"কোনো অফার নেই।"}
window.pickOperator=op=>{$("filter").value=op;showPage("offers");renderOffers()};
window.showPage=id=>{document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));$(id).classList.add("active");if(id==="offers")renderOffers();if(id==="admin"&&adminUnlocked)loadAdminData();window.scrollTo({top:0,behavior:"smooth"})};
window.buyOffer=id=>{const phone=$("mobile").value.trim();if(!/^01\d{9}$/.test(phone)){alert("সঠিক ১১ সংখ্যার মোবাইল নম্বর লিখুন।");$("mobile").focus();return}pendingOffer=offers.find(o=>o.id===id);if(!pendingOffer){alert("অফারটি পাওয়া যায়নি।");return}pendingPhone=phone;$("paymentPanel").classList.remove("hidden");$("selectedOfferInfo").innerHTML=`<div class="entry"><b>${esc(pendingOffer.name)}</b><br>অপারেটর: ${esc(operatorName(pendingOffer.operator))}<br>মোবাইল: ${esc(phone)}<br>মূল প্রাইস: ৳${money(originalPrice(pendingOffer))}<br>অফার প্রাইস: <b>৳${money(pendingOffer.price)}</b></div>`;$("paymentDetails").classList.add("hidden");document.querySelectorAll(".pay-option").forEach(x=>x.classList.remove("selected"));selectedPaymentMethod="";$("senderLast4").value="";showPage("orders")};
window.selectPayment=method=>{selectedPaymentMethod=method;document.querySelectorAll(".pay-option").forEach(x=>x.classList.toggle("selected",x.textContent.includes(method)||({"bKash":"bKash","Nagad":"Nagad","Rocket":"Rocket"})[method]&&x.innerText.includes(({"bKash":"bKash","Nagad":"Nagad","Rocket":"Rocket"})[method])));$("receiverNumber").innerText=paymentNumbers[method];$("paymentAmount").innerText="৳"+money(pendingOffer?.price);$("paymentDetails").classList.remove("hidden")};
window.copyReceiver=async()=>{try{await navigator.clipboard.writeText($("receiverNumber").innerText);alert("নম্বর কপি হয়েছে।")}catch{alert("নম্বরটি কপি করা যায়নি।")}};
window.submitPayment=async()=>{if(!uid||!pendingOffer){alert("প্রথমে একটি অফার নির্বাচন করুন।");return}if(!selectedPaymentMethod){alert("পেমেন্ট মাধ্যম নির্বাচন করুন।");return}const last4=$("senderLast4").value.trim();if(!/^\d{4}$/.test(last4)){alert("টাকা পাঠানো নম্বরের শেষ ৪ সংখ্যা লিখুন।");return}
const btn=$("submitPayment");btn.disabled=true;btn.innerText="জমা হচ্ছে...";
const orderData={sessionId:uid,userId:uid,phone:pendingPhone,offer:pendingOffer.name,offerId:pendingOffer.id,operator:pendingOffer.operator,originalPrice:originalPrice(pendingOffer),price:Number(pendingOffer.price),paymentMethod:selectedPaymentMethod,senderLast4:last4,paymentStatus:"যাচাই অপেক্ষমাণ",status:"Pending",createdAt:serverTimestamp()};
try{const orderRef=await addDoc(collection(db,"orders"),orderData);
try{const idToken=await auth.currentUser.getIdToken();fetch(TELEGRAM_WEB_APP_URL,{method:"POST",mode:"no-cors",headers:{"Content-Type":"text/plain;charset=utf-8"},body:JSON.stringify({idToken,order:{orderId:orderRef.id,phone:pendingPhone,offer:pendingOffer.name,operator:pendingOffer.operator,price:Number(pendingOffer.price),paymentMethod:selectedPaymentMethod,senderLast4:last4}})}).catch(err=>console.warn("Telegram notification request failed:",err))}catch(err){console.warn("Could not request Telegram notification:",err)}
alert("আপনার অর্ডার ও পেমেন্ট তথ্য জমা হয়েছে। অ্যাডমিন যাচাই করে অর্ডার সম্পন্ন করবেন।");$("paymentPanel").classList.add("hidden");$("senderLast4").value="";pendingOffer=null;selectedPaymentMethod="";showPage("orders");
}catch(e){console.error(e);alert("অর্ডার জমা হয়নি: "+e.message)}finally{btn.disabled=false;btn.innerText="পেমেন্ট তথ্য জমা দিন"}};
window.sendCustomerMessage=async()=>{const name=$("customerName").value.trim(),phone=$("customerPhone").value.trim(),message=$("customerMessage").value.trim();if(!message){alert("মেসেজ লিখুন।");return}if(phone&&!/^01\d{9}$/.test(phone)){alert("সঠিক মোবাইল নম্বর লিখুন।");return}const btn=document.querySelector('#contact button');btn.disabled=true;try{await addDoc(collection(db,"messages"),{userId:uid,name,phone,message,reply:"",createdAt:serverTimestamp()});$("customerMessage").value="";$("sendStatus").innerText="আপনার মেসেজ পাঠানো হয়েছে।";}catch(e){alert("মেসেজ পাঠানো যায়নি: "+e.message)}finally{btn.disabled=false}};
window.unlockAdmin=()=>{if(!isAdmin){$("pinError").innerText="এই Google অ্যাকাউন্টটি অ্যাডমিন অ্যাকাউন্ট নয়।";return}if($("adminPin").value!==ADMIN_PIN){$("pinError").innerText="ভুল PIN। আবার চেষ্টা করুন।";return}adminUnlocked=true;$("adminGate").classList.add("hidden");$("adminArea").classList.remove("hidden");loadAdminData()};
let adminUnsubs=[];
function loadAdminData(){if(!adminUnlocked||!isAdmin)return;adminUnsubs.forEach(f=>f());adminUnsubs=[];
adminUnsubs.push(onSnapshot(collection(db,"orders"),s=>{const list=s.docs.map(d=>({id:d.id,...d.data()}));list.sort((a,b)=>(b.createdAt?.seconds||0)-(a.createdAt?.seconds||0));$("adminOrders").innerHTML=list.map(o=>`<div class="entry"><b>${esc(o.offer)}</b> <span class="tag ${statusClass(o.status)}">${esc(statusLabel(o.status))}</span><br>কাস্টমার: ${esc(o.phone)}<br>অপারেটর: ${esc(o.operator)}<br>মূল প্রাইস: ৳${money(o.originalPrice??o.price)} | অফার প্রাইস: ৳${money(o.price)}<br>পেমেন্ট: ${esc(o.paymentMethod)} | শেষ ৪ সংখ্যা: ${esc(o.senderLast4)}<br>পেমেন্ট যাচাই: ${esc(o.paymentStatus||"যাচাই অপেক্ষমাণ")}<br><button onclick="setOrderStatus('${esc(o.id)}','Processing')">প্রসেসিং</button> <button onclick="setOrderStatus('${esc(o.id)}','Successful')">সম্পন্ন</button> <button class="red" onclick="setOrderStatus('${esc(o.id)}','Cancelled')">বাতিল</button></div>`).join("")||"কোনো অর্ডার নেই।"},e=>console.error(e)));
adminUnsubs.push(onSnapshot(collection(db,"messages"),s=>{const list=s.docs.map(d=>({id:d.id,...d.data()}));list.sort((a,b)=>(b.createdAt?.seconds||0)-(a.createdAt?.seconds||0));$("adminMessages").innerHTML=list.map(m=>`<div class="entry"><b>${esc(m.name||"কাস্টমার")}</b> (${esc(m.phone||"")})<br>${esc(m.message)}<br><span class="hint">উত্তর: ${esc(m.reply||"এখনো দেওয়া হয়নি")}</span><textarea id="reply-${esc(m.id)}" placeholder="উত্তর লিখুন">${esc(m.reply||"")}</textarea><button onclick="replyMessage('${esc(m.id)}')">উত্তর পাঠান</button></div>`).join("")||"কোনো মেসেজ নেই।"},e=>console.error(e)));
}
window.setOrderStatus=async(id,status)=>{try{await updateDoc(doc(db,"orders",id),{status,updatedAt:serverTimestamp(),...(status==="Successful"?{paymentStatus:"যাচাই সম্পন্ন"}:{})});alert("অর্ডারের অবস্থা আপডেট হয়েছে।")}catch(e){alert("আপডেট করা যায়নি: "+e.message)}};
window.replyMessage=async id=>{const reply=$("reply-"+id).value.trim();if(!reply){alert("উত্তর লিখুন।");return}try{await updateDoc(doc(db,"messages",id),{reply,repliedAt:serverTimestamp()});alert("উত্তর পাঠানো হয়েছে।")}catch(e){alert("উত্তর পাঠানো যায়নি: "+e.message)}};
window.addOffer=async()=>{const operator=$("newOperator").value,name=$("newOfferName").value.trim(),original=Number($("newOfferOriginalPrice").value),price=Number($("newOfferPrice").value),validity=$("newOfferValidity").value.trim();if(!name||!Number.isFinite(price)||price<=0||!Number.isFinite(original)||original<=0){alert("অফারের নাম, সঠিক মূল প্রাইস ও অফার প্রাইস দিন।");return}if(price>original){if(!confirm("অফার প্রাইস মূল প্রাইসের চেয়ে বেশি। তবুও যোগ করবেন?"))return}try{await addDoc(collection(db,"offers"),{operator,name,originalPrice:original,price,validity,createdAt:serverTimestamp()});$("newOfferName").value="";$("newOfferOriginalPrice").value="";$("newOfferPrice").value="";$("newOfferValidity").value="";alert("নতুন অফার যোগ হয়েছে।")}catch(e){alert("অফার যোগ করা যায়নি: "+e.message)}};
window.removeOffer=async id=>{if(!confirm("এই অফারটি মুছে ফেলবেন?"))return;try{await deleteDoc(doc(db,"offers",id))}catch(e){alert("মুছতে সমস্যা হয়েছে: "+e.message)}};
window.saveNotice=async()=>{const text=$("newNotice").value.trim();if(!text){alert("নোটিশ লিখুন।");return}try{await setDoc(doc(db,"settings","notice"),{text,updatedAt:serverTimestamp()},{merge:true});$("newNotice").value="";alert("নোটিশ প্রকাশ হয়েছে।")}catch(e){alert("নোটিশ প্রকাশ করা যায়নি: "+e.message)}};
let deferredPrompt=null;window.addEventListener("beforeinstallprompt",e=>{e.preventDefault();deferredPrompt=e;$("installBtn").style.display="inline-block"});
$("installBtn").addEventListener("click",async()=>{if(!deferredPrompt){alert("ব্রাউজারের মেনু থেকে Add to Home screen নির্বাচন করুন।");return}deferredPrompt.prompt();await deferredPrompt.userChoice;deferredPrompt=null;$("installBtn").style.display="none"});
setTimeout(()=>$("welcomeSplash").classList.add("hide"),3200);
if("serviceWorker" in navigator){window.addEventListener("load",()=>navigator.serviceWorker.register("./sw.js").catch(e=>console.log("Service worker:",e)))}
</script>
</body>
</html>
