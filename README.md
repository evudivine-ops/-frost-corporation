# -frost-corporation
welcome to frost corporation 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>FROST CORPORATION | Global Excellence</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <div class="logo">FROST<span>.</span></div>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#divisions">Our Divisions</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="hero" id="home">

        <p class="subtitle">A VISION BEYOND LIMITS</p>

        <h1>Building a Legacy.<br>
        Shaping the Future.</h1>

        <p class="description">
            A diversified global corporation committed
            to excellence, innovation and sustainable growth.
        </p>

        <a href="#divisions" class="btn">
            EXPLORE OUR WORLD
        </a>

    </section>

    <section class="about" id="about">

        <p class="subtitle">WHO WE ARE</p>

        <h2>Excellence Without Compromise.</h2>

        <p>
            FROST Corporation is a diversified enterprise
            focused on creating opportunities and delivering
            exceptional value across multiple industries.
        </p>

    </section>

    <section class="divisions" id="divisions">

        <p class="subtitle">OUR BUSINESS</p>

        <h2>Our Global Divisions</h2>

        <div class="cards">

            <div class="card">
                <h3>Investment</h3>
                <p>Building long-term financial opportunities.</p>
            </div>

            <div class="card">
                <h3>Real Estate</h3>
                <p>Developing exceptional properties.</p>
            </div>

            <div class="card">
                <h3>Luxury Hotels</h3>
                <p>Redefining premium hospitality.</p>
            </div>

            <div class="card">
                <h3>Aviation</h3>
                <p>Connecting people and destinations.</p>
            </div>

            <div class="card">
                <h3>Education</h3>
                <p>Investing in knowledge and innovation.</p>
            </div>

            <div class="card">
                <h3>Sports & Stadiums</h3>
                <p>Creating world-class experiences.</p>
            </div>

        </div>

    </section>

    <section class="contact" id="contact">
        <h2>Let's Build the Future.</h2>
        <p>Discover opportunities with FROST Corporation.</p>
        <a href="mailto:info@example.com" class="btn">
            CONTACT US
        </a>
    </section>

    <footer>
        <p>© 2026 FROST CORPORATION. All Rights Reserved.</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #080d17;
    color: white;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    background: #080d17;
}

.logo {
    font-size: 30px;
    font-weight: bold;
    letter-spacing: 4px;
}

.logo span {
    color: #d6ad60;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 22px;
    font-size: 14px;
}

nav a:hover {
    color: #d6ad60;
}

.hero {
    min-height: 600px;
    padding: 150px 10%;
    background: linear-gradient(
        110deg,
        #080d17,
        #17243b
    );
}

.subtitle {
    color: #d6ad60;
    letter-spacing: 4px;
    margin-bottom: 25px;
    font-size: 13px;
}

.hero h1 {
    font-size: clamp(40px, 6vw, 75px);
    line-height: 1.15;
    margin-bottom: 25px;
}

.description {
    max-width: 550px;
    color: #b7bdc9;
    line-height: 1.8;
    margin-bottom: 35px;
}

.btn {
    display: inline-block;
    padding: 16px 28px;
    background: #d6ad60;
    color: #080d17;
    text-decoration: none;
    font-weight: bold;
    font-size: 12px;
    letter-spacing: 2px;
}

.btn:hover {
    background: white;
}

.about {
    padding: 100px 10%;
    text-align: center;
}

.about h2,
.divisions h2,
.contact h2 {
    font-size: 36px;
    margin-bottom: 25px;
}

.about p:last-child {
    max-width: 650px;
    margin: auto;
    color: #b7bdc9;
    line-height: 1.9;
}

.divisions {
    padding: 100px 8%;
    text-align: center;
    background: #101a2a;
}

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 50px;
}

.card {
    padding: 40px 25px;
    border: 1px solid #4c432f;
    background: #142137;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: #d6ad60;
}

.card h3 {
    color: #d6ad60;
    margin-bottom: 15px;
}

.card p {
    color: #b7bdc9;
    line-height: 1.7;
}

.contact {
    padding: 100px 20px;
    text-align: center;
}

.contact p {
    color: #b7bdc9;
    margin-bottom: 30px;
}

footer {
    padding: 25px;
    text-align: center;
    background: #050910;
    color: #9299a7;
    font-size: 12px;
}

@media (max-width: 768px) {

    header {
        flex-direction: column;
        gap: 20px;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 15px;
    }

    nav a {
        margin: 0;
    }

    .hero {
        padding: 100px 7%;
    }

    .cards {
        grid-template-columns: 1fr;
    }

    .about h2,
    .divisions h2,
    .contact h2 {
        font-size: 28px;
    }
}

console.log("FROST CORPORATION website loaded!");

const cards = document.querySelectorAll(".card");

cards.forEach(function(card) {

    card.addEventListener("click", function() {

        alert("Welcome to FROST CORPORATION!");

    });

});
