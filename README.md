
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DIKAR ❤️ PURNAMA</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: 'Arial', sans-serif;
    background: linear-gradient(135deg,#ffb6d5,#ff6fa5,#ffcade);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow-x: hidden;
    padding: 20px;
}

.heart-bg {
    position: fixed;
    font-size: 25px;
    animation: float 7s linear infinite;
    opacity: .5;
    pointer-events: none;
    z-index: 0;
}

@keyframes float {
    from { transform: translateY(110vh) rotate(0deg); }
    to { transform: translateY(-15vh) rotate(360deg); }
}

.container {
    position: relative;
    z-index: 2;
    background: rgba(255,255,255,.94);
    width: 100%;
    max-width: 430px;
    padding: 30px 23px;
    border-radius: 28px;
    text-align: center;
    box-shadow: 0 15px 50px #d6338450;
}

h1 {
    color: #ff4385;
    margin: 12px 0;
    font-size: 27px;
}

h2 {
    color: #e84378;
    margin: 18px 0;
    font-size: 21px;
}

p {
    color: #777;
    line-height: 1.6;
}

.main-heart {
    font-size: 65px;
    animation: heartbeat 1s infinite;
}

@keyframes heartbeat {
    50% { transform: scale(1.2); }
}

.names {
    background: #fff0f6;
    border-radius: 15px;
    padding: 13px;
    color: #e84378;
    font-weight: bold;
    margin: 17px 0;
}

.photo {
    width: 100%;
    height: 190px;
    border-radius: 18px;
    object-fit: cover;
    background: #ffe1ed;
    margin: 10px 0;
}

button {
    border: none;
    padding: 14px 22px;
    border-radius: 30px;
    font-weight: bold;
    font-size: 15px;
    cursor: pointer;
    transition: .2s;
}

button:active {
    transform: scale(.95);
}

.primary {
    background: linear-gradient(135deg,#ff4385,#ff79ad);
    color: white;
    width: 100%;
    margin-top: 15px;
}

.secondary {
    background: #eee;
    color: #777;
}

.button-area {
    position: relative;
    min-height: 95px;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 12px;
}

#noBtn {
    position: relative;
}

#letter {
    display: none;
    animation: appear .8s ease;
}

@keyframes appear {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
}

.letter-box {
    background: #fff0f6;
    border: 2px dashed #ff8db7;
    border-radius: 18px;
    padding: 20px;
    margin-top: 18px;
    line-height: 1.8;
    color: #c83270;
}

.music {
    background: #ffe5ef;
    color: #e84378;
    margin-top: 18px;
    width: 100%;
}

.footer {
    font-size: 12px;
    margin-top: 20px;
    color: #aaa;
}

.hidden {
    display: none;
}
</style>
</head>

<body>

<div id="hearts"></div>

