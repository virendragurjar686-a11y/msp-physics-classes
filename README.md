
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MSP Physics Classes | Learn Physics. Build Your Future.</title>
<meta name="description" content="MSP Physics Classes in Bibirani, Rajasthan. Physics coaching for Classes 9-12, JEE and NEET. Offline and online learning.">
<meta name="theme-color" content="#07152e">

<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:Arial,sans-serif;background:#f5f7fc;color:#15213a;line-height:1.6}
:root{--navy:#07152e;--blue:#1769ff;--cyan:#42d9ff;--white:#fff}
nav{background:var(--navy);padding:17px 7%;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:10}
.logo{font-size:22px;font-weight:900;color:white}
.logo span{color:var(--cyan)}
.navlinks{display:flex;gap:23px}
.navlinks a{color:white;text-decoration:none;font-size:14px}
.menu{display:none;background:none;border:0;color:white;font-size:25px}
.hero{background:linear-gradient(120deg,#07152e,#103e83);color:white;padding:90px 8%;display:grid;grid-template-columns:1.3fr 1fr;align-items:center;gap:30px;min-height:530px}
.hero h1{font-size:50px;line-height:1.15;margin:15px 0}
.hero h1 span{color:var(--cyan)}
.hero p{color:#d1def5;max-width:530px}
.tag{display:inline-block;background:#ffffff18;border:1px solid #ffffff40;border-radius:30px;padding:7px 15px;font-size:13px}
.btn{display:inline-block;text-decoration:none;background:var(--blue);color:white;padding:13px 23px;border-radius:7px;font-weight:bold;margin:20px 10px 0 0;border:0;cursor:pointer}
.btn.outline{background:transparent;border:1px solid white}
.physics-art{font-size:140px;text-align:center;color:var(--cyan);text-shadow:0 0 35px #42d9ff70}
section{padding:70px 8%}
.section-title{text-align:center;margin-bottom:38px}
.section-title h2{font-size:32px;color:var(--navy)}
.section-title p{color:#69758a;margin-top:8px}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.card{background:white;padding:25px;border-radius:14px;box-shadow:0 7px 28px #12264c0c;border:1px solid #e9edf5;transition:.25s}
.card:hover{transform:translateY(-5px);box-shadow:0 12px 30px #12264c18}
.card .emoji{font-size:35px}
.card h3{margin:12px 0;color:var(--navy)}
.card p{color:#69758a;font-size:14px}
.about{background:white}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.about-box{background:linear-gradient(135deg,#07152e,#1769ff);color:white;padding:40px;border-radius:18px;text-align:center}
.about-box strong{font-size:65px;color:var(--cyan)}
.about h2{font-size:32px;color:var(--navy);margin-bottom:15px}
.about p{color:#69758a;margin-bottom:12px}
.features{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:20px}
.feature{background:#f1f5ff;padding:13px;border-radius:8px;font-size:14px}
.why{background:#eef3fc}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;text-align:center}
.stat{background:white;padding:25px;border-radius:12px}
.stat h3{font-size:25px;color:var(--blue)}
.admission{background:linear-gradient(120deg,#07152e,#103e83);color:white}
.admission .section-title h2,.admission .section-title p{color:white}
.form{max-width:600px;margin:auto;background:white;color:#15213a;padding:30px;border-radius:15px}
.form input,.form select,.form textarea{width:100%;padding:13px;margin:9px 0;border:1px solid #dbe2ef;border-radius:7px;font-size:15px}
.form button{width:100%;padding:15px;background:#1769ff;color:white;border:0;border-radius:7px;font-size:16px;font-weight:bold;cursor:pointer}
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:30px}
.contact-info{background:white;padding:30px;border-radius:14px}
.contact-info p{margin:14px 0;color:#526078}
.map{width:100%;height:300px;border:0;border-radius:14px}
footer{background:#061126;color:white;text-align:center;padding:30px}
footer p{color:#a9b8d2;font-size:13px;margin-top:8px}
.whatsapp{position:fixed;bottom:20px;right:20px;background:#20c76a;color:white;text-decoration:none;padding:14px 18px;border-radius:40px;font-weight:bold;box-shadow:0 5px 20px #0003;z-index:20}

@media(max-width:800px){
 .hero{grid-template-columns:1fr;padding:65px 7%;text-align:center}
 .hero h1{font-size:38px}
 .physics-art{font-size:95px}
 .cards{grid-template-columns:1fr 1fr}
 .about-grid,.contact-grid{grid-template-columns:1fr}
 .navlinks{display:none;position:absolute;top:60px;left:0;width:100%;background:#07152e;padding:20px;flex-direction:column}
 .navlinks.show{display:flex}
 .menu{display:block}
}
@media(max-width:500px){
 .cards,.stats{grid-template-columns:1fr}
 section{padding:55px 6%}
 .hero h1{font-size:34px}
 .form{padding:20px}
}
</style>
</head>

<body>

<nav>
 <div class="logo">MSP <span>PHYSICS</span></div>
 <button class="menu" onclick="toggleMenu()" aria-label="Open menu">☰</button>
 <div class="navlinks" id="navlinks">
  <a href="#home" onclick="closeMenu()">Home</a>
  <a href="#courses" onclick="closeMenu()">Courses</a>
  <a href="#about" onclick="closeMenu()">About</a>
  <a href="#admission" onclick="closeMenu()">Admission</a>
  <a href="#contact" onclick="closeMenu()">Contact</a>
 </div>
</nav>

<header class="hero" id="home">
 <div>
  <span class="tag">OFFLINE + ONLINE CLASSES</span>
  <h1>Understand Physics.<br><span>Unlock Your Potential.</span></h1>
  <p>Welcome to MSP Physics Classes. Build strong concepts, improve problem-solving skills and prepare confidently for your academic and competitive examinations.</p>
  <a href="#admission" class="btn">Enquire for Admission</a>
  <a href="#courses" class="btn outline">Explore Courses</a>
 </div>
 <div class="physics-art">⚛</div>
</header>

<section id="courses">
 <div class="section-title">
  <h2>Our Courses</h2>
  <p>Learn Physics from fundamentals to advanced concepts.</p>
 </div>
 <div class="cards">
  <div class="card">
   <div class="emoji">📘</div>
   <h3>Class 9–10</h3>
   <p>Build a strong foundation in science, Physics concepts, numericals and school examinations.</p>
  </div>
  <div class="card">
   <div class="emoji">📗</div>
   <h3>Class 11 Physics</h3>
   <p>Mechanics, thermodynamics, waves and complete concept-based Physics learning.</p>
  </div>
  <div class="card">
   <div class="emoji">📕</div>
   <h3>Class 12 Physics</h3>
   <p>Electricity, magnetism, optics, modern Physics and board examination preparation.</p>
  </div>
  <div class="card">
   <div class="emoji">🎯</div>
   <h3>JEE Physics</h3>
   <p>Concept building, advanced problem-solving and competitive exam preparation.</p>
  </div>
  <div class="card">
   <div class="emoji">🧬</div>
   <h3>NEET Physics</h3>
   <p>NCERT-based concepts, numerical practice, MCQs and exam-oriented preparation.</p>
  </div>
  <div class="card">
   <div class="emoji">💻</div>
   <h3>Online Classes</h3>
   <p>Learn from anywhere with online learning and academic guidance.</p>
  </div>
 </div>
</section>

<section class="about" id="about">
 <div class="about-grid">
  <div>
   <h2>About MSP Physics Classes</h2>
   <p>MSP Physics Classes is a learning centre dedicated to helping students understand Physics through clear explanations, conceptual learning and regular practice.</p>
   <p>We provide both offline and online learning opportunities for school students and competitive examination aspirants.</p>
   <div class="features">
    <div class="feature">✓ Concept-based teaching</div>
    <div class="feature">✓ Regular practice</div>
    <div class="feature">✓ Exam preparation</div>
    <div class="feature">✓ Student guidance</div>
   </div>
  </div>
  <div class="about-box">
   <div>WELCOME TO</div>
   <strong>MSP</strong>
   <h2 style="color:white">PHYSICS CLASSES</h2>
   <p style="color:white">Learn Today. Lead Tomorrow.</p>
  </div>
 </div>
</section>

<section class="why">
 <div class="section-title">
  <h2>Why Choose MSP?</h2>
  <p>A learning environment focused on understanding and progress.</p>
 </div>
 <div class="stats">
  <div class="stat"><h3>01</h3><p>Conceptual Learning</p></div>
  <div class="stat"><h3>02</h3><p>Regular Practice</p></div>
  <div class="stat"><h3>03</h3><p>Offline & Online</p></div>
 </div>
</section>

<section class="admission" id="admission">
 <div class="section-title">
  <h2>Start Your Learning Journey</h2>
  <p>Fill out the enquiry form. We will connect with you on WhatsApp.</p>
 </div>
 <form class="form" onsubmit="sendAdmission(event)">
  <input id="student" type="text" placeholder="Student Name" required>
  <input id="phone" type="tel" placeholder="Mobile Number" pattern="[0-9]{10}" maxlength="10" required>
  <select id="course" required>
   <option value="">Select Your Course</option>
   <option>Class 9–10</option>
   <option>Class 11 Physics</option>
   <option>Class 12 Physics</option>
   <option>JEE Physics</option>
   <option>NEET Physics</option>
  </select>
  <select id="mode" required>
   <option value="">Select Learning Mode</option>
   <option>Offline</option>
   <option>Online</option>
  </select>
  <textarea id="message" rows="3" placeholder="Your Message (Optional)"></textarea>
  <button type="submit">Submit Admission Enquiry →</button>
 </form>
</section>

<section id="contact">
 <div class="section-title">
  <h2>Contact MSP Physics Classes</h2>
  <p>We are here to help you begin your Physics journey.</p>
 </div>
 <div class="contact-grid">
  <div class="contact-info">
   <h2>Get In Touch</h2>
   <p>📍 <b>Location:</b> Bibirani, Rajasthan, India</p>
   <p>📚 <b>Courses:</b> Class 9–12, JEE & NEET Physics</p>
   <p>💻 <b>Mode:</b> Offline and Online</p>
   <p>📞 <b>Phone:</b> Contact us through WhatsApp</p>
   <a class="btn" id="contactWhatsApp" href="#" target="_blank" rel="noopener">Chat on WhatsApp</a>
  </div>
  <iframe class="map" src="https://maps.google.com/maps?q=Bibirani%2C%20Rajasthan%2C%20India&t=&z=13&ie=UTF8&iwloc=&output=embed" loading="lazy" title="Map of Bibirani Rajasthan"></iframe>
 </div>
</section>

<footer>
 <h2>MSP PHYSICS CLASSES</h2>
 <p>Learn Physics. Build Your Future.</p>
 <p>© <span id="year"></span> MSP Physics Classes. All Rights Reserved.</p>
 <p>Bibirani, Rajasthan</p>
</footer>

<a class="whatsapp" id="floatingWhatsApp" href="#" target="_blank" rel="noopener">WhatsApp</a>

<script>
// IMPORTANT: Replace this with your WhatsApp number.
// Include country code 91, without + or spaces.
const WHATSAPP_NUMBER = "91XXXXXXXXXX";

function whatsappLink(message){
 return "https://wa.me/" + WHATSAPP_NUMBER + "?text=" + encodeURIComponent(message);
}

function toggleMenu(){
 document.getElementById("navlinks").classList.toggle("show");
}
function closeMenu(){
 document.getElementById("navlinks").classList.remove("show");
}

function sendAdmission(event){
 event.preventDefault();

 const student = document.getElementById("student").value.trim();
 const phone = document.getElementById("phone").value.trim();
 const course = document.getElementById("course").value;
 const mode = document.getElementById("mode").value;
 const message = document.getElementById("message").value.trim();

 const text =
 "NEW ADMISSION ENQUIRY - MSP PHYSICS CLASSES\n\n" +
 "Student: " + student + "\n" +
 "Mobile: " + phone + "\n" +
 "Course: " + course + "\n" +
 "Learning Mode: " + mode + "\n" +
 "Message: " + (message || "Not provided");

 if(WHATSAPP_NUMBER.includes("X")){
  alert("Please add the institute's WhatsApp number in the website code first.");
  return;
 }

 window.open(whatsappLink(text), "_blank", "noopener");
}

document.getElementById("year").textContent = new Date().getFullYear();

if(!WHATSAPP_NUMBER.includes("X")){
 document.getElementById("contactWhatsApp").href =
 whatsappLink("Hello MSP Physics Classes, I want to know about your courses.");
 document.getElementById("floatingWhatsApp").href =
 whatsappLink("Hello MSP Physics Classes, I want admission information.");
}
</script>

</body>
</html>
