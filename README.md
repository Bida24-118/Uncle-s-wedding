
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#28150c">

    <title>Uncle Kagiso & His Wife | Wedding Celebration</title>

    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Great+Vibes&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --gold: #d9a441;
            --dark: #28150c;
            --cream: #fff4df;
            --brown: #422312;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background: var(--dark);
            overflow: hidden;
        }

        /* MAIN WEBSITE */

        .website {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            background:
                radial-gradient(circle at 15% 20%,
                #fff1d8, #f5d9a8, #dcae68);
        }

        /* HEADER */

        header {
            min-height: 75px;
            background: linear-gradient(
                100deg,
                #1d1009,
                #482613,
                #211108
            );

            color: #f8d58d;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 15px 4%;
            border-bottom: 1px solid var(--gold);
        }

        .logo {
            font-family: 'Great Vibes', cursive;
            font-size: 32px;
        }

        .nav {
            display: flex;
            gap: 8px;
        }

        .nav button {
            padding: 10px 15px;
            border: none;
            border-radius: 25px;
            background: transparent;
            color: white;
            cursor: pointer;
            font-size: 12px;
            transition: .3s;
        }

        .nav button:hover,
        .nav button.active {
            background: var(--gold);
            color: #301809;
        }

        /* SLIDESHOW AREA */

        main {
            flex: 1;
            min-height: 0;
            display: grid;
            place-items: center;
            padding: 35px;
            overflow: hidden;
        }

        .slide {
            display: none;
            width: 100%;
            max-width: 1100px;
            min-height: min(620px, 72vh);
            padding: 55px 35px;

            text-align: center;

            background: linear-gradient(
                135deg,
                #fff9ed,
                #f8e3c8
            );

            border: 2px solid #fff9e9;
            border-radius: 25px;

            box-shadow: 0 25px 70px #59300c40;
        }

        .slide.active {
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;

            animation: fadeIn .7s ease;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* TEXT STYLING */

        .eyebrow {
            color: #9b671e;
            font-size: 12px;
            letter-spacing: 4px;
            text-transform: uppercase;
            font-weight: 600;
        }

        h1 {
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(45px, 8vw, 90px);
            color: #4a2511;
            margin: 15px 0;
        }

        h2 {
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(32px, 5vw, 60px);
            color: #4a2511;
            margin: 15px 0;
        }

        .script {
            font-family: 'Great Vibes', cursive;
            font-size: clamp(35px, 5vw, 55px);
            color: #a66b20;
            margin: 12px;
        }

        p {
            max-width: 760px;
            font-family: 'Cormorant Garamond', serif;
            font-size: clamp(17px, 2vw, 22px);
            line-height: 1.8;
            color: #56341f;
            margin: 12px auto;
        }

        .heart {
            font-size: 55px;
            color: #b9792a;
            margin: 20px;
            animation: heartbeat 1.5s infinite;
        }

        @keyframes heartbeat {
            0%, 100% {
                transform: scale(1);
            }

            50% {
                transform: scale(1.2);
            }
        }

        .divider {
            color: #b27b2a;
            font-size: 25px;
            margin: 15px;
        }

        .divider::before,
        .divider::after {
            content: "────────";
            margin: 12px;
            color: #c18a3a;
        }

        .signature {
            margin-top: 25px;
            padding: 18px 30px;

            border: 2px solid #c18b3b;
            border-radius: 15px;

            background: linear-gradient(
                110deg,
                #f8d98f,
                #fff0c9,
                #e9bd65
            );

            font-family: 'Great Vibes', cursive;
            font-size: 35px;
            color: #57300f;
        }

        .signature small {
            display: block;
            font-family: 'Montserrat', sans-serif;
            font-size: 10px;
            letter-spacing: 2px;
            text-transform: uppercase;
            margin-bottom: 5px;
        }

        .seal {
            width: 110px;
            height: 110px;
            border: 2px solid #c48b36;
            border-radius: 50%;
            display: grid;
            place-items: center;
            font-size: 55px;
            color: #b17b2b;
            margin: 20px;
        }

        /* FOOTER */

        footer {
            min-height: 75px;
            background: linear-gradient(
                100deg,
                #1d1009,
                #482613,
                #211108
            );

            color: white;

            display: flex;
            justify-content: space-between;
            align-items: center;

            padding: 12px 3%;
            gap: 12px;

            border-top: 1px solid var(--gold);
        }

        .controls {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .control {
            padding: 11px 16px;
            border: 1px solid #8f642b;
            border-radius: 25px;
            background: transparent;
            color: #f9e8c8;
            cursor: pointer;
            transition: .3s;
        }

        .control:hover {
            background: var(--gold);
            color: #211108;
        }

        .dots {
            display: flex;
            gap: 10px;
        }

        .dot {
            width: 10px;
            height: 10px;
            border: none;
            border-radius: 50%;
            background: #9e8058;
            cursor: pointer;
        }

        .dot.active {
            background: #f4c45e;
            transform: scale(1.4);
        }

        .footer-message {
            font-family: 'Cormorant Garamond', serif;
            font-size: 19px;
            font-style: italic;
            color: #f4d69a;
        }

        /* MOBILE RESPONSIVENESS */

        @media(max-width: 750px) {

            header {
                justify-content: center;
                min-height: 65px;
            }

            .nav {
                display: none;
            }

            main {
                padding: 15px;
            }

            .slide {
                min-height: 65vh;
                padding: 30px 18px;
            }

            footer {
                flex-wrap: wrap;
                justify-content: center;
            }

            .footer-message {
                width: 100%;
                text-align: center;
                font-size: 15px;
            }

            .signature {
                font-size: 27px;
            }

            .dots {
                padding: 8px;
            }
        }

    </style>
</head>

<body>

<div class="website">

    <!-- HEADER -->

    <header>

        <div class="logo">
            ♡ Kagiso & His Wife
        </div>

        <nav class="nav">

            <button class="active" data-go="0">
                ♡ Welcome
            </button>

            <button data-go="1">
                Our Message
            </button>

            <button data-go="2">
                Appreciation
            </button>

            <button data-go="3">
                Our Wishes
            </button>

            <button data-go="4">
                Congratulations
            </button>

        </nav>

        <div class="logo">
            Love Always
        </div>

    </header>


    <!-- SLIDES -->

    <main>

        <!-- SLIDE 1 -->

        <section class="slide active">

            <div class="eyebrow">
                A special message from your nieces
            </div>

            <div class="seal">♡</div>

            <div class="script">
                A Celebration of Love
            </div>

            <h1>
                Congratulations!
            </h1>

            <div class="divider">♡</div>

            <h2>
                Uncle Kagiso & His Wife
            </h2>

            <p>
                Today is a beautiful reminder that love makes
                life's journey even more meaningful.

                We are so happy to celebrate this special
                moment with you.
            </p>

            <div class="signature">

                <small>
                    With love from your nieces
                </small>

                Sherly & Shelah ♡

            </div>

        </section>


        <!-- SLIDE 2 -->

        <section class="slide">

            <div class="eyebrow">
                From the bottom of our hearts
            </div>

            <div class="script">
                Dear Uncle Kagiso
            </div>

            <h2>
                Today, We Celebrate You.
            </h2>

            <div class="divider">♡</div>

            <p>
                We want you to know how much you are appreciated.

                Your place in our family is special, and your
                happiness means so much to us.

                Seeing you begin this beautiful chapter fills
                our hearts with joy.
            </p>

            <p>
                May you always feel surrounded by love,
                support and the people who are cheering you on.
            </p>

            <div class="signature">
                We are so happy for you ♡
            </div>

        </section>


        <!-- SLIDE 3 -->

        <section class="slide">

            <div class="eyebrow">
                A Little Appreciation
            </div>

            <div class="seal">✧</div>

            <h2>
                A Man Worth Celebrating
            </h2>

            <div class="divider">♡</div>

            <p>
                Thank you for being part of our lives and
                for the memories, kindness and moments we
                share as a family.

                Today, we celebrate not only your wedding,
                but also the wonderful person you are.
            </p>

            <p>
                May this new season bring you even more
                reasons to smile, grow and enjoy life's blessings.
            </p>

            <div class="signature">

                <small>With love and admiration</small>

                Sherly & Shelah

            </div>

        </section>


        <!-- SLIDE 4 -->

        <section class="slide">

            <div class="eyebrow">
                Our Wishes For Your Marriage
            </div>

            <div class="script">
                May Your Love Keep Blooming
            </div>

            <h2>
                A Lifetime of Togetherness
            </h2>

            <div class="divider">♡</div>

            <p>
                May your home be filled with laughter,
                patience, understanding and peace.

                May you continue choosing one another
                through every season, celebrating the
                good times and holding each other close
                through the challenges.
            </p>

            <p>
                May friendship always be at the heart
                of your marriage, and may your love
                grow stronger with every passing year.
            </p>

            <div class="heart">♡</div>

        </section>


        <!-- SLIDE 5 -->

        <section class="slide">

            <div class="eyebrow">
                A New Chapter Begins
            </div>

            <div class="seal">∞</div>

            <div class="script">
                Happily Ever After
            </div>

            <h1>
                Congratulations!
            </h1>

            <h2>
                Uncle Kagiso & His Wife
            </h2>

            <p>
                May your marriage be blessed with endless
                love, good health, joy and beautiful memories.

                We wish you both a lifetime of happiness.

                You deserve all the beautiful things this
                new journey has to offer.
            </p>

            <div class="signature">

                <small>Forever cheering you on</small>

                Your Loving Nieces,

                <br>

                Sherly & Shelah ♡

            </div>

        </section>


        <!-- SLIDE 6 -->

        <section class="slide">

            <div class="eyebrow">
                One Last Thing...
            </div>

            <div class="script">
                With All Our Love
            </div>

            <h2>
                May This Be The Beginning
                Of Your Best Adventure.
            </h2>

            <div class="divider">♡</div>

            <p>
                Thank you for letting us share in your happiness.

                May you look back on this day with full hearts,
                and may the love you celebrate today stay
                with you for all the days to come.
            </p>

            <div class="heart">
                ♡ ♡ ♡
            </div>

            <div class="signature">

                <small>With Love, Always</small>

                Sherly & Shelah

            </div>

        </section>

    </main>


    <!-- FOOTER CONTROLS -->

    <footer>

        <div class="controls">

            <button class="control" id="prev">
                ← Back
            </button>

            <button class="control" id="play">
                ▶ Play Slideshow
            </button>

            <button class="control" id="next">
                Next →
            </button>

        </div>

        <div class="dots" id="dots"></div>

        <div class="footer-message">
            A beautiful journey begins... together ♥
        </div>

        <div class="controls">

            <button class="control" id="full">
                ⛶ Full Screen
            </button>

        </div>

    </footer>

</div>


<!-- JAVASCRIPT -->

<script>

    const slides = document.querySelectorAll(".slide");

    const dotsContainer = document.getElementById("dots");

    const navButtons = document.querySelectorAll(".nav button");

    let currentSlide = 0;

    let slideshowTimer = null;


    // CREATE SLIDE INDICATORS

    slides.forEach((slide, index) => {

        const dot = document.createElement("button");

        dot.className = "dot";

        dot.setAttribute(
            "aria-label",
            "Go to slide " + (index + 1)
        );

        if(index === 0) {
            dot.classList.add("active");
        }

        dot.onclick = () => showSlide(index);

        dotsContainer.appendChild(dot);

    });


    const dots = document.querySelectorAll(".dot");


    // DISPLAY SLIDE

    function showSlide(index) {

        currentSlide =
            (index + slides.length) % slides.length;

        slides.forEach((slide, i) => {

            slide.classList.toggle(
                "active",
                i === currentSlide
            );

        });

        dots.forEach((dot, i) => {

            dot.classList.toggle(
                "active",
                i === currentSlide
            );

        });

        navButtons.forEach((button, i) => {

            button.classList.toggle(
                "active",
                i === currentSlide
            );

        });

    }


    // NEXT BUTTON

    document.getElementById("next").onclick = () => {

        showSlide(currentSlide + 1);

    };


    // PREVIOUS BUTTON

    document.getElementById("prev").onclick = () => {

        showSlide(currentSlide - 1);

    };


    // NAVIGATION BUTTONS

    navButtons.forEach(button => {

        button.onclick = () => {

            showSlide(Number(button.dataset.go));

        };

    });


    // AUTOMATIC SLIDESHOW

    document.getElementById("play").onclick = function() {

        if(slideshowTimer) {

            clearInterval(slideshowTimer);

            slideshowTimer = null;

            this.textContent = "▶ Play Slideshow";

        } else {

            slideshowTimer = setInterval(() => {

                showSlide(currentSlide + 1);

            }, 5000);

            this.textContent = "Ⅱ Pause Slideshow";

        }

    };


    // FULL SCREEN MODE

    document.getElementById("full").onclick = async () => {

        try {

            if(!document.fullscreenElement) {

                await document.documentElement.requestFullscreen();

            } else {

                await document.exitFullscreen();

            }

        } catch(error) {

            console.log("Full screen is unavailable.", error);

        }

    };


    // KEYBOARD NAVIGATION

    document.addEventListener("keydown", event => {

        if(event.key === "ArrowRight") {

            showSlide(currentSlide + 1);

        }

        if(event.key === "ArrowLeft") {

            showSlide(currentSlide - 1);

        }

    });


    // MOBILE SWIPE NAVIGATION

    let touchStartX = 0;

    const main = document.querySelector("main");

    main.addEventListener("touchstart", event => {

        touchStartX = event.changedTouches[0].screenX;

    }, {passive: true});


    main.addEventListener("touchend", event => {

        const touchEndX =
            event.changedTouches[0].screenX;

        const difference =
            touchEndX - touchStartX;

        if(Math.abs(difference) > 45) {

            if(difference < 0) {

                showSlide(currentSlide + 1);

            } else {

                showSlide(currentSlide - 1);

            }

        }

    }, {passive: true});

</script>

</body>
</html>
