# Ex.07 Restaurant Website
## Date: 02-12-2026
## Ref No: 26015644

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
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Royal Feast Restaurant</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Georgia, serif;
    background: #111;
    color: white;
}

/* Navigation */
header {
    background: #080808;
    padding: 22px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: #d6aa50;
    font-size: 28px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
}

nav a:hover {
    color: #d6aa50;
}

/* Home */
.hero {
    height: 550px;
    background: linear-gradient(#0009,#0009),
    url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4")
    center/cover;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.hero h1 {
    color: #e5bd70;
    font-size: 60px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 21px;
    margin-bottom: 30px;
}

.btn {
    display: inline-block;
    background: #c49a45;
    color: black;
    padding: 14px 30px;
    text-decoration: none;
    font-weight: bold;
    border-radius: 4px;
}

.btn:hover {
    background: white;
}

/* Common Sections */
section {
    padding: 65px 8%;
    text-align: center;
}

.heading {
    color: #d6aa50;
    font-size: 36px;
    margin-bottom: 25px;
}

/* About */
.about p {
    color: #ccc;
    font-size: 18px;
    line-height: 1.8;
    max-width: 850px;
    margin: auto;
}

/* Menu */
.menu {
    background: #191919;
}

.menu-container {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 25px;
}

.card {
    background: #252525;
    border: 1px solid #514022;
    border-radius: 10px;
    overflow: hidden;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: #e5bd70;
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.card h3 {
    color: #e5bd70;
    margin: 15px;
}

.card p {
    color: #ccc;
    padding: 0 12px;
}

.price {
    color: #e5bd70;
    font-size: 22px;
    padding: 15px;
}

/* Special Offer */
.offer {
    background: linear-gradient(#0009,#0009),
    url("https://images.unsplash.com/photo-1414235077428-338989a2e8c0")
    center/cover;
}

.offer h2 {
    color: #e5bd70;
    font-size: 38px;
    margin-bottom: 20px;
}

.offer p {
    margin-bottom: 25px;
    font-size: 19px;
}

/* Contact */
.contact {
    background: #191919;
    line-height: 2.2;
}

.contact h2 {
    color: #e5bd70;
}

/* Footer */
footer {
    background: #080808;
    text-align: center;
    padding: 22px;
    color: #aaa;
}

@media(max-width: 650px) {
    header {
        flex-direction: column;
        gap: 18px;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
    }

    .hero h1 {
        font-size: 38px;
    }
}
</style>
</head>

<body>

<!-- Navigation -->
<header>
    <div class="logo">ROYAL FEAST</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#menu">Menu</a>
        <a href="#offer">Offers</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- Home -->
<div class="hero" id="home">
    <div>
        <h1>Royal Feast</h1>
        <p>Experience Luxury. Taste Perfection.</p>
        <a href="#menu" class="btn">Explore Menu</a>
    </div>
</div>

<!-- About -->
<section class="about" id="about">
    <h2 class="heading">Our Story</h2>
    <p>
        Welcome to Royal Feast! We serve delicious food
        prepared with fresh ingredients and authentic recipes.
        Enjoy a luxurious dining experience with family
        and friends. Every meal is made with love and passion.
    </p>
</section>

<!-- Menu -->
<section class="menu" id="menu">
    <h2 class="heading">Our Special Menu</h2>

    <div class="menu-container">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38" alt="Pizza">
            <h3>Cheese Pizza</h3>
            <p>Fresh pizza with extra cheese.</p>
            <div class="price">₹199</div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601" alt="Pasta">
            <h3>Italian Pasta</h3>
            <p>Creamy pasta with Italian flavours.</p>
            <div class="price">₹249</div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd" alt="Burger">
            <h3>Classic Burger</h3>
            <p>Fresh burger with tasty fillings.</p>
            <div class="price">₹149</div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587" alt="Cake">
            <h3>Chocolate Cake</h3>
            <p>Rich and delicious chocolate dessert.</p>
            <div class="price">₹179</div>
        </div>

    </div>
</section>

<!-- Offer -->
<section class="offer" id="offer">
    <h2>Special Weekend Offer</h2>
    <p>Enjoy delicious food and unforgettable moments!</p>
    <a href="#contact" class="btn">Visit Us Today</a>
</section>

<!-- Contact -->
<section class="contact" id="contact">
    <h2 class="heading">Contact Us</h2>
    <p>📍 Chennai, Tamil Nadu, India</p>
    <p>📞 +91 98765 43210</p>
    <p>✉ royalfeast@gmail.com</p>
    <p>Opening Hours: 10 AM - 11 PM</p>
</section>

<!-- Footer -->
<footer>
    <p>© 2026 Royal Feast Restaurant</p>
    <p>Where Every Meal Feels Special</p>
</footer>

</body>
</html>
```

## OUTPUT:

<img width="1897" height="836" alt="EXP 5 (1)" src="https://github.com/user-attachments/assets/c6176344-af7b-432b-bbcc-33870f71ae8b" />
<img width="1895" height="1072" alt="EXP 5 (2)" src="https://github.com/user-attachments/assets/cc169e9c-6ae2-4110-9b6a-b0e326badc3d" />



## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
