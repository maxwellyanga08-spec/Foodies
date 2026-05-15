# Foodies
Foodies for good food
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Foodies by Max - Premium Fries, Chicken & Drinks</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }

        /* Header & Navigation */
        header {
            background: linear-gradient(135deg, #FF6B35 0%, #FF8C42 50%, #FFA500 100%);
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: white;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .nav-links a:hover {
            transform: translateY(-2px);
            text-shadow: 0 0 10px rgba(255, 255, 255, 0.8);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #FF6B35 0%, #FFD60A 100%);
            color: white;
            padding: 6rem 2rem;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 500px;
            height: 500px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: slideInDown 0.8s ease;
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            animation: slideInUp 0.8s ease;
        }

        .cta-button {
            display: inline-block;
            background: #FF006E;
            color: white;
            padding: 1rem 2.5rem;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            box-shadow: 0 4px 15px rgba(255, 0, 110, 0.4);
        }

        .cta-button:hover {
            background: #E31B6D;
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(255, 0, 110, 0.6);
        }

        /* Animations */
        @keyframes slideInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Menu Section */
        .menu {
            padding: 5rem 2rem;
            background: #f8f9fa;
        }

        .menu-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 3rem;
            color: #FF6B35;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 100px;
            height: 4px;
            background: linear-gradient(90deg, #FF6B35, #FFD60A);
            margin: 1rem auto 0;
            border-radius: 2px;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .menu-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .menu-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
        }

        .menu-card-image {
            width: 100%;
            height: 200px;
            background: linear-gradient(135deg, #FF6B35, #FFD60A);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
        }

        .menu-card-content {
            padding: 1.5rem;
        }

        .menu-card h3 {
            color: #FF6B35;
            margin-bottom: 0.5rem;
            font-size: 1.5rem;
        }

        .menu-card p {
            color: #666;
            font-size: 0.95rem;
            margin-bottom: 1rem;
        }

        .price {
            font-size: 1.3rem;
            font-weight: bold;
            color: #FF006E;
        }

        /* Features Section */
        .features {
            padding: 5rem 2rem;
            background: white;
        }

        .features-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .feature-box {
            text-align: center;
            padding: 2rem;
            border-radius: 10px;
            background: linear-gradient(135deg, rgba(255, 107, 53, 0.1), rgba(255, 212, 6, 0.1));
            transition: all 0.3s ease;
        }

        .feature-box:hover {
            transform: scale(1.05);
            background: linear-gradient(135deg, rgba(255, 107, 53, 0.2), rgba(255, 212, 6, 0.2));
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .feature-box h3 {
            color: #FF6B35;
            margin-bottom: 0.5rem;
        }

        /* Contact Section */
        .contact {
            padding: 5rem 2rem;
            background: linear-gradient(135deg, #FF6B35, #FF006E);
            color: white;
            text-align: center;
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
        }

        .contact h2 {
            font-size: 2.5rem;
            margin-bottom: 2rem;
        }

        .contact-info {
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
        }

        .contact-info p {
            margin-bottom: 1rem;
        }

        .contact-links {
            display: flex;
            justify-content: center;
            gap: 1.5rem;
            margin-top: 2rem;
            flex-wrap: wrap;
        }

        .contact-links a {
            display: inline-block;
            padding: 0.8rem 1.5rem;
            background: rgba(255, 255, 255, 0.2);
            color: white;
            text-decoration: none;
            border-radius: 25px;
            transition: all 0.3s ease;
            border: 2px solid white;
        }

        .contact-links a:hover {
            background: white;
            color: #FF6B35;
        }

        /* Footer */
        footer {
            background: #1a1a1a;
            color: white;
            text-align: center;
            padding: 2rem;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .nav-links {
                gap: 1rem;
                font-size: 0.9rem;
            }

            .section-title {
                font-size: 1.8rem;
            }

            .menu-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Modal Styles */
        .modal {
            display: none;
            position: fixed;
            z-index: 2000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            background-color: white;
            margin: 10% auto;
            padding: 2rem;
            border-radius: 15px;
            width: 90%;
            max-width: 500px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from {
                transform: translateY(50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .close {
            color: #aaa;
            float: right;
            font-size: 2rem;
            font-weight: bold;
            cursor: pointer;
            transition: color 0.3s ease;
        }

        .close:hover {
            color: #FF6B35;
        }

        .order-form {
            display: flex;
            flex-direction: column;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .order-form input,
        .order-form textarea {
            padding: 0.8rem;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-family: inherit;
            transition: border-color 0.3s ease;
        }

        .order-form input:focus,
        .order-form textarea:focus {
            outline: none;
            border-color: #FF6B35;
        }

        .order-form button {
            background: linear-gradient(135deg, #FF6B35, #FF006E);
            color: white;
            padding: 1rem;
            border: none;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .order-form button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(255, 107, 53, 0.4);
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header>
        <nav>
            <div class="logo">🍟 Foodies by Max</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#features">Why Us</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>🍟 Foodies by Max 🍗</h1>
            <p>Crispy Fries. Juicy Chicken. Refreshing Drinks. Pure Deliciousness!</p>
            <button class="cta-button" onclick="openOrderModal()">Order Now 🛒</button>
        </div>
    </section>

    <!-- Menu Section -->
    <section class="menu" id="menu">
        <div class="menu-container">
            <h2 class="section-title">Our Delicious Menu</h2>
            <div class="menu-grid">
                <!-- Fries -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🍟</div>
                    <div class="menu-card-content">
                        <h3>Premium Fries</h3>
                        <p>Golden, crispy fries fried to perfection. Served hot and fresh!</p>
                        <div class="price">$4.99</div>
                    </div>
                </div>

                <!-- BBQ Fries -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🌶️</div>
                    <div class="menu-card-content">
                        <h3>BBQ Sauce Fries</h3>
                        <p>Premium fries smothered in our signature BBQ sauce</p>
                        <div class="price">$5.99</div>
                    </div>
                </div>

                <!-- Cheesy Fries -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🧀</div>
                    <div class="menu-card-content">
                        <h3>Cheesy Fries</h3>
                        <p>Loaded with melted cheddar cheese and special toppings</p>
                        <div class="price">$6.99</div>
                    </div>
                </div>

                <!-- Spicy Fries -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🔥</div>
                    <div class="menu-card-content">
                        <h3>Spicy Fries</h3>
                        <p>Fiery fries with hot chili sauce. Not for the faint-hearted!</p>
                        <div class="price">$5.99</div>
                    </div>
                </div>

                <!-- Fried Chicken -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🍗</div>
                    <div class="menu-card-content">
                        <h3>Crispy Fried Chicken</h3>
                        <p>Perfectly seasoned chicken, crispy on the outside, juicy inside</p>
                        <div class="price">$7.99</div>
                    </div>
                </div>

                <!-- Spicy Chicken -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🌶️🍗</div>
                    <div class="menu-card-content">
                        <h3>Spicy Chicken Wings</h3>
                        <p>Tender wings with our special spicy marinade</p>
                        <div class="price">$8.99</div>
                    </div>
                </div>

                <!-- Soft Drink -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🥤</div>
                    <div class="menu-card-content">
                        <h3>Cold Soft Drinks</h3>
                        <p>Refreshing cola, lemonade, and tropical juices</p>
                        <div class="price">$2.99</div>
                    </div>
                </div>

                <!-- Milkshake -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🥛</div>
                    <div class="menu-card-content">
                        <h3>Premium Milkshakes</h3>
                        <p>Creamy vanilla, chocolate, and strawberry milkshakes</p>
                        <div class="price">$4.99</div>
                    </div>
                </div>

                <!-- Combo Deal -->
                <div class="menu-card" onclick="openOrderModal()">
                    <div class="menu-card-image">🎉</div>
                    <div class="menu-card-content">
                        <h3>Foodies Combo</h3>
                        <p>Fries + Chicken + Drink. The perfect meal!</p>
                        <div class="price">$12.99</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="features-container">
            <h2 class="section-title">Why Choose Foodies by Max?</h2>
            <div class="features-grid">
                <div class="feature-box">
                    <div class="feature-icon">⭐</div>
                    <h3>Premium Quality</h3>
                    <p>We use only the finest ingredients for every dish</p>
                </div>
                <div class="feature-box">
                    <div class="feature-icon">⚡</div>
                    <h3>Lightning Fast</h3>
                    <p>Hot, fresh food delivered quickly to your table</p>
                </div>
                <div class="feature-box">
                    <div class="feature-icon">💰</div>
                    <h3>Best Value</h3>
                    <p>Amazing prices for premium quality food</p>
                </div>
                <div class="feature-box">
                    <div class="feature-icon">👨‍🍳</div>
                    <h3>Expert Chefs</h3>
                    <p>Prepared by experienced culinary professionals</p>
                </div>
                <div class="feature-box">
                    <div class="feature-icon">❤️</div>
                    <h3>Made with Love</h3>
                    <p>Every dish is prepared with passion and care</p>
                </div>
                <div class="feature-box">
                    <div class="feature-icon">🏆</div>
                    <h3>Award Winning</h3>
                    <p>Local favorite for taste and quality</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="contact-container">
            <h2>Get in Touch</h2>
            <div class="contact-info">
                <p><strong>📍 Location:</strong> 123 Food Street, Flavor City</p>
                <p><strong>📞 Phone:</strong> +1 (555) 123-4567</p>
                <p><strong>📧 Email:</strong> hello@foodiesbymax.com</p>
                <p><strong>⏰ Hours:</strong> Monday - Sunday, 10 AM - 10 PM</p>
            </div>
            <div class="contact-links">
                <a href="tel:+15551234567">Call Us</a>
                <a href="mailto:hello@foodiesbymax.com">Email Us</a>
                <a href="#" onclick="openOrderModal(); return false;">Order Online</a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Foodies by Max. All rights reserved. Made with ❤️ and 🍟</p>
    </footer>

    <!-- Order Modal -->
    <div id="orderModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeOrderModal()">&times;</span>
            <h2 style="color: #FF6B35; margin-bottom: 1rem;">Place Your Order 🍟</h2>
            <form class="order-form" onsubmit="submitOrder(event)">
                <input type="text" placeholder="Your Name" required>
                <input type="email" placeholder="Your Email" required>
                <input type="tel" placeholder="Your Phone" required>
                <input type="text" placeholder="Delivery Address" required>
                <textarea placeholder="What would you like to order?" rows="4" required></textarea>
                <button type="submit">Place Order 🛒</button>
            </form>
        </div>
    </div>

    <script>
        // Modal Functions
        function openOrderModal() {
            document.getElementById('orderModal').style.display = 'block';
        }

        function closeOrderModal() {
            document.getElementById('orderModal').style.display = 'none';
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            const modal = document.getElementById('orderModal');
            if (event.target === modal) {
                modal.style.display = 'none';
            }
        }

        // Form submission
        function submitOrder(event) {
            event.preventDefault();
            alert('Thank you for your order! We\'ll prepare your delicious meal soon! 🎉\nCheck your email for confirmation details.');
            closeOrderModal();
            event.target.reset();
        }

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });
    </script>
</body>
</html>
