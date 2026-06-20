<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>My TP - شاهنشاهی تپورستان</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Segoe UI',Tahoma,sans-serif;background:#05080f;color:#e2e8f0;min-height:100vh}
input,select,textarea{width:100%;padding:11px 14px;border-radius:10px;border:1px solid #1e293b;background:#070b14;color:#e2e8f0;font-size:14px;outline:none;margin-bottom:10px;font-family:inherit}
.btn{display:block;width:100%;padding:12px;border-radius:10px;border:none;background:linear-gradient(90deg,#92400e,#c9a84c);color:#000;font-size:14px;font-weight:700;cursor:pointer;font-family:inherit;margin-bottom:6px}
.btn-green{background:linear-gradient(90deg,#065f46,#059669);color:#fff}
.btn-gold{background:linear-gradient(90deg,#78350f,#d97706);color:#fff}
.btn-dark{background:#0f172a;border:1px solid #1e293b;color:#c9a84c}
.btn-red{background:#4a0404;color:#fca5a5}
.btn-sm{width:auto;padding:5px 12px;font-size:12px;margin-bottom:0}
.card{background:#0c1220;border-radius:14px;padding:18px;border:1px solid #1e293b;margin-bottom:14px}
.hdr{background:#0c1220;padding:12px 16px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #1e293b;position:sticky;top:0;z-index:100}
.tabs{display:flex;background:#080d16;border-bottom:1px solid #1e293b;overflow-x:auto;position:sticky;top:54px;z-index:99}
.tab{padding:11px 14px;border:none;background:transparent;color:#475569;font-size:12px;white-space:nowrap;border-bottom:2px solid transparent;font-family:inherit;cursor:pointer}
.tab.on{background:#0c1e38;color:#c9a84c;border-bottom:2px solid #c9a84c;font-weight:700}
.pg{display:none}.pg.on{display:block}
.row{display:flex;justify-content:space-between;align-items:center;padding:8px 0;border-bottom:1px solid #1e293b}
.toast{position:fixed;bottom:24px;left:50%;transform:translateX(-50%);padding:11px 22px;border-radius:99px;font-weight:700;font-size:13px;display:none;z-index:9999;white-space:nowrap}
</style>
</head>
<body>

<div id="app">
  <!-- LOGIN -->
  <div id="pgLogin" style="min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:20px;background:linear-gradient(160deg,#05080f,#101830)">
    <div style="font-size:56px">👑</div>
    <div style="font-size:24px;font-weight:900;color:#c9a84c;margin:6px 0 4px">شاهنشاهی تپورستان</div>
    <div style="font-size:12px;color:#4b6080;margin-bottom:28px">درگاه رسمی دربار شاهی</div>
    <div style="background:#0c1220;border-radius:20px;padding:28px;width:100%;max-width:320px;border:1px solid #1e293b">
      <div style="font-weight:700;color:#c9a84c;margin-bottom:16px;text-align:center">ورود به سامانه ملی</div>
      <input id="iName" placeholder="اسم شهروند"/>
      <input id="iPass" type="password" placeholder="رمز عبور"/>
      <div id="iErr" style="color:#f87171;font-size:13px;margin-bottom:10px;display:none"></div>
      <button class="btn" onclick="login()">ورود</button>
      <div style="margin-top:10px;font-size:11px;color:#1e293b;text-align:center">برای ثبت‌نام با دربار شاهی تماس بگیرید</div>
    </div>
    <div id="connStatus" style="margin-top:16px;color:#c9a84c;font-size:13px">⏳ در حال اتصال...</div>
  </div>

  <!-- MAIN -->
  <div id="pgMain" style="display:none">
    <div class="hdr">
      <div style="display:flex;align-items:center;gap:10px">
        <span style="font-size:22px">👑</span>
        <div>
          <div style="font-weight:800;font-size:14px;color:#c9a84c">شاهنشاهی تپورستان</div>
          <div id="hdrUser" style="font-size:10px;color:#60a5fa"></div>
        </div>
      </div>
      <button onclick="logout()" style="background:#0f172a;border:1px solid #1e293b;color:#60a5fa;padding:7px 14px;border-radius:99px;font-size:12px;cursor:pointer">خروج</button>
    </div>
    <div class="tabs" id="tabBar"></div>
    <div style="padding:16px;max-width:680px;margin:0 auto">

      <!-- HOME -->
      <div class="pg" id="pgHome">
        <div class="card" style="text-align:center;background:linear-gradient(135deg,#1a1000,#0a0800)">
          <div style="font-size:40px">👑</div>
          <div style="font-size:20px;font-weight:900;color:#c9a84c;margin-top:6px">شاهنشاهی تپورستان</div>
          <div style="font-size:11px;color:#78520a;margin-top:4px">درگاه رسمی • ارز ملی: لبوبو</div>
          <div style="display:flex;justify-content:center;gap:28px;margin-top:16px">
            <div><div id="sUsers" style="font-size:18px;font-weight:800;color:#c9a84c">0</div><div style="font-size:10px;color:#334155">شهروند</div></div>
            <div><div id="sSupply" style="font-size:18px;font-weight:800;color:#c9a84c">0</div><div style="font-size:10px;color:#334155">لبوبو</div></div>
            <div><div id="sGoals" style="font-size:18px;font-weight:800;color:#c9a84c">0</div><div style="font-size:10px;color:#334155">هدف</div></div>
          </div>
        </div>
        <div class="card">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">📢 اطلاعیه‌های دربار</div>
          <div id="listNews"></div>
          <div id="formNews" style="display:none;margin-top:12px">
            <div style="display:flex;gap:8px">
              <input id="inNews" placeholder="متن اطلاعیه..." style="margin-bottom:0;flex:1"/>
              <button class="btn btn-sm" onclick="addNews()" style="width:auto;padding:9px 16px">انتشار</button>
            </div>
          </div>
        </div>
      </div>

      <!-- GOALS -->
      <div class="pg" id="pgGoals">
        <div id="formGoal" class="card" style="display:none">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">🎯 هدف ملی جدید</div>
          <input id="inGTitle" placeholder="عنوان هدف"/>
          <input id="inGDesc" placeholder="توضیح (اختیاری)"/>
          <div style="margin-bottom:10px">
            <div style="display:flex;justify-content:space-between;font-size:13px;color:#94a3b8;margin-bottom:6px">
              <span>پیشرفت اولیه</span><span id="inGProgLbl" style="color:#c9a84c;font-weight:700">0%</span>
            </div>
            <input type="range" id="inGProg" min="0" max="100" value="0" oninput="document.getElementById('inGProgLbl').textContent=this.value+'%'" style="accent-color:#c9a84c;margin-bottom:0"/>
          </div>
          <button class="btn" onclick="addGoal()">افزودن هدف</button>
        </div>
        <div id="listGoals"></div>
      </div>

      <!-- ECONOMY -->
      <div class="pg" id="pgEconomy">
        <div class="card" style="text-align:center;background:linear-gradient(135deg,#1a1000,#0a0800)">
          <div style="font-size:11px;color:#c9a84c;margin-bottom:6px">موجودی شما</div>
          <div id="myBal" style="font-size:48px;font-weight:900;color:#fff">0</div>
          <div style="font-size:14px;color:#c9a84c">لبوبو</div>
          <div id="totalLbl" style="font-size:10px;color:#334155;margin-top:8px"></div>
        </div>
        <div class="card">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">💸 انتقال لبوبو</div>
          <select id="inTTo"><option value="">گیرنده رو انتخاب کن</option></select>
          <input type="number" id="inTAmt" placeholder="مقدار لبوبو"/>
          <button class="btn" onclick="doTransfer()">ارسال</button>
        </div>
      </div>

      <!-- HISTORY -->
      <div class="pg" id="pgHistory">
        <div id="formHistory" class="card" style="display:none">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">📜 رویداد تاریخی جدید</div>
          <input id="inHTitle" placeholder="عنوان رویداد"/>
          <textarea id="inHText" placeholder="توضیحات..." style="min-height:80px;resize:vertical"></textarea>
          <input type="file" id="inHImg" accept="image/*" onchange="pickImg()" style="display:none"/>
          <button class="btn btn-dark" id="btnImg" onclick="document.getElementById('inHImg').click()">📷 آپلود عکس (اختیاری)</button>
          <button class="btn" onclick="addHistory()">افزودن</button>
        </div>
        <div id="listHistory"></div>
      </div>

      <!-- TV -->
      <div class="pg" id="pgTv">
        <div id="formTv" class="card" style="display:none">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">📺 افزودن ویدیو</div>
          <input id="inTvTitle" placeholder="عنوان ویدیو"/>
          <input id="inTvUrl" placeholder="لینک یوتیوب یا آپارات"/>
          <button class="btn" onclick="addTv()">افزودن</button>
        </div>
        <div id="listTv"></div>
      </div>

      <!-- CITIZENS -->
      <div class="pg" id="pgCitizens"><div id="listCitizens"></div></div>

      <!-- PROFILE -->
      <div class="pg" id="pgProfile">
        <div id="myCard" class="card" style="text-align:center;background:linear-gradient(135deg,#1a1000,#0a0800)"></div>
        <div class="card">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">✏️ تغییر اطلاعات</div>
          <input id="inEName" placeholder="اسم جدید"/>
          <input id="inEPass" type="password" placeholder="رمز جدید (خالی = بدون تغییر)"/>
          <button class="btn" onclick="editProfile()">ذخیره</button>
        </div>
      </div>

      <!-- ADMIN -->
      <div class="pg" id="pgAdmin">
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px">
          <div class="card" style="text-align:center;margin-bottom:0"><div style="font-size:22px">👥</div><div id="aUsers" style="font-weight:800;color:#c9a84c;font-size:18px;margin-top:4px">0</div><div style="font-size:10px;color:#334155">جمعیت</div></div>
          <div class="card" style="text-align:center;margin-bottom:0"><div style="font-size:22px">💰</div><div id="aSupply" style="font-weight:800;color:#c9a84c;font-size:18px;margin-top:4px">0</div><div style="font-size:10px;color:#334155">کل لبوبو</div></div>
        </div>
        <div class="card" style="border-color:#064e3b">
          <div style="font-weight:700;color:#4ade80;margin-bottom:12px">🖨️ چاپ لبوبو</div>
          <select id="inMintT"><option value="">انتخاب شهروند</option></select>
          <input type="number" id="inMintA" placeholder="مقدار"/>
          <button class="btn btn-green" onclick="doMint()">چاپ و واریز</button>
        </div>
        <div class="card">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">➕ افزودن شهروند</div>
          <input id="inCName" placeholder="اسم"/>
          <input id="inCPass" placeholder="رمز عبور"/>
          <select id="inCRole"><option value="citizen">شهروند عادی</option><option value="admin">ادمین</option></select>
          <button class="btn" onclick="addCitizen()" style="margin-top:4px">افزودن</button>
        </div>
        <div class="card" style="border-color:#1a1000">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">🏅 اهدای مدال</div>
          <select id="inMedT"><option value="">انتخاب شهروند</option></select>
          <select id="inMedId"><option value="founder">🏅 بنیان‌گذار</option><option value="hero">⭐ قهرمان ملی</option><option value="trader">💼 بازرگان برتر</option><option value="loyal">🎖️ وفادار</option></select>
          <button class="btn btn-gold" onclick="giveMedal()" style="margin-top:4px">اهدای مدال</button>
        </div>
        <div class="card" style="border-color:#2d0000">
          <div style="font-weight:700;color:#f87171;margin-bottom:12px">🚫 حذف شهروند</div>
          <div id="listRemove"></div>
        </div>
        <div class="card">
          <div style="font-weight:700;color:#c9a84c;margin-bottom:12px">📋 تاریخچه</div>
          <div id="listLogs"></div>
        </div>
      </div>

    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>
<script>
// ── Firebase ──
firebase.initializeApp({
  apiKey:"AIzaSyDXwpKI5Ek3S0loAz98HNaFRjb1E_98_y8",
  authDomain:"my-tapuristan.firebaseapp.com",
  databaseURL:"https://my-tapuristan-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId:"my-tapuristan",
  storageBucket:"my-tapuristan.firebasestorage.app",
  messagingSenderId:"414861398153",
  appId:"1:414861398153:web:b3d6a319bfbcbb1fa5f658"
});
var db = firebase.database();

// ── State ──
var CU = null; // current user
var AU = {}, AN = {}, AH = {}, ATV = {}, AG = {}, AL = {};
var imgData = null;

var MEDALS = {
  founder:{id:"founder",label:"بنیان‌گذار",icon:"🏅"},
  hero:{id:"hero",label:"قهرمان ملی",icon:"⭐"},
  trader:{id:"trader",label:"بازرگان برتر",icon:"💼"},
  loyal:{id:"loyal",label:"وفادار",icon:"🎖️"}
};

// ── Helpers ──
function pd(){var n=new Date();return (n.getFullYear()-579)+"/"+(n.getMonth()+1)+"/"+n.getDate();}
function em(url){
  try{
    if(url.indexOf("youtu.be/")>-1) return "https://www.youtube.com/embed/"+url.split("youtu.be/")[1].split("?")[0];
    if(url.indexOf("youtube.com/watch")>-1) return "https://www.youtube.com/embed/"+(new URL(url)).searchParams.get("v");
    if(url.indexOf("aparat.com/v/")>-1) return "https://www.aparat.com/video/video/embed/videohash/"+url.split("aparat.com/v/")[1].split("/")[0]+"/vt/frame";
  }catch(e){}
  return url;
}
function toast(msg,ok){
  var t=document.getElementById("toast");
  t.textContent=msg; t.style.display="block";
  t.style.background=ok===false?"#450a0a":"#052e16";
  t.style.color=ok===false?"#fca5a5":"#4ade80";
  t.style.border=ok===false?"1px solid #7f1d1d":"1px solid #166534";
  setTimeout(function(){t.style.display="none";},2500);
}
function log(text){db.ref("logs").push({text:text,date:pd()});}
function g(id){return document.getElementById(id);}

// ── Seed ──
db.ref("users").once("value",function(s){
  g("connStatus").style.display="none";
  if(!s.val()){
    db.ref("users").set({
      shah:{id:"shah",name:"شاه تپور",password:"shah123",role:"admin",balance:5000,medals:[]},
      vazir:{id:"vazir",name:"وزیر اعظم",password:"vazir123",role:"admin",balance:2000,medals:[]},
      c1:{id:"c1",name:"شهروند اول",password:"1234",role:"citizen",balance:500,medals:[]}
    });
    db.ref("news").push({text:"به درگاه رسمی شاهنشاهی تپورستان خوش آمدید! 🌿",author:"دربار شاهی",date:pd()});
    db.ref("history").push({title:"تأسیس شاهنشاهی تپورستان",text:"در روز اول، تپورستان با اراده شاه تپور پایه‌گذاری شد.",image:"",date:pd()});
    db.ref("goals").push({title:"گسترش مرزهای تپورستان",desc:"افزایش جمعیت به ۲۰ شهروند",progress:15,date:pd()});
    db.ref("logs").push({text:"شاهنشاهی تپورستان تأسیس شد 👑",date:pd()});
  }
});

// ── Listeners ──
db.ref("users").on("value",function(s){AU=s.val()||{};if(CU)render();});
db.ref("news").on("value",function(s){AN=s.val()||{};if(CU)rNews();});
db.ref("history").on("value",function(s){AH=s.val()||{};if(CU)rHistory();});
db.ref("tv").on("value",function(s){ATV=s.val()||{};if(CU)rTv();});
db.ref("goals").on("value",function(s){AG=s.val()||{};if(CU)rGoals();});
db.ref("logs").on("value",function(s){AL=s.val()||{};if(CU)rLogs();});

// ── Auth ──
function login(){
  var name=g("iName").value.trim(), pass=g("iPass").value;
  var u=null;
  Object.values(AU).forEach(function(x){if(x.name===name&&x.password===pass)u=x;});
  if(!u){g("iErr").textContent="اسم یا رمز اشتباهه!";g("iErr").style.display="block";return;}
  g("iErr").style.display="none";
  CU=u;
  g("pgLogin").style.display="none";
  g("pgMain").style.display="block";
  g("hdrUser").textContent=(u.role==="admin"?"👑 ":"🧑 ")+u.name;
  g("inEName").value=u.name;
  buildTabs(); render(); showTab("pgHome");
}
function logout(){
  CU=null;
  g("pgLogin").style.display="flex";
  g("pgMain").style.display="none";
  g("iName").value=""; g("iPass").value="";
}
g("iPass").addEventListener("keydown",function(e){if(e.key==="Enter")login();});
g("iName").addEventListener("keydown",function(e){if(e.key==="Enter")login();});

// ── Tabs ──
function buildTabs(){
  var tabs=[
    {k:"pgHome",l:"🏛️ خانه"},{k:"pgGoals",l:"🎯 اهداف"},{k:"pgEconomy",l:"💰 اقتصاد"},
    {k:"pgHistory",l:"📜 تاریخ"},{k:"pgTv",l:"📺 تلویزیون"},{k:"pgCitizens",l:"👥 شهروندان"},
    {k:"pgProfile",l:"⚙️ پروفایل"}
  ];
  if(CU.role==="admin") tabs.push({k:"pgAdmin",l:"👑 ادمین"});
  g("tabBar").innerHTML=tabs.map(function(t){
    return '<button class="tab" id="tab-'+t.k+'" onclick="showTab(\''+t.k+'\')">'+t.l+'</button>';
  }).join("");
}
function showTab(k){
  document.querySelectorAll(".tab").forEach(function(t){t.classList.remove("on");});
  document.querySelectorAll(".pg").forEach(function(p){p.classList.remove("on");});
  var tb=g("tab-"+k), pg=g(k);
  if(tb)tb.classList.add("on");
  if(pg)pg.classList.add("on");
}

// ── Render ──
function render(){
  var users=Object.values(AU);
  var supply=users.reduce(function(s,u){return s+(u.balance||0);},0);
  var me=AU[CU.id];
  g("sUsers").textContent=users.length;
  g("sSupply").textContent=supply.toLocaleString();
  g("sGoals").textContent=Object.keys(AG).length;
  g("myBal").textContent=(me?me.balance:0).toLocaleString();
  g("totalLbl").textContent="کل در گردش: "+supply.toLocaleString()+" لبوبو";
  g("aUsers").textContent=users.length+" نفر";
  g("aSupply").textContent=supply.toLocaleString();
  var isA=CU.role==="admin";
  ["formNews","formGoal","formHistory","formTv"].forEach(function(id){
    var el=g(id); if(el)el.style.display=isA?"block":"none";
  });
  var sel=g("inTTo");
  sel.innerHTML='<option value="">گیرنده رو انتخاب کن</option>';
  users.filter(function(u){return u.id!==CU.id;}).forEach(function(u){
    sel.innerHTML+='<option value="'+u.id+'">'+u.name+'</option>';
  });
  var mt=g("inMintT"), md=g("inMedT");
  mt.innerHTML='<option value="">انتخاب شهروند</option>';
  md.innerHTML='<option value="">انتخاب شهروند</option>';
  users.forEach(function(u){
    mt.innerHTML+='<option value="'+u.id+'">'+u.name+' — '+(u.balance||0)+' لبوبو</option>';
    md.innerHTML+='<option value="'+u.id+'">'+u.name+'</option>';
  });
  rNews(); rGoals(); rHistory(); rTv(); rCitizens(); rProfile(); rLogs();
}

function rNews(){
  g("listNews").innerHTML=Object.entries(AN).reverse().map(function(e){
    var n=e[1];
    return '<div style="padding:10px 0;border-bottom:1px solid #1e293b"><div style="font-size:14px">'+n.text+'</div><div style="font-size:10px;color:#334155;margin-top:4px">'+n.author+' • '+n.date+'</div></div>';
  }).join("");
}

function rGoals(){
  var isA=CU.role==="admin";
  var html=Object.entries(AG).map(function(e){
    var k=e[0], g2=e[1];
    var done=g2.progress==100;
    return '<div class="card" style="border-color:'+(done?"#065f46":"#1e293b")+'">'
      +'<div style="display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:10px">'
      +'<div style="flex:1"><div style="font-weight:700;font-size:15px;color:'+(done?"#4ade80":"#e2e8f0")+'">'+(done?"✅ ":"🎯 ")+g2.title+'</div>'+(g2.desc?'<div style="font-size:12px;color:#475569;margin-top:4px">'+g2.desc+'</div>':'')+'</div>'
      +'<div style="font-size:18px;font-weight:900;color:'+(done?"#4ade80":"#c9a84c")+';margin-right:12px">'+g2.progress+'%</div></div>'
      +'<div style="background:#1e293b;border-radius:99px;height:8px"><div style="width:'+g2.progress+'%;height:8px;border-radius:99px;background:'+(done?"linear-gradient(90deg,#059669,#4ade80)":"linear-gradient(90deg,#92400e,#c9a84c)")+';transition:width 0.4s"></div></div>'
      +(isA?'<div style="display:flex;gap:8px;margin-top:10px;align-items:center">'
        +'<input type="range" min="0" max="100" value="'+g2.progress+'" id="rng-'+k+'" oninput="document.getElementById(\'lbl-'+k+'\').textContent=this.value+\'%\'" style="flex:1;accent-color:#c9a84c;margin-bottom:0"/>'
        +'<span id="lbl-'+k+'" style="color:#c9a84c;font-weight:700;min-width:36px">'+g2.progress+'%</span>'
        +'<button onclick="updGoal(\''+k+'\')" style="background:#065f46;border:none;color:#4ade80;padding:5px 10px;border
