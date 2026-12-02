
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rubayet Adnan | Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #0b1020;
    color: white;
}

/* NAVBAR */
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #10182b;
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: #38bdf8;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 22px;
    transition: .3s;
}

nav a:hover {
    color: #38bdf8;
}

/* HOME */
.home {
    min-height: 90vh;
    display: flex;
    justify-content: space-around;
    align-items: center;
    padding: 60px 8%;
    flex-wrap: wrap;
    gap: 40px;
}

.home-text {
    max-width: 550px;
}

.home-text h3 {
    font-size: 25px;
    color: #38bdf8;
}

.home-text h1 {
    font-size: 55px;
    margin: 15px 0;
}

.home-text p {
    color: #cbd5e1;
    line-height: 1.8;
    font-size: 17px;
}

.btn {
    display: inline-block;
    margin-top: 25px;
    padding: 13px 28px;
    background: #38bdf8;
    color: #0b1020;
    text-decoration: none;
    border-radius: 30px;
    font-weight: bold;
    transition: .3s;
}

.btn:hover {
    background: white;
    transform: translateY(-4px);
}

/* PROFILE IMAGE */
.profile-img {
    width: 300px;
    height: 300px;
    border-radius: 50%;
    object-fit: cover;
    border: 6px solid #38bdf8;
    box-shadow: 0 0 35px #38bdf8;
}

/* SECTIONS */
section {
    padding: 80px 10%;
    text-align: center;
}

.title {
    font-size: 38px;
    margin-bottom: 35px;
    color: #38bdf8;
}

.about p {
    max-width: 750px;
    margin: auto;
    color: #cbd5e1;
    line-height: 2;
    font-size: 17px;
}

/* CARDS */
.cards {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.card {
    background: #17233b;
    padding: 30px;
    border-radius: 15px;
    width: 260px;
    transition: .3s;
    border: 1px solid #263b5b;
}

.card:hover {
    transform: translateY(-10px);
    border-color: #38bdf8;
}

.card h3 {
    color: #38bdf8;
    margin-bottom: 15px;
}

.card p {
    color: #cbd5e1;
    line-height: 1.7;
}

/* CONTACT */
.contact p {
    color: #cbd5e1;
    margin: 12px;
}

footer {
    text-align: center;
    padding: 25px;
    background: #10182b;
    color: #94a3b8;
}

/* MOBILE */
@media(max-width: 700px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin: 7px;
        font-size: 14px;
    }

    .home-text h1 {
        font-size: 38px;
    }

    .profile-img {
        width: 230px;
        height: 230px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">Rubayet.</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- HOME SECTION -->
<section class="home" id="home">

    <div class="home-text">
        <h3>Hello, I'm</h3>
        <h1>Rubayet Adnan</h1>
        <h3>Student of RAJCPSC</h3>

        <p>
            Welcome to my personal portfolio!
            I am a student who loves learning,
            exploring new ideas and developing
            creative skills.
        </p>

        <a href="#about" class="btn">Explore My Portfolio</a>
    </div>

    <div>
        <!-- CHANGE THIS IMAGE WITH YOUR PHOTO -->
        <img src="myphoto.jpg"
             alt="Rubayet Adnan"
             class="profile-img">
    </div>

</section>

<!-- ABOUT -->
<section class="about" id="about">
    <h2 class="title">About Me</h2>

    <p>
        Hello! My name is Rubayet Adnan.
        I am a student of RAJCPSC.
        I enjoy learning new things, discovering
        technology and improving my knowledge.
        This website represents my personality,
        interests and achievements.
    </p>
</section>

<!-- EDUCATION -->
<section id="education">
    <h2 class="title">My Education</h2>

    <div class="cards">
        <div class="card">
            <h3>RAJCPSC</h3>
            <p>
                Currently studying at
                Rajshahi Cadet College
                Public School and College.
            </p>
        </div>
    </div>
</section>

<!-- SKILLS -->
<section id="skills">
    <h2 class="title">My Skills & Interests</h2>

    <div class="cards">

        <div class="card">
            <h3>💻 Technology</h3>
            <p>Interested in computers and modern technology.</p>
        </div>

        <div class="card">
            <h3>🌐 Web Design</h3>
            <p>Learning HTML, CSS and website development.</p>
        </div>

        <div class="card">
            <h3>📚 Learning</h3>
            <p>Always interested in learning something new.</p>
        </div>

    </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
    <h2 class="title">Contact Me</h2>

    <p>Email: your-email@example.com</p>
    <p>Location: Bangladesh</p>

    <a href="mailto:your-email@example.com"
       class="btn">Send Me an Email</a>
</section>

<footer>
    <p>© 2026 Rubayet Adnan | All Rights Reserved</p>
</footer>

</body>
</html>
