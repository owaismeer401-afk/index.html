<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>VELIXA | Premium Clothing Brand</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background-color: #f5f5f5;
    }
    header {
      background: #000;
      color: #fff;
      padding: 15px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header h1 {
      margin: 0;
      letter-spacing: 2px;
    }
    nav a {
      color: #fff;
      margin-left: 15px;
      text-decoration: none;
      font-size: 14px;
    }
    .hero {
      background: linear-gradient(to right, #000, #333);
      color: #fff;
      padding: 60px 20px;
      text-align: center;
    }
    .hero h2 {
      font-size: 36px;
      margin-bottom: 10px;
    }
    .hero p {
      font-size: 16px;
      opacity: 0.9;
    }
    .section {
      padding: 40px 20px;
      max-width: 1100px;
      margin: auto;
    }
    .section h3 {
      text-align: center;
      margin-bottom: 30px;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }
    .product {
      background: #fff;
      padding: 15px;
      border-radius: 6px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      text-align: center;
    }
    .product img {
      width: 100%;
      height: 220px;
      object-fit: cover;
      border-radius: 4px;
    }
    .product h4 {
      margin: 10px 0 5px;
    }
    .product p {
      font-size: 14px;
      color: #555;
    }
    .product button {
      margin-top: 10px;
      padding: 10px 15px;
      background: #000;
      color: #fff;
      border: none;
      cursor: pointer;
      border-radius: 4px;
    }
    .collections {
      background: #fff;
      text-align: center;
      padding: 40px 20px;
      margin-top: 40px;
    }
    .collections p {
      font-size: 16px;
      color: #333;
    }
    footer {
      background: #000;
      color: #fff;
      padding: 30px 20px;
      margin-top: 40px;
    }
    footer .footer-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
    }
    footer h4 {
      margin-bottom: 10px;
    }
    footer p, footer a {
      font-size: 14px;
      color: #ccc;
      text-decoration: none;
    }
    footer a:hover {
      color: #fff;
    }
    .copyright {
      text-align: center;
      margin-top: 20px;
      font-size: 13px;
      color: #777;
    }
  </style>
</head>
<body>

<header>
  <h1>VELIXA</h1>
  <nav>
    <a href="#">Home</a>
    <a href="#">Shop</a>
    <a href="#">Collections</a>
    <a href="#">Contact</a>
  </nav>
</header>

<section class="hero">
  <h2>Premium Clothing Redefined</h2>
  <p>VELIXA is a modern luxury clothing brand built for style, comfort, and confidence.</p>
</section>

<section class="section">
  <h3>Featured Products</h3>
  <div class="products">
    <div class="product">
      <img src="https://via.placeholder.com/300x300" alt="Product">
      <h4>VELIXA Signature Tee</h4>
      <p>Premium cotton | Minimal design</p>
      <button>Add to Cart</button>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/300x300" alt="Product">
      <h4>VELIXA Street Hoodie</h4>
      <p>Luxury fit | Urban style</p>
      <button>Add to Cart</button>
    </div>
    <div class="product">
      <img src="https://via.placeholder.com/300x300" alt="Product">
      <h4>VELIXA Classic Wear</h4>
      <p>Modern elegance | Premium fabric</p>
      <button>Add to Cart</button>
    </div>
  </div>
</section>

<section class="collections">
  <h3>Collections</h3>
  <p><strong>We are processing on it.</strong><br>
  Our exclusive collections are coming soon. Stay connected.</p>
</section>

<footer>
  <div class="footer-grid">
    <div>
      <h4>About VELIXA</h4>
      <p>VELIXA is a premium clothing brand focused on quality, minimalism, and modern fashion.</p>
    </div>
    <div>
      <h4>Contact</h4>
      <p>Email: owaismeer080@gmail.com</p>
      <p>Phone: 7780967064</p>
    </div>
    <div>
      <h4>Quick Links</h4>
      <a href="#">Home</a><br>
      <a href="#">Shop</a><br>
      <a href="#">Collections</a><br>
      <a href="#">Contact</a>
    </div>
  </div>
  <div class="copyright">
    Â© 2026 VELIXA. All Rights Reserved.
  </div>
</footer>
