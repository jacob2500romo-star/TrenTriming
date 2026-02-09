# TrenTriming
Lawn care company 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tren Trimming | Premium Lawn Care Baytown</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<style>
:root {
    --primary: #1b5e20; /* Green */
    --secondary: #2d3436; /* Dark gray */
    --white: #ffffff;
    --light-gray: #f8faf8;
    --glass: rgba(255, 255, 255, 0.95);
}
* { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
body { background-color: var(--light-gray); color: var(--secondary); line-height: 1.6; }

/* NAVIGATION */
nav { position: fixed; width: 100%; top: 0; z-index: 1000; background: var(--glass); backdrop-filter: blur(12px); display: flex; justify-content: space-between; align-items: center; padding: 12px 5%; border-bottom: 1px solid rgba(0,0,0,0.08); }
.logo img { height: 45px; }
.nav-links a { text-decoration: none; color: var(--primary); font-weight: 700; font-size: 0.85rem; text-transform: uppercase; margin-left: 20px; transition: 0.3s; }
.nav-links a:hover { color: #144618; }

/* HERO */
header { height: 85vh; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; color: var(--white); background: linear-gradient(rgba(0,0,0,0.55), rgba(0,0,0,0.65)), url('https://images.unsplash.com/photo-1501004318641-b39e6451bec6?auto=format&fit=crop&w=1950&q=80') center/cover; padding: 20px; }
header h1 { font-size: clamp(2.5rem, 7vw, 4rem); font-weight: 900; line-height: 1.1; margin-bottom: 15px; }
header p { font-size: 1.25rem; max-width: 600px; margin-bottom: 35px; }
.btn { background: var(--primary); color: white; padding: 18px 40px; border-radius: 50px; font-weight: 800; text-decoration: none; display: inline-flex; align-items: center; gap: 10px; transition: 0.3s; border: none; cursor: pointer; }
.btn:hover { transform: translateY(-3px); background: #144618; }

/* SHARE CARD */
.share-container { max-width: 550px; margin: -60px auto 60px; padding: 0 20px; position: relative; z-index: 10; }
.share-card { background: white; padding: 30px; border-radius: 20px; text-align: center; box-shadow: 0 20px 50px rgba(0,0,0,0.12); }
.copy-box { display: flex; background: #f1f3f1; padding: 8px; border-radius: 12px; margin-top: 20px; border: 1px solid #e0e0e0; }
.copy-box input { border: none; background: transparent; padding: 10px; width: 100%; font-weight: 600; color: #555; }

/* SECTIONS */
section { padding: 80px 20px; max-width: 1100px; margin: 0 auto; }
h2 { text-align: center; font-size: 2.5rem; margin-bottom: 50px; color: var(--primary); }

/* CARDS */
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 25px; }
.card { background: white; padding: 40px; border-radius: 20px; transition: 0.3s; border: 1px solid rgba(0,0,0,0.05); text-align: center; }
.card i { font-size: 3rem; color: var(--primary); margin-bottom: 20px; }
.price-tag { display: inline-block; background: #e8f5e9; color: var(--primary); padding: 5px 15px; border-radius: 20px; font-weight: 800; margin-top: 15px; }

/* FORM */
.form-box { background: white; padding: 40px; border-radius: 24px; box-shadow: 0 10px 30px rgba(0,0,0,0.05); }
input, select, textarea { width: 100%; padding: 16px; border: 2px solid #eee; border-radius: 14px; font-size: 1rem; background: #fafafa; margin-bottom: 20px; }
input:focus { border-color: var(--primary); outline: none; background: #fff; }

/* FLOATING CALL BUTTON */
.float-call { position: fixed; bottom: 30px; right: 30px; background: var(--primary); color: white; width: 65px; height: 65px; border-radius: 50%; display: flex; align-items: center; justify-content: center; box-shadow: 0 10px 30px rgba(0,0,0,0.3); font-size: 1.5rem; z-index: 1001; transition: 0.3s; }
.float-call:hover { transform: translateY(-5px); }

/* BEFORE/AFTER GALLERY */
.gallery { display: flex; flex-wrap: wrap; gap: 20px; justify-content: center; margin-bottom: 60px; }
.gallery-item { position: relative; width: 300px; height: 200px; overflow: hidden; border-radius: 20px; cursor: pointer; box-shadow: 0 10px 25px rgba(0,0,0,0.15); transition: transform 0.3s; }
.gallery-item img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform 0.5s ease; }
.gallery-item:hover img { transform: scale(1.05); }
.before-label, .after-label { position: absolute; top: 10px; left: 10px; background: var(--primary); color: white; padding: 5px 12px; border-radius: 12px; font-weight: bold; font-size: 0.85rem; }

/* TESTIMONIAL SLIDER */
.slider { max-width: 900px; margin: 0 auto 80px; position: relative; overflow: hidden; border-radius: 20px; }
.slides { display: flex; transition: transform 0.5s ease-in-out; }
.slide { min-width: 100%; padding: 40px; background: #fff; box-shadow: 0 10px 30px rgba(0,0,0,0.08); border-radius: 20px; text-align: center; }
.slide p { font-size: 1rem; color: #444; margin-bottom: 20px; }
.slide h4 { color: var(--primary); font-size: 1.1rem; font-weight: 700; }

@media (max-width: 768px) {
    .nav-links { display: none; }
    header h1 { font-size: 2.8rem; }
    .gallery-item { width: 100%; height: 250px; }
}
</style>
</head>
<body>

<nav>
    <div class="logo"><img src="logo.png" alt="Tren Trimming"></div>
    <div class="nav-links">
        <a href="#services">Services</a>
        <a href="#contact">Estimate</a>
        <a href="mailto:jacob2500romo@icloud.com">Email Us</a>
    </div>
</nav>

<header>
    <h1>Precision Cuts.<br>Proven Reliability.</h1>
    <p>Professional maintenance for Baytown & Mont Belvieu lawns.</p>
    <a href="#contact" class="btn">GET A FREE QUOTE</a>
</header>

<div class="share-container">
    <div class="share-card">
        <h4 style="color: var(--primary); text-transform: uppercase; letter-spacing: 1px; font-size: 0.8rem;">Share Business Link</h4>
        <div class="copy-box">
            <input type="text" value="https://trentrimming.com" id="siteLink" readonly>
            <button onclick="copyLink()" class="btn" style="padding: 10px 20px; font-size: 0.9rem; box-shadow: none;">COPY</button>
        </div>
    </div>
</div>

<section id="services">
    <h2>Elite Lawn Care</h2>
    <div class="grid">
        <div class="card">
            <i class="fas fa-calendar-alt"></i>
            <h3>Monthly Subscription</h3>
            <p>Reliable weekly service. 4 cuts per month locked into your schedule.</p>
            <span class="price-tag">$100/mo*</span>
        </div>
        <div class="card">
            <i class="fas fa-hand-holding-usd"></i>
            <h3>Price Match Guarantee</h3>
            <p>Show us a competitor's bill—we'll match the work and cut your price by <strong>up to 40%!</strong></p>
        </div>
        <div class="card">
            <i class="fas fa-leaf"></i>
            <h3>Full Cleanup</h3>
            <p>One-time debris removal, edging, and seasonal prep for your yard.</p>
            <span class="price-tag">Starting at $45*</span>
        </div>
    </div>
    <p class="disclaimer">*Prices may vary based on yard size and condition.</p>
</section>

<section>
    <h2>Before & After</h2>
    <div class="gallery">
        <div class="gallery-item">
            <img src="https://images.unsplash.com/photo-1501004318641-b39e6451bec6?auto=format&fit=crop&w=800&q=80" alt="Before">
            <span class="before-label">Before</span>
        </div>
        <div class="gallery-item">
            <img src="https://images.unsplash.com/photo-1599749828262-13b8e7e3e5f7?auto=format&fit=crop&w=800&q=80" alt="After">
            <span class="after-label">After</span>
        </div>
        <div class="gallery-item">
            <img src="https://images.unsplash.com/photo-1556912993-0f2530c064ec?auto=format&fit=crop&w=800&q=80" alt="Before">
            <span class="before-label">Before</span>
        </div>
        <div class="gallery-item">
            <img src="https://images.unsplash.com/photo-1591785252907-093f5f011fc0?auto=format&fit=crop&w=800&q=80" alt="After">
            <span class="after-label">After</span>
        </div>
    </div>
</section>

<section>
    <h2>Customer Testimonials</h2>
    <div class="slider" id="testimonialSlider">
        <div class="slides">
            <div class="slide">
                <p>"Tren Trimming completely transformed our lawn! Reliable and affordable service."</p>
                <h4>- Sarah M., Baytown</h4>
            </div>
            <div class="slide">
                <p>"Best lawn care in the area. My yard has never looked better."</p>
                <h4>- James T., Mont Belvieu</h4>
            </div>
            <div class="slide">
                <p>"Subscription service is a lifesaver. Always on schedule and the lawn looks perfect."</p>
                <h4>- Emily R., Baytown</h4>
            </div>
        </div>
    </div>
</section>

<section id="contact" style="background: #eef2ee; max-width: 100%;">
    <div style="max-width: 700px; margin: 0 auto;">
        <h2>Secure Your Quote</h2>
        <div class="form-box">
            <form action="https://formspree.io" method="POST">
                <input type="text" name="name" placeholder="Full Name" required>
                <input type="tel" name="phone" placeholder="Phone Number" required>
                <select name="service">
                    <option>Subscription ($100/mo)</option>
                    <option>One-Time Mow</option>
                    <option>Leaf/Yard Cleanup</option>
                </select>
                <textarea name="message" placeholder="Street Address & Any Special Notes..." rows="4"></textarea>
                <button type="submit" class="btn" style="width: 100%; justify-content: center;">SUBMIT REQUEST</button>
            </form>
        </div>
        <p class="disclaimer">You can also text us directly at 832-694-9024</p>
    </div>
</section>

<footer style="text-align: center; padding: 40px; color: #888; font-size: 0.9rem;">
    &copy; 2026 Tren Trimming &bull; Baytown, TX &bull; jacob2500romo@icloud.com
</footer>

<a href="tel:8326949024" class="float-call"><i class="fas fa-phone"></i></a>

<script>
function copyLink() {
    var copyText = document.getElementById("siteLink");
    copyText.select();
    document.execCommand("copy");
    alert("Link copied! Paste this in your Facebook/Instagram bio.");
}

/* Simple testimonial slider */
let slideIndex = 0;
const slides = document.querySelectorAll('.slide');
function showSlide() {
    slides.forEach((s,i)=> s.style.display='none');
    slides[slideIndex].style.display='block';
    slideIndex = (slideIndex + 1) % slides.length;
}
showSlide();
setInterval(showSlide, 4000);
</script>
</body>
</html>