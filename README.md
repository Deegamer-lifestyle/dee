<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Adire_n_style | Adire & Ankara Fabrics</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f8f4ed;
      color: #222;
    }

    header {
      background: #123c5a;
      color: white;
      padding: 20px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }

    .logo {
      font-size: 28px;
      font-weight: bold;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 10px;
      font-weight: bold;
    }

    nav a:hover {
      color: #f4c542;
    }

    .hero {
      min-height: 75vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 60px 20px;
      background:
        linear-gradient(rgba(0,0,0,.45), rgba(0,0,0,.45)),
        url("images/adire1.jpg") center/cover;
      color: white;
    }

    .hero-content {
      max-width: 750px;
    }

    .hero h1 {
      font-size: 55px;
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 21px;
      line-height: 1.6;
      margin-bottom: 30px;
    }

    .button {
      display: inline-block;
      padding: 14px 25px;
      background: #f4c542;
      color: #123c5a;
      text-decoration: none;
      border-radius: 30px;
      font-weight: bold;
      margin: 6px;
      transition: .3s;
    }

    .button:hover {
      transform: scale(1.05);
      background: white;
    }

    section {
      padding: 60px 8%;
      text-align: center;
    }

    section h2 {
      color: #123c5a;
      font-size: 35px;
      margin-bottom: 15px;
    }

    .intro {
      max-width: 700px;
      margin: auto;
      line-height: 1.7;
    }

    .gallery {
      margin-top: 35px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .gallery img {
      width: 100%;
      height: 300px;
      object-fit: cover;
      border-radius: 12px;
      box-shadow: 0 5px 15px rgba(0,0,0,.15);
      transition: .3s;
    }

    .gallery img:hover {
      transform: scale(1.03);
    }

    .contact {
      background: #123c5a;
      color: white;
    }

    .contact h2 {
      color: #f4c542;
    }

    .social-links {
      margin-top: 25px;
    }

    .social-links a {
      display: inline-block;
      color: white;
      text-decoration: none;
      padding: 12px 20px;
      margin: 6px;
      border: 1px solid white;
      border-radius: 25px;
      transition: .3s;
    }

    .social-links a:hover {
      background: white;
      color: #123c5a;
    }

    footer {
      background: #082b41;
      color: white;
      text-align: center;
      padding: 20px;
    }

    @media (max-width: 600px) {
      .hero h1 {
        font-size: 38px;
      }

      nav {
        margin-top: 15px;
      }
    }
  </style>
</head>

<body>

  <!-- HEADER -->
  <header>
    <div class="logo">Adire_n_style</div>

    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#gallery">Fabrics</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>


  <!-- HERO -->
  <section class="hero" id="home">
    <div class="hero-content">

      <h1>Adire_n_style</h1>

      <p>
        Discover beautiful Nigerian Adire and Ankara fabrics
        that bring culture, colour and style to every outfit.
      </p>

      <!-- WHATSAPP BUTTON -->
      <a
        class="button"
        href="https://wa.me/2348132994033?text=Hello%20Adire_n_style,%20I%20would%20like%20to%20make%20an%20enquiry."
        target="_blank">
        💬 Chat on WhatsApp
      </a>

      <!-- INSTAGRAM BUTTON -->
      <a
        class="button"
        href="https://www.instagram.com/Adire_n_style/"
        target="_blank">
        📸 Instagram
      </a>

      <!-- FACEBOOK BUTTON -->
      <a
        class="button"
        href="https://www.facebook.com/Adire_n_style/"
        target="_blank">
        👍 Facebook
      </a>

    </div>
  </section>


  <!-- ABOUT -->
  <section id="about">

    <h2>Welcome to Adire_n_style</h2>

    <p class="intro">
      We are a Nigerian fabric brand passionate about beautiful
      Adire and Ankara fabrics. Our goal is to bring you colourful,
      stylish and unique fabrics that celebrate African culture
      and creativity.
    </p>

  </section>


  <!-- FABRIC GALLERY -->
  <section id="gallery">

    <h2>Our Beautiful Fabrics</h2>

    <p>
      Explore some of our beautiful Adire and Ankara collections.
    </p>

    <div class="gallery">

      <!-- Replace these images with your own pictures -->
      <img src="fabric-1.jpg" alt="Beautiful Adire fabric">

      <img src="fabric-2.jpg" alt="Adire fabric">

      <img src="fabric-3.jpg" alt="Beautiful Ankara fabric">

      <img src="fabric-4.jpg" alt="Ankara fabric">

      <img src="fabric-5.jpg" alt="Nigerian Adire">

      <img src="fabric-6.jpg" alt="African Ankara fabric">

    </div>

  </section>


  <!-- CONTACT -->
  <section class="contact" id="contact">

    <h2>Get In Touch</h2>

    <p>
      Interested in our fabrics? Contact Adire_n_style today!
    </p>

    <div class="social-links">

      <a href="https://wa.me/2348132994033" target="_blank">
        WhatsApp: 08132994033
      </a>

      <a href="https://www.instagram.com/Adire_n_style/" target="_blank">
        Instagram: @Adire_n_style
      </a>

      <a href="https://www.facebook.com/Adire_n_style/" target="_blank">
        Facebook: @Adire_n_style
      </a>

    </div>

  </section>


  <!-- FOOTER -->
  <footer>
    <p>
      © 2026 Adire_n_style — Beautiful Adire & Ankara Fabrics
    </p>
  </footer>

</body>
</html>