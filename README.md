# My-profile
My proffile
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shubham Kamble — Pharmacovigilance</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,500;12..96,600;12..96,700;12..96,800&family=IBM+Plex+Sans:wght@300;400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0A0F14;
    --panel:#111A21;
    --panel2:#0D151B;
    --ink-on-panel:#E9E4D6;
    --amber:#E3A857;
    --red:#D65A4A;
    --cyan:#6FB8B0;
    --paper:#F3EFE3;
    --ink:#141B1F;
    --line:rgba(233,228,214,0.1);
    --muted:rgba(233,228,214,0.55);
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0; background:var(--bg); color:var(--ink-on-panel);
    font-family:'IBM Plex Sans',sans-serif; line-height:1.6;
    -webkit-font-smoothing:antialiased; overflow-x:hidden;
  }
  h1,h2,h3{font-family:'Bricolage Grotesque',sans-serif; margin:0;}
  .mono{font-family:'IBM Plex Mono',monospace;}
  a{color:inherit; text-decoration:none;}
  @media (prefers-reduced-motion: reduce){ *{animation:none !important; transition:none !important;} }

  .wrap{max-width:920px; margin:0 auto; padding:0 28px; position:relative; z-index:2;}
  section{padding:110px 0; position:relative;}

  @media (min-width:1080px){
    .wrap{max-width:1120px; padding:0 48px;}
  }

  .eyebrow{
    font-family:'IBM Plex Mono',monospace; font-size:11.5px; letter-spacing:0.2em;
    text-transform:uppercase; color:var(--amber); display:flex; align-items:center; gap:10px;
    margin-bottom:20px;
  }
  .eyebrow::before{content:""; width:24px; height:1px; background:var(--amber);}

  .reveal{opacity:0; transform:translateY(28px); transition:opacity .8s cubic-bezier(.2,.7,.2,1), transform .8s cubic-bezier(.2,.7,.2,1);}
  .reveal.in-view{opacity:1; transform:translateY(0);}
  .stagger .reveal:nth-child(1){transition-delay:0s;}
  .stagger .reveal:nth-child(2){transition-delay:.08s;}
  .stagger .reveal:nth-child(3){transition-delay:.16s;}
  .stagger .reveal:nth-child(4){transition-delay:.24s;}
  .stagger .reveal:nth-child(5){transition-delay:.32s;}

  /* ============ AMBIENT BACKGROUND ============ */
  .bg-fx{position:fixed; inset:0; z-index:0; pointer-events:none; overflow:hidden;}
  .radar{
    position:absolute; top:-30vw; right:-30vw; width:80vw; height:80vw;
    border-radius:50%;
    background:conic-gradient(from 0deg, rgba(227,168,87,0.14), transparent 30%);
    animation:spin 9s linear infinite;
    opacity:0.6;
  }
  @keyframes spin{to{transform:rotate(360deg);}}
  .particle{
    position:absolute; bottom:-10px; width:4px; height:4px; border-radius:50%;
    background:var(--cyan); opacity:0.5;
    animation:drift linear infinite;
  }
  @keyframes drift{
    from{transform:translateY(0) translateX(0); opacity:0;}
    10%{opacity:.6;}
    90%{opacity:.4;}
    to{transform:translateY(-110vh) translateX(var(--dx,20px)); opacity:0;}
  }
  .grid-fade{
    position:absolute; inset:0;
    background-image:linear-gradient(var(--line) 1px, transparent 1px), linear-gradient(90deg, var(--line) 1px, transparent 1px);
    background-size:64px 64px;
    mask-image:radial-gradient(ellipse 900px 500px at 50% 0%, black, transparent 70%);
    opacity:0.5;
  }

  /* ============ HERO ============ */
  .hero{min-height:100svh; display:flex; flex-direction:column; justify-content:center; padding:60px 0;}
  @media (min-width:1080px){
    .hero .wrap{display:grid; grid-template-columns:1.3fr 0.9fr; column-gap:60px; align-items:center;}
    .hero .status-row, .hero .headline, .hero .role, .hero .desc{grid-column:1;}
    .stat-row{grid-column:2; grid-row:1 / span 4; flex-direction:column; gap:32px; justify-self:end; border-left:1px solid var(--line); padding-left:40px;}
  }
  .status-row{
    display:flex; align-items:center; gap:12px; flex-wrap:wrap; margin-bottom:30px;
  }
  .pulse-dot{
    width:9px; height:9px; border-radius:50%; background:var(--amber);
    box-shadow:0 0 0 0 rgba(227,168,87,0.6);
    animation:pulseDot 1.8s ease-out infinite;
    flex:0 0 auto;
  }
  @keyframes pulseDot{
    0%{box-shadow:0 0 0 0 rgba(227,168,87,0.55);}
    70%{box-shadow:0 0 0 12px rgba(227,168,87,0);}
    100%{box-shadow:0 0 0 0 rgba(227,168,87,0);}
  }
  .status-text{font-family:'IBM Plex Mono',monospace; font-size:12px; letter-spacing:0.14em; text-transform:uppercase; color:var(--muted);}

  .headline{font-size:clamp(42px,7.5vw,80px); font-weight:700; line-height:1.0; letter-spacing:-0.02em;}
  .headline .word{display:inline-block; opacity:0; transform:translateY(100%) rotate(2deg); animation:wordIn .8s cubic-bezier(.2,.9,.25,1) forwards;}
  @keyframes wordIn{to{opacity:1; transform:translateY(0) rotate(0);}}

  .role{
    margin-top:20px; font-size:clamp(16px,2.2vw,21px); color:var(--amber);
    font-family:'IBM Plex Mono',monospace;
  }
  .desc{margin-top:22px; max-width:560px; color:var(--muted); font-size:16px;}

  .stat-row{display:flex; flex-wrap:wrap; gap:36px; margin-top:48px;}
  .stat .num{font-family:'IBM Plex Mono',monospace; font-size:34px; font-weight:500; color:var(--paper);}
  .stat .label{font-size:11px; text-transform:uppercase; letter-spacing:0.1em; color:var(--muted); margin-top:4px;}

  .scroll-cue{position:absolute; bottom:26px; left:28px; display:flex; align-items:center; gap:8px; font-family:'IBM Plex Mono',monospace; font-size:11px; letter-spacing:0.14em; text-transform:uppercase; color:var(--muted);}
  .scroll-cue .arrow{animation:bounce 1.6s ease-in-out infinite;}
  @keyframes bounce{0%,100%{transform:translateY(0);}50%{transform:translateY(6px);}}

  /* ============ TICKER ============ */
  .ticker-wrap{border-top:1px solid var(--line); border-bottom:1px solid var(--line); overflow:hidden; padding:16px 0; background:var(--panel2);}
  .ticker{display:flex; width:max-content; animation:tick 22s linear infinite;}
  .ticker span{
    font-family:'IBM Plex Mono',monospace; font-size:13px; color:var(--muted);
    padding:0 26px; white-space:nowrap; border-right:1px solid var(--line);
  }
  @keyframes tick{from{transform:translateX(0);} to{transform:translateX(-50%);}}

  /* ============ PAPER SECTIONS ============ */
  .paper{background:var(--paper); color:var(--ink);}
  .paper .eyebrow{color:#8a6a2e;}
  .paper .eyebrow::before{background:#8a6a2e;}
  .paper h2{color:var(--ink);}
  h2.section-title{font-size:clamp(28px,3.6vw,38px); margin-bottom:36px; font-weight:700;}

  .summary-card{
    background:#fff; border:1px solid rgba(20,27,31,0.08); border-left:3px solid var(--amber);
    padding:32px 34px; border-radius:4px; font-size:16.5px; line-height:1.75;
    box-shadow:0 20px 50px -35px rgba(20,27,31,0.4);
  }
  .summary-card strong{color:var(--ink);}
  .summary-card .figure{font-family:'IBM Plex Mono',monospace; color:var(--red); font-weight:500;}

  .skill-groups{display:flex; flex-direction:column; gap:26px;}
  @media (min-width:1080px){
    .skill-groups{display:grid; grid-template-columns:1fr 1fr; gap:32px 48px;}
  }
  .skill-group-label{font-family:'IBM Plex Mono',monospace; font-size:11px; letter-spacing:0.12em; text-transform:uppercase; color:#8a6a2e; margin-bottom:10px; display:block;}
  .pill-row{display:flex; flex-wrap:wrap; gap:9px;}
  .pill{
    font-family:'IBM Plex Mono',monospace; font-size:12.5px; padding:8px 14px;
    background:#fff; border:1px solid rgba(20,27,31,0.14); border-radius:20px; color:var(--ink);
    transition:transform .25s cubic-bezier(.2,.9,.3,1.3), border-color .25s ease, background .25s ease;
    cursor:default;
  }
  .pill:hover{transform:translateY(-4px) scale(1.05); border-color:var(--amber); background:#fff8ee;}

  /* ============ TIMELINE ============ */
  .narrative{background:var(--panel);}
  .timeline{position:relative; margin-top:24px; padding-left:48px;}
  .spine-wrap{position:absolute; left:0; top:0; bottom:0; width:48px; display:flex; justify-content:center;}
  .spine{stroke:rgba(233,228,214,0.18); stroke-width:2; fill:none; stroke-dasharray:1000; stroke-dashoffset:1000; transition:stroke-dashoffset 1.8s ease;}
  .spine.in-view{stroke-dashoffset:0;}
  .travel-dot{
    position:absolute; left:44px; width:9px; height:9px; border-radius:50%; background:var(--amber);
    box-shadow:0 0 12px 2px rgba(227,168,87,0.6);
    animation:travel 5s ease-in-out infinite;
  }
  @keyframes travel{
    0%,100%{top:2%;} 50%{top:96%;}
  }
  .t-entry{position:relative; padding-bottom:64px;}
  .t-entry:last-child{padding-bottom:0;}
  .t-node{position:absolute; left:-48px; top:2px; width:48px; height:48px; display:flex; align-items:center; justify-content:center;}
  .t-node .dot{width:13px; height:13px; border-radius:50%; background:var(--panel); border:2px solid rgba(233,228,214,0.25); transition:all .4s cubic-bezier(.2,.9,.3,1.3);}
  .t-entry.in-view .t-node .dot{border-color:var(--amber); background:var(--amber); box-shadow:0 0 0 7px rgba(227,168,87,0.15); transform:scale(1.1);}
  .t-head{display:flex; justify-content:space-between; align-items:baseline; flex-wrap:wrap; gap:8px 16px; margin-bottom:6px;}
  .t-role{font-family:'Bricolage Grotesque',sans-serif; font-size:21px; font-weight:600; color:var(--paper);}
  .t-org{color:var(--amber); font-size:14px; margin-top:2px; font-family:'IBM Plex Mono',monospace;}
  .t-date{font-family:'IBM Plex Mono',monospace; font-size:12px; color:var(--muted); white-space:nowrap;}
  .t-status{display:inline-block; font-family:'IBM Plex Mono',monospace; font-size:10px; letter-spacing:0.1em; text-transform:uppercase; padding:3px 9px; border-radius:2px; background:rgba(227,168,87,0.15); color:var(--amber); border:1px solid rgba(227,168,87,0.35); margin-left:8px;}
  .t-body ul{margin:14px 0 0; padding-left:18px; color:var(--muted); font-size:15px;}
  .t-body li{margin-bottom:8px;}
  .t-body .figure{color:var(--amber); font-family:'IBM Plex Mono',monospace;}

  /* ============ CERT STAMP ============ */
  .stamp-section{background:var(--paper);}
  .cert-card{
    display:flex; gap:24px; align-items:flex-start; background:#fff;
    border:1px solid rgba(20,27,31,0.08); border-radius:6px; padding:30px;
    box-shadow:0 20px 50px -35px rgba(20,27,31,0.4);
  }
  .stamp{
    flex:0 0 auto; width:88px; height:88px; border-radius:50%; border:2.5px solid var(--red); color:var(--red);
    display:flex; align-items:center; justify-content:center; text-align:center;
    font-family:'IBM Plex Mono',monospace; font-size:9.5px; font-weight:500; letter-spacing:0.05em; text-transform:uppercase;
    transform:rotate(-14deg) scale(0.4); opacity:0;
    transition:transform .7s cubic-bezier(.34,1.6,.5,1), opacity .5s ease;
    line-height:1.25; padding:6px;
  }
  .cert-card.in-view .stamp{transform:rotate(-14deg) scale(1); opacity:0.9;}
  .cert-card h3{font-size:18px; margin-bottom:4px; color:var(--ink);}
  .cert-card .cert-date{font-family:'IBM Plex Mono',monospace; font-size:12px; color:#8a6a2e; margin-bottom:10px; display:block;}
  .cert-card ul{margin:0; padding-left:18px; color:#3a4046; font-size:14.5px;}
  .cert-card li{margin-bottom:6px;}

  /* ============ PUBLICATION ============ */
  .pub-box{background:var(--bg); color:var(--ink-on-panel); border:1px solid rgba(233,228,214,0.15); border-radius:6px; padding:38px; position:relative; overflow:hidden;}
  .pub-box::before{content:"SIGNAL DETECTED"; position:absolute; top:16px; right:20px; font-family:'IBM Plex Mono',monospace; font-size:10px; letter-spacing:0.2em; color:var(--red); opacity:0.75;}
  .pub-box h3{font-size:22px; max-width:640px; margin-bottom:8px; color:var(--paper);}
  .pub-meta{font-family:'IBM Plex Mono',monospace; font-size:12px; color:var(--cyan); margin-bottom:20px;}
  .pub-box p{color:var(--muted); font-size:14.5px; margin:0 0 10px;}
  .readouts{display:flex; flex-wrap:wrap; gap:16px; margin-top:24px; padding-top:24px; border-top:1px dashed var(--line);}
  .readout{flex:1 1 130px; min-width:130px;}
  .bar-track{height:6px; background:rgba(233,228,214,0.1); border-radius:4px; overflow:hidden; margin-bottom:10px;}
  .bar-fill{height:100%; width:0%; background:linear-gradient(90deg, var(--amber), var(--red)); border-radius:4px; transition:width 1.4s cubic-bezier(.2,.8,.2,1);}
  .readout.in-view .bar-fill{width:var(--pct);}
  .readout .num{font-family:'IBM Plex Mono',monospace; font-size:20px; color:var(--paper); font-weight:500;}
  .readout .label{font-size:10.5px; color:var(--muted); text-transform:uppercase; letter-spacing:0.06em; margin-top:4px;}

  /* ============ EDUCATION ============ */
  .edu-lang{display:flex; flex-wrap:wrap; gap:48px;}
  .edu-block h3{font-size:19px; color:var(--ink); margin-bottom:6px;}
  .edu-block .cert-date{font-family:'IBM Plex Mono',monospace; font-size:13px; color:#8a6a2e;}
  .lang-pills{display:flex; gap:10px; flex-wrap:wrap;}
  .lang-pill{font-family:'IBM Plex Mono',monospace; font-size:12px; padding:8px 14px; border-radius:20px; background:#fff; border:1px solid rgba(20,27,31,0.14);}

  /* ============ SOCIAL / CONTACT FOOTER ============ */
  footer{background:var(--bg); padding:100px 0 60px; text-align:center; position:relative; border-top:1px solid var(--line);}
  footer h2{font-size:clamp(30px,4.5vw,44px); margin-bottom:14px; color:var(--paper);}
  footer p{color:var(--muted); max-width:480px; margin:0 auto 46px;}

  .social-row{display:flex; justify-content:center; gap:22px; flex-wrap:wrap;}
  .social-btn{
    position:relative;
    display:flex; flex-direction:column; align-items:center; gap:12px;
    width:150px; padding:28px 16px;
    background:var(--panel); border:1px solid var(--line); border-radius:10px;
    transition:transform .35s cubic-bezier(.2,.9,.25,1.2), border-color .35s ease, background .35s ease;
    overflow:hidden;
  }
  .social-btn::before{
    content:""; position:absolute; inset:0; opacity:0;
    background:radial-gradient(circle at 50% 0%, rgba(227,168,87,0.25), transparent 60%);
    transition:opacity .35s ease;
  }
  .social-btn:hover{transform:translateY(-8px); border-color:var(--amber); background:var(--panel2);}
  .social-btn:hover::before{opacity:1;}
  .social-btn .icon{width:30px; height:30px; position:relative; z-index:1;}
  .social-btn .icon svg{width:100%; height:100%;}
  .social-btn .label{font-family:'IBM Plex Mono',monospace; font-size:12.5px; letter-spacing:0.04em; position:relative; z-index:1;}
  .social-btn .sub{font-size:10.5px; color:var(--muted); position:relative; z-index:1;}

  .footer-meta{margin-top:56px; font-family:'IBM Plex Mono',monospace; font-size:11px; color:rgba(233,228,214,0.3); letter-spacing:0.06em;}

  @media (max-width:640px){
    section{padding:72px 0;}
    .cert-card{flex-direction:column; align-items:flex-start;}
    .social-row{gap:14px;}
    .social-btn{width:120px; padding:22px 10px;}
  }
.social-row{display:flex!important;flex-wrap:wrap;justify-content:center}.social-btn{flex:0 1 280px}.social-btn .sub{overflow-wrap:anywhere}.edu-lang{grid-template-columns:1fr!important}
</style>
</head>
<body>


<div class="bg-fx">
  <div class="radar"></div>
  <div class="grid-fade"></div>
  <div id="particles"></div>
</div>

<header class="hero"><div class="wrap">
<div class="status-row"><span class="pulse-dot"></span><span class="status-text">Signal status: active · Aggregate reporting at IQVIA</span></div>
<h1 class="headline" id="headline"></h1>
<div class="role reveal">// Senior Safety Aggregate Reporting Coordinator</div>
<p class="desc reveal">M.Pharm graduate in Pharmaceutics, handling local and global literature review and quality control, backup lead on multiple projects, with earlier ICSR case processing experience at Cognizant.</p>
<div class="stat-row reveal"><div class="stat"><div class="num" data-count="3" data-suffix=" yrs">0</div><div class="label">At IQVIA</div></div><div class="stat"><div class="num" data-count="8" data-suffix=" mo">0</div><div class="label">At Cognizant</div></div><div class="stat"><div class="num" data-count="4" data-suffix="">0</div><div class="label">Certification areas</div></div></div>
</div><div class="scroll-cue"><span>scan case file</span><span class="arrow">↓</span></div></header>
<div class="ticker-wrap"><div class="ticker" id="ticker"></div></div>
<section class="paper"><div class="wrap">
<div class="eyebrow reveal">01 · Detection Summary</div>
<h2 class="section-title reveal">Profile</h2>
<div class="summary-card reveal">
Currently a Senior Safety Aggregate Reporting Coordinator at <strong>IQVIA</strong>, handling <span class="figure">local and global literature review</span> and <span class="figure">quality control</span>, and serving as backup lead on multiple projects.<br><br>
Previously at <strong>Cognizant</strong>, with experience in ICSR case processing, adverse event assessment and narrative writing.<br><br>
Holds an <strong>M.Pharm in Pharmaceutics</strong> and a certification course in Pharmacovigilance, Clinical Data Management, Medical Writing and Clinical Research.
</div></div></section>
<section class="paper" style="padding-top:0;"><div class="wrap">
<div class="eyebrow reveal">02 · Coded Terms</div>
<h2 class="section-title reveal">Skills</h2>
<div class="skill-groups stagger">
<div class="reveal"><span class="skill-group-label">Core PV</span><div class="pill-row"><span class="pill">Literature Review</span><span class="pill">Literature QC</span><span class="pill">ICSR Case Processing</span><span class="pill">AE Assessment</span><span class="pill">Narrative Writing</span></div></div>
<div class="reveal"><span class="skill-group-label">Data &amp; Regulatory</span><div class="pill-row"><span class="pill">Clinical Data Management</span><span class="pill">ICSR Submission</span><span class="pill">RCA / CAPA</span></div></div>
<div class="reveal"><span class="skill-group-label">Tools &amp; Systems</span><div class="pill-row"><span class="pill">OVID</span><span class="pill">MedDRA</span><span class="pill">Veeva Vault</span><span class="pill">SharePoint ECM</span><span class="pill">Wingspan eTMF</span><span class="pill">DocuSign</span><span class="pill">Microsoft Copilot</span></div></div>
<div class="reveal"><span class="skill-group-label">Coordination</span><div class="pill-row"><span class="pill">Backup Lead</span><span class="pill">Metrics &amp; KPI</span><span class="pill">RQC Tracking</span><span class="pill">Audit Support</span></div></div>
<div class="reveal"><span class="skill-group-label">Soft Skills</span><div class="pill-row"><span class="pill">Team Collaboration</span><span class="pill">Communication</span></div></div>
</div></div></section>
<section class="narrative"><div class="wrap">
<div class="eyebrow reveal">03 · Case Narrative</div>
<h2 class="section-title reveal" style="color:var(--paper);">Work Experience</h2>
<div class="timeline">
      <div class="spine-wrap">
        <svg width="2" height="100%" viewBox="0 0 2 400" preserveAspectRatio="none" style="overflow:visible;">
          <path class="spine" d="M1,0 L1,400" pathLength="1000"/>
        </svg>
        <div class="travel-dot"></div>
      </div>

      <div class="t-entry reveal"><div class="t-node"><div class="dot"></div></div><div class="t-head"><div><div class="t-role">Senior Safety Aggregate Reporting Coordinator <span class="t-status">Ongoing</span></div><div class="t-org">IQVIA</div></div><div class="t-date">Jan 2024 – Present</div></div><div class="t-body"><ul><li><strong>Literature review:</strong> Review local and global literature, and QC literature reviews.</li><li><strong>Backup lead:</strong> Cover the lead’s leave, prepare search strategies, allocate team work, send weekly client reports and manage the mailbox.</li><li><strong>Coordination:</strong> Update metrics, KPI and RQC sheets, file documents and initiate DocuSign requests.</li><li>Support audits and annual review activity.</li><li>Run coordinator huddles, share minutes and cover colleagues’ absences.</li></ul></div></div>
<div class="t-entry reveal"><div class="t-node"><div class="dot"></div></div><div class="t-head"><div><div class="t-role">Junior Data Analyst Trainee</div><div class="t-org">Cognizant Technology Solutions, Mumbai</div></div><div class="t-date">Jan 2023 – Aug 2023</div></div><div class="t-body"><ul><li>Assessed and reported adverse events.</li><li>Handled MedDRA and VEEVA VAULT database.</li><li>Processed cases efficiently, generated action items and RCA CAPA, and tracked case status.</li><li>Contributed to Clinical Data Management and regulatory submission of ICSR.</li></ul></div></div>
</div></div></section>
<section class="stamp-section"><div class="wrap">
<div class="eyebrow reveal">04 · Verification</div>
<h2 class="section-title reveal">Certification</h2>
<div class="cert-card reveal"><div class="stamp">CERTIFIED</div><div><h3>Pharmacovigilance, CDM, Medical Writing &amp; Clinical Research</h3><span class="cert-date">Certification course</span><ul><li>Pharmacovigilance</li><li>Clinical Data Management</li><li>Medical Writing</li><li>Clinical Research</li></ul></div></div>
<div class="cert-card reveal"><div class="stamp">COURSES</div><div><h3>LinkedIn Learning</h3><span class="cert-date">Microsoft Copilot</span><ul><li>Learning Microsoft 365 Copilot for Work</li><li>Microsoft 365 Copilot Quick Tips</li><li>Copilot Agents: Build Your Own AI Assistant in Copilot and Teams</li></ul></div></div>
</div></section>
<section class="paper"><div class="wrap">
<div class="eyebrow reveal">05 · Record</div>
<h2 class="section-title reveal">Education</h2>
<div class="edu-lang reveal"><div class="edu-block"><h3>Master of Pharmacy (M.Pharm)</h3><span class="cert-date">Pharmaceutics</span></div></div></div></section>
<footer><div class="wrap">
<div class="eyebrow reveal" style="justify-content:center;">Case Open — Reach Out</div>
<h2 class="reveal">Let’s talk pharmacovigilance.</h2>
<p class="reveal">Tap any channel below to reach me directly.</p>
<div class="social-row reveal">
<a class="social-btn" href="mailto:shubhamkamble9913@gmail.com"><span class="icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M3 5h18v14H3z"/><path d="M3 6l9 7 9-7"/></svg></span><span class="label">Email</span><span class="sub">shubhamkamble9913@gmail.com</span></a>
<a class="social-btn" href="https://www.linkedin.com/in/interact-with-shubham" target="_blank" rel="noopener"><span class="icon"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M4.98 3.5a2.5 2.5 0 11-.02 5.001A2.5 2.5 0 014.98 3.5zM3 9h4v12H3zM9 9h3.8v1.7h.05c.53-.95 1.83-1.95 3.77-1.95 4.03 0 4.78 2.55 4.78 5.87V21h-4v-5.7c0-1.36-.03-3.1-1.9-3.1-1.9 0-2.2 1.47-2.2 3v5.8H9z"/></svg></span><span class="label">LinkedIn</span><span class="sub">/in/interact-with-shubham</span></a>
</div><div class="footer-meta">SK-2026 · Last reviewed Dec 2026</div></div></footer>
<script>
  // headline word-by-word entrance
  const headline = document.getElementById('headline');
  const text = "Shubham Kamble";
  text.split(' ').forEach((w,i)=>{
    const span = document.createElement('span');
    span.className='word';
    span.textContent = w + '\u00A0';
    span.style.animationDelay = (0.15 + i*0.12) + 's';
    headline.appendChild(span);
  });

  // ticker content
  const tickerWords = ["LITERATURE REVIEW","QUALITY CONTROL","ICSR PROCESSING","AGGREGATE REPORTING","MEDDRA","VEEVA VAULT","OVID SEARCH","PHARMACOVIGILANCE"];
  const tickerEl = document.getElementById('ticker');
  [...tickerWords, ...tickerWords].forEach(w=>{
    const s = document.createElement('span'); s.textContent = w; tickerEl.appendChild(s);
  });

  // floating particles
  const particleHost = document.getElementById('particles');
  for(let i=0;i<18;i++){
    const p = document.createElement('div');
    p.className='particle';
    p.style.left = Math.random()*100+'vw';
    p.style.setProperty('--dx',(Math.random()*80-40)+'px');
    p.style.animationDuration = (8+Math.random()*10)+'s';
    p.style.animationDelay = (Math.random()*10)+'s';
    particleHost.appendChild(p);
  }

  // scroll reveal
  const revealEls = document.querySelectorAll('.reveal, .t-entry, .cert-card, .readout');
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{ if(e.isIntersecting){ e.target.classList.add('in-view'); } });
  }, {threshold:0.15, rootMargin:'0px 0px -40px 0px'});
  revealEls.forEach(el=>io.observe(el));

  // timeline spine
  const spine = document.querySelector('.spine');
  const spineWrap = document.querySelector('.timeline');
  if(spineWrap){
    new IntersectionObserver((entries)=>{
      entries.forEach(e=>{ if(e.isIntersecting){ spine.classList.add('in-view'); } });
    },{threshold:0.05}).observe(spineWrap);
  }

  // animated counters
  const counters = document.querySelectorAll('[data-count]');
  const counterIO = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{
      if(e.isIntersecting){
        const el = e.target;
        const target = parseFloat(el.dataset.count);
        const decimals = parseInt(el.dataset.decimals||'0');
        const prefix = el.dataset.prefix||'';
        const suffix = el.dataset.suffix||'';
        let start = null; const duration = 1400;
        function step(ts){
          if(!start) start = ts;
          const progress = Math.min((ts-start)/duration, 1);
          const eased = 1 - Math.pow(1-progress, 3);
          const val = (target*eased).toFixed(decimals);
          el.textContent = prefix + val + suffix;
          if(progress<1) requestAnimationFrame(step);
        }
        requestAnimationFrame(step);
        counterIO.unobserve(el);
      }
    });
  }, {threshold:0.4});
  counters.forEach(c=>counterIO.observe(c));
</script>

</body>
</html>
