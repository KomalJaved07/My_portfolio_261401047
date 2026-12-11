# My_portfolio_261401047
web development portfolio

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Komal Javed | Computer Engineering Student</title>
  <meta name="description" content="Portfolio of Komal Javed, BS Computer Engineering student at the Institute of Space Technology, Islamabad.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@500;700&family=Karla:wght@400;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --navy: #13233f;
      --navy-soft: #1d3358;
      --teal: #2a9d8f;
      --copper: #c8873a;
      --paper: #f6f7f9;
      --ink: #1f2933;
      --muted: #5b6573;
      --line: #dde2e8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: "Karla", "Segoe UI", Arial, sans-serif;
      background: var(--paper);
      color: var(--ink);
      line-height: 1.65;
      font-size: 17px;
    }
    h1, h2, h3, nav a { font-family: "Chakra Petch", "Trebuchet MS", sans-serif; }
    a { color: var(--teal); }
    a:focus-visible { outline: 3px solid var(--copper); outline-offset: 3px; }

    nav {
      position: sticky; top: 0; z-index: 10;
      background: var(--navy);
      display: flex; flex-wrap: wrap; justify-content: center; gap: 4px 22px;
      padding: 12px 16px;
    }
    nav a { color: #e6ecf3; text-decoration: none; font-size: 15px; }
    nav a:hover { color: var(--copper); }

    header {
      background: var(--navy);
      color: #fff;
      padding: 56px 20px 72px;
      position: relative;
      overflow: hidden;
    }
    header::after {
      content: ""; position: absolute; left: 0; right: 0; bottom: 28px; height: 2px;
      background: repeating-linear-gradient(90deg, var(--copper) 0 60px, transparent 60px 72px);
      opacity: .7;
    }
    .hero {
      max-width: 960px; margin: 0 auto;
      display: flex; align-items: center; gap: 40px; flex-wrap: wrap;
    }
    .hero img {
      width: 170px; height: 170px; object-fit: cover;
      border-radius: 50%; border: 4px solid var(--copper); background: #fff;
    }
    .hero h1 { font-size: clamp(2.4rem, 6vw, 3.6rem); line-height: 1.05; letter-spacing: 1px; }
    .hero p.role { color: var(--teal); font-size: 1.2rem; margin-top: 8px; font-weight: 600; }
    .hero p.intro { color: #c9d3df; max-width: 520px; margin-top: 14px; }

    main { max-width: 960px; margin: 0 auto; padding: 20px; }
    section { padding: 44px 0; border-bottom: 1px solid var(--line); }
    section:last-of-type { border-bottom: none; }
    h2 {
      font-size: 1.7rem; color: var(--navy); margin-bottom: 20px;
      padding-left: 14px; border-left: 5px solid var(--copper);
    }
    h3 { font-size: 1.15rem; color: var(--navy-soft); }
    .muted { color: var(--muted); font-size: 0.95rem; }

    .timeline { list-style: none; border-left: 2px solid var(--teal); margin-left: 8px; }
    .timeline li { position: relative; padding: 0 0 26px 26px; }
    .timeline li::before {
      content: ""; position: absolute; left: -8px; top: 6px;
      width: 14px; height: 14px; border-radius: 50%;
      background: var(--paper); border: 3px solid var(--teal);
    }
    .timeline .date { color: var(--copper); font-weight: 600; font-size: 0.9rem; }

    .skills-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 28px; }
    .tags { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; }
    .tags span {
      background: #fff; border: 1px solid var(--line); border-radius: 6px;
      padding: 5px 12px; font-size: 0.95rem;
    }
    .tags.tech span { border-color: var(--teal); color: var(--navy); }

    .project {
      background: #fff; border: 1px solid var(--line); border-top: 4px solid var(--teal);
      border-radius: 8px; padding: 22px; margin-bottom: 18px;
    }
    .project ul { margin: 10px 0 0 20px; }
    .status { display: inline-block; font-size: 0.85rem; color: var(--copper); font-weight: 600; margin-left: 6px; }

    .contact-list { list-style: none; display: grid; gap: 12px; }
    .contact-list strong { display: inline-block; min-width: 90px; color: var(--navy); }

    footer { background: var(--navy); color: #c9d3df; text-align: center; padding: 22px; font-size: 0.9rem; }

    @media (max-width: 600px) {
      .hero { flex-direction: column; text-align: center; }
      .hero p.intro { margin-left: auto; margin-right: auto; }
      body { font-size: 16px; }
    }
  </style>
</head>
<body>

  <nav>
    <a href="#about">About</a>
    <a href="#education">Education</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#workshops">Workshops</a>
    <a href="#contact">Contact</a>
  </nav>

  <header id="about">
    <div class="hero">
      <img src="profile.jpg" alt="Photo of Komal Javed">
      <div>
        <h1>Komal Javed</h1>
        <p class="role">BS Computer Engineering Student</p>
        <p class="intro">
          I am a Computer Engineering undergraduate at the Institute of Space Technology, Islamabad,
          with growing technical, analytical and communication skills. I have experience in C++
          programming and Arduino-based projects, and I enjoy applying what I learn in class to
          practical problems.
        </p>
      </div>
    </div>
  </header>

  <main>

    <section id="education">
      <h2>Educational Background</h2>
      <ul class="timeline">
        <li>
          <span class="date">Sept 2026 – Present</span>
          <h3>Institute of Space Technology, Islamabad</h3>
          <p>BS Computer Engineering, Electrical Engineering Department</p>
          <p class="muted">Expected graduation: September 2030</p>
        </li>
        <li>
          <span class="date">Aug 2024 – July 2026</span>
          <h3>APS&amp;CS, Garrison Rawalpindi</h3>
          <p>Intermediate in Computer Science</p>
        </li>
        <li>
          <span class="date">Mar 2022 – June 2024</span>
          <h3>The Educators, Chaklala, Rawalpindi</h3>
          <p>Matric in Science with Computer Science</p>
        </li>
      </ul>
    </section>

    <section id="skills">
      <h2>Skills and Interests</h2>
      <div class="skills-grid">
        <div>
          <h3>Technical skills</h3>
          <div class="tags tech">
            <span>C and C++</span><span>Python (basic)</span><span>HTML</span>
            <span>Scratch</span><span>MySQL (basic)</span><span>MS Office</span>
            <span>Google Workspace</span><span>Internet research</span>
          </div>
        </div>
        <div>
          <h3>Core strengths</h3>
          <div class="tags">
            <span>Team collaboration</span><span>Leadership</span><span>Decision-making</span>
            <span>Planning and organization</span><span>Research and analysis</span>
            <span>Written communication</span><span>Presentation skills</span>
          </div>
        </div>
        <div>
          <h3>Interests</h3>
          <div class="tags">
            <span>Embedded systems</span><span>Arduino and electronics</span>
            <span>Programming</span><span>Web development</span>
          </div>
        </div>
        <div>
          <h3>Languages</h3>
          <div class="tags">
            <span>Urdu (fluent)</span><span>Pashto (fluent)</span><span>English (intermediate)</span>
          </div>
        </div>
      </div>
    </section>

    <section id="projects">
      <h2>Projects and Achievements</h2>

      <div class="project">
        <h3>Arduino-Based Smart Dustbin</h3>
        <ul>
          <li>Built an automatic dustbin using an Arduino board, a sensor and a motor, so the lid opens without touching it.</li>
          <li>Wrote the control program and wired the circuit, applying embedded programming and basic electronics.</li>
        </ul>
      </div>

      <div class="project">
        <h3>Programming Fundamentals in C++ <span class="status">In progress</span></h3>
        <ul>
          <li>Lab work and assignments this semester covering variables, input/output, operators, conditionals and loops.</li>
          <li>Solved problems such as number patterns, digit extraction and the Collatz sequence.</li>
        </ul>
      </div>

      <div class="project">
        <h3>Personal Portfolio Website <span class="status">This site</span></h3>
        <ul>
          <li>Designed with HTML and CSS and deployed using GitHub Pages for Applications of ICT.</li>
        </ul>
      </div>

      <div class="project">
        <h3>Award</h3>
        <ul>
          <li>Certificate for the 1st semester of Computer Engineering.</li>
        </ul>
      </div>
    </section>

    <section id="workshops">
      <h2>Workshops Attended</h2>
      <div class="project">
        <h3>Arduino and ESP Workshop</h3>
        <p>Hands-on workshop on programming Arduino and ESP microcontroller boards.</p>
      </div>
    </section>

    <section id="contact">
      <h2>Contact Information</h2>
      <ul class="contact-list">
        <li><strong>Email</strong> <a href="mailto:komal.jav1112@gmail.com">komal.jav1112@gmail.com</a></li>
        <li><strong>Phone</strong> 0318 5169345</li>
        <li><strong>Location</strong> Chaklala Scheme 3, Rawalpindi</li>
      </ul>
    </section>

  </main>

  <footer>
    &copy; 2026 Komal Javed · Built with HTML and CSS · Hosted on GitHub Pages
  </footer>

</body>
</html>