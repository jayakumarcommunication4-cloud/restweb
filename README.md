# Ex.05 Complex Problem: Restaurant Website
## Date:12/12/26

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
Publish the website in Localhost.

## PROGRAM:
```
homepage.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hotel Kalyani</title>
    <link rel="stylesheet" href="homepage.css">
</head>
<body>
    <div class="top-bar">
        <header>
            <h1>HOTEL KALYANI</h1>
            <p>Warm Hospitality &amp; Timeless Flavors</p>
        </header>
        <nav>
            <a href="homepage.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMINISTRATION</a>
            <a href="contact.html">CONTACT</a>
        </nav>
    </div>

    <section class="hero-section">
        <div class="hero-text">
            <h2>WELCOME TO HOTEL KALYANI</h2>
            <p>Honest Ingredients, Rich Tradition, Memorable Gatherings</p>
            <a href="menu.html" class="btn">Explore The Menu</a>
        </div>
        <div class="hero-media">
            <img src="kalyani.jpg" alt="Hotel Kalyani dining space" class="banner-img">
        </div>
    </section>

    <main class="info-grid">
        <article class="card story-card">
            <h2>Our Story</h2>
            <p>
                Hotel Kalyani is a welcoming neighborhood dining spot located in
                Perambur, Chennai. Every batch is prepared fresh using carefully
                sourced spices and traditional recipes passed down with care.
                Whether you are stopping by for a quiet lunch or bringing the
                whole family together, we aim to make every visit feel special.
            </p>
        </article>

        <article class="card highlights-card">
            <h2>What Makes Us Special</h2>
            <p>Daily Fresh Preparation &bull; Attentive Service &bull; Relaxed Dining</p>
        </article>
    </main>

    <footer>
        <div class="footer-inner">
            <p>Done By: JAYAKUMAR R</p>
            <p>Ref No: 26019389</p>
        </div>
    </footer>
</body>
</html>

css

body {
    margin: 0;
    padding: 0;
    font-family: Calibri, "Segoe UI", Arial, sans-serif;
    background-color: #f7f3eb;
    color: #1f2933;
}

.top-bar {
    background-color: #162a45;
    color: #f8f5ef;
    border-bottom: 4px solid #d96b43;
}

header {
    text-align: left;
    max-width: 1120px;
    margin: 0 auto;
    padding: 22px 24px 8px 24px;
}

header h1 {
    font-family: Georgia, "Times New Roman", serif;
    font-size: 38px;
    margin: 0;
    letter-spacing: 2px;
    color: #f2b84b;
}

header p {
    font-style: italic;
    font-size: 14px;
    margin: 6px 0 0 0;
    color: #dce3ec;
}

nav {
    max-width: 1120px;
    margin: 0 auto;
    padding: 12px 24px 18px 24px;
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
}

nav a {
    color: #f8f5ef;
    background-color: #243e61;
    text-decoration: none;
    padding: 8px 16px;
    font-size: 13px;
    font-weight: bold;
    border-radius: 20px;
    border: 1px solid #3c5d8a;
}

nav a:hover {
    background-color: #d96b43;
    color: #ffffff;
    border-color: #d96b43;
}

.hero-section {
    max-width: 1120px;
    margin: 30px auto;
    padding: 28px;
    background-color: #ffffff;
    border: 1px solid #e2d9c8;
    border-top: 4px solid #162a45;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 28px;
}

.hero-text {
    flex: 1;
    text-align: left;
}

.hero-text h2 {
    font-family: Georgia, "Times New Roman", serif;
    font-size: 32px;
    margin: 0 0 12px 0;
    color: #162a45;
    line-height: 1.25;
}

.hero-text p {
    font-size: 17px;
    color: #4b5563;
    margin: 0 0 22px 0;
    line-height: 1.5;
}

.hero-media {
    flex: 1;
    display: flex;
    justify-content: flex-end;
}

.banner-img {
    width: 100%;
    max-width: 490px;
    height: 300px;
    object-fit: cover;
    border: 3px solid #f2b84b;
    border-radius: 12px;
}

.btn {
    display: inline-block;
    background-color: #d96b43;
    color: #ffffff;
    padding: 11px 24px;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
    border-radius: 20px;
}

.btn:hover {
    background-color: #162a45;
    color: #f2b84b;
}

.info-grid {
    max-width: 1120px;
    margin: 24px auto 40px auto;
    padding: 0 24px;
    display: flex;
    gap: 24px;
    box-sizing: border-box;
}

.card {
    background-color: #ffffff;
    border: 1px solid #e2d9c8;
    border-radius: 12px;
    padding: 24px;
    text-align: left;
}

.story-card {
    flex: 2;
}

.highlights-card {
    flex: 1;
    background-color: #fff8eb;
    border-color: #f2b84b;
}

.card h2 {
    font-family: Georgia, "Times New Roman", serif;
    color: #162a45;
    font-size: 24px;
    margin-top: 0;
    margin-bottom: 12px;
}

.card p {
    font-size: 15px;
    line-height: 1.7;
    color: #374151;
    margin: 0;
}

footer {
    background-color: #162a45;
    color: #dce3ec;
    border-top: 4px solid #d96b43;
    padding: 16px 24px;
    font-size: 13px;
}

.footer-inner {
    max-width: 1120px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.footer-inner p {
    margin: 0;
}


menu html

<html>
    <head>
        <title>Our Menu</title>
        <link rel="stylesheet" href="menu.css">
    </head>
    <body>
        <header>
            <h1>OUR FOOD MENU</h1>
            <p>Taste The Best Of Jayakumar's Kitchen</p>
        </header>
        <nav>
            <a href="homepage.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMINISTRATION</a>
            <a href="contact.html">CONTACT US</a>
        </nav>
        <h2 class="heading">Signature Dishes</h2>
        <div class="food-container">
            <div class="food">
                <img src="mutton.jpg">
                <h3>Mutton Biryani</h3>
                <p>Price: ₹320</p>
            </div>
            <div class="food">
                <img src="kothu parotta.jpg">
                <h3>Kothu Parotta</h3>
                <p>Price: ₹180</p>
            </div>
            <div class="food">
                <img src="chicken.jpg">
                <h3>Chicken 65</h3>
                <p>Price: ₹210</p>
            </div>
            <div class="food">
                <img src="ghee.jpg">
                <h3>Ghee Roast Dosa</h3>
                <p>Price: ₹120</p>
            </div>
            <div class="food">
                <img src="gulab.jpg">
                <h3>Gulab Jamun</h3>
                <p>Price: ₹90</p>
            </div>
            <div class="food">
                <img src="filter.jpg">
                <h3>Filter Coffee</h3>
                <p>Price: ₹60</p>
            </div>
        </div>
        <footer>
            <p>Done By: JAYAKUMAR</p>
            <p>Ref No: 26019389</p>
        </footer>
    </body>
</html>

css

body {
    margin: 0;
    padding: 0;
    font-family: "Trebuchet MS", sans-serif;
    background-color: #f4f7f5;
}
header {
    background-color: #1b4332;
    color: #e9f5db;
    text-align: center;
    padding: 20px;
    border-bottom: 5px solid #d4a373;
}
header h1 {
    font-family: "Palatino Linotype", "Book Antiqua", serif;
    font-size: 38px;
    margin: 10px;
    letter-spacing: 2px;
}
header p {
    font-style: italic;
}
nav {
    background-color: #d8e2dc;
    text-align: center;
    padding: 18px;
}
nav a {
    color: #1b4332;
    text-decoration: none;
    margin: 6px;
    padding: 9px 18px;
    font-size: 14px;
    font-weight: bold;
    border-radius: 20px;
}
nav a:hover {
    background-color: #1b4332;
    color: white;
}
.heading {
    text-align: center;
    font-family: "Palatino Linotype", "Book Antiqua", serif;
    color: #1b4332;
    font-size: 30px;
    margin: 35px;
}
.food-container {
    display: flex;
    justify-content: space-around;
}
.food {
    background-color: white;
    width: 15%;
    padding: 8px;
    text-align: center;
    border: 2px solid #95d5b2;
    border-radius: 15px;
}
.food:hover {
    border-color: #1b4332;
    background-color: #edf6f9;
}
.food img {
    width: 100%;
    height: 140px;
    border-radius: 10px;
}
.food h3 {
    font-family: "Palatino Linotype", "Book Antiqua", serif;
    color: #1b4332;
    font-size: 17px;
}
.food p {
    color: #bc6c25;
    font-size: 14px;
    font-weight: bold;
}
footer {
    background-color: #1b4332;
    color: #e9f5db;
    text-align: right;
    padding: 12px 25px;
    margin-top: 40px;
    border-top: 5px solid #d4a373;
    font-size: 13px;
}

adminhtml

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Administration - Hotel Kalyani</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>
    <header>
        <h1>OUR ADMINISTRATION</h1>
        <p>The People Behind Hotel Kalyani</p>
    </header>
    <nav>
        <a href="homepage.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
    </nav>
    <h2 class="heading">Dedicated Leadership &amp; Staff</h2>
    <div class="food-container">
        <div class="food">
            <img src="male1.jpg" alt="Karthik">
            <h3>Karthik</h3>
            <p>General Manager</p>
        </div>
        <div class="food">
            <img src="f1.jpg" alt="Ananya">
            <h3>Ananya</h3>
            <p>Operations Lead</p>
        </div>
        <div class="food">
            <img src="male2.jpg" alt="Arjun">
            <h3>Arjun</h3>
            <p>Executive Chef</p>
        </div>
        <div class="food">
            <img src="f2.jpg" alt="Meera">
            <h3>Meera</h3>
            <p>Guest Relations Manager</p>
        </div>
        <div class="food">
            <img src="male3.jpg" alt="Rohit">
            <h3>Rohit</h3>
            <p>Accounts &amp; Finance</p>
        </div>
        <div class="food">
            <img src="f3.jpg" alt="Divya">
            <h3>Divya</h3>
            <p>Front Desk Coordinator</p>
        </div>
    </div>
    <footer>
        <p>Done By: JAYAKUMAR R</p>
        <p>Ref No: 26019389</p>
    </footer>
</body>
</html>

css

body {
    margin: 0;
    padding: 0;
    font-family: Calibri, "Segoe UI", Arial, sans-serif;
    background-color: #f7f3eb;
    color: #1f2933;
}
header {
    background-color: #162a45;
    color: #f8f5ef;
    text-align: center;
    padding: 22px 20px;
    border-bottom: 4px solid #d96b43;
}
header h1 {
    font-family: Georgia, "Times New Roman", serif;
    font-size: 38px;
    margin: 10px;
    letter-spacing: 2px;
    color: #f2b84b;
}
header p {
    font-style: italic;
    color: #dce3ec;
}
nav {
    background-color: #e9e2d4;
    text-align: center;
    padding: 16px;
}
nav a {
    color: #162a45;
    text-decoration: none;
    margin: 6px;
    padding: 8px 18px;
    font-size: 14px;
    font-weight: bold;
    border-radius: 20px;
}
nav a:hover {
    background-color: #162a45;
    color: #f2b84b;
}
.heading {
    text-align: center;
    font-family: Georgia, "Times New Roman", serif;
    color: #162a45;
    font-size: 30px;
    margin: 35px;
}
.food-container {
    display: flex;
    justify-content: space-around;
}
.food {
    background-color: #ffffff;
    width: 15%;
    padding: 15px 6px;
    text-align: center;
    border: 2px solid #e2d9c8;
    border-radius: 12px;
}
.food:hover {
    border-color: #d96b43;
    background-color: #fff8eb;
}
.food img {
    width: 130px;
    height: 130px;
    max-width: 90%;
    object-fit: cover;
    border-radius: 50%;
    border: 4px solid #f2b84b;
}
.food h3 {
    font-family: Georgia, "Times New Roman", serif;
    color: #162a45;
    font-size: 17px;
}
.food p {
    color: #d96b43;
    font-size: 13px;
    font-weight: bold;
}
footer {
    background-color: #162a45;
    color: #dce3ec;
    text-align: right;
    padding: 14px 25px;
    margin-top: 40px;
    border-top: 4px solid #d96b43;
    font-size: 13px;
}

contact html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Contact Us - Hotel Kalyani</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>
    <header>
        <h1>CONTACT US</h1>
        <p>We Would Love To Hear From You</p>
    </header>
    <nav>
        <a href="homepage.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
    </nav>
    <div class="contact">
        <h2>Visit Or Call Us</h2>
        <h3>Our Address</h3>
        <p>Hotel Kalyani</p>
        <p>Paper Mills Road, Perambur, Chennai, Tamil Nadu, India.</p>
        <h3>Phone Number</h3>
        <p>+91 98401 23456</p>
        <h3>Email Address</h3>
        <p>hotelkalyanichennai@gmail.com</p>
        <h3>Opening Hours</h3>
        <p>Open All 7 Days</p>
        <p>7:30 AM - 10:30 PM</p>
    </div>
    <footer>
        <p>Done By: JAYAKUMAR R</p>
        <p>Ref No: 26019389</p>
    </footer>
</body>
</html>

css

body {
    margin: 0;
    padding: 0;
    font-family: Calibri, "Segoe UI", Arial, sans-serif;
    background-color: #f7f3eb;
    color: #1f2933;
}
header {
    background-color: #162a45;
    color: #f8f5ef;
    text-align: center;
    padding: 22px 20px;
    border-bottom: 4px solid #d96b43;
}
header h1 {
    font-family: Georgia, "Times New Roman", serif;
    font-size: 38px;
    margin: 10px;
    letter-spacing: 2px;
    color: #f2b84b;
}
header p {
    font-style: italic;
    color: #dce3ec;
}
nav {
    background-color: #e9e2d4;
    text-align: center;
    padding: 16px;
}
nav a {
    color: #162a45;
    text-decoration: none;
    margin: 6px;
    padding: 8px 18px;
    font-size: 14px;
    font-weight: bold;
    border-radius: 20px;
}
nav a:hover {
    background-color: #162a45;
    color: #f2b84b;
}
.contact {
    text-align: center;
    padding: 25px;
    width: 450px;
    max-width: 80%;
    margin: 40px auto;
    background-color: #ffffff;
    border: 2px solid #e2d9c8;
    border-top: 6px solid #162a45;
    border-radius: 12px;
}
.contact h2 {
    font-family: Georgia, "Times New Roman", serif;
    color: #162a45;
    font-size: 28px;
}
.contact h3 {
    font-family: Georgia, "Times New Roman", serif;
    color: #d96b43;
    margin-top: 25px;
    margin-bottom: 5px;
}
.contact p {
    font-size: 15px;
    color: #4b5563;
    margin-top: 5px;
}
footer {
    background-color: #162a45;
    color: #dce3ec;
    text-align: right;
    padding: 14px 25px;
    margin-top: 40px;
    border-top: 4px solid #d96b43;
    font-size: 13px;
}
```

## OUTPUT:
![alt text](<Screenshot (128).png>)
![alt text](<Screenshot (129).png>)
![alt text](<Screenshot (130).png>)
![alt text](<Screenshot (131).png>)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
