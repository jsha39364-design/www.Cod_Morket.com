<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TechTools Market</title>
<style>
body{margin:0;font-family:Arial;background:#001f3f;color:#fff} /* أزرق غامق */
header{background:#0074D9;padding:15px;display:flex;flex-direction:column;align-items:center;position:sticky;top:0;z-index:1000;box-shadow:0 4px 6px rgba(0,0,0,0.3)}
.logo{font-size:24px;font-weight:bold;color:#7FDBFF;margin-bottom:10px} /* أزرق صاطع */
.search-bar{width:100%;display:flex;max-width:500px;margin-bottom:10px}
.search-bar input{flex:1;padding:8px;border-radius:5px 0 0 5px;border:none}
.search-bar button{padding:8px;background:#7FDBFF;border:none;border-radius:0 5px 5px 0;cursor:pointer;font-weight:bold;color:#001f3f}
.lang-select{padding:5px;border-radius:5px;background:#fff;color:#001f3f;border:none}
.container{padding:20px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:20px}
.card{background:#001f3f;border-radius:10px;padding:15px;box-shadow:0 0 10px rgba(0,0,0,0.5);display:flex;flex-direction:column;justify-content:space-between}
.card img{width:100%;border-radius:10px;object-fit:cover;height:180px}
.card h3{font-size:16px;margin:10px 0;color:#7FDBFF}
.price{color:#7FDBFF;font-size:16px;margin:5px 0;font-weight:bold}
button.buy-btn{width:100%;padding:10px;border:none;border-radius:5px;background:#0074D9;color:#fff;cursor:pointer;font-weight:bold}
button.buy-btn:hover{background:#005fa3}
footer{background:#0074D9;color:#fff;text-align:center;padding:20px;font-size:14px;margin-top:20px;border-top:2px solid #7FDBFF}
</style>
</head>
<body>
<header>
<div class="logo">TechTools Market</div>
<div class="search-bar">
<input type="text" id="searchInput" placeholder="Search tools...">
<button onclick="searchProducts()">Search</button>
</div>
<select class="lang-select" onchange="changeLang(this.value)">
<option value="en">English</option>
<option value="ar">Arabic</option>
<option value="es">Spanish</option>
<option value="fr">French</option>
</select>
</header>
<div class="container">
<div class="grid" id="products"></div>
</div>
<script>
const products=[
{name:"Web Data Scraper Tool",price:"$5.99",img:"https://images.unsplash.com/photo-1581090700227-6d71eddb0f3c?crop=entropy&cs=tinysrgb&fit=max&h=180"},
{name:"Mobile To PC Converter Code",price:"$7.99",img:"https://images.unsplash.com/photo-1591696331113-5dfb54c6b05c?crop=entropy&cs=tinysrgb&fit=max&h=180"},
{name:"Security Analysis Toolkit",price:"$6.99",img:"https://images.unsplash.com/photo-1581092795365-5c6cf0f4b0ee?crop=entropy&cs=tinysrgb&fit=max&h=180"}
];
const container=document.getElementById("products");
function displayProducts(list){
  container.innerHTML='';
  list.forEach(p=>{
    const div=document.createElement("div");
    div.className="card";
    div.innerHTML=`
      <img src="${p.img}" alt="${p.name}">
      <h3>${p.name}</h3>
      <div class="price">${p.price}</div>
      <button class="buy-btn" onclick="buy('${p.name}')">Buy Now</button>
    `;
    container.appendChild(div);
  });
}
displayProducts(products);
function buy(name){
  alert(`${name}\nThis is a demo version. Official version coming soon!`);
}
function searchProducts(){
  const input=document.getElementById('searchInput').value.toLowerCase();
  const filtered=products.filter(p=>p.name.toLowerCase().includes(input));
  displayProducts(filtered);
}
function changeLang(lang){
  alert(`Language changed to: ${lang}`);
}
</script>
<footer>
Made with ❤️ by Baraa Dergham 8th | TechTools Market
</footer>
</body>
</html>