<div class="container">

    <div id="opening">

        <div class="main-heart">💗</div>

        <h1>Hai Purnama!</h1>

        <p>Ada seseorang yang ingin menyampaikan sesuatu kepadamu...</p>

        <div class="names">
            DIKAR ❤️ PURNAMA
        </div>

        <!-- Ganti foto-kalian.jpg dengan foto kalian -->
        <img
            src="foto.jpeg"
            class="photo"
            alt="Foto DIKAR dan PURNAMA"
            onerror="this.style.display='none'"
        >

        <h2>Aku punya satu pertanyaan penting...</h2>

        <p>
            Sebelum menjawab, pastikan kamu menjawab dengan jujur ya sayang 🥺
        </p>

        <button class="primary" onclick="startLove()">
            BUKA PERTANYAAN 💌
        </button>

    </div>


    <div id="question" class="hidden">

        <div class="main-heart">🥺</div>

        <h1>PURNAMA, JAWAB JUJUR!</h1>

        <p>Dari lubuk hati yang paling dalam...</p>

        <h2>
            DIKAR ITU PACAR KAMU, KAN? ❤️
        </h2>

        <p>Jangan sampai salah pilih ya WKWKWK 😭</p>

        <div class="button-area">
            <button class="primary"
                style="width:auto"
                onclick="yesAnswer()">
                IYAAA ❤️
            </button>

            <button class="secondary" id="noBtn"
                onclick="noAnswer()"
                onmouseover="runAway()"
                ontouchstart="runAway()">
                BUKAN 😝
            </button>
        </div>

    </div>


    <div id="letter">

        <div class="main-heart">💖</div>

        <h1>YEAYYYYY!!!</h1>

        <h2>PURNAMA ❤️ DIKAR</h2>

        <p>
            Jawaban kamu berhasil bikin seseorang tersenyum hari ini.
        </p>

        <div class="letter-box">
            <h2>💌 Surat Kecil Untukmu</h2>

            Sayang Purnama,

            <br><br>

            Aku bersyukur banget punya kamu.
            Jangan bosen sama aku ya ❤️

            <br><br>

            Terima kasih sudah hadir dalam hidupku.
            Aku mungkin bukan orang yang sempurna,
            tapi aku akan terus berusaha menjadi yang terbaik buat kamu.

            <br><br>

            Jangan pergi ya?
            Kita sama-sama terus, sampai nanti. 🥺

            <br><br>

            <strong>With Love, DIKAR ❤️</strong>
        </div>

        <button class="music" onclick="toggleMusic()">
            🎵 PUTAR / JEDA MUSIK
        </button>

        <p class="footer">
            Dibuat dengan penuh cinta oleh DIKAR
            <br>
            Special for PURNAMA 💗
        </p>

    </div>

</div>

<audio id="bgMusic" loop>
    <source src="musik.mp3" type="audio/mpeg">
</audio>

<script>

// Membuat animasi hati
function createHearts() {
    const area = document.getElementById("hearts");

    setInterval(() => {
        const heart = document.createElement("div");
        heart.className = "heart-bg";
        heart.innerHTML = ["❤️","💕","💗","💖","💘"][
            Math.floor(Math.random()*5)
        ];

        heart.style.left = Math.random()*100 + "vw";
        heart.style.animationDuration =
            (4 + Math.random()*5) + "s";

        area.appendChild(heart);

        setTimeout(() => heart.remove(), 9000);
    }, 500);
}

createHearts();

function startLove() {
    document.getElementById("opening").classList.add("hidden");
    document.getElementById("question").classList.remove("hidden");
}

function runAway() {
    const btn = document.getElementById("noBtn");

    btn.style.position = "fixed";

    const maxX = window.innerWidth - btn.offsetWidth - 10;
    const maxY = window.innerHeight - btn.offsetHeight - 10;

    btn.style.left = Math.max(10, Math.random()*maxX) + "px";
    btn.style.top = Math.max(10, Math.random()*maxY) + "px";
}

function noAnswer() {
    alert("EITSSS SALAH PILIH 😭 COBA LAGI SAYANG!");
    runAway();
}

function yesAnswer() {
    document.getElementById("question").classList.add("hidden");
    document.getElementById("letter").style.display = "block";

    const music = document.getElementById("bgMusic");
    music.play().catch(() => {});

    for(let i=0; i<30; i++) {
        setTimeout(createHeartExplosion, i*80);
    }
}

function createHeartExplosion() {
    const heart = document.createElement("div");

    heart.innerHTML = "💖";
    heart.style.position = "fixed";
    heart.style.left = Math.random()*100 + "vw";
    heart.style.top = Math.random()*100 + "vh";
    heart.style.fontSize = "30px";
    heart.style.zIndex = "999";
    heart.style.pointerEvents = "none";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 1500);
}

function toggleMusic() {
    const music = document.getElementById("bgMusic");

    if(music.paused) {
        music.play();
    } else {
        music.pause();
    }
}

</script>

</body>
</html>
