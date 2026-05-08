<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Heart Rain 💖</title>

<style>

body{
    margin:0;
    height:100vh;
    overflow:hidden;
    background:radial-gradient(circle at top,#0f172a,#000);
    font-family:Tahoma;
}

/* قلوب المطر */
.heart{
    position:absolute;
    top:-50px;
    color:#ff4d88;
    font-size:20px;
    animation:fall linear forwards;
    opacity:0.8;
    filter:drop-shadow(0 0 5px #ff2e63);
}

@keyframes fall{
    to{
        transform:translateY(110vh) rotate(360deg);
        opacity:0;
    }
}

/* النص */
.text{
    position:absolute;
    width:100%;
    text-align:center;
    top:40%;
    color:white;
    font-size:34px;
    text-shadow:
    0 0 10px #ff2e63,
    0 0 30px #ff4d88;

    animation:show 2s ease forwards;
}

.sub{
    position:absolute;
    width:100%;
    text-align:center;
    top:50%;
    color:#ffd1dc;
    font-size:22px;
    opacity:0;
    animation:show 3s ease forwards;
    animation-delay:1s;
}

@keyframes show{
    from{opacity:0; transform:scale(0.5);}
    to{opacity:1; transform:scale(1);}
}

</style>
</head>

<body>

<div class="text">💖 إلهام 💖</div>
<div class="sub">ابتسمي بتسامتك 🌸 سعادة ويوم جميل عليتس  ☀️</div>

<script>

function createHeart(){

    let h=document.createElement("div");
    h.className="heart";
    h.innerHTML="❤";

    h.style.left=Math.random()*100+"vw";
    h.style.fontSize=(15+Math.random()*25)+"px";

    h.style.animationDuration=(3+Math.random()*3)+"s";

    document.body.appendChild(h);

    setTimeout(()=>h.remove(),6000);
}

setInterval(createHeart,150);

</script>

</body>
</html>
