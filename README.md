

<html lang="en">

<head>

  <meta charset="UTF-8" />

  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>

  <title>Garden of Eden Yard Service | Nature Perfected</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">

  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

  <style>

    *{

      margin:0;

      padding:0;

      box-sizing:border-box;

      scroll-behavior:smooth;

    }

    :root{

      --gold:#d8b25b;

      --green:#0f2b1d;

      --green2:#173b28;

      --light:#f5f2ea;

      --dark:#08110c;

      --white:#ffffff;

      --text:#cfcfcf;

    }

    body{

      font-family:'Montserrat',sans-serif;

      background:#fff;

      overflow-x:hidden;

      color:#111;

    }

    h1,h2,h3,h4{

      font-family:'Cormorant Garamond',serif;

      font-weight:600;

    }

    img{

      max-width:100%;

      display:block;

    }

    a{

      text-decoration:none;

    }

    .container{

      width:90%;

      max-width:1450px;

      margin:auto;

    }

    section{

      position:relative;

    }

    /* =========================

       HEADER

    ========================== */

    header{

      position:absolute;

      width:100%;

      top:0;

      left:0;

      z-index:999;

      padding:30px 0;

    }

    .navbar{

      display:flex;

      justify-content:space-between;

      align-items:center;

    }

    .logo{

      display:flex;

      flex-direction:column;

      gap:2px;

    }

    .logo h2{

      color:var(--gold);

      font-size:42px;

      line-height:1;

      letter-spacing:1px;

    }

    .logo span{

      color:white;

      letter-spacing:4px;

      text-transform:uppercase;

      font-size:13px;

    }

    nav{

      display:flex;

      gap:38px;

      align-items:center;

    }

    nav a{

      color:white;

      text-transform:uppercase;

      font-size:13px;

      font-weight:600;

      letter-spacing:1.5px;

      transition:.3s;

    }

    nav a:hover{

      color:var(--gold);

    }

    .btn{

      padding:16px 30px;

      background:var(--gold);

      color:#111;

      font-weight:700;

      border-radius:6px;

      transition:.3s;

      display:inline-block;

    }

    .btn:hover{

      transform:translateY(-3px);

      box-shadow:0 10px 30px rgba(0,0,0,.2);

    }

    .btn-outline{

      background:transparent;

      border:1px solid rgba(255,255,255,.35);

      color:white;

    }

    /* =========================

       HERO

    ========================== */

    .hero{

      height:100vh;

      min-height:950px;

      background:

      linear-gradient(rgba(0,0,0,.55),rgba(0,0,0,.65)),

      url('https://images.unsplash.com/photo-1506744038136-46273834b3fb?q=80&w=1974&auto=format&fit=crop');

      background-size:cover;

      background-position:center;

      display:flex;

      align-items:center;

      position:relative;

      overflow:hidden;

    }

    .hero::after{

      content:'';

      position:absolute;

      width:100%;

      height:180px;

      bottom:0;

      left:0;

      background:linear-gradient(to top, #fff, transparent);

    }

    .hero-content{

      position:relative;

      z-index:2;

      max-width:900px;

      margin-top:100px;

    }

    .hero-small{

      color:var(--gold);

      text-transform:uppercase;

      letter-spacing:4px;

      margin-bottom:20px;

      font-weight:600;

      font-size:14px;

    }

    .hero h1{

      font-size:140px;

      line-height:.88;

      color:white;

      margin-bottom:30px;

    }

    .hero h1 span{

      color:var(--gold);

    }

    .hero p{

      color:#f2f2f2;

      font-size:22px;

      line-height:1.9;

      max-width:760px;

      margin-bottom:45px;

    }

    .hero-buttons{

      display:flex;

      gap:20px;

    }

    /* =========================

       SECTION TITLE

    ========================== */

    .section{

      padding:120px 0;

    }

    .section-title{

      text-align:center;

      margin-bottom:70px;

    }

    .section-title span{

      color:var(--gold);

      text-transform:uppercase;

      letter-spacing:4px;

      font-size:13px;

      font-weight:700;

    }

    .section-title h2{

      font-size:72px;

      color:var(--green);

      margin-top:15px;

      margin-bottom:15px;

    }

    .section-title p{

      color:#666;

      font-size:19px;

    }

    /* =========================

       SERVICES

    ========================== */

    .services-grid{

      display:grid;

      grid-template-columns:repeat(auto-fit,minmax(260px,1fr));

      gap:30px;

    }

    .service-card{

      background:white;

      border-radius:24px;

      padding:50px 35px;

      box-shadow:0 12px 40px rgba(0,0,0,.07);

      transition:.4s;

      text-align:center;

      border:1px solid rgba(0,0,0,.04);

    }

    .service-card:hover{

      transform:translateY(-12px);

      box-shadow:0 20px 60px rgba(0,0,0,.12);

    }

    .service-icon{

      width:95px;

      height:95px;

      border-radius:50%;

      background:var(--green);

      display:flex;

      align-items:center;

      justify-content:center;

      font-size:42px;

      margin:0 auto 30px;

    }

    .service-card h3{

      font-size:36px;

      color:var(--green);

      margin-bottom:15px;

    }

    .service-card p{

      color:#666;

      line-height:1.9;

      font-size:15px;

    }

    /* =========================

       ABOUT

    ========================== */

    .about{

      background:var(--light);

    }

    .about-wrapper{

      display:grid;

      grid-template-columns:1fr 1fr;

      gap:70px;

      align-items:center;

    }

    .about-image img{

      border-radius:30px;

      height:700px;

      object-fit:cover;

      width:100%;

      box-shadow:0 20px 70px rgba(0,0,0,.2);

    }

    .about-content span{

      color:var(--gold);

      text-transform:uppercase;

      letter-spacing:4px;

      font-weight:700;

      font-size:13px;

    }

    .about-content h2{

      font-size:72px;

      line-height:1;

      color:var(--green);

      margin:20px 0 30px;

    }

    .about-content p{

      font-size:18px;

      line-height:2;

      color:#555;

      margin-bottom:25px;

    }

    .about-features{

      display:grid;

      grid-template-columns:1fr 1fr;

      gap:25px;

      margin-top:40px;

    }

    .feature{

      background:white;

      padding:25px;

      border-radius:18px;

    }

    .feature h4{

      color:var(--green);

      font-size:28px;

      margin-bottom:10px;

    }

    .feature p{

      font-size:14px;

      line-height:1.8;

      margin:0;

    }

    /* =========================

       GALLERY

    ========================== */

    .gallery-grid{

      display:grid;

      grid-template-columns:repeat(3,1fr);

      gap:24px;

    }

    .gallery-item{

      overflow:hidden;

      border-radius:22px;

      position:relative;

    }

    .gallery-item img{

      height:340px;

      width:100%;

      object-fit:cover;

      transition:.6s;

    }

    .gallery-item:hover img{

      transform:scale(1.08);

    }

    /* =========================

       TESTIMONIALS

    ========================== */

    .testimonials{

      background:

      linear-gradient(rgba(8,17,12,.92),rgba(8,17,12,.92)),

      url('https://images.unsplash.com/photo-1501785888041-af3ef285b470?q=80&w=1974&auto=format&fit=crop');

      background-size:cover;

      background-position:center;

      color:white;

    }

    .testimonials .section-title h2{

      color:white;

    }

    .testimonials .section-title p{

      color:#ccc;

    }

    .testimonial-grid{

      display:grid;

      grid-template-columns:repeat(auto-fit,minmax(320px,1fr));

      gap:30px;

    }

    .testimonial{

      border:1px solid rgba(255,255,255,.1);

      padding:40px;

      border-radius:24px;

      background:rgba(255,255,255,.03);

      backdrop-filter:blur(12px);

    }

    .stars{

      color:var(--gold);

      font-size:22px;

      margin-bottom:18px;

    }

    .testimonial p{

      line-height:2;

      color:#ddd;

      margin-bottom:25px;

    }

    .testimonial h4{

      color:var(--gold);

      font-size:28px;

    }

    /* =========================

       CONTACT

    ========================== */

    .contact{

      background:var(--green);

      color:white;

    }

    .contact-wrapper{

      display:grid;

      grid-template-columns:1fr 1fr;

      gap:60px;

      align-items:start;

    }

    .contact-info span{

      color:var(--gold);

      letter-spacing:4px;

      text-transform:uppercase;

      font-size:13px;

      font-weight:700;

    }

    .contact-info h2{

      font-size:72px;

      line-height:1;

      margin:20px 0 30px;

    }

    .contact-info p{

      line-height:2;

      color:#d5d5d5;

      margin-bottom:35px;

      font-size:18px;

    }

    .info-box{

      margin-bottom:20px;

      font-size:18px;

      color:white;

    }

    .contact-form{

      background:white;

      padding:50px;

      border-radius:28px;

      box-shadow:0 20px 60px rgba(0,0,0,.25);

    }

    .contact-form input,

    .contact-form textarea{

      width:100%;

      padding:18px;

      border:1px solid #ddd;

      border-radius:10px;

      margin-bottom:20px;

      font-family:'Montserrat',sans-serif;

      font-size:15px;

    }

    .contact-form textarea{

      height:180px;

      resize:none;

    }

    .contact-form button{

      border:none;

      cursor:pointer;

      width:100%;

      font-size:16px;

    }

    /* =========================

       FOOTER

    ========================== */

    footer{

      background:#050a07;

      color:white;

      padding:45px 0;

    }

    .footer-wrapper{

      display:flex;

      justify-content:space-between;

      align-items:center;

      flex-wrap:wrap;

      gap:20px;

    }

    footer p{

      color:#999;

    }

    /* =========================

       RESPONSIVE

    ========================== */

    @media(max-width:1200px){

      .hero h1{

        font-size:100px;

      }

      .gallery-grid{

        grid-template-columns:repeat(2,1fr);

      }

      .about-wrapper,

      .contact-wrapper{

        grid-template-columns:1fr;

      }

    }

    @media(max-width:900px){

      nav{

        display:none;

      }

      .hero h1{

        font-size:72px;

      }

      .section-title h2,

      .about-content h2,

      .contact-info h2{

        font-size:52px;

      }

      .gallery-grid{

        grid-template-columns:1fr;

      }

      .hero-buttons{

        flex-direction:column;

      }

    }

    @media(max-width:600px){

      .hero{

        min-height:850px;

      }

      .hero h1{

        font-size:58px;

      }

      .hero p{

        font-size:18px;

      }

      .section{

        padding:90px 0;

      }

      .section-title h2,

      .about-content h2,

      .contact-info h2{

        font-size:42px;

      }

      .about-features{

        grid-template-columns:1fr;

      }

      .contact-form{

        padding:35px;

      }

    }

  </style>

</head>

<body>

  <!-- HEADER -->

  <header>

    <div class="container navbar">

      <div class="logo">

        <h2>Garden of Eden</h2>

        <span>Nature Perfected</span>

      </div>

      <nav>

        <a href="#">Home</a>

        <a href="#">Services</a>

        <a href="#">Gallery</a>

        <a href="#">About</a>

        <a href="#">Testimonials</a>

        <a href="#">Contact</a>

      </nav>

      <a href="#" class="btn">Free Estimate</a>

    </div>

  </header>

  <!-- HERO -->

  <section class="hero">

    <div class="container">

      <div class="hero-content">

        <div class="hero-small">

          Yard Maintenance

        </div>

        <h1>

          Nature <br>

          <span>Perfected</span>

        </h1>

        <p>

          Serving Honolulu, Diamond Head, Kahala, Hawaii Kai,

          Manoa, Palolo, Aina Haina, and Portlock with premium

          landscaping, lawn care,

          & estate maintenance,
    

    
  

        </p>

        <div class="hero-buttons">

          

        



      </div>

    </div>

  </section>

  <!-- SERVICES -->

  <section class="section">

    <div class="container">

      <div class="section-title">

        <span>Our Services</span>

        <h2>Premium Landscaping Services</h2>

        <p>

          Expert care. Exceptional results. Beautiful outdoor spaces.

        </p>

      </div>

      <div class="services-grid">

        <div class="service-card">

          <div class="service-icon">🌴</div>

          <h3>Lawn Maintenance</h3>

          <p>

            Meticulous mowing, edging, trimming, fertilization,

            and precision lawn care for vibrant luxury properties.

          </p>

        </div>

        <div class="service-card">

          <div class="service-icon">🌺</div>

          <h3>Tropical Garden Design</h3>

          <p>

           Quick cleanup services

          </p>

        </div>

        <div class="service-card">

          <div class="service-icon">💧</div>

          <h3>Irrigation Systems</h3>

          <p>

            Efficient irrigation solutions that keep landscapes lush,

            healthy, and perfectly maintained year-round.

          </p>

        </div>

        <div class="service-card">

          <div class="service-icon">🏝️</div>

          <h3>Estate Property Maintenance</h3>

          <p>

            White-glove landscaping and maintenance services

            tailored for homes and estates.

          </p>

        </div>

      </div>

    </div>

  </section>

  <!-- ABOUT -->

  <section class="section about">

    <div class="container about-wrapper">

      <div class="about-image">

        <img src="https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?q=80&w=1974&auto=format&fit=crop">

      </div>

      <div class="about-content">

        <span>About Us</span>

        <h2>Dedicated to Paradise</h2>

        <p>

          At Garden of Eden Yard Service, we believe every property

          deserves to feel like paradise. Our mission is to create

          elegant outdoor environments inspired by the lush beauty

          of Hawaii.

        </p>

        <p>

          With precision craftsmanship, attention to detail, and

          landscaping expertise, we transform ordinary

          yards into luxury tropical escapes.

        </p>

        <div class="about-features">

          <div class="feature">

            <h4>Local Expertise</h4>

            <p>

              Deep understanding of Hawaii’s climate,

              tropical plants, and landscaping needs.

            </p>

          </div>

          <div class="feature">

            <h4>Luxury Quality</h4>

            <p>

              Premium landscaping solutions designed

              for homes and estate properties.

            </p>

          </div>

        </div>

      </div>

    </div>

  </section>

  <!-- GALLERY -->

  <section class="section">

    <div class="container">

      <div class="section-title">

        <span>Our Work</span>

        <h2>Transforming Outdoor Spaces</h2>

        <p>

          Luxury landscaping tailored for Hawaii living.

        </p>

      </div>

      <div class="gallery-grid">

        <div class="gallery-item">

          <img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?q=80&w=1974&auto=format&fit=crop">

        </div>

        <div class="gallery-item">

          <img src="https://images.unsplash.com/photo-1494526585095-c41746248156?q=80&w=1974&auto=format&fit=crop">

        </div>

        <div class="gallery-item">

          <img src="https://images.unsplash.com/photo-1465146344425-f00d5f5c8f07?q=80&w=1974&auto=format&fit=crop">

        </div>

        <div class="gallery-item">

          <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?q=80&w=1974&auto=format&fit=crop">

        </div>

        <div class="gallery-item">

          <img src="https://images.unsplash.com/photo-1469474968028-56623f02e42e?q=80&w=1974&auto=format&fit=crop">

        </div>

        <div class="gallery-item">

          <img src="https://images.unsplash.com/photo-1501785888041-af3ef285b470?q=80&w=1974&auto=format&fit=crop">

        </div>

      </div>

    </div>

  </section>

  <!-- TESTIMONIALS -->

  <section class="section testimonials">

    <div class="container">

      <div class="section-title">

        <span>Testimonials</span>

        <h2>What Our Clients Say</h2>

        <p>

          Trusted by homeowners throughout Honolulu.

        </p>

      </div>

      <div class="testimonial-grid">

        <div class="testimonial">

          <div class="stars">★★★★★</div>

          <p>

            Garden of Eden Yard Service completely transformed

            our property. Their attention to detail and

            professionalism is unmatched.

          </p>

          <h4>— Jason K.</h4>

        </div>

        <div class="testimonial">

          <div class="stars">★★★★★</div>

          <p>

            Reliable, friendly, and incredibly talented.

            Our landscaping has never looked better.

          </p>

          <h4>— Leilani M.</h4>

        </div>

        <div class="testimonial">

          <div class="stars">★★★★★</div>

          <p>

            From design to maintenance, they take care

            of everything. Our yard is now our favorite

            part of the home.

          </p>

          <h4>— Chris P.</h4>

        </div>

      </div>

    </div>

  </section>

  <!-- CONTACT -->

  <section class="section contact">

    <div class="container contact-wrapper">

      <div class="contact-info">

        <span>Get In Touch</span>

        <h2>Let’s Bring Your Vision To Life</h2>

        <p>

          Contact Garden of Eden Yard Service today for

          a premium landscaping consultation and free estimate.

        </p>

        <div class="info-box">

          📞 (808) 707-9577

        </div>

        <div class="info-box">

          ✉️ ahaynal@yahoo.com

        </div>

        <div class="info-box">

          📍 Honolulu • Diamond Head • Kahala • Hawaii Kai • Manoa • Palolo • Aina Haina • Portlock

        </div>

      </div>

      <form class="contact-form">

        <input type="text" placeholder="Full Name">

        <input type="email" placeholder="Email Address">

        <input type="tel" placeholder="Phone Number">

        <textarea placeholder="Tell us about your project"></textarea>

        <button class="btn">

          Send Message

        </button>

      </form>

    </div>

  </section>

  <!-- FOOTER -->

  <footer>

    <div class="container footer-wrapper">

      <div class="logo">

        <h2>Garden of Eden</h2>

        <span>Nature Perfected</span>

      </div>

      <p>

        © 2026 Garden of Eden Yard Service — Honolulu, Hawaii

      </p>

    </div>

  </footer>

</body>

</html>
