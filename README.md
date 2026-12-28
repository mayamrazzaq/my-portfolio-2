
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background: #0f172a;
            color: white;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 8%;
            background: #111827;
            position: sticky;
            top: 0;
        }

        header h2 {
            color: #38bdf8;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 25px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #38bdf8;
        }

        section {
            padding: 80px 8%;
        }

        .home {
            min-height: 85vh;
            display: flex;
            align-items: center;
        }

        .home h1 {
            font-size: 50px;
            margin-bottom: 15px;
        }

        .home h1 span {
            color: #38bdf8;
        }

        .home p {
            color: #cbd5e1;
            font-size: 18px;
            margin-bottom: 25px;
        }

        .btn {
            display: inline-block;
            background: #38bdf8;
            color: #0f172a;
            padding: 12px 25px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
        }

        .btn:hover {
            background: white;
        }

        h2.section-title {
            text-align: center;
            font-size: 35px;
            margin-bottom: 40px;
            color: #38bdf8;
        }

        .about {
            text-align: center;
            line-height: 1.8;
            color: #cbd5e1;
        }

        .skills-container,
        .projects-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
        }

        .skill, .project {
            background: #1e293b;
            padding: 30px;
            text-align: center;
            border-radius: 10px;
            transition: 0.3s;
        }

        .skill:hover, .project:hover {
            transform: translateY(-8px);
            background: #334155;
        }

        .skill h3, .project h3 {
            color: #38bdf8;
            margin-bottom: 15px;
        }

        .project p {
            color: #cbd5e1;
            line-height: 1.6;
        }

        .contact {
            text-align: center;
        }

        .contact p {
            margin: 15px 0;
            color: #cbd5e1;
        }

        footer {
            background: #111827;
            text-align: center;
            padding: 20px;
            color: #94a3b8;
        }

        @media(max-width: 600px) {
            header {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                margin: 8px;
                font-size: 14px;
            }

            .home h1 {
                font-size: 35px;
            }
        }
    </style>
</head>

<body>

    <!-- Navigation -->
    <header>
        <h2>My first web page</h2>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Home Section -->
    <section class="home" id="home">
        <div>
            <h1>Hello, I'm <span> Hafsa ishfaq</span></h1>
            <p>I'm a Web Developer & Creative Designer.</p>
            <a href="#projects" class="btn">View My Work</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about">
        <h2 class="section-title">About Me</h2>
        <div class="about">
            <p>
                Hello! I'm a passionate web developer who loves
                creating beautiful and responsive websites.
                I enjoy learning new technologies and building
                creative digital experiences.
            </p>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills">
        <h2 class="section-title">My Skills</h2>

        <div class="skills-container">
            <div class="skill">
                <h3>HTML</h3>
                <p>Creating website structures.</p>
            </div>

            <div class="skill">
                <h3>CSS</h3>
                <p>Designing beautiful websites.</p>
            </div>

            <div class="skill">
                <h3>JavaScript</h3>
                <p>Making websites interactive.</p>
            </div>

            <div class="skill">
                <h3>Responsive Design</h3>
                <p>Making websites mobile friendly.</p>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2 class="section-title">My Projects</h2>

        <div class="projects-container">
            <div class="project">
                <h3>Project One</h3>
                <p>A modern personal website built with HTML and CSS.</p>
            </div>

            <div class="project">
                <h3>Project Two</h3>
                <p>A responsive landing page for a business.</p>
            </div>

            <div class="project">
                <h3>Project Three</h3>
                <p>An interactive website using JavaScript.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <h2 class="section-title">Contact Me</h2>

        <p>Email: yourname@gmail.com</p>
        <p>Phone: +92 300 1234567</p>
        <p>Location: Lahore, Pakistan</p>

        <a href="mailto:hafsa@gmail.com" class="btn">
            Send Email
        </a>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 hafsa. All Rights Reserved.</p>
    </footer>

</body>
</html>
