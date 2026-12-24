from pathlib import Path
import zipfile, textwrap

base = Path("/mnt/data/jebindevp-3d-github-dashboard")
base.mkdir(exist_ok=True)
(base/"assets").mkdir(exist_ok=True)

html = r'''<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#130d20">
<title>Jebin Joseph | 3D GitHub Developer Dashboard</title>
<meta name="description" content="Jebin Joseph — Full-Stack Django Developer, Web Designer and Coding Teacher.">
<link rel="preconnect" href="https://api.github.com">
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.7/dist/chart.umd.min.js"></script>
<style>
:root{--bg:#100b19;--panel:#171020;--panel2:#21152e;--purple:#b66cff;--lav:#e7c5ff;--cyan:#8cecff;--muted:#a99bb7;--line:rgba(210,160,255,.18);--glow:0 0 28px rgba(180,92,255,.23)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;color:#f7efff;background:radial-gradient(ellipse at 18% 12%,#563064 0,transparent 34%),radial-gradient(ellipse at 85% 30%,#302044 0,transparent 32%),linear-gradient(135deg,#21152b,#100b19 55%,#1c1027);font-family:Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,sans-serif;overflow-x:hidden}
#space{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:0;opacity:.7}
main,.topbar{position:relative;z-index:1}.topbar{padding:24px 0}.brand{font-weight:800;letter-spacing:.08em;color:#f5e7ff}.brand-dot{color:var(--purple)}.nav-link{color:#cbbbd8!important;font-size:.9rem}.nav-link:hover{color:white!important}
.hero-wrap{perspective:1500px;padding:30px 0 70px}.hero{position:relative;overflow:hidden;border:1px solid rgba(221,171,255,.25);border-radius:28px;background:linear-gradient(145deg,rgba(43,29,57,.94),rgba(15,11,24,.96));box-shadow:0 45px 100px rgba(0,0,0,.5),inset 0 1px rgba(255,255,255,.1),0 0 60px rgba(173,91,255,.15);transform-style:preserve-3d;transition:transform .18s ease;min-height:530px}
.hero:before{content:"";position:absolute;inset:-2px;background:conic-gradient(from 0deg,transparent 0 30%,rgba(190,113,255,.5),transparent 45% 70%,rgba(113,225,255,.3),transparent 85%);filter:blur(24px);opacity:.32;animation:spin 18s linear infinite}
.hero-inner{position:relative;padding:clamp(24px,4vw,58px);display:grid;grid-template-columns:1fr 1.05fr;gap:25px;align-items:center;min-height:530px}
.eyebrow{color:var(--cyan);text-transform:uppercase;letter-spacing:.22em;font-size:.72rem;font-weight:700}.hero h1{font-size:clamp(2.5rem,6vw,5.2rem);line-height:.98;letter-spacing:-.06em;font-weight:850;margin:18px 0}.gradient-text{background:linear-gradient(100deg,#fff 5%,#e5baff 42%,#9eeeff 90%);-webkit-background-clip:text;background-clip:text;color:transparent}.role{font-size:clamp(1rem,2vw,1.35rem);color:#d7c5e7}.hero-copy{max-width:560px;color:#b9a9c7;line-height:1.8}.btn-neon{background:linear-gradient(110deg,#9d4de7,#6c42c9);border:1px solid #d8a8ff;color:#fff;border-radius:999px;padding:12px 22px;box-shadow:0 0 25px #8f42d455}.btn-ghost{border:1px solid var(--line);color:#f5eaff;border-radius:999px;padding:12px 22px}.btn-ghost:hover{background:#ffffff12;color:white}
.orbit-stage{height:390px;position:relative;display:grid;place-items:center;transform:translateZ(45px)}.orbit{position:absolute;border:1px solid rgba(210,156,255,.45);border-radius:50%;box-shadow:0 0 18px rgba(184,104,255,.14),inset 0 0 18px rgba(184,104,255,.08);animation:orbit 18s linear infinite}.orbit.o1{width:180px;height:180px}.orbit.o2{width:260px;height:260px;transform:rotateX(67deg);animation-duration:23s}.orbit.o3{width:340px;height:340px;transform:rotateY(65deg);animation-duration:29s}.orbit.o4{width:310px;height:210px;transform:rotateX(68deg) rotateZ(40deg);animation-duration:35s}.core{width:112px;height:112px;border-radius:50%;background:radial-gradient(circle,#fff 0,#e9baff 8%,#b65aff 24%,#6527a3 50%,transparent 72%);filter:drop-shadow(0 0 35px #c26aff);animation:pulse 3s ease-in-out infinite;z-index:2}.node{position:absolute;width:11px;height:11px;border-radius:50%;background:#f5d8ff;box-shadow:0 0 8px #fff,0 0 22px #bd6cff;animation:pulse 2s infinite}.node.n1{top:12%;left:48%}.node.n2{top:35%;right:8%}.node.n3{bottom:18%;left:20%}.node.n4{bottom:22%;right:18%}.node.n5{top:25%;left:15%}
.hud{position:absolute;border:1px solid var(--line);background:rgba(19,12,29,.76);backdrop-filter:blur(14px);border-radius:13px;padding:12px 15px;box-shadow:var(--glow);font-size:.75rem;color:#cbb8db}.hud strong{display:block;font-size:1.1rem;color:#f2dfff}.hud.h1{top:7%;left:0}.hud.h2{right:0;bottom:9%}
.section{padding:28px 0 44px}.section-title{font-size:1.4rem;font-weight:800;letter-spacing:-.03em}.section-kicker{color:var(--purple);font-size:.7rem;text-transform:uppercase;letter-spacing:.2em}.glass{height:100%;border:1px solid var(--line);border-radius:20px;background:linear-gradient(145deg,rgba(39,27,51,.82),rgba(19,13,28,.92));box-shadow:0 18px 45px #0003,inset 0 1px #ffffff0b;backdrop-filter:blur(15px);padding:22px;transition:transform .25s,border-color .25s,box-shadow .25s}.glass:hover{transform:translateY(-5px);border-color:#b66cff77;box-shadow:var(--glow),0 20px 45px #0004}
.avatar{width:86px;height:86px;border-radius:24px;border:2px solid #d9a8ff;box-shadow:0 0 25px #b66cff66;object-fit:cover;background:#30203d}.muted{color:var(--muted)}.stat{font-size:2rem;font-weight:800;letter-spacing:-.05em}.stat-label{font-size:.75rem;color:var(--muted);text-transform:uppercase;letter-spacing:.1em}.pill{display:inline-flex;padding:7px 11px;border-radius:99px;border:1px solid var(--line);background:#ffffff08;color:#dec9ef;font-size:.75rem;margin:4px 4px 0 0}.tech-icon{width:28px;height:28px;object-fit:contain;margin-right:8px}.repo{padding:16px;border:1px solid var(--line);border-radius:14px;background:#ffffff05;height:100%}.repo a{color:#efd9ff;text-decoration:none;font-weight:700}.repo a:hover{color:var(--cyan)}.repo-meta{font-size:.75rem;color:var(--muted)}.bar-track{height:8px;background:#ffffff12;border-radius:20px;overflow:hidden}.bar-fill{height:100%;border-radius:20px;background:linear-gradient(90deg,#8445d5,#d18cff,#8cecff);width:0;transition:width 1.5s ease;box-shadow:0 0 15px #b66cff88}.ring{width:112px;height:112px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(#c17aff var(--p),#ffffff12 0);position:relative}.ring:before{content:"";position:absolute;inset:9px;background:#1a1125;border-radius:50%}.ring span{position:relative;font-size:1.3rem;font-weight:800}.chart-box{height:250px;position:relative}.activity{display:flex;gap:12px;align-items:flex-start;padding:12px 0;border-bottom:1px solid var(--line)}.activity:last-child{border:0}.dot{width:8px;height:8px;background:var(--cyan);box-shadow:0 0 12px var(--cyan);border-radius:50%;margin-top:7px;flex:none}.footer{padding:35px 0 55px;color:#a995b9;text-align:center}.footer strong{color:#f0dfff}
@keyframes spin{to{transform:rotate(360deg)}}@keyframes orbit{to{rotate:360deg}}@keyframes pulse{0%,100%{transform:scale(.94);opacity:.8}50%{transform:scale(1.08);opacity:1}}
@media(max-width:850px){.hero-inner{grid-template-columns:1fr}.orbit-stage{height:320px}.hero{min-height:unset}.hero-inner{min-height:unset}.orbit.o3{width:280px;height:280px}.orbit.o4{width:260px;height:180px}.hud.h1{left:2%}.hud.h2{right:2%}}
@media(max-width:575px){.hero-wrap{padding:10px 0 35px}.hero-inner{padding:25px 20px}.orbit-stage{height:270px}.orbit.o1{width:135px;height:135px}.orbit.o2{width:190px;height:190px}.orbit.o3{width:240px;height:240px}.orbit.o4{width:220px;height:150px}.core{width:82px;height:82px}.hud{font-size:.65rem;padding:8px 10px}.hud strong{font-size:.9rem}.glass{padding:17px}.nav-links{display:none}}
@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation-duration:.01ms!important;animation-iteration-count:1!important;scroll-behavior:auto!important;transition:none!important}}
</style>
</head>
<body>
<canvas id="space" aria-hidden="true"></canvas>
<nav class="topbar container d-flex justify-content-between align-items-center">
  <a class="brand text-decoration-none" href="#">J<span class="brand-dot">.</span>DEV <small class="muted fw-normal">/ DIGITAL PROFILE</small></a>
  <div class="d-flex gap-4 nav-links">
    <a class="nav-link" href="#about">About</a><a class="nav-link" href="#analytics">Analytics</a><a class="nav-link" href="#projects">Projects</a><a class="nav-link" href="#connect">Connect</a>
  </div>
  <a class="btn btn-sm btn-ghost" href="https://github.com/Jebindevp" target="_blank" rel="noreferrer">GitHub ↗</a>
</nav>

<main class="container">
<section class="hero-wrap">
 <div class="hero" id="tiltCard">
  <div class="hero-inner">
   <div>
    <div class="eyebrow">✦ Developer identity / 2026</div>
    <h1><span class="gradient-text">JEBIN<br>JOSEPH</span></h1>
    <div class="role">Full-Stack Django Developer <span class="muted">|</span> Web Designer</div>
    <p class="hero-copy mt-3">I build modern web applications with Python &amp; Django, explore new technologies, and love turning creative ideas into practical digital solutions. I also enjoy sharing knowledge as a coding teacher.</p>
    <div class="d-flex flex-wrap gap-2 mt-4">
      <a class="btn btn-neon" href="https://github.com/Jebindevp" target="_blank" rel="noreferrer">Explore GitHub ↗</a>
      <a class="btn btn-ghost" href="mailto:kmt4543@gmail.com">Let's connect</a>
    </div>
    <div class="mt-4 muted small">⌖ Kanyakumari, India &nbsp; · &nbsp; Clovion Tech</div>
   </div>
   <div class="orbit-stage" aria-label="Animated neon orbital network">
    <div class="orbit o1"></div><div class="orbit o2"></div><div class="orbit o3"></div><div class="orbit o4"></div>
    <div class="core"></div><i class="node n1"></i><i class="node n2"></i><i class="node n3"></i><i class="node n4"></i><i class="node n5"></i>
    <div class="hud h1">GITHUB PROFILE<strong id="followers">— followers</strong><span>@Jebindevp</span></div>
    <div class="hud h2">PUBLIC REPOSITORIES<strong id="repoCount">—</strong><span>Live GitHub data</span></div>
   </div>
  </div>
 </div>
</section>

<section id="about" class="section">
 <div class="row g-4">
  <div class="col-lg-5"><div class="glass">
   <div class="d-flex align-items-center gap-3">
    <img id="avatar" class="avatar" src="https://github.com/Jebindevp.png" alt="Jebin Joseph GitHub avatar">
    <div><div class="section-kicker">Profile / 01</div><h2 class="h4 mb-1">Jebin Joseph</h2><div class="muted">@Jebindevp</div></div>
   </div>
   <p id="bio" class="muted mt-4">Full-Stack Django Developer | Web Designer | Coding Teacher. Building useful digital experiences with thoughtful design and clean code.</p>
   <div class="d-flex flex-wrap gap-2"><a class="btn btn-sm btn-ghost" href="https://github.com/Jebindevp" target="_blank">View profile ↗</a><a class="btn btn-sm btn-ghost" href="mailto:kmt4543@gmail.com">Email ↗</a></div>
   <hr style="border-color:var(--line)" class="my-4">
   <div class="d-flex justify-content-between"><span class="muted small">Company</span><strong>Clovion Tech</strong></div>
   <div class="d-flex justify-content-between mt-2"><span class="muted small">Location</span><strong>Kanyakumari</strong></div>
   <div class="d-flex justify-content-between mt-2"><span class="muted small">Followers</span><strong id="followers2">—</strong></div>
  </div></div>
  <div class="col-lg-7"><div class="glass">
   <div class="section-kicker">Capabilities / 02</div><h2 class="section-title mt-1">Build · Learn · Share · Repeat</h2>
   <p class="muted mt-2">A practical mix of web development, interface design and teaching.</p>
   <div class="mt-3"><span class="pill">Python</span><span class="pill">Django</span><span class="pill">HTML5</span><span class="pill">CSS3</span><span class="pill">JavaScript</span><span class="pill">Bootstrap 5</span><span class="pill">MySQL</span><span class="pill">jQuery</span><span class="pill">Web Design</span><span class="pill">Teaching</span></div>
   <div class="row g-3 mt-3">
    <div class="col-6"><div class="p-3 rounded-4" style="background:#ffffff08"><div class="stat">Full-stack</div><div class="stat-label">Development focus</div></div></div>
    <div class="col-6"><div class="p-3 rounded-4" style="background:#ffffff08"><div class="stat">UI / UX</div><div class="stat-label">Design interest</div></div></div>
   </div>
  </div></div>
 </div>
</section>

<section id="analytics" class="section">
 <div class="d-flex justify-content-between align-items-end mb-3"><div><div class="section-kicker">Live data / 03</div><h2 class="section-title mb-0">GitHub analytics</h2></div><span class="muted small" id="apiStatus">Connecting to GitHub…</span></div>
 <div class="row g-3">
  <div class="col-6 col-lg-3"><div class="glass"><div class="stat" id="publicRepos">—</div><div class="stat-label">Public repositories</div></div></div>
  <div class="col-6 col-lg-3"><div class="glass"><div class="stat" id="followersStat">—</div><div class="stat-label">Followers</div></div></div>
  <div class="col-6 col-lg-3"><div class="glass"><div class="stat" id="stars">—</div><div class="stat-label">Repository stars</div></div></div>
  <div class="col-6 col-lg-3"><div class="glass"><div class="stat">182</div><div class="stat-label">Contributions · supplied profile snapshot</div></div></div>
  <div class="col-lg-8"><div class="glass"><div class="d-flex justify-content-between align-items-center"><h3 class="h6 mb-3">Repository stars overview</h3><span class="muted small">By repository</span></div><div class="chart-box"><canvas id="starsChart" aria-label="Repository stars chart"></canvas></div></div></div>
  <div class="col-lg-4"><div class="glass"><h3 class="h6 mb-3">Profile indicators</h3><div class="d-flex justify-content-around text-center">
    <div><div class="ring mx-auto" style="--p:72%"><span>72%</span></div><div class="stat-label mt-2">Learning*</div></div>
    <div><div class="ring mx-auto" style="--p:88%"><span>88%</span></div><div class="stat-label mt-2">Building*</div></div>
   </div><p class="muted small mt-3 mb-0">*Illustrative visual indicators, not measured GitHub metrics.</p></div></div>
  <div class="col-lg-6"><div class="glass"><h3 class="h6 mb-3">Technology focus</h3>
   <div class="mb-3"><div class="d-flex justify-content-between small mb-1"><span>Python / Django</span><span>Backend</span></div><div class="bar-track"><div class="bar-fill" data-width="90%"></div></div></div>
   <div class="mb-3"><div class="d-flex justify-content-between small mb-1"><span>HTML / CSS / Bootstrap</span><span>Frontend</span></div><div class="bar-track"><div class="bar-fill" data-width="86%"></div></div></div>
   <div class="mb-3"><div class="d-flex justify-content-between small mb-1"><span>JavaScript / jQuery</span><span>Interactive UI</span></div><div class="bar-track"><div class="bar-fill" data-width="72%"></div></div></div>
   <div><div class="d-flex justify-content-between small mb-1"><span>MySQL</span><span>Database</span></div><div class="bar-track"><div class="bar-fill" data-width="68%"></div></div></div>
   <p class="muted small mt-3 mb-0">Visual representation of stated technology interests, not measured usage percentages.</p>
  </div></div>
  <div class="col-lg-6"><div class="glass"><h3 class="h6 mb-3">Recent public activity</h3><div id="activityList"><div class="muted small">Loading recent public events…</div></div></div></div>
 </div>
</section>

<section id="projects" class="section">
 <div class="section-kicker">Selected work / 04</div><h2 class="section-title mb-3">Featured projects</h2>
 <div class="row g-3">
  <div class="col-md-6 col-lg-4"><article class="repo"><div class="section-kicker">01 / Portal</div><h3 class="h5 mt-2">SR Indian Computers Portal</h3><p class="muted small">Full-stack e-commerce and student management portal with quizzes, attendance, bookstore and admin dashboard.</p><span class="pill">Python</span><span class="pill">Django</span><span class="pill">Bootstrap 5</span><span class="pill">MySQL</span></article></div>
  <div class="col-md-6 col-lg-4"><article class="repo"><div class="section-kicker">02 / Education</div><h3 class="h5 mt-2">Online Course E-Commerce</h3><p class="muted small">E-learning platform for instructors and students with course enrollment, lessons and REST APIs.</p><span class="pill">Python</span><span class="pill">Django REST API</span><span class="pill">MySQL</span></article></div>
  <div class="col-md-6 col-lg-4"><article class="repo"><div class="section-kicker">03 / Services</div><h3 class="h5 mt-2">RJA Electrical Solutions</h3><p class="muted small">Responsive electrical service booking platform with service selection, scheduling and quotation forms.</p><span class="pill">HTML5</span><span class="pill">CSS3</span><span class="pill">Bootstrap 5</span><span class="pill">jQuery</span></article></div>
  <div class="col-md-6 col-lg-4"><article class="repo"><div class="section-kicker">04 / Fitness</div><h3 class="h5 mt-2">UbaaldGym Dynamic Portal</h3><p class="muted small">Fitness management website showcasing workout programs, trainers, schedules and membership plans.</p><span class="pill">HTML5</span><span class="pill">CSS3</span><span class="pill">JavaScript</span></article></div>
  <div class="col-md-6 col-lg-4"><article class="repo"><div class="section-kicker">05 / Events</div><h3 class="h5 mt-2">Wedding Event Management</h3><p class="muted small">Interactive wedding planning platform managing venues, catering, photography, schedules and guest details.</p><span class="pill">HTML5</span><span class="pill">Bootstrap 5</span><span class="pill">jQuery</span></article></div>
  <div class="col-md-6 col-lg-4"><article class="repo"><div class="section-kicker">06 / Learning</div><h3 class="h5 mt-2">Bible Story Educational</h3><p class="muted small">Responsive educational reading portal presenting Old and New Testament stories with lessons and illustrations.</p><span class="pill">HTML5</span><span class="pill">CSS3</span><span class="pill">JavaScript</span></article></div>
 </div>
</section>

<section class="section">
 <div class="section-kicker">Repositories / 05</div><h2 class="section-title mb-3">Popular public repositories</h2>
 <div class="glass"><div class="row g-3" id="repoList"><div class="muted small">Loading repositories from GitHub…</div></div></div>
</section>

<section id="connect" class="section">
 <div class="glass text-center py-5">
  <div class="section-kicker">Open to connect / 06</div><h2 class="display-6 fw-bold mt-2">Let's build something<br><span class="gradient-text">meaningful together.</span></h2>
  <p class="muted">Code today for a better tomorrow. ✨</p>
  <div class="d-flex justify-content-center flex-wrap gap-2 mt-4">
   <a class="btn btn-neon" href="https://github.com/Jebindevp" target="_blank">GitHub ↗</a>
   <a class="btn btn-ghost" href="mailto:kmt4543@gmail.com">Email ↗</a>
   <a class="btn btn-ghost" href="https://wa.me/" target="_blank">WhatsApp</a>
   <a class="btn btn-ghost" href="https://www.linkedin.com/" target="_blank">LinkedIn</a>
  </div>
 </div>
</section>
<footer class="footer">Designed with <strong>✦</strong> by <strong>Jebin Joseph</strong> · Full-Stack Django Developer · <a class="text-decoration-none" style="color:#d9b4ff" href="https://github.com/Jebindevp">Jebindevp</a></footer>
</main>

<script>
const USERNAME = "Jebindevp";
const API = "https://api.github.com";
const $ = id => document.getElementById(id);

async function github(path){
  const res = await fetch(`${API}${path}`, {headers:{Accept:"application/vnd.github+json"}});
  if(!res.ok) throw new Error(`GitHub API returned ${res.status}`);
  return res.json();
}
function safeText(value, fallback="—"){return value == null || value === "" ? fallback : value;}
function renderRepos(repos){
  const sorted=[...repos].sort((a,b)=>(b.stargazers_count||0)-(a.stargazers_count||0));
  $("repoList").innerHTML=sorted.slice(0,6).map(r=>`
   <div class="col-md-6 col-lg-4"><div class="repo">
    <a href="${r.html_url}" target="_blank" rel="noreferrer">${escapeHTML(r.name)} ↗</a>
    <p class="muted small mt-2 mb-2">${escapeHTML(r.description||"Public repository by Jebindevp.")}</p>
    <div class="repo-meta">★ ${r.stargazers_count} &nbsp;⑂ ${r.forks_count} &nbsp;·&nbsp; ${escapeHTML(r.language||"Code")}</div>
   </div></div>`).join("") || '<p class="muted">No public repositories found.</p>';
  const labels=sorted.slice(0,7).map(r=>r.name);
  const values=sorted.slice(0,7).map(r=>r.stargazers_count||0);
  if(window.repoChart) window.repoChart.destroy();
  window.repoChart=new Chart($("starsChart"),{type:"bar",data:{labels,datasets:[{label:"Stars",data:values,backgroundColor:["#c17aff","#a66bea","#8b62c8","#7657aa","#6c5b98","#5f5687","#554d78"],borderRadius:7,borderSkipped:false}]},options:{maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{color:"#b9a9c7"},grid:{display:false}},y:{beginAtZero:true,ticks:{color:"#b9a9c7",precision:0},grid:{color:"rgba(255,255,255,.07)"}}}}});
}
function escapeHTML(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
function renderEvents(events){
 const meaningful=events.filter(e=>["PushEvent","CreateEvent","PullRequestEvent","IssuesEvent","WatchEvent"].includes(e.type)).slice(0,5);
 $("activityList").innerHTML=meaningful.map(e=>{
  const action=e.type.replace("Event","").replace(/([A-Z])/g," $1").trim();
  const when=new Date(e.created_at).toLocaleDateString(undefined,{month:"short",day:"numeric"});
  return `<div class="activity"><i class="dot"></i><div><div class="small"><strong>${escapeHTML(action)}</strong> · ${escapeHTML(e.repo.name)}</div><div class="repo-meta">${when}</div></div></div>`;
 }).join("") || '<p class="muted small">No recent public events are available from the public events endpoint.</p>';
}
async function loadProfile(){
 try{
  const [profile,repos,events]=await Promise.all([
   github(`/users/${USERNAME}`),github(`/users/${USERNAME}/repos?per_page=100&sort=updated`),github(`/users/${USERNAME}/events/public?per_page=30`)
  ]);
  $("avatar").src=profile.avatar_url;
  $("avatar").alt=`${profile.name||USERNAME} GitHub avatar`;
  $("bio").textContent=profile.bio||"Full-Stack Django Developer | Web Designer | Coding Teacher. Building practical digital solutions.";
  $("followers").textContent=`${profile.followers} followers`;
  $("followers2").textContent=profile.followers;
  $("followersStat").textContent=profile.followers;
  $("publicRepos").textContent=profile.public_repos;
  $("repoCount").textContent=profile.public_repos;
  const totalStars=repos.reduce((sum,r)=>sum+(r.stargazers_count||0),0);
  $("stars").textContent=totalStars;
  renderRepos(repos);renderEvents(events);
  $("apiStatus").textContent="Live public GitHub data · just fetched";
 }catch(err){
  $("apiStatus").textContent="GitHub API unavailable · showing supplied profile content";
  $("activityList").innerHTML='<p class="muted small">Could not load live public activity. Check your connection or GitHub API rate limit.</p>';
  $("repoList").innerHTML='<p class="muted small">Could not load repositories. Visit <a href="https://github.com/Jebindevp?tab=repositories">Jebindevp repositories</a>.</p>';
  console.error(err);
 }
}
loadProfile();
window.addEventListener("load",()=>document.querySelectorAll(".bar-fill").forEach(el=>el.style.width=el.dataset.width));

// Interactive 3D tilt, disabled for touch/reduced motion.
const card=$("tiltCard");
if(matchMedia("(hover:hover) and (pointer:fine)").matches && !matchMedia("(prefers-reduced-motion: reduce)").matches){
 card.addEventListener("pointermove",e=>{
  const r=card.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;
  card.style.transform=`rotateX(${-y*3.2}deg) rotateY(${x*4.2}deg)`;
 });
 card.addEventListener("pointerleave",()=>card.style.transform="rotateX(0) rotateY(0)");
}

// Ambient particles on canvas.
const canvas=$("space"),ctx=canvas.getContext("2d");let particles=[],w,h,dpr;
function resize(){dpr=Math.min(devicePixelRatio||1,2);w=innerWidth;h=innerHeight;canvas.width=w*dpr;canvas.height=h*dpr;canvas.style.width=w+"px";canvas.style.height=h+"px";ctx.setTransform(dpr,0,0,dpr,0,0);particles=Array.from({length:Math.min(95,Math.floor(w/14))},()=>({x:Math.random()*w,y:Math.random()*h,r:Math.random()*1.7+.3,v:Math.random()*.25+.08,a:Math.random()*.5+.15}));}
function animate(){ctx.clearRect(0,0,w,h);for(const p of particles){p.y-=p.v;if(p.y<-5){p.y=h+5;p.x=Math.random()*w}ctx.beginPath();ctx.arc(p.x,p.y,p.r,0,Math.PI*2);ctx.fillStyle=`rgba(218,174,255,${p.a})`;ctx.shadowBlur=12;ctx.shadowColor="#b66cff";ctx.fill()}requestAnimationFrame(animate)}
resize();addEventListener("resize",resize);if(!matchMedia("(prefers-reduced-motion: reduce)").matches)animate();
</script>
</body>
</html>'''

