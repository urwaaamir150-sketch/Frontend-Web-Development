# Frontend-Web-Development


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pretty Mart | Online Shopping</title>

<style>

/* GENERAL */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #fff7fc;
    color: #333;
}

/* NAVBAR */
.navbar {
    background: linear-gradient(90deg, #a855f7, #ec4899);
    color: white;
    padding: 18px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    font-size: 25px;
}

.navbar ul {
    display: flex;
    list-style: none;
    gap: 20px;
    flex-wrap: wrap;
}

.navbar a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

.navbar a:hover {
    color: #ffe66d;
}

.cart-link {
    background: #ffb703;
    padding: 10px 15px;
    border-radius: 20px;
}

/* HOME */
.hero {
    min-height: 380px;
    background:
    linear-gradient(rgba(80,20,90,.65), rgba(180,40,120,.25)),
    url("https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=1400")
    center/cover;

    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
    padding: 40px 15px;
}

.hero h1 {
    font-size: 42px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 19px;
    margin-bottom: 25px;
}

.shop-btn {
    background: #ffb703;
    padding: 13px 25px;
    color: #333;
    text-decoration: none;
    border-radius: 25px;
    font-weight: bold;
}

/* SECTIONS */
.categories,
.products-section,
.cart-section,
.checkout-section,
.contact {
    padding: 45px 7%;
    text-align: center;
}

h2 {
    color: #a855f7;
    margin-bottom: 25px;
}

/* CATEGORY BUTTONS */
.category-buttons {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
}

.category-buttons button {
    background: #ec4899;
    color: white;
    border: none;
    padding: 11px 20px;
    border-radius: 20px;
    cursor: pointer;
}

.category-buttons button:hover {
    background: #9333ea;
}

/* SEARCH */
#search {
    width: 80%;
    max-width: 500px;
    padding: 13px;
    margin: 10px 0 30px;
    border: 2px solid #d8b4fe;
    border-radius: 25px;
    outline: none;
    font-size: 15px;
}

/* PRODUCTS */
.product-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 25px;
}

.product-card {
    background: white;
    border-radius: 15px;
    padding: 15px;
    box-shadow: 0 4px 15px rgba(0,0,0,.1);
    transition: .3s;
}

.product-card:hover {
    transform: translateY(-7px);
}

.product-card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 12px;
}

.product-card h3 {
    margin: 12px 0;
    color: #9333ea;
}

.product-card p {
    margin-bottom: 10px;
    color: #666;
}

.product-card button {
    background: #ec4899;
    color: white;
    padding: 10px 18px;
    border: none;
    border-radius: 20px;
    cursor: pointer;
}

.product-card button:hover {
    background: #9333ea;
}

/* CART */
.cart-section {
    background: #fce7f3;
}

.cart-item {
    background: white;
    padding: 15px;
    margin: 12px auto;
    max-width: 650px;
    border-radius: 10px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
}

.cart-item button {
    border: none;
    background: #a855f7;
    color: white;
    padding: 7px 12px;
    border-radius: 7px;
    cursor: pointer;
}

.remove-btn {
    background: #ef4444 !important;
}

.checkout-btn {
    margin-top: 20px;
    background: #9333ea;
    color: white;
    padding: 13px 25px;
    border: none;
    border-radius: 25px;
    cursor: pointer;
}

/* CHECKOUT */
.checkout-section {
    background: white;
}

#checkout-form {
    max-width: 500px;
    margin: auto;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

#checkout-form input,
#checkout-form textarea,
#checkout-form select {
    padding: 13px;
    border: 1px solid #d8b4fe;
    border-radius: 8px;
    font-size: 15px;
}

#checkout-form textarea {
    min-height: 100px;
    resize: vertical;
}

#checkout-form button {
    padding: 13px;
    background: #ec4899;
    color: white;
    border: none;
    border-radius: 20px;
    cursor: pointer;
    font-size: 16px;
}

#order-message {
    color: #16a34a;
    margin-top: 15px;
    font-weight: bold;
}

/* CONTACT */
.contact {
    background: #f3e8ff;
}

.contact p {
    margin: 10px;
}

/* FOOTER */
footer {
    background: #9333ea;
    color: white;
    text-align: center;
    padding: 20px;
}

/* RESPONSIVE */
@media(max-width: 600px) {

    .navbar {
        flex-direction: column;
    }

    .navbar ul {
        justify-content: center;
    }

    .hero h1 {
        font-size: 30px;
    }

    #search {
        width: 100%;
    }

    .cart-item {
        justify-content: center;
    }
}

</style>
</head>

<body>

<!-- NAVBAR -->
<header>
<nav class="navbar">

    <h2 class="logo">Pretty Mart 🛍️</h2>

    <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#products">Products</a></li>
        <li><a href="#categories">Categories</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>

    <a href="#cart" class="cart-link">
        🛒 Cart (<span id="cart-count">0</span>)
    </a>

