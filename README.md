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
</html>
