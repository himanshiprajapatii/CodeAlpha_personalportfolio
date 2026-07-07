<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://kit.fontawesome.com/4d2d2d2d2d.js" crossorigin="anonymous"></script>
</head>
<body>

<header>
    <nav>
        <h2 class="logo">My Portfolio</h2>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

<section id="home" class="hero">
    <h1>Hi, I'm <span>Your Name</span></h1>
    <p>Frontend Developer | CSE Student</p>
    <a href="#projects" class="btn">View Projects</a>
</section>

<section id="about">
    <h2>About Me</h2>
    <p>
        I am a Computer Science Engineering student passionate about web development.
        I enjoy creating responsive and interactive websites using HTML, CSS and JavaScript.
    </p>
</section>

<section id="skills">
    <h2>Skills</h2>

    <div class="skill-box">
        <div class="card">HTML5</div>
        <div class="card">CSS3</div>
        <div class="card">JavaScript</div>
        <div class="card">Git & GitHub</div>
        <div class="card">Responsive Design</div>
        <div class="card">Problem Solving</div>
    </div>
</section>

<section id="projects">
    <h2>Projects</h2>

    <div class="project-container">

        <div class="project">
            <h3>Calculator</h3>
            <p>Responsive Calculator built using HTML, CSS and JavaScript.</p>
        </div>

        <div class="project">
            <h3>Image Gallery</h3>
            <p>Interactive gallery with lightbox and image navigation.</p>
        </div>

        <div class="project">
            <h3>Portfolio Website</h3>
            <p>A modern responsive portfolio website.</p>
        </div>

    </div>

</section>

<section id="contact">

<h2>Contact Me</h2>

<p>Email: yourname@email.com</p>

<p>LinkedIn: linkedin.com/in/yourprofile</p>

<p>GitHub: github.com/yourusername</p>

</section>

<footer>

<p>© 2026 Your Name | All Rights Reserved</p>

</footer>

<script src="script.js"></script>

</body>
</html>
