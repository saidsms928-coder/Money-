<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fintech Payment Hub</title>

<style>
body{
margin:0;
font-family:Arial;
background:linear-gradient(135deg,#0f172a,#1e293b);
display:flex;
justify-content:center;
align-items:center;
min-height:100vh;
color:white;
}

.container{
background:rgba(255,255,255,0.08);
padding:25px;
border-radius:20px;
width:360px;
text-align:center;
backdrop-filter:blur(10px);
}

.btn{
width:100%;
padding:12px;
margin-top:10px;
border:none;
border-radius:10px;
cursor:pointer;
font-weight:bold;
}

.pay{background:#00c853;color:white;}
.whatsapp{background:#25D366;color:white;display:block;text-decoration:none;text-align:center;}
.admin{background:#6a1b9a;color:white;}

.box{
background:#0f172a;
padding:10px;
border-radius:10px;
margin:10px 0;
}

#logs{
margin-top:10px;
font-size:12px;
text-align:left;
}
</style>
</head>

<body>

<div class="container">

<h2>💳 Payment Hub</h2>

<p>Receiver Number</p>
<div class="box">255655060270</div>

<p>Fixed Amount</p>
<div class="box">10,000 TZS</div>

<button class="btn pay" onclick="pay()">💰 Pay Now</button>

<a class="btn whatsapp" href="contact.html">💬 Contact</a>

<button class="btn admin" onclick="toggleLogs()">📊 Admin</button>

<div id="status"></div>

<div id="logs" style="display:none;"></div>

</div>

<script>
let logs = JSON.parse(localStorage.getItem("logs") || "[]");

function save(){
localStorage.setItem("logs", JSON.stringify(logs));
}

function render(){
let box = document.getElementById("logs");

if(logs.length === 0){
box.innerHTML = "No transactions yet";
return;
}

box.innerHTML = logs.map(l =>
`<div>💰 ${l.amount} TZS - ${l.status} - ${l.time}</div>`
).join("");
}

function toggleLogs(){
let box = document.getElementById("logs");
box.style.display = box.style.display === "none" ? "block" : "none";
render();
}

function pay(){
let status = document.getElementById("status");

status.innerHTML = "⏳ Processing payment...";

let transaction = {
amount: 10000,
status: "SUCCESS (SIMULATED)",
time: new Date().toLocaleString()
};

logs.unshift(transaction);
save();
render();

setTimeout(()=>{
status.innerHTML = "✅ Payment successful (SIMULATION ONLY)";
},1500);
}

render();
</script>

</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Contact</title>

<style>
body{
font-family:Arial;
background:#0f172a;
color:white;
display:flex;
justify-content:center;
align-items:center;
min-height:100vh;
}

form{
background:rgba(255,255,255,0.08);
padding:20px;
border-radius:15px;
width:300px;
}

input,textarea{
width:100%;
margin-top:5px;
margin-bottom:10px;
padding:8px;
}

button{
width:100%;
padding:10px;
background:#00c853;
border:none;
color:white;
font-weight:bold;
}
</style>
</head>

<body>

<form onsubmit="send(event)">
<h2>Contact Us</h2>

<input type="text" placeholder="Name" required>
<input type="email" placeholder="Email" required>
<textarea placeholder="Message" required></textarea>

<button type="submit">Send</button>

<br><br>
<a href="index.html" style="color:#25D366">← Back Home</a>
</form>

<script>
function send(e){
e.preventDefault();
alert("Message sent successfully (demo only)");
}
</script>

</body>
</html>