</nav>
</header>

<!-- HOME -->
<section id="home" class="hero">

    <div>
        <h1>Welcome to Pretty Mart!</h1>

        <p>Everything You Love, All in One Place.</p>

        <a href="#products" class="shop-btn">
            Shop Now
        </a>
    </div>

</section>

<!-- CATEGORIES -->
<section id="categories" class="categories">

    <h2>Shop By Category</h2>

    <div class="category-buttons">

        <button onclick="filterCategory('All')">All</button>

        <button onclick="filterCategory('Clothing')">Clothing</button>

        <button onclick="filterCategory('Electronics')">Electronics</button>

        <button onclick="filterCategory('Beauty')">Beauty</button>

        <button onclick="filterCategory('Watches')">Watches</button>

        <button onclick="filterCategory('Shoes')">Shoes</button>

    </div>

</section>

<!-- PRODUCTS -->
<section id="products" class="products-section">

    <h2>Our Products</h2>

    <input
        type="text"
        id="search"
        placeholder="🔍 Search your favorite products..."
        oninput="searchProducts()"
    >

    <div class="product-container" id="product-container"></div>

</section>

<!-- CART -->
<section id="cart" class="cart-section">

    <h2>🛒 Shopping Cart</h2>

    <div id="cart-items"></div>

    <h3>Total: Rs. <span id="total-price">0</span></h3>

    <button class="checkout-btn" onclick="showCheckout()">
        Proceed to Checkout
    </button>

</section>

<!-- CHECKOUT -->
<section id="checkout" class="checkout-section">

    <h2>Checkout Form</h2>

    <form id="checkout-form">

        <input type="text" id="customer-name"
        placeholder="Full Name" required>

        <input type="email" id="customer-email"
        placeholder="Email Address" required>

        <input type="tel" id="customer-phone"
        placeholder="Phone Number" required>

        <textarea id="customer-address"
        placeholder="Complete Delivery Address" required></textarea>

        <select id="payment" required>

            <option value="">Select Payment Method</option>

            <option value="Cash on Delivery">Cash on Delivery</option>

            <option value="Bank Transfer">Bank Transfer</option>

        </select>

        <button type="submit">Place Order</button>

    </form>

    <p id="order-message"></p>

</section>

<!-- CONTACT -->
<section id="contact" class="contact">

    <h2>Contact Us</h2>

    <p>Email: prettymart@example.com</p>

    <p>Thank you for shopping with Pretty Mart! 💗</p>

</section>

<footer>
    <p>© 2026 Pretty Mart | All Rights Reserved</p>
</footer>


<script>

// PRODUCT ARRAY

const products = [

{
id:1,
name:"Pink Dress",
price:3500,
category:"Clothing",
rating:4.8,
image:"https://images.unsplash.com/photo-1595777457583-95e059d581b8?w=500"
},

{
id:2,
name:"Summer Outfit",
price:2800,
category:"Clothing",
rating:4.5,
image:"https://images.unsplash.com/photo-1483985988355-763728e1935b?w=500"
},

{
id:3,
name:"Smart Phone",
price:45000,
category:"Electronics",
rating:4.9,
image:"https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=500"
},

{
id:4,
name:"Laptop",
price:120000,
category:"Electronics",
rating:4.7,
image:"https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=500"
},

{
id:5,
name:"Wrist Watch",
price:5500,
category:"Watches",
rating:4.6,
image:"https://images.unsplash.com/photo-1524592094714-0f0654e20314?w=500"
},

{
id:6,
name:"Luxury Watch",
price:8500,
category:"Watches",
rating:4.9,
image:"https://images.unsplash.com/photo-1524805444758-089113d48a6d?w=500"
},

{
id:7,
name:"Lipstick",
price:1200,
category:"Beauty",
rating:4.5,
image:"https://images.unsplash.com/photo-1586495777744-4413f21062fa?w=500"
},

{
id:8,
name:"Makeup Kit",
price:4500,
category:"Beauty",
rating:4.8,
image:"https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=500"
},

{
id:9,
name:"Perfume",
price:3200,
category:"Beauty",
rating:4.7,
image:"https://images.unsplash.com/photo-1541643600914-78b084683601?w=500"
},

{
id:10,
name:"Sneakers",
price:6000,
category:"Shoes",
rating:4.6,
image:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500"
},

{
id:11,
name:"High Heels",
price:4800,
category:"Shoes",
rating:4.4,
image:"https://images.unsplash.com/photo-1543163521-1bf539c55dd2?w=500"
},

{
id:12,
name:"Handbag",
price:4200,
category:"Clothing",
rating:4.8,
image:"https://images.unsplash.com/photo-1584917865442-de89df76afd3?w=500"
},

{
id:13,
name:"Headphones",
price:7500,
category:"Electronics",
rating:4.7,
image:"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500"
},

{
id:14,
name:"Sunglasses",
price:2500,
category:"Beauty",
rating:4.5,
image:"https://images.unsplash.com/photo-1511499767150-a48a237f0083?w=500"
},

{
id:15,
name:"Tablet",
price:55000,
category:"Electronics",
rating:4.6,
image:"https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?w=500"
},

{
id:16,
name:"Blue Dress",
price:3900,
category:"Clothing",
rating:4.8,
image:"https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS2R_lUAS3LNZlQsnVA5CnG1zykKgD77PWZXuo6YDA1_UWFFoFQIRBz0jo&s=10"
},

{
id:17,
name:"Smart Watch",
price:9000,
category:"Watches",
rating:4.9,
image:"https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500"
},

{
id:18,
name:"Camera",
price:65000,
category:"Electronics",
rating:4.7,
image:"https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=500"
},

{
id:19,
name:"Face Cream",
price:1800,
category:"Beauty",
rating:4.5,
image:"https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=500"
},

{
id:20,
name:"Casual Shoes",
price:3500,
category:"Shoes",
rating:4.6,
image:"https://images.unsplash.com/photo-1549298916-b41d501d3772?w=500"
}

];


