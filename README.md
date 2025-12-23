<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Shivam Trading Company | Cleaner Manufacturer</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
  margin:0;
  font-family:Arial, sans-serif;
  background:#f4f6f8;
  color:#333;
}
header{
  background:linear-gradient(135deg,#0b5ed7,#084298);
  color:white;
  padding:45px 20px;
  text-align:center;
}
section{
  background:white;
  margin:15px;
  padding:20px;
  border-radius:10px;
}
h2{color:#0b5ed7;}
.btn{
  display:inline-block;
  padding:12px 22px;
  background:#0b5ed7;
  color:white;
  text-decoration:none;
  border-radius:6px;
  margin-top:10px;
  font-weight:bold;
}
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
  gap:15px;
}
.card{
  background:#f8f9fa;
  padding:15px;
  border-radius:8px;
  text-align:center;
  box-shadow:0 2px 6px rgba(0,0,0,0.1);
}
.badge{
  font-size:30px;
}
.dealer{
  background:#e9f1ff;
  border-left:5px solid #0b5ed7;
}
footer{
  background:#1f1f1f;
  color:white;
  text-align:center;
  padding:15px;
}
.whatsapp{
  position:fixed;
  bottom:20px;
  right:20px;
  background:#25D366;
  color:white;
  padding:15px;
  border-radius:50%;
  font-size:22px;
  text-decoration:none;
  box-shadow:0 4px 8px rgba(0,0,0,0.3);
}
input,textarea{
  width:100%;
  padding:10px;
  margin-bottom:10px;
  border-radius:5px;
  border:1px solid #ccc;
}
</style>
</head>

<body>

<header>
  <h1>Shivam Trading Company</h1>
  <p>Cleaner & Hygiene Products Manufacturer</p>
  <p><strong>डीलर / डिस्ट्रीब्यूटर की आवश्यकता है</strong></p>
  <a class="btn" href="tel:8081283787">Call Now</a>
</header>

<section>
<h2>About Us | हमारे बारे में</h2>
<p>
Shivam Trading Company, Azamgarh (UP) स्थित एक विश्वसनीय
Cleaner Manufacturing Company है।  
हम Floor Cleaner, Toilet Cleaner, Phenyl, Glass Cleaner
जैसे उच्च गुणवत्ता वाले उत्पाद बनाते हैं।
</p>
</section>

<section>
<h2>Our Products</h2>
<div class="grid">
  <div class="card">🧴<br>Floor Cleaner</div>
  <div class="card">🚽<br>Toilet Cleaner</div>
  <div class="card">🧪<br>Phenyl</div>
  <div class="card">🪟<br>Glass Cleaner</div>
  <div class="card">🧼<br>Hand Wash</div>
</div>
</section>

<section>
<h2>Why Choose Us</h2>
<div class="grid">
  <div class="card"><div class="badge">🏭</div>Manufacturer Direct</div>
  <div class="card"><div class="badge">✅</div>Quality Tested</div>
  <div class="card"><div class="badge">💰</div>High Dealer Margin</div>
  <div class="card"><div class="badge">🚚</div>Regular Supply</div>
</div>
</section>

<section class="dealer">
<h2>Dealer / Distributor Benefits</h2>
<ul>
  <li>Low Investment – High Return</li>
  <li>Fast moving cleaning products</li>
  <li>Area-wise dealership</li>
  <li>Company marketing & supply support</li>
</ul>
<a class="btn" href="https://wa.me/918081283787">Apply for Dealership</a>
</section>

<section>
<h2>Dealer Inquiry Form</h2>
<form onsubmit="sendWhatsApp();return false;">
<input id="name" placeholder="Your Name" required>
<input id="city" placeholder="City / Area" required>
<input id="phone" placeholder="Mobile Number" required>
<textarea id="msg" placeholder="Business experience (optional)"></textarea>
<button class="btn">Send Inquiry</button>
</form>
</section>

<section>
<h2>Contact Us</h2>
<p><strong>Phone / WhatsApp:</strong> 8081283787</p>
<p><strong>Location:</strong> Azamgarh, Uttar Pradesh</p>
</section>

<footer>
© 2025 Shivam Trading Company | Manufacturer
</footer>

<a class="whatsapp" href="https://wa.me/918081283787">💬</a>

<script>
function sendWhatsApp(){
 let t="Dealer Inquiry%0A"+
 "Name: "+name.value+"%0A"+
 "City: "+city.value+"%0A"+
 "Phone: "+phone.value+"%0A"+
 "Message: "+msg.value;
 window.open("https://wa.me/918081283787?text="+t);
}
</script>

</body>
</html>
