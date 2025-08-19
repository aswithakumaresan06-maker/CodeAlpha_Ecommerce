# CodeAlpha_Ecommerce
# CodeAlpha_Ecommerce
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ShopEasy - Mini E-commerce</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Custom styles */
        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }
        .cart-item-enter {
            opacity: 0;
            transform: translateX(-20px);
        }
        .cart-item-enter-active {
            opacity: 1;
            transform: translateX(0);
            transition: all 300ms ease-in;
        }
        .cart-item-exit {
            opacity: 1;
        }
        .cart-item-exit-active {
            opacity: 0;
            transform: translateX(20px);
            transition: all 300ms ease-out;
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Navigation -->
    <nav class="gradient-bg text-white shadow-lg">
        <div class="container mx-auto px-4 py-3">
            <div class="flex justify-between items-center">
                <div class="flex items-center space-x-4">
                    <a href="#" class="flex items-center">
                        <i class="fas fa-shopping-bag text-2xl mr-2"></i>
                        <span class="font-bold text-xl">ShopEasy</span>
                    </a>
                </div>
                <div class="hidden md:flex items-center space-x-6">
                    <a href="#" class="hover:text-gray-200" onclick="showHome()">Home</a>
                    <a href="#" class="hover:text-gray-200" onclick="showProducts()">Products</a>
                    <a href="#" class="hover:text-gray-200" onclick="showCart()">
                        <i class="fas fa-shopping-cart"></i>
                        <span id="cart-count" class="ml-1">0</span>
                    </a>
                    <div id="auth-buttons">
                        <button onclick="showLogin()" class="bg-white text-purple-700 px-4 py-1 rounded-full hover:bg-gray-100">Login</button>
                        <button onclick="showRegister()" class="ml-2 border border-white px-4 py-1 rounded-full hover:bg-white hover:text-purple-700">Register</button>
                    </div>
                    <div id="user-menu" class="hidden">
                        <div class="relative">
                            <button id="user-dropdown-btn" class="flex items-center focus:outline-none">
                                <span id="username-display" class="mr-1"></span>
                                <i class="fas fa-chevron-down text-sm"></i>
                            </button>
                            <div id="user-dropdown" class="hidden absolute right-0 mt-2 w-48 bg-white rounded-md shadow-lg py-1 z-50">
                                <a href="#" class="block px-4 py-2 text-gray-800 hover:bg-purple-100" onclick="showOrders()">My Orders</a>
                                <a href="#" class="block px-4 py-2 text-gray-800 hover:bg-purple-100" onclick="logout()">Logout</a>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="md:hidden">
                    <button id="mobile-menu-button" class="text-white focus:outline-none">
                        <i class="fas fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile menu -->
        <div id="mobile-menu" class="hidden md:hidden gradient-bg pb-4 px-4">
            <a href="#" class="block py-2 hover:text-gray-200" onclick="showHome()">Home</a>
            <a href="#" class="block py-2 hover:text-gray-200" onclick="showProducts()">Products</a>
            <a href="#" class="block py-2 hover:text-gray-200" onclick="showCart()">
                <i class="fas fa-shopping-cart"></i>
                <span id="mobile-cart-count" class="ml-1">0</span>
            </a>
            <div id="mobile-auth-buttons" class="mt-2">
                <button onclick="showLogin()" class="bg-white text-purple-700 px-4 py-1 rounded-full hover:bg-gray-100 w-full mb-2">Login</button>
                <button onclick="showRegister()" class="border border-white px-4 py-1 rounded-full hover:bg-white hover:text-purple-700 w-full">Register</button>
            </div>
            <div id="mobile-user-menu" class="hidden mt-2">
                <a href="#" class="block py-2 hover:text-gray-200" onclick="showOrders()">My Orders</a>
                <a href="#" class="block py-2 hover:text-gray-200" onclick="logout()">Logout</a>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="container mx-auto px-4 py-8">
        <!-- Home Page -->
        <div id="home-page">
            <div class="gradient-bg rounded-xl p-8 text-white mb-8">
                <h1 class="text-4xl font-bold mb-4">Welcome to ShopEasy</h1>
                <p class="text-xl mb-6">Discover amazing products at unbeatable prices</p>
                <button onclick="showProducts()" class="bg-white text-purple-700 px-6 py-2 rounded-full hover:bg-gray-100 font-medium">Shop Now</button>
            </div>
            
            <h2 class="text-2xl font-bold mb-6">Featured Products</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6" id="featured-products">
                <!-- Featured products will be loaded here -->
            </div>
        </div>

        <!-- Products Page -->
        <div id="products-page" class="hidden">
            <div class="flex justify-between items-center mb-8">
                <h2 class="text-2xl font-bold">All Products</h2>
                <div class="relative">
                    <select id="category-filter" class="block appearance-none bg-white border border-gray-300 text-gray-700 py-2 px-4 pr-8 rounded leading-tight focus:outline-none focus:border-purple-500">
                        <option value="all">All Categories</option>
                        <option value="electronics">Electronics</option>
                        <option value="clothing">Clothing</option>
                        <option value="home">Home & Kitchen</option>
                        <option value="books">Books</option>
                    </select>
                    <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-2 text-gray-700">
                        <i class="fas fa-chevron-down"></i>
                    </div>
                </div>
            </div>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6" id="all-products">
                <!-- All products will be loaded here -->
            </div>
        </div>

        <!-- Product Detail Page -->
        <div id="product-detail-page" class="hidden">
            <button onclick="showProducts()" class="mb-4 text-purple-600 hover:text-purple-800 flex items-center">
                <i class="fas fa-arrow-left mr-2"></i> Back to Products
            </button>
            
            <div class="bg-white rounded-lg shadow-md overflow-hidden">
                <div class="md:flex">
                    <div class="md:w-1/2 p-6">
                        <img id="product-detail-image" src="" alt="Product Image" class="w-full h-auto rounded-lg">
                    </div>
                    <div class="md:w-1/2 p-6">
                        <h2 id="product-detail-name" class="text-2xl font-bold mb-2"></h2>
                        <div class="flex items-center mb-4">
                            <div class="flex text-yellow-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                            <span class="text-gray-600 ml-2">(24 reviews)</span>
                        </div>
                        <p id="product-detail-price" class="text-3xl font-bold text-purple-600 mb-4"></p>
                        <p id="product-detail-description" class="text-gray-700 mb-6"></p>
                        
                        <div class="flex items-center mb-6">
                            <span class="text-gray-700 mr-4">Quantity:</span>
                            <div class="flex items-center">
                                <button onclick="decrementQuantity()" class="bg-gray-200 px-3 py-1 rounded-l hover:bg-gray-300">
                                    <i class="fas fa-minus"></i>
                                </button>
                                <span id="product-quantity" class="bg-gray-100 px-4 py-1">1</span>
                                <button onclick="incrementQuantity()" class="bg-gray-200 px-3 py-1 rounded-r hover:bg-gray-300">
                                    <i class="fas fa-plus"></i>
                                </button>
                            </div>
                        </div>
                        
                        <button onclick="addToCartFromDetail()" class="gradient-bg text-white px-6 py-3 rounded-full hover:opacity-90 font-medium w-full md:w-auto">
                            <i class="fas fa-shopping-cart mr-2"></i> Add to Cart
                        </button>
                    </div>
                </div>
            </div>
            
            <div class="mt-8 bg-white rounded-lg shadow-md p-6">
                <h3 class="text-xl font-bold mb-4">Product Details</h3>
                <div id="product-detail-specs" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <!-- Product specs will be loaded here -->
                </div>
            </div>
        </div>

        <!-- Cart Page -->
        <div id="cart-page" class="hidden">
            <h2 class="text-2xl font-bold mb-6">Your Shopping Cart</h2>
            
            <div class="flex flex-col md:flex-row gap-6">
                <div class="md:w-2/3">
                    <div class="bg-white rounded-lg shadow-md overflow-hidden">
                        <div id="cart-items" class="divide-y divide-gray-200">
                            <!-- Cart items will be loaded here -->
                            <div id="empty-cart-message" class="p-8 text-center">
                                <i class="fas fa-shopping-cart text-4xl text-gray-300 mb-4"></i>
                                <p class="text-gray-500">Your cart is empty</p>
                                <button onclick="showProducts()" class="mt-4 gradient-bg text-white px-6 py-2 rounded-full hover:opacity-90">Start Shopping</button>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="md:w-1/3">
                    <div class="bg-white rounded-lg shadow-md p-6">
                        <h3 class="text-xl font-bold mb-4">Order Summary</h3>
                        <div class="flex justify-between mb-2">
                            <span class="text-gray-600">Subtotal</span>
                            <span id="cart-subtotal">$0.00</span>
                        </div>
                        <div class="flex justify-between mb-2">
                            <span class="text-gray-600">Shipping</span>
                            <span id="cart-shipping">$5.00</span>
                        </div>
                        <div class="flex justify-between mb-4">
                            <span class="text-gray-600">Tax</span>
                            <span id="cart-tax">$0.00</span>
                        </div>
                        <div class="border-t border-gray-200 pt-4 mb-4">
                            <div class="flex justify-between font-bold text-lg">
                                <span>Total</span>
                                <span id="cart-total">$5.00</span>
                            </div>
                        </div>
                        <button onclick="checkout()" id="checkout-btn" class="gradient-bg text-white px-6 py-3 rounded-full hover:opacity-90 font-medium w-full disabled:opacity-50" disabled>
                            Proceed to Checkout
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Checkout Page -->
        <div id="checkout-page" class="hidden">
            <h2 class="text-2xl font-bold mb-6">Checkout</h2>
            
            <div class="flex flex-col md:flex-row gap-6">
                <div class="md:w-2/3">
                    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                        <h3 class="text-xl font-bold mb-4">Shipping Information</h3>
                        <form id="shipping-form">
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                                <div>
                                    <label class="block text-gray-700 mb-2" for="first-name">First Name</label>
                                    <input type="text" id="first-name" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                                </div>
                                <div>
                                    <label class="block text-gray-700 mb-2" for="last-name">Last Name</label>
                                    <input type="text" id="last-name" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                                </div>
                            </div>
                            <div class="mb-4">
                                <label class="block text-gray-700 mb-2" for="address">Address</label>
                                <input type="text" id="address" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                            </div>
                            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
                                <div>
                                    <label class="block text-gray-700 mb-2" for="city">City</label>
                                    <input type="text" id="city" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                                </div>
                                <div>
                                    <label class="block text-gray-700 mb-2" for="state">State</label>
                                    <input type="text" id="state" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                                </div>
                                <div>
                                    <label class="block text-gray-700 mb-2" for="zip">ZIP Code</label>
                                    <input type="text" id="zip" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                                </div>
                            </div>
                            <div class="mb-4">
                                <label class="block text-gray-700 mb-2" for="phone">Phone Number</label>
                                <input type="tel" id="phone" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                            </div>
                        </form>
                    </div>
                    
                    <div class="bg-white rounded-lg shadow-md p-6">
                        <h3 class="text-xl font-bold mb-4">Payment Method</h3>
                        <form id="payment-form">
                            <div class="mb-4">
                                <div class="flex items-center mb-2">
                                    <input type="radio" id="credit-card" name="payment" value="credit-card" checked class="mr-2">
                                    <label for="credit-card" class="text-gray-700">Credit Card</label>
                                </div>
                                <div class="flex items-center mb-2">
                                    <input type="radio" id="paypal" name="payment" value="paypal" class="mr-2">
                                    <label for="paypal" class="text-gray-700">PayPal</label>
                                </div>
                                <div class="flex items-center">
                                    <input type="radio" id="bank-transfer" name="payment" value="bank-transfer" class="mr-2">
                                    <label for="bank-transfer" class="text-gray-700">Bank Transfer</label>
                                </div>
                            </div>
                            
                            <div id="credit-card-form">
                                <div class="mb-4">
                                    <label class="block text-gray-700 mb-2" for="card-number">Card Number</label>
                                    <input type="text" id="card-number" placeholder="1234 5678 9012 3456" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500">
                                </div>
                                <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                                    <div>
                                        <label class="block text-gray-700 mb-2" for="expiry-date">Expiry Date</label>
                                        <input type="text" id="expiry-date" placeholder="MM/YY" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500">
                                    </div>
                                    <div>
                                        <label class="block text-gray-700 mb-2" for="cvv">CVV</label>
                                        <input type="text" id="cvv" placeholder="123" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500">
                                    </div>
                                </div>
                                <div class="mb-4">
                                    <label class="block text-gray-700 mb-2" for="card-name">Name on Card</label>
                                    <input type="text" id="card-name" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500">
                                </div>
                            </div>
                        </form>
                    </div>
                </div>
                
                <div class="md:w-1/3">
                    <div class="bg-white rounded-lg shadow-md p-6 sticky top-4">
                        <h3 class="text-xl font-bold mb-4">Order Summary</h3>
                        <div id="checkout-items" class="mb-4">
                            <!-- Checkout items will be loaded here -->
                        </div>
                        <div class="border-t border-gray-200 pt-4">
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-600">Subtotal</span>
                                <span id="checkout-subtotal">$0.00</span>
                            </div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-600">Shipping</span>
                                <span id="checkout-shipping">$5.00</span>
                            </div>
                            <div class="flex justify-between mb-4">
                                <span class="text-gray-600">Tax</span>
                                <span id="checkout-tax">$0.00</span>
                            </div>
                            <div class="border-t border-gray-200 pt-4">
                                <div class="flex justify-between font-bold text-lg">
                                    <span>Total</span>
                                    <span id="checkout-total">$5.00</span>
                                </div>
                            </div>
                        </div>
                        <button onclick="placeOrder()" class="gradient-bg text-white px-6 py-3 rounded-full hover:opacity-90 font-medium w-full mt-6">
                            Place Order
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Order Confirmation Page -->
        <div id="order-confirmation-page" class="hidden">
            <div class="bg-white rounded-lg shadow-md p-8 text-center max-w-2xl mx-auto">
                <div class="text-green-500 text-6xl mb-4">
                    <i class="fas fa-check-circle"></i>
                </div>
                <h2 class="text-3xl font-bold mb-4">Order Confirmed!</h2>
                <p class="text-gray-600 mb-6">Thank you for your purchase. Your order has been placed successfully.</p>
                <div class="bg-gray-50 rounded-lg p-6 mb-6 text-left">
                    <div class="flex justify-between mb-2">
                        <span class="text-gray-600">Order Number:</span>
                        <span id="order-number" class="font-medium"></span>
                    </div>
                    <div class="flex justify-between mb-2">
                        <span class="text-gray-600">Date:</span>
                        <span id="order-date" class="font-medium"></span>
                    </div>
                    <div class="flex justify-between">
                        <span class="text-gray-600">Total:</span>
                        <span id="order-total" class="font-bold"></span>
                    </div>
                </div>
                <p class="text-gray-600 mb-6">A confirmation email has been sent to your registered email address.</p>
                <div class="flex flex-col sm:flex-row justify-center gap-4">
                    <button onclick="showOrders()" class="gradient-bg text-white px-6 py-3 rounded-full hover:opacity-90 font-medium">
                        View Order Details
                    </button>
                    <button onclick="showProducts()" class="border border-purple-600 text-purple-600 px-6 py-3 rounded-full hover:bg-purple-50 font-medium">
                        Continue Shopping
                    </button>
                </div>
            </div>
        </div>

        <!-- My Orders Page -->
        <div id="orders-page" class="hidden">
            <h2 class="text-2xl font-bold mb-6">My Orders</h2>
            
            <div id="orders-list">
                <!-- Orders will be loaded here -->
                <div class="bg-white rounded-lg shadow-md p-8 text-center">
                    <i class="fas fa-box-open text-4xl text-gray-300 mb-4"></i>
                    <p class="text-gray-500 mb-4">You haven't placed any orders yet.</p>
                    <button onclick="showProducts()" class="gradient-bg text-white px-6 py-2 rounded-full hover:opacity-90">Start Shopping</button>
                </div>
            </div>
        </div>

        <!-- Order Detail Page -->
        <div id="order-detail-page" class="hidden">
            <button onclick="showOrders()" class="mb-4 text-purple-600 hover:text-purple-800 flex items-center">
                <i class="fas fa-arrow-left mr-2"></i> Back to Orders
            </button>
            
            <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                <div class="flex justify-between items-center mb-4">
                    <h2 class="text-xl font-bold">Order #<span id="order-detail-number"></span></h2>
                    <span id="order-detail-status" class="px-3 py-1 rounded-full text-sm font-medium"></span>
                </div>
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                    <div>
                        <h3 class="font-bold mb-2">Shipping Address</h3>
                        <div id="order-detail-shipping" class="text-gray-700"></div>
                    </div>
                    <div>
                        <h3 class="font-bold mb-2">Payment Method</h3>
                        <div id="order-detail-payment" class="text-gray-700"></div>
                    </div>
                </div>
                
                <div class="border-t border-gray-200 pt-4">
                    <div class="flex justify-between mb-2">
                        <span class="text-gray-600">Order Date:</span>
                        <span id="order-detail-date" class="font-medium"></span>
                    </div>
                    <div class="flex justify-between">
                        <span class="text-gray-600">Delivery Date:</span>
                        <span id="order-detail-delivery" class="font-medium">Estimated 3-5 business days</span>
                    </div>
                </div>
            </div>
            
            <div class="bg-white rounded-lg shadow-md overflow-hidden">
                <div id="order-detail-items" class="divide-y divide-gray-200">
                    <!-- Order items will be loaded here -->
                </div>
                
                <div class="p-6">
                    <div class="flex justify-between mb-2">
                        <span class="text-gray-600">Subtotal</span>
                        <span id="order-detail-subtotal"></span>
                    </div>
                    <div class="flex justify-between mb-2">
                        <span class="text-gray-600">Shipping</span>
                        <span id="order-detail-shipping-fee"></span>
                    </div>
                    <div class="flex justify-between mb-4">
                        <span class="text-gray-600">Tax</span>
                        <span id="order-detail-tax"></span>
                    </div>
                    <div class="border-t border-gray-200 pt-4">
                        <div class="flex justify-between font-bold text-lg">
                            <span>Total</span>
                            <span id="order-detail-total"></span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Login Modal -->
        <div id="login-modal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
            <div class="bg-white rounded-lg shadow-xl w-full max-w-md">
                <div class="p-6">
                    <div class="flex justify-between items-center mb-4">
                        <h3 class="text-2xl font-bold">Login</h3>
                        <button onclick="hideLogin()" class="text-gray-500 hover:text-gray-700">
                            <i class="fas fa-times"></i>
                        </button>
                    </div>
                    <form id="login-form">
                        <div class="mb-4">
                            <label class="block text-gray-700 mb-2" for="login-email">Email</label>
                            <input type="email" id="login-email" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                        </div>
                        <div class="mb-6">
                            <label class="block text-gray-700 mb-2" for="login-password">Password</label>
                            <input type="password" id="login-password" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                        </div>
                        <button type="submit" class="gradient-bg text-white px-6 py-2 rounded-full hover:opacity-90 font-medium w-full mb-4">
                            Login
                        </button>
                        <div class="text-center">
                            <p class="text-gray-600">Don't have an account? <button onclick="showRegister()" class="text-purple-600 hover:text-purple-800">Register</button></p>
                        </div>
                    </form>
                </div>
            </div>
        </div>

        <!-- Register Modal -->
        <div id="register-modal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 hidden">
            <div class="bg-white rounded-lg shadow-xl w-full max-w-md">
                <div class="p-6">
                    <div class="flex justify-between items-center mb-4">
                        <h3 class="text-2xl font-bold">Register</h3>
                        <button onclick="hideRegister()" class="text-gray-500 hover:text-gray-700">
                            <i class="fas fa-times"></i>
                        </button>
                    </div>
                    <form id="register-form">
                        <div class="mb-4">
                            <label class="block text-gray-700 mb-2" for="register-name">Full Name</label>
                            <input type="text" id="register-name" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                        </div>
                        <div class="mb-4">
                            <label class="block text-gray-700 mb-2" for="register-email">Email</label>
                            <input type="email" id="register-email" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                        </div>
                        <div class="mb-4">
                            <label class="block text-gray-700 mb-2" for="register-password">Password</label>
                            <input type="password" id="register-password" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                        </div>
                        <div class="mb-6">
                            <label class="block text-gray-700 mb-2" for="register-confirm">Confirm Password</label>
                            <input type="password" id="register-confirm" class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:border-purple-500" required>
                        </div>
                        <button type="submit" class="gradient-bg text-white px-6 py-2 rounded-full hover:opacity-90 font-medium w-full mb-4">
                            Register
                        </button>
                        <div class="text-center">
                            <p class="text-gray-600">Already have an account? <button onclick="showLogin()" class="text-purple-600 hover:text-purple-800">Login</button></p>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <h3 class="text-xl font-bold mb-4">ShopEasy</h3>
                    <p class="text-gray-400">Your one-stop shop for all your needs. Quality products at affordable prices.</p>
                </div>
                <div>
                    <h4 class="font-bold mb-4">Quick Links</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-400 hover:text-white" onclick="showHome()">Home</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white" onclick="showProducts()">Products</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white" onclick="showCart()">Cart</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-bold mb-4">Customer Service</h4>
                    <ul class="space-y-2">
                        <li><a href="#" class="text-gray-400 hover:text-white">Contact Us</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white">FAQs</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white">Shipping Policy</a></li>
                        <li><a href="#" class="text-gray-400 hover:text-white">Returns & Refunds</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-bold mb-4">Connect With Us</h4>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-pinterest"></i></a>
                    </div>
                    <p class="text-gray-400 mt-4">Subscribe to our newsletter</p>
                    <div class="flex mt-2">
                        <input type="email" placeholder="Your email" class="px-4 py-2 rounded-l-lg focus:outline-none text-gray-800 w-full">
                        <button class="gradient-bg px-4 py-2 rounded-r-lg hover:opacity-90">
                            <i class="fas fa-paper-plane"></i>
                        </button>
                    </div>
                </div>
            </div>
            <div class="border-t border-gray-700 mt-8 pt-6 text-center text-gray-400">
                <p>&copy; 2023 ShopEasy. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Sample product data
        const products = [
            {
                id: 1,
                name: "Wireless Bluetooth Headphones",
                price: 89.99,
                image: "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8M3x8aGVhZHBob25lc3xlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
                category: "electronics",
                description: "High-quality wireless headphones with noise cancellation and 30-hour battery life.",
                specs: [
                    { name: "Brand", value: "SoundMaster" },
                    { name: "Color", value: "Black" },
                    { name: "Battery Life", value: "30 hours" },
                    { name: "Bluetooth Version", value: "5.0" },
                    { name: "Noise Cancellation", value: "Yes" },
                    { name: "Weight", value: "250g" }
                ]
            },
            {
                id: 2,
                name: "Smartphone 128GB",
                price: 699.99,
                image: "https://images.unsplash.com/photo-1592899677977-9c10ca588bbd?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8c21hcnRwaG9uZXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
                category: "electronics",
                description: "Latest smartphone with 6.5\" AMOLED display, triple camera setup and 128GB storage.",
                specs: [
                    { name: "Brand", value: "TechGiant" },
                    { name: "Color", value: "Midnight Blue" },
                    { name: "Screen Size", value: "6.5 inches" },
                    { name: "Storage", value: "128GB" },
                    { name: "RAM", value: "8GB" },
                    { name: "Camera", value: "48MP + 12MP + 5MP" }
                ]
            },
            {
                id: 3,
                name: "Men's Casual T-Shirt",
                price: 24.99,
                image: "https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTB8fHQlMjBzaGlydHxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
                category: "clothing",
                description: "Comfortable cotton t-shirt perfect for casual wear. Available in multiple colors.",
                specs: [
                    { name: "Brand", value: "FashionWear" },
                    { name: "Color", value: "White" },
                    { name: "Material", value: "100% Cotton" },
                    { name: "Fit", value: "Regular" },
                    { name: "Sleeve Length", value: "Short" },
                    { name: "Care Instructions", value: "Machine wash" }
                ]
            },
            {
                id: 4,
                name: "Stainless Steel Water Bottle",
                price: 19.99,
                image: "https://images.unsplash.com/photo-1602143407151-7111541de5e8?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTB8fHdhdGVyJTIwYm90dGxlfGVufDB8fDB8fHww&auto=format&fit=crop&w=500&q=60",
                category: "home",
                description: "Insulated stainless steel water bottle that keeps drinks cold for 24 hours and hot for 12 hours.",
                specs: [
                    { name: "Brand", value: "HydroFlask" },
                    { name: "Color", value: "Silver" },
                    { name: "Capacity", value: "750ml" },
                    { name: "Material", value: "Stainless Steel" },
                    { name: "Insulation", value: "Double-walled" },
                    { name: "Lid Type", value: "Screw-on" }
                ]
            },
            {
                id: 5,
                name: "Bestselling Novel",
                price: 14.99,
                image: "https://images.unsplash.com/photo-1544947950-fa07a98d237f?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8OHx8Ym9va3xlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
                category: "books",
                description: "Award-winning novel by a renowned author. Hardcover edition with 350 pages.",
                specs: [
                    { name: "Author", value: "Jane Doe" },
                    { name: "Publisher", value: "BookHouse" },
                    { name: "Pages", value: "350" },
                    { name: "Language", value: "English" },
                    { name: "ISBN", value: "978-1234567890" },
                    { name: "Dimensions", value: "6 x 9 inches" }
                ]
            },
            {
                id: 6,
                name: "Wireless Charging Pad",
                price: 29.99,
                image: "https://images.unsplash.com/photo-1583394838336-acd977736f90?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTB8fHdpcmVsZXNzJTIwY2hhcmdlcnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
                category: "electronics",
                description: "Fast wireless charging pad compatible with all Qi-enabled devices.",
                specs: [
                    { name: "Brand", value: "PowerUp" },
                    { name: "Color", value: "White" },
                    { name: "Output", value: "10W" },
                    { name: "Compatibility", value: "Qi-enabled devices" },
                    { name: "Cable Length", value: "1.5m" },
                    { name: "LED Indicator", value: "Yes" }
                ]
            },
            {
                id: 7,
                name: "Women's Running Shoes",
                price: 79.99,
                image: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8c2hvZXN8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
                category: "clothing",
                description: "Lightweight running shoes with cushioned soles for maximum comfort.",
                specs: [
                    { name: "Brand", value: "RunFast" },
                    { name: "Color", value: "Pink/White" },
                    { name: "Material", value: "Mesh/Synthetic" },
                    { name: "Sole", value: "Rubber" },
                    { name: "Closure", value: "Lace-up" },
                    { name: "Weight", value: "280g" }
                ]
            },
            {
                id: 8,
                name: "Non-Stick Frying Pan",
                price: 39.99,
                image: "https://images.unsplash.com/photo-1582510005455-32dd5de07bbf?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTF8fGZyeWluZyUyMHBhbnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
                category: "home",
                description: "Premium non-stick frying pan with durable coating and comfortable handle.",
                specs: [
                    { name: "Brand", value: "CookWell" },
                    { name: "Color", value: "Black" },
                    { name: "Diameter", value: "28cm" },
                    { name: "Material", value: "Aluminum with ceramic coating" },
                    { name: "Handle", value: "Heat-resistant" },
                    { name: "Dishwasher Safe", value: "Yes" }
                ]
            }
        ];

        // Sample users data (in a real app, this would be server-side)
        let users = [
            { id: 1, name: "John Doe", email: "john@example.com", password: "password123" }
        ];

        // Current user and cart
        let currentUser = null;
        let cart = [];
        let orders = [];

        // DOM elements
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        const userDropdownBtn = document.getElementById('user-dropdown-btn');
        const userDropdown = document.getElementById('user-dropdown');
        const authButtons = document.getElementById('auth-buttons');
        const userMenu = document.getElementById('user-menu');
        const mobileAuthButtons = document.getElementById('mobile-auth-buttons');
        const mobileUserMenu = document.getElementById('mobile-user-menu');
        const usernameDisplay = document.getElementById('username-display');
        const cartCount = document.getElementById('cart-count');
        const mobileCartCount = document.getElementById('mobile-cart-count');
        const categoryFilter = document.getElementById('category-filter');

        // Page elements
        const homePage = document.getElementById('home-page');
        const productsPage = document.getElementById('products-page');
        const productDetailPage = document.getElementById('product-detail-page');
        const cartPage = document.getElementById('cart-page');
        const checkoutPage = document.getElementById('checkout-page');
        const orderConfirmationPage = document.getElementById('order-confirmation-page');
        const ordersPage = document.getElementById('orders-page');
        const orderDetailPage = document.getElementById('order-detail-page');
        const loginModal = document.getElementById('login-modal');
        const registerModal = document.getElementById('register-modal');

        // Product elements
        const featuredProductsContainer = document.getElementById('featured-products');
        const allProductsContainer = document.getElementById('all-products');
        const productDetailImage = document.getElementById('product-detail-image');
        const productDetailName = document.getElementById('product-detail-name');
        const productDetailPrice = document.getElementById('product-detail-price');
        const productDetailDescription = document.getElementById('product-detail-description');
        const productDetailSpecs = document.getElementById('product-detail-specs');
        const productQuantity = document.getElementById('product-quantity');

        // Cart elements
        const cartItemsContainer = document.getElementById('cart-items');
        const emptyCartMessage = document.getElementById('empty-cart-message');
        const cartSubtotal = document.getElementById('cart-subtotal');
        const cartShipping = document.getElementById('cart-shipping');
        const cartTax = document.getElementById('cart-tax');
        const cartTotal = document.getElementById('cart-total');
        const checkoutBtn = document.getElementById('checkout-btn');

        // Checkout elements
        const checkoutItemsContainer = document.getElementById('checkout-items');
        const checkoutSubtotal = document.getElementById('checkout-subtotal');
        const checkoutShipping = document.getElementById('checkout-shipping');
        const checkoutTax = document.getElementById('checkout-tax');
        const checkoutTotal = document.getElementById('checkout-total');

        // Order confirmation elements
        const orderNumber = document.getElementById('order-number');
        const orderDate = document.getElementById('order-date');
        const orderTotal = document.getElementById('order-total');

        // Orders elements
        const ordersList = document.getElementById('orders-list');

        // Order detail elements
        const orderDetailNumber = document.getElementById('order-detail-number');
        const orderDetailStatus = document.getElementById('order-detail-status');
        const orderDetailShipping = document.getElementById('order-detail-shipping');
        const orderDetailPayment = document.getElementById('order-detail-payment');
        const orderDetailDate = document.getElementById('order-detail-date');
        const orderDetailItems = document.getElementById('order-detail-items');
        const orderDetailSubtotal = document.getElementById('order-detail-subtotal');
        const orderDetailShippingFee = document.getElementById('order-detail-shipping-fee');
        const orderDetailTax = document.getElementById('order-detail-tax');
        const orderDetailTotal = document.getElementById('order-detail-total');

        // Form elements
        const loginForm = document.getElementById('login-form');
        const registerForm = document.getElementById('register-form');
        const shippingForm = document.getElementById('shipping-form');
        const paymentForm = document.getElementById('payment-form');

        // Event listeners
        document.addEventListener('DOMContentLoaded', () => {
            loadFeaturedProducts();
            loadAllProducts();
            updateCartCount();
            checkAuthState();
        });

        mobileMenuButton.addEventListener('click', toggleMobileMenu);
        userDropdownBtn.addEventListener('click', toggleUserDropdown);
        categoryFilter.addEventListener('change', filterProductsByCategory);

        // Form submissions
        loginForm.addEventListener('submit', handleLogin);
        registerForm.addEventListener('submit', handleRegister);

        // Navigation functions
        function showHome() {
            hideAllPages();
            homePage.classList.remove('hidden');
            closeMobileMenu();
        }

        function showProducts() {
            hideAllPages();
            productsPage.classList.remove('hidden');
            closeMobileMenu();
        }

        function showProductDetail(productId) {
            hideAllPages();
            productDetailPage.classList.remove('hidden');
            loadProductDetail(productId);
            closeMobileMenu();
        }

        function showCart() {
            if (cart.length === 0) {
                emptyCartMessage.classList.remove('hidden');
                checkoutBtn.disabled = true;
            } else {
                emptyCartMessage.classList.add('hidden');
                checkoutBtn.disabled = false;
            }
            
            hideAllPages();
            cartPage.classList.remove('hidden');
            loadCartItems();
            updateCartTotals();
            closeMobileMenu();
        }

        function showCheckout() {
            hideAllPages();
            checkoutPage.classList.remove('hidden');
            loadCheckoutItems();
            updateCheckoutTotals();
            closeMobileMenu();
        }

        function showOrderConfirmation(order) {
            hideAllPages();
            orderConfirmationPage.classList.remove('hidden');
            
            orderNumber.textContent = order.id;
            orderDate.textContent = new Date(order.date).toLocaleDateString();
            orderTotal.textContent = `$${order.total.toFixed(2)}`;
            
            closeMobileMenu();
        }

        function showOrders() {
            hideAllPages();
            ordersPage.classList.remove('hidden');
            loadOrders();
            closeMobileMenu();
        }

        function showOrderDetail(orderId) {
            hideAllPages();
            orderDetailPage.classList.remove('hidden');
            loadOrderDetail(orderId);
            closeMobileMenu();
        }

        function showLogin() {
            loginModal.classList.remove('hidden');
            registerModal.classList.add('hidden');
            closeMobileMenu();
        }

        function hideLogin() {
            loginModal.classList.add('hidden');
        }

        function showRegister() {
            registerModal.classList.remove('hidden');
            loginModal.classList.add('hidden');
            closeMobileMenu();
        }

        function hideRegister() {
            registerModal.classList.add('hidden');
        }

        function hideAllPages() {
            homePage.classList.add('hidden');
            productsPage.classList.add('hidden');
            productDetailPage.classList.add('hidden');
            cartPage.classList.add('hidden');
            checkoutPage.classList.add('hidden');
            orderConfirmationPage.classList.add('hidden');
            ordersPage.classList.add('hidden');
            orderDetailPage.classList.add('hidden');
        }

        function toggleMobileMenu() {
            mobileMenu.classList.toggle('hidden');
        }

        function closeMobileMenu() {
            mobileMenu.classList.add('hidden');
        }

        function toggleUserDropdown() {
            userDropdown.classList.toggle('hidden');
        }

        // Product functions
        function loadFeaturedProducts() {
            featuredProductsContainer.innerHTML = '';
            
            // Get first 4 products as featured
            const featuredProducts = products.slice(0, 4);
            
            featuredProducts.forEach(product => {
                const productElement = createProductCard(product);
                featuredProductsContainer.appendChild(productElement);
            });
        }

        function loadAllProducts() {
            allProductsContainer.innerHTML = '';
            
            products.forEach(product => {
                const productElement = createProductCard(product);
                allProductsContainer.appendChild(productElement);
            });
        }

        function filterProductsByCategory() {
            const category = categoryFilter.value;
            
            if (category === 'all') {
                loadAllProducts();
                return;
            }
            
            const filteredProducts = products.filter(product => product.category === category);
            allProductsContainer.innerHTML = '';
            
            filteredProducts.forEach(product => {
                const productElement = createProductCard(product);
                allProductsContainer.appendChild(productElement);
            });
        }

        function createProductCard(product) {
            const card = document.createElement('div');
            card.className = 'product-card bg-white rounded-lg shadow-md overflow-hidden transition duration-300';
            
            card.innerHTML = `
                <div class="relative">
                    <img src="${product.image}" alt="${product.name}" class="w-full h-48 object-cover">
                    <button onclick="addToCart(${product.id}, 1, event)" class="absolute bottom-2 right-2 bg-white rounded-full p-2 shadow-md hover:bg-gray-100">
                        <i class="fas fa-shopping-cart text-purple-600"></i>
                    </button>
                </div>
                <div class="p-4">
                    <h3 class="font-bold text-lg mb-1">${product.name}</h3>
                    <p class="text-purple-600 font-bold text-xl mb-2">$${product.price.toFixed(2)}</p>
                    <div class="flex items-center mb-2">
                        <div class="flex text-yellow-400 text-sm">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star-half-alt"></i>
                        </div>
                        <span class="text-gray-600 text-sm ml-1">(24)</span>
                    </div>
                    <button onclick="showProductDetail(${product.id})" class="text-purple-600 hover:text-purple-800 text-sm font-medium">
                        View Details
                    </button>
                </div>
            `;
            
            return card;
        }

        function loadProductDetail(productId) {
            const product = products.find(p => p.id === productId);
            
            if (!product) return;
            
            productDetailImage.src = product.image;
            productDetailImage.alt = product.name;
            productDetailName.textContent = product.name;
            productDetailPrice.textContent = `$${product.price.toFixed(2)}`;
            productDetailDescription.textContent = product.description;
            productQuantity.textContent = '1';
            
            // Load product specs
            productDetailSpecs.innerHTML = '';
            product.specs.forEach(spec => {
                const specElement = document.createElement('div');
                specElement.className = 'bg-gray-50 p-3 rounded-lg';
                specElement.innerHTML = `
                    <span class="text-gray-500 block text-sm">${spec.name}</span>
                    <span class="font-medium">${spec.value}</span>
                `;
                productDetailSpecs.appendChild(specElement);
            });
        }

        function incrementQuantity() {
            let quantity = parseInt(productQuantity.textContent);
            productQuantity.textContent = quantity + 1;
        }

        function decrementQuantity() {
            let quantity = parseInt(productQuantity.textContent);
            if (quantity > 1) {
                productQuantity.textContent = quantity - 1;
            }
        }

        // Cart functions
        function addToCart(productId, quantity = 1, event = null) {
            if (event) {
                event.stopPropagation();
            }
            
            const product = products.find(p => p.id === productId);
            
            if (!product) return;
            
            const existingItem = cart.find(item => item.product.id === productId);
            
            if (existingItem) {
                existingItem.quantity += quantity;
            } else {
                cart.push({
                    product: product,
                    quantity: quantity
                });
            }
            
            updateCartCount();
            
            // Show a quick notification
            showNotification(`${product.name} added to cart`);
        }

        function addToCartFromDetail() {
            const quantity = parseInt(productQuantity.textContent);
            const productId = parseInt(productDetailImage.dataset.id || 0);
            
            if (productId) {
                addToCart(productId, quantity);
                showCart();
            }
        }

        function loadCartItems() {
            cartItemsContainer.innerHTML = '';
            
            if (cart.length === 0) {
                emptyCartMessage.classList.remove('hidden');
                return;
            }
            
            emptyCartMessage.classList.add('hidden');
            
            cart.forEach((item, index) => {
                const cartItem = document.createElement('div');
                cartItem.className = 'p-4 flex items-center';
                cartItem.innerHTML = `
                    <div class="flex-shrink-0 w-20 h-20 bg-gray-200 rounded-lg overflow-hidden">
                        <img src="${item.product.image}" alt="${item.product.name}" class="w-full h-full object-cover">
                    </div>
                    <div class="ml-4 flex-1">
                        <h3 class="font-medium">${item.product.name}</h3>
                        <p class="text-purple-600 font-bold">$${item.product.price.toFixed(2)}</p>
                        <div class="flex items-center mt-2">
                            <button onclick="updateCartItemQuantity(${index}, -1)" class="bg-gray-200 px-2 py-1 rounded-l hover:bg-gray-300">
                                <i class="fas fa-minus text-xs"></i>
                            </button>
                            <span class="bg-gray-100 px-4 py-1">${item.quantity}</span>
                            <button onclick="updateCartItemQuantity(${index}, 1)" class="bg-gray-200 px-2 py-1 rounded-r hover:bg-gray-300">
                                <i class="fas fa-plus text-xs"></i>
                            </button>
                        </div>
                    </div>
                    <div class="ml-4">
                        <button onclick="removeFromCart(${index})" class="text-gray-500 hover:text-red-500">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                `;
                cartItemsContainer.appendChild(cartItem);
            });
        }

        function updateCartItemQuantity(index, change) {
            const item = cart[index];
            
            if (!item) return;
            
            item.quantity += change;
            
            if (item.quantity <= 0) {
                cart.splice(index, 1);
            }
            
            loadCartItems();
            updateCartTotals();
            updateCartCount();
        }

        function removeFromCart(index) {
            if (index >= 0 && index < cart.length) {
                cart.splice(index, 1);
                loadCartItems();
                updateCartTotals();
                updateCartCount();
                
                if (cart.length === 0) {
                    emptyCartMessage.classList.remove('hidden');
                    checkoutBtn.disabled = true;
                }
            }
        }

        function updateCartTotals() {
            const subtotal = cart.reduce((sum, item) => sum + (item.product.price * item.quantity), 0);
            const shipping = 5.00; // Flat rate shipping
            const tax = subtotal * 0.1; // 10% tax
            
            cartSubtotal.textContent = `$${subtotal.toFixed(2)}`;
            cartShipping.textContent = `$${shipping.toFixed(2)}`;
            cartTax.textContent = `$${tax.toFixed(2)}`;
            cartTotal.textContent = `$${(subtotal + shipping + tax).toFixed(2)}`;
        }

        function updateCartCount() {
            const count = cart.reduce((sum, item) => sum + item.quantity, 0);
            cartCount.textContent = count;
            mobileCartCount.textContent = count;
        }

        // Checkout functions
        function checkout() {
            if (!currentUser) {
                showLogin();
                return;
            }
            
            showCheckout();
        }

        function loadCheckoutItems() {
            checkoutItemsContainer.innerHTML = '';
            
            cart.forEach(item => {
                const checkoutItem = document.createElement('div');
                checkoutItem.className = 'flex justify-between py-2';
                checkoutItem.innerHTML = `
                    <div class="flex items-center">
                        <span class="text-gray-600">${item.product.name} x ${item.quantity}</span>
                    </div>
                    <span class="font-medium">$${(item.product.price * item.quantity).toFixed(2)}</span>
                `;
                checkoutItemsContainer.appendChild(checkoutItem);
            });
        }

        function updateCheckoutTotals() {
            const subtotal = cart.reduce((sum, item) => sum + (item.product.price * item.quantity), 0);
            const shipping = 5.00; // Flat rate shipping
            const tax = subtotal * 0.1; // 10% tax
            
            checkoutSubtotal.textContent = `$${subtotal.toFixed(2)}`;
            checkoutShipping.textContent = `$${shipping.toFixed(2)}`;
            checkoutTax.textContent = `$${tax.toFixed(2)}`;
            checkoutTotal.textContent = `$${(subtotal + shipping + tax).toFixed(2)}`;
        }

        function placeOrder() {
            if (!shippingForm.checkValidity()) {
                shippingForm.reportValidity();
                return;
            }
            
            // In a real app, you would validate payment info too
            
            const subtotal = cart.reduce((sum, item) => sum + (item.product.price * item.quantity), 0);
            const shipping = 5.00;
            const tax = subtotal * 0.1;
            const total = subtotal + shipping + tax;
            
            const order = {
                id: `ORD-${Date.now()}`,
                date: new Date().toISOString(),
                items: [...cart],
                shippingInfo: {
                    firstName: document.getElementById('first-name').value,
                    lastName: document.getElementById('last-name').value,
                    address: document.getElementById('address').value,
                    city: document.getElementById('city').value,
                    state: document.getElementById('state').value,
                    zip: document.getElementById('zip').value,
                    phone: document.getElementById('phone').value
                },
                paymentMethod: document.querySelector('input[name="payment"]:checked').value,
                subtotal: subtotal,
                shipping: shipping,
                tax: tax,
                total: total,
                status: 'Processing'
            };
            
            // Save order
            orders.push(order);
            
            // Clear cart
            cart = [];
            updateCartCount();
            
            // Show confirmation
            showOrderConfirmation(order);
        }

        // Order functions
        function loadOrders() {
            if (!currentUser) {
                ordersList.innerHTML = `
                    <div class="bg-white rounded-lg shadow-md p-8 text-center">
                        <i class="fas fa-user-lock text-4xl text-gray-300 mb-4"></i>
                        <p class="text-gray-500 mb-4">Please login to view your orders.</p>
                        <button onclick="showLogin()" class="gradient-bg text-white px-6 py-2 rounded-full hover:opacity-90">Login</button>
                    </div>
                `;
                return;
            }
            
            if (orders.length === 0) {
                ordersList.innerHTML = `
                    <div class="bg-white rounded-lg shadow-md p-8 text-center">
                        <i class="fas fa-box-open text-4xl text-gray-300 mb-4"></i>
                        <p class="text-gray-500 mb-4">You haven't placed any orders yet.</p>
                        <button onclick="showProducts()" class="gradient-bg text-white px-6 py-2 rounded-full hover:opacity-90">Start Shopping</button>
                    </div>
                `;
                return;
            }
            
            ordersList.innerHTML = '';
            
            orders.forEach(order => {
                const orderElement = document.createElement('div');
                orderElement.className = 'bg-white rounded-lg shadow-md overflow-hidden mb-4';
                orderElement.innerHTML = `
                    <div class="p-4 border-b border-gray-200 flex justify-between items-center">
                        <div>
                            <span class="font-bold">Order #${order.id}</span>
                            <span class="text-gray-600 text-sm ml-2">${new Date(order.date).toLocaleDateString()}</span>
                        </div>
                        <div>
                            <span class="px-3 py-1 rounded-full text-xs font-medium ${order.status === 'Processing' ? 'bg-yellow-100 text-yellow-800' : 'bg-green-100 text-green-800'}">
                                ${order.status}
                            </span>
                        </div>
                    </div>
                    <div class="p-4">
                        <div class="flex justify-between mb-2">
                            <span class="text-gray-600">Total Items:</span>
                            <span>${order.items.reduce((sum, item) => sum + item.quantity, 0)}</span>
                        </div>
                        <div class="flex justify-between font-bold">
                            <span>Total:</span>
                            <span>$${order.total.toFixed(2)}</span>
                        </div>
                        <button onclick="showOrderDetail('${order.id}')" class="mt-4 text-purple-600 hover:text-purple-800 text-sm font-medium">
                            View Order Details
                        </button>
                    </div>
                `;
                ordersList.appendChild(orderElement);
            });
        }

        function loadOrderDetail(orderId) {
            const order = orders.find(o => o.id === orderId);
            
            if (!order) return;
            
            orderDetailNumber.textContent = order.id;
            orderDetailDate.textContent = new Date(order.date).toLocaleDateString();
            
            // Set status with appropriate color
            orderDetailStatus.textContent = order.status;
            if (order.status === 'Processing') {
                orderDetailStatus.className = 'px-3 py-1 rounded-full text-sm font-medium bg-yellow-100 text-yellow-800';
            } else {
                orderDetailStatus.className = 'px-3 py-1 rounded-full text-sm font-medium bg-green-100 text-green-800';
            }
            
            // Shipping info
            orderDetailShipping.innerHTML = `
                <p>${order.shippingInfo.firstName} ${order.shippingInfo.lastName}</p>
                <p>${order.shippingInfo.address}</p>
                <p>${order.shippingInfo.city}, ${order.shippingInfo.state} ${order.shippingInfo.zip}</p>
                <p>${order.shippingInfo.phone}</p>
            `;
            
            // Payment method
            orderDetailPayment.textContent = order.paymentMethod;
            
            // Order items
            orderDetailItems.innerHTML = '';
            order.items.forEach(item => {
                const orderItem = document.createElement('div');
                orderItem.className = 'p-4 flex items-center';
                orderItem.innerHTML = `
                    <div class="flex-shrink-0 w-16 h-16 bg-gray-200 rounded-lg overflow-hidden">
                        <img src="${item.product.image}" alt="${item.product.name}" class="w-full h-full object-cover">
                    </div>
                    <div class="ml-4 flex-1">
                        <h3 class="font-medium">${item.product.name}</h3>
                        <p class="text-purple-600 font-bold">$${item.product.price.toFixed(2)}</p>
                    </div>
                    <div class="ml-4 text-right">
                        <p class="text-gray-600">Qty: ${item.quantity}</p>
                        <p class="font-bold">$${(item.product.price * item.quantity).toFixed(2)}</p>
                    </div>
                `;
                orderDetailItems.appendChild(orderItem);
            });
            
            // Order totals
            orderDetailSubtotal.textContent = `$${order.subtotal.toFixed(2)}`;
            orderDetailShippingFee.textContent = `$${order.shipping.toFixed(2)}`;
            orderDetailTax.textContent = `$${order.tax.toFixed(2)}`;
            orderDetailTotal.textContent = `$${order.total.toFixed(2)}`;
        }

        // Auth functions
        function handleLogin(e) {
            e.preventDefault();
            
            const email = document.getElementById('login-email').value;
            const password = document.getElementById('login-password').value;
            
            const user = users.find(u => u.email === email && u.password === password);
            
            if (user) {
                currentUser = user;
                checkAuthState();
                hideLogin();
                showNotification('Login successful!');
            } else {
                showNotification('Invalid email or password', 'error');
            }
        }

        function handleRegister(e) {
            e.preventDefault();
            
            const name = document.getElementById('register-name').value;
            const email = document.getElementById('register-email').value;
            const password = document.getElementById('register-password').value;
            const confirm = document.getElementById('register-confirm').value;
            
            if (password !== confirm) {
                showNotification('Passwords do not match', 'error');
                return;
            }
            
            if (users.some(u => u.email === email)) {
                showNotification('Email already registered', 'error');
                return;
            }
            
            const newUser = {
                id: users.length + 1,
                name: name,
                email: email,
                password: password
            };
            
            users.push(newUser);
            currentUser = newUser;
            
            checkAuthState();
            hideRegister();
            showNotification('Registration successful!');
        }

        function logout() {
            currentUser = null;
            checkAuthState();
            showNotification('Logged out successfully');
            showHome();
        }

        function checkAuthState() {
            if (currentUser) {
                authButtons.classList.add('hidden');
                userMenu.classList.remove('hidden');
                mobileAuthButtons.classList.add('hidden');
                mobileUserMenu.classList.remove('hidden');
                usernameDisplay.textContent = currentUser.name.split(' ')[0];
            } else {
                authButtons.classList.remove('hidden');
                userMenu.classList.add('hidden');
                mobileAuthButtons.classList.remove('hidden');
                mobileUserMenu.classList.add('hidden');
            }
        }

        // Utility functions
        function showNotification(message, type = 'success') {
            const notification = document.createElement('div');
            notification.className = `fixed top-4 right-4 px-6 py-3 rounded-lg shadow-lg z-50 ${
                type === 'success' ? 'bg-green-500 text-white' : 'bg-red-500 text-white'
            }`;
            notification.innerHTML = `
                <div class="flex items-center">
                    <i class="fas ${type === 'success' ? 'fa-check-circle' : 'fa-exclamation-circle'} mr-2"></i>
                    <span>${message}</span>
                </div>
            `;
            
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.classList.add('opacity-0', 'transition-opacity', 'duration-300');
                setTimeout(() => {
                    notification.remove();
                }, 300);
            }, 3000);
        }

        // Close dropdown when clicking outside
        document.addEventListener('click', (e) => {
            if (!userDropdownBtn.contains(e.target) && !userDropdown.contains(e.target)) {
                userDropdown.classList.add('hidden');
            }
        });
    </script>
</body>
</html>
