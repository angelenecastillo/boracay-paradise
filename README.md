<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Boracay Paradise</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
</head>
<body style="
  margin: 0;
  font-family: 'Poppins', sans-serif;
  color: white;
  background: linear-gradient(135deg, #08183A, #152852, #4B3D60, #FD5E53, #FC9C54, #FFE373);
  background-size: 400% 400%;
  animation: sunsetShift 20s ease infinite;
">
  <style>
    @keyframes sunsetShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    html {
      scroll-behavior: smooth;
    }

    nav a:hover {
      color: #FFD166;
      transition: color 0.3s ease;
    }

    /* About section background blur setup */
    .about-bg {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: url('https://media.philstar.com/images/the-philippine-star/lifestyle/travel-and-tourism/20150310/boracay-sand.jpg') center/cover no-repeat;
      filter: blur(4px) brightness(80%);
      z-index: 0;
    }

    .about-content {
      position: relative;
      z-index: 1;
      padding: 100px 10%;
      text-align: center;
      color: white;
      text-shadow: 2px 2px 12px rgba(0, 0, 0, 0.7);
    }
  </style>

  <!-- Header -->
  <header id="navbar" style="
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 10;
    padding: 15px 50px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    backdrop-filter: blur(15px);
    background: rgba(255, 255, 255, 0.1);
    border-bottom: 1px solid rgba(255, 255, 255, 0.3);
    transition: color 0.5s ease, background 0.5s ease;
  ">
    <div style="font-family:'Pacifico', cursive; font-size:2rem; letter-spacing:1px;">Boracay</div>
    <nav>
      <a href="#about" style="text-decoration:none;color:inherit;margin:0 15px;font-weight:600;">About</a>
      <a href="#sunset" style="text-decoration:none;color:inherit;margin:0 15px;font-weight:600;">Sunset</a>
      <a href="#bar" style="text-decoration:none;color:inherit;margin:0 15px;font-weight:600;">Bar</a>
    </nav>
  </header>

  <!-- ABOUT SECTION -->
  <section id="about" style="position: relative; height: 100vh; display: flex; align-items: center; justify-content: center;">
    <div class="about-bg"></div>
    <div class="about-content">
      <h1 style="font-size:3.8rem;font-weight:700;margin-bottom:30px;">Welcome to Boracay</h1>
      <p style="
        font-size:1.25rem;
        max-width:900px;
        margin:auto;
        line-height:1.9;
        text-align:justify;
      ">
        Boracay is a tropical island paradise in the Philippines known for its powdery white sand beaches, turquoise waters, and breathtaking sunsets. It’s a destination where every day ends with a golden glow and nights are filled with music, laughter, and charm. Whether you’re here for relaxation or adventure, Boracay promises a blend of serenity and excitement that captures the essence of island life.
      </p>
    </div>
  </section>

  <!-- SUNSET SECTION -->
  <section id="sunset" style="padding:100px 10%;text-align:center;">
    <img src="https://info.myboracayguide.com/wp-content/uploads/2023/10/Sunset-in-Boracay-Island-1024x683.webp" 
      alt="Boracay Sunset" 
      style="width:100%;max-width:1100px;border-radius:20px;box-shadow:0 10px 35px rgba(0,0,0,0.5);margin-bottom:40px;">
    
    <h2 style="font-weight:700;font-size:2.3rem;margin-bottom:25px;">
      Best Seasons and Months for Sunset Viewing in Boracay
    </h2>
    
    <p style="max-width:900px;margin:auto;font-size:1.1rem;line-height:1.8;text-align:justify;">
      When planning a trip to Boracay for stunning sunsets, timing is key. The best months for sunset viewing generally fall within the dry season, from <strong>November to May</strong>.
    </p>
    
    <div style="max-width:900px;margin:40px auto 0 auto;text-align:justify;font-size:1.05rem;line-height:1.8;">
      <p><strong>🌤️ November to February:</strong> Cool and comfortable with clear skies, making it an ideal time for vibrant sunset views. These months provide perfect conditions for enjoying the island’s natural charm — especially during evenings when the sky glows in fiery hues of orange, pink, and violet.</p>

      <p><strong>☀️ March to May:</strong> Warm and lively, with striking sunsets and a bustling island atmosphere. Days are filled with sunshine and energy, and the evenings reward you with radiant golden skies fading into purple tones.</p>

      <p><strong>🌧️ June to October:</strong> Rainy but rewarding; late afternoon clearings often lead to dramatic and breathtaking sunset displays. Despite the showers, those who wait are treated to unforgettable skies painted with deep and moody contrasts.</p>
    </div>
  </section>

  <!-- BAR SECTION -->
  <section id="bar" style="padding:100px 10%;text-align:center;">
    <img src="https://www.telegraph.co.uk/multimedia/archive/03370/cocktails_3370173b.jpg" 
      alt="Boracay Bar" 
      style="width:100%;max-width:1100px;border-radius:20px;box-shadow:0 10px 35px rgba(0,0,0,0.5);margin-bottom:40px;">
    
    <h2 style="font-weight:700;font-size:2.3rem;margin-bottom:25px;">
      Sunset to Nightlife: Experience Boracay's Bars
    </h2>
    
    <p style="max-width:900px;margin:auto;font-size:1.1rem;line-height:1.8;text-align:justify;">
      Watching the sunset in Boracay is just the start of an evening filled with vibrant activities. As night falls, the island transforms into a lively hub with music, laughter, and nightlife. Enjoy live music, night markets, beach parties, and themed bars with dance parties and fire-dancing performances. For a relaxed evening, head to Angol Beach for a romantic atmosphere, or explore sports bars and gay-friendly events, all offering happy hour deals and signature drinks.
    </p>

    <p style="max-width:900px;margin:40px auto 0 auto;text-align:justify;font-size:1.05rem;line-height:1.8;">
      For those looking to savor the Boracay sunset with a refreshing drink, the island’s bars provide spectacular views and ambiance. Here are some top places to consider:
    </p>

    <div style="max-width:900px;margin:20px auto 0 auto;text-align:justify;font-size:1.05rem;line-height:1.8;">
      <p><strong>🍹 Om Bar:</strong> Located on White Beach, Om Bar is perfect for enjoying icy cold sundowners as the sun makes its descent, providing an excellent view and lively atmosphere.</p>

      <p><strong>🎶 Epic Boracay:</strong> Situated in the district center of Boracay, Epic Boracay is a hub of activity, making it an ideal spot for watching the sunset and then continuing the night with vibrant entertainment.</p>

      <p><strong>🌅 Aplaya:</strong> Found by White Beach, Aplaya offers a relaxed setting with stunning views of the sunset and a great selection of cocktails and cold beers.</p>

      <p><strong>🍸 Cocoloco:</strong> Located on Angol Beach, this bar is known for its vibrant atmosphere and stunning sunset views, making it a great place to relax and reflect.</p>

      <p><strong>🍷 Dinibeach Bar:</strong> Located in Dinibeach, this spot offers a serene setting with picturesque sunset views, perfect for a tranquil evening.</p>

      <p>As night falls, the entertainment continues with fire-dancing shows that illuminate the beach with mesmerizing performances. The combination of a stunning dusk, a refreshing drink, and a vibrant show creates an unforgettable experience that encapsulates the spirit of Boracay. These moments, shared with friends new and old, become the highlights of any trip to this beautiful island. Make sure to explore different places to fully enjoy the diverse nightlife and captivating sunsets Boracay has to offer.</p>
    </div>
  </section>

  <!-- Navbar scroll color -->
  <script>
    const navbar = document.getElementById('navbar');
    window.addEventListener('scroll', () => {
      const scrollY = window.scrollY;
      if (scrollY > window.innerHeight / 2) {
        navbar.style.color = '#08183A';
        navbar.style.background = 'rgba(255,255,255,0.3)';
      } else {
        navbar.style.color = '#fff';
        navbar.style.background = 'rgba(0,0,0,0.2)';
      }
    });
  </script>
</body>
</html>
