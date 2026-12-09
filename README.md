
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>SRU QR SYSTEM</title>

<script src="https://unpkg.com/html5-qrcode"></script>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    background: #101216;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
}

header {
    padding: 28px 10px 5px;
    font-size: 28px;
    font-weight: bold;
    letter-spacing: 1px;
}

.subtitle {
    color: #aaa;
    font-size: 12px;
    letter-spacing: 2px;
    margin: 8px 0 25px;
}

.brand {
    color: #777;
    font-size: 11px;
    letter-spacing: 2px;
    margin-top: 25px;
}

#reader {
    width: 92%;
    max-width: 430px;
    margin: auto;
    border-radius: 18px;
    overflow: hidden;
}

#result {
    width: 88%;
    max-width: 420px;
    margin: 25px auto;
    padding: 25px;
    border-radius: 18px;
    background: #1b1e24;
    display: none;
}

.verified {
    color: #35e06f;
    font-size: 30px;
    font-weight: bold;
}

.rejected {
    color: #ff4545;
    font-size: 30px;
    font-weight: bold;
}

.info {
    margin-top: 18px;
    line-height: 1.8;
    word-break: break-word;
}

button,
.official-link {
    display: inline-block;
    margin-top: 18px;
    padding: 12px 20px;
    border-radius: 10px;
    border: none;
    font-size: 15px;
    cursor: pointer;
    text-decoration: none;
}

.sound-button {
    background: #35e06f;
    color: #101216;
    font-weight: bold;
    margin: 5px auto 20px;
}

.reset-button,
.official-link {
    background: #2b2f38;
    color: white;
}

#message {
    color: #aaa;
    font-size: 13px;
    margin: 15px;
}

</style>
</head>

<body>

<header>SRU QR SYSTEM</header>

<div class="subtitle">
OFFICIAL MEMBER IDENTIFICATION
</div>

<div class="brand">
STRONGEST REVOLUTION UNION
</div>

<button
    id="soundButton"
    class="sound-button"
    onclick="enableSound()">
    🔊 電子音を有効化
</button>

<div id="reader"></div>

<div id="message">
QRコードをカメラにかざしてください
</div>

<div id="result">

    <div id="status"></div>

    <div id="info" class="info"></div>

    <a
        id="officialLink"
        class="official-link"
        href="https://sites.google.com/view/strongestrevolutionpasssiteypa/home?authuser=0"
        target="_blank"
        rel="noopener noreferrer"
        style="display:none;">
        SRU公式サイトを開く
    </a>

    <br>

    <button
        class="reset-button"
        onclick="restartScanner()">
        もう一度スキャン
    </button>

</div>

<script>

/* ================================
   SRU OFFICIAL SITE
================================ */

const SRU_OFFICIAL_SITE =
"https://sites.google.com/view/strongestrevolutionpasssiteypa/home?authuser=0";


/* ================================
   SRU MEMBER DATABASE
================================ */

const SRU_MEMBERS = {

    "01010101 U代表兼教育長": {
        id: "01010101",
        name: "U",
        role: "代表兼教育長"
    },

    "01011001 Y代表兼衛生長": {
        id: "01011001",
        name: "Y",
        role: "代表兼衛生長"
    },

    "01001110 N情報統制長": {
        id: "01001110",
        name: "N",
        role: "情報統制長"
    },

    "01001000 H物理爆撃長": {
        id: "01001000",
        name: "H",
        role: "物理爆撃長"
    },

    "01001001 I 副代表": {
        id: "01001001",
        name: "I",
        role: "副代表"
    },

    "01001101 M特別教育長": {
        id: "01001101",
        name: "M",
        role: "特別教育長"
    }

};


/* ================================
   AUDIO SYSTEM
================================ */

let audioContext = null;


function enableSound() {

    const AudioContextClass =
        window.AudioContext ||
        window.webkitAudioContext;

    if (!AudioContextClass) {
        alert("この端末では音声機能を利用できません。");
        return;
    }

    if (!audioContext) {
        audioContext = new AudioContextClass();
    }

    if (audioContext.state === "suspended") {
        audioContext.resume();
    }

    const oscillator =
        audioContext.createOscillator();

    const gain =
        audioContext.createGain();

    gain.gain.value = 0.0001;

    oscillator.connect(gain);
    gain.connect(audioContext.destination);

    oscillator.start();

    oscillator.stop(
        audioContext.currentTime + 0.01
    );

    document.getElementById("soundButton").textContent =
        "🔊 電子音 ON";
}


