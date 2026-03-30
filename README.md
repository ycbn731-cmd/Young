# Young
<!DOCTYPE html>
<html>
<head>
  <title>BTC Wallet</title>
  <style>
    body { background: #1a1a2e; color: white; font-family: Arial; text-align: center; padding-top: 100px; }
    input { display: block; margin: 10px auto; padding: 15px; width: 300px; border-radius: 5px; border: none; }
    button { background: #f7931a; color: white; padding: 15px 40px; border: none; border-radius: 5px; cursor: pointer; font-size: 16px; }
    .box { background: rgba(255,255,255,0.1); padding: 40px; border-radius: 10px; display: inline-block; }
  </style>
</head>
<body>
  <div class="box">
    <h1>🟠 Create BTC Account</h1>
    <input type="email" id="email" placeholder="Email">
    <input type="password" id="password" placeholder="Password">
    <button onclick="signup()">Sign Up</button>
    <p>Already have one? <a href="#" onclick="showLogin()" style="color:#f7931a;">Login</a></p>
  </div>

<script>
const API = window.location.origin;

async function signup() {
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;
  
  const res = await fetch(API + '/signup', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({email, password})
  });
  
  const data = await res.json();
  alert(data.message || data.error);
}
</script>
</body>
</html>
