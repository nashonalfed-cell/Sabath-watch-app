<!DOCTYPE html>
<html lang="sw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Saa ya Sabato</title>
<style>
:root{
  --bg:#0b1522; --panel:#12202f; --line:#ffffff1f;
  --ink:#f1ead9; --muted:#9fb0c3; --gold:#e3b45c; --gold-ink:#1a1204;
  --sage:#7fb5a0; --seg:#17283b; --seg-now:#25405a; --face:#0e1b2a;
  color-scheme: dark;
}
@media (prefers-color-scheme: light){
  :root{
    --bg:#f6f1e6; --panel:#fffdf7; --line:#1b24301f;
    --ink:#1b2430; --muted:#5d6b7a; --gold:#a8741a; --gold-ink:#fff8e8;
    --sage:#2f7a62; --seg:#e6dfcd; --seg-now:#d3c8ae; --face:#fffaf0;
    color-scheme: light;
  }
}
*{box-sizing:border-box;margin:0}
body{background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  line-height:1.5;padding:22px 16px 48px}
main{max-width:460px;margin:0 auto;display:flex;flex-direction:column;gap:26px}
h1,h2{font-family:Georgia,"Palatino Linotype",serif;font-weight:500}
h1{font-size:clamp(30px,8vw,40px);text-align:center;letter-spacing:.01em}
.tag{text-align:center;color:var(--muted);margin-top:2px}
h2{font-size:22px;padding-left:12px;border-left:3px solid var(--gold);margin-bottom:12px}
.dial{width:min(94vw,360px);margin:0 auto;display:block}
.dial text{font-family:Georgia,serif}
.cd{font-variant-numeric:tabular-nums}
.where{display:flex;gap:10px;flex-wrap:wrap;align-items:center;justify-content:center}
select,button,input[type=text]{font:inherit;color:var(--ink);background:var(--panel);
  border:1px solid var(--line);border-radius:10px;min-height:44px;padding:8px 12px}
button{cursor:pointer}
button.pri{background:var(--gold);color:var(--gold-ink);border-color:transparent;font-weight:600}
button:focus-visible,select:focus-visible,input:focus-visible{outline:2px solid var(--gold);outline-offset:2px}
.sun{display:grid;grid-template-columns:1fr auto;gap:4px 12px;max-width:340px;margin:0 auto;font-size:17px}
.sun dt{color:var(--muted)} .sun dd{font-variant-numeric:tabular-nums;text-align:right}
.note{font-size:14px;color:var(--muted);text-align:center}
ul.clean{list-style:none;padding:0;display:flex;flex-direction:column;gap:10px}
ul.clean li{padding-left:22px;position:relative}
ul.clean li::before{content:"";position:absolute;left:2px;top:.62em;width:8px;height:8px;border-radius:50%;background:var(--sage)}
.verse{margin-top:16px;padding:14px 16px;background:var(--panel);border-radius:12px;border:1px solid var(--line)}
.verse b{font-family:Georgia,serif;font-size:18px;color:var(--gold)}
.read{font-family:Georgia,serif;font-size:26px;margin:6px 0 2px}
.meta{color:var(--muted);font-size:15px}
.row{display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-top:12px}
.row .grow{flex:1;min-width:150px}
.bar{height:8px;background:var(--seg);border-radius:6px;overflow:hidden;margin-top:14px}
.bar i{display:block;height:100%;background:var(--sage);border-radius:6px}
.days{display:flex;flex-direction:column;gap:8px;margin-top:12px}
.day{display:flex;align-items:center;gap:12px;min-height:48px;padding:6px 12px;border-radius:10px;
  background:var(--panel);border:1px solid var(--line);cursor:pointer;text-align:left;width:100%}