readme = """# Jebindevp — Futuristic 3D GitHub Developer Dashboard

A responsive, purple-neon developer dashboard for **Jebin Joseph (@Jebindevp)**.

## Features
- Perspective 3D tilt on the hero panel (desktop pointer devices)
- Animated orbital neural-network-inspired centerpiece
- Ambient canvas particles and neon glow
- Glassmorphism panels and responsive Bootstrap layout
- Live public GitHub profile, repositories, stars and recent public events via GitHub REST API
- Repository stars chart using Chart.js
- Featured projects and contact links
- Reduced-motion accessibility support

## Run locally
No build step is required.

1. Extract the project ZIP.
2. Open `index.html` in a browser, or run a local server:
   ```bash
   python -m http.server 8000
   ```
3. Visit `http://localhost:8000`.

Internet access is required for Bootstrap, Chart.js and GitHub API data.

## Personal details used
- Name: Jebin Joseph
- GitHub: https://github.com/Jebindevp
- Role: Full-Stack Django Developer | Web Designer | Coding Teacher
- Company: Clovion Tech
- Location: Kanyakumari
- Email: kmt4543@gmail.com

## Live GitHub data
The page reads the public profile, repositories and public events for `Jebindevp`.
GitHub's unauthenticated API has rate limits. If the limit is reached or the network is unavailable, the page displays a fallback message. Do not put a personal access token in public frontend JavaScript.

## Data accuracy
The supplied profile snapshot says 182 contributions in the last year. That value is labelled as a supplied snapshot. GitHub REST public endpoints used here do not provide the complete contribution calendar, so it is not presented as a live-updating count.
The circular learning/building indicators and technology bars are decorative illustrations, not measured performance data.

## Customize
Edit the `USERNAME` constant and profile/project/contact content in `index.html` if the account or details change.
Replace the WhatsApp and LinkedIn placeholder destinations with your actual profile URLs before publishing.
"""
(base/"index.html").write_text(html, encoding="utf-8")
(base/"README.md").write_text(readme, encoding="utf-8")

zip_path=Path("/mnt/data/Jebindevp_Futuristic_3D_GitHub_Dashboard.zip")
with zipfile.ZipFile(zip_path,"w",zipfile.ZIP_DEFLATED) as z:
    for p in base.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(base.parent))
print(f"Created: {zip_path}")
print(f"HTML: {base/'index.html'}")
print(f"README: {base/'README.md'}")
