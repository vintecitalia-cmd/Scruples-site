<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ScruLen | Inclusive Healthcare Apparel</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>ScruLen</h1>
    <nav>
      <a href="#">Home</a> |
      <a href="#">Shop</a> |
      <a href="#">About</a> |
      <a href="#">Contact</a>
    </nav>
    <p>Inclusive. Comfortable. Healthcare Ready.</p>
  </header>

  <div class="container">
    <div class="product">
      <img src="https://via.placeholder.com/300x200?text=Classic+Fit+Scrub" alt="Classic Fit Scrub" />
      <h3>Classic Fit Scrub</h3>
      <p>Breathable cotton blend with reinforced stitching. Available in 6 inclusive sizes.</p>
      <label for="size">Select Size:</label>
      <select>
        <option>XS</option><option>S</option><option>M</option><option>L</option><option>XL</option><option>2XL</option>
      </select>
      <button onclick="addToCart('Classic Fit Scrub')">Add to Cart</button>
      <p class="price">$34.99</p>
    </div>

    <div class="product">
      <img src="https://via.placeholder.com/300x200?text=Desert+Cool+Scrub" alt="Desert Cool Scrub" />
      <h3>Desert Cool Scrub</h3>
      <p>Moisture-wicking, UV-protective fabric designed for hot climates. Mesh ventilation panels.</p>
      <label for="size">Select Size:</label>
      <select>
        <option>XS</option><option>S</option><option>M</option><option>L</option><option>XL</option><option>2XL</option>
      </select>
      <button onclick="addToCart('Desert Cool Scrub')">Add to Cart</button>
      <p class="price">$42.50</p>
    </div>
  </div>

  <section>
    <h2>Contact Us</h2>
    <form id="contactForm">
      <label for="name">Name:</label><br />
      <input type="text" id="name" required /><br /><br />
      <label for="email">Email:</label><br />
      <input type="email" id="email" required /><br /><br />
      <label for="message">Message:</label><br />
      <textarea id="message" rows="4" required></textarea><br /><br />
      <button type="submit">Send Message</button>
    </form>
  </section>

  <section>
    <h2>Your Cart</h2>
    <ul id="cartItems"></ul>
  </section>

  <script src="script.js"></script>
</body>
</html># Scruples-site
