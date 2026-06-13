product-discount-scheduler
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Product Discount Scheduler</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:linear-gradient(135deg,#667eea,#764ba2);
    min-height:100vh;
    padding:30px;
}

.container{
    max-width:1000px;
    margin:auto;
}

h1{
    text-align:center;
    color:white;
    margin-bottom:25px;
    font-size:40px;
}

.form-box{
    background:white;
    padding:25px;
    border-radius:15px;
    box-shadow:0 5px 20px rgba(0,0,0,0.2);
}

input{
    width:100%;
    padding:12px;
    margin:10px 0;
    border:1px solid #ccc;
    border-radius:8px;
}

button{
    width:100%;
    padding:12px;
    background:#667eea;
    color:white;
    border:none;
    border-radius:8px;
    font-size:18px;
    cursor:pointer;
}

button:hover{
    background:#5563d6;
}

.card-container{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    margin-top:30px;
}

.card{
    background:white;
    padding:20px;
    border-radius:15px;
    box-shadow:0 5px 15px rgba(0,0,0,0.2);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card h3{
    color:#667eea;
}

.discount{
    color:red;
    font-size:22px;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">

<h1>🔥 Product Discount Scheduler</h1>

<div class="form-box">
<input type="text" id="productName" placeholder="📦 Product Name">

<input type="number" id="discount" placeholder="💸 Discount %">

<label>Start Date</label>
<input type="date" id="startDate">

<label>End Date</label>
<input type="date" id="endDate">

<button onclick="addDiscount()">➕ Schedule Discount</button>
</div>

<div class="card-container" id="cardContainer"></div>

</div>

<script>

function addDiscount(){

let product =
document.getElementById("productName").value;

let discount =
document.getElementById("discount").value;

let start =
document.getElementById("startDate").value;

let end =
document.getElementById("endDate").value;

if(product==="" || discount==="" || start==="" || end===""){
    alert("Please fill all fields");
    return;
}

let card = document.createElement("div");

card.classList.add("card");

card.innerHTML = `
<h3>📦 ${product}</h3>
<p class="discount">🔥 ${discount}% OFF</p>
<p>📅 Start: ${start}</p>
<p>⏳ End: ${end}</p>
`;

document.getElementById("cardContainer")
.appendChild(card);

document.getElementById("productName").value="";
document.getElementById("discount").value="";
document.getElementById("startDate").value="";
document.getElementById("endDate").value="";
}

</script>

</body>
</html>
