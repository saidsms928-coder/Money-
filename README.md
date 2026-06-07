# Money-
My complete 
<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Fintech Payment Hub</title><style>
*{
box-sizing:border-box;
}

body{
margin:0;
font-family:Arial, sans-serif;
background:linear-gradient(135deg,#0f172a,#1e293b);
display:flex;
justify-content:center;
align-items:center;
min-height:100vh;
color:white;
padding:20px;
}

.container{
background:rgba(255,255,255,0.08);
backdrop-filter:blur(12px);
padding:25px;
border-radius:22px;
width:360px;
box-shadow:0 10px 35px rgba(0,0,0,0.4);
text-align:center;
}

.logo{
font-size:50px;
margin-bottom:10px;
}

h1{
margin:0;
font-size:22px;
}

.subtitle{
font-size:13px;
opacity:0.8;
margin-top:5px;
margin-bottom:20px;
}

.payment-box{
background:rgba(255,255,255,0.08);
padding:15px;
border-radius:15px;
margin-top:15px;
text-align:left;
}

.label{
font-size:12px;
margin-bottom:5px;
opacity:0.8;
}

.fixed-number,
.fixed-amount{
background:#0f172a;
padding:12px;
border-radius:10px;
margin-bottom:15px;
font-weight:bold;
font-size:15px;
text-align:center;
}

.btn{
width:100%;
padding:14px;
border:none;
border-radius:12px;
font-size:16px;
font-weight:bold;
cursor:pointer;
transition:0.3s;
margin-top:10px;
}

.btn:hover{
transform:scale(1.03);
}

.pay-btn{
background:#00c853;
color:white;
}

.whatsapp-btn{
background:#25D366;
color:white;
text-decoration:none;
display:block;
text-align:center;
}

.admin-btn{
background:#6a1b9a;
color:white;
}

#dashboard{
display:none;
margin-top:20px;
background:rgba(0,0,0,0.35);
padding:15px;
border-radius:15px;
text-align:left;
font-size:12px;
max-height:200px;
overflow:auto;
}

.log-item{
padding:8px;
border-bottom:1px solid rgba(255,255,255,0.1);
}

.status{
margin-top:15px;
font-size:13px;
text-align:center;
opacity:0.9;
}
</style></head><body><div class="container"><div class="logo">💳</div>
<h1>Secure Payment</h1>
<div class="subtitle">Live Mobile Money Payment Gateway</div><div class="payment-box"><div class="label">Receiver Number</div>
<div class="fixed-number">255655060270</div><div class="label">Fixed Amount</div>
<div class="fixed-amount">10000 TZS</div><button class="btn pay-btn" onclick="payNow()">
💰 Pay 10000 TZS
</button><a href="https://wa.me/255655060270" target="_blank" class="btn whatsapp-btn">
💬 Contact on WhatsApp
</a><button class="btn admin-btn" onclick="toggleDashboard()">
📊 Admin Dashboard
</button><div class="status" id="status">
Ready to receive payment of 10000 TZS
</div><div id="dashboard">
<h3>Transactions</h3>
<div id="logs">No transactions yet</div>
</div></div>
</div><script>
let logs = JSON.parse(localStorage.getItem('logs') || '[]');

function saveLogs(){
localStorage.setItem('logs', JSON.stringify(logs));
}

function renderLogs(){
const logsDiv = document.getElementById('logs');

if(logs.length === 0){
logsDiv.innerHTML = 'No transactions yet';
return;
}

logsDiv.innerHTML = logs.map(log => `
<div class="log-item">
<b>${log.amount} TZS</b><br>
${log.time}<br>
Status: ${log.status}
</div>
`).join('');
}

function toggleDashboard(){
const dashboard = document.getElementById('dashboard');
dashboard.style.display = dashboard.style.display === 'none' ? 'block' : 'none';
renderLogs();
}

async function payNow(){
const amount = 10000;
const status = document.getElementById('status');

status.innerHTML = '⏳ Connecting to payment gateway...';

logs.unshift({
amount: amount,
time: new Date().toLocaleString(),
status: 'Processing'
});

saveLogs();
renderLogs();

try{

// LIVE PAYMENT API CONNECTION
const response = await fetch('/.netlify/functions/pay', {
method: 'POST',
headers: {
'Content-Type': 'application/json'
},
body: JSON.stringify({
phone: '255655060270',
amount: amount,
currency: 'TZS',
provider: 'selcom'
})
});

const data = await response.json();

if(data.payment_url){
window.location.href = data.payment_url;
return;
}

status.innerHTML = '📲 STK Push sent for 10000 TZS. Check your phone and enter PIN.';

logs[0].status = 'STK Sent';
saveLogs();
renderLogs();

}catch(error){
status.innerHTML = '⚠️ Payment API not connected yet';
console.error(error);

logs[0].status = 'Failed';
saveLogs();
renderLogs();
}
}

window.onload = () => {
renderLogs();
};
</script></body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Contact Form</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 500px; margin: 40px auto; padding: 20px; }
        label { display: block; margin-top: 10px; font-weight: bold; }
        input, textarea { width: 100%; padding: 8px; margin-top: 4px; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
        button { margin-top: 15px; padding: 10px 20px; background: #4CAF50; color: white; border: none; border-radius: 4px; cursor: pointer; }
    </style>
</head>
<body>
    <h2>Contact Us</h2>
    <form>
        <label for="name">Name</label>
        <input type="text" id="name" placeholder="Your name">
        <label for="email">Email</label>
        <input type="email" id="email" placeholder="Your email">
        <label for="message">Message</label>
        <textarea id="message" rows="4" placeholder="Your message"></textarea>
        <button type="submit">Send</button>
    </form>
</body>
</html>
