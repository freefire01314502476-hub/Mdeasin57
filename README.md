<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title> FINE TOPUP </title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>

    <!-- Firebase SDKs -->
    <script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-firestore-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-auth-compat.js"></script>
    <!-- Firebase Realtime Database SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-database-compat.js"></script>

    <style>
        body { font-family: 'Poppins', sans-serif; background-color: #f8fafc; }
        .nav-gradient { background: white; color: #1e293b; }
        .active-tab { color: #03a9f4 !important; }
        .hidden { display: none !important; }
        
        .notice-scroll { animation: scroll-left 15s linear infinite; display: inline-block; white-space: nowrap; }
        @keyframes scroll-left { 0% { transform: translateX(100%); } 100% { transform: translateX(-100%); } }
        
        .method-card { transition: all 0.2s; border: 2px solid transparent; }
        .method-card:active { transform: scale(0.95); }
        
        @keyframes fadeInUp { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: scale(1); } }
        .animate-fade-in { animation: fadeInUp 0.4s ease-out forwards; }

        .product-card {
            border: 1px solid #e2e8f0;
            background: white;
            padding: 12px;
            border-radius: 8px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            align-items: stretch;
            gap: 8px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        .product-card:hover { border-color: #81d4fa; }
        .product-card.selected {
            border: 1.5px solid #03a9f4;
            background-color: #e1f5fe; 
        }
        .product-bullet {
            height: 8px; width: 8px; background-color: #cbd5e1; border-radius: 50%; margin-right: 8px; flex-shrink: 0;
        }
        .product-card.selected .product-bullet { background-color: #03a9f4; }
        
        .pay-method-card {
            border: 2px solid #e2e8f0;
            background: white;
            padding: 12px;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.2s ease;
            position: relative;
        }
        .pay-method-card.selected {
            border-color: #03a9f4;
            background-color: #f0f9ff;
        }
        .pay-method-card .check-icon {
            position: absolute;
            top: 8px;
            right: 8px;
            color: #03a9f4;
            display: none;
        }
        .pay-method-card.selected .check-icon {
            display: block;
        }
        
        #fab-container.is-open #fab-toggler {
            background-color: #dc2626;
        }
        #fab-container.is-open #fab-icon-open {
            transform: rotate(-180deg) scale(0);
            opacity: 0;
        }
        #fab-container.is-open #fab-icon-close {
            transform: scale(1) rotate(0);
            opacity: 1;
        }
        #fab-container.is-open #fab-options {
            transform: translateY(0);
            opacity: 1;
            pointer-events: auto;
        }
    </style>
</head>
<body class="select-none bg-slate-50">

<!-- AUTH SECTION -->
<section id="auth-sec" class="min-h-screen flex flex-col items-center justify-center p-6 bg-white z-50 fixed inset-0">
    <div class="w-full max-w-sm">
        <div class="text-center mb-8">
            <img id="auth-logo-img" src="https://placehold.co/200x80?text=Loading+Logo..." class="h-16 mx-auto mb-3 object-contain">
            <p class="text-gray-500 text-sm">Best TopUp Service in BD</p>
        </div>

        <div class="flex bg-gray-100 p-1 rounded-lg mb-6">
            <button onclick="toggleAuth('login')" id="btn-login-view" class="w-1/2 py-2 rounded-md font-bold text-sm bg-white shadow text-sky-600 transition">Login</button>
            <button onclick="toggleAuth('register')" id="btn-reg-view" class="w-1/2 py-2 rounded-md font-bold text-sm text-gray-500 transition">Register</button>
        </div>

        <div id="login-form">
            <input type="email" id="login-email" placeholder="Email Address" class="w-full bg-gray-50 border border-gray-300 p-3 rounded-lg focus:outline-none focus:border-sky-500 mb-3">
            <input type="password" id="login-pass" placeholder="Password" class="w-full bg-gray-50 border border-gray-300 p-3 rounded-lg focus:outline-none focus:border-sky-500 mb-4">
            <button onclick="handleLogin()" class="w-full bg-sky-600 text-white py-3 rounded-lg font-bold shadow-lg hover:bg-sky-700 transition">LOG IN</button>
        </div>

        <div id="register-form" class="hidden">
            <input type="text" id="reg-name" placeholder="Full Name" class="w-full bg-gray-50 border border-gray-300 p-3 rounded-lg focus:outline-none focus:border-sky-500 mb-3">
            <input type="email" id="reg-email" placeholder="Email Address" class="w-full bg-gray-50 border border-gray-300 p-3 rounded-lg focus:outline-none focus:border-sky-500 mb-3">
            <input type="number" id="reg-phone" placeholder="Phone Number" class="w-full bg-gray-50 border border-gray-300 p-3 rounded-lg focus:outline-none focus:border-sky-500 mb-3">
            <input type="password" id="reg-pass" placeholder="Password (6+ chars)" class="w-full bg-gray-50 border border-gray-300 p-3 rounded-lg focus:outline-none focus:border-sky-500 mb-4">
            <button onclick="handleRegister()" class="w-full bg-gray-800 text-white py-3 rounded-lg font-bold shadow-lg hover:bg-gray-900 transition">CREATE ACCOUNT</button>
        </div>
    </div>
</section>

<!-- APP CONTENT -->
<div id="app-content" class="hidden relative max-w-md mx-auto bg-slate-50 min-h-screen shadow-2xl">
    <!-- Header -->
    <header class="bg-white p-4 sticky top-0 z-40 flex justify-between items-center shadow-sm">
        <div class="flex items-center gap-2">
            <img id="header-logo-img" src="https://placehold.co/150x50?text=Logo" class="h-8 object-contain">
        </div>
        <div class="bg-sky-500 px-4 py-2 rounded-full text-sm font-bold text-white border border-sky-600 shadow-md">
            <i class="fas fa-wallet mr-1"></i> ৳ <span id="header-balance">0</span>
        </div>
    </header>

    <!-- Notice Section -->
    <div class="bg-sky-600 text-white py-2 overflow-hidden shadow-inner flex items-center">
        <div class="px-3 bg-sky-800 h-full flex items-center z-10 font-bold text-xs uppercase tracking-wider">Notice</div>
        <div class="flex-1 overflow-hidden relative">
            <div id="notice-text" class="notice-scroll text-sm font-medium pl-4">স্বাগতম আমাদের অ্যাপে...</div>
        </div>
    </div>

    <!-- Main Container -->
    <main class="p-3 relative pb-24">
        
        <!-- HOME SECTION -->
        <section id="home-sec" class="animate-fade-in">
            <div id="banner-container" class="mb-6 rounded-xl overflow-hidden shadow-md h-44 bg-gray-200 relative group">
                <div id="slider-wrapper" class="flex h-full w-full transition-transform duration-500 ease-out">
                    <img src="https://placehold.co/600x300/29b6f6/FFF?text=Loading..." class="w-full h-full object-cover flex-shrink-0">
                </div>
                <div id="slider-dots" class="absolute bottom-3 left-0 right-0 flex justify-center gap-2 z-10"></div>
            </div>

            <div class="grid grid-cols-3 gap-3 mb-5 px-2">
                <a id="home-whatsapp" href="#" class="bg-white py-2 rounded-xl shadow-[0_2px_8px_rgba(0,0,0,0.05)] border border-gray-100 flex flex-col items-center justify-center gap-1.5 active:scale-95 transition h-24 no-underline">
                    <div class="w-10 h-10 rounded-full flex items-center justify-center bg-green-50">
                        <i class="fab fa-whatsapp text-3xl text-[#25D366]"></i>
                    </div>
                    <span class="text-[11px] font-bold text-gray-700">WhatsApp</span>
                </a>

                <a id="home-telegram" href="#" class="bg-white py-2 rounded-xl shadow-[0_2px_8px_rgba(0,0,0,0.05)] border border-gray-100 flex flex-col items-center justify-center gap-1.5 active:scale-95 transition h-24 no-underline">
                    <div class="w-10 h-10 rounded-full flex items-center justify-center bg-blue-50">
                        <i class="fab fa-telegram-plane text-3xl text-[#0088cc]"></i>
                    </div>
                    <span class="text-[11px] font-bold text-gray-700">Telegram</span>
                </a>

                <a id="home-app-dl" href="#" target="_blank" class="bg-white py-2 rounded-xl shadow-[0_2px_8px_rgba(0,0,0,0.05)] border border-gray-100 flex flex-col items-center justify-center gap-1.5 active:scale-95 transition h-24 no-underline">
                    <div class="w-10 h-10 rounded-full overflow-hidden shadow-sm">
                        <img src="https://i.ibb.co/WvrTGr5Y/google-play-store-logo-1273375-804.jpg" class="w-full h-full object-cover" alt="App DL">
                    </div>
                    <span class="text-[11px] font-bold text-gray-700 text-center leading-tight">App<br>Download</span>
                </a>
            </div>
            
            <div id="services-list" class="space-y-6 mb-8">
                <div class="col-span-3 text-center py-10"><i class="fas fa-spinner fa-spin text-sky-500"></i> Loading Games...</div>
            </div>

            <div class="mt-8 mb-6">
                <h3 class="text-center font-bold text-slate-700 text-xl mb-5 font-serif">Latest 5 Orders</h3>
                <div id="latest-orders-list" class="space-y-3 px-1">
                    <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100 flex items-center justify-between animate-pulse">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-gray-200 rounded-full"></div>
                            <div>
                                <div class="h-4 bg-gray-200 rounded w-24 mb-2"></div>
                                <div class="h-3 bg-gray-200 rounded w-32"></div>
                            </div>
                        </div>
                        <div class="h-6 bg-gray-200 rounded-full w-20"></div>
                    </div>
                </div>
            </div>

            <div id="promo-banner-container" class="mt-8 mb-6 px-1 hidden">
                <a id="promo-banner-link" href="#" target="_blank">
                    <img id="promo-banner-img" src="" class="w-full rounded-xl shadow-md object-cover">
                </a>
            </div>
            
            <div class="mt-8 bg-white p-4 rounded-xl shadow-sm border border-gray-100">
                <div class="text-center mb-5">
                    <img id="about-logo-img" src="https://placehold.co/150x50?text=Logo" class="h-10 mx-auto object-contain mb-2">
                    <h2 id="about-site-name" class="text-lg font-bold text-gray-800">App Name</h2>
                    <p class="text-sm text-gray-500 mt-1">Free Fire Diamond TopUp<br>Largest TopUp Site In Bangladesh</p>
                </div>

                <p class="text-xs text-center text-gray-600 mb-5 px-2 leading-relaxed">
                    <b>নোটিশ:</b> যেকোন অর্ডার জনিত সমস্যায় মেসেজারে অর্ডারের স্ক্রিনশট এবং পেমেন্টের ট্রানজেকশন আইডি লিখে মেসেজ দিন। ১৮ বছরের নিচে অভিভাবকের অনুমতি ছাড়া অর্ডার করা সম্পূর্ণভাবে নিষিদ্ধ।
                </p>

                <div class="grid grid-cols-2 gap-3 mb-6">
                    <a id="about-facebook" href="#" target="_blank" class="flex items-center justify-center gap-2 bg-gray-50 p-3 rounded-lg border border-gray-200 hover:bg-gray-100 transition no-underline">
                        <i class="fab fa-facebook-f text-lg text-[#1877F2]"></i> <span class="font-semibold text-sm text-gray-700">Facebook</span>
                    </a>
                    <a id="about-youtube" href="#" target="_blank" class="flex items-center justify-center gap-2 bg-gray-50 p-3 rounded-lg border border-gray-200 hover:bg-gray-100 transition no-underline">
                        <i class="fab fa-youtube text-lg text-[#FF0000]"></i> <span class="font-semibold text-sm text-gray-700">YouTube</span>
                    </a>
                    <a id="about-telegram" href="#" target="_blank" class="flex items-center justify-center gap-2 bg-gray-50 p-3 rounded-lg border border-gray-200 hover:bg-gray-100 transition no-underline">
                        <i class="fab fa-telegram-plane text-lg text-[#0088cc]"></i> <span class="font-semibold text-sm text-gray-700">Telegram</span>
                    </a>
                    <a id="about-whatsapp" href="#" target="_blank" class="flex items-center justify-center gap-2 bg-gray-50 p-3 rounded-lg border border-gray-200 hover:bg-gray-100 transition no-underline">
                        <i class="fab fa-whatsapp text-lg text-[#25D366]"></i> <span class="font-semibold text-sm text-gray-700">WhatsApp</span>
                    </a>
                </div>
                
                <h3 class="font-bold text-gray-800 text-base text-center mb-4">Contact Us</h3>
                <div class="space-y-3">
                    <a id="contact-whatsapp" href="#" class="block bg-gray-50 p-3 rounded-lg border border-gray-200 hover:bg-gray-100 transition no-underline">
                         <div class="flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <i class="fab fa-whatsapp text-green-500"></i>
                                <span class="font-semibold text-sm text-gray-700">Whatsapp HelpLine</span>
                            </div>
                            <span class="text-xs text-gray-500">সকাল ৮টা থেকে রাত ১২টা</span>
                        </div>
                    </a>
                    <a id="contact-telegram" href="#" class="block bg-gray-50 p-3 rounded-lg border border-gray-200 hover:bg-gray-100 transition no-underline">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <i class="fab fa-telegram-plane text-sky-500"></i>
                                <span class="font-semibold text-sm text-gray-700">Telegram HelpLine</span>
                            </div>
                            <span class="text-xs text-gray-500">সকাল ৮টা থেকে রাত ১২টা</span>
                        </div>
                    </a>
                    <a id="contact-facebook" href="#" class="block bg-gray-50 p-3 rounded-lg border border-gray-200 hover:bg-gray-100 transition no-underline">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-2">
                                <i class="fab fa-facebook-f text-blue-600"></i>
                                <span class="font-semibold text-sm text-gray-700">Facebook HelpLine</span>
                            </div>
                            <span class="text-xs text-gray-500">সকাল ৮টা থেকে রাত ১২টা</span>
                        </div>
                    </a>
                </div>

                <div class="text-center border-t border-gray-200 pt-4 mt-6">
                    <p class="text-xs text-gray-500">
              © 2026 Nano TopUp BD | All Rights Reserved | Developed By <a href="https://t.me/TeamNano" target="_blank" class="font-bold text-sky-600 no-underline hover:underline">Team Nano BD</a>
                   </p>
                </div>
            </div>
        </section>

        <!-- TOPUP INTERFACE SECTION -->
        <section id="topup-sec" class="hidden animate-fade-in pb-10">
            <div class="flex items-center gap-3 mb-4 p-1">
                <button onclick="showSec('home')" class="text-gray-600 hover:text-sky-500 w-8 h-8 flex items-center justify-center rounded-full hover:bg-gray-200">
                    <i class="fas fa-arrow-left text-lg"></i>
                </button>
                <h2 class="text-lg font-bold text-gray-800" id="topup-game-title">Game Name</h2>
            </div>

            <div class="bg-white p-3 rounded-xl shadow-sm flex items-center gap-4 mb-4 border border-gray-100">
                <img id="topup-game-img" src="" class="w-16 h-16 rounded-xl object-cover shadow-sm">
                <div>
                    <h3 class="font-bold text-gray-800 text-base" id="topup-sub-title">FF UID TOPUP (BD)</h3>
                    <p class="text-xs text-gray-400 font-medium">Game / Topup</p>
                </div>
            </div>

            <div class="bg-white p-4 rounded-xl shadow-sm mb-4 border border-gray-100">
                <div id="player-id-section">
                    <div class="flex items-center gap-2 mb-3">
                        <span class="bg-sky-600 text-white w-6 h-6 flex items-center justify-center rounded-full text-xs font-bold shadow-md">1</span>
                        <h3 class="font-bold text-gray-700 text-sm">Player Id</h3>
                    </div>
                    <input type="number" id="game-player-id" placeholder="Inter Uid" class="w-full bg-gray-50 border border-gray-200 p-3 rounded-lg focus:outline-none focus:border-sky-500 focus:bg-white transition font-bold text-gray-700 tracking-wider text-lg">
                    
                    <div id="uidCheckBtn" onclick="uidCheck()" class="mt-3 bg-gradient-to-r from-blue-400 to-teal-400 text-white text-center py-2 rounded-lg font-bold text-sm shadow-md cursor-pointer transition-all duration-300">
                        Check to Player Name
                    </div>
                </div>
            </div>

            <div class="bg-white p-4 rounded-xl shadow-sm mb-4 border border-gray-100">
                <div class="flex items-center gap-2 mb-4">
                    <span class="bg-sky-600 text-white w-6 h-6 flex items-center justify-center rounded-full text-xs font-bold shadow-md">2</span>
                    <h3 class="font-bold text-gray-700 text-sm">Select Recharge</h3>
                </div>

                <div id="product-loader" class="text-center py-10 hidden">
                    <i class="fas fa-spinner fa-spin text-sky-500 text-2xl"></i>
                </div>

                <div id="products-grid" class="grid grid-cols-2 gap-3">
                    <!-- Products injected via JS -->
                </div>
            </div>

            <div class="bg-white p-4 rounded-xl shadow-sm mb-4 border border-gray-100">
                <div class="flex items-center gap-2 mb-4">
                    <span class="bg-sky-600 text-white w-6 h-6 flex items-center justify-center rounded-full text-xs font-bold shadow-md">3</span>
                    <h3 class="font-bold text-gray-700 text-sm">Select Payment</h3>
                </div>

                <div class="grid grid-cols-2 gap-3 mb-3">
                    <div id="pay-mode-wallet" onclick="selectPaymentMode('wallet')" class="pay-method-card selected">
                        <i class="fas fa-check-circle check-icon"></i>
                        <div class="flex items-center gap-2 mb-2">
                            <i class="fas fa-wallet text-
