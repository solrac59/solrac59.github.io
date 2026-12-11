<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Water Consumption Survey</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* VOICE: friendly, clear, school project; plain English
   IDEA: a water meter — every answer adds liters to a drop
   PICTURE: a big drop that fills as you answer; results as meter + charts
   COLOUR and TYPE: deep water blue field, aqua support, coral accent; Sora + Inter
   LAYOUT: question column with the drop beside it; results stack below */
:root{color-scheme:light dark;
--bg:light-dark(#ffffff,#071a26);--ink:light-dark(#0b2230,#e6f3f8);--mute:light-dark(#4a6272,#9db8c6);
--deep:light-dark(#075985,#0b3b57);--aqua:light-dark(#e3f5fb,#0e2c3d);--line:light-dark(#cfe3ec,#1d4559);
--card:light-dark(#ffffff,#0c2433);--accent:#ff6b5b;--low:#2a9d8f;--mid:#f4a261;--high:#e76f51}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Inter,system-ui,sans-serif;overflow-x:clip}
h1,h2,h3{font-family:Sora,Inter,sans-serif;line-height:1.1;text-wrap:balance;margin:0}
.band{padding:clamp(28px,4vw,64px) max(5vw,16px)}
.wrap{max-width:1100px;margin:0 auto}
header{background:var(--deep);color:#fff}
header h1{font-size:clamp(32px,5vw,48px)}
header p{max-width:62ch;margin:12px 0 0;color:#d6eef8}
header small{display:block;margin-bottom:10px;color:#9fd8ef;font-weight:600}
.survey{background:var(--aqua)}
.grid{display:grid;grid-template-columns:minmax(0,1.5fr) minmax(0,1fr);gap:32px;align-items:center}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:clamp(18px,3vw,32px)}
.prog{height:8px;background:var(--line);border-radius:9px;overflow:hidden;margin:8px 0 18px}
.prog i{display:block;height:100%;background:var(--accent);transition:width .3s}
.qn{color:var(--mute);font-weight:600;font-size:14px}
.q h2{font-size:clamp(22px,3vw,28px);margin-bottom:6px}
.hint{color:var(--mute);font-size:14px;margin:0 0 14px}
.opts{display:grid;gap:10px;margin:14px 0 20px}
.opt{display:flex;align-items:center;gap:12px;min-height:48px;padding:10px 14px;border:2px solid var(--line);border-radius:12px;cursor:pointer;font-size:16px;background:transparent;color:inherit;text-align:left;font-family:inherit}
.opt:hover{border-color:#48a9d6}
.opt[aria-checked=true]{border-color:var(--deep);background:var(--aqua);font-weight:600}
.opt b{flex:none;width:22px;height:22px;border-radius:50%;border:2px solid var(--mute)}
.opt[aria-checked=true] b{border:7px solid var(--deep)}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.nav{display:flex;gap:10px;justify-content:space-between;flex-wrap:wrap}
button.btn{min-height:46px;padding:0 22px;border-radius:999px;border:2px solid var(--deep);font:600 16px Inter,sans-serif;cursor:pointer;background:transparent;color:var(--ink)}
button.pri{background:var(--deep);color:#fff}
button:disabled{opacity:.4;cursor:not-allowed}
.err{color:var(--high);font-size:14px;min-height:20px;margin:6px 0 0}
.drop{text-align:center}
.drop svg{width:min(100%,260px);height:auto}
.drop .big{font:700 clamp(30px,5vw,44px) Sora,sans-serif}
.drop p{margin:2px 0;color:var(--mute)}
#results{display:none}
.lvl{border-radius:18px;padding:clamp(18px,3vw,30px);color:#fff;margin-bottom:28px}
.lvl h2{font-size:clamp(26px,4vw,40px)}
.lvl p{margin:8px 0 0;max-width:65ch}
.nums{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;margin-bottom:28px}
.num{background:var(--aqua);border-radius:14px;padding:16px}
.num span{display:block;color:var(--mute);font-size:14px;font-weight:600}
.num strong{display:block;font:700 clamp(22px,3vw,32px) Sora,sans-serif;white-space:nowrap}
.num em{font-style:normal;color:var(--mute);font-size:14px}
.two{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:24px;margin-bottom:24px}
.card h3{font-size:19px;margin-bottom:4px}
.card .sub{color:var(--mute);font-size:14px;margin:0 0 14px}
.scale{position:relative;height:22px;display:flex;margin:48px 0 8px}
.scale div{height:100%}.scale div:first-child{border-radius:11px 0 0 11px}.scale div:nth-child(3){border-radius:0 11px 11px 0}
.mark{position:absolute;top:-40px;transform:translateX(-50%);text-align:center;font-weight:700;font-size:14px;white-space:nowrap}
.mark:after{content:"";display:block;width:4px;height:34px;background:var(--ink);margin:2px auto 0}
.ticks{display:flex;justify-content:space-between;font-size:13px;color:var(--mute)}
.legend3{display:flex;flex-wrap:wrap;gap:8px 18px;font-size:14px;margin-top:12px}
.legend3 i,.leg i{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:6px;vertical-align:-1px}
.donut{display:flex;gap:18px;align-items:center;flex-wrap:wrap}
.donut svg{width:170px;height:170px;flex:none}
.leg{display:grid;gap:4px;font-size:14px;flex:1;min-width:160px}
.leg div{display:flex;justify-content:space-between;gap:8px}
.bars{display:grid;gap:10px}
.bar{display:grid;grid-template-columns:8.5em minmax(0,1fr) 5.5em;gap:10px;align-items:center;font-size:14px}
.bar .t{height:16px;background:var(--line);border-radius:8px;overflow:hidden}
.bar .t i{display:block;height:100%;border-radius:8px}
.bar b{text-align:right;white-space:nowrap}
.fig{position:relative;min-height:260px}.fig>svg{position:absolute;inset:0;width:100%;height:100%}
.tips{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px;margin:8px 0 24px}
.tip{border-left:5px solid var(--accent);background:var(--aqua);border-radius:12px;padding:16px}
.tip h3{font-size:17px;margin-bottom:6px}
.tip p{margin:0;font-size:15px}
details{background:var(--aqua);border-radius:12px;padding:14px 18px;margin-bottom:20px}
summary{cursor:pointer;font-weight:600}
details li{margin:4px 0;font-size:15px}
.sec{font-size:clamp(24px,3.4vw,32px);margin:8px 0 14px}
footer{color:var(--mute);font-size:13px;text-align:center;padding:24px 16px}
@media(max-width:820px){.grid,.two{grid-template-columns:minmax(0,1fr)}.tips{grid-template-columns:minmax(0,1fr)}.nums{grid-template-columns:repeat(2,minmax(0,1fr))}.drop{order:-1;display:flex;align-items:center;gap:14px;text-align:left}.drop svg{width:70px;flex:none}.drop .big{font-size:28px}}
@media(max-width:480px){.bar{grid-template-columns:6.5em minmax(0,1fr) 4.8em}}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<header class="band"><div class="wrap">
<small>English V · Save Water</small>
<h1>How much water do you use?</h1>
<p>Answer 10 quick questions about your daily habits. At the end, you will see how many liters of water you use per day, week, month and year, with charts and three tips to save water.</p>
</div></header>

<section class="band survey" id="survey"><div class="wrap grid">
<div class="card q" aria-live="polite">
<div class="qn" id="qn"></div>
<div class="prog"><i id="bar"></i></div>
<h2 id="qt"></h2>
<p class="hint" id="qh"></p>
<div class="opts" id="opts" role="radiogroup"></div>
<div class="nav">
<button class="btn" id="back">Back</button>
<button class="btn pri" id="next">Next</button>
</div>
<p class="err" id="err"></p>
</div>
<div class="drop">
<svg viewBox="0 0 200 260" aria-hidden="true">
<defs><clipPath id="dc"><path d="M100 10 C100 10 22 110 22 165 a78 78 0 0 0 156 0 C178 110 100 10 100 10Z"/></clipPath>
<linearGradient id="wg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#48cae4"/><stop offset="1" stop-color="#0077b6"/></linearGradient></defs>
<path d="M100 10 C100 10 22 110 22 165 a78 78 0 0 0 156 0 C178 110 100 10 100 10Z" fill="var(--card)" stroke="var(--deep)" stroke-width="5"/>
<g clip-path="url(#dc)"><rect id="water" x="0" y="250" width="200" height="260" fill="url(#wg)" style="transition:y .5s"/></g>
<ellipse cx="72" cy="150" rx="10" ry="22" fill="#fff" opacity=".45"/>
</svg>
<div class="big" id="live">0 L</div>
<p>estimated per day so far</p>
</div>
</div></section>

<section class="band" id="results"><div class="wrap">
<div class="lvl" id="lvl"></div>
<h2 class="sec">Your water use</h2>
<div class="nums" id="nums"></div>

<div class="card" style="margin-bottom:24px">
<h3>Where are you on the scale?</h3>
<p class="sub">Liters per day. The black line shows your result.</p>
<div class="scale" id="scale"></div>
<div class="ticks"><span>0 L</span><span>100 L</span><span>200 L</span><span>300+ L</span></div>
<div class="legend3"><span><i style="background:var(--low)"></i>Low: less than 100 L</span><span><i style="background:var(--mid)"></i>Moderate: 100–200 L</span><span><i style="background:var(--high)"></i>High: more than 200 L</span></div>
</div>

<div class="two">
<div class="card"><h3>What uses the most water?</h3><p class="sub">Share of your daily water use by activity.</p><div class="donut" id="donut"></div></div>
<div class="card"><h3>Liters per day by activity</h3><p class="sub">From the activity that uses the most to the least.</p><div class="bars" id="acts"></div></div>
</div>

<div class="two">
<div class="card"><h3>How do you compare?</h3><p class="sub">Liters per day.</p><div class="bars" id="cmp"></div><p id="cmpt" style="margin:18px 0 0"></p></div>
<div class="card"><h3>Your water use over one year</h3><p class="sub">Total liters added up month by month.</p><div class="fig"><svg id="year"></svg></div></div>
</div>

<h2 class="sec">Three tips for you</h2>
<div class="tips" id="tips"></div>

<details><summary>How did we calculate this?</summary>
<ul>
<li>Shower: about 9 liters per minute.</li>
<li>Brushing teeth with the tap running: about 6 liters per minute.</li>
<li>Toilet: about 6 liters per flush.</li>
<li>Washing machine: about 100 liters per load.</li>
<li>One glass of water: 250 ml.</li>
<li>Washing hands with the tap running: about 2 liters each time.</li>
<li>Washing a car, patio or sidewalk with a hose: about 150 liters each time.</li>
<li>AI tools: about 25 ml per prompt, because data centers use water to cool their servers. Researchers' estimates for this vary a lot.</li>
<li>A month is 30 days and a year is 365 days. The World Health Organization says that 50 to 100 liters per person per day are enough for basic needs.</li>
<li>All results are approximate. Your real use depends on your home, your shower and your appliances.</li>
</ul></details>
<div class="nav" style="justify-content:center"><button class="btn pri" id="again">Take the survey again</button></div>
</div></section>
<footer>Water Consumption Survey · English V · All results are estimates.</footer>

<script>
{
const Q=[
{t:"How many times a week do you take a shower?",h:"Think about a normal week.",o:[["1–2 times",1.5],["3–4 times",3.5],["5–6 times",5.5],["Every day",7],["More than once a day",10]]},
{t:"How long is your usual shower?",h:"A normal shower uses about 9 liters of water per minute.",o:[["Less than 5 minutes",4],["5–10 minutes",7.5],["10–15 minutes",12.5],["15–20 minutes",17.5],["More than 20 minutes",25]]},
{t:"Do you turn off the tap while you brush your teeth?",h:"A running tap uses about 6 liters per minute.",o:[["Yes, always",1],["Most of the time",3],["Sometimes",6],["No, I leave it running",12]]},
{t:"How many times a day do you flush the toilet?",h:"Each flush uses about 6 liters.",o:[["1–3 times",2],["4–6 times",5],["7–9 times",8],["10 times or more",11]]},
{t:"How do you usually wash the dishes you use?",h:"Think about your own plates, cups and cutlery.",o:[["I don't wash dishes",0],["In a dishwasher",4],["By hand, using a bowl or a full sink",10],["By hand, with the tap running",30]]},
{t:"How many loads of your laundry are washed each week?",h:"A washing machine uses about 100 liters per load.",o:[["0–1 loads",0.5],["2–3 loads",2.5],["4–5 loads",4.5],["6 loads or more",7]]},
{t:"How many glasses of water do you drink a day?",h:"One glass is about 250 ml.",o:[["1–3 glasses",2],["4–6 glasses",5],["7–9 glasses",8],["10 glasses or more",11]]},
{t:"How many times a day do you wash your hands?",h:"If you leave the tap running, you use about 2 liters each time.",o:[["1–3 times",2],["4–6 times",5],["7–9 times",8],["10 times or more",11]]},
{t:"How often do you wash your car, patio or sidewalk?",h:"Washing with a hose uses about 150 liters each time.",o:[["Never",0],["With a bucket, not a hose",3],["With a hose, once a month",5],["With a hose, every two weeks",10.7],["With a hose, once a week or more",21.4]]},
{t:"How many prompts do you send to AI tools a day?",h:"For example, ChatGPT, Gemini or Copilot. Data centers use water to cool the servers that run these tools.",o:[["None",0],["1–10 prompts",5],["11–30 prompts",20],["31–60 prompts",45],["More than 60 prompts",75]]}
];
const CAT=[
{k:"shower",n:"Shower",c:"#0077b6"},{k:"teeth",n:"Brushing teeth",c:"#48cae4"},{k:"toilet",n:"Toilet",c:"#023e8a"},
{k:"dishes",n:"Dishes",c:"#00b4d8"},{k:"laundry",n:"Laundry",c:"#5e60ce"},{k:"drink",n:"Drinking water",c:"#8ecae6"},
{k:"hands",n:"Washing hands",c:"#4cc9f0"},{k:"car",n:"Car and patio",c:"#f4a261"},{k:"ai",n:"AI tools",c:"#e76f51"}];
const TIPS={
shower:["I will take shorter showers","If you finish your shower in 5 minutes, you will save about 9 liters for every minute you cut. A timer or one or two songs will help you."],
teeth:["I will turn off the tap","You will close the tap while you brush your teeth and use a glass of water to rinse. You will save up to 10 liters a day."],
toilet:["I will check my toilet","You will not use the toilet as a trash can, and you will fix leaks quickly. A leaking toilet will waste hundreds of liters a day."],
dishes:["I will wash dishes in a bowl","You will fill a bowl or the sink with soapy water instead of leaving the tap running. If you use a dishwasher, you will run it only when it is full."],
laundry:["I will wash full loads only","You will wait until you have a full load. You will wear jeans and sweaters more than once, and you will reuse the rinse water to clean the floor."],
hands:["I will close the tap while I soap my hands","You will turn off the tap while you rub the soap on your hands and turn it on again only to rinse. You will save more than 1 liter every time."],
car:["I will use a bucket, not a hose","You will wash the car with a bucket and a sponge, and you will sweep the patio or sidewalk instead of washing it with water."],
ai:["I will use AI wisely","You will write clear and complete prompts, so you will get a good answer the first time. You will use AI tools only when you really need them."],
x1:["I will find and fix leaks","You will check your home for dripping taps and pipes. A small drip will waste more than 20 liters a day if you don't fix it."],
x2:["I will reuse water","You will use the water from washing fruit and vegetables to water your plants."],
x3:["I will share what I learned","You will talk to your family about saving water. Small changes at home will make a big difference."]};
const LV=[
{max:100,n:"Low water use",c:"var(--low)",m:"Great job! You use less than 100 liters a day, the amount the World Health Organization considers enough for a person's basic needs. Keep up your good habits."},
{max:200,n:"Moderate water use",c:"var(--mid)",m:"Not bad, but there is room to improve. Small changes in your daily habits can bring your water use below 100 liters a day."},
{max:1e9,n:"High water use",c:"var(--high)",m:"You use more than twice the 100 liters a day that a person needs to cover basic needs. The good news is that a few simple changes can make a big difference."}];
const ans=Array(Q.length).fill(null);let cur=0;
const $=id=>document.getElementById(id);
const f=n=>Math.round(n).toLocaleString("en-US");
function calc(){
const v=i=>ans[i]==null?0:Q[i].o[ans[i]][1];
const show=(ans[0]!=null&&ans[1]!=null)?v(0)*v(1)*9/7:0;
return {shower:show,teeth:v(2),toilet:v(3)*6,dishes:v(4),laundry:v(5)*100/7,drink:v(6)*0.25,hands:v(7)*2,car:v(8),ai:v(9)*0.025};
}
const total=c=>Object.values(c).reduce((a,b)=>a+b,0);
function render(){
const q=Q[cur];
$("qn").textContent="Question "+(cur+1)+" of "+Q.length;
$("bar").style.width=(cur/Q.length*100)+"%";
$("qt").textContent=q.t;$("qh").textContent=q.h;$("err").textContent="";
$("opts").innerHTML=q.o.map((o,i)=>`<button class="opt" role="radio" aria-checked="${ans[cur]===i}" data-i="${i}"><b></b>${o[0]}</button>`).join("");
$("back").disabled=cur===0;
$("next").textContent=cur===Q.length-1?"See my results":"Next";
const t=total(calc());$("live").textContent=f(t)+" L";
$("water").setAttribute("y",250-Math.min(t/300,1)*240);
}
$("opts").addEventListener("click",e=>{const b=e.target.closest(".opt");if(!b)return;ans[cur]=+b.dataset.i;render();});
$("back").addEventListener("click",()=>{if(cur>0){cur--;render();}});
$("next").addEventListener("click",()=>{
if(ans[cur]==null){$("err").textContent="Please choose an answer to continue.";return;}
if(cur<Q.length-1){cur++;render();}else showResults();});
$("again").addEventListener("click",()=>{ans.fill(null);cur=0;$("results").style.display="none";render();$("survey").scrollIntoView({behavior:"smooth"});});

function showResults(){
$("bar").style.width="100%";
const c=calc(),d=total(c),lv=LV.find(l=>d<l.max);
$("results").style.display="block";
$("lvl").style.background=lv.c;
$("lvl").innerHTML=`<h2>${lv.n}: about ${f(d)} liters a day</h2><p>${lv.m}</p>`;
const tubs=d*365/150;
$("nums").innerHTML=[["Per day",d,"liters"],["Per week",d*7,"liters"],["Per month",d*30,"liters"],["Per year",d*365,"liters, or about "+f(tubs)+" bathtubs"]]
.map(n=>`<div class="num"><span>${n[0]}</span><strong>${f(n[1])}</strong><em>${n[2]}</em></div>`).join("");
const p=Math.min(d,300)/300*100;
$("scale").innerHTML=`<div style="width:33.33%;background:var(--low)"></div><div style="width:33.33%;background:var(--mid)"></div><div style="width:33.34%;background:var(--high)"></div><span class="mark" style="left:${Math.min(Math.max(p,6),94)}%">You: ${f(d)} L</span>`;
const rows=CAT.map(k=>({...k,v:c[k.k]})).filter(r=>r.v>0).sort((a,b)=>b.v-a.v);
const R=60,C=2*Math.PI*R;let off=0;
const segs=rows.map(r=>{const len=r.v/d*C;const s=`<circle r="${R}" cx="85" cy="85" fill="none" stroke="${r.c}" stroke-width="26" stroke-dasharray="${len} ${C-len}" stroke-dashoffset="${-off}" transform="rotate(-90 85 85)"/>`;off+=len;return s;}).join("");
$("donut").innerHTML=`<svg viewBox="0 0 170 170" role="img" aria-label="Donut chart of water use by activity">${segs}<text x="85" y="82" text-anchor="middle" font-family="Sora, sans-serif" font-weight="700" font-size="22" fill="currentColor">${f(d)} L</text><text x="85" y="102" text-anchor="middle" font-size="12" fill="currentColor">per day</text></svg>
<div class="leg">${rows.map(r=>`<div><span><i style="background:${r.c}"></i>${r.n}</span><b>${(r.v/d*100<1?"<1":Math.round(r.v/d*100))}%</b></div>`).join("")}</div>`;
const mx=rows[0].v;
$("acts").innerHTML=rows.map(r=>`<div class="bar"><span>${r.n}</span><div class="t"><i style="width:${Math.max(r.v/mx*100,1.5)}%;background:${r.c}"></i></div><b>${r.v<1?r.v.toFixed(2):f(r.v)} L</b></div>`).join("");
const cm=[["You",d,"var(--deep)"],["Basic needs (WHO)",100,"var(--low)"],["High use starts at",200,"var(--high)"]];
const cmx=Math.max(d,200);
$("cmp").innerHTML=cm.map(r=>`<div class="bar"><span>${r[0]}</span><div class="t"><i style="width:${r[1]/cmx*100}%;background:${r[2]}"></i></div><b>${f(r[1])} L</b></div>`).join("");
drawYear(d);
const diff=Math.round((d-100)/100*100);
$("cmpt").textContent=diff>0?"You use about "+diff+"% more water than the 100 liters a day needed for basic needs.":"You use about "+Math.abs(diff)+"% less water than the 100 liters a day needed for basic needs.";
const pick=rows.filter(r=>r.k!=="drink").slice(0,3).map(r=>TIPS[r.k]);
["x1","x2","x3"].forEach(x=>{if(pick.length<3)pick.push(TIPS[x]);});
$("tips").innerHTML=pick.map(t=>`<div class="tip"><h3>${t[0]}</h3><p>${t[1]}</p></div>`).join("");
$("results").scrollIntoView({behavior:"smooth"});
}
const ys=$("year");let yd=0;
const M=["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"],MD=[31,28,31,30,31,30,31,31,30,31,30,31];
function drawYear(d){yd=d;draw();}
function draw(){
if(!yd)return;const W=ys.clientWidth,H=ys.clientHeight;if(!W)return;
const L=W<420?40:56,B=26,T=14,cw=(W-L-8)/12;let acc=0;
const vals=MD.map(m=>acc+=m*yd),top=vals[11]*1.08;
const y=v=>H-B-(v/top)*(H-B-T);
const step=Math.pow(10,Math.floor(Math.log10(top/4)));const tick=Math.ceil(top/4/step)*step;
let g="";for(let v=0;v<=top;v+=tick){const lab=v>=1e6?(v/1e6).toFixed(1)+"M":v>=1e3?Math.round(v/1e3)+"k":v;g+=`<line x1="${L}" x2="${W-4}" y1="${y(v)}" y2="${y(v)}" stroke="var(--line)"/><text x="${L-6}" y="${y(v)+4}" text-anchor="end" font-size="12" fill="var(--mute)">${lab}</text>`;}
const bars=vals.map((v,i)=>`<rect x="${L+i*cw+cw*.15}" y="${y(v)}" width="${cw*.7}" height="${H-B-y(v)}" rx="3" fill="${i===11?"var(--accent)":"#0077b6"}"><title>${M[i]}: ${f(v)} L</title></rect><text x="${L+i*cw+cw/2}" y="${H-8}" text-anchor="middle" font-size="12" fill="var(--mute)">${W<420?M[i][0]:M[i]}</text>`).join("");
ys.innerHTML=g+bars+`<text x="${W-6}" y="${Math.max(y(vals[11])-6,12)}" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">${f(vals[11])} L</text>`;
}
const ro=new ResizeObserver(draw);ro.observe(ys);
render();
}
</script>
</body>
</html>
