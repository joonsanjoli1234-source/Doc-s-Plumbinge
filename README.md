
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Doc's Plumbing | Professional Plumbing Services in McKinney TX</title>
<meta name="description" content="Contact Doc's Plumbing in McKinney, Texas for plumbing service enquiries. Call (844) 578-3019.">

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root{
--navy:#102b46;
--blue:#087ac1;
--sky:#eaf6ff;
--orange:#ff9d38;
--white:#fff;
--text:#647487;
}

*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:Inter,sans-serif;color:var(--navy);line-height:1.7}
.container{width:90%;max-width:1200px;margin:auto}
a{text-decoration:none}
img{display:block;max-width:100%}

.btn{
display:inline-block;
background:var(--blue);
color:white;
padding:14px 25px;
border-radius:6px;
font-weight:800;
font-size:13px;
transition:.3s;
}
.btn:hover{background:var(--navy);transform:translateY(-3px)}
.btn.orange{background:var(--orange);color:var(--navy)}

.topbar{background:var(--navy);color:white;padding:9px 0;font-size:12px}
.topbar .container{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap}
.topbar a{color:white;font-weight:800}

header{background:white;position:sticky;top:0;z-index:100;box-shadow:0 3px 18px #00000012}
.nav{height:82px;display:flex;align-items:center;justify-content:space-between;gap:15px}

.logo{font-size:23px;font-weight:900;color:var(--navy);line-height:1.2}
.logo span{color:var(--blue)}
.logo small{display:block;font-size:9px;letter-spacing:3px;color:var(--text)}

nav{display:flex;gap:24px}
nav a{font-size:12px;font-weight:800;color:var(--navy)}
nav a:hover{color:var(--blue)}

.menu{display:none;background:white;border:1px solid #ddd;padding:8px 13px;font-size:21px}

.hero{
background:linear-gradient(100deg,#eaf6ff 0%,#f7fbff 55%,#d8edfa 100%);
}
.hero-grid{display:grid;grid-template-columns:1fr 1fr;gap:45px;align-items:center;padding:65px 0}

.eyebrow{font-size:12px;letter-spacing:3px;font-weight:900;color:var(--blue)}
.hero h1{font-size:clamp(39px,5vw,63px);line-height:1.12;margin:19px 0;font-weight:900}
.hero h1 span{color:var(--blue)}
.hero p{font-size:15px;color:var(--text);max-width:520px}
.hero-buttons{display:flex;gap:12px;flex-wrap:wrap;margin-top:27px}

.hero-photo{height:450px;position:relative}
.hero-photo img{width:100%;height:100%;object-fit:cover;border-radius:12px}
.photo-label{position:absolute;bottom:20px;left:20px;background:white;padding:14px 20px;border-radius:7px;box-shadow:0 5px 20px #0002}
.photo-label strong{display:block;color:var(--blue)}
.photo-label small{color:var(--text)}

.trust{padding:28px 0;background:white}
.trust-grid{display:grid;grid-template-columns:repeat(3,1fr);text-align:center;gap:15px}
.trust strong{display:block;font-size:22px;color:var(--blue)}
.trust span{font-size:12px;color:var(--text)}

.section{padding:78px 0}
.light{background:#f3f9fd}
.heading{text-align:center;max-width:700px;margin:0 auto 40px}
.heading h2{font-size:35px;line-height:1.2;margin:12px 0}
.heading p{font-size:14px;color:var(--text)}

.service-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:23px}
.service{background:white;border-radius:10px;overflow:hidden;box-shadow:0 5px 25px #102b4610;transition:.3s}
.service:hover{transform:translateY(-5px)}
.service img{height:215px;width:100%;object-fit:cover}
.service-content{padding:23px}
.service h3{font-size:19px;margin-bottom:8px}
.service p{font-size:13px;color:var(--text)}
.service a{display:inline-block;margin-top:15px;font-size:12px;font-weight:900;color:var(--blue)}

.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:50px;align-items:center}
.about-photo img{width:100%;height:430px;object-fit:cover;border-radius:12px}
.about h2{font-size:37px;line-height:1.2;margin:13px 0}
.about p{font-size:14px;color:var(--text);margin:13px 0}
.about ul{list-style:none;margin:20px 0}
.about li{font-size:13px;font-weight:700;margin:10px 0}
.about li:before{content:"✓ ";color:var(--blue);font-weight:900}

.emergency{background:var(--navy);color:white;padding:55px 0}
.emergency .container{display:flex;justify-content:space-between;align-items:center;gap:20px;flex-wrap:wrap}
.emergency h2{font-size:30px}
.emergency p{font-size:13px;color:#d1dfec}

.gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.gallery img{width:100%;height:250px;object-fit:cover;border-radius:10px}

.review{max-width:750px;margin:auto;text-align:center;background:#eff7ff;padding:40px;border-radius:12px}
.stars{font-size:30px;color:#f5a623}
.review h3{font-size:26px}
.review p{font-size:13px;color:var(--text);margin:10px}

.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:25px}
.contact-box{background:white;padding:30px;border-radius:10px;box-shadow:0 5px 25px #0000000c}
.contact-box h3{font-size:23px;margin-bottom:18px}
.contact-box p{font-size:14px;color:var(--text);margin:15px 0}
.contact-box strong{color:var(--navy)}
.contact-box a:not(.btn){color:var(--blue)}
.map{width:100%;height:290px;border:0;border-radius:9px}

footer{background:#091d30;color:#c7d6e3;padding:30px 0;font-size:12px}
footer .container{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px}
footer a{color:white}

@media(max-width:850px){
.hero-grid,.about-grid{grid-template-columns:1fr}
.hero-photo{height:370px}
.service-grid{grid-template-columns:repeat(2,1fr)}
}

@media(max-width:600px){
.nav{height:70px}
.menu{display:block}
nav{display:none;position:absolute;top:70px;left:0;width:100%;background:white;padding:22px;flex-direction:column;gap:18px}
nav.open{display:flex}
.nav>.btn{display:none}
.hero-grid{padding:45px 0}
.hero h1{font-size:40px}
.hero-photo{height:280px}
.trust-grid{grid-template-columns:1fr}
.service-grid,.gallery,.contact-grid{grid-template-columns:1fr}
.section{padding:55px 0}
.heading h2,.about h2{font-size:29px}
.gallery img{height:230px}
}
</style>
</head>

<body>

<div class="topbar">
<div class="container">
<span>Professional Plumbing Services | McKinney, Texas</span>
<span>Call: <a href="tel:+18445783019">(844) 578-3019</a></span>
</div>
</div>

<header>
<div class="container nav">

<a href="#home" class="logo">
DOC'S <span>PLUMBING</span>
<small>PROFESSIONAL PLUMBING SERVICES</small>
</a>

<button class="menu" onclick="document.querySelector('nav').classList.toggle('open')">☰</button>

<nav>
<a href="#home">HOME</a>
<a href="#about">ABOUT</a>
<a href="#services">SERVICES</a>
<a href="#gallery">GALLERY</a>
<a href="#contact">CONTACT</a>
</nav>

<a href="tel:+18445783019" class="btn">☎ CALL NOW</a>

</div>
</header>

<section class="hero" id="home">
<div class="container hero-grid">

<div>
<div class="eyebrow">YOUR LOCAL PLUMBING RESOURCE</div>

<h1>Reliable Plumbing. <span>Better Living.</span></h1>

<p>
Welcome to Doc's Plumbing in McKinney, Texas.
Get in touch with our team for plumbing enquiries,
service information and assistance with your plumbing needs.
</p>

<div class="hero-buttons">
<a href="tel:+18445783019" class="btn">☎ (844) 578-3019</a>
<a href="#services" class="btn orange">EXPLORE SERVICES</a>
</div>
</div>

<div class="hero-photo">
<img src="https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&w=1600&q=90" alt="Professional plumber working on plumbing pipes">
<div class="photo-label">
<strong>Doc's Plumbing</strong>
<small>McKinney, Texas</small>
</div>
</div>

</div>
</section>

<section class="trust">
<div class="container trust-grid">
<div>
<strong>5.0 ★★★★★</strong>
<span>Google Business Rating</span>
</div>
<div>
<strong>15 Reviews</strong>
<span>Google Customer Reviews</span>
</div>
<div>
<strong>Local Business</strong>
<span>McKinney, Texas</span>
</div>
</div>
</section>

<section class="section light" id="services">
<div class="container">

<div class="heading">
<div class="eyebrow">OUR PLUMBING SERVICES</div>
<h2>Plumbing Services For Your Needs</h2>
<p>Explore common plumbing service categories. Contact Doc's Plumbing to confirm availability.</p>
</div>

<div class="service-grid">

<div class="service">
<img loading="lazy" src="https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&w=1000&q=90" alt="Plumber repairing pipes">
<div class="service-content">
<h3>Pipe Repair</h3>
<p>Ask about plumbing pipe repairs and solutions for pipe-related problems.</p>
<a href="tel:+18445783019">CALL FOR INFORMATION →</a>
</div>
</div>

<div class="service">
<img loading="lazy" src="https://images.unsplash.com/photo-1620626011761-996317b8d101?auto=format&fit=crop&w=1000&q=90" alt="Modern bathroom plumbing fixtures">
<div class="service-content">
<h3>Bathroom Plumbing</h3>
<p>Get in touch about bathroom plumbing fixtures and related services.</p>
<a href="tel:+18445783019">CALL FOR INFORMATION →</a>
</div>
</div>

<div class="service">
<img loading="lazy" src="https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&w=1000&q=90" alt="Kitchen sink and plumbing">
<div class="service-content">
<h3>Kitchen Plumbing</h3>
<p>Explore assistance with kitchen sinks, faucets and plumbing fixtures.</p>
<a href="tel:+18445783019">CALL FOR INFORMATION →</a>
</div>
</div>

<div class="service">
<img loading="lazy" src="https://images.unsplash.com/photo-1600566753086-00f18fb6b3ea?auto=format&fit=crop&w=1000&q=90" alt="Residential home interior">
<div class="service-content">
<h3>Residential Plumbing</h3>
<p>Ask about plumbing services for residential properties.</p>
<a href="tel:+18445783019">CALL FOR INFORMATION →</a>
</div>
</div>

<div class="service">
<img loading="lazy" src="https://images.unsplash.com/photo-1558618666-fcd25c85cd64?auto=format&fit=crop&w=1000&q=90" alt="Professional plumbing tools">
<div class="service-content">
<h3>Plumbing Maintenance</h3>
<p>Discuss plumbing maintenance and general system concerns.</p>
<a href="tel:+18445783019">CALL FOR INFORMATION →</a>
</div>
</div>

<div class="service">
<img loading="lazy" src="https://images.unsplash.com/photo-1621905251189-08b45d6a269e?auto=format&fit=crop&w=1000&q=90" alt="Professional home service technician">
<div class="service-content">
<h3>Plumbing Assistance</h3>
<p>Contact the business to discuss your plumbing service requirements.</p>
<a href="tel:+18445783019">CALL FOR INFORMATION →</a>
</div>
</div>

</div>
</div>
</section>

<section class="section" id="about">
<div class="container about-grid">

<div class="about-photo">
<img loading="lazy" src="https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&w=1400&q=90" alt="Plumbing professional working">
</div>

<div class="about">
<div class="eyebrow">ABOUT DOC'S PLUMBING</div>
<h2>Your Local Plumbing Business In McKinney</h2>

<p>
Doc's Plumbing is a plumbing business located in McKinney, Texas.
Our website makes it easy for visitors to find business information
and contact details.
</p>

<p>
Whether you have a plumbing question or want to enquire about
available services, contact our team directly.
</p>

<ul>
<li>Located in McKinney, Texas</li>
<li>Direct Phone Contact</li>
<li>Plumbing Service Enquiries</li>
<li>Convenient Business Information</li>
</ul>

<a class="btn" href="tel:+18445783019">CONTACT DOC'S PLUMBING</a>
</div>

</div>
</section>

<section class="emergency">
<div class="container">
<div>
<h2>Need Plumbing Assistance?</h2>
<p>Contact Doc's Plumbing to discuss your plumbing needs.</p>
</div>
<a class="btn orange" href="tel:+18445783019">☎ CALL (844) 578-3019</a>
</div>
</section>

<section class="section light" id="gallery">
<div class="container">

<div class="heading">
<div class="eyebrow">OUR GALLERY</div>
<h2>Plumbing Work & Equipment</h2>
<p>Explore plumbing-related photography and professional tools.</p>
</div>

<div class="gallery">
<img loading="lazy" src="https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&w=1200&q=90" alt="Plumber working with pipes">
<img loading="lazy" src="https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&w=1200&q=90" alt="Kitchen sink plumbing">
<img loading="lazy" src="https://images.unsplash.com/photo-1620626011761-996317b8d101?auto=format&fit=crop&w=1200&q=90" alt="Bathroom fixtures">
</div>

</div>
</section>

<section class="section">
<div class="container">

<div class="heading">
<div class="eyebrow">CUSTOMER FEEDBACK</div>
<h2>Trusted Local Business</h2>
</div>

<div class="review">
<div class="stars">★★★★★</div>
<h3>5.0 / 5.0</h3>
<p>15 Google reviews displayed on the Doc's Plumbing business profile.</p>
<br>
<a class="btn" href="https://www.google.com/search?q=Doc%27s+Plumbing+McKinney+Texas" target="_blank" rel="noopener">VIEW GOOGLE BUSINESS</a>
</div>

</div>
</section>

<section class="section light" id="contact">
<div class="container">

<div class="heading">
<div class="eyebrow">CONTACT US</div>
<h2>Get In Touch With Doc's Plumbing</h2>
<p>Call us or find our business location in McKinney, Texas.</p>
</div>

<div class="contact-grid">

<div class="contact-box">
<h3>Business Information</h3>

<p><strong>Business Name</strong><br>Doc's Plumbing</p>

<p><strong>Phone Number</strong><br>
<a href="tel:+18445783019">(844) 578-3019</a></p>

<p><strong>Address</strong><br>
3487 Co Rd 317,<br>
McKinney, TX 75069</p>

<p><strong>Google Rating</strong><br>5.0 ★★★★★ (15 Reviews)</p>

<p><strong>Business Hours</strong><br>Please check Google for current hours.</p>

<a class="btn" href="tel:+18445783019">☎ CALL NOW</a>
</div>

<div class="contact-box">
<h3>Find Our Location</h3>

<p>3487 Co Rd 317, McKinney, TX 75069</p>

<iframe class="map"
loading="lazy"
title="Doc's Plumbing location"
src="https://maps.google.com/maps?q=3487%20Co%20Rd%20317%2C%20McKinney%2C%20TX%2075069&output=embed">
</iframe>

<p>
<a target="_blank" rel="noopener"
href="https://www.google.com/maps/search/?api=1&query=3487+Co+Rd+317+McKinney+TX+75069">
OPEN GOOGLE MAPS →
</a>
</p>

</div>
</div>
</div>
</section>

<footer>
<div class="container">
<span>© <span id="year"></span> Doc's Plumbing. All Rights Reserved.</span>
<span>McKinney, Texas | <a href="tel:+18445783019">(844) 578-3019</a></span>
</div>
</footer>

<script>
document.getElementById("year").textContent=new Date().getFullYear();

document.querySelectorAll("nav a").forEach(function(link){
link.addEventListener("click",function(){
document.querySelector("nav").classList.remove("open");
});
});
</script>

</body>
</html>
