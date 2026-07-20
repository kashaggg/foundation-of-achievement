<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Foundation of Achievement</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Foundation of Achievement</h1>
    <p>We Listen. We Don't Judge. We Build Futures.</p>

    <a href="#">Join Our Community</a>
    <a href="#">Learn More</a>
</header>

<section>
    <h2>Our Mission</h2>

    <p>
        We empower people through education, community service,
        mentorship, and opportunity. Everyone is welcome.
    </p>
</section>

<section>

<h2>Our Programs</h2>

<ul>
<li>🍲 Feeding the Homeless</li>
<li>💻 Coding Classes</li>
<li>🎵 Music Academy</li>
<li>📈 Forex Education</li>
<li>📚 Homework Support</li>
<li>🎓 Career Guidance</li>
<li>🙏 Prayer</li>

const target = new Date("November 15, 2027 00:00:00").getTime();

setInterval(() => {
    const now = new Date().getTime();
    const distance = target - now;

    const days = Math.floor(distance / (1000 * 60 * 60 * 24));
    const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
    const seconds = Math.floor((distance % (1000 * 60)) / 1000);

    document.getElementById("countdown").innerHTML =
        `${days} Days ${hours} Hours ${minutes} Minutes ${seconds} Seconds`;
}, 1000);

</ul>

</section>

<footer>

<p>© 2026 Foundation of Achievement</p>

</footer>

</body>
</html>
