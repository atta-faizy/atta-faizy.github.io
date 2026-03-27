# atta-faizy.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Attaullah Faizy | Portfolio</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, Helvetica, sans-serif;
}

body{
background:#0f172a;
color:white;
line-height:1.6;
}

header{
background:#020617;
padding:20px 10%;
display:flex;
justify-content:space-between;
align-items:center;
}

header h1{
font-size:24px;
}

nav a{
color:white;
margin-left:20px;
text-decoration:none;
font-weight:bold;
}

.hero{
height:80vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
}

.hero h2{
font-size:40px;
margin-bottom:10px;
}

.hero p{
max-width:600px;
opacity:0.8;
}

.btn{
display:inline-block;
margin-top:20px;
padding:12px 25px;
background:#3b82f6;
border-radius:6px;
text-decoration:none;
color:white;
}

section{
padding:60px 10%;
}

.section-title{
text-align:center;
margin-bottom:40px;
font-size:28px;
}

.skills{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
gap:20px;
}

.skill{
background:#1e293b;
padding:20px;
border-radius:8px;
text-align:center;
}

.projects{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.project{
background:#1e293b;
padding:20px;
border-radius:8px;
}

.project h3{
margin-bottom:10px;
}

.contact{
text-align:center;
}

footer{
text-align:center;
padding:20px;
background:#020617;
margin-top:40px;
}

</style>
</head>

<body>

<header>
<h1>Attaullah Faizy</h1>
<nav>
<a href="#about">About</a>
<a href="#skills">Skills</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero">
<h2>Computer Science Student</h2>
<p>I am passionate about programming, software development, and building useful digital solutions.</p>
<a href="#projects" class="btn">View My Work</a>
</section>

<section id="about">
<h2 class="section-title">About Me</h2>
<p style="text-align:center; max-width:700px; margin:auto;">
I am a Computer Science student interested in web development, programming, and technology. 
I enjoy solving problems and building applications that help people and businesses.
</p>
</section>

<section id="skills">
<h2 class="section-title">Skills</h2>

<div class="skills">
<div class="skill">HTML</div>
<div class="skill">CSS</div>
<div class="skill">JavaScript</div>
<div class="skill">Python</div>
<div class="skill">GitHub</div>
<div class="skill">Database</div>
</div>

</section>

<section id="projects">
<h2 class="section-title">Projects</h2>

<div class="projects">

<div class="project">
<h3>Student Management System</h3>
<p>Software to manage student records and information.</p>
</div>

<div class="project">
<h3>Portfolio Website</h3>
<p>A personal website to present my skills and projects.</p>
</div>

<div class="project">
<h3>To-Do List App</h3>
<p>Task management application built with JavaScript.</p>
</div>

</div>

</section>

<section id="contact">
<h2 class="section-title">Contact</h2>

<div class="contact">
<p>Email: your@email.com</p>
<p>GitHub: github.com/yourusername</p>
<p>LinkedIn: linkedin.com/in/yourprofile</p>
</div>

</section>

<footer>
<p>© 2026 Attaullah Faizy | Portfolio</p>
</footer>

</body>
</html>
