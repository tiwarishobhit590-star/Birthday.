<!DOCTYPE html>
<html>
<head>
<title>18th Birthday Invitation</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Pinyon+Script&display=swap" rel="stylesheet">

<style>

body {
    margin: 0;
    padding: 0;
    background: black;
    color: gold;
    text-align: center;
    font-family: 'Playfair Display', serif;
    overflow-x: hidden;
}

/* Gold floating dots */
body::before {
    content: "";
    position: fixed;
    width: 100%;
    height: 100%;
    background-image: radial-gradient(gold 2px, transparent 2px);
    background-size: 40px 40px;
    opacity: 0.15;
    z-index: -1;
}

/* Main Container */
.container {
    padding: 40px 20px;
}

.invite {
    font-size: 22px;
    letter-spacing: 2px;
}

.birthday {
    font-family: 'Pinyon Script', cursive;
    font-size: 70px;
    margin: 10px 0;
}

.party {
    font-size: 30px;
    letter-spacing: 5px;
}

.names {
    font-size: 28px;
    margin-top: 30px;
}

.details {
    margin-top: 30px;
    font-size: 20px;
    line-height: 35px;
}

#countdown {
    margin-top: 30px;
    font-size: 24px;
    font-weight: bold;
}

.footer {
    margin-top: 50px;
    font-size: 16px;
    color: #caa95a;
}

</style>
</head>

<body>

<div class="container">

<div class="invite">YOU ARE INVITED TO</div>

<div class="birthday">Birthday</div>

<div class="party">PARTY</div>

<div class="names">
Nitya Goyal & Nishtha Goyal
</div>

<div class="details">
FEBRUARY 28 • 1 PM <br>
Cold Rock Cafe RDC, Ghaziabad <br>
Turning 18 Years
</div>

<div id="countdown"></div>

<div class="footer">
A Royal Celebration Awaits You 🖤✨
</div>

</div>

<script>
var birthdayDate = new Date("Feb 28, 2026 13:00:00").getTime();

var x = setInterval(function() {
    var now = new Date().getTime();
    var distance = birthdayDate - now;

    var days = Math.floor(distance / (1000 * 60 * 60 * 24));
    var hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    var minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
    var seconds = Math.floor((distance % (1000 * 60)) / 1000);

    document.getElementById("countdown").innerHTML =
    "⏳ " + days + "d " + hours + "h "
    + minutes + "m " + seconds + "s ";

    if (distance < 0) {
        clearInterval(x);
        document.getElementById("countdown").innerHTML = "🎉 IT'S PARTY TIME 🎂";
    }
}, 1000);
</script>

</body>
</html>
