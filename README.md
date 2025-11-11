# Create a folder for the website
website_folder = '/mnt/data/LUSAGE_DIS_Website'
os.makedirs(website_folder, exist_ok=True)

# HTML content (English version)
html_content = """
<!doctype html>
<html lang="en">
<head><img src="<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/85411b92-8ae6-45e5-9b99-1d17fb44898c" />
 alt="LUSAGE_DIS" />
<meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>LUSAGE_DIS — Creative Design Studio</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
<header class="site-header">
  <div class="container header-inner">
    <a class="logo" href="#"><img src="assets/logo-placeholder.png" alt="LUSAGE_DIS logo" /></a>
    <nav class="main-nav" id="mainNav">
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#portfolio">Portfolio</a>
      <a href="#contact">Contact</a>
    </nav>
    <button class="btn-hamburger" id="btnHamburger" aria-label="menu">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>
<section class="hero">
  <div class="container hero-inner">
    <div class="hero-text">
      <h1>LUSAGE_DIS</h1>
      <p class="lead">Creative direction, luxury design, and visual identity — crafted with passion and precision.</p>
      <div class="hero-cta">
        <a class="btn primary" href="#services">Book Now</a>
        <a class="btn ghost" href="#portfolio">View Portfolio</a>
      </div>
    </div>
    <div class="hero-image">
      <img src="assets/hero-placeholder.jpg" alt="Studio preview" />
    </div>
  </div>
</section>
<section id="about" class="section about">
  <div class="container">
    <div class="grid about-grid">
      <div>
        <h2>About the Brand</h2>
        <p>LUSAGE_DIS is a creative studio focused on beauty, design, and modern aesthetics. Our mission is to craft elegant, timeless visual experiences that speak to the soul.</p>
        <ul class="bullets">
          <li>Professional & experienced team</li>
          <li>Personalized approach</li>
          <li>High-quality materials & premium results</li>
        </ul>
      </div>
      <div class="about-stats">
        <div class="stat"><div class="num">8+</div><div class="label">years of experience</div></div>
        <div class="stat"><div class="num">500+</div><div class="label">happy clients</div></div>
        <div class="stat"><div class="num">5</div><div class="label">awards & certifications</div></div>
      </div>
    </div>
  </div>
</section>
<section id="services" class="section services">
  <div class="container">
    <h2 class="section-title">Services</h2>
    <div class="grid services-grid">
      <div class="card"><img src="assets/service1.jpg" alt="Service 1"><h3>Creative Design</h3><p>Brand identity, logo creation, and full design systems tailored for you.</p></div>
      <div class="card"><img src="assets/service2.jpg" alt="Service 2"><h3>Visual Styling</h3><p>From beauty visuals to creative shoots — aesthetic storytelling that inspires.</p></div>
      <div class="card"><img src="assets/service3.jpg" alt="Service 3"><h3>Luxury Branding</h3><p>High-end brand development for studios, artists, and entrepreneurs.</p></div>
    </div>
  </div>
</section>
<section id="portfolio" class="section portfolio">
  <div class="container">
    <h2 class="section-title">Portfolio</h2>
    <div class="portfolio-grid">
      <a class="portfolio-item" href="#"><img src="assets/port1.jpg" alt=""><div class="overlay"><h4>Visual Project</h4><p>Elegant and timeless</p></div></a>
      <a class="portfolio-item" href="#"><img src="assets/port2.jpg" alt=""><div class="overlay"><h4>Brand Identity</h4><p>Luxury & simplicity</p></div></a>
      <a class="portfolio-item" href="#"><img src="assets/port3.jpg" alt=""><div class="overlay"><h4>Beauty Direction</h4><p>Modern, feminine touch</p></div></a>
      <a class="portfolio-item" href="#"><img src="assets/port4.jpg" alt=""><div class="overlay"><h4>Editorial Design</h4><p>Creative storytelling</p></div></a>
    </div>
  </div>
</section>
<section class="section testimonials">
  <div class="container">
    <h2 class="section-title">Testimonials</h2>
    <div class="testimonials-slider" id="testimonials">
      <div class="testi active"><p class="quote">“Absolutely stunning work! The design captured my personality perfectly.”</p><div class="who">— Amanda</div></div>
      <div class="testi"><p class="quote">“A creative genius! My brand feels luxurious and authentic now.”</p><div class="who">— Sophia</div></div>
    </div>
  </div>
</section>
<section id="contact" class="section contact">
  <div class="container contact-inner">
    <div class="contact-form">
      <h2 class="section-title">Book a Session</h2>
      <form id="contactForm" onsubmit="return false;">
        <label>Name<input type="text" name="name" required /></label>
        <label>Email or Phone<input type="text" name="contact" required /></label>
        <label>Message<textarea name="message" rows="4"></textarea></label>
        <button class="btn primary" type="submit" id="sendBtn">Send</button>
      </form>
    </div>
    <div class="contact-info">
      <h3>Contact Info</h3>
      <p>Location: West Hollywood, Los Angeles</p>
      <p>Phone: +1 (XXX) XXX-XXXX</p>
      <p>Email: info@lusage.com</p>
      <div class="map-placeholder">Google Maps or studio image here</div>
    </div>https://share.google/AqQAOhyUm7fzk49MH
  </div>
</section>
<footer class="site-footer">
  <div class="container footer-inner">
    <div>© <span id="year"></span> LUSAGE_DIS. All rights reserved.</div>
    <div class="socials"><a href="#" aria-label="instagram">IG</a><a href="#" aria-label="facebook">FB</a></div>
  </div>
</footer>
<script src="script.js"></script>
</body>
</html>
"""

