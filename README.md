# MUKESH-MD
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Mukesh Portfolio</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#0f172a;
      color:white;
    }

    header{
      background:#111827;
      padding:20px;
      text-align:center;
      position:sticky;
      top:0;
    }

    header h1{
      color:#38bdf8;
      font-size:32px;
    }

    nav{
      margin-top:10px;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin:0 15px;
      transition:0.3s;
    }

    nav a:hover{
      color:#38bdf8;
    }

    .hero{
      height:90vh;
      display:flex;
      flex-direction:column;
      justify-content:center;
      align-items:center;
      text-align:center;
      padding:20px;
    }

    .hero h2{
      font-size:45px;
      margin-bottom:15px;
    }

    .hero span{
      color:#38bdf8;
    }

    .hero p{
      max-width:600px;
      line-height:1.6;
      color:#d1d5db;
    }

    .btn{
      margin-top:20px;
      padding:12px 25px;
      background:#38bdf8;
      border:none;
      border-radius:8px;
      color:black;
      font-weight:bold;
      cursor:pointer;
      transition:0.3s;
    }

    .btn:hover{
      background:white;
    }

    section{
      padding:60px 20px;
    }

    .title{
      text-align:center;
      margin-bottom:40px;
      font-size:35px;
      color:#38bdf8;
    }

    .about, .skills, .projects{
      max-width:1000px;
      margin:auto;
    }

    .skills-container{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
      gap:20px;
    }

    .skill-box{
      background:#1e293b;
      padding:20px;
      border-radius:12px;
      text-align:center;
      transition:0.3s;
    }

    .skill-box:hover{
      transform:translateY(-5px);
      background:#334155;
    }

    .project-card{
      background:#1e293b;
      padding:20px;
      border-radius:12px;
      margin-bottom:20px;
    }

    footer{
      text-align:center;
      padding:20px;
      background:#111827;
      color:#9ca3af;
    }
  </style>
</head>

<body>

  <header>
    <h1>Mukesh Portfolio</h1>

    <nav>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="hero">
    <h2>Hello, I'm <span>Mukesh</span></h2>

    <p>
      ECE Student | Future Software Developer | AI & Robotics Enthusiast
    </p>

    <button class="btn">Hire Me</button>
  </div>

  <section id="about">
    <h2 class="title">About Me</h2>

    <div class="about">
      <p>
        I am an ECE student interested in web development, AI, robotics,
        and software technologies. I love building projects and learning
        new programming skills.
      </p>
    </div>
  </section>

  <section id="skills">
    <h2 class="title">Skills</h2>

    <div class="skills-container">
      <div class="skill-box">HTML</div>
      <div class="skill-box">CSS</div>
      <div class="skill-box">JavaScript</div>
      <div class="skill-box">Python</div>
      <div class="skill-box">Arduino</div>
      <div class="skill-box">AI Projects</div>
    </div>
  </section>

  <section id="projects">
    <h2 class="title">Projects</h2>

    <div class="projects">

      <div class="project-card">
        <h3>Fire Fighting Robot</h3>
        <p>
          Smart robot using Arduino, flame sensors, water pump,
          and AI safety features.
        </p>
      </div>

      <div class="project-card">
        <h3>Portfolio Website</h3>
        <p>
          Personal responsive portfolio website created using HTML & CSS.
        </p>
      </div>

    </div>
  </section>

  <section id="contact">
    <h2 class="title">Contact</h2>

    <div class="about" style="text-align:center;">
      <p>Email: mukesh@example.com</p>
      <p>Instagram: @mukesh</p>
    </div>
  </section>

  <footer>
    © 2026 Mukesh Portfolio | All Rights Reserved
  </footer>

</body>
</html>
