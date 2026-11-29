
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CASIO ClassWiz Payback Programme</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    background: #e4dfd5;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    font-family: Arial, sans-serif;
}

.poster {
    width: 356px;
    max-width: 100%;
    padding: 30px 22px 22px;
    text-align: center;
    color: white;
    border-radius: 6px;
    background:
      radial-gradient(circle at 75% 55%, #2874c5, transparent 45%),
      linear-gradient(145deg, #205aa5, #063b7e);
    box-shadow: 0 8px 25px #0004;
}

.brand {
    font-size: 39px;
    font-weight: 900;
    margin-bottom: 25px;
}

.programme {
    border: 1px dashed #a9c8ef;
    border-radius: 14px;
    padding: 13px 5px;
    margin-bottom: 18px;
}

.programme h2 {
    color: #ffe45b;
    font-size: 23px;
    line-height: 1.4;
}

.programme span {
    display: block;
    color: white;
}

.intro {
    font-size: 15px;
    font-weight: bold;
    margin-bottom: 4px;
}

.model {
    font-size: 18px;
    font-weight: bold;
    color: #ffe45b;
    margin-bottom: 20px;
}

/* Calculator */

.calculator {
    width: 120px;
    height: 290px;
    margin: auto;
    padding: 9px;
    border: 3px solid #68717c;
    border-radius: 18px;
    background: linear-gradient(100deg, #20252b, #090b10);
    box-shadow: 0 5px 12px #0008;
}

.calc-name {
    text-align: left;
    font-size: 8px;
    font-weight: bold;
    margin-bottom: 8px;
}

.screen {
    height: 48px;
    background: #dce9dc;
    color: #222;
    padding: 5px;
    text-align: left;
    font-size: 7px;
    margin-bottom: 9px;
}

.screen strong {
    display: block;
    margin-bottom: 3px;
}

.keys {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 5px 4px;
}

.key {
    height: 19px;
    border-radius: 50%;
    background: linear-gradient(#515761, #252a30);
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 6px;
    font-weight: bold;
}

.yellow {
    background: #e4c73d;
    color: #222;
}

/* Reward */

.reward {
    font-size: 18px;
    font-weight: bold;
    margin: 18px 0 22px;
}

/* Cashback card */

.claim {
    background: #f8f8df;
    color: #263344;
    padding: 20px 12px;
    border-radius: 2px;
    position: relative;
}

.claim::before {
    content: "";
    position: absolute;
    top: -10px;
    left: 46%;
    border-left: 12px solid transparent;
    border-right: 12px solid transparent;
    border-bottom: 12px solid #f8f8df;
}

.scan {
    font-size: 14px;
    font-weight: bold;
    margin-bottom: 6px;
}

.cashback {
    display: inline-block;
    background: #20569c;
    color: white;
    padding: 6px 20px;
    border-radius: 25px;
    font-weight: bold;
    margin-bottom: 14px;
}

.qr {
    width: 105px;
    height: 105px;
    margin: auto auto 17px;
    padding: 4px;
    background: white;
}

.qr img {
    width: 100%;
    height: 100%;
    display: block;
}

.worth {
    font-size: 13px;
    font-weight: bold;
    margin-bottom: 5px;
}

.amount {
    font-size: 31px;
    font-weight: 900;
    color: #14509a;
}

/* Footer */

.footer {
    text-align: left;
    font-size: 9px;
    line-height: 1.6;
    margin-top: 16px;
    color: #e6e6e6;
}

/* Button */

button {
    background: #ffe45b;
    color: #123c72;
    border: none;
    padding: 11px 20px;
    margin-top: 15px;
    border-radius: 25px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: white;
    transform: translateY(-2px);
}

#message {
    font-size: 11px;
    margin-top: 10px;
    color: #fff4ad;
}

@media(max-width: 380px) {
    .poster {
        padding: 25px 16px;
    }
}

@media print {
    body {
        background: white;
        padding: 0;
    }
    .poster {
        box-shadow: none;
    }
    button {
        display: none;
    }
}
</style>
</head>

<body>

<main class="poster">

    <h1 class="brand">CASIO</h1>

    <section class="programme">
        <h2>
            Classwiz Payback
            <span>Programme.</span>
        </h2>
    </section>

    <p class="intro">
        Unlock Cashback with every
    </p>

    <p class="model">
        Casio fx-991CW Calculator*
    </p>

    <!-- Calculator illustration -->

    <div class="calculator">

        <p class="calc-name">CASIO<br>fx-991CW</p>

        <div class="screen">
            <strong>Calculate</strong>
            Equation&nbsp; Complex<br>
            Statistics&nbsp; Table
        </div>

        <div class="keys">
            <span class="key yellow">SHIFT</span>
            <span class="key">OPTN</span>
            <span class="key">VARS</span>
            <span class="key">MENU</span>

            <span class="key">x²</span>
            <span class="key">√</span>
            <span class="key">log</span>
            <span class="key">ln</span>

            <span class="key">sin</span>
            <span class="key">cos</span>
            <span class="key">tan</span>
            <span class="key">×</span>

            <span class="key">7</span>
            <span class="key">8</span>
            <span class="key">9</span>
            <span class="key">÷</span>

            <span class="key">4</span>
            <span class="key">5</span>
            <span class="key">6</span>
            <span class="key">−</span>

            <span class="key">1</span>
            <span class="key">2</span>
            <span class="key">3</span>
            <span class="key">+</span>

            <span class="key">0</span>
            <span class="key">.</span>
            <span class="key">Ans</span>
            <span class="key yellow">EXE</span>
        </div>

    </div>

    <p class="reward">
        Get rewarded for choosing smart.
    </p>

    <!-- Cashback section -->

    <section class="claim">

        <p class="scan">
            Scan to Claim Your
        </p>

        <span class="cashback">
            CASHBACK
        </span>

        <div class="qr">
            <img
                id="qrImage"
                src="https://api.qrserver.com/v1/create-qr-code/?size=160x160&data=CASIO-CLASSWIZ-CASHBACK"
                alt="Cashback QR Code">
        </div>

        <p class="worth">
            Worth up to
        </p>

        <p class="amount">
            ₹1695
        </p>

    </section>

    <footer class="footer">
        <p>*T&C applies</p>
        <p>*Product image shown for representation purpose only.</p>
        <p>Actual Product may vary.</p>
    </footer>

    <button id="claimButton">
        Claim Cashback
    </button>

    <p id="message" aria-live="polite"></p>

</main>

<script>

// Add your official cashback URL here.
const campaignUrl = "";

const button = document.getElementById("claimButton");
const message = document.getElementById("message");

button.addEventListener("click", function() {

    if (campaignUrl.trim() !== "") {

        window.open(
            campaignUrl,
            "_blank",
            "noopener,noreferrer"
        );

    } else {

        message.textContent =
        "Please add the official cashback registration link.";

    }

});

// QR image fallback
document.getElementById("qrImage")
.addEventListener("error", function() {

    this.alt = "QR code unavailable";
    this.style.display = "none";

    const fallback = document.createElement("p");
    fallback.textContent = "QR CODE";
    fallback.style.fontWeight = "bold";

    document.querySelector(".qr").appendChild(fallback);

});

</script>

</body>
</html>
