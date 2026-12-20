<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="STUDYHUB syllabus explorer for ICSE Classes 9–10 and ISC Classes 11–12.">
<title>STUDYHUB | Syllabus Explorer</title>
<style>
:root{--navy:#142b50;--blue:#315b9d;--ink:#17233d;--muted:#64748b;--bg:#f4f7fc;--card:#fff;--line:#e2e8f0;--gold:#ffbf47;--green:#16845b}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--ink);font-family:Inter,Arial,sans-serif;line-height:1.5}
header{background:var(--navy);color:#fff;padding:15px max(5%,calc((100% - 1180px)/2));display:flex;align-items:center;justify-content:space-between;gap:15px;flex-wrap:wrap;position:sticky;top:0;z-index:5;box-shadow:0 3px 14px #10213d30}
.brand{font-weight:850;font-size:1.35rem;letter-spacing:.4px}.brand span{color:var(--gold)}nav{display:flex;gap:16px;flex-wrap:wrap}nav a{color:#e8efff;text-decoration:none;font-size:.92rem}nav a:hover{text-decoration:underline}
.hero{background:linear-gradient(125deg,#142b50,#315b9d);color:#fff;padding:48px 20px 42px;text-align:center}.hero-inner{max-width:900px;margin:auto}.eyebrow{color:#ffdb91;font-weight:700;font-size:.78rem;letter-spacing:1.5px;text-transform:uppercase}.hero h1{font-size:clamp(2rem,5vw,3.25rem);line-height:1.1;margin:12px 0}.hero p{color:#e0eaff;max-width:690px;margin:0 auto 20px}.hero-actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap}
button,.button{border:0;border-radius:10px;padding:11px 16px;font-weight:700;cursor:pointer;font-size:.92rem}.primary{background:var(--gold);color:#17233d}.secondary{background:#ffffff18;color:#fff;border:1px solid #ffffff70}.wrap{max-width:1180px;margin:auto;padding:26px 18px 55px}
.notice{background:#fff8e8;border:1px solid #f2d89e;border-radius:12px;padding:13px 15px;color:#684b12;font-size:.9rem;margin-bottom:22px}
.toolbar{display:grid;grid-template-columns:1.4fr 1fr 1fr auto;gap:10px;margin-bottom:18px}.field{width:100%;padding:12px;border:1px solid var(--line);border-radius:10px;background:#fff;color:var(--ink);font:inherit}.progressbox{background:#fff;border:1px solid var(--line);border-radius:13px;padding:15px;margin-bottom:22px;display:flex;align-items:center;gap:16px;flex-wrap:wrap}.progress-copy{min-width:155px}.progress-copy strong{font-size:1.15rem}.progress-track{height:10px;background:#e8edf5;border-radius:20px;overflow:hidden;flex:1;min-width:140px}.progress-fill{height:100%;width:0;background:var(--green);transition:width .2s}.small{font-size:.82rem;color:var(--muted)}
.section-head{display:flex;justify-content:space-between;align-items:end;gap:10px;flex-wrap:wrap;margin:28px 0 14px}.section-head h2{margin:0;font-size:1.45rem}.section-head p{margin:3px 0 0;color:var(--muted);font-size:.9rem}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(235px,1fr));gap:14px}.subject-card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;box-shadow:0 4px 15px #16294a08}.subject-top{display:flex;align-items:center;gap:10px;margin-bottom:8px}.subject-icon{width:40px;height:40px;display:grid;place-items:center;border-radius:12px;background:#eaf1ff;font-size:1.35rem}.subject-card h3{margin:0;font-size:1.03rem}.subject-card .meta{font-size:.78rem;color:var(--muted)}.topic-list{border-top:1px solid var(--line);margin-top:12px;padding-top:10px}.topic{display:flex;gap:9px;align-items:flex-start;padding:7px 0;font-size:.88rem}.topic input{margin-top:4px;accent-color:var(--green);width:16px;height:16px;flex:none}.topic label{cursor:pointer}.topic.done label{text-decoration:line-through;color:#8491a4}.empty{background:#fff;border:1px dashed #cbd5e1;padding:28px;text-align:center;border-radius:13px;color:var(--muted);display:none}
footer{background:var(--navy);color:#dce7fa;text-align:center;padding:24px 15px;font-size:.86rem}footer strong{color:#fff}
@media(max-width:760px){.toolbar{grid-template-columns:1fr 1fr}.toolbar input{grid-column:1/-1}.toolbar button{grid-column:1/-1}header{position:static}.wrap{padding-top:18px}}
@media(max-width:430px){.toolbar{grid-template-columns:1fr}.toolbar input,.toolbar button{grid-column:auto}.progressbox{gap:9px}}
</style>
</head>
<body>
<header>
  <div class="brand">🎓 STUDY<span>HUB</span></div>
  <nav aria-label="Main navigation"><a href="#explorer">Syllabus</a><a href="#progress">My Progress</a><a href="#about">About</a></nav>
</header>
<section class="hero">
 <div class="hero-inner">
  <div class="eyebrow">Your learning journey starts here</div>
  <h1>Learn. Practise. Progress.</h1>
  <p>Explore the topic outline for ICSE Classes 9–10 and ISC Classes 11–12. Choose a class, stream and subject, then track the topics you have studied.</p>
  <div class="hero-actions"><a class="button primary" href="#explorer">Explore syllabus ↓</a><button class="secondary" id="resetTop" type="button">Reset progress</button></div>
 </div>
</section>
<main class="wrap">
 <div class="notice"><strong>Important:</strong> This is a topic planner based on the outline supplied by the site owner, not a verified or exhaustive official CISCE syllabus. Prescribed texts, chapter lists, subject combinations and examination requirements can change by examination year. Check the current CISCE syllabus and your school’s subject list before relying on it.</div>
 <section id="progress" class="progressbox">
  <div class="progress-copy"><strong id="progressText">0 / 0 topics completed</strong><div class="small">Progress on this device only</div></div>
  <div class="progress-track" role="progressbar" aria-label="Syllabus completion" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0" id="progressTrack"><div class="progress-fill" id="progressFill"></div></div>
  <span class="small" id="progressPercent">0%</span>
 </section>
 <section id="explorer">
  <div class="section-head"><div><h2>Syllabus Explorer</h2><p>Filter the topics and tick each one when you finish studying it.</p></div></div>
  <div class="toolbar">
   <input class="field" id="search" type="search" placeholder="Search subject or topic…" aria-label="Search topics">
   <select class="field" id="level" aria-label="Choose level"><option value="all">All levels</option><option value="ICSE">ICSE (Classes 9–10)</option><option value="ISC">ISC (Classes 11–12)</option></select>
   <select class="field" id="classFilter" aria-label="Choose class"><option value="all">All classes</option><option value="9">Class 9</option><option value="10">Class 10</option><option value="11">Class 11</option><option value="12">Class 12</option></select>
   <button class="primary" id="clearFilters" type="button">Clear filters</button>
  </div>
  <div id="syllabus"></div>
  <div class="empty" id="empty">No matching topics. Try another search or clear the filters.</div>
 </section>
 <section id="about" class="notice" style="margin-top:28px">
  <strong>About STUDYHUB</strong><br>
  STUDYHUB is an independent student learning project. It is not affiliated with or endorsed by CISCE. Use this planner to organise study; confirm official syllabus details with CISCE and your school.
 </section>
</main>
<footer><strong>🎓 STUDYHUB</strong><br>Learn • Practise • Progress<br><span>Independent educational project · No student account required</span></footer>
<script>
const syllabusData = [
 {level:"ICSE",classes:["9","10"],subject:"English Language",icon:"✍️",topics:["Composition and writing skills","Grammar","Comprehension","Letter and email writing","Notice and email writing","Functional writing"]},
 {level:"ICSE",classes:["9","10"],subject:"English Literature",icon:"📚",topics:["Prescribed drama","Prescribed prose","Prescribed poetry","Literary devices and themes","Character and plot analysis"]},
 {level:"ICSE",classes:["9","10"],subject:"Second Language",icon:"🗣️",topics:["Prescribed language texts","Grammar","Composition","Comprehension","Translation or language skills where prescribed"]},
 {level:"ICSE",classes:["9","10"],subject:"Mathematics",icon:"📐",topics:["Commercial mathematics","Expansions and factorisation","Linear and quadratic equations","Indices and logarithms","Triangles and rectilinear figures","Circles","Mensuration","Trigonometry","Coordinate geometry","Statistics","Probability"]},
 {level:"ICSE",classes:["9","10"],subject:"Physics",icon:"⚛️",topics:["Force and motion","Work, energy and power","Machines","Light","Sound","Electricity and magnetism","Heat","Modern physics foundations"]},
 {level:"ICSE",classes:["9","10"],subject:"Chemistry",icon:"🧪",topics:["Periodic table","Chemical bonding","Acids, bases and salts","Mole concept and stoichiometry","Electrolysis","Metallurgy","Hydrogen chloride","Ammonia","Nitric acid","Sulphuric acid","Organic chemistry","Practical work"]},
 {level:"ICSE",classes:["9","10"],subject:"Biology",icon:"🧬",topics:["Cell cycle and chromosomes","Genetics","Roots and plant physiology","Transpiration","Photosynthesis","Plant coordination","Circulatory system","Excretory system","Nervous system and sense organs","Endocrine system","Reproductive system","Population","Evolution","Pollution"]},
 {level:"ICSE",classes:["9","10"],subject:"History & Civics",icon:"🏛️",topics:["Indian national movement","World history","United Nations","Union Parliament","Judiciary"]},
 {level:"ICSE",classes:["9","10"],subject:"Geography",icon:"🌍",topics:["Indian geography","World geography","Map work","Physical geography","Climate and natural resources"]},
 {level:"ICSE",classes:["9","10"],subject:"Computer Applications",icon:"💻",topics:["Computer fundamentals","Programming concepts","Algorithms and flowcharts","Problem solving","Practical programming"]},
 {level:"ICSE",classes:["9","10"],subject:"Elective subjects",icon:"🎨",topics:["Economics","Commercial Studies","Environmental Science","Home Science","Physical Education","Art","Additional languages"]},
 {level:"ISC",classes:["11","12"],subject:"English",icon:"📖",topics:["English or Modern English","Language skills","Prescribed literature","Writing and comprehension"]},
 {level:"ISC",classes:["11","12"],subject:"Physics",icon:"⚡",topics:["Mechanics","Waves","Electrostatics","Current electricity","Magnetism","Optics","Dual nature of radiation and matter","Atoms and nuclei","Semiconductors"]},
 {level:"ISC",classes:["11","12"],subject:"Chemistry",icon:"🧫",topics:["Solutions","Electrochemistry","Chemical kinetics","d- and f-block elements","Coordination compounds","Haloalkanes and haloarenes","Alcohols, phenols and ethers","Aldehydes, ketones and carboxylic acids","Physical chemistry","Inorganic chemistry","Organic chemistry"]},
 {level:"ISC",classes:["11","12"],subject:"Biology / Biotechnology",icon:"🧬",topics:["Biology topics as prescribed","Biotechnology concepts","Practical and experimental work"]},
 {level:"ISC",classes:["11","12"],subject:"Mathematics / Applied Mathematics",icon:"📊",topics:["Mathematics topics as prescribed","Applied mathematics topics where offered","Statistics and probability","Mathematical modelling and applications"]},
 {level:"ISC",classes:["11","12"],subject:"Computer Science",icon:"🖥️",topics:["Programming concepts","Data structures and algorithms","Problem solving","Practical programming"]},
 {level:"ISC",classes:["11","12"],subject:"Accountancy",icon:"🧾",topics:["Accounting fundamentals","Recording and classifying transactions","Financial statements","Accounting topics as prescribed"]},
 {level:"ISC",classes:["11","12"],subject:"Business Studies / Commerce",icon:"🏢",topics:["Business environment","Forms of business organisation","Management and business operations","Commerce or Business Studies topics as prescribed for the cohort"]},
 {level:"ISC",classes:["11","12"],subject:"Economics",icon:"📈",topics:["Microeconomics","Macroeconomics","Statistics or quantitative methods","Indian economic issues"]},
 {level:"ISC",classes:["11","12"],subject:"Humanities / Arts",icon:"🎭",topics:["History","Political Science","Geography","Sociology","Psychology","Legal Studies","Elective English","Languages"]},
 {level:"ISC",classes:["11","12"],subject:"SUPW / Community Service",icon:"🤝",topics:["Socially useful productive work","Community service","School-assigned activities and assessment"]}
];
const storageKey="studyhub-topic-progress-v1";
let completed={};
try{completed=JSON.parse(localStorage.getItem(storageKey)||"{}")||{}}catch(e){completed={}}
const syllabusEl=document.getElementById("syllabus");
const searchEl=document.getElementById("search");
const levelEl=document.getElementById("level");
const classEl=document.getElementById("classFilter");
function topicId(subject,topic){return subject+"::"+topic}
function render(){
 const q=searchEl.value.trim().toLowerCase(),level=levelEl.value,cls=classEl.value;
 syllabusEl.innerHTML="";
 let visible=0;
 const groups=[{key:"ICSE",title:"ICSE · Classes 9–10",desc:"Indian Certificate of Secondary Education"},{key:"ISC",title:"ISC · Classes 11–12",desc:"Indian School Certificate"}];
 groups.forEach(group=>{
  if(level!=="all"&&level!==group.key)return;
  const items=syllabusData.filter(s=>s.level===group.key && (cls==="all"||s.classes.includes(cls))).map(s=>({...s,topics:s.topics.filter(t=>(s.subject+" "+t).toLowerCase().includes(q))})).filter(s=>s.topics.length);
  if(!items.length)return;
  visible+=items.reduce((n,s)=>n+s.topics.length,0);
  const section=document.createElement("section");
  section.innerHTML=`<div class="section-head"><div><h2>${group.title}</h2><p>${group.desc}</p></div></div><div class="cards"></div>`;
  const cards=section.querySelector(".cards");
  items.forEach(s=>{
   const card=document.createElement("article");card.className="subject-card";
   const top=document.createElement("div");top.className="subject-top";
   top.innerHTML=`<div class="subject-icon" aria-hidden="true">${s.icon}</div><div><h3></h3><div class="meta">${s.level} · Classes ${s.classes.join(" & ")}</div></div>`;
   top.querySelector("h3").textContent=s.subject;
   const list=document.createElement("div");list.className="topic-list";
   s.topics.forEach(t=>{
    const id=topicId(s.subject,t),row=document.createElement("div");row.className="topic"+(completed[id]?" done":"");
    const check=document.createElement("input");check.type="checkbox";check.checked=!!completed[id];check.id="topic-"+encodeURIComponent(id);
    check.addEventListener("change",()=>{completed[id]=check.checked;try{localStorage.setItem(storageKey,JSON.stringify(completed))}catch(e){}row.classList.toggle("done",check.checked);updateProgress()});
    const label=document.createElement("label");label.htmlFor=check.id;label.textContent=t;
    row.append(check,label);list.append(row);
   });
   card.append(top,list);cards.append(card);
  });
  syllabusEl.append(section);
 });
 document.getElementById("empty").style.display=visible?"none":"block";
 updateProgress();
}
function updateProgress(){
 const all=syllabusData.flatMap(s=>s.topics.map(t=>topicId(s.subject,t)));
 const done=all.filter(id=>completed[id]).length,percent=all.length?Math.round(done/all.length*100):0;
 document.getElementById("progressText").textContent=`${done} / ${all.length} topics completed`;
 document.getElementById("progressFill").style.width=percent+"%";
 document.getElementById("progressPercent").textContent=percent+"%";
 const track=document.getElementById("progressTrack");track.setAttribute("aria-valuenow",percent);
}
[searchEl,levelEl,classEl].forEach(el=>el.addEventListener("input",render));
document.getElementById("clearFilters").addEventListener("click",()=>{searchEl.value="";levelEl.value="all";classEl.value="all";render()});
function resetProgress(){if(confirm("Clear all saved topic progress on this device?")){completed={};try{localStorage.removeItem(storageKey)}catch(e){}render()}}
document.getElementById("resetTop").addEventListener("click",resetProgress);
render();
</script>
</body>
</html>
