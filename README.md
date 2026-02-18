<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Your Dream House</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">

<style>
body,html{
margin:0;
padding:0;
font-family:'Roboto',sans-serif;
height:100%;
background:url('https://images.unsplash.com/photo-1568605114967-8130f3a36994') no-repeat center center/cover;
overflow:hidden;
}

.overlay-bg{
position:fixed;
top:0;left:0;
width:100%;height:100%;
background:rgba(0,0,0,0.65);
backdrop-filter:blur(3px);
display:flex;
justify-content:center;
align-items:center;
z-index:100;
}

.popup{
background:#111;
padding:30px 25px;
border-radius:15px;
width:90%;
max-width:400px;
text-align:center;
color:white;
box-shadow:0 0 25px rgba(0,0,0,0.7);
position:relative;
}

.back-btn{
position:absolute;
top:10px;
left:15px;
cursor:pointer;
color:#00ff95;
font-size:14px;
}

h1{
color:#00e676;
margin-bottom:10px;
}

.tagline{
font-size:14px;
color:#aaa;
margin-bottom:15px;
}

input{
width:90%;
padding:12px;
margin:10px 0;
border-radius:8px;
border:none;
outline:none;
font-size:15px;
}

button{
background:#00c853;
color:white;
padding:12px;
width:95%;
border:none;
border-radius:8px;
font-size:15px;
cursor:pointer;
margin-top:10px;
}

button:hover{
background:#00b341;
}

.hidden{display:none;}

.success{
color:#00ff95;
font-weight:bold;
margin-top:10px;
}

.warning{
background:#2b0000;
color:#ff4d4d;
padding:10px;
border-radius:8px;
font-size:13px;
margin-bottom:10px;
border:1px solid red;
text-align:left;
}

.confetti-piece{
position:fixed;
width:8px;
height:8px;
z-index:9999;
animation:fall 3s linear forwards;
}

@keyframes fall{
0%{transform:translateY(0) rotate(0);}
100%{transform:translateY(600px) rotate(720deg);}
}
</style>
</head>
<body>

<!-- STEP 1 -->
<div class="overlay-bg" id="step1">
<div class="popup">
<h1>Your Dream House</h1>
<div class="tagline">Made in 2026 – Your trusted home booking platform</div>
<p>Register & Confirm Your Stay</p>
<input type="text" id="name" placeholder="Enter Your Name">
<input type="number" id="phone" placeholder="Enter Mobile Number">
<button onclick="goToStep2()">Continue</button>
</div>
</div>

<!-- STEP 2 -->
<div class="overlay-bg hidden" id="step2">
<div class="popup">
<div class="back-btn" onclick="backToStep1()">Back</div>
<h1>Payment</h1>
<p>Click below to pay via UPI</p>
<a href="upi://pay?pa=nileshverma5001@ybl&pn=Your Dream House&am=1&cu=INR" target="_blank">
<button>Pay ₹1 via UPI</button>
</a>
<p>After payment, proceed to upload your payment screenshot to confirm your registration</p>
<button onclick="goToStep3()">Next</button>
</div>
</div>

<!-- STEP 3 -->
<div class="overlay-bg hidden" id="step3">
<div class="popup">
<div class="back-btn" onclick="backToStep2()">Back</div>
<h1>Upload Screenshot</h1>
<p>Upload your payment screenshot</p>

<div class="warning">
⚠ WARNING: Please don't submit fake or another payment screenshot.<br>
Our system will verify the payment.<br>
If you do so, your ticket number and mobile number will be permanently blocked.
</div>

<input type="file" id="paymentScreenshot" accept="image/*">

<div style="text-align:left;font-size:14px;">
<input type="checkbox" id="agreeCheckbox">
<label for="agreeCheckbox"> I agree to the terms and warning above</label>
</div>

<button onclick="finishPayment()">Submit Screenshot</button>
</div>
</div>

<!-- STEP 4 -->
<div class="overlay-bg hidden" id="step4">
<div class="popup">
<h1>🎉 Registration Successful</h1>
<div class="success" id="finalMessage"></div>
<button onclick="downloadTicket()">Download Ticket</button>
</div>
</div>

<script>

let tickets = JSON.parse(localStorage.getItem("tickets")) || [];

// Step navigation
function goToStep2(){
let name=document.getElementById("name").value.trim();
let phone=document.getElementById("phone").value.trim();
if(name===""||phone===""){alert("Please fill all details");return;}
document.getElementById("step1").classList.add("hidden");
document.getElementById("step2").classList.remove("hidden");
}
function backToStep1(){
document.getElementById("step2").classList.add("hidden");
document.getElementById("step1").classList.remove("hidden");
}
function goToStep3(){
document.getElementById("step2").classList.add("hidden");
document.getElementById("step3").classList.remove("hidden");
}
function backToStep2(){
document.getElementById("step3").classList.add("hidden");
document.getElementById("step2").classList.remove("hidden");
}

// Finish payment
function finishPayment(){
let name=document.getElementById("name").value.trim();
let phone=document.getElementById("phone").value.trim();
let file=document.getElementById("paymentScreenshot");
let checkbox=document.getElementById("agreeCheckbox");

if(file.files.length===0){alert("Please upload your payment screenshot");return;}
if(!checkbox.checked){alert("You must agree to the warning before submitting");return;}

let reader=new FileReader();
reader.onload=function(e){
let ticketNumber=Math.floor(Math.random()*20000)+1;
let data={name,phone,ticketNumber,date:new Date().toLocaleString()};
tickets.push(data);
localStorage.setItem("tickets",JSON.stringify(tickets));

document.getElementById("step3").classList.add("hidden");
document.getElementById("step4").classList.remove("hidden");

document.getElementById("finalMessage").innerHTML=
"Your Ticket Number is <b>"+ticketNumber+"</b><br>Please take a screenshot of this confirmation.";

launchConfetti();
}
reader.readAsDataURL(file.files[0]);
}

// Download ticket
function downloadTicket(){
let last=tickets[tickets.length-1];
let content=
"Your Dream House\n\n"+
"Name: "+last.name+"\n"+
"Phone: "+last.phone+"\n"+
"Ticket Number: "+last.ticketNumber+"\n"+
"Date: "+last.date;

let blob=new Blob([content],{type:"text/plain"});
let link=document.createElement("a");
link.href=URL.createObjectURL(blob);
link.download="ticket.txt";
link.click();
}

// Confetti
function launchConfetti(){
for(let i=0;i<50;i++){
let c=document.createElement("div");
c.classList.add("confetti-piece");
c.style.left=Math.random()*100+"%";
c.style.backgroundColor=`hsl(${Math.random()*360},100%,50%)`;
document.body.appendChild(c);
setTimeout(()=>{c.remove();},3000);
}
}

</script>

</body>
</html>
