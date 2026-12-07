
<!DOCTYPE html>
<html>
<head>
<title>My Surprise</title>

<style>
body {
    background-color: pink;
    text-align: center;
    font-family: Arial;
}

.screen {
    display: none;
    margin-top: 100px;
}

#first {
    display: block;
}

.balloon {
    font-size: 40px;
}

button {
    background-color: hotpink;
    color: white;
    padding: 12px 25px;
    border: none;
    border-radius: 20px;
    font-size: 18px;
    margin: 10px;
    cursor: pointer;
}

.heart, .gift {
    font-size: 100px;
    cursor: pointer;
}
</style>
</head>

<body>

<!-- FIRST SCREEN -->

<div id="first" class="screen">

<div class="balloon">🎈 🎈 🎈 🎈 🎈</div>

<h1>I Have a Surprise For You! 💗</h1>
<h2>Do You Want To Open It?</h2>

<button onclick="yes()">Yes ❤️</button>
<button onclick="no()">No 😢</button>

<div class="balloon">🎈 🎈 🎈 🎈 🎈</div>

</div>


<!-- NO SCREEN -->

<div id="noScreen" class="screen">

<h1>Awww! 🥺</h1>
<h2>Don't Break My Heart! 💔</h2>
<h1>🥺💕</h1>

<button onclick="back()">Try Again ❤️</button>

</div>


<!-- HEART SCREEN -->

<div id="second" class="screen">

<h1>Click The Heart ❤️</h1>

<div class="heart" onclick="heart()">❤️</div>

<h1 id="love"></h1>

</div>


<!-- GIFT SCREEN -->

<div id="third" class="screen">

<h1>I Have One More Surprise! 🎁</h1>

<div class="gift" onclick="gift()">🎁</div>

<h1 id="thanks"></h1>

</div>


<!-- LAST SCREEN -->

<div id="fourth" class="screen">

<h1>Thank You! 💗</h1>
<h2>You Are Special! 🥰</h2>

<h1>🎈 🎉 💖 🎉 🎈</h1>

<button onclick="closePage()">Close ✖</button>

</div>


<script>

function hideAll() {
document.querySelectorAll(".screen").forEach(function(s) {
s.style.display = "none";
});
}

function yes() {
hideAll();
document.getElementById("second").style.display = "block";
}

function no() {
hideAll();
document.getElementById("noScreen").style.display = "block";
}

function back() {
hideAll();
document.getElementById("first").style.display = "block";
}

function heart() {
document.querySelector(".heart").style.display = "none";

document.getElementById("love").innerHTML =
"Love You So Much! ❤️";

setTimeout(function() {
hideAll();
document.getElementById("third").style.display = "block";
}, 2000);
}

function gift() {
document.querySelector(".gift").style.display = "none";

document.getElementById("thanks").innerHTML =
"Thank You So Much! 💖";

setTimeout(function() {
hideAll();
document.getElementById("fourth").style.display = "block";
}, 2000);
}

function closePage() {
hideAll();
document.body.innerHTML =
"<center><h1>Goodbye! 💗</h1><h2>Have a Wonderful Day! 🎈</h2></center>";
}

</script>

</body>
</html>
