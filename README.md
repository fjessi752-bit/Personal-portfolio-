# Personal-portfolio-

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Jannatul Ferdous Jessi | My World</title>

<style>

/* GENERAL */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-snap-type: y mandatory;
}

body {
    background: #100d10;
    color: #f5eee8;
    font-family: Georgia, 'Times New Roman', serif;
}

/* NAVBAR */

.navbar {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    z-index: 100;
    background: rgba(15,12,15,0.85);
    backdrop-filter: blur(10px);
}

.logo {
    font-size: 13px;
    letter-spacing: 4px;
    color: #c7a6ad;
}

.navbar a {
    text-decoration: none;
    color: white;
    font-size: 12px;
    letter-spacing: 2px;
}

/* COMMON PAGE */

.page {
    min-height: 100vh;
    width: 100%;
    scroll-snap-align: start;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 90px 25px;
    position: relative;
}

/* HOME PAGE */

.home {
    background:
    radial-gradient(circle at 80% 50%, #40101f 0%, transparent 40%),
    #100d10;
}

.home-container {
    width: 1100px;
    max-width: 100%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 40px;
}

.profile-image {
    display: flex;
    justify-content: center;
    align-items: flex-end;
}

.profile-image img {
    width: 100%;
    max-width: 480px;
    max-height: 78vh;
    object-fit: contain;
    filter: drop-shadow(0 15px 30px #000);
}

.intro {
    padding: 20px;
}

.small-title {
    color: #bd526e;
    letter-spacing: 5px;
    font-size: 12px;
    margin-bottom: 20px;
    text-transform: uppercase;
}

.intro h1 {
    font-size: clamp(48px, 7vw, 85px);
    font-weight: normal;
    line-height: 1;
    margin-bottom: 25px;
}

.intro h1 span {
    color: #a51c40;
    font-style: italic;
}

.line {
    width: 65px;
    height: 2px;
    background: #a51c40;
    margin: 25px 0;
}

.details {
    font-family: Arial, sans-serif;
    color: #d4c9ce;
    line-height: 2.2;
    font-size: 14px;
}

.details strong {
    color: white;
    font-weight: 500;
}

/* IMAGE PAGES */

.image-page {
    background: #0b090b;
}

.image-container {
    width: 100%;
    height: 82vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.image-container img {
    max-width: 95%;
    max-height: 100%;
    object-fit: contain;
    box-shadow: 0 20px 60px rgba(0,0,0,0.5);
}

/* PAGE NAVIGATION */

.navigation {
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 200;

    display: flex;
    align-items: center;
    gap: 15px;

    background: rgba(30,22,27,0.9);
    border: 1px solid #57404a;
    border-radius: 40px;
    padding: 10px 18px;
}

.navigation button {
    background: none;
    border: none;
    color: white;
    font-size: 20px;
    cursor: pointer;
    padding: 5px;
}

.navigation button:hover {
    color: #d85a7c;
}

.dots {
    display: flex;
    gap: 8px;
}

.dots a {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #74636b;
    display: block;
}

.dots a.active {
    background: #e14d73;
    transform: scale(1.4);
}

/* MOBILE RESPONSIVE */

@media(max-width: 700px) {

    .home-container {
        grid-template-columns: 1fr;
        gap: 5px;
        text-align: center;
    }

    .profile-image {
        order: 2;
    }

    .profile-image img {
        max-height: 38vh;
        width: auto;
        max-width: 90%;
    }

    .intro {
        order: 1;
        padding: 10px;
    }

    .intro h1 {
        font-size: 55px;
    }

    .line {
        margin: 20px auto;
    }

    .details {
        font-size: 12px;
        line-height: 2;
    }

    .image-container {
        height: 75vh;
    }

    .image-container img {
        max-width: 100%;
        max-height: 100%;
    }

    .navbar {
        padding: 16px 20px;
    }

}

</style>
</head>

<body>

<!-- NAVBAR -->

<header class="navbar">

    <div class="logo">JESSI · MY WORLD</div>

    <a href="#home">HOME</a>

</header>


<!-- PAGE 1: ABOUT ME -->

<section class="page home" id="home">

    <div class="home-container">

        <div class="profile-image">

            <img
            src="images/portrait-cutout.png"
            alt="Jannatul Ferdous Jessi">

        </div>


        <div class="intro">

            <div class="small-title">
                A LITTLE INTRODUCTION
            </div>

            <h1>
                About <span>Me</span>
            </h1>

            <div class="line"></div>

            <div class="details">

                <p><strong>Name:</strong>
                Jannatul Ferdous Jessi</p>

                <p><strong>Age:</strong> 16</p>

                <p><strong>Date of Birth:</strong>
                02-05-2010</p>

                <p><strong>Academic Status:</strong>
                Student</p>

                <p><strong>Institution:</strong>
                Rajshahi Cantonment Public School and College</p>

                <p><strong>Group:</strong>
                Humanities</p>

                <p><strong>Section:</strong>
                582-Shapla</p>

            </div>

        </div>

    </div>

</section>


<!-- PAGE 2: BEYOND THE ORDINARY -->

<section class="page image-page" id="page2">

    <div class="image-container">

        <img src="images/beyond.png"
        alt="Beyond the Ordinary">

    </div>

</section>


<!-- PAGE 3: WHO AM I -->

<section class="page image-page" id="page3">

    <div class="image-container">

        <img src="images/who-am-i.png"
        alt="Who am I">

    </div>

</section>


<!-- PAGE 4: ACADEMIC JOURNEY -->

<section class="page image-page" id="page4">

    <div class="image-container">

        <img src="images/academic.jpg"
        alt="My Academic Journey">

    </div>

</section>


<!-- PAGE 5: INTELLECTUAL WORLD -->

<section class="page image-page" id="page5">

    <div class="image-container">

        <img src="images/intellectual.jpg"
        alt="Intellectual World">

    </div>

</section>


<!-- PAGE 6: MY VOICE -->

<section class="page image-page" id="page6">

    <div class="image-container">

        <img src="images/voice.jpg"
        alt="My Voice Public Speaking">

    </div>

</section>


<!-- PAGE 7: MY PASSION -->

<section class="page image-page" id="page7">

    <div class="image-container">

        <img src="images/passion.png"
        alt="My Passion Football">

    </div>

</section>


<!-- PAGE 8: CREATIVE UNIVERSE -->

<section class="page image-page" id="page8">

    <div class="image-container">

        <img src="images/creative.jpg"
        alt="My Creative Universe Writing">

    </div>

</section>


<!-- PAGE 9: ENDING -->

<section class="page image-page" id="page9">

    <div class="image-container">

        <img src="images/ending.png"
        alt="My Final Thoughts">

    </div>

</section>


<!-- PAGE NAVIGATION -->

<div class="navigation">

    <button onclick="previousPage()">❮</button>

    <div class="dots">

        <a href="#home"></a>
        <a href="#page2"></a>
        <a href="#page3"></a>
        <a href="#page4"></a>
        <a href="#page5"></a>
        <a href="#page6"></a>
        <a href="#page7"></a>
        <a href="#page8"></a>
        <a href="#page9"></a>

    </div>

    <button onclick="nextPage()">❯</button>

</div>


<script>

/* PAGE NAVIGATION */

const pages = document.querySelectorAll(".page");

const dots = document.querySelectorAll(".dots a");

let currentPage = 0;


function showPage(index) {

    currentPage = Math.max(
        0,
        Math.min(index, pages.length - 1)
    );

    pages[currentPage].scrollIntoView({
        behavior: "smooth"
    });

    updateDots();

}


function nextPage() {

    showPage(currentPage + 1);

}


function previousPage() {

    showPage(currentPage - 1);

}


function updateDots() {

    dots.forEach((dot, index) => {

        dot.classList.toggle(
            "active",
            index === currentPage
        );

    });

}


/* CLICK DOTS */

dots.forEach((dot, index) => {

    dot.addEventListener("click", () => {

        currentPage = index;

        updateDots();

    });

});


/* DETECT CURRENT PAGE */

const observer = new IntersectionObserver(

    entries => {

        entries.forEach(entry => {

            if (entry.isIntersecting) {

                currentPage = Array.from(pages)
                .indexOf(entry.target);

                updateDots();

            }

        });

    },

    {
        threshold: 0.6
    }

);


pages.forEach(page => {

    observer.observe(page);

});


/* KEYBOARD NAVIGATION */

document.addEventListener("keydown", event => {

    if (event.key === "ArrowRight") {
        nextPage();
    }

    if (event.key === "ArrowLeft") {
        previousPage();
    }

});


updateDots();

</script>

</body>
</html>