function playSuccessSound() {

    if (!audioContext) return;

    if (audioContext.state !== "running") {
        audioContext.resume();
    }

    const oscillator =
        audioContext.createOscillator();

    const gain =
        audioContext.createGain();

    const now = audioContext.currentTime;

    oscillator.type = "sine";

    oscillator.frequency.setValueAtTime(
        880, now
    );

    oscillator.frequency.setValueAtTime(
        1320, now + 0.08
    );

    gain.gain.setValueAtTime(
        0.0001, now
    );

    gain.gain.exponentialRampToValueAtTime(
        0.25, now + 0.01
    );

    gain.gain.exponentialRampToValueAtTime(
        0.0001, now + 0.20
    );

    oscillator.connect(gain);
    gain.connect(audioContext.destination);

    oscillator.start(now);
    oscillator.stop(now + 0.20);
}


function playRejectSound() {

    if (!audioContext) return;

    if (audioContext.state !== "running") {
        audioContext.resume();
    }

    const oscillator =
        audioContext.createOscillator();

    const gain =
        audioContext.createGain();

    const now = audioContext.currentTime;

    oscillator.type = "square";

    oscillator.frequency.setValueAtTime(
        220, now
    );

    gain.gain.setValueAtTime(
        0.0001, now
    );

    gain.gain.exponentialRampToValueAtTime(
        0.15, now + 0.01
    );

    gain.gain.exponentialRampToValueAtTime(
        0.0001, now + 0.20
    );

    oscillator.connect(gain);
    gain.connect(audioContext.destination);

    oscillator.start(now);
    oscillator.stop(now + 0.20);
}


/* ================================
   QR VERIFICATION
================================ */

let isVerified = false;

function verifyQR(text) {

    if (isVerified) return;

    isVerified = true;

    const result =
        document.getElementById("result");

    const status =
        document.getElementById("status");

    const info =
        document.getElementById("info");

    const officialLink =
        document.getElementById("officialLink");

    const qrData = text.trim();

    const member = SRU_MEMBERS[qrData];

    result.style.display = "block";


    if (member) {

        playSuccessSound();

        status.className = "verified";
        status.textContent = "✓ VERIFIED";

        info.innerHTML =
            "<b>SRU OFFICIAL MEMBER</b>" +
            "<br><br>" +
            "識別名： " + member.name +
            "<br>" +
            "役職： " + member.role +
            "<br><br>" +
            "ID： " + member.id;

        officialLink.style.display =
            "inline-block";

    } else {

        playRejectSound();

        status.className = "rejected";
        status.textContent = "✕ REJECTED";

        info.innerHTML =
            "<b>認証失敗</b>" +
            "<br><br>" +
            "登録されていないQRコードです。" +
            "<br>" +
            "SRU公式IDとして認証できません。";

        officialLink.style.display =
            "none";

    }

}


/* ================================
   QR SCANNER
================================ */

let scanner = null;
let isScanning = false;

function startScanner() {

    if (scanner) return;

    scanner = new Html5Qrcode("reader");

    scanner.start(

        { facingMode: "environment" },

        {
            fps: 10,
            qrbox: {
                width: 260,
                height: 260
            }
        },

        function(decodedText) {

            if (isVerified) return;

            isScanning = false;

            scanner.stop().then(function() {
                verifyQR(decodedText);
            }).catch(function() {
                verifyQR(decodedText);
            });

        },

        function(errorMessage) {
            // QR未検出時は何もしない
        }

    ).then(function() {

        isScanning = true;

    }).catch(function(error) {

        scanner = null;

        document.getElementById("reader").innerHTML =
            "<p>カメラを起動できませんでした。</p>" +
            "<p>Safariのカメラ許可を確認してください。</p>";

    });

}


/* ================================
   RESTART SCANNER
================================ */

function restartScanner() {

    location.reload();

}


/* ================================
   INITIALIZE
================================ */

startScanner();

</script>

</body>
</html>
