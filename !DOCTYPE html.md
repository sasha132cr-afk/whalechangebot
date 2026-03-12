<!DOCTYPE html>  
<html lang="ru">  
  
<head>  
  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<title>WHALECHANGE</title>  
  
<style>  
  
body{  
margin:0;  
font-family:Arial;  
background:#0b0f1a;  
color:white;  
text-align:center;  
}  
  
header{  
background:#020617;  
padding:25px;  
}  
  
h1{  
color:#22d3ee;  
font-size:36px;  
}  
  
.container{  
max-width:600px;  
margin:auto;  
padding:20px;  
}  
  
.card{  
background:#111827;  
padding:25px;  
border-radius:12px;  
margin-bottom:20px;  
}  
  
input,select{  
width:100%;  
padding:12px;  
margin:10px 0;  
border:none;  
border-radius:6px;  
background:#1f2937;  
color:white;  
}  
  
button{  
width:100%;  
padding:14px;  
background:#06b6d4;  
border:none;  
border-radius:8px;  
font-size:16px;  
cursor:pointer;  
}  
  
button:hover{  
background:#0891b2;  
}  
  
#result{  
font-size:22px;  
color:#22c55e;  
margin-top:10px;  
}  
  
footer{  
margin-top:40px;  
padding:20px;  
color:#94a3b8;  
}  
  
</style>  
  
</head>  
  
<body>  
  
<header>  
  
<h1>🐋 WHALECHANGE</h1>  
<p>Обмен RUB ↔ USDT</p>  
  
</header>  
  
<div class="container">  
  
<div class="card">  
  
<h2>Калькулятор обмена</h2>  
  
<input id="amount" type="number" placeholder="Введите сумму">  
  
<select id="direction">  
  
<option value="rub_usdt">RUB → USDT</option>  
<option value="usdt_rub">USDT → RUB</option>  
  
</select>  
  
<div id="result"></div>  
  
</div>  
  
<div class="card">  
  
<h2>Заявка на обмен</h2>  
  
<input id="lastname" placeholder="Фамилия">  
  
<input id="firstname" placeholder="Имя">  
  
<input id="wallet" placeholder="Адрес кошелька">  
  
<select id="network">  
  
<option>TRC20</option>  
<option>ERC20</option>  
<option>BEP20</option>  
  
</select>  
  
<input id="orderAmount" type="number" placeholder="Сумма">  
  
<button onclick="sendOrder()">  
Отправить заявку  
</button>  
  
</div>  
  
</div>  
  
<footer>  
  
© 2026 WHALECHANGE  
  
</footer>  
  
<script>  
  
let rate = 95  
  
function calc(){  
  
let amount =  
document.getElementById("amount").value  
  
let direction =  
document.getElementById("direction").value  
  
if(!amount)return  
  
let result  
  
if(direction==="rub_usdt"){  
  
result = amount / rate  
  
result = result.toFixed(2)+" USDT"  
  
}  
  
if(direction==="usdt_rub"){  
  
result = amount * rate  
  
result = result.toFixed(2)+" RUB"  
  
}  
  
document.getElementById("result").innerText=result  
  
}  
  
document.getElementById("amount")  
.addEventListener("input",calc)  
  
document.getElementById("direction")  
.addEventListener("change",calc)  
  
function sendOrder(){  
  
let lastname =  
document.getElementById("lastname").value  
  
let firstname =  
document.getElementById("firstname").value  
  
let wallet =  
document.getElementById("wallet").value  
  
let network =  
document.getElementById("network").value  
  
let amount =  
document.getElementById("orderAmount").value  
  
let message =  
"🐋 WHALECHANGE%0A"+  
"Фамилия: "+lastname+"%0A"+  
"Имя: "+firstname+"%0A"+  
"Кошелек: "+wallet+"%0A"+  
"Сеть: "+network+"%0A"+  
"Сумма: "+amount  
  
let url =  
"https://t.me/KiseIevAM?text="+message  
  
window.open(url)  
  
}  
  
</script>  
  
</body>  
</html>  