# CSS content
css_content = """
:root{
  --bg:#ffffff;
  --text:#111;
  --muted:#666;
  --primary:#8b1e3f;
  --accent:#222;
  --container:1200px;
  --radius:10px;
  --gap:24px;
  --font-sans: 'Inter', system-ui, Arial;
  --font-serif: 'Playfair Display', Georgia, serif;
}
*{box-sizing:border-box}
html,body{height:100%}
body{margin:0;font-family:var(--font-sans);color:var(--text);background:var(--bg);-webkit-font-smoothing:antialiased;line-height:1.5}
.container{width:calc(100% - 40px);max-width:var(--container);margin:0 auto;padding:40px 0}
.site-header{position:sticky;top:0;z-index:60;background:rgba(255,255,255,0.9);backdrop-filter: blur(6px);border-bottom:1px solid rgba(0,0,0,0.05)}
.header-inner{display:flex;align-items:center;justify-content:space-between;gap:16px}
.logo img{height:46px}
.main-nav{display:flex;gap:18px}
.main-nav a{color:var(--text);text-decoration:none;font-weight:500}
.btn-hamburger{display:none;background:none;border:0;padding:8px;cursor:pointer}
.btn-hamburger span{display:block;width:22px;height:2px;background:var(--text);margin:4px 0;border-radius:2px}
.hero{position:relative;padding:60px 0;display:flex;align-items:center;background:linear-gradient(180deg, rgba(0,0,0,0.03), transparent)}
.hero-inner{display:flex;gap:40px;align-items:center;justify-content:space-between}
.hero-text{flex:1;max-width:640px}
.hero-text h1{font-family:var(--font-serif);font-size:44px;margin:0 0 12px;letter-spacing:0.4px}
.lead{color:var(--muted);font-size:18px;margin-bottom:18px}
.hero-cta .btn{margin-right:12px}
.hero-image{flex:1;display:flex;align-items:center;justify-content:center}
.hero-image img{width:100%;max-width:520px;border-radius:14px;box-shadow:0 10px 30px rgba(0,0,0,0.08);object-fit:cover}
.section{padding:64px 0}
.section-title{font-family:var(--font-serif);font-size:28px;margin:0 0 24px}
.grid{display:grid;gap:20px}
.about-grid{grid-template-columns:1fr 320px;align-items:center}
.about-stats{display:flex;gap:16px;flex-wrap:wrap}
.stat{background:#fafafa;padding:18px;border-radius:12px;text-align:center;min-width:100px}
.stat .num{font-size:20px;font-weight:700}
.stat .label{color:var(--muted);font-size:13px}
.services-grid{grid-template-columns:repeat(auto-fit,minmax(220px,1fr));display:grid;gap:18px}
.card{border-radius:12px;overflow:hidden;background:#fff;box-shadow:0 6px 18px rgba(0,0,0,0.04);padding-bottom:14px}
.card img{width:100%;height:160px;object-fit:cover;display:block}
.card h3{margin:12px 16px 4px}
.card p{margin:0 16px 12px;color:var(--muted);font-size:14px}
.portfolio-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.portfolio-item{position:relative;overflow:hidden;border-radius:8px;display:block}
.portfolio-item img{width:100%;height:220px;object-fit:cover;display:block}
.portfolio-item .overlay{position:absolute;inset:0;background:linear-gradient(0deg, rgba(0,0,0,0.5), transparent);color:#fff;padding:12px;display:flex;flex-direction:column;justify-content:flex-end;opacity:0;transition:opacity .25s}
.portfolio-item:hover .overlay{opacity:1}
.testimonials-slider{max-width:720px;margin:0 auto;position:relative}
.testi{display:none;padding:20px;text-align:center}
.testi.active{display:block}
.quote{font-size:18px;font-style:italic;color:var(--muted)}
.contact-inner{display:grid;grid-template-columns:1fr 360px;gap:28px;align-items:start}
.contact-form form label{display:block;margin-bottom:12px;font-size:14px}
.contact-form input, .contact-form textarea{width:100%;padding:12px;border:1px solid #e6e6e6;border-radius:8px;font-size:14px}
.map-placeholder{height:180px;border-radius:8px;background:#f4f4f4;display:flex;align-items:center;justify-content:center;color:var(--muted)}
.site-footer{padding:22px 0;border-top:1px solid rgba(0,0,0,0.05);background:#fff}
.footer-inner{display:flex;justify-content:space-between;align-items:center}
.btn{display:inline-block;padding:10px 18px;border-radius:8px;text-decoration:none;font-weight:600}
.btn.primary{background:var(--primary);color:white}
.btn.ghost{background:transparent;border:1px solid rgba(0,0,0,0.08);color:var(--text)}
@media (max-width:900px){.about-grid{grid-template-columns:1fr}.hero-inner{flex-direction:column-reverse;gap:28px}.hero-image img{max-width:100%}.header-inner{padding:8px 0}.main-nav{display:none}.btn-hamburger{display:block}.contact-inner{grid-template-columns:1fr}}
"""

