# Frontend-Web-Development

HTML

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pretty Mart | Online Shopping</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Navigation Bar -->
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

    <!-- Home Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Welcome to Pretty Mart!</h1>
            <p>Everything You Love, All in One Place.</p>
            <a href="#products" class="shop-btn">Shop Now</a>
        </div>
    </section>

    <!-- Categories -->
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

    <!-- Products -->
    <section id="products" class="products-section">
        <h2>Our Products</h2>

        <input
            type="text"
            id="search"
            placeholder="🔍 Search your favorite products..."
            oninput="searchProducts()"
        >

        <div class="product-container" id="product-container">
        </div>
    </section>

    <!-- Shopping Cart -->
    <section id="cart" class="cart-section">
        <h2>🛒 Shopping Cart</h2>

        <div id="cart-items"></div>

        <h3>Total: Rs. <span id="total-price">0</span></h3>

        <button class="checkout-btn" onclick="showCheckout()">
            Proceed to Checkout
        </button>
    </section>

    <!-- Checkout Form -->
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
                placeholder="Complete Delivery Address"
                required></textarea>

            <select id="payment" required>
                <option value="">Select Payment Method</option>
                <option value="Cash on Delivery">Cash on Delivery</option>
                <option value="Bank Transfer">Bank Transfer</option>
            </select>

            <button type="submit">Place Order</button>
        </form>

        <p id="order-message"></p>
    </section>

    <!-- Contact -->
    <section id="contact" class="contact">
        <h2>Contact Us</h2>
        <p>Email: prettymart@example.com</p>
        <p>Thank you for shopping with Pretty Mart! 💗</p>
    </section>

    <footer>
        <p>© 2026 Pretty Mart | All Rights Reserved</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>

