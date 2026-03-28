<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tech Master - Electronics Calc</title>
    <style>
        body { font-family: sans-serif; background: #121212; color: white; text-align: center; padding: 20px; }
        .card { background: #1e1e1e; padding: 20px; border-radius: 15px; max-width: 400px; margin: 20px auto; border: 1px solid #333; }
        input { width: 80%; padding: 10px; margin: 10px 0; border-radius: 5px; border: none; }
        button { background: #007bff; color: white; border: none; padding: 10px 20px; border-radius: 5px; cursor: pointer; font-weight: bold; }
        h2 { color: #00d4ff; }
        .result { margin-top: 15px; font-weight: bold; color: #ffeb3b; }
    </style>
</head>
<body>

    <h1>⚡ মেকার ক্যালকুলেটর</h1>
    <p>YouTube: তোমার চ্যানেলের নাম এখানে দাও</p>

    <div class="card">
        <h2>Ohm's Law ($R = V / I$)</h2>
        <input type="number" id="volt" placeholder="ভোল্টেজ (V)">
        <input type="number" id="amp" placeholder="কারেন্ট (Ampere)">
        <button onclick="calcOhm()">হিসাব করো</button>
        <div id="ohmRes" class="result"></div>
    </div>

    <div class="card">
        <h2>LED রেজিস্টর ক্যালকুলেটর</h2>
        <input type="number" id="sourceV" placeholder="সোর্স ভোল্টেজ (V)">
        <input type="number" id="ledV" placeholder="LED ভোল্টেজ (সাধারণত ১.৮ - ৩.৩)">
        <button onclick="calcLed()">কত ওহম লাগবে?</button>
        <div id="ledRes" class="result"></div>
    </div>

    <script>
        function calcOhm() {
            let v = document.getElementById('volt').value;
            let i = document.getElementById('amp').value;
            if(v && i) {
                let r = v / i;
                document.getElementById('ohmRes').innerText = "প্রয়োজনীয় রেজিস্ট্যান্স: " + r.toFixed(2) + " Ω";
            }
        }

        function calcLed() {
            let sv = document.getElementById('sourceV').value;
            let lv = document.getElementById('ledV').value;
            let current = 0.02; // স্ট্যান্ডার্ড ২০ মিলি অ্যাম্পিয়ার
            if(sv && lv) {
                let r = (sv - lv) / current;
                document.getElementById('ledRes').innerText = "রেজিস্টর লাগবে: " + r.toFixed(0) + " Ω";
            }
        }
    </script>
</body>
</html>
