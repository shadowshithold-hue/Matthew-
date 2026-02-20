<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Saba Beauty Parlour – Karachi | Affordable Bridal & Beauty Services</title>
<meta name="description" content="Best beauty parlour in Karachi. Affordable bridal makeup, facial, hair styling & more. Trusted by Karachi families. Book now on WhatsApp!">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --blush: #F2C4CE;
    --rose: #E8A0AE;
    --deep-rose: #C97B8C;
    --cream: #FDF6F0;
    --beige: #F5EDE4;
    --gold: #C9A96E;
    --gold-light: #E8D5B0;
    --lavender: #DDD0E8;
    --text-dark: #3D2C35;
    --text-mid: #6B4E5A;
    --text-light: #9A7A87;
    --white: #FFFFFF;
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  html { scroll-behavior:smooth; }
  body {
    font-family: 'Poppins', sans-serif;
    background: var(--cream);
    color: var(--text-dark);
    overflow-x: hidden;
  }
  h1,h2,h3,h4 { font-family: 'Playfair Display', serif; }

  /* ── NAV ── */
  nav {
    position: fixed; top:0; width:100%; z-index:1000;
    background: rgba(253,246,240,0.96);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--gold-light);
    padding: 0 5%;
    display: flex; align-items:center; justify-content:space-between;
    height: 70px;
  }
  .nav-logo { display:flex; align-items:center; gap:10px; }
  .nav-logo .logo-icon { font-size:1.5rem; }
  .nav-logo h3 {
    font-family: 'Playfair Display', serif;
    color: var(--deep-rose);
    font-size: 1.1rem;
    line-height: 1.2;
  }
  .nav-logo span { color: var(--gold); font-size:0.7rem; letter-spacing:2px; text-transform:uppercase; font-family:'Poppins',sans-serif; font-weight:400; display:block; }
  .nav-links { display:flex; gap:28px; list-style:none; }
  .nav-links a { text-decoration:none; color:var(--text-mid); font-size:0.85rem; font-weight:500; transition:color 0.2s; }
  .nav-links a:hover { color:var(--deep-rose); }
  .nav-cta {
    background: var(--deep-rose);
    color: white;
    border:none; border-radius:25px;
    padding: 10px 22px;
    font-family:'Poppins',sans-serif; font-size:0.83rem; font-weight:600;
    cursor:pointer; transition:all 0.3s;
    text-decoration:none;
  }
  .nav-cta:hover { background:var(--gold); transform:translateY(-1px); }
  .hamburger { display:none; flex-direction:column; gap:5px; cursor:pointer; }
  .hamburger span { width:24px; height:2px; background:var(--deep-rose); display:block; transition:0.3s; }
  .mobile-menu { display:none; position:fixed; top:70px; left:0; width:100%; background:var(--cream); padding:20px 5%; z-index:999; border-bottom:1px solid var(--gold-light); flex-direction:column; gap:16px; }
  .mobile-menu a { text-decoration:none; color:var(--text-mid); font-size:0.9rem; font-weight:500; padding:8px 0; border-bottom:1px solid var(--beige); }
  .mobile-menu.open { display:flex; }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    background: linear-gradient(135deg, #FDF0F5 0%, #F5EDE4 40%, #EDE0F0 100%);
    display: flex; align-items:center;
    padding: 100px 5% 60px;
    position: relative; overflow:hidden;
  }
  .hero::before {
    content:'';
    position:absolute; top:-100px; right:-100px;
    width:600px; height:600px;
    background: radial-gradient(circle, rgba(242,196,206,0.4) 0%, transparent 70%);
    border-radius:50%;
  }
  .hero::after {
    content:'';
    position:absolute; bottom:-80px; left:-80px;
    width:400px; height:400px;
    background: radial-gradient(circle, rgba(221,208,232,0.5) 0%, transparent 70%);
    border-radius:50%;
  }
  .hero-inner { display:grid; grid-template-columns:1fr 1fr; gap:60px; align-items:center; max-width:1200px; margin:0 auto; width:100%; position:relative; z-index:1; }
  .hero-badge {
    display:inline-flex; align-items:center; gap:8px;
    background: var(--white); border:1px solid var(--gold-light);
    padding: 7px 16px; border-radius:25px;
    font-size:0.75rem; color:var(--gold); font-weight:600; letter-spacing:1px;
    margin-bottom:20px;
    animation: fadeInUp 0.6s ease forwards;
  }
  .hero h1 {
    font-size: clamp(2.2rem, 4vw, 3.2rem);
    color: var(--text-dark);
    line-height: 1.2;
    margin-bottom:16px;
    animation: fadeInUp 0.8s ease 0.1s both;
  }
  .hero h1 em { color:var(--deep-rose); font-style:normal; }
  .hero p {
    font-size:1.05rem; color:var(--text-mid);
    margin-bottom:36px; line-height:1.7;
    animation: fadeInUp 0.8s ease 0.2s both;
  }
  .hero-btns { display:flex; flex-wrap:wrap; gap:14px; animation: fadeInUp 0.8s ease 0.3s both; }
  .btn-primary {
    background: var(--deep-rose); color:white;
    padding:14px 30px; border-radius:30px;
    font-size:0.9rem; font-weight:600;
    border:none; cursor:pointer; text-decoration:none;
    transition:all 0.3s; display:inline-flex; align-items:center; gap:8px;
  }
  .btn-primary:hover { background:var(--gold); transform:translateY(-2px); box-shadow:0 8px 25px rgba(201,123,140,0.35); }
  .btn-secondary {
    background:transparent; color:var(--deep-rose);
    padding:14px 30px; border-radius:30px;
    font-size:0.9rem; font-weight:600;
    border:2px solid var(--deep-rose); cursor:pointer; text-decoration:none;
    transition:all 0.3s; display:inline-flex; align-items:center; gap:8px;
  }
  .btn-secondary:hover { background:var(--deep-rose); color:white; transform:translateY(-2px); }
  .btn-whatsapp {
    background:#25D366; color:white;
    padding:14px 24px; border-radius:30px;
    font-size:0.9rem; font-weight:600;
    border:none; cursor:pointer; text-decoration:none;
    transition:all 0.3s; display:inline-flex; align-items:center; gap:8px;
  }
  .btn-whatsapp:hover { background:#1ebe5a; transform:translateY(-2px); }

  .hero-visual {
    position:relative; animation: fadeInRight 1s ease 0.2s both;
  }
  .hero-card {
    background:white; border-radius:24px;
    padding:40px 36px;
    box-shadow: 0 20px 60px rgba(201,123,140,0.15);
    border:1px solid var(--gold-light);
    text-align:center; position:relative; overflow:hidden;
  }
  .hero-card::before {
    content:'';
    position:absolute; top:0; left:0; right:0; height:4px;
    background:linear-gradient(90deg, var(--blush), var(--gold), var(--lavender));
  }
  .hero-emoji { font-size:5rem; margin-bottom:16px; display:block; }
  .hero-card h3 { font-size:1.4rem; color:var(--deep-rose); margin-bottom:8px; }
  .hero-card p { color:var(--text-light); font-size:0.9rem; margin-bottom:24px; }
  .hero-stats { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  .stat-box { background:var(--cream); border-radius:14px; padding:16px; }
  .stat-box .num { font-family:'Playfair Display',serif; font-size:1.6rem; color:var(--deep-rose); font-weight:700; }
  .stat-box .lbl { font-size:0.75rem; color:var(--text-light); }

  /* ── FLOATING ── */
  .whatsapp-float {
    position:fixed; bottom:24px; right:24px; z-index:9999;
    background:#25D366; color:white;
    width:58px; height:58px; border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    font-size:1.6rem; text-decoration:none;
    box-shadow:0 6px 25px rgba(37,211,102,0.4);
    animation:pulse 2s infinite;
  }
  @keyframes pulse { 0%,100%{ box-shadow:0 6px 25px rgba(37,211,102,0.4); } 50%{ box-shadow:0 6px 35px rgba(37,211,102,0.7); } }
  .sticky-book {
    position:fixed; bottom:24px; left:24px; z-index:9999;
    background:var(--deep-rose); color:white;
    padding:12px 22px; border-radius:30px;
    font-size:0.85rem; font-weight:600; text-decoration:none;
    box-shadow:0 6px 20px rgba(201,123,140,0.4);
    display:flex; align-items:center; gap:8px;
    transition:all 0.3s;
  }
  .sticky-book:hover { background:var(--gold); transform:translateY(-2px); }

  /* ── SECTIONS ── */
  section { padding:80px 5%; }
  .section-tag {
    display:inline-flex; align-items:center; gap:8px;
    color:var(--gold); font-size:0.75rem; font-weight:600; letter-spacing:2px; text-transform:uppercase;
    margin-bottom:12px;
  }
  .section-tag::before, .section-tag::after { content:'—'; }
  .section-title { font-size:clamp(1.8rem,3vw,2.5rem); color:var(--text-dark); margin-bottom:16px; }
  .section-sub { color:var(--text-light); font-size:1rem; max-width:560px; line-height:1.7; }
  .container { max-width:1200px; margin:0 auto; }

  /* ── ABOUT ── */
  .about { background:var(--white); }
  .about-inner { display:grid; grid-template-columns:1fr 1fr; gap:70px; align-items:center; }
  .about-img-block { position:relative; }
  .about-img-placeholder {
    width:100%; aspect-ratio:4/5; border-radius:24px;
    background:linear-gradient(135deg, var(--blush), var(--lavender));
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    font-size:5rem; gap:12px;
    border:3px solid var(--gold-light);
  }
  .about-img-placeholder span { font-family:'Playfair Display',serif; font-size:1rem; color:var(--text-mid); }
  .experience-badge {
    position:absolute; bottom:-20px; right:-20px;
    background:var(--deep-rose); color:white;
    width:100px; height:100px; border-radius:50%;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    font-family:'Playfair Display',serif;
    box-shadow:0 8px 24px rgba(201,123,140,0.4);
  }
  .experience-badge .yr { font-size:1.8rem; font-weight:700; line-height:1; }
  .experience-badge .txt { font-size:0.6rem; font-family:'Poppins',sans-serif; text-align:center; line-height:1.3; }
  .about-perks { list-style:none; margin-top:28px; display:grid; gap:14px; }
  .about-perks li { display:flex; align-items:center; gap:12px; font-size:0.9rem; color:var(--text-mid); }
  .perk-icon { width:36px; height:36px; border-radius:50%; background:var(--cream); display:flex; align-items:center; justify-content:center; font-size:1rem; flex-shrink:0; }

  /* ── SERVICES ── */
  .services-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(280px,1fr)); gap:24px; margin-top:48px; }
  .service-card {
    background:white; border-radius:20px; padding:30px 26px;
    border:1px solid var(--gold-light);
    transition:all 0.35s; position:relative; overflow:hidden;
  }
  .service-card::before {
    content:''; position:absolute; top:0; left:0; right:0; height:3px;
    background:linear-gradient(90deg, var(--blush), var(--gold));
    transform:scaleX(0); transform-origin:left; transition:transform 0.35s;
  }
  .service-card:hover { transform:translateY(-6px); box-shadow:0 16px 40px rgba(201,123,140,0.15); }
  .service-card:hover::before { transform:scaleX(1); }
  .svc-icon { font-size:2.2rem; margin-bottom:16px; }
  .svc-name { font-family:'Playfair Display',serif; font-size:1.2rem; color:var(--text-dark); margin-bottom:8px; }
  .svc-desc { font-size:0.85rem; color:var(--text-light); margin-bottom:16px; line-height:1.6; }
  .svc-price { color:var(--deep-rose); font-weight:700; font-size:1rem; margin-bottom:18px; }
  .svc-price span { font-size:0.8rem; font-weight:400; color:var(--text-light); }
  .btn-sm {
    background:var(--cream); color:var(--deep-rose);
    padding:9px 20px; border-radius:20px;
    font-size:0.82rem; font-weight:600; border:1px solid var(--blush);
    cursor:pointer; text-decoration:none; display:inline-block;
    transition:all 0.3s;
  }
  .btn-sm:hover { background:var(--deep-rose); color:white; border-color:var(--deep-rose); }

  /* ── BRIDAL ── */
  .bridal { background:linear-gradient(135deg, #FDF0F5, #F0EAF8); }
  .bridal-grid { display:grid; grid-template-columns:1fr 1fr; gap:60px; align-items:center; margin-top:48px; }
  .bridal-packages { display:grid; gap:16px; }
  .bridal-pkg {
    background:white; border-radius:16px; padding:20px 22px;
    border:1px solid var(--gold-light);
    display:flex; justify-content:space-between; align-items:center;
    transition:all 0.3s;
  }
  .bridal-pkg:hover { transform:translateX(6px); border-color:var(--rose); }
  .bridal-pkg-left { display:flex; align-items:center; gap:14px; }
  .bridal-pkg-icon { font-size:1.5rem; }
  .bridal-pkg h4 { font-size:0.95rem; color:var(--text-dark); }
  .bridal-pkg p { font-size:0.78rem; color:var(--text-light); }
  .bridal-pkg-price { color:var(--deep-rose); font-weight:700; font-size:1rem; white-space:nowrap; }
  .bridal-gallery {
    display:grid; grid-template-columns:1fr 1fr; gap:12px;
  }
  .gallery-thumb {
    border-radius:16px; aspect-ratio:1;
    display:flex; align-items:center; justify-content:center;
    font-size:2.8rem;
    border:2px solid var(--gold-light);
  }
  .gt1 { background:linear-gradient(135deg,#F2C4CE,#E8A0AE); }
  .gt2 { background:linear-gradient(135deg,#DDD0E8,#C5B0DC); }
  .gt3 { background:linear-gradient(135deg,#F5EDE4,#E8D5B0); }
  .gt4 { background:linear-gradient(135deg,#FCE4EC,#F48FB1); }
  .testimonials-small { margin-top:24px; display:grid; gap:12px; }
  .testi-small {
    background:white; border-radius:14px; padding:16px;
    border-left:3px solid var(--deep-rose);
  }
  .testi-small .stars { color:#FFB800; font-size:0.85rem; margin-bottom:6px; }
  .testi-small p { font-size:0.82rem; color:var(--text-mid); font-style:italic; margin-bottom:8px; }
  .testi-small .name { font-size:0.78rem; color:var(--text-light); font-weight:600; }

  /* ── WHY CHOOSE ── */
  .why { background:var(--white); }
  .why-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:24px; margin-top:48px; }
  .why-card {
    text-align:center; padding:32px 20px; border-radius:20px;
    background:var(--cream); border:1px solid var(--gold-light);
    transition:all 0.3s;
  }
  .why-card:hover { background:var(--deep-rose); transform:translateY(-4px); }
  .why-card:hover h4, .why-card:hover p { color:white; }
  .why-icon { font-size:2rem; margin-bottom:14px; }
  .why-card h4 { font-size:1rem; color:var(--text-dark); margin-bottom:8px; }
  .why-card p { font-size:0.82rem; color:var(--text-light); line-height:1.6; }

  /* ── TESTIMONIALS ── */
  .testimonials { background:var(--beige); }
  .testi-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(280px,1fr)); gap:22px; margin-top:48px; }
  .testi-card {
    background:white; border-radius:20px; padding:28px;
    border:1px solid var(--gold-light); position:relative;
  }
  .testi-card::before { content:'"'; font-family:'Playfair Display',serif; font-size:5rem; color:var(--blush); position:absolute; top:8px; left:20px; line-height:1; }
  .testi-stars { color:#FFB800; font-size:0.9rem; margin-bottom:12px; }
  .testi-text { font-size:0.88rem; color:var(--text-mid); line-height:1.7; margin-bottom:16px; padding-top:20px; }
  .testi-person { display:flex; align-items:center; gap:12px; }
  .testi-avatar { width:42px; height:42px; border-radius:50%; background:linear-gradient(135deg,var(--blush),var(--lavender)); display:flex; align-items:center; justify-content:center; font-size:1.2rem; }
  .testi-name { font-weight:600; font-size:0.85rem; color:var(--text-dark); }
  .testi-loc { font-size:0.75rem; color:var(--text-light); }

  /* ── GALLERY ── */
  .gallery { background:white; }
  .gallery-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:14px; margin-top:48px; }
  .gallery-item {
    border-radius:16px; aspect-ratio:1;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    font-size:2.5rem; position:relative; overflow:hidden;
    cursor:pointer; transition:transform 0.3s;
  }
  .gallery-item:hover { transform:scale(1.03); }
  .gallery-item:hover .gallery-overlay { opacity:1; }
  .gallery-item span { font-size:0.78rem; color:var(--text-mid); margin-top:8px; font-weight:500; }
  .gi1 { background:linear-gradient(135deg,#FCE4EC,#F8BBD9); }
  .gi2 { background:linear-gradient(135deg,#EDE7F6,#D1C4E9); }
  .gi3 { background:linear-gradient(135deg,#FFF8E1,#FFE082); }
  .gi4 { background:linear-gradient(135deg,#E8F5E9,#A5D6A7); }
  .gi5 { background:linear-gradient(135deg,#FCE4EC,#EF9A9A); }
  .gi6 { background:linear-gradient(135deg,#E3F2FD,#90CAF9); }
  .gallery-item.large { grid-column:span 2; aspect-ratio:2/1; }
  .gallery-overlay {
    position:absolute; inset:0;
    background:rgba(201,123,140,0.85);
    display:flex; align-items:center; justify-content:center;
    color:white; font-size:0.85rem; font-weight:600;
    opacity:0; transition:opacity 0.3s;
    border-radius:16px;
  }

  /* ── OFFERS ── */
  .offers { background:linear-gradient(135deg,var(--blush),var(--lavender)); }
  .offers .section-title { color:var(--text-dark); }
  .offers-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(240px,1fr)); gap:20px; margin-top:40px; }
  .offer-card {
    background:white; border-radius:20px; padding:28px;
    text-align:center; border:2px solid transparent;
    transition:all 0.3s; position:relative; overflow:hidden;
  }
  .offer-card:hover { border-color:var(--gold); transform:translateY(-4px); }
  .offer-badge {
    position:absolute; top:14px; right:14px;
    background:var(--deep-rose); color:white;
    padding:3px 10px; border-radius:20px;
    font-size:0.7rem; font-weight:700;
  }
  .offer-icon { font-size:2.2rem; margin-bottom:14px; }
  .offer-card h4 { font-size:1rem; color:var(--text-dark); margin-bottom:8px; }
  .offer-card p { font-size:0.82rem; color:var(--text-light); line-height:1.6; }
  .offer-card .discount { font-size:1.3rem; color:var(--deep-rose); font-weight:700; margin-top:10px; font-family:'Playfair Display',serif; }

  /* ── CONTACT ── */
  .contact { background:var(--cream); }
  .contact-inner { display:grid; grid-template-columns:1fr 1fr; gap:60px; }
  .contact-info h3 { font-size:1.5rem; margin-bottom:20px; color:var(--text-dark); }
  .contact-detail { display:flex; align-items:flex-start; gap:14px; margin-bottom:20px; }
  .contact-icon { width:42px; height:42px; background:var(--blush); border-radius:10px; display:flex; align-items:center; justify-content:center; font-size:1.1rem; flex-shrink:0; }
  .contact-detail h4 { font-size:0.88rem; color:var(--text-dark); font-weight:600; margin-bottom:3px; }
  .contact-detail p { font-size:0.82rem; color:var(--text-light); }
  .hours-grid { background:white; border-radius:16px; padding:20px; margin-top:20px; border:1px solid var(--gold-light); }
  .hour-row { display:flex; justify-content:space-between; padding:8px 0; border-bottom:1px solid var(--beige); font-size:0.83rem; }
  .hour-row:last-child { border:none; }
  .hour-row .day { color:var(--text-mid); }
  .hour-row .time { color:var(--deep-rose); font-weight:600; }
  .form-card { background:white; border-radius:24px; padding:36px; border:1px solid var(--gold-light); box-shadow:0 8px 30px rgba(201,123,140,0.1); }
  .form-card h3 { font-size:1.4rem; color:var(--text-dark); margin-bottom:24px; }
  .form-group { margin-bottom:18px; }
  .form-group label { display:block; font-size:0.82rem; color:var(--text-mid); margin-bottom:6px; font-weight:500; }
  .form-group input, .form-group select, .form-group textarea {
    width:100%; padding:12px 16px;
    border:1.5px solid var(--gold-light); border-radius:12px;
    font-family:'Poppins',sans-serif; font-size:0.88rem;
    background:var(--cream); color:var(--text-dark);
    transition:border-color 0.2s; outline:none;
  }
  .form-group input:focus, .form-group select:focus, .form-group textarea:focus { border-color:var(--deep-rose); background:white; }
  .form-grid-2 { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
  .btn-submit {
    width:100%; background:var(--deep-rose); color:white;
    padding:14px; border-radius:30px; border:none;
    font-size:0.95rem; font-weight:600; cursor:pointer;
    font-family:'Poppins',sans-serif; transition:all 0.3s;
    margin-top:4px;
  }
  .btn-submit:hover { background:var(--gold); transform:translateY(-1px); }
  .whatsapp-btn-full {
    display:flex; align-items:center; justify-content:center; gap:10px;
    width:100%; background:#25D366; color🧑‍🦳# Matthew-
