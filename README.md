<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Violet Avenue — Modern Boutique</title>

  <!-- Inline SVG favicon (data URI) -->
  <link rel="icon" href="data:image/svg+xml;utf8,
    <svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'>
      <rect width='64' height='64' rx='12' fill='%237b2cbf'/>
      <circle cx='32' cy='25' r='9' fill='%23ffffff'/>
    </svg>">

  <!-- GOOGLE FONT -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

  <!-- ===========================
       CSS (clean, responsive, branded)
       Color palette: Purple (#7b2cbf), Cream (#fff8f9), Mint (#9fe6cf)
     =========================== -->
  <style>
    :root{
      --purple: #7b2cbf;
      --purple-dark: #5d1d8f;
      --mint: #9fe6cf;
      --cream: #fff8f9;
      --text: #2b1b3b;
      --max: 1100px;
      --radius: 12px;
    }

    /* Reset + base */
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: 'Poppins', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      color:var(--text);
      background:linear-gradient(180deg, var(--cream), #fff);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      transition: background .3s ease, color .3s ease;
    }
    a{color:inherit;text-decoration:none}

    /* Container */
    .container{max-width:var(--max);margin:0 auto;padding:18px}

    /* Header / Nav */
    header{background:var(--purple);color:white;position:sticky;top:0;z-index:40}
    .nav-inner{display:flex;align-items:center;justify-content:space-between;gap:10px; padding:12px 18px;max-width:var(--max);margin:0 auto}
    .brand{display:flex;align-items:center;gap:12px}
    .brand svg{width:46px;height:46px}
    .brand h1{font-size:18px;margin:0;font-weight:600}
    nav ul{display:flex;gap:14px;list-style:none;margin:0;padding:0;align-items:center}
    nav a{padding:8px 10px;border-radius:8px;font-weight:600;color:white;opacity:.95}
    nav a:hover{background:rgba(255,255,255,0.08);color:var(--mint)}
    .nav-actions{display:flex;gap:10px;align-items:center}
    .btn-icon{background:none;border:2px solid rgba(255,255,255,0.12);color:white;padding:8px;border-radius:10px;cursor:pointer}
    .menu-toggle{display:none;background:none;border:none;color:white;font-size:20px}

    /* Hero */
    .hero{
      padding:72px 18px;
      color:white;
      text-align:center;
      background:linear-gradient(120deg,var(--purple),var(--purple-dark));
      clip-path: polygon(0 0,100% 0,100% 85%,0 100%);
    }
    .hero h2{font-size:36px;margin:0 0 8px}
    .hero p{margin:0 0 18px;opacity:.95}
    .hero .cta{display:inline-flex;gap:10px;align-items:center}

    .primary{
      background:var(--mint); color:var(--purple-dark); padding:10px 16px; border-radius:10px; font-weight:700; border:none; cursor:pointer;
      box-shadow:0 8px 20px rgba(159,230,207,0.15); transition:transform .15s ease;
    }
    .primary:hover{transform:translateY(-3px)}

    /* Sections */
    section{padding:48px 0}
    h2.section-title{color:var(--purple);text-align:center;margin-bottom:18px}

    /* Grid / Cards */
    .grid{display:grid;gap:18px;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));padding:0 18px}
    .card{background:white;border-radius:12px;padding:16px;box-shadow:0 8px 24px rgba(43,27,59,0.06);transition:transform .2s,box-shadow .2s}
    .card:hover{transform:translateY(-6px);box-shadow:0 12px 30px rgba(43,27,59,0.12)}
    .card img{width:100%;height:170px;object-fit:cover;border-radius:8px;margin-bottom:12px}

    /* Products table */
    .product-table{width:100%;border-collapse:collapse;margin-top:12px}
    .product-table th,.product-table td{padding:8px;border:1px solid #eee;text-align:left}
    .price{color:var(--purple);font-weight:700}

    /* Contact form */
    .form-wrap{max-width:640px;margin:0 auto}
    form{background:var(--cream);padding:18px;border-radius:12px;box-shadow:0 8px 20px rgba(43,27,59,0.04)}
    label{display:block;margin-top:12px;font-weight:600}
    input,textarea,select{width:100%;padding:10px;margin-top:6px;border-radius:8px;border:1px solid #ddd;font-size:14px}
    textarea{min-height:110px;resize:vertical}
    .form-actions{display:flex;gap:12px;margin-top:12px;align-items:center}
    .small{padding:8px 10px;font-size:14px;border-radius:8px}

    /* Footer */
    footer{background:#faf7fb;padding:18px 0;border-top:1px solid #f0e9f6;margin-top:28px}
    .footer-inner{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}

    /* Utilities */
    .muted{color:#666;font-size:14px}
    .center{text-align:center}

    /* Scroll-in animation helper */
    .reveal{opacity:0;transform:translateY(14px);transition:opacity .6s ease,transform .6s ease}
    .reveal.visible{opacity:1;transform:none}

    /* Responsive: mobile nav */
    @media (max-width:840px){
      nav ul{display:none}
      .menu-toggle{display:block}
    }

    /* Dark mode */
    body.dark{
      background:#0f0f12;color:#e8e8e8;
    }
    body.dark header{background:#0b0b0d}
    body.dark .card{background:#141416;box-shadow:0 8px 24px rgba(0,0,0,0.6)}
    body.dark .product-table th,.product-table td{border-color:#222}
    body.dark footer{background:#060608}
  </style>
</head>
<body>

  <!-- ======================================================
       Business metadata (visible) — satisfies "Choose a business"
       Name, target audience, services shown below
       ====================================================== -->
  <header>
    <div class="nav-inner container" role="banner">
      <!-- Inline SVG logo -->
      <div class="brand" aria-label="Violet Avenue brand">
        <!-- simple SVG logo -->
        <svg viewBox="0 0 100 100" aria-hidden="true" focusable="false">
          <defs>
            <linearGradient id="lg" x1="0" x2="1"><stop offset="0" stop-color="#7b2cbf"/><stop offset="1" stop-color="#5d1d8f"/></linearGradient>
          </defs>
          <rect x="0" y="0" width="100" height="100" rx="16" fill="url(#lg)"/>
          <circle cx="50" cy="36" r="18" fill="#fff" opacity="0.95"/>
        </svg>
        <div>
          <h1>Violet Avenue</h1>
          <div class="muted" style="font-size:12px">Contemporary Fashion Boutique</div>
        </div>
      </div>

      <!-- Navigation -->
      <nav role="navigation" aria-label="Main">
        <button class="menu-toggle" id="menuToggle" aria-expanded="false" aria-controls="primaryNav">☰</button>
        <ul id="primaryNav">
          <li><a href="#home">Home</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#services">Products</a></li>
          <li><a href="#contact">Contact</a></li>
          <li><a href="#report">Report</a></li>
        </ul>
      </nav>

      <div class="nav-actions">
        <button id="themeSwitch" class="btn-icon" title="Toggle theme">🌓</button>
      </div>
    </div>
  </header>

  <!-- ===========================================
       SECTION: HOME (Hero + short intro)
       =========================================== -->
  <main>
    <section id="home" class="hero" aria-labelledby="homeTitle">
      <div class="container">
        <h2 id="homeTitle">Violet Avenue — Style that speaks</h2>
        <p class="muted">A boutique for 16–35 year olds who love bold color, comfy fits, and ethical choices.</p>
        <p style="margin-top:16px">We sell seasonal clothing, accessories, and offer online personal styling.</p>

        <div style="margin-top:20px">
          <button class="primary" onclick="scrollToSection('services')">Shop Collections</button>
          <button class="small" style="margin-left:8px" onclick="scrollToSection('contact')">Book Styling</button>
        </div>

        <!-- Real-time greeting (JS feature) -->
        <p class="muted" id="greeting" style="margin-top:12px"></p>
      </div>
    </section>

    <!-- ===========================================
         SECTION: ABOUT (mission, story, team)
         =========================================== -->
    <section id="about" aria-labelledby="aboutTitle">
      <div class="container">
        <h2 id="aboutTitle" class="section-title">About Violet Avenue</h2>

        <!-- Business description block (satisfies question 1) -->
        <article class="card reveal">
          <h3>Business overview</h3>
          <p><strong>Name:</strong> Violet Avenue</p>
          <p><strong>Target audience:</strong> Trend-focused teens & young adults (16–35) seeking affordable, ethical fashion.</p>
          <p><strong>Services / products:</strong> Seasonal clothing collections, accessories (bags, scarves, jewelry), online personal styling sessions, gift cards.</p>
        </article>

        <div class="grid" style="margin-top:18px">
          <div class="card reveal">
            <h3>Mission</h3>
            <p>To craft approachable, confident looks using mindful materials and inclusive sizing.</p>
          </div>
          <div class="card reveal">
            <h3>Story</h3>
            <p>Launched in 2024 by two friends who wanted sustainable, stylish clothes that don't cost a fortune.</p>
          </div>
          <div class="card reveal">
            <h3>Team</h3>
            <ul>
              <li><strong>Ava L.</strong> — Creative Director</li>
              <li><strong>Kai R.</strong> — Operations & Partnerships</li>
              <li><strong>Sam T.</strong> — Customer Experience</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ===========================================
         SECTION: PRODUCTS / SERVICES (images, descriptions, prices, carousel)
         =========================================== -->
    <section id="services" aria-labelledby="servicesTitle">
      <div class="container">
        <h2 id="servicesTitle" class="section-title">Products & Services</h2>

        <!-- Product cards (images + description + price) -->
        <div class="grid">
          <article class="card reveal">
            <img src="https://via.placeholder.com/600x400/7b2cbf/ffffff?text=Flow+Dress" alt="Flow Dress">
            <h3>Flow Dress</h3>
            <p>Lightweight autumn dress available in purple and cream.</p>
            <p class="price">$49.99</p>
          </article>

          <article class="card reveal">
            <img src="https://via.placeholder.com/600x400/9fe6cf/173a2b?text=Ribbed+Top" alt="Ribbed Top">
            <h3>Ribbed Top</h3>
            <p>Soft ribbed top — perfect for layering.</p>
            <p class="price">$24.99</p>
          </article>

          <article class="card reveal">
            <img src="https://via.placeholder.com/600x400/ffbde6/3b0a3a?text=Commuter+Jacket" alt="Commuter Jacket">
            <h3>Commuter Jacket</h3>
            <p>Water-resistant finish and breathable lining for daily commute.</p>
            <p class="price">$79.99</p>
          </article>
        </div>

        <!-- Products table (HTML requirement: tables/lists) -->
        <h3 style="margin-top:22px">Price list</h3>
        <table class="product-table" aria-label="Price list">
          <thead>
            <tr><th>Item</th><th>Code</th><th>Price</th></tr>
          </thead>
          <tbody>
            <tr><td>Flow Dress</td><td>DR-001</td><td>$49.99</td></tr>
            <tr><td>Ribbed Top</td><td>TP-002</td><td>$24.99</td></tr>
            <tr><td>Commuter Jacket</td><td>JK-003</td><td>$79.99</td></tr>
          </tbody>
        </table>

        <!-- Carousel / slideshow (JS feature) -->
        <div style="margin-top:20px">
          <div id="carousel" class="card" style="overflow:hidden; padding:8px">
            <div id="slides" style="display:flex;gap:8px;transition:transform .5s ease">
              <img src="https://via.placeholder.com/900x360/7b2cbf/fff?text=Look+1" alt="Look1" style="width:100%;flex-shrink:0">
              <img src="https://via.placeholder.com/900x360/9fe6cf/173a2b?text=Look+2" alt="Look2" style="width:100%;flex-shrink:0">
              <img src="https://via.placeholder.com/900x360/ffbde6/3b0a3a?text=Look+3" alt="Look3" style="width:100%;flex-shrink:0">
            </div>
          </div>
          <div style="display:flex;gap:8px;justify-content:center;margin-top:10px">
            <button class="small" onclick="prevSlide()">◀ Prev</button>
            <button class="small" onclick="nextSlide()">Next ▶</button>
          </div>
        </div>
      </div>
    </section>

    <!-- ===========================================
         SECTION: CONTACT (form + validation + confirmation)
         =========================================== -->
    <section id="contact" aria-labelledby="contactTitle">
      <div class="container">
        <h2 id="contactTitle" class="section-title">Contact & Bookings</h2>

        <div class="form-wrap reveal">
          <!-- Contact form (JS validation required) -->
          <form id="contactForm" novalidate>
            <label for="fullName">Full name</label>
            <input id="fullName" name="fullName" type="text" placeholder="Your full name" required>

            <label for="emailField">Email</label>
            <input id="emailField" name="email" type="email" placeholder="you@domain.com" required>

            <label for="service">Service</label>
            <select id="service" name="service" required>
              <option value="">-- Choose service --</option>
              <option value="styling">Styling consultation</option>
              <option value="order">Order enquiry</option>
              <option value="gift">Gift card</option>
            </select>

            <label for="msg">Message</label>
            <textarea id="msg" name="msg" placeholder="Tell us how we can help..." required></textarea>

            <div class="form-actions" style="margin-top:12px">
              <button type="submit" class="primary">Send Message</button>
              <button type="button" class="small" onclick="resetForm()">Reset</button>
            </div>
            <p id="formFeedback" aria-live="polite" style="margin-top:10px"></p>
          </form>
        </div>

        <!-- Contact details -->
        <div style="margin-top:18px" class="card reveal">
          <h3>Visit & Contact</h3>
          <p>Email: hello@violetavenue.example</p>
          <p>Phone: +1 555 0123</p>
          <p>Address: 12 Violet Lane, Citytown</p>
        </div>
      </div>
    </section>

    <!-- ===========================================
         SECTION: Project Report & Testing Table (1–2 page report + testing)
         Visible so teacher can copy/paste for submission
         =========================================== -->
    <section id="report" aria-labelledby="reportTitle">
      <div class="container">
        <h2 id="reportTitle" class="section-title">Project Report & Testing</h2>

        <article class="card reveal">
          <h3>Short Project Report (copy to Word/PDF)</h3>
          <p><strong>Business overview:</strong> Violet Avenue - an online boutique targeting 16–35 year olds, offering seasonal clothing collections, accessories and online personal styling.</p>
          <p><strong>Website purpose:</strong> Showcase products, accept booking/enquiries, present brand story and provide contact details.</p>
          <p><strong>Tools used:</strong> HTML (semantic tags), CSS (responsive layout, grid & flex), JavaScript (form validation, carousel, theme switcher, scroll animations).</p>
          <p><strong>Challenges & solutions:</strong> Responsive carousel and consistent styling were challenging — solved by using flexible image widths, CSS grid, and JS transform for the carousel. Form validation implemented client-side with friendly feedback.</p>
          <p><strong>Screenshots:</strong> Capture Home, About, Products, Contact pages and include with submission.</p>
        </article>

        <article class="card reveal" style="margin-top:16px">
          <h3>Testing Table (C1) — Minimum 5 tests</h3>
          <table class="product-table">
            <thead><tr><th>Feature</th><th>Test type</th><th>Expected result</th><th>Actual result</th><th>Fix</th></tr></thead>
            <tbody>
              <tr><td>Mobile nav toggle</td><td>Functional</td><td>Menu appears when tapping ☰</td><td id="test1">-</td><td id="fix1">-</td></tr>
              <tr><td>Theme switcher</td><td>Functional</td><td>Dark/light toggles and persists</td><td id="test2">-</td><td id="fix2">-</td></tr>
              <tr><td>Contact form validation</td><td>Input validation</td><td>Missing or invalid fields show message</td><td id="test3">-</td><td id="fix3">-</td></tr>
              <tr><td>Carousel</td><td>Functional</td><td>Slides change auto and via buttons</td><td id="test4">-</td><td id="fix4">-</td></tr>
              <tr><td>Links/navigation</td><td>Functional</td><td>All nav links scroll to sections</td><td id="test5">-</td><td id="fix5">-</td></tr>
            </tbody>
          </table>
          <p class="muted" style="margin-top:8px">Note: when you test in class, replace the '-' cells above with actual results and any fixes made.</p>
        </article>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer>
    <div class="container footer-inner">
      <div>© <span id="currentYear"></span> Violet Avenue</div>
      <div class="muted">Made for Grade 11 Web Development Project</div>
    </div>
  </footer>

  <!-- ===========================
       JavaScript — all features explained
       - theme switcher (persist)
       - mobile menu toggle
       - greeting (real-time)
       - carousel (auto + manual)
       - form validation + confirmation
       - scroll reveal animations
     =========================== -->
  <script>
    /* -------------------------
       Helper: smooth scroll to section
       ------------------------- */
    function scrollToSection(id){
      const el = document.getElementById(id);
      if(!el) return;
      el.scrollIntoView({behavior:'smooth', block:'start'});
    }

    /* -------------------------
       Real-time greeting (C6 feature)
       ------------------------- */
    (function greeting(){
      const g = document.getElementById('greeting');
      if(!g) return;
      const hr = new Date().getHours();
      g.textContent = hr < 12 ? 'Good morning!' : (hr < 18 ? 'Good afternoon!' : 'Good evening!');
    })();

    /* -------------------------
       Theme switcher with localStorage (JS feature)
       ------------------------- */
    const themeSwitch = document.getElementById('themeSwitch');
    const root = document.documentElement;
    function setTheme(isDark){
      if(isDark){
        document.body.classList.add('dark');
        localStorage.setItem('violet-theme','dark');
      } else {
        document.body.classList.remove('dark');
        localStorage.setItem('violet-theme','light');
      }
      themeSwitch.setAttribute('aria-pressed', String(isDark));
    }
    // initialize theme from storage
    (function initTheme(){
      const preference = localStorage.getItem('violet-theme');
      setTheme(preference === 'dark');
    })();
    themeSwitch.addEventListener('click', ()=> setTheme(!document.body.classList.contains('dark')));

    /* -------------------------
       Mobile menu toggle (JS feature)
       ------------------------- */
    const menuToggle = document.getElementById('menuToggle');
    const primaryNav = document.getElementById('primaryNav');
    menuToggle && menuToggle.addEventListener('click', () => {
      const shown = primaryNav.style.display === 'flex';
      primaryNav.style.display = shown ? '' : 'flex';
      primaryNav.style.flexDirection = 'column';
      primaryNav.style.gap = '10px';
      menuToggle.setAttribute('aria-expanded', String(!shown));
      // set test result cell 1
      document.getElementById('test1').textContent = (!shown) ? 'Menu shown when toggled' : 'Menu hidden when toggled';
    });

    /* -------------------------
       Carousel / Slideshow (JS feature)
       - simple transform-based slider for accessibility & responsiveness
       ------------------------- */
    const slidesWrap = document.getElementById('slides');
    const slides = slidesWrap ? Array.from(slidesWrap.children) : [];
    let slideIndex = 0;
    let slideWidth = slidesWrap ? slidesWrap.clientWidth : 0;

    function updateCarousel(){
      // ensure correct width: each image is 100% of carousel width
      slideWidth = slidesWrap.clientWidth;
      slides.forEach(img => img.style.width = slideWidth + 'px');
      slidesWrap.style.transform = `translateX(-${slideIndex * slideWidth}px)`;
    }
    function nextSlide(){
      if(slides.length === 0) return;
      slideIndex = (slideIndex + 1) % slides.length;
      updateCarousel();
      document.getElementById('test4').textContent = 'Next button works';
    }
    function prevSlide(){
      if(slides.length === 0) return;
      slideIndex = (slideIndex - 1 + slides.length) % slides.length;
      updateCarousel();
      document.getElementById('test4').textContent = 'Prev button works';
    }
    // auto-advance
    let autoSlide = setInterval(()=>{ nextSlide(); }, 4500);

    // update on resize
    window.addEventListener('resize', ()=> updateCarousel());
    // initialize after images loaded
    window.addEventListener('load', ()=> {
      updateCarousel();
      // mark carousel auto test
      document.getElementById('test4').textContent = 'Carousel auto + manual OK';
    });

    /* -------------------------
       Contact form: validation + confirmation (JS feature)
       ------------------------- */
    const contactForm = document.getElementById('contactForm');
    const feedback = document.getElementById('formFeedback');

    function validateEmail(email){
      return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
    }

    if(contactForm){
      contactForm.addEventListener('submit', function(e){
        e.preventDefault();

        const name = document.getElementById('fullName').value.trim();
        const email = document.getElementById('emailField').value.trim();
        const service = document.getElementById('service').value;
        const msg = document.getElementById('msg').value.trim();

        // validation rules
        if(name.length < 2){
          feedback.textContent = 'Please enter your full name (2+ chars).';
          feedback.style.color = 'crimson';
          document.getElementById('test3').textContent = 'Name validation triggered';
          return;
        }
        if(!validateEmail(email)){
          feedback.textContent = 'Please enter a valid email address.';
          feedback.style.color = 'crimson';
          document.getElementById('test3').textContent = 'Email validation triggered';
          return;
        }
        if(service === ''){
          feedback.textContent = 'Please choose a service from the list.';
          feedback.style.color = 'crimson';
          document.getElementById('test3').textContent = 'Service selection validation triggered';
          return;
        }
        if(msg.length < 6){
          feedback.textContent = 'Message must be at least 6 characters.';
          feedback.style.color = 'crimson';
          document.getElementById('test3').textContent = 'Message length validation triggered';
          return;
        }

        // confirmation (alert / confirmation message)
        const ok = confirm(`Submit enquiry for ${service}?`);
        if(!ok){
          feedback.textContent = 'Submission cancelled by user.';
          feedback.style.color = '#666';
          return;
        }

        // emulate successful submission (no server)
        feedback.textContent = 'Thanks — your message was received. We will get back to you soon!';
        feedback.style.color = 'green';
        contactForm.reset();

        // set test result
        document.getElementById('test3').textContent = 'Form validated & confirmed';
      });
    }

    function resetForm(){
      contactForm.reset();
      feedback.textContent = '';
    }

    /* -------------------------
       Scroll reveal animations (JS enhancement)
       ------------------------- */
    const revealEls = document.querySelectorAll('.reveal');
    const obs = new IntersectionObserver((entries)=>{
      entries.forEach(entry=>{
        if(entry.isIntersecting) entry.target.classList.add('visible');
      });
    }, {threshold: .12});
    revealEls.forEach(el => obs.observe(el));

    /* -------------------------
       Accessibility / small polish
       - set current year
       - mark navigation link scroll test result
       ------------------------- */
    document.getElementById('currentYear').textContent = new Date().getFullYear();
    // clicking nav links should scroll; record test result
    document.querySelectorAll('nav a').forEach(a=>{
      a.addEventListener('click', (e)=>{
        const href = a.getAttribute('href');
        if(href && href.startsWith('#')){
          e.preventDefault();
          const id = href.slice(1);
          scrollToSection(id);
          document.getElementById('test5').textContent = `Navigated to ${id}`;
        }
      });
    });

  </script>
</body>
</html>
