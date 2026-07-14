<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Customer Live Storefront & Checkout</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
        body { background: #f8fafc; color: #333; padding: 30px; }
        
        header { text-align: center; margin-bottom: 40px; }
        header h1 { color: #0f172a; margin-bottom: 5px; }
        header p { color: #64748b; }
        
        /* Two-Column Grid Layout */
        .store-container { 
            max-width: 1200px; 
            margin: 0 auto; 
            display: grid; 
            grid-template-columns: 2fr 1fr; 
            gap: 30px; 
        }

        @media (max-width: 900px) {
            .store-container { grid-template-columns: 1fr; }
        }
        
        /* Catalog Styling */
        .catalog { 
            display: grid; 
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); 
            gap: 20px; 
            align-content: start;
        }
        
        .product-card { 
            background: white; 
            border: 1px solid #e2e8f0; 
            border-radius: 8px; 
            padding: 15px; 
            text-align: center; 
            display: flex; 
            flex-direction: column; 
            justify-content: space-between; 
            box-shadow: 0 4px 6px rgba(0,0,0,0.02); 
        }
        
        .product-img { width: 100%; height: 150px; object-fit: cover; border-radius: 6px; margin-bottom: 12px; }
        .title { font-weight: 600; font-size: 1.05rem; margin-bottom: 5px; }
        .desc { font-size: 0.8rem; color: #64748b; margin-bottom: 12px; line-height: 1.4; }
        .price { font-weight: 700; font-size: 1.15rem; color: #0f172a; margin-bottom: 12px; }
        
        .buy-btn { 
            background: #2563eb; 
            color: white; 
            border: none; 
            padding: 8px 12px; 
            border-radius: 6px; 
            font-weight: 600; 
            cursor: pointer; 
            width: 100%;
            transition: background 0.2s;
        }
        .buy-btn:hover { background: #1d4ed8; }
        .empty-msg { text-align: center; color: #94a3b8; grid-column: 1 / -1; padding: 40px; font-size: 1.1rem; }

        /* Sidebar Cart & Checkout Form */
        .sidebar {
            background: white;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.02);
            height: fit-content;
        }

        .sidebar h2 { font-size: 1.3rem; margin-bottom: 15px; border-bottom: 2px solid #f1f5f9; padding-bottom: 8px; }

        .cart-items { list-style: none; margin-bottom: 15px; max-height: 180px; overflow-y: auto; }
        .cart-item { display: flex; justify-content: space-between; padding: 8px 0; font-size: 0.9rem; border-bottom: 1px dashed #f1f5f9; }
        
        .cart-total { display: flex; justify-content: space-between; font-size: 1.1rem; font-weight: 700; margin-bottom: 20px; padding-top: 10px; border-top: 2px solid #f1f5f9; }

        /* Checkout Form Fields */
        .checkout-form {
            display: none; /* Hidden until items are in the cart */
            border-top: 2px solid #f1f5f9;
            padding-top: 15px;
        }

        .checkout-form h3 { font-size: 1rem; margin-bottom: 12px; color: #475569; }

        .form-group { display: flex; flex-direction: column; margin-bottom: 12px; }
        .form-group label { font-size: 0.8rem; font-weight: 600; margin-bottom: 4px; color: #475569; }
        .form-group input, .form-group textarea, .form-group select {
            padding: 8px 10px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            font-size: 0.9rem;
            width: 100%;
        }
        .form-group textarea { resize: none; height: 60px; }

        .order-btn {
            background: #16a34a;
            color: white;
            border: none;
            padding: 12px;
            width: 100%;
            border-radius: 6px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: background 0.2s;
            margin-top: 5px;
        }
        .order-btn:hover { background: #15803d; }
    </style>
</head>
<body>

    <header>
        <h1>Gymzyn Motor Parts</h1>
        <p>Browse our catalog, add items to your cart, and check out with Cash on Delivery</p>
    </header>

    <div class="store-container">
        <!-- Left Column: Product Grid -->
        <main class="catalog" id="storeCatalog"></main>

        <!-- Right Column: Shopping Cart & Address Form -->
        <aside class="sidebar">
            <h2>Your Shopping Cart 🛒</h2>
            <ul id="cartItemsList" class="cart-items">
                <p style="color: #94a3b8; text-align: center; padding: 20px 0;">Your cart is empty</p>
            </ul>
            
            <div class="cart-total">
                <span>Total:</span>
                <span id="cartTotalPrice">₱0.00</span>
            </div>

            <!-- Checkout form, revealed when cart has items -->
            <form id="checkoutForm" class="checkout-form" onsubmit="processCheckout(event)">
                <h3>Delivery & Payment Details</h3>
                
                <div class="form-group">
                    <label for="clientName">Full Name:</label>
                    <input type="text" id="clientName" placeholder="John Doe" required>
                </div>

                <div class="form-group">
                    <label for="clientAddress">Delivery Address:</label>
                    <textarea id="clientAddress" placeholder="Enter your complete home/shipping address..." required></textarea>
                </div>

<div class="form-group">
    <label for="paymentMethod">Payment Method:</label>
    <select id="paymentMethod" onchange="togglePaymentInstructions()" required>
        <option value="Cash on Delivery">Cash on Delivery (COD)</option>
        <option value="GCash">GCash / Maya (e-Wallet)</option>
        <option value="Bank Transfer">Bank Transfer (BDO / BPI)</option>
    </select>
</div>

<!-- This new container will show up ONLY when digital payment is selected -->
<div id="paymentInstructions" style="display: none; background: #f1f5f9; padding: 12px; border-radius: 6px; margin-bottom: 12px; font-size: 0.85rem; border-left: 4px solid #2563eb;">
    <p id="instructionText"></p>
</div>

    <script>
        let cart = [];

        // 1. Load store inventory saved by Admin
        function loadStorefront() {
            const catalogContainer = document.getElementById('storeCatalog');
            catalogContainer.innerHTML = "";

            let products = JSON.parse(localStorage.getItem('store_inventory')) || [];

            if(products.length === 0) {
                catalogContainer.innerHTML = "<p class='empty-msg'>The store is currently empty. Go to the Admin Panel to upload items!</p>";
                return;
            }

            products.forEach(item => {
                const card = document.createElement('div');
                card.className = 'product-card';
                card.innerHTML = `
                    <div>
                        <img src="${item.image}" class="product-img">
                        <div class="title">${item.name}</div>
                        <div class="desc">${item.desc}</div>
                    </div>
                    <div>
                        <div class="price">₱${item.price}</div>
                        <button class="buy-btn" onclick="addToCart('${item.name.replace(/'/g, "\\'")}', ${item.price})">Add to Cart</button>
                    </div>
                `;
                catalogContainer.appendChild(card);
            });
        }

        // 2. Add to Cart function
        function addToCart(name, price) {
            let existingItem = cart.find(item => item.name === name);
            if (existingItem) {
                existingItem.quantity += 1;
            } else {
                cart.push({ name: name, price: price, quantity: 1 });
            }
            updateCartUI();
        }

        // 3. Update Cart display and reveal Checkout Form if items exist
        function updateCartUI() {
            const cartList = document.getElementById('cartItemsList');
            const totalDisplay = document.getElementById('cartTotalPrice');
            const form = document.getElementById('checkoutForm');
            cartList.innerHTML = "";
            let total = 0;

            if (cart.length === 0) {
                cartList.innerHTML = '<p style="color: #94a3b8; text-align: center; padding: 20px 0;">Your cart is empty</p>';
                totalDisplay.textContent = "₱0.00";
                form.style.display = "none"; // Hide form if cart is empty
                return;
            }

            // Show checkout form when items exist in the cart
            form.style.display = "block";

            cart.forEach(item => {
                const itemTotal = item.price * item.quantity;
                total += itemTotal;
                const li = document.createElement('li');
                li.className = 'cart-item';
                li.innerHTML = `<span>${item.name} (x${item.quantity})</span><span>₱${itemTotal.toFixed(2)}</span>`;
                cartList.appendChild(li);
            });
            totalDisplay.textContent = `₱${total.toFixed(2)}`;
        }

        // 4. Handle Checkout Submission
        function processCheckout(event) {
            event.preventDefault(); // Stop page from refreshing

            const customerName = document.getElementById('clientName').value;
            const customerAddress = document.getElementById('clientAddress').value;
            const paymentType = document.getElementById('paymentMethod').value;
            const finalAmount = document.getElementById('cartTotalPrice').textContent;

            // Generate an order summary list for the receipt alert
            let itemsSummary = cart.map(item => `- ${item.name} (x${item.quantity})`).join('\n');

            // Simulate sending order to the database
            const newOrder = {
                id: "ORD-" + Math.floor(100000 + Math.random() * 900000),
                customer: customerName,
                address: customerAddress,
                payment: paymentType,
                items: cart,
                total: finalAmount,
                date: new Date().toLocaleString()
            };

            // Save order in localStorage so the Admin panel can retrieve it if necessary
            let pendingOrders = JSON.parse(localStorage.getItem('store_orders')) || [];
            pendingOrders.push(newOrder);
            localStorage.setItem('store_orders', JSON.stringify(pendingOrders));

            // Show professional checkout confirmation receipt to client
            alert(
                `🎉 ORDER PLACED SUCCESSFULLY! 🎉\n\n` +
                `Order ID: ${newOrder.id}\n` +
                `Customer: ${customerName}\n` +
                `Shipping Address: ${customerAddress}\n` +
                `Payment Method: ${paymentType}\n\n` +
                `Items Ordered:\n${itemsSummary}\n\n` +
                `Total Amount to Pay on Delivery: ${finalAmount}\n\n` +
                `Thank you for shopping with us!`
            );

            // Clear the cart and reset form input fields
            cart = [];
            updateCartUI();
            document.getElementById('checkoutForm').reset();
        }

        // Initialize storefront catalog on load
        window.onload = loadStorefront;
        
        // Listen to active catalog updates from admin tab
        window.addEventListener('storage', loadStorefront);
    </script>
<button id="checkout-button">Buy Now</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
  var stripe = Stripe('your_publishable_key_here');
  var checkoutButton = document.getElementById('checkout-button');

  checkoutButton.addEventListener('click', function () {
    stripe.redirectToCheckout({
      lineItems: [{price: 'price_ID_here', quantity: 1}],
      mode: 'payment',
      successUrl: 'https://yourwebsite.com/success',
      cancelUrl: 'https://yourwebsite.com/cancel',
    });
  });
</script>
</body>
</html>
