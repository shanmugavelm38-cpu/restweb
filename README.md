# Ex.07 Restaurant Website
## Date:6-10-26
## reg_no:26008603

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
admin_page.html

<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Spice Garden | Administration</title><style>*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}body{color:#2c292b;background:#c8b6c9}header{height:82px;background:#ef958a;color:#fff;display:flex;align-items:center;justify-content:space-between;gap:24px;padding:12px 5%;flex-wrap:wrap}.brand{color:#6522a3;text-decoration:none;font-weight:bold;font-size:21px;line-height:1.05}.brand span{display:block}.brand small{font-size:9px;letter-spacing:2px;color:#fff}nav{display:flex;gap:clamp(14px,3vw,42px);align-items:center;flex-wrap:wrap}nav a{color:white;text-decoration:none;font-size:12px;font-weight:bold}nav a:hover{color:#ff8500}.search{display:flex;height:34px}.search input{width:150px;border:1px solid #e28478;background:#f4a49b;padding:0 10px;font-size:11px}.search button,.button{background:#ff8500;border:0;border-radius:4px;color:#fff;font-weight:bold;padding:0 17px;font-size:11px;cursor:pointer}.search button:hover,.button:hover{background:#e97700}footer{background:#252124;color:#fff;text-align:center;padding:17px;font-size:11px}footer p+p{margin-top:5px}.page-title{font: bold 38px Georgia,serif;color:#fff;margin-bottom:12px}.page-title span{color:#ff8500}.eyebrow{font-size:10px;letter-spacing:2px;font-weight:bold;color:#fff;margin-bottom:14px}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}@media(max-width:760px){header{height:auto;justify-content:center;text-align:center;padding:15px 4%;gap:13px}.brand{width:100%}nav{justify-content:center;gap:18px}.search input{width:115px}}
.team-head{background:#ef958a;text-align:center;padding:36px 7%}.team-wrap{max-width:1160px;margin:auto;padding:34px 35px 45px}.team-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:20px}.person{background:#f5f5f5;border-radius:9px;overflow:hidden;text-align:center;padding-bottom:19px;border-top:5px solid #d4af37}.person img{width:100%;height:210px;object-fit:cover;display:block}.person h2{color:#1a3c34;margin:13px 10px 4px;font-size:18px}.person h3{color:#a88c20;margin:0 0 8px;font-size:14px}.person p{font-size:12px;line-height:1.5;color:#555;padding:0 14px}@media(max-width:800px){.team-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}@media(max-width:520px){.team-grid{grid-template-columns:1fr}.person img{height:240px}.team-wrap{padding:25px 18px}}</style></head><body>
<header><a class="brand" href="/static/home.html">SPICE <span>GARDEN</span><small>RESTAURANT</small></a><nav aria-label="Main navigation"><a href="/static/home.html">HOME</a><a href="/static/menu.html">MENU</a><a href="/static/admin_page.html">PEOPLE</a><a href="/static/contact.html">CONTACT</a></nav><div class="search"><input aria-label="Search" placeholder="Enter to search"><button type="button">Search</button></div></header>
<section class="team-head"><p class="eyebrow">THE PEOPLE BEHIND YOUR MEAL</p><h1 class="page-title">Our <span>Team</span></h1><p style="color:#fff;font-size:13px">Meet the people behind Spice Garden—dedicated to great food and service.</p></section><main class="team-wrap"><div class="team-grid">
<article class="person"><img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?w=600" alt="Rajesh Kumar"><h2>Mr. Rajesh Kumar</h2><h3>Founder &amp; Owner</h3><p>Visionary behind Spice Garden with more than 20 years in hospitality.</p></article>
<article class="person"><img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=600" alt="Priya Sharma"><h2>Ms. Priya Sharma</h2><h3>General Manager</h3><p>Leads daily operations and guest experience.</p></article>
<article class="person"><img src="https://images.unsplash.com/photo-1583394293214-28ded15ee548?w=600" alt="Chef Arjun Mehta"><h2>Chef Arjun Mehta</h2><h3>Head Chef</h3><p>Creates our North Indian and Chinese specialties.</p></article>
<article class="person"><img src="https://images.unsplash.com/photo-1595152772835-219674b2a8a6?w=600" alt="Vikram Singh"><h2>Mr. Vikram Singh</h2><h3>Operations Manager</h3><p>Coordinates our staff, supplies, and quality standards.</p></article>
<article class="person"><img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?w=600" alt="Ananya Iyer"><h2>Ms. Ananya Iyer</h2><h3>Marketing Head</h3><p>Looks after branding and customer engagement.</p></article>
<article class="person"><img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=600" alt="Karthik Rao"><h2>Mr. Karthik Rao</h2><h3>Finance Manager</h3><p>Manages accounts, billing, and financial planning.</p></article>
</div></main><footer><p>© 2026 Spice Garden. All rights reserved.</p></footer></body></html>

contact.html

<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Spice Garden | Contact Us</title><style>*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}body{color:#2c292b;background:#c8b6c9}header{height:82px;background:#ef958a;color:#fff;display:flex;align-items:center;justify-content:space-between;gap:24px;padding:12px 5%;flex-wrap:wrap}.brand{color:#6522a3;text-decoration:none;font-weight:bold;font-size:21px;line-height:1.05}.brand span{display:block}.brand small{font-size:9px;letter-spacing:2px;color:#fff}nav{display:flex;gap:clamp(14px,3vw,42px);align-items:center;flex-wrap:wrap}nav a{color:white;text-decoration:none;font-size:12px;font-weight:bold}nav a:hover{color:#ff8500}.search{display:flex;height:34px}.search input{width:150px;border:1px solid #e28478;background:#f4a49b;padding:0 10px;font-size:11px}.search button,.button{background:#ff8500;border:0;border-radius:4px;color:#fff;font-weight:bold;padding:0 17px;font-size:11px;cursor:pointer}.search button:hover,.button:hover{background:#e97700}footer{background:#252124;color:#fff;text-align:center;padding:17px;font-size:11px}footer p+p{margin-top:5px}.page-title{font: bold 38px Georgia,serif;color:#fff;margin-bottom:12px}.page-title span{color:#ff8500}.eyebrow{font-size:10px;letter-spacing:2px;font-weight:bold;color:#fff;margin-bottom:14px}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}@media(max-width:760px){header{height:auto;justify-content:center;text-align:center;padding:15px 4%;gap:13px}.brand{width:100%}nav{justify-content:center;gap:18px}.search input{width:115px}}
.contact-banner{background:#ef958a;text-align:center;padding:35px 7%}.contact-layout{display:grid;grid-template-columns:1fr 1fr;background:#fff;border-top:4px solid #ef453b;border-bottom:4px solid #ef453b}.form-panel{padding:35px 7%;border-right:4px solid #ef453b}.form-panel h2{font-size:28px;color:#333;margin-bottom:18px}.contact-form{display:grid;gap:12px}.contact-form input,.contact-form textarea{width:100%;padding:11px;border:1px solid #ccc;border-radius:5px;font-size:13px}.contact-form textarea{min-height:120px;resize:vertical}.contact-form button{background:#ff8500;color:#fff;border:0;border-radius:4px;padding:12px 20px;font-weight:bold;justify-self:start;cursor:pointer}.contact-info{padding:40px 12%;display:flex;flex-direction:column;justify-content:center;position:relative}.contact-info h2{font-size:22px;color:#333;margin:4px 0 18px}.contact-info p{font-size:13px;line-height:1.8;color:#444;margin-bottom:10px}.contact-info strong{color:#1a3c34}.contact-info .flower{position:absolute;right:10%;top:18%;font-size:42px;color:#f1d4ce}@media(max-width:700px){.contact-layout{grid-template-columns:1fr}.form-panel{border-right:0;border-bottom:4px solid #ef453b}.contact-info{padding:35px 9%}}</style></head><body>
<header><a class="brand" href="/static/home.html">SPICE <span>GARDEN</span><small>RESTAURANT</small></a><nav aria-label="Main navigation"><a href="/static/home.html">HOME</a><a href="/static/menu.html">MENU</a><a href="/static/admin_page.html">PEOPLE</a><a href="/static/contact.html">CONTACT</a></nav><div class="search"><input aria-label="Search" placeholder="Enter to search"><button type="button">Search</button></div></header>
<section class="contact-banner"><p class="eyebrow">WE WOULD LOVE TO HEAR FROM YOU</p><h1 class="page-title">Contact <span>Us</span></h1></section><main class="contact-layout"><section class="form-panel"><h2>Send us a message</h2><form class="contact-form" onsubmit="return false"><label class="sr-only" for="name">Your name</label><input id="name" placeholder="Your Name" required><label class="sr-only" for="email">Your email</label><input id="email" type="email" placeholder="Your Email" required><label class="sr-only" for="phone">Phone number</label><input id="phone" type="tel" placeholder="Phone Number"><label class="sr-only" for="message">Your message</label><textarea id="message" placeholder="Your Message" required></textarea><button type="button">SEND MESSAGE</button></form></section><aside class="contact-info"><span class="flower">✿</span><p class="eyebrow" style="color:#d07866">COME VISIT US</p><h2>Contact Information</h2><p><strong>Address:</strong> 123, Food Street, Coimbatore, Tamil Nadu - 641001</p><p><strong>Email:</strong> info@spicegarden.com</p><p><strong>Phone:</strong> +91 98765 43210</p><p><strong>Hours:</strong> Open Daily, 11:00 AM - 10:30 PM</p></aside></main><footer><p>© 2026 Spice Garden. All rights reserved.</p></footer></body></html>

home.html

<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Spice Garden | Home</title><style>*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}body{color:#2c292b;background:#c8b6c9}header{height:82px;background:#ef958a;color:#fff;display:flex;align-items:center;justify-content:space-between;gap:24px;padding:12px 5%;flex-wrap:wrap}.brand{color:#6522a3;text-decoration:none;font-weight:bold;font-size:21px;line-height:1.05}.brand span{display:block}.brand small{font-size:9px;letter-spacing:2px;color:#fff}nav{display:flex;gap:clamp(14px,3vw,42px);align-items:center;flex-wrap:wrap}nav a{color:white;text-decoration:none;font-size:12px;font-weight:bold}nav a:hover{color:#ff8500}.search{display:flex;height:34px}.search input{width:150px;border:1px solid #e28478;background:#f4a49b;padding:0 10px;font-size:11px}.search button,.button{background:#ff8500;border:0;border-radius:4px;color:#fff;font-weight:bold;padding:0 17px;font-size:11px;cursor:pointer}.search button:hover,.button:hover{background:#e97700}footer{background:#252124;color:#fff;text-align:center;padding:17px;font-size:11px}footer p+p{margin-top:5px}.page-title{font:bold 38px Georgia,serif;color:#fff;margin-bottom:12px}.page-title span{color:#ff8500}.eyebrow{font-size:10px;letter-spacing:2px;font-weight:bold;color:#fff;margin-bottom:14px}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}@media(max-width:760px){header{height:auto;justify-content:center;text-align:center;padding:15px 4%;gap:13px}.brand{width:100%}nav{justify-content:center;gap:18px}.search input{width:115px}}
.hero{min-height:510px;padding:52px 9% 48px;background:linear-gradient(to bottom,#ef958a 0 50%,#c8b6c9 50% 100%);display:grid;grid-template-columns:1fr 290px;align-items:start;gap:8%;position:relative}.hero-copy{padding-top:20px;color:#fff}.hero-copy h1{font:700 clamp(38px,5vw,58px)/1.15 Georgia,serif;margin-bottom:13px}.hero-copy h1 span{color:#ff8500}.hero-copy>p{max-width:460px;font-size:14px;line-height:1.7;margin-bottom:18px}.button{display:inline-block;text-decoration:none;padding:12px 28px}.quote{font:13px Georgia,serif;margin-top:25px;color:#fff}.quote small{font:11px Arial;color:#6e596e}.login{background:#272124;color:white;border-radius:8px;padding:22px;box-shadow:0 12px 26px #553a4438;margin-top:5px}.login h2{text-align:center;background:#fff;color:#bd7835;border-radius:5px;padding:9px;margin-bottom:14px;font-size:16px}.login p{text-align:center;color:#ddced1;font-size:10px;margin-bottom:14px}.login label{display:block;color:#e9dddd;font-size:10px;margin:11px 0 5px}.login input{width:100%;height:34px;border:0;border-bottom:1px solid #c47826;background:transparent;color:white;padding:7px;font-size:11px}.login .button{width:100%;margin-top:15px}.login .signup{margin:14px 0 0;font-size:10px}.login .signup a{color:#ffa039}.hero-bottom{position:absolute;left:9%;right:9%;bottom:15px;display:flex;justify-content:space-between;color:#fff;font-size:9px;letter-spacing:1px}.intro{background:#fff;padding:42px 9%;display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}.intro h2{font:700 28px Georgia;color:#1a3c34;margin-bottom:10px}.intro p{font-size:14px;line-height:1.7;color:#555}.specials{padding:35px 9%;background:#f5f5f5}.specials h2{text-align:center;color:#1a3c34;margin-bottom:20px}.special-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}.special{background:white;border-top:4px solid #d4af37;padding:18px;text-align:center;border-radius:7px}.special h3{color:#1a3c34;margin-bottom:8px}.special p{font-size:12px;line-height:1.5;color:#555}@media(max-width:760px){.hero{grid-template-columns:1fr;padding:38px 7% 55px;gap:23px}.login{max-width:370px;width:100%;justify-self:center}.hero-bottom{left:7%;right:7%;font-size:7px}.intro{grid-template-columns:1fr;padding:30px 7%;gap:15px}.specials{padding:30px 7%}.special-grid{grid-template-columns:1fr}}</style></head><body>
<header><a class="brand" href="/static/home.html">SPICE <span>GARDEN</span><small>RESTAURANT</small></a><nav aria-label="Main navigation"><a href="/static/home.html">HOME</a><a href="/static/menu.html">MENU</a><a href="/static/admin_page.html">PEOPLE</a><a href="/static/contact.html">CONTACT</a></nav><div class="search"><input aria-label="Search" placeholder="Enter to search"><button type="button">Search</button></div></header>
<main><section class="hero"><div class="hero-copy"><p class="eyebrow">AUTHENTIC FLAVORS · WARM HOSPITALITY</p><h1>Spice Garden,<br><span>served with love.</span></h1><p>Enjoy South Indian, North Indian, and Chinese favorites made fresh with fragrant spices and a little extra care.</p><a class="button" href="/static/menu.html">EXPLORE OUR MENU</a><p class="quote">“The fondest memories are made when gathered around the table.”<br><small>— Spice Garden</small></p></div><form class="login" onsubmit="return false"><h2>Login Here</h2><p>Sign in to see your favorite dishes</p><label for="username">Username or Email</label><input id="username" type="text" placeholder="Enter username or email" autocomplete="username"><label for="password">Password</label><input id="password" type="password" placeholder="Enter password" autocomplete="current-password"><button class="button" type="button">LOGIN</button><p class="signup">Don't have an account?<br><a href="#">Sign up here</a></p></form><div class="hero-bottom"><span>FAMILY OWNED · LOCALLY LOVED</span><span>OPEN DAILY · 11 AM – 10:30 PM</span></div></section>
<section class="intro"><div><p class="eyebrow" style="color:#d07866">WELCOME TO SPICE GARDEN</p><h2>Tradition meets taste.</h2></div><p>Our chefs bring more than 20 years of experience to every plate. Join us for fresh ingredients, generous portions, and memorable moments with family and friends.</p></section><section class="specials"><h2>Restaurant Favorites</h2><div class="special-grid"><article class="special"><h3>🍛 Signature Biryani</h3><p>Fragrant basmati rice layered with tender chicken and our house spices.</p></article><article class="special"><h3>🥞 Masala Dosa</h3><p>Crispy dosa filled with spiced potato and served with chutney.</p></article><article class="special"><h3>🍰 Royal Desserts</h3><p>Finish your meal with Gulab Jamun or rich chocolate cake.</p></article></div></section></main><footer><p>© 2026 Spice Garden. All rights reserved.</p></footer></body></html>

menu.html

<!DOCTYPE html>
<html>
<head>
<title>Spice Garden - Menu</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
header{background:#1a3c34;color:white;padding:15px 40px;display:flex;justify-content:space-between;align-items:center}
header h1{font-size:24px} header h1 span{color:#d4af37}
nav a{color:white;text-decoration:none;margin-left:25px;font-weight:bold;font-size:14px}
nav a:hover{color:#d4af37}
.container{padding:40px;max-width:1100px;margin:auto}
.container h2{color:#1a3c34;margin-bottom:5px;border-bottom:3px solid #d4af37;display:inline-block;padding-bottom:5px}
.container p{color:#555;margin-bottom:30px;margin-top:10px}
.grid{display:flex;flex-wrap:wrap;gap:20px}
.item{width:31%;background:#f5f5f5;border-radius:10px;overflow:hidden;border-top:5px solid #d4af37}
.item img{width:100%;height:180px;object-fit:cover}
.info{padding:15px}
.info h3{color:#1a3c34;margin-bottom:5px}
.info p{font-size:13px;line-height:1.5;margin:0}
.price{color:#1a3c34;font-weight:bold;font-size:18px;margin-top:10px;display:block}
footer{background:#111;color:white;text-align:center;padding:20px}
footer p{margin:5px}
</style>
</head>
<body>
<header><h1>SPICE <span>GARDEN</span></h1><nav><a href="/">HOME</a><a href="/menu/">MENU</a><a href="/administration/">ADMINISTRATION</a><a href="/contact/">CONTACT US</a></nav></header>
<div class="container">
<h2>Our Menu</h2>
<p>Explore our delicious dishes - 12 signature items made with fresh ingredients.</p>
<div class="grid">
<div class="item"><img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=600"><div class="info"><h3>1. Chicken Biryani</h3><p>Fragrant basmati rice with tender chicken and spices.</p><span class="price">₹280</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1585937421612-70a008356fbe?w=600"><div class="info"><h3>2. Butter Chicken</h3><p>Creamy tomato gravy with soft tandoori chicken.</p><span class="price">₹320</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=600"><div class="info"><h3>3. Paneer Tikka</h3><p>Grilled cottage cheese marinated in spices and yogurt.</p><span class="price">₹240</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1630383249896-424e482df921?w=600"><div class="info"><h3>4. Masala Dosa</h3><p>Crispy dosa with spicy potato filling and chutneys.</p><span class="price">₹120</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=600"><div class="info"><h3>5. Veg Fried Rice</h3><p>Wok-tossed rice with fresh vegetables and sauces.</p><span class="price">₹180</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=600"><div class="info"><h3>6. Wood-Fired Pizza</h3><p>Crispy crust with cheese, veggies and herbs.</p><span class="price">₹350</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1606491956689-2ea866880c84?w=600"><div class="info"><h3>7. Veg Burger</h3><p>Crispy patty, lettuce and mayo in soft bun.</p><span class="price">₹150</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1626074353765-517a681e40be?w=600"><div class="info"><h3>8. Chole Bhature</h3><p>Spicy chickpea curry with fluffy bhature.</p><span class="price">₹160</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=600"><div class="info"><h3>9. Gulab Jamun</h3><p>Soft milk dumplings soaked in sugar syrup.</p><span class="price">₹100</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=600"><div class="info"><h3>10. Chocolate Cake</h3><p>Rich chocolate layers with creamy frosting.</p><span class="price">₹180</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1541544741938-0af808871cc0?w=600"><div class="info"><h3>11. Grilled Sandwich</h3><p>Toasted sandwich with cheese and veggies.</p><span class="price">₹110</span></div></div>
<div class="item"><img src="https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?w=600"><div class="info"><h3>12. Fresh Lime Soda</h3><p>Refreshing lime, soda and mint cooler.</p><span class="price">₹90</span></div></div>
</div>
</div>
<footer><p>© 2025 Spice Garden. All rights reserved.</p><p>Designed by Thamana</p></footer>
</body>
</html>

```
## OUTPUT:

![alt text](<Screenshot 2026-12-06 20.15.27.png>)

![alt text](<Screenshot 2026-12-06 20.15.50.png>)

![alt text](<Screenshot 2026-12-06 201506.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