// SHOPPING CART

let cart = [];


// DISPLAY PRODUCTS

function displayProducts(productList) {

const container = document.getElementById("product-container");

container.innerHTML = "";

if(productList.length === 0) {

container.innerHTML = "<h3>No Products Found!</h3>";

return;

}

for(let product of productList) {

container.innerHTML += `

<div class="product-card">

<img src="${product.image}" alt="${product.name}">

<h3>${product.name}</h3>

<p>${product.category}</p>

<p>⭐ ${product.rating}</p>

<h4>Rs. ${product.price.toLocaleString("en-PK")}</h4>

<button onclick="addToCart(${product.id})">
Add to Cart
</button>

</div>

`;

}

}


// SEARCH PRODUCTS

function searchProducts() {

const searchValue = document.getElementById("search").value.toLowerCase();

const filteredProducts = products.filter(product =>
product.name.toLowerCase().includes(searchValue)
);

displayProducts(filteredProducts);

}


// CATEGORY FILTER

function filterCategory(category) {

document.getElementById("search").value = "";

if(category === "All") {

displayProducts(products);

}

else {

const filteredProducts = products.filter(product =>
product.category === category
);

displayProducts(filteredProducts);

}

}


// ADD TO CART

function addToCart(id) {

const product = products.find(item => item.id === id);

const existingProduct = cart.find(item => item.id === id);

if(existingProduct) {

existingProduct.quantity++;

}

else {

cart.push({
...product,
quantity:1
});

}

updateCart();

alert(product.name + " added to cart!");

}


// UPDATE CART

function updateCart() {

const cartItems = document.getElementById("cart-items");

cartItems.innerHTML = "";

let total = 0;

let count = 0;

cart.forEach(item => {

total += item.price * item.quantity;

count += item.quantity;

cartItems.innerHTML += `

<div class="cart-item">

<strong>${item.name}</strong>

<span>
Rs. ${(item.price * item.quantity).toLocaleString("en-PK")}
</span>

<div>

<button onclick="changeQuantity(${item.id}, -1)">-</button>

${item.quantity}

<button onclick="changeQuantity(${item.id}, 1)">+</button>

</div>

<button class="remove-btn"
onclick="removeFromCart(${item.id})">
Remove
</button>

</div>

`;

});

if(cart.length === 0) {

cartItems.innerHTML = "<p>Your cart is empty!</p>";

}

document.getElementById("total-price").innerText =
total.toLocaleString("en-PK");

document.getElementById("cart-count").innerText = count;

}


// CHANGE QUANTITY

function changeQuantity(id, amount) {

const item = cart.find(product => product.id === id);

if(item) {

item.quantity += amount;

if(item.quantity <= 0) {

cart = cart.filter(product => product.id !== id);

}

}

updateCart();

}


// REMOVE PRODUCT

function removeFromCart(id) {

cart = cart.filter(product => product.id !== id);

updateCart();

}


// CHECKOUT

function showCheckout() {

if(cart.length === 0) {

alert("Your shopping cart is empty!");

return;

}

document.getElementById("checkout").scrollIntoView({
behavior:"smooth"
});

}


// PLACE ORDER

document.getElementById("checkout-form").addEventListener("submit", function(event) {

event.preventDefault();

if(cart.length === 0) {

alert("Please add products to your cart first!");

return;

}

const name = document.getElementById("customer-name").value;

const message = document.getElementById("order-message");

message.innerText =
"Thank you " + name +
"! Your order has been placed successfully! 💗";

cart = [];

updateCart();

this.reset();

});


// INITIAL DISPLAY

displayProducts(products);

updateCart();

</script>

</body>
</html>
