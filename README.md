# AI BASED FERTILIZER RECOMMENDATION SYSTEM
AI-Fertilizer-Recommendation-System/
│
├── index.html
├── dashboard.html
├── style.css
├── script.js
└── images/
      ├── urea.jpg
      ├── dap.jpg
      ├── npk.jpg
      ├── potash.jpg
      ├── organic.jpg
      ├── biofertilizer.jpg
      ├── micronutrient.jpg
      └── vermicompost.jpg
<!DOCTYPE html>
<html>
<head>
    <title>Login | AI Fertilizer System</title>
    <link rel="stylesheet" href="style.css">
</head>
<body class="login-body">

<div class="login-box">
    <h2>AI Fertilizer Recommendation</h2>
    <form onsubmit="return login()">
        <input type="text" id="username" placeholder="Username" required>
        <input type="password" id="password" placeholder="Password" required>
        <button type="submit">Login</button>
    </form>
</div>

<script>
function login() {
    let user = document.getElementById("username").value;
    let pass = document.getElementById("password").value;

    if(user === "admin" && pass === "1234") {
        window.location.href = "dashboard.html";
        return false;
    } else {
        alert("Invalid Username or Password!");
        return false;
    }
}
</script>

</body>
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard | AI Fertilizer</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<h1>AI Based Fertilizer Recommendation System</h1>

<div class="recommend-box">
    <input type="number" id="nitrogen" placeholder="Nitrogen (N)">
    <input type="number" id="phosphorus" placeholder="Phosphorus (P)">
    <input type="number" id="potassium" placeholder="Potassium (K)">
    <input type="number" id="ph" placeholder="Soil pH">
    <button onclick="recommend()">Recommend Fertilizer</button>

    <h3 id="result"></h3>
</div>

<h2>Available Fertilizer Products</h2>

<div class="product-container">

    <div class="product">
        <img src="images/urea.jpg">
        <h3>Urea</h3>
        <p>High Nitrogen Fertilizer</p>
    </div>

    <div class="product">
        <img src="images/dap.jpg">
        <h3>DAP</h3>
        <p>Rich in Phosphorus</p>
    </div>

    <div class="product">
        <img src="images/npk.jpg">
        <h3>NPK 20-20-20</h3>
        <p>Balanced Nutrients</p>
    </div>

    <div class="product">
        <img src="images/potash.jpg">
        <h3>Potash</h3>
        <p>High Potassium</p>
    </div>

    <div class="product">
        <img src="images/organic.jpg">
        <h3>Organic Compost</h3>
        <p>Improves Soil Health</p>
    </div>

    <div class="product">
        <img src="images/biofertilizer.jpg">
        <h3>Bio Fertilizer</h3>
        <p>Eco Friendly Nutrients</p>
    </div>

    <div class="product">
        <img src="images/micronutrient.jpg">
        <h3>Micronutrient Mix</h3>
        <p>Zinc, Iron & Boron Rich</p>
    </div>

    <div class="product">
        <img src="images/vermicompost.jpg">
        <h3>Vermicompost</h3>
        <p>Organic Soil Conditioner</p>
    </div>

</div>

<script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial;
    text-align: center;
    background-color: #f2f2f2;
}

.login-body {
    background: linear-gradient(to right, green, lightgreen);
}

.login-box {
    background: white;
    width: 300px;
    padding: 20px;
    margin: 150px auto;
    border-radius: 10px;
}

input {
    width: 90%;
    padding: 10px;
    margin: 10px;
}

button {
    padding: 10px 20px;
    background: green;
    color: white;
    border: none;
    cursor: pointer;
}

button:hover {
    background: darkgreen;
}

.recommend-box {
    margin: 30px;
}

.product-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

.product {
    background: white;
    width: 220px;
    margin: 15px;
    padding: 15px;
    border-radius: 10px;
}

.product img {
    width: 100%;
    height: 150px;
}
function recommend() {

    let n = parseInt(document.getElementById("nitrogen").value);
    let p = parseInt(document.getElementById("phosphorus").value);
    let k = parseInt(document.getElementById("potassium").value);
    let ph = parseFloat(document.getElementById("ph").value);

    let result = "";

    if(n < 50) {
        result = "Recommended: Urea (High Nitrogen)";
    }
    else if(p < 40) {
        result = "Recommended: DAP (High Phosphorus)";
    }
    else if(k < 40) {
        result = "Recommended: Potash (High Potassium)";
    }
    else if(ph < 6) {
        result = "Recommended: Organic Compost";
    }
    else {
        result = "Recommended: NPK 20-20-20";
    }

    document.getElementById("result").innerHTML = result;
}
git init
git add .
git commit -m "Initial Commit - AI Fertilizer System"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/AI-Fertilizer-Recommendation-System.git
git push -u origin main
