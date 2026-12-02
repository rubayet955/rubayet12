
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rubayet Adnan | Personal Portfolio</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: #080d1b;
            color: white;
        }

        header {
            width: 100%;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            top: 0;
            z-index: 1000;
            background: rgba(8,13,27,0.95);
            border-bottom: 1px solid #1c2945;
        }

        .logo {
            font-size: 25px;
            font-weight: 800;
            color: #00d9ff;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 25px;
            font-size: 14px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #00d9ff;
        }

        section {
            padding: 100px 10%;
            scroll-margin-top: 65px;
        }

        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 50px;
        }

        .hero-content {
            max-width: 650px;
        }

        .hero h3 {
            color: #00d9ff;
            font-size: 20px;
        }

        .hero h1 {
            font-size: clamp(38px, 6vw, 65px);
            font-weight: 800;
            margin: 10px 0;
        }

        .hero h2 {
            font-size: 27px;
            color: #00d9ff;
        }

        .hero p {
            color: #b4c0d5;
            line-height: 1.9;
            margin: 20px 0;
        }

        .profile-img {
            width: 310px;
            height: 310px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #00d9ff;
            box-shadow: 0 0 40px rgba(0,217,255,0.25);
        }

        .btn {
            display: inline-block;
            background: #00d9ff;
            color: #080d1b;
            padding: 12px 28px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            margin-top: 10px;
            transition: 0.3s;
        }

        .btn:hover {
            background: white;
            transform: translateY(-3px);
        }

        .section-title {
            font-size: 36px;
            text-align: center;
            margin-bottom: 45px;
        }

        .section-title span {
            color: #00d9ff;
        }

        .about-text {
            max-width: 850px;
            margin: auto;
            text-align: center;
            color: #b4c0d5;
            line-height: 2;
            font-size: 16px;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
            gap: 25px;
        }

        .card {
            background: #111b30;
            padding: 30px;
            border-radius: 15px;
            border: 1px solid #233553;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
            border-color: #00d9ff;
        }

        .card h3 {
            color: #00d9ff;
            margin-bottom: 15px;
        }

        .card p {
            color: #b4c0d5;
            line-height: 1.8;
            font-size: 14px;
        }

        .vision {
            background: #111b30;
            border-radius: 20px;
            text-align: center;
            padding: 45px;
            max-width: 950px;
            margin: auto;
        }

        .vision p {
            color: #b4c0d5;
            line-height: 2;
        }

        .contact {
            text-align: center;
        }

        .contact p {
            color: #b4c0d5;
            margin: 15px;
        }

        footer {
            text-align: center;
            padding: 25px;
            background: #050914;
            color: #b4c0d5;
            font-size: 13px;
        }

        @media(max-width: 850px) {
            header {
                flex-direction: column;
                gap: 12px;
            }

            nav {
                display: flex;
                flex-wrap: wrap;
                justify-content: center;
                gap: 12px;
            }

            nav a {
                margin: 0;
                font-size: 12px;
            }

            .hero {
                flex-direction: column-reverse;
                text-align: center;
                justify-content: center;
                padding-top: 150px;
            }

            .profile-img {
                width: 220px;
                height: 220px;
            }

            section {
                padding: 90px 7%;
            }
        }
    </style>
</head>

<body>

<header>
    <div class="logo">RUBAYET.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#vision">My Vision</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- HOME SECTION -->
<section class="hero" id="home">

    <div class="hero-content">
        <h3>Hello, I'm</h3>

        <h1>Rubayet Adnan</h1>

        <h2>Student | Web Developer | Digital Marketer</h2>

        <p>
            I'm a passionate student, aspiring web developer,
            digital marketer, and technology enthusiast.
            I love exploring new technologies, learning new things,
            and researching how technology can transform our future.
        </p>

        <a href="#about" class="btn">Explore My Portfolio</a>
    </div>

    <div>
        <!-- Replace profile.jpg with your own photo -->
        <img src="profile.jpg"
             alt="Rubayet Adnan"
             class="profile-img">
    </div>

</section>

<!-- ABOUT SECTION -->
<section id="about">

    <h2 class="section-title">About <span>Me</span></h2>

    <div class="about-text">
        <p>
            My name is Rubayet Adnan. I am a student of
            Rajshahi Cantonment Public School & College.

            Alongside my academic journey, I am passionate about
            web development and digital marketing.

            I enjoy learning about modern technology, exploring
            innovative ideas, and researching the future of the
            digital world.

            I believe that knowledge, creativity, and technology
            can create positive changes in society.
        </p>
    </div>

</section>

<!-- EDUCATION SECTION -->
<section id="education">

    <h2 class="section-title">My <span>Education</span></h2>

    <div class="cards">

        <div class="card">
            <h3>Academic Journey</h3>

            <p>
                Institution: Rajshahi Cantonment
                Public School & College.
                <br><br>
                Status: Student.
            </p>
        </div>

        <div class="card">
            <h3>Self Learning</h3>

            <p>
                I continuously explore web development,
                digital marketing, technology, and
                other modern digital skills through
                self-learning and research.
            </p>
        </div>

    </div>

</section>

<!-- SKILLS SECTION -->
<section id="skills">

    <h2 class="section-title">My <span>Interests</span></h2>

    <div class="cards">

        <div class="card">
            <h3>Web Development</h3>
            <p>
                Interested in creating modern, responsive,
                user-friendly websites and exploring
                new web technologies.
            </p>
        </div>

        <div class="card">
            <h3>Digital Marketing</h3>
            <p>
                Interested in online marketing, digital
                branding, social media, and growing
                businesses through digital platforms.
            </p>
        </div>

        <div class="card">
            <h3>Technology</h3>
            <p>
                Passionate about modern innovations,
                emerging technologies, artificial
                intelligence, and the digital future.
            </p>
        </div>

        <div class="card">
            <h3>Research & Innovation</h3>
            <p>
                I enjoy researching technology trends,
                exploring innovative ideas, and learning
                how technology can solve real-world problems.
            </p>
        </div>

    </div>

</section>

<!-- VISION SECTION -->
<section id="vision">

    <h2 class="section-title">My <span>Vision</span></h2>

    <div class="vision">

        <h3 style="color:#00d9ff; margin-bottom:20px;">
            Dreaming of a Technology-Based Bangladesh
        </h3>

        <p>
            My dream is to see Bangladesh become a leading
            technology-based country.

            I believe technology, innovation, education,
            and research are essential for building a
            smarter and more developed nation.

            I want to contribute to this journey by
            continuously learning, developing my skills,
            researching new ideas, and creating meaningful
            digital solutions.

            My goal is not only to build my own future
            but also to contribute to the technological
            advancement of my country.
        </p>

    </div>

</section>

<!-- CONTACT SECTION -->
<section id="contact" class="contact">

    <h2 class="section-title">Contact <span>Me</span></h2>

    <p>Thank you for visiting my personal portfolio!</p>

    <p>
        Have an idea, project, or opportunity?
        Feel free to connect with me.
    </p>

    <!-- Replace with your real email -->
    <a href="mailto:your-email@example.com" class="btn">
        Contact Me
    </a>

</section>

<footer>
    <p>© 2026 Rubayet Adnan | All Rights Reserved.</p>
    <p>Designed with passion and creativity.</p>
</footer>

</body>
</html>
