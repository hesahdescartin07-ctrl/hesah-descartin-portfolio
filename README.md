<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>My Digital Portfolio</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    :root { font-family: "Segoe UI", Arial, sans-serif; color: #1f2933; }
    body { margin: 0; background: #f5f7fb; line-height: 1.6; }
    header { background: linear-gradient(135deg, #5a67d8, #805ad5); color: #fff; padding: 3rem 1.5rem; text-align: center; }
    header h1 { margin: 0 0 0.5rem; font-size: 2.5rem; }
    header p { margin: 0; font-size: 1.1rem; opacity: 0.9; }
    main { max-width: 900px; margin: -3rem auto 3rem; padding: 0 1.5rem; }
    section { background: #fff; border-radius: 16px; padding: 2rem; margin-top: 2rem; box-shadow: 0 20px 40px rgba(31,41,51,0.08); }
    h2 { margin-top: 0; font-size: 1.6rem; color: #4c51bf; }
    .two-col { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1.5rem; }
    ul { padding-left: 1.2rem; margin: 0.5rem 0 0; }
    footer { text-align: center; padding: 2rem 1.5rem 3rem; color: #6b7280; font-size: 0.95rem; }
    a.button { display: inline-block; margin-top: 1rem; padding: 0.75rem 1.5rem; border-radius: 999px; background: #4c51bf; color: #fff; text-decoration: none; font-weight: 600; transition: background 0.2s; }
    a.button:hover { background: #434190; }
    .info-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 1rem; }
    .info-card { padding: 1rem; border-radius: 12px; background: #f7f7ff; border: 1px solid #e4e7fb; }
    .info-card span { display: block; font-size: 0.8rem; letter-spacing: 0.08em; text-transform: uppercase; color: #6b7280; }
    .info-card strong { font-size: 1.05rem; color: #1f2933; }
  </style>
</head>
<body>
  <header>
    <h1>Hi, I'm Hesah</h1>
    <p>Creative technologist · Lifelong learner · Storyteller</p>
  </header>

  <main>
    <section>
      <h2>All About Me</h2>
      <p>
        I am Hesah S. Descartin, 25 years old, I currently live in Purok Caimito Brgy. San Juan Sipaway San Carlos City Negros Occidental, I am a simple but determined person who loves to learn, create, and explore new ideas. I enjoy spending quiet time alone, but I also love being with people who make me laugh and inspire me.
      </p>
      <div class="info-grid">
        <div class="info-card">
          <span>Personality</span>
          <strong>Friendly, disciplined, Hardworking</strong>
        </div>
        <div class="info-card">
          <span>Strengths</span>
          <strong>Empathy, resilience, growth mindset</strong>
        </div>
        <div class="info-card">
          <span>Values</span>
          <strong>Family, integrity, lifelong learning</strong>
        </div>
      </div>
    </section>

    <section class="two-col">
      <div>
        <h2>Core Skills</h2>
        <ul>
          <li>Attention to details</li>
          <li>Team Leadership</li>
          <li>Creative Thinking</li>
          <li>Strategic Planning</li>
        </ul>
      </div>
      <div>
        <!-- Empty div as in original -->
      </div>
    </section>

    <section class="two-col">
      <div>
        <h2>Hobbies & Interests</h2>
        <ul>
          <li>Playing volleyball</li>
          <li>Listening to music</li>
          <li>Cooking</li>
          <li>Coding or building simple websites</li>
          
        </ul>
      </div>
      <div>
        <h2>Favorite Things</h2>
        <ul>
          <li>Sunset walks with a good playlist</li>
          <li>Freshly brewed coffee paired with design books</li>
          <li>Color palettes inspired by nature and Filipino textiles</li>
        </ul>
      </div>
    </section>

    <section>
      <h2>My Goal</h2>
      <p>
        My goal in life is to become the best version of myself while building a strong and reliable IT career. I strive to help others through meaningful solutions, live with purpose and kindness, and achieve stability and growth. I also want to work hard for a better future for my family, finish my studies, and find a good job in the future.
 
      </p>
    </section>

   

  <footer>
    © 2025 Hesah Descartin· Portfolio v1.0
  </footer>
</body>
</html>