.day[aria-pressed="true"]{border-color:var(--sage)}
.day.now{border-color:var(--gold)}
.box{width:24px;height:24px;border-radius:7px;border:2px solid var(--muted);flex:none;display:grid;place-items:center;font-size:15px;line-height:1}
.day[aria-pressed="true"] .box{background:var(--sage);border-color:var(--sage);color:#06150f}
.day small{display:block;color:var(--muted);font-size:13px}
input[type=text]{width:100%;margin-top:4px}
label.l{font-size:15px;color:var(--muted)}
.sabato .seg-sab{filter:drop-shadow(0 0 5px var(--gold))}
</style>
</head>
<body>
<main>
  <header>
    <h1>Saa ya Sabato</h1>
    <p class="tag" id="today"></p>
  </header>

  <div>
    <svg class="dial" id="dial" viewBox="0 0 300 300" role="img" aria-label="Saa ya wiki inayoonyesha muda uliobaki hadi Sabato au kuisha kwake">
      <circle cx="150" cy="150" r="92" fill="var(--face)"/>
      <circle cx="150" cy="150" r="98" fill="none" stroke="var(--line)" stroke-width="1"/>
      <g id="segs"></g>
      <path id="sab" fill="none" stroke="var(--gold)" stroke-width="7" stroke-linecap="round"/>
      <g id="mark"><circle cx="150" cy="52" r="7" fill="var(--ink)" stroke="var(--gold)" stroke-width="3"/></g>
      <text id="t1" x="150" y="122" text-anchor="middle" font-size="20" fill="var(--gold)"></text>
      <text id="t2" x="150" y="150" text-anchor="middle" font-size="12" fill="var(--muted)" style="font-family:system-ui,sans-serif"></text>
      <text id="t3" class="cd" x="150" y="182" text-anchor="middle" font-size="27" fill="var(--ink)"></text>
      <text id="t4" x="150" y="204" text-anchor="middle" font-size="11" fill="var(--muted)" style="font-family:system-ui,sans-serif"></text>
    </svg>
  </div>

  <div>
    <div class="where">
      <label class="l" for="city">Mahali</label>
      <select id="city"></select>
      <button id="gps" type="button">Tumia eneo langu</button>
    </div>
    <dl class="sun" style="margin-top:14px">
      <dt>Jua linazama Ijumaa</dt><dd id="sunFri">-</dd>
      <dt>Jua linazama Jumamosi</dt><dd id="sunSat">-</dd>
    </dl>
    <p class="note" id="locnote" style="margin-top:8px">Saa zinafuata saa ya simu yako. Muda wa jua ni makadirio, linganisha na kalenda ya kanisa lako.</p>
  </div>

  <section id="remind"></section>
  <section id="bible"></section>
  <section id="lesson"></section>
  <p class="note" id="savenote"></p>
</main>

<script>
const $=id=>document.getElementById(id);
const DAYS=["Jumapili","Jumatatu","Jumanne","Jumatano","Alhamisi","Ijumaa","Jumamosi"];
const ABB=["Jpi","Jtt","Jnn","Jtn","Alh","Ijm","Jms"];
const MONTHS=["Januari","Februari","Machi","Aprili","Mei","Juni","Julai","Agosti","Septemba","Oktoba","Novemba","Desemba"];
const CITIES={
  dar:["Dar es Salaam",-6.79,39.27], dod:["Dodoma",-6.17,35.74], mwz:["Mwanza",-2.52,32.90],
  aru:["Arusha",-3.37,36.68], mby:["Mbeya",-8.91,33.46], zan:["Zanzibar",-6.16,39.19],
  nbo:["Nairobi",-1.29,36.82], kla:["Kampala",0.35,32.58], kgl:["Kigali",-1.94,30.06], lsk:["Lusaka",-15.39,28.32]
};
const BOOKS=[["Mwanzo",50],["Kutoka",40],["Walawi",27],["Hesabu",36],["Kumbukumbu la Torati",34],["Yoshua",24],["Waamuzi",21],["Ruthu",4],["1 Samweli",31],["2 Samweli",24],["1 Wafalme",22],["2 Wafalme",25],["1 Mambo ya Nyakati",29],["2 Mambo ya Nyakati",36],["Ezra",10],["Nehemia",13],["Esta",10],["Ayubu",42],["Zaburi",150],["Mithali",31],["Mhubiri",12],["Wimbo Ulio Bora",8],["Isaya",66],["Yeremia",52],["Maombolezo",5],["Ezekieli",48],["Danieli",12],["Hosea",14],["Yoeli",3],["Amosi",9],["Obadia",1],["Yona",4],["Mika",7],["Nahumu",3],["Habakuki",3],["Sefania",3],["Hagai",2],["Zekaria",14],["Malaki",4],["Mathayo",28],["Marko",16],["Luka",24],["Yohana",21],["Matendo",28],["Warumi",16],["1 Wakorintho",16],["2 Wakorintho",13],["Wagalatia",6],["Waefeso",6],["Wafilipi",4],["Wakolosai",4],["1 Wathesalonike",5],["2 Wathesalonike",3],["1 Timotheo",6],["2 Timotheo",4],["Tito",3],["Filemoni",1],["Waebrania",13],["Yakobo",5],["1 Petro",5],["2 Petro",3],["1 Yohana",5],["2 Yohana",1],["3 Yohana",1],["Yuda",1],["Ufunuo",22]];
const FLAT=[]; BOOKS.forEach(([n,c])=>{for(let i=1;i<=c;i++)FLAT.push([n,i])});
const TOTAL=FLAT.length;
const VERSES=[
  ["Kutoka 20:8-11","Ikumbuke siku ya Sabato uitakase; siku ya saba ni pumziko kwa Bwana."],
  ["Isaya 58:13-14","Ukiiita Sabato furaha, utajifurahisha katika Bwana."],
  ["Marko 2:27-28","Sabato ilifanywa kwa ajili ya mwanadamu."],
  ["Mwanzo 2:2-3","Mungu aliipumzikia siku ya saba, akaibariki na kuitakasa."],
  ["Waebrania 4:9","Imesalia raha ya Sabato kwa watu wa Mungu."],
  ["Ezekieli 20:12","Sabato ni ishara kati ya Bwana na watu wake."],
  ["Walawi 23:3","Siku ya saba ni Sabato ya kupumzika, kusanyiko takatifu."]
];

/* ---------- state & storage ---------- */
const pad=n=>String(n).padStart(2,"0");
const ymd=d=>`${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;
const fromYmd=s=>{const [y,m,d]=s.split("-").map(Number);return new Date(y,m-1,d)};
let st={city:"dar",lat:CITIES.dar[1],lon:CITIES.dar[2],planStart:ymd(new Date()),read:{},lessons:{},titles:{}};
let canSave=true, viewDay=null, restartArmed=false;

async function load(){
  if(!window.storage){return}
  try{
    const r=await window.storage.get("sabato-state");
    st=Object.assign(st,JSON.parse(r.value));
  }catch(e){
    if(e&&e.code==="read_failed"){canSave=false;$("savenote").textContent="Data iliyohifadhiwa haikusomeka; mabadiliko hayatahifadhiwa kwenye ukurasa huu."}
  }
}
async function save(){
  if(!canSave||!window.storage)return;
  try{const r=await window.storage.set("sabato-state",JSON.stringify(st)); if(!r)console.error("save failed")}
  catch(e){console.error("Storage error",e)}
}

/* ---------- sunset (NOAA/Almanac algorithm) ---------- */
function sunsetMs(date,lat,lon){
  const y=date.getFullYear(),m=date.getMonth(),d=date.getDate();
  const N=Math.floor((Date.UTC(y,m,d)-Date.UTC(y,0,0))/864e5);
  const rad=Math.PI/180,deg=180/Math.PI,lngH=lon/15,t=N+((18-lngH)/24);
  const M=0.9856*t-3.289;
  let L=M+1.916*Math.sin(M*rad)+0.020*Math.sin(2*M*rad)+282.634; L=((L%360)+360)%360;
  let RA=deg*Math.atan(0.91764*Math.tan(L*rad)); RA=((RA%360)+360)%360;
  RA+=Math.floor(L/90)*90-Math.floor(RA/90)*90; RA/=15;
  const sinDec=0.39782*Math.sin(L*rad),cosDec=Math.cos(Math.asin(sinDec));
  let cosH=(Math.cos(90.833*rad)-sinDec*Math.sin(lat*rad))/(cosDec*Math.cos(lat*rad));
  cosH=Math.max(-1,Math.min(1,cosH));
  const H=deg*Math.acos(cosH)/15;
  const T=H+RA-0.06571*t-6.622;
  const UT=(((T-lngH)%24)+24)%24;
  let ms=Date.UTC(y,m,d)+UT*36e5;
  const noon=new Date(y,m,d,12).getTime();
  while(ms-noon>12*36e5)ms-=864e5;
  while(ms-noon<-12*36e5)ms+=864e5;
  return ms;
}
const fmtT=ms=>{const d=new Date(ms);return `${pad(d.getHours())}:${pad(d.getMinutes())}`};

/* ---------- dial ---------- */
const NS="http://www.w3.org/2000/svg";
const pt=(r,a)=>[150+r*Math.sin(a*Math.PI/180),150-r*Math.cos(a*Math.PI/180)];
const arc=(r,a0,a1)=>{const p=pt(r,a0),q=pt(r,a1);return `M${p[0].toFixed(2)} ${p[1].toFixed(2)} A${r} ${r} 0 ${(a1-a0)>180?1:0} 1 ${q[0].toFixed(2)} ${q[1].toFixed(2)}`};
const segEls=[];
(function buildSegs(){
  const g=$("segs");
  for(let k=0;k<7;k++){
    const a0=k*360/7+1.2,a1=(k+1)*360/7-1.2;
    const p=document.createElementNS(NS,"path");
    p.setAttribute("d",arc(119,a0,a1));p.setAttribute("fill","none");p.setAttribute("stroke-width","24");
    p.setAttribute("stroke","var(--seg)");g.appendChild(p);segEls.push(p);
    const [x,y]=pt(119,(a0+a1)/2);
    const t=document.createElementNS(NS,"text");
    t.setAttribute("x",x);t.setAttribute("y",y);t.setAttribute("text-anchor","middle");
    t.setAttribute("dominant-baseline","central");t.setAttribute("font-size","10");
    t.setAttribute("fill",k===6?"var(--gold)":"var(--muted)");t.textContent=ABB[k];g.appendChild(t);
  }
})();

function weekInfo(now){
  const y=now.getFullYear(),m=now.getMonth(),d=now.getDate(),w=now.getDay();
  const day=k=>new Date(y,m,d-w+k);
  const base=day(0).getTime();
  const fs=sunsetMs(day(5),st.lat,st.lon), ss=sunsetMs(day(6),st.lat,st.lon);
  return {base,day,fs,ss,w,weekKey:ymd(day(0))};
}
function status(now,wi){
  const t=now.getTime();
  if(t>=wi.fs&&t<wi.ss)return {k:"sabato",target:wi.ss};
  if(t<wi.fs)return {k:t>=wi.day(5).getTime()?"maandalizi":"wiki",target:wi.fs};
  return {k:"wiki",ended:t-wi.ss<3*36e5,target:sunsetMs(wi.day(12),st.lat,st.lon)};
}
function fmtLeft(ms){
  ms=Math.max(0,ms);const s=Math.floor(ms/1000),d=Math.floor(s/86400),h=Math.floor(s%86400/3600),m=Math.floor(s%3600/60),sec=s%60;
  return (d>0?`${d}s `:"")+`${pad(h)}:${pad(m)}:${pad(sec)}`;
}
let lastKey="";
function tick(){
  const now=new Date(),wi=weekInfo(now),S=status(now,wi),t=now.getTime(),W=7*864e5;
  const ang=(t-wi.base)/W*360;
  $("mark").setAttribute("transform",`rotate(${ang.toFixed(2)} 150 150)`);
  $("sab").setAttribute("d",arc(98,(wi.fs-wi.base)/W*360,(wi.ss-wi.base)/W*360));
  segEls.forEach((p,i)=>p.setAttribute("stroke",i===wi.w?"var(--seg-now)":"var(--seg)"));
  $("sab").classList.toggle("seg-sab",S.k==="sabato");
  const T={
    sabato:["Sabato njema","Inaisha baada ya"],
    maandalizi:["Maandalizi","Sabato inaanza baada ya"],
    wiki:[S.ended?"Sabato imeisha":"Wiki ya kazi","Sabato ijayo baada ya"]
  }[S.k];
  $("t1").textContent=T[0];$("t2").textContent=T[1];
  $("t3").textContent=fmtLeft(S.target-t);
  $("t4").textContent="saa : dakika : sekunde";
  $("sunFri").textContent=fmtT(wi.fs);$("sunSat").textContent=fmtT(wi.ss);
  $("today").textContent=`${DAYS[wi.w]}, ${now.getDate()} ${MONTHS[now.getMonth()]} ${now.getFullYear()}`;
  const key=S.k+(S.ended?"e":"")+ymd(now);
  if(key!==lastKey){lastKey=key;renderAll()}
}

/* ---------- bible plan ---------- */
function reading(day){
  if(day<1||day>365)return null;
  const s=Math.floor((day-1)*TOTAL/365),e=Math.floor(day*TOTAL/365)-1;
  const groups=[];
  for(let i=s;i<=e;i++){
    const [b,c]=FLAT[i],g=groups[groups.length-1];
    if(g&&g.b===b)g.e=c;else groups.push({b,s:c,e:c});
  }
  return groups.map(g=>g.s===g.e?`${g.b} ${g.s}`:`${g.b} ${g.s}–${g.e}`).join("; ");
}
function planDay(){
  const a=fromYmd(st.planStart),n=new Date(),b=new Date(n.getFullYear(),n.getMonth(),n.getDate());
  return Math.round((b-a)/864e5)+1;
}
const doneCount=()=>Object.keys(st.read).filter(k=>st.read[k]).length;

function renderBible(){
  const tdy=Math.max(1,planDay());
  if(viewDay===null)viewDay=Math.min(tdy,365);
  const r=reading(viewDay),isDone=!!st.read[viewDay];
  let missed=0;for(let d=1;d<Math.min(tdy,366);d++)if(!st.read[d])missed++;
  const badge=viewDay===tdy?"Leo":viewDay<tdy?"Imepita":"Inayokuja";
  $("bible").innerHTML=`
    <h2>Mpango wa Biblia</h2>
    <p class="meta">Siku ${viewDay} kati ya 365 · ${badge}</p>
    <p class="read">${r}</p>
    <p class="meta">Sura 3 hadi 4 kila siku, Biblia nzima kwa mwaka mmoja.</p>
    <div class="row">
      <button type="button" data-act="prev" aria-label="Siku iliyotangulia">‹</button>
      <button type="button" class="pri grow" data-act="read">${isDone?"Nimesoma ✓ (bonyeza kutengua)":"Nimesoma sura hizi"}</button>
      <button type="button" data-act="next" aria-label="Siku inayofuata">›</button>
    </div>
    <div class="bar" role="progressbar" aria-valuemin="0" aria-valuemax="365" aria-valuenow="${doneCount()}"><i style="width:${doneCount()/365*100}%"></i></div>
    <p class="meta" style="margin-top:6px">Umesoma siku ${doneCount()} kati ya 365.${missed?` Umebaki nyuma siku ${missed}.`:""}</p>
    <div class="row">
      ${missed?`<button type="button" data-act="missed">Nenda kwenye siku ambayo haijasomwa</button>`:""}
      <button type="button" data-act="restart">${restartArmed?"Bonyeza tena kuthibitisha":"Anza mpango upya leo"}</button>
    </div>`;
}

/* ---------- lesson ---------- */
function renderLesson(){
  const now=new Date(),wi=weekInfo(now),arr=st.lessons[wi.weekKey]||Array(7).fill(false),n=arr.filter(Boolean).length;
  $("lesson").innerHTML=`
    <h2>Lesson ya Shule ya Sabato</h2>
    <label class="l" for="ltitle">Kichwa cha somo la wiki hii</label>
    <input type="text" id="ltitle" placeholder="Andika kichwa cha somo" value="${(st.titles[wi.weekKey]||"").replace(/"/g,"&quot;")}">
    <div class="days">
      ${DAYS.map((d,i)=>`
        <button type="button" class="day${i===wi.w?" now":""}" data-act="lday" data-i="${i}" aria-pressed="${!!arr[i]}">
          <span class="box">${arr[i]?"✓":""}</span>
          <span>${d}${i===wi.w?" (leo)":""}<small>${i===6?"Darasa la Shule ya Sabato na majadiliano":"Soma lesson ya siku hii"}</small></span>
        </button>`).join("")}
    </div>
    <p class="meta" style="margin-top:10px">Umekamilisha ${n} kati ya 7 wiki hii.</p>`;
}

/* ---------- reminders ---------- */
function renderRemind(){
  const now=new Date(),wi=weekInfo(now),S=status(now,wi),tdy=Math.max(1,planDay()),r=reading(tdy);
  let title,items;
  if(S.k==="sabato"){
    title="Sabato njema, pumzika kwa Bwana";
    items=["Pumzika kutoka kazi na biashara za kawaida.","Nenda ibadani na Shule ya Sabato.","Soma Biblia kwa mpango"+(r?`: ${r}.`:"."),"Tafakari lesson ya wiki na shiriki na familia.","Watembelee na kuwafariji wagonjwa na wapweke."];
  }else if(S.k==="maandalizi"){
    title="Ijumaa: ni siku ya maandalizi";
    items=["Maliza kazi za wiki na upike chakula cha Sabato mapema.","Safisha nyumba na uandae nguo za ibada.","Soma lesson ya Ijumaa"+(r?` na sura za leo: ${r}.`:"."),`Jua linazama saa ${fmtT(wi.fs)}. Kusanyikeni kama familia kuukaribisha Sabato kwa sala na wimbo.`];
  }else if(S.ended){
    title="Sabato imeisha";
    items=["Mshukuru Mungu kwa pumziko alilotupa.","Anza wiki mpya: lesson mpya inaanza Jumapili."];
  }else{
    title=`Leo ni ${DAYS[wi.w]}`;
    items=["Soma lesson ya leo ya Shule ya Sabato."]
    ;if(r)items.push(`Soma sura za leo kwenye mpango wa Biblia: ${r}.`);
    items.push(`Sabato inaanza Ijumaa jua likizama saa ${fmtT(wi.fs)}.`);
  }
  const v=VERSES[Math.floor(wi.base/864e5/7)%7];
  $("remind").innerHTML=`<h2>Kumbusho</h2><p class="read" style="font-size:21px;margin:0 0 10px">${title}</p>
    <ul class="clean">${items.map(i=>`<li>${i}</li>`).join("")}</ul>
    <div class="verse"><b>${v[0]}</b><p>${v[1]}</p><p class="meta">Muhtasari wa aya; hakiki maneno kamili kwenye Biblia yako.</p></div>`;
}

function renderAll(){renderRemind();renderBible();renderLesson()}

/* ---------- location ---------- */
function fillCities(){
  const sel=$("city");
  sel.innerHTML=Object.entries(CITIES).map(([k,v])=>`<option value="${k}">${v[0]}</option>`).join("")
    +(st.city==="gps"?`<option value="gps">Eneo langu</option>`:"");
  sel.value=st.city;
}
$("city").addEventListener("change",e=>{
  const k=e.target.value;
  if(CITIES[k]){st.city=k;st.lat=CITIES[k][1];st.lon=CITIES[k][2];save();lastKey="";tick()}
});
$("gps").addEventListener("click",()=>{
  if(!navigator.geolocation){$("locnote").textContent="Simu hairuhusu kupata eneo. Chagua mji kwenye orodha.";return}
  navigator.geolocation.getCurrentPosition(p=>{
    st.city="gps";st.lat=p.coords.latitude;st.lon=p.coords.longitude;save();fillCities();lastKey="";tick();
  },()=>{$("locnote").textContent="Eneo halikupatikana. Chagua mji kwenye orodha."},{timeout:8000});
});

/* ---------- actions ---------- */
document.addEventListener("click",e=>{
  const b=e.target.closest("[data-act]");if(!b)return;
  const a=b.dataset.act,tdy=Math.max(1,planDay());
  if(a==="read"){st.read[viewDay]=!st.read[viewDay];save();renderBible()}
  else if(a==="prev"){viewDay=Math.max(1,viewDay-1);renderBible()}
  else if(a==="next"){viewDay=Math.min(365,viewDay+1);renderBible()}
  else if(a==="missed"){for(let d=1;d<=Math.min(tdy,365);d++)if(!st.read[d]){viewDay=d;break}renderBible()}
  else if(a==="restart"){
    if(!restartArmed){restartArmed=true;renderBible();setTimeout(()=>{restartArmed=false;renderBible()},4000)}
    else{restartArmed=false;st.planStart=ymd(new Date());st.read={};viewDay=1;save();renderBible()}
  }
  else if(a==="lday"){
    const wi=weekInfo(new Date()),arr=(st.lessons[wi.weekKey]||Array(7).fill(false)).slice(),i=+b.dataset.i;
    arr[i]=!arr[i];st.lessons[wi.weekKey]=arr;save();renderLesson();
  }
});
document.addEventListener("input",e=>{
  if(e.target.id==="ltitle"){const wi=weekInfo(new Date());st.titles[wi.weekKey]=e.target.value;save()}
});

(async function init(){
  await load();
  fillCities();
  tick();
  setInterval(tick,1000);
})();
</script>
</body>
</html>
