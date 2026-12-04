# Abhay Sachan — Marriage Portfolio

This is a static, mobile-friendly GitHub Pages website.

## Publish on GitHub Pages
1. Create a **public** repository named `marriage-portfolio` under the intended GitHub account.
2. Upload `index.html` and the complete `assets/` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/(root)`, then Save.
6. Wait for the Pages deployment to complete. The project URL will be:
   `https://USERNAME.github.io/marriage-portfolio/`

## Important
- The website is public to anyone with the URL. GitHub Pages is not password protected by default.
- GitHub Pages does not automatically expire after seven days. Unpublish it manually under Settings → Pages after seven days, or set a reminder.
- No phone number, email address, full date of birth, or family details are included.
- Review all profile facts before making the repository public.
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#101010">
  <meta name="description" content="Marriage profile of Abhay Sachan — operations, business and technology professional from Uttar Pradesh.">
  <title>Abhay Sachan | Marriage Profile</title>
  <style>
    :root{--bg:#0b0b0c;--panel:#141416;--gold:#d8bd83;--gold2:#a88b54;--cream:#f4eddf;--muted:#b7b0a4;--line:rgba(216,189,131,.25)}
    *{box-sizing:border-box} html{scroll-behavior:smooth} body{margin:0;background:var(--bg);color:var(--cream);font-family:Georgia,"Times New Roman",serif;line-height:1.6}
    a{color:inherit} .wrap{width:min(1100px,92%);margin:auto}
    header{position:sticky;top:0;z-index:5;background:rgba(11,11,12,.92);backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}
    nav{display:flex;justify-content:space-between;align-items:center;gap:16px;padding:16px 0}.brand{font-size:1.05rem;color:var(--gold);letter-spacing:.08em}
    nav ul{display:flex;gap:18px;list-style:none;margin:0;padding:0;font: .82rem Arial,sans-serif;color:var(--muted)} nav a{text-decoration:none} nav a:hover{color:var(--gold)}
    .hero{display:grid;grid-template-columns:1.05fr .95fr;gap:52px;align-items:center;padding:76px 0 68px;min-height:580px}
    .eyebrow{font: .72rem Arial,sans-serif;letter-spacing:.22em;text-transform:uppercase;color:var(--gold)}
    h1{font-size:clamp(3.4rem,8vw,6.6rem);font-weight:400;line-height:.98;letter-spacing:-.045em;margin:18px 0}
    .subtitle{font:1rem Arial,sans-serif;color:var(--muted);max-width:430px}
    .rule{width:82px;height:1px;background:var(--gold);margin:26px 0}
    .hero-photo{border:1px solid var(--gold2);padding:10px;background:#111;box-shadow:18px 18px 0 rgba(216,189,131,.07)}
    .hero-photo img{display:block;width:100%;height:480px;object-fit:cover;object-position:center 28%}
    .btn{display:inline-block;margin-top:22px;border:1px solid var(--gold2);padding:11px 18px;text-decoration:none;color:var(--gold);font: .78rem Arial,sans-serif;letter-spacing:.1em;text-transform:uppercase}
    section{padding:68px 0;border-top:1px solid var(--line)} .section-head{margin-bottom:28px}
    .section-head small{font: .7rem Arial,sans-serif;color:var(--gold);letter-spacing:.2em;text-transform:uppercase}
    h2{font-size:clamp(2rem,4vw,3.2rem);font-weight:400;margin:6px 0 0}
    .intro{max-width:760px;color:#ddd4c5;font-size:1.12rem}
    .facts{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--line);border:1px solid var(--line)}
    .fact{background:var(--panel);padding:20px}.fact span{display:block;color:var(--muted);font: .72rem Arial,sans-serif;text-transform:uppercase;letter-spacing:.1em}.fact strong{font-size:1.05rem;font-weight:400;color:var(--cream)}
    .timeline{display:grid;grid-template-columns:1fr 2fr;gap:22px;padding:22px 0;border-bottom:1px solid var(--line)} .timeline:last-child{border:0}
    .date{font: .8rem Arial,sans-serif;color:var(--gold)} .timeline h3{margin:0 0 5px;font-size:1.2rem;font-weight:400}.timeline p{margin:0;color:var(--muted);font: .92rem/1.6 Arial,sans-serif}
    .two{display:grid;grid-template-columns:1fr 1fr;gap:30px}.list{padding-left:19px;color:#ddd4c5}.list li{margin:8px 0}
    .gallery{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}.gallery a{display:block;overflow:hidden;border:1px solid var(--line);background:var(--panel)}.gallery img{width:100%;height:300px;display:block;object-fit:cover;transition:transform .35s}.gallery a:hover img{transform:scale(1.04)}
    footer{padding:34px 0 50px;text-align:center;color:var(--muted);font: .8rem Arial,sans-serif} footer strong{display:block;color:var(--gold);font:1.1rem Georgia,serif;margin-bottom:6px}
    @media(max-width:760px){nav{align-items:flex-start}nav ul{display:none}.hero{grid-template-columns:1fr;gap:28px;padding:48px 0}.hero-photo{max-width:520px}.hero-photo img{height:430px}.facts{grid-template-columns:repeat(2,1fr)}.timeline{grid-template-columns:1fr;gap:5px}.two{grid-template-columns:1fr}.gallery{grid-template-columns:repeat(2,1fr);gap:9px}.gallery img{height:250px}}
    @media(max-width:390px){.gallery img{height:205px}.hero-photo img{height:360px}}
  </style>
</head>
<body>
<header><div class="wrap"><nav><div class="brand">ABHAY SACHAN</div><ul><li><a href="#profile">PROFILE</a></li><li><a href="#education">EDUCATION</a></li><li><a href="#career">CAREER</a></li><li><a href="#about">ABOUT</a></li><li><a href="#gallery">GALLERY</a></li></ul></nav></div></header>
<main>
  <div class="wrap hero">
    <div><div class="eyebrow">A personal profile</div><h1>Abhay<br>Sachan</h1><p class="subtitle">Operations Head · Business Operations · Technology &amp; AI</p><div class="rule"></div><p class="subtitle">A grounded, career-focused person who values honesty, mutual respect, family values and continuous learning.</p><a class="btn" href="#profile">Explore the profile ↓</a></div>
    <div class="hero-photo"><img src="portrait-closeup.jpg" alt="Portrait of Abhay Sachan"></div>
  </div>

  <section id="profile"><div class="wrap"><div class="section-head"><small>01 / The profile</small><h2>Personal details.</h2></div>
    <div class="facts">
      <div class="fact"><span>Height</span><strong>170 cm approx.</strong></div>
      <div class="fact"><span>Community</span><strong>Kurmi</strong></div>
      <div class="fact"><span>Diet</span><strong>Eggetarian</strong></div>
      <div class="fact"><span>Birthplace</span><strong>Kanpur Nagar</strong></div>
      <div class="fact"><span>Based in</span><strong>Lucknow, Uttar Pradesh</strong></div>
      <div class="fact"><span>Languages</span><strong>Hindi &amp; English</strong></div>
    </div>
  </div></section>

  <section id="education"><div class="wrap"><div class="section-head"><small>02 / Learning</small><h2>Education.</h2></div>
    <div class="timeline"><div class="date">2022 – 2025</div><div><h3>Bachelor of Science – Mathematics</h3><p>CSJMU University, Uttar Pradesh</p></div></div>
    <div class="timeline"><div class="date">Pursuing</div><div><h3>MBA – Operations Management &amp; Data Science</h3><p>As listed in the marriage biodata.</p></div></div>
    <div class="timeline"><div class="date">Additional learning</div><div><h3>Diplomas &amp; Certifications</h3><p>Aviation Management; Computer / IT; ADCA – Advanced Diploma in Computer Applications; Amadeus software certification.</p></div></div>
  </div></section>

  <section id="career"><div class="wrap"><div class="section-head"><small>03 / Professional journey</small><h2>Career &amp; experience.</h2></div>
    <div class="timeline"><div class="date">Oct 2026 – Present</div><div><h3>Operations Head · Solar Corner Energy Pvt. Ltd.</h3><p>Leads and coordinates a team of 20+ employees; oversees daily operations, cross-functional workflows, operational reporting and CRM/customer-data processes.</p></div></div>
    <div class="timeline"><div class="date">Jul 2026 – Oct 2026</div><div><h3>CDM Manager – Operations · Solar Spot Innovation Pvt. Ltd.</h3><p>Coordinated client operations, follow-ups, service provisioning, operational trackers and management reports.</p></div></div>
    <div class="timeline"><div class="date">Nov 2024 – May 2026</div><div><h3>Assistant Manager – Operations · Connaught Plaza Restaurants Pvt. Ltd.</h3><p>Supported daily restaurant operations, customer experience, service quality, reporting, and led/trained a team of 15+ members.</p></div></div>
    <div class="timeline"><div class="date">Jun 2023 – Oct 2024</div><div><h3>Management Trainee – Operations · Connaught Plaza Restaurants Pvt. Ltd.</h3><p>Supported scheduling, training, onboarding, customer-feedback analysis and operational documentation.</p></div></div>
    <div class="timeline"><div class="date">Earlier experience</div><div><h3>Customer Service Executive · Universal Enterprises</h3><p>Voice, email and chat support, CRM records and customer issue resolution.</p></div></div>
  </div></section>

  <section><div class="wrap two">
    <div><div class="section-head"><small>04 / Interests at work</small><h2>Skills.</h2></div><ul class="list"><li>Operations &amp; business management</li><li>Team leadership and coordination</li><li>CRM and customer-data management</li><li>Microsoft Excel and Google Sheets</li><li>Power BI (basic dashboards)</li><li>AI / LLM quality review</li></ul></div>
    <div><div class="section-head"><small>05 / Continued learning</small><h2>Projects &amp; credentials.</h2></div><ul class="list"><li>LLM Customer Support Consultant – Highbrow Technology Inc.</li><li>Data Analytics Internship – Internship Studio</li><li>GenAI Powered Data Analytics – Forage / BCG</li><li>Deloitte Data Analytics Job Simulation</li><li>TCS iON Career Edge – IT Primer</li><li>C++ Programming Certification</li></ul></div>
  </div></section>

  <section id="about"><div class="wrap"><div class="section-head"><small>06 / A little about me</small><h2>About me.</h2></div><p class="intro">I'm a hardworking and career-focused person who enjoys working at the crossroads of operations and technology. I value family, honesty, mutual respect and continuous learning. I'm looking for an understanding, educated life partner with similar values, with whom to build a happy and meaningful future.</p></div></section>

  <section id="gallery"><div class="wrap"><div class="section-head"><small>07 / Moments</small><h2>Photo gallery.</h2><p class="subtitle">A few glimpses of Abhay.</p></div>
    <div class="gallery">
      <a href="portrait-closeup.jpg" target="_blank" rel="noopener"><img src="portrait-closeup.jpg" alt="Abhay portrait close-up"></a>
      <a href="portrait-full-length.jpg" target="_blank" rel="noopener"><img src="portrait-full-length.jpg" alt="Abhay full-length portrait indoors"></a>
      <a href="portrait-outdoor-car.jpg" target="_blank" rel="noopener"><img src="portrait-outdoor-car.jpg" alt="Abhay outdoors"></a>
      <a href="portrait-cafe.jpg" target="_blank" rel="noopener"><img src="portrait-cafe.jpg" alt="Abhay at a cafe"></a>
      <a href="portrait-garden-bike.jpg" target="_blank" rel="noopener"><img src="portrait-garden-bike.jpg" alt="Abhay outdoors near a bike"></a>
      <a href="portrait-park.jpg" target="_blank" rel="noopener"><img src="portrait-park.jpg" alt="Abhay in a park"></a>
      <a href="portrait-blue-hoodie.jpg" target="_blank" rel="noopener"><img src="portrait-blue-hoodie.jpg" alt="Abhay in a blue hoodie"></a>
      <a href="portrait-bike.jpg" target="_blank" rel="noopener"><img src="portrait-bike.jpg" alt="Abhay with a motorcycle"></a>
    </div>
  </div></section>
</main>
<footer><div class="wrap"><strong>Abhay Sachan</strong>Marriage Profile · Public viewing only<br>Private contact and family details are intentionally not displayed.</div></footer>
</body></html>
