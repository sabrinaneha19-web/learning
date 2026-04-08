<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Happy Paws</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>🐾 Happy Paws</h1> 
    <p>Professional Pet Care Services</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#services">Services</a>
    <a href="#pricing">Pricing</a>
    <a href="#booking">Booking</a>
    <a href="#login">Login</a>
</nav>

<section id="home">
    <h2>Welcome</h2>
    <p>We care for your pets like family.</p>
</section>

<section id="services">
    <h2>Services</h2>
    <ul>
        <li>Pet Grooming</li>
        <li>Pet Sitting</li>
        <li>Vet Consultation</li>
    </ul>
</section>

<section id="pricing">
    <h2>Pricing</h2>
    <table border="1">
        <tr>
            <th>Service</th>
            <th>Price (BDT)</th>
        </tr>
        <tr>
            <td>Grooming</td>
            <td>800</td>
        </tr>
        <tr>
            <td>Pet Sitting</td>
            <td>500/day</td>
        </tr>
        <tr>
            <td>Vet Consultation</td>
            <td>1000</td>
        </tr>
    </table>
</section>

<section id="booking">
    <h2>Book a Service</h2>
    <input type="text" id="petName" placeholder="Pet Name">
    <select id="service">
        <option>Grooming</option>
        <option>Pet Sitting</option>
        <option>Vet Consultation</option>
    </select>
    <button onclick="bookService()">Book Now</button>
    <p id="bookingMsg"></p>
</section>

<section id="login">
    <h2>User Login</h2>
    <input type="text" id="username" placeholder="Username">
    <input type="password" id="password" placeholder="Password">
    <button onclick="login()">Login</button>
    <p id="loginMsg"></p>
</section>
<section id="payment">
    <h2>Payment (bKash)</h2>
    
    <input type="text" id="phone" placeholder="Enter bKash Number">
    <input type="number" id="amount" placeholder="Enter Amount">
    
    <button onclick="payNow()">Pay Now</button>
    
    <p id="paymentMsg"></p>
</section>
<footer>
    <p>© 2026 Happy Paws</p>
</footer>

<script src="script.js"></script>
</body>
</html>
