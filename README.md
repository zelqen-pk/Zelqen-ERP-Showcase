<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ZELQEN ERP & POS</title>
<meta name="description" content="Offline Windows ERP and POS for retail stores, supermarkets and wholesalers.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=IBM+Plex+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#0B2530; --ink2:#12394A; --paper:#F3F6F4; --card:#FFFFFF;
  --text:#14262D; --muted:#5B6F76; --saffron:#FFB627; --teal:#1F8A8A; --line:#D5DEDA;
  --display:'Bricolage Grotesque','Segoe UI',system-ui,sans-serif;
  --body:'IBM Plex Sans','Segoe UI',system-ui,sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:var(--body);background:var(--paper);color:var(--text);line-height:1.6;-webkit-font-smoothing:antialiased}
img{max-width:100%;display:block}
a{color:inherit}
:focus-visible{outline:3px solid var(--saffron);outline-offset:3px}
.wrap{max-width:1140px;margin:0 auto;padding:0 24px}
h1,h2,h3{font-family:var(--display);line-height:1.08;letter-spacing:-.02em}
h2{font-size:clamp(1.9rem,4vw,2.8rem);font-weight:800;max-width:18ch}
.lead{color:var(--muted);max-width:56ch;margin-top:14px}
section{padding:96px 0}

