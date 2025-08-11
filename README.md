<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SolarShine Services – Dirt Off, Watts Up!</title>
<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background-color: #002b36;
        color: white;
        background-image: url('WhatsApp Image 2025-07-26 at 11.43.40.jpeg');
        background-size: cover;
        background-position: center;
    }
    header {
        text-align: center;
        padding: 20px;
        background: rgba(0,0,0,0.6);
    }
    header img {
        max-width: 200px;
    }
    nav {
        margin-top: 15px;
    }
    nav a {
        color: white;
        margin: 0 10px;
        text-decoration: none;
        font-weight: bold;
    }
    nav a:hover {
        color: #f9c74f;
    }
    section {
        padding: 20px;
        background: rgba(0,0,0,0.7);
        margin: 20px;
        border-radius: 10px;
    }
    .services {
        display: flex;
        flex-wrap: wrap;
        gap: 20px;
    }
    .card {
        background: rgba(255, 255, 255, 0.1);
        padding: 15px;
        border-radius: 8px;
        flex: 1 1 calc(33% - 40px);
        min-width: 250px;
        text-align: center;
    }
    .card h3 {
        color: #f9c74f;
    }
    button {
        background: #f9c74f;
        border: none;
        padding: 10px 15px;
        cursor: pointer;
        font-weight: bold;
        border-radius: 5px;
        margin-top: 10px;
    }
    button:hover {
        background: #f9844a;
        color: white;
    }
    footer {
        background: rgba(0,0,0,0.8);
        text-align: center;
        padding: 10px;
        font-size: 0.9em;
    }
</style>
</head>
<body>

<header>
    <img src="WhatsApp Image 2025-07-26 at 11.43.40.jpeg" alt="SolarShine Logo">
    <h1>SolarShine Services</h1>
    <p>Dirt Off, Watts Up!</p>
    <nav>
        <a href="#services">Services</a>
        <a href="#about">About Us</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section id="services">
    <h2>Our Services</h2>
    <div class="services">
        <div class="card">
            <h3>Residential Cleaning</h3>
            <p>Maximize your home's solar energy output with our professional cleaning services.</p>
        </div>
        <div class="card">
            <h3>Commercial Cleaning</h3>
            <p>Efficient cleaning for large-scale solar farms and rooftop installations.</p>
        </div>
        <div class="card">
            <h3>Maintenance Plans</h3>
            <p>Save money and keep panels spotless with our monthly maintenance packages.</p>
        </div>
    </div>
</section>

<section id="about">
    <h2>About Us</h2>
    <p>SolarShine Services is dedicated to helping South Africans get the most out of their solar panels. We use eco-friendly cleaning methods to improve efficiency and extend the life of your investment.</p>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>📞 Phone: <a href="tel:0681284444" style="color:#f9c74f;">068 128 4444</a></p>
    <p>📧 Email: <a href="mailto:joeshmncube@gmail.com" style="color:#f9c74f;">joeshmncube@gmail.com</a></p>
    <button onclick="alert('Thank you! We will get back to you shortly.')">Request a Quote</button>
</section>

<footer>
    &copy; 2025 SolarShine Services – All Rights Reserved
</footer>

</body>
</html>