# JS content
js_content = """
document.addEventListener('DOMContentLoaded', function(){
  document.getElementById('year').textContent = new Date().getFullYear();
  const btn = document.getElementById('btnHamburger');
  const nav = document.getElementById('mainNav');
  btn.addEventListener('click', () => {
    nav.classList.toggle('open');
    btn.classList.toggle('open');
    if(nav.classList.contains('open')){
      nav.style.display = 'flex';
      nav.style.flexDirection = 'column';
      nav.style.gap = '12px';
      nav.style.padding = '12px';
    } else {
      nav.style.display = '';
      nav.style.flexDirection = '';
      nav.style.gap = '';
      nav.style.padding = '';
    }
  });
  const slides = document.querySelectorAll('.testi');
  let idx = 0;
  if(slides.length > 1){
    setInterval(()=> {
      slides[idx].classList.remove('active');
      idx = (idx + 1) % slides.length;
      slides[idx].classList.add('active');
    }, 4500);
  }
  const sendBtn = document.getElementById('sendBtn');
  sendBtn && sendBtn.addEventListener('click', () => {
    sendBtn.textContent = 'Sent!';
    sendBtn.disabled = true;
    setTimeout(()=> {
      sendBtn.textContent = 'Send';
      sendBtn.disabled = false;
    }, 2000);
  });
});
"""

# Create assets folder
assets_folder = os.path.join(website_folder, "assets")
os.makedirs(assets_folder, exist_ok=True)

# Create placeholder files
placeholders = ["logo-placeholder.png","hero-placeholder.jpg","service1.jpg","service2.jpg","service3.jpg",
                "port1.jpg","port2.jpg","port3.jpg","port4.jpg"]
for file in placeholders:
    with open(os.path.join(assets_folder,file),"wb") as f:
        f.write(b"")  # empty placeholder

# Save HTML, CSS, JS
with open(os.path.join(website_folder, "index.html"), "w") as f:
    f.write(html_content)
with open(os.path.join(website_folder, "styles.css"), "w") as f:
    f.write(css_content)
with open(os.path.join(website_folder, "script.js"), "w") as f:
    f.write(js_content)

# Create ZIP file
zip_path = '/mnt/data/LUSAGE_DIS_Website.zip'
with zipfile.ZipFile(zip_path, 'w') as zipf:
    for foldername, subfolders, filenames in os.walk(website_folder):
        for filename in filenames:
            file_path = os.path.join(foldername, filename)
            zipf.write(file_path, os.path.relpath(file_path, website_folder))