/* nav */
nav{position:sticky;top:0;z-index:20;background:rgba(11,37,48,.92);backdrop-filter:blur(10px)}
nav .wrap{display:flex;align-items:center;justify-content:space-between;height:64px}
.logo{font-family:var(--display);font-weight:800;font-size:1.25rem;color:#fff;text-decoration:none;letter-spacing:.04em}
.logo b{color:var(--saffron)}
nav ul{display:flex;gap:28px;list-style:none}
nav ul a{color:#C7D6DB;text-decoration:none;font-size:.95rem;font-weight:500}
nav ul a:hover{color:#fff}
.btn{display:inline-block;padding:13px 24px;border-radius:10px;font-weight:600;text-decoration:none;font-family:var(--body);border:2px solid transparent;transition:transform .15s,background .15s}
.btn:hover{transform:translateY(-2px)}
.btn-y{background:var(--saffron);color:var(--ink)}
.btn-o{border-color:#3C6070;color:#fff}
.btn-o:hover{background:rgba(255,255,255,.08)}

/* hero */
.hero{background:var(--ink);color:#fff;padding:88px 0 110px;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;inset:0;background:radial-gradient(60% 60% at 85% 20%,rgba(31,138,138,.35),transparent 70%);pointer-events:none}
.hero .wrap{display:grid;grid-template-columns:1.1fr .9fr;gap:56px;align-items:center;position:relative;z-index:1}
.hero h1{font-size:clamp(2.6rem,6vw,4.6rem);font-weight:800}
.hero p{color:#B5C8CF;font-size:1.15rem;max-width:46ch;margin:22px 0 34px}
.hero .cta{display:flex;gap:14px;flex-wrap:wrap}
.tags{display:flex;gap:10px;flex-wrap:wrap;margin-top:34px}
.tags span{font-size:.85rem;color:#C7D6DB;border:1px solid #2F5566;border-radius:99px;padding:6px 14px}

/* receipt */
.receipt{background:#fff;color:var(--ink);padding:30px 28px 44px;font-family:'IBM Plex Sans',monospace;transform:rotate(2deg);box-shadow:0 30px 60px rgba(0,0,0,.4);
  --z:12px;
  -webkit-mask:conic-gradient(from -45deg at bottom,#0000,#000 1deg 89deg,#0000 90deg) 50%/var(--z) 100%;
          mask:conic-gradient(from -45deg at bottom,#0000,#000 1deg 89deg,#0000 90deg) 50%/var(--z) 100%;
  animation:print 1.1s cubic-bezier(.2,.8,.2,1) both}
@keyframes print{from{transform:rotate(2deg) translateY(-40px);clip-path:inset(0 0 100% 0)}to{transform:rotate(2deg);clip-path:inset(0 0 0 0)}}
.receipt h3{text-align:center;font-size:1.3rem;font-weight:800;letter-spacing:.08em}
.receipt small{display:block;text-align:center;color:var(--muted);font-size:.78rem;margin-bottom:14px}
.receipt .row{display:flex;justify-content:space-between;gap:12px;padding:8px 0;border-bottom:1px dashed var(--line);font-size:.92rem}
.receipt .row span:last-child{color:var(--teal);font-weight:600;white-space:nowrap}
.receipt .tot{display:flex;justify-content:space-between;font-family:var(--display);font-weight:800;font-size:1.3rem;padding-top:14px}
.barcode{height:44px;margin-top:18px;background:repeating-linear-gradient(90deg,var(--ink) 0 2px,#fff 2px 4px,var(--ink) 4px 5px,#fff 5px 9px,var(--ink) 9px 12px,#fff 12px 14px)}

/* features */
.groups{display:grid;grid-template-columns:repeat(4,1fr);gap:0;margin-top:48px;border-top:3px solid var(--ink)}
.group{padding:24px 22px 8px 0}
.group+.group{padding-left:22px;border-left:1px solid var(--line)}
.group h3{font-size:1.4rem;margin-bottom:4px}
.group p{color:var(--muted);font-size:.9rem;margin-bottom:16px}
.group li{list-style:none;padding:9px 0;border-top:1px solid var(--line);font-weight:500;display:flex;gap:10px}
.group li::before{content:"";width:8px;height:8px;border-radius:50%;background:var(--saffron);margin-top:9px;flex:none}

/* highlights */
.band{background:var(--ink);color:#fff;padding:56px 0}
.band .wrap{display:grid;grid-template-columns:repeat(5,1fr);gap:24px}
.band div{border-left:3px solid var(--saffron);padding-left:14px;font-family:var(--display);font-weight:700;font-size:1.05rem;line-height:1.3}

/* pricing */
.plans{display:grid;grid-template-columns:1fr 1fr;gap:28px;margin-top:48px;max-width:860px}
.plan{background:var(--card);border:2px solid var(--line);border-radius:18px;padding:34px}
.plan.best{background:var(--ink);color:#fff;border-color:var(--ink)}
.plan h3{font-size:1.2rem}
.price{font-family:var(--display);font-weight:800;font-size:2.6rem;margin:14px 0 4px}
.price small{font-size:1rem;font-weight:500;opacity:.7}
.plan ul{list-style:none;margin:20px 0 26px}
.plan li{padding:7px 0;display:flex;gap:10px}
.plan li::before{content:"✓";color:var(--teal);font-weight:700}
.best li::before{color:var(--saffron)}
.note{margin-top:20px;color:var(--muted)}

/* gallery */
.gallery{background:#E7EEEB}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:36px 0 22px}
.tab{font:600 .9rem var(--body);padding:9px 18px;border-radius:99px;border:2px solid var(--ink);background:transparent;color:var(--ink);cursor:pointer;transition:background .15s,color .15s}
.tab[aria-selected=true]{background:var(--ink);color:#fff}
.frame{background:var(--ink);border-radius:14px;padding:12px;box-shadow:0 24px 50px rgba(11,37,48,.25)}
.frame .bar{display:flex;gap:7px;padding:2px 4px 12px}
.frame .bar i{width:11px;height:11px;border-radius:50%;background:#2F5566}
.frame .bar i:first-child{background:var(--saffron)}
.shot{border-radius:6px;background:var(--ink2);min-height:260px;width:100%;color:#7FA0AD;display:grid;place-items:center;text-align:center;padding:20px}
.shot.fade{animation:sw .35s ease}
@keyframes sw{from{opacity:.2}to{opacity:1}}

/* demo + footer */
.demo{border:2px dashed var(--ink);border-radius:18px;padding:44px;text-align:center;margin-top:36px}
.demo h3{font-size:1.6rem}
footer{background:var(--ink);color:#B5C8CF;padding:56px 0 40px;text-align:center}
footer .logo{font-size:1.6rem}
footer p{margin-top:10px}
footer small{display:block;margin:26px auto 0;max-width:62ch;opacity:.7;font-size:.82rem}

@media(max-width:900px){
  .hero .wrap{grid-template-columns:1fr}
  .receipt{max-width:420px}
  .groups{grid-template-columns:1fr 1fr}
  .group:nth-child(3){padding-left:0;border-left:0}
  .band .wrap{grid-template-columns:1fr 1fr}
  .plans{grid-template-columns:1fr}
  nav ul{display:none}
  section{padding:64px 0}
}
@media(max-width:520px){.groups{grid-template-columns:1fr}.group+.group{padding-left:0;border-left:0}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}html{scroll-behavior:auto}}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <a class="logo" href="#top">ZEL<b>Q</b>EN</a>
    <ul>
      <li><a href="#features">Features</a></li>
      <li><a href="#pricing">Pricing</a></li>
      <li><a href="#screens">Screenshots</a></li>
      <li><a href="#demo">Demo</a></li>
    </ul>
    <a class="btn btn-y" href="#pricing">View pricing</a>
  </div>
</nav>

<header class="hero" id="top">
  <div class="wrap">
    <div>
      <h1>Run your whole shop from one offline app.</h1>
      <p>Zelqen ERP &amp; POS is a Windows desktop solution for retail stores, supermarkets, wholesalers and growing businesses. Sales, stock, accounts and staff, all in one place.</p>
      <div class="cta">
        <a class="btn btn-y" href="#pricing">See plans</a>
        <a class="btn btn-o" href="#screens">Browse screenshots</a>
      </div>
      <div class="tags"><span>Works offline</span><span>Data stays on your PC</span><span>Windows desktop</span></div>
    </div>
    <div class="receipt" aria-label="Sample receipt listing what Zelqen includes">
      <h3>ZELQEN</h3>
      <small>ERP &amp; POS · Complete business system</small>
      <div class="row"><span>Point of Sale</span><span>included</span></div>
      <div class="row"><span>Inventory &amp; Stock</span><span>included</span></div>
      <div class="row"><span>Finance &amp; Accounting</span><span>included</span></div>
      <div class="row"><span>Employees &amp; Salary</span><span>included</span></div>
      <div class="row"><span>Reports &amp; Analytics</span><span>included</span></div>
      <div class="row"><span>Backup &amp; Restore</span><span>included</span></div>
      <div class="tot"><span>Lifetime license</span><span>PKR 20,000</span></div>
      <div class="barcode" role="presentation"></div>
    </div>
  </div>
</header>

<section id="features">
  <div class="wrap">
    <h2>Everything a shop needs, grouped the way you work.</h2>
    <p class="lead">From the first barcode scan at the counter to the month-end salary sheet.</p>
    <div class="groups" id="groups"></div>
  </div>
</section>

<div class="band">
  <div class="wrap">
    <div>Offline Windows desktop app</div>
    <div>No continuous internet required</div>
    <div>User-friendly interface</div>
    <div>Centralized business management</div>
    <div>Local business data storage</div>
  </div>
</div>

<section id="pricing">
  <div class="wrap">
    <h2>Two ways to pay. One complete ERP.</h2>
    <p class="lead">Both plans include the same software features.</p>
    <div class="plans">
      <div class="plan">
        <h3>Monthly subscription</h3>
        <div class="price">PKR 1,300<small> / month</small></div>
        <ul><li>Complete ERP</li><li>Monthly renewal</li><li>All features included</li></ul>
        <a class="btn btn-y" href="#top" style="background:var(--ink);color:#fff">Choose monthly</a>
      </div>
      <div class="plan best">
        <h3>Lifetime license</h3>
        <div class="price">PKR 20,000<small> once</small></div>
        <ul><li>Complete ERP</li><li>One-time payment</li><li>All features included</li></ul>
        <a class="btn btn-y" href="#top">Choose lifetime</a>
      </div>
    </div>
    <p class="note">Lifetime costs about the same as 15 months of the monthly plan.</p>
  </div>
</section>

<section class="gallery" id="screens">
  <div class="wrap">
    <h2>See the software.</h2>
    <div class="tabs" role="tablist" id="tabs"></div>
    <div class="frame">
      <div class="bar"><i></i><i></i><i></i></div>
      <img class="shot" id="shot" alt="">
    </div>
  </div>
</section>

<section id="demo">
  <div class="wrap">
    <h2>Software demo</h2>
    <div class="demo">
      <h3>Coming soon</h3>
      <p class="lead" style="margin:10px auto 0">A full walkthrough video is on the way.</p>
    </div>
  </div>
</section>

<footer>
  <a class="logo" href="#top">ZEL<b>Q</b>EN</a>
  <p>Software &amp; Technology Solutions</p>
  <p><strong>Building Software. Empowering Businesses.</strong></p>
  <small>© 2026 ZELQEN. All rights reserved. This repository is for portfolio and demonstration purposes only. The original software source code is proprietary and is not publicly available.</small>
</footer>

<script>
const groups=[
  ["Sell","At the counter and on the invoice.",["Point of Sale (POS)","Barcode generation and scanning","Sales and purchase management","Returns and exchanges","Receipt and invoice printing"]],
  ["Stock","Know what you have, always.",["Product management","Inventory and stock management","Damaged stock management"]],
  ["Money","Where every rupee went.",["Finance and accounting","Customer and supplier ledgers","Business reports and analytics"]],
  ["People and safety","Your team, your partners, your data.",["Professional business dashboard","Customer management","Supplier management","Employee and salary management","Database backup and restoration"]]
];
document.getElementById('groups').innerHTML=groups.map(g=>
  `<div class="group"><h3>${g[0]}</h3><p>${g[1]}</p><ul>${g[2].map(i=>`<li>${i}</li>`).join('')}</ul></div>`).join('');

const shots=[
  ["Dashboard","Dashboard.jpeg"],
  ["POS / Sales","POS%20%20Sales.jpeg"],
  ["Products","Products%20Management.jpeg"],
  ["Inventory","Inventory%20Management.jpeg"],
  ["Customers & Suppliers","Customers%20%26%20Suppliers.jpeg"],
  ["Finance","Finance%20%26%20Accounting.jpeg"],
  ["Reports","Reports%20%26%20Analytics.jpeg"],
  ["Settings","Settings.jpeg"]
];
const tabs=document.getElementById('tabs'),img=document.getElementById('shot');
tabs.innerHTML=shots.map((s,i)=>`<button class="tab" role="tab" aria-selected="${i==0}" data-i="${i}">${s[0]}</button>`).join('');
function show(i){
  tabs.querySelectorAll('.tab').forEach((t,k)=>t.setAttribute('aria-selected',k==i));
  img.classList.remove('fade');void img.offsetWidth;img.classList.add('fade');
  img.src=shots[i][1];img.alt=shots[i][0]+' screenshot';
}
tabs.addEventListener('click',e=>{const b=e.target.closest('.tab');if(b)show(+b.dataset.i)});
show(0);
</script>
</body>
</html>
