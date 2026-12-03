<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuliner Busungbiu | Kuliner Pedesaan Asri</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Plus Jakarta Sans & Fraunces (untuk sentuhan organik/pedesaan modern) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        serif: ['"Fraunces"', 'serif'],
                    },
                    colors: {
                        ivory: {
                            50: '#FDFBF7',
                            100: '#F7F3E8',
                            200: '#ECE4D0',
                        },
                        paddy: {
                            600: '#386E31',
                            700: '#2D5A27',
                            800: '#22451E',
                            900: '#173014',
                        },
                        terracotta: {
                            500: '#D4683F',
                            600: '#C85A32',
                        },
                        citrus: {
                            400: '#FBBF24',
                            500: '#F59E0B',
                            600: '#D97706',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-ivory-50 text-stone-800 font-sans antialiased selection:bg-citrus-400 selection:text-paddy-900 pb-28">

    <!-- Notifikasi Toast (Pengganti alert) -->
    <div id="toast-container" class="fixed top-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Header / Navbar -->
    <header class="sticky top-0 z-30 bg-ivory-50/90 backdrop-blur-md border-b border-ivory-200 transition-all">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">
            <!-- Brand Logo -->
            <a href="#" class="flex items-center gap-3 group">
                <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-2xl bg-paddy-700 text-citrus-400 flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform">
                    <i data-lucide="sprout" class="w-6 h-6"></i>
                </div>
                <div>
                    <span class="font-serif font-bold text-lg sm:text-xl text-paddy-900 tracking-tight block leading-none">
                        Kuliner Busungbiu
                    </span>
                    <span class="text-[11px] sm:text-xs font-medium text-terracotta-600 tracking-wide">
                       Jajanan Desa Busungbiu
                    </span>
                </div>
            </a>

            <!-- Tombol Keranjang Header & Info WA -->
            <div class="flex items-center gap-2 sm:gap-3">
                <a href="https://wa.me/6287866192268?text=Halo%20Kuliner%20Busungbiu,%20saya%20ingin%20bertanya%20tentang%20menu%20hari%20ini." 
                   target="_blank" rel="noopener noreferrer"
                   class="hidden sm:inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-semibold text-paddy-800 bg-ivory-100 hover:bg-ivory-200 border border-ivory-200 transition-colors">
                    <i data-lucide="phone-call" class="w-3.5 h-3.5 text-paddy-600"></i>
                    <span>0878-6619-2268</span>
                </a>

                <button onclick="openOrderModal()" 
                        class="relative inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-paddy-700 hover:bg-paddy-800 text-white font-semibold text-sm shadow-sm transition-all active:scale-95">
                    <i data-lucide="shopping-bag" class="w-4 h-4 text-citrus-400"></i>
                    <span class="hidden xs:inline">Pesanan</span>
                    <span id="header-badge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-xs font-bold bg-citrus-400 text-paddy-900 rounded-full">
                        0
                    </span>
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section Nuansa Pedesaan Asri -->
    <section class="relative overflow-hidden bg-gradient-to-br from-paddy-800 via-paddy-700 to-paddy-900 text-ivory-50">
        <!-- Dekorasi Latar Organik -->
        <div class="absolute inset-0 opacity-15 pointer-events-none">
            <svg class="w-full h-full" viewBox="0 0 1200 400" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
                <path d="M0 320C240 260 420 380 680 310C940 240 1080 330 1200 290V400H0V320Z" fill="#FBBF24"/>
                <path d="M0 350C300 310 520 390 820 340C1020 305 1120 360 1200 345V400H0V350Z" fill="#FDFCF8"/>
            </svg>
        </div>

        <div class="max-w-6xl mx-auto px-4 sm:px-6 py-10 sm:py-16 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <!-- Teks Hero -->
                <div class="lg:col-span-7 space-y-4 sm:space-y-5 text-center lg:text-left">
                    <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 backdrop-blur-sm border border-white/15 text-citrus-400 text-xs sm:text-sm font-medium">
                        <i data-lucide="map-pin" class="w-3.5 h-3.5"></i>
                        <span>Kecamatan Busungbiu, Buleleng • Bali</span>
                    </div>

                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight leading-[1.1] text-white drop-shadow-sm">
                        Kuliner <span class="text-citrus-400">Busungbiu</span>
                    </h1>

                    <p class="text-ivory-100/90 text-sm sm:text-base max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                        Kuliner terbaik di Busungbiu. Pilih menu favoritmu, atur jumlah pesanan, dan kirim langsung lewat WhatsApp!
                    </p>

                    <div class="pt-2 flex flex-wrap items-center justify-center lg:justify-start gap-3">
                        <a href="#katalog-menu" 
                           class="inline-flex items-center gap-2 px-6 py-3 rounded-2xl bg-citrus-400 hover:bg-citrus-500 text-paddy-950 font-bold text-sm shadow-lg shadow-black/20 transition-all active:scale-95">
                            <span>Jelajahi Menu</span>
                            <i data-lucide="arrow-down" class="w-4 h-4"></i>
                        </a>
                        <div class="flex items-center gap-2 text-xs sm:text-sm text-ivory-200 px-3 py-2">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                            <span>Siap Antar & Ambil di Warung</span>
                        </div>
                    </div>
                </div>

                <!-- Kartu Visual Hero (Kolase Foto Beragam Makanan & Minuman Segar) -->
                <div class="lg:col-span-5">
                    <div class="relative p-3 sm:p-4 rounded-3xl bg-white/10 backdrop-blur-md border border-white/20 shadow-2xl">
                        <!-- Grid Kolase 4 Foto Makanan & Minuman -->
                        <div class="grid grid-cols-2 gap-2.5 sm:gap-3">
                            <!-- Foto 1: Es Jeruk Segar (Utama Kiri Atas) -->
                            <div class="relative rounded-2xl overflow-hidden aspect-[4/3] bg-paddy-900 group shadow-md">
                                <img src="https://images.unsplash.com/photo-1613478223719-2ab802602423?auto=format&fit=crop&w=600&q=80" 
                                     alt="Es Jeruk Jumbo Segar" 
                                     onerror="this.src='https://placehold.co/600x450/F59E0B/FFFFFF?text=Es+Jeruk+Segar'"
                                     class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500">
                                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-transparent to-transparent"></div>
                                <span class="absolute bottom-2 left-2.5 right-2.5 text-[11px] font-bold text-white truncate">
                                    🍊 Es Jeruk Jumbo
                                </span>
                            </div>

                            <!-- Foto 2: Hidangan Kuliner Nusantara / Pedesaan (Kanan Atas) -->
                            <div class="relative rounded-2xl overflow-hidden aspect-[4/3] bg-paddy-900 group shadow-md">
                                <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=600&q=80" 
                                     alt="Sajian Kuliner Lezat Busungbiu" 
                                     onerror="this.src='https://placehold.co/600x450/D4683F/FFFFFF?text=Kuliner+Lezat'"
                                     class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500">
                                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-transparent to-transparent"></div>
                                <span class="absolute bottom-2 left-2.5 right-2.5 text-[11px] font-bold text-white truncate">
                                    🍛 Sajian Kuliner Desa
                                </span>
                            </div>

                            <!-- Foto 3: Aneka Jus Buah Segar (Kiri Bawah) -->
                            <div class="relative rounded-2xl overflow-hidden aspect-[4/3] bg-paddy-900 group shadow-md">
                                <img src="https://images.unsplash.com/photo-1623065422902-30a2d299bbe4?auto=format&fit=crop&w=600&q=80" 
                                     alt="Aneka Jus Buah Segar" 
                                     onerror="this.src='https://placehold.co/600x450/DB2777/FFFFFF?text=Aneka+Jus+Segar'"
                                     class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500">
                                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-transparent to-transparent"></div>
                                <span class="absolute bottom-2 left-2.5 right-2.5 text-[11px] font-bold text-white truncate">
                                    🥤 Aneka Jus Buah
                                </span>
                            </div>

                            <!-- Foto 4: Hidangan Favorit & Camilan (Kanan Bawah) -->
                            <div class="relative rounded-2xl overflow-hidden aspect-[4/3] bg-paddy-900 group shadow-md">
                                <img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=600&q=80" 
                                     alt="Ragam Makanan Favorit" 
                                     onerror="this.src='https://placehold.co/600x450/2D5A27/FFFFFF?text=Makanan+Favorit'"
                                     class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500">
                                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-transparent to-transparent"></div>
                                <span class="absolute bottom-2 left-2.5 right-2.5 text-[11px] font-bold text-white truncate">
                                    🍲 Hidangan Pilihan
                                </span>
                            </div>
                        </div>
                        
                        <!-- Banner Info Bawah Kolase -->
                        <div class="mt-3 flex items-center justify-between gap-3 bg-ivory-50/95 backdrop-blur-md p-3.5 rounded-2xl text-stone-800 shadow-lg">
                            <div class="flex items-center gap-3">
                                <div class="w-10 h-10 rounded-xl bg-citrus-400/20 text-terracotta-600 flex items-center justify-center shrink-0">
                                    <i data-lucide="utensils" class="w-5 h-5"></i>
                                </div>
                                <div>
                                    <p class="text-xs font-bold text-paddy-900">Ragam Makanan & Minuman Segar</p>
                                    <p class="text-[11px] text-stone-600">Harga ramah mulai Rp 5.000 saja</p>
                                </div>
                            </div>
                            <span class="px-2.5 py-1 rounded-lg bg-paddy-700 text-white text-[11px] font-semibold shrink-0">
                                5 Warung
                            </span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Main Katalog Section -->
    <main id="katalog-menu" class="max-w-6xl mx-auto px-4 sm:px-6 pt-8 sm:pt-12">
        
        <!-- Filter & Pencarian Bar -->
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-6 border-b border-ivory-200">
            <!-- Tab Kategori Warung -->
            <div class="flex items-center gap-2 overflow-x-auto pb-1 no-scrollbar" role="tablist" aria-label="Filter Kategori Warung">
                <button onclick="setCategory('all')" id="tab-all"
                        class="category-tab active px-4 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition-all bg-paddy-700 text-white shadow-sm">
                    Semua Warung (5)
                </button>
                <button onclick="setCategory('Nasi Pada')" id="tab-nasipada"
                        class="category-tab px-4 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition-all bg-ivory-100 text-stone-700 hover:bg-ivory-200 border border-ivory-200">
                    🍛 Nasi Pada (3)
                </button>
                <button onclick="setCategory('Jeruk Jumbo Krosok')" id="tab-jeruk"
                        class="category-tab px-4 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition-all bg-ivory-100 text-stone-700 hover:bg-ivory-200 border border-ivory-200">
                    🍊 Jeruk Jumbo Krosok (3)
                </button>
                <button onclick="setCategory('Warung Nayaku')" id="tab-nayaku"
                        class="category-tab px-4 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition-all bg-ivory-100 text-stone-700 hover:bg-ivory-200 border border-ivory-200">
                    🥤 Warung Nayaku (5)
                </button>
                <button onclick="setCategory('Kopi Pinggir Jalan')" id="tab-kopi"
                        class="category-tab px-4 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition-all bg-ivory-100 text-stone-700 hover:bg-ivory-200 border border-ivory-200">
                    ☕ Kopi Pinggir Jalan (8)
                </button>
                <button onclick="setCategory('WR. Kiskinda')" id="tab-kiskinda"
                        class="category-tab px-4 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition-all bg-ivory-100 text-stone-700 hover:bg-ivory-200 border border-ivory-200">
                    🍽️ WR. Kiskinda (32)
                </button>
            </div>

            <!-- Input Pencarian Cepat -->
            <div class="relative w-full md:w-72">
                <i data-lucide="search" class="w-4 h-4 text-stone-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
                <input type="text" id="search-input" oninput="handleSearch(this.value)" placeholder="Cari nasi campur, urutan, jeruk..."
                       class="w-full pl-10 pr-4 py-2.5 rounded-2xl bg-white border border-ivory-200 text-sm text-stone-800 placeholder:text-stone-400 focus:outline-none focus:ring-2 focus:ring-paddy-600/30 focus:border-paddy-600 transition-all">
            </div>
        </div>

        <!-- Kontainer Katalog Menu -->
        <div id="menu-sections-container" class="pt-8 space-y-12">
            <!-- Dirender secara dinamis melalui JavaScript -->
        </div>
    </main>

    <!-- Footer Nuansa Pedesaan -->
    <footer class="mt-16 border-t border-ivory-200 bg-ivory-100/70">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 py-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
            <div>
                <p class="font-serif font-bold text-base text-paddy-900">Kuliner Busungbiu</p>
                <p class="text-xs text-stone-500 mt-0.5">Mendukung UMKM & Kesegaran Alami Pedesaan Busungbiu, Buleleng.</p>
            </div>
            <div class="flex items-center gap-2 text-xs text-stone-600">
                <span>Order Cepat via WhatsApp:</span>
                <a href="https://wa.me/6287866192268" target="_blank" rel="noopener noreferrer" class="font-bold text-paddy-700 hover:underline">
                    0878-6619-2268
                </a>
            </div>
        </div>
    </footer>

    <!-- Floating Bottom Cart Bar (Gaya GrabFood: muncul saat ada item >= 1) -->
    <div id="floating-cart-bar" class="fixed bottom-4 left-4 right-4 z-40 max-w-2xl mx-auto transform translate-y-32 opacity-0 pointer-events-none transition-all duration-300">
        <div class="bg-paddy-700 text-white p-3 sm:p-3.5 rounded-3xl shadow-2xl border border-paddy-600 flex items-center justify-between gap-3">
            <button onclick="openOrderModal()" class="flex items-center gap-3 pl-1 text-left flex-1 min-w-0 group">
                <div class="w-11 h-11 rounded-2xl bg-citrus-500 text-paddy-900 flex items-center justify-center font-extrabold text-base shrink-0 shadow-inner group-hover:scale-105 transition-transform" id="floating-count">
                    0
                </div>
                <div class="truncate">
                    <div class="flex items-center gap-1.5 text-xs text-ivory-100 font-medium">
                        <span>Lihat Keranjang</span>
                        <span>•</span>
                        <span id="floating-item-label">0 Item</span>
                    </div>
                    <p class="text-base sm:text-lg font-extrabold text-white tracking-tight truncate" id="floating-total">Rp 0</p>
                </div>
            </button>

            <div class="flex items-center gap-2 shrink-0">
                <button onclick="openOrderModal()" 
                        class="inline-flex items-center gap-2 px-4 sm:px-5 py-3 rounded-2xl bg-[#25D366] hover:bg-[#20bd5a] text-white font-bold text-xs sm:text-sm shadow-lg transition-all active:scale-95">
                    <i data-lucide="send" class="w-4 h-4"></i>
                    <span>Pesan WA</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Modal / Drawer Ringkasan Pesanan Gaya GrabFood -->
    <div id="order-modal" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-stone-950/60 backdrop-blur-sm p-0 sm:p-4 transition-opacity">
        <div class="bg-ivory-50 w-full max-w-lg rounded-t-3xl sm:rounded-3xl shadow-2xl border border-ivory-200 max-h-[92vh] flex flex-col overflow-hidden">
            
            <!-- Modal Header -->
            <div class="px-6 py-4 bg-white border-b border-ivory-200 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-2xl bg-paddy-700 text-citrus-400 flex items-center justify-center shadow-sm">
                        <i data-lucide="shopping-bag" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <div class="flex items-center gap-2">
                            <h2 class="font-serif font-bold text-lg text-paddy-900">Ringkasan Order</h2>
                            <span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-100 text-paddy-800">Siap Kirim WA</span>
                        </div>
                        <p class="text-xs text-stone-500">Kuliner Busungbiu • 0878-6619-2268</p>
                    </div>
                </div>
                <button onclick="closeOrderModal()" class="p-2 rounded-xl text-stone-500 hover:bg-ivory-100 hover:text-stone-800 transition-colors" aria-label="Tutup">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Modal Body (Scrollable) -->
            <div class="p-5 sm:p-6 overflow-y-auto space-y-5 flex-1">
                
                <!-- Daftar Item Terpilih -->
                <div>
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-xs font-bold uppercase tracking-wider text-stone-500">Rincian Pesanan Anda</h3>
                        <button onclick="clearCart()" id="btn-clear-cart" class="text-xs font-semibold text-terracotta-600 hover:underline hidden">
                            Hapus Semua
                        </button>
                    </div>
                    <div id="modal-cart-items" class="space-y-2.5">
                        <!-- Item keranjang dirender via JS -->
                    </div>
                </div>

                <!-- Rincian Pembayaran Gaya Struk GrabFood -->
                <div id="receipt-summary-box" class="bg-white p-4 rounded-2xl border border-ivory-200 space-y-2 text-xs sm:text-sm">
                    <div class="flex justify-between text-stone-600">
                        <span>Total Item Dipilih</span>
                        <span class="font-semibold text-stone-800" id="receipt-item-count">0 gelas/porsi</span>
                    </div>
                    <div class="flex justify-between text-stone-600">
                        <span>Biaya Layanan Aplikasi</span>
                        <span class="font-semibold text-emerald-700">Gratis (Rp 0)</span>
                    </div>
                    <div class="pt-2 border-t border-dashed border-ivory-200 flex justify-between items-center">
                        <span class="font-bold text-stone-800">Total Bayar</span>
                        <span class="text-lg font-extrabold text-paddy-700" id="receipt-subtotal">Rp 0</span>
                    </div>
                </div>

                <!-- Form Data Pemesan (Opsional agar tetap cepat sekali klik) -->
                <div id="checkout-form-section" class="space-y-3.5 pt-2">
                    <div class="flex items-center justify-between">
                        <h3 class="text-xs font-bold uppercase tracking-wider text-stone-500">Info Pengantaran / Pemesan</h3>
                        <span class="text-[11px] text-stone-400">Opsional (bisa langsung kirim)</span>
                    </div>
                    
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label for="customer-name" class="block text-xs font-semibold text-stone-700 mb-1">
                                Nama Pemesan
                            </label>
                            <input type="text" id="customer-name" placeholder="Contoh: Putu / Kadek"
                                   class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-ivory-200 text-sm focus:outline-none focus:ring-2 focus:ring-paddy-600/30 focus:border-paddy-600">
                        </div>

                        <div>
                            <label for="customer-address" class="block text-xs font-semibold text-stone-700 mb-1">
                                Lokasi / Banjar
                            </label>
                            <input type="text" id="customer-address" placeholder="Contoh: Busungbiu / Ambil Sendiri"
                                   class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-ivory-200 text-sm focus:outline-none focus:ring-2 focus:ring-paddy-600/30 focus:border-paddy-600">
                        </div>
                    </div>

                    <div>
                        <label for="customer-notes" class="block text-xs font-semibold text-stone-700 mb-1">
                            Catatan Pesanan
                        </label>
                        <input type="text" id="customer-notes" placeholder="Contoh: Es sedikit, bungkus terpisah..."
                               class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-ivory-200 text-sm focus:outline-none focus:ring-2 focus:ring-paddy-600/30 focus:border-paddy-600">
                    </div>
                </div>

            </div>

            <!-- Modal Footer (Total & Tombol WhatsApp) -->
            <div class="p-4 sm:p-5 bg-white border-t border-ivory-200 shrink-0 space-y-2.5">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-xs text-stone-500 block">Total Orderan</span>
                        <span class="text-xl font-extrabold text-paddy-900" id="modal-total-price">Rp 0</span>
                    </div>
                    <button onclick="sendToWhatsApp()" id="btn-send-wa"
                            class="py-3.5 px-6 rounded-2xl bg-[#25D366] hover:bg-[#20bd5a] text-white font-bold text-sm shadow-lg shadow-emerald-600/20 flex items-center justify-center gap-2 transition-all active:scale-95">
                        <i data-lucide="message-circle" class="w-5 h-5 fill-current"></i>
                        <span>Kirim Order ke WhatsApp</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- JavaScript Interaktif -->
    <script>
        // Data Katalog Menu Lengkap
        const MENU_ITEMS = [
            // Warung 1: Nasi Pada (Nasi Campur Bali & Urutan)
            {
                id: 'nasi-pada-10k',
                warung: 'Nasi Pada',
                warungTagline: 'Nasi campur babi khas Bali dengan urutan & bumbu genep autentik',
                name: 'Nasi Pada 10k',
                price: 10000,
                badge: 'Hemat Kenyang',
                description: 'Nasi Porsi 10000.',
                image: 'https://images.unsplash.com/photo-1796105077048-10f3f0aae88a?q=80&w=1040&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },
            {
                id: 'nasi-pada-15k',
                warung: 'Nasi Pada',
                warungTagline: 'Nasi campur babi khas Bali dengan urutan & bumbu genep autentik',
                name: 'Nasi Pada 15k',
                price: 15000,
                badge: 'Favorit Warga',
                description: 'Porsi lengkap 15000.',
                image: 'https://images.unsplash.com/photo-1796105077048-10f3f0aae88a?q=80&w=1040&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'D4683F'
            },
            {
                id: 'nasi-pada 20k',
                warung: 'Nasi Pada',
                warungTagline: 'Nasi campur babi khas Bali dengan urutan & bumbu genep autentik',
                name: 'Nasi Pada 20k',
                price: 20000,
                badge: 'Komplit Spesial',
                description: 'Porsi jumbo komplit 20000.',
                image: 'https://images.unsplash.com/photo-1796105077048-10f3f0aae88a?q=80&w=1040&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '9A3412'
            },

            // Warung 2: Jeruk Jumbo Krosok
            {
                id: 'jeruk-jumbo',
                warung: 'Jeruk Jumbo Krosok',
                warungTagline: 'Perasan jeruk segar porsi jumbo khas pedesaan',
                name: 'Jeruk Jumbo',
                price: 5000,
                badge: 'Terlaris',
                description: 'Perasan jeruk murni ukuran jumbo dengan es batu kristal yang menyegarkan dahaga.',
                image: 'https://images.unsplash.com/photo-1796050716687-184613c6b981?q=80&w=1339&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'F59E0B'
            },
            {
                id: 'lime-susu',
                warung: 'Jeruk Jumbo Krosok',
                warungTagline: 'Perasan jeruk ditambah campuran susu segar porsi jumbo khas pedesaan',
                name: 'Lime Susu',
                price: 6000,
                badge: 'Segar Creamy',
                description: 'Perpaduan asam segar jeruk nipis pilihan dengan manis lembut susu kental manis.',
                image: 'https://images.unsplash.com/photo-1796051605352-e4f4f0bbe726?q=80&w=1364&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '10B981'
            },
            {
                id: 'lime-susu-durian',
                warung: 'Jeruk Jumbo Krosok',
                warungTagline: 'Perasan jeruk krosok segar porsi jumbo khas pedesaan',
                name: 'Lime Susu Durian',
                price: 6000,
                badge: 'Spesial Desa',
                description: 'Sensasi unik kesegaran lime susu berpadu dengan aroma dan lembutnya daging durian lokal.',
                image: 'https://images.unsplash.com/photo-1796051940090-9e8f06370610?q=80&w=1340&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'D97706'
            },

            // Warung 3: Warung Nayaku
            {
                id: 'jus-semangka',
                warung: 'Warung Nayaku',
                warungTagline: 'Aneka jus buah segar kental dari kebun pilihan',
                name: 'Jus Semangka',
                price: 8000,
                badge: 'Segar Alami',
                description: 'Jus buah semangka merah manis tanpa pemanis buatan, cocok diminum saat cuaca terik.',
                image: 'https://images.unsplash.com/photo-1796052616748-4c29a8f2b237?q=80&w=1364&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D', 
                fallbackColor: 'EF4444'
            },
            {
                id: 'jus-mangga',
                warung: 'Warung Nayaku',
                warungTagline: 'Aneka jus buah segar kental dari kebun pilihan',
                name: 'Jus Mangga',
                price: 8000,
                badge: 'Favorit',
                description: 'Jus buah mangga matang pohon dengan tekstur kental, harum, dan manis alami.',
                image: 'https://images.unsplash.com/photo-1796052944195-6f3191b3fedc?q=80&w=1364&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'F59E0B'
            },
            {
                id: 'jus-buah-naga',
                warung: 'Warung Nayaku',
                warungTagline: 'Aneka jus buah segar kental dari kebun pilihan',
                name: 'Jus Buah Naga',
                price: 8000,
                badge: 'Kaya Vitamin',
                description: 'Jus buah naga merah segar yang lembut, kaya antioksidan dan menyegarkan tubuh.',
                image: 'https://images.unsplash.com/photo-1796053043218-454d484f9c5b?q=80&w=1364&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'DB2777'
            },
            {
                id: 'jus-alpukat',
                warung: 'Warung Nayaku',
                warungTagline: 'Aneka jus buah segar kental dari kebun pilihan',
                name: 'Jus Alpukat',
                price: 10000,
                badge: 'Best Seller',
                description: 'Alpukat mentega pilihan diblender halus dan kental dengan sentuhan susu cokelat.',
                image: 'https://images.unsplash.com/photo-1796053180078-93abfe1ef944?q=80&w=1340&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '15803D'
            },
            {
                id: 'jus-mix',
                warung: 'Warung Nayaku',
                warungTagline: 'Aneka jus buah segar kental dari kebun pilihan',
                name: 'Jus Mix',
                price: 10000,
                badge: 'Kombinasi',
                description: 'Perpaduan spesial aneka buah segar pilihan dalam satu gelas penuh vitamin.',
                image: 'https://images.unsplash.com/photo-1796053278963-e1396686a525?q=80&w=1640&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '16A34A'
            },

            // Warung 4: Kopi Pinggir Jalan (8 Varian Kopi Dingin)
            {
                id: 'es-americano',
                warung: 'Kopi Pinggir Jalan',
                warungTagline: 'Racikan kopi dingin kekinian dengan biji kopi pilihan & harga merakyat',
                name: 'Es Americano',
                price: 10000,
                badge: 'Favorit Ngopi',
                description: 'espresso disajikan dingin dengan es batu, ringan, bersih, dan menyegarkan.',
                image: 'https://images.unsplash.com/photo-1796090004607-d3d835af6eb1?q=80&w=1040&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '78350F'
            },
            {
                id: 'es-latte',
                warung: 'Kopi Pinggir Jalan',
                warungTagline: 'Segar dan MoodBooster',
                name: 'Es Latte',
                price: 13000,
                badge: 'Klasik Segar',
                description: 'memadukan espresso, susu dingin, dan es batu untuk sensasi lebih ringan dan menyegarkan.',
                image: 'https://images.unsplash.com/photo-1796100493437-3cc24e64d9f6?q=80&w=1041&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '451A03'
            },
            {
                id: 'es-kopi-gula-aren',
                warung: 'Kopi Pinggir Jalan',
                warungTagline: 'Pahitnya hari, manisnya gula aren',
                name: 'Es Kopi Gula Aren',
                price: 13000,
                badge: 'Klasik Segar',
                description: 'Minuman kopi dingin khas Indonesia yang memadukan kopi, susu cair, gula aren, dan es batu.',
                image: 'https://images.unsplash.com/photo-1796102918556-ed382f25c430?q=80&w=1040&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '451A03'
            },{
                id: 'es-hazelnut-latte',
                warung: 'Kopi Pinggir Jalan',
                warungTagline: 'Nutty, creamy, and oh so cozy',
                name: 'Hazelnut Latte',
                price: 13000,
                badge: 'Klasik Segar',
                description: 'minuman kopi berbahan dasar espresso dan susu panas yang dipadukan dengan sirup atau perisa kacang hazelnut.',
                image: 'https://images.unsplash.com/photo-1796103273617-c4f4a53e7f64?q=80&w=1052&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '451A03'
            },{
                id: 'es-butterscotch-latte',
                warung: 'Kopi Pinggir Jalan',
                warungTagline: 'Manisnya butterscotch, creamy-nya bikin nagih',
                name: 'Butterscoth Latte',
                price: 13000,
                badge: 'Klasik Segar',
                description: 'perpaduan kopi espresso dan susu creamy dengan sentuhan manis-gurih khas saus karamel mentega (butterscotch) yang lembut dan aromatik.',
                image: 'https://images.unsplash.com/photo-1796103541043-31bfb86f6b2a?q=80&w=1040&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '451A03'
            },
            {
                id: 'es-matcha-latte',
                warung: 'Kopi Pinggir Jalan',
                warungTagline: 'Lembut & Menenangkan: Lembut di lidah, tenang di pikiran',
                name: 'Es Matcha Latte',
                price: 10000,
                badge: 'Creamy Lembut',
                description: 'Minuman berbahan dasar bubuk teh hijau khas Jepang (matcha) yang dilarutkan dengan sedikit air panas lalu dipadukan dengan susu sapi atau susu nabati.',
                image: 'https://images.unsplash.com/photo-1796103757563-ddff1ed05b56?q=80&w=1039&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '92400E'
            },
            {
                id: 'strawberry-matcha-latte',
                warung: 'Kopi Pinggir Jalan',
                warungTagline: 'Manisnya stroberi, segarnya matcha, creamynya latte',
                name: 'Strawberry Matcha',
                price: 13000,
                badge: 'Aroma Khas',
                description: 'Minuman modern yang memadukan bubuk teh hijau Jepang (matcha), susu, dan stroberi.',
                image: 'https://images.unsplash.com/photo-1796104225890-09766cab7954?q=80&w=1040&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '166534'
            },
            {
                id: 'pure-matcha',
                warung: 'Kopi Pinggir Jalan',
                warungTagline: 'Kemurnian Hijau dalam Setiap Seduhan',
                name: 'Pure Matcha',
                price: 12000,
                badge: 'Best Seller',
                description: '100% bubuk teh hijau murni dari daun tanaman Camellia sinensis yang digiling halus tanpa tambahan gula, krimer, susu bubuk, perasa buatan, atau pengawet.',
                image: 'https://images.unsplash.com/photo-1796104399921-bcbe541da417?q=80&w=1040&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: '5C2D16'
            },

            {
                id: 'wr-kiskinda-nasi-goreng-biasa',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Nasi Goreng Biasa',
                price: 10000,
                badge: 'Menu WR. Kiskinda',
                description: 'Nasi Goreng Biasa dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796214783908-b520a8b587c4?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-nasi-goreng-mie',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Nasi Goreng Mie',
                price: 12000,
                badge: 'Menu WR. Kiskinda',
                description: 'Nasi Goreng Mie dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796215048420-39858e59be79?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-nasi-goreng-ayam',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Nasi Goreng Ayam',
                price: 12000,
                badge: 'Menu WR. Kiskinda',
                description: 'Nasi Goreng Ayam dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796215200379-e1f9a1239143?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-nasi-goreng-spesial',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Nasi Goreng Spesial',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Nasi Goreng Spesial dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796215434664-79b89ebb586a?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-nasi-putih',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Nasi Putih',
                price: 5000,
                badge: 'Menu WR. Kiskinda',
                description: 'Nasi Putih dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796215744432-28daa7c5d407?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-chicken-katsu-original',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Chicken Katsu Original',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Chicken Katsu Original dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1677743540715-d4fe04852225?q=80&w=870&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-chicken-katsu-geprek',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Chicken Katsu Geprek',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Chicken Katsu Geprek dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1674483950016-8ece0632914e?q=80&w=387&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-chicken-katsu-sambel-bawang-matah',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Chicken Katsu Sambel Bawang Matah',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Chicken Katsu Sambel Bawang Matah dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796216171547-b53d1e5c146b?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-chicken-katsu-sambel-lalapan',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Chicken Katsu Sambel Lalapan',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Chicken Katsu Sambel Lalapan dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796216383026-4dc4450f5848?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-chicken-pop',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Chicken Pop',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Chicken Pop dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796217132347-046d5999ba3c?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-capcay-ayam',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Capcay Ayam',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Capcay Ayam dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796217240572-190111d223e0?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-fuyunghay',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Fuyunghay',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Fuyunghay dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796217375087-a776be7569a4?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-mie-kuah',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Mie Kuah',
                price: 12000,
                badge: 'Menu WR. Kiskinda',
                description: 'Mie Kuah dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1555126634-323283e090fa?q=80&w=464&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-mie-goreng',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Mie Goreng',
                price: 12000,
                badge: 'Menu WR. Kiskinda',
                description: 'Mie Goreng dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1634864572865-1cf8ff8bd23d?q=80&w=1034&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-martabak-mie',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Martabak Mie',
                price: 12000,
                badge: 'Menu WR. Kiskinda',
                description: 'Martabak Mie dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1733252210980-2ef0660e45d6?q=80&w=387&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-ayam-lalapan',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Ayam Lalapan',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Ayam Lalapan dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1796218147912-021081af7605?q=80&w=1064&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-ayam-geprek',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Ayam Geprek',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Ayam Geprek dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2021/06/16/01/21/fried-chickenpre-6339910_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-ayam-bakar',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Ayam Bakar',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Ayam Bakar dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2019/07/17/08/21/chicken-4343402_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-ayam-sambel-bawang-matah',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Ayam Sambel Bawang Matah',
                price: 15000,
                badge: 'Menu WR. Kiskinda',
                description: 'Ayam Sambel Bawang Matah dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2022/06/23/09/41/food-and-drink-industry-7279409_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-es-campur',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Es Campur',
                price: 6000,
                badge: 'Menu WR. Kiskinda',
                description: 'Es Campur dari WR. Kiskinda.',
                image: 'https://marketplace.canva.com/4Mn1M/MAHHGv4Mn1M/1/s2/canva-indonesian-es-campur-dessert-with-avocado-MAHHGv4Mn1M.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-es-cincau',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Es Cincau',
                price: 6000,
                badge: 'Menu WR. Kiskinda',
                description: 'Es Cincau dari WR. Kiskinda.',
                image: 'data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEAAkGBwgHBgkIBwgKCgkLDRYPDQwMDRsUFRAWIB0iIiAdHx8kKDQsJCYxJx8fLT0tMTU3Ojo6Iys/RD84QzQ5OjcBCgoKDQwNGg8PGjclHyU3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3Nzc3N//AABEIALAAvAMBIgACEQEDEQH/xAAcAAACAgMBAQAAAAAAAAAAAAAEBQMGAQIHAAj/xABAEAACAQMDAQYDBAgEBQUAAAABAgMABBEFEiExBhMiQVFhFHGBMkKRoQcVI1KxwdHwM2JykhYkY4LhQ1RksvH/xAAZAQADAQEBAAAAAAAAAAAAAAABAgMABAX/xAAjEQACAgICAwACAwAAAAAAAAAAAQIRAxIhMRNBUQQyImFx/9oADAMBAAIRAxEAPwA6TszCq5AWpLLs1D95VNPZyAMYom2xtztrlTZ1OKFJ7O2g6Kv4UHeaBEi5QCrVICsWSOaDZC6cii2wKKK7Y6BC0bFgcip/1HCd2FHFMyGjBAOAamhJ2k+tLbH1QkOhw+h/CsR6JGWwQKsEzKq5FDxTEv4VzWtmpCK70iBSAVOT0qG70UCHwCnOqZR0Y+VHQBHgzwRWth1Qj0LS0jOHQZqwR2EW9fAvND2mBM2PKmsIDOuKKEkka3VlF8P9kUquLWH4XxADJAX3q0SrugwRSK/sDNNDKquTA+7CnyxiqNErKpP2Zt3k7y4uyv8A04Y9xou10+yj8MMNzL7nirpZ2tlMRuChj91uCPpTKPT4QMJGv0FN4weQpcNqg6WLf763Fkgbc1lMD/lbNXJ7VUOEUfM1sLZfDz1oeJG8rKn8Pb7MuJ4vdo8j8qjNoHXMEiSj0Xg/gauncIqbNw2+mKX3VhZsWL4BHnjms8SZllopkCqszZwCpwfb2phhWGAKD1DTbldYkvv8K0EYTZ1Mpz9o/IUVAwOPbrUnGnRaL2VkF3GCMYpO9mA2M1bJrMSRZA5oT4HPUc0KGTJ3iEhwOtF20ODgjiobSHdLuzgUzWHByGzTJCtmbiNGjwBQ00Q2eFaNRd4xWNwiBB8qIhWb9xG+01mBsJ4qK1SJHdWwNxodoxjCjikaLJ8HrkgJxzW2ngKMkc1A2VTmiLHmLJoUEG1WETxgeYreKMxWuM8Vrc5LVlHDN8Mr5cDLY6Jnpu/pWSsLa9kFpMfiMepqw2ERZs5wBSmOCGFt8atKf3mO1f61PBeTvI0aOIwP3Vz/ABp0iUnY+mcLHjINCaewa6fLDbt6YxW8SSMnjuJD/t/pWYYmSct38jKfuM/9Kf8Asl6CpEgc4wkob98dPxqVLYDOwSJjrskxQjXDISc9fU5qI3iEkEbCep8qo5ktRmLdj0nm2++DUyofuyO232XrSmXWEs4w1yQIener9n6+laHVYo87Gxk5PNI5qIUmxwY2b7W78qjeKNRmaUnPlmksusK3RqgfVC5zih5oroGjJ9eZJIkghGBkE486SWybXKv50cJDMXPUDpQ0ysrhx5dam3fJ1Y+I0Mot/d4xWdlCpdMqdM1KL1SORWTNRHDJheBRFncklgeoqJQqJ4q2sVUyE+dZMZrgbIe7XIoK7cg4c4JokZAwKDuBnc784pmTQrv3I281qH2rluazehXZQor0cQbwnmpssjDqHTk4rFnIAzRjpQ88oS4WFhwakh7tJyfM9BmsEi1GbuGBI4HWoNFtrjS2uoL1GdJpO9S6Ubg2R97zB/KitRhWaNh1OKfWce61tpCSMxLyOo49apiIZuKZBBprzp3qSx7fbn+FEw6RsOd4GfTFMobf0VSfUjB/EUSqFegz8iT/ABFWUSG7FvwTLxmQn93NSLbKT99fYUa0jgYCjHzFRStMwxtBHn4sY/KmSQuzBvhoX296rgHjOaGuNLADCKfYP84/pRpLtncEUDo3PSsLDwC7ZzgYXj+FFwQNiq6lplxc28lmzbYZfDJk+J188Dy+dK3uDuxuq/yxIqHYAiICSV8ziuZlsvXF+SqpFYMOWY+tExSH1papo2CuVGY705h3TluhbA/Ct50BJUDg1BaMotP+8miJGXCnOCa6o/qXj0L8GOTuz0qQp71i9yYWdBll/OhYLnvYlYnB86xRDG4Usi4869AWhddx60T3YyoY8VDc+OQBeoo0LYwM+VyhzURzLC27FB3DvEi4XGa1mkYBADgN1o2DQFk8EwUnOKlTCHexoWRGF1ktk1tKSyMtKUF+qT5vY+7Ocnp7VIoLXkfOGxS//A1NHbxAjABpuUJvImXnC80WBMIK9d3nVl0eVRp0KyAEbAPwqvToxOQOKaWDD4CPz2lh+dGD5J5uhys8S/Ycr9a278no6GkNxKR0NCyX5VsbjVvLRza2WlizdGT8awxYthpgPkaqn612/eNeOtc5zQedG0LM80fjKkkg4K461qbqBCCMNVVk1WRujH8aiN670kvyQaUO9T1ANGyIedp6fKufK7s4yDkdcVaYmLRSE8nY38DVG1KG5nwkE7RJ97HU1zylu+Rugi91eCzdU5kZmwQnISrBZsJFBU5B6Gq3baegg2bR9eTTvRoXtkS3lfOWJX5elK0ukKi12GnM1sm5gEI3E0dFa20SNgl9vvUEdhdSbQZtsKgeEDkjFMreC1hXAU5q0UW2F0lj3/iRdvtSaXQbxZG7r7Oat0jjcBFyR1rP7X0o0HdorjSsZVGDXgc3PgVmPsM1PqtzZaJZ/GamSNv3F61SLj9K8QkMekaYrYzgswBNVWNvsEssV0Wm5vbWWb4YXVv3ynDI0gDA+9Ku1PaLT+z6wm6kEzOPAkB3HPv6Vw/Xr9tX1y5v51RJLiQuQvOK20+aIRvFNPt38sZBnp703jQrys67+tb5NMOsXrafYWjcx99cbnfjIGAOtO+y+/X9Nhv7eS3bvkz3XeYcH5eVfPt3d97sTlY0+yuelE22qXdpax/CzyQtG5KtGcMPrWcYsCySR3rUuzt/JfRym3YRKOSnODRFrF3cpEgYMOm4Yqj9iv0t38ASz1uJrxEGO/T7ePceddmtntdWsorlY9ySqGBxg80Hj+DLP9KvKp2BVPiOcUTpQ2WpjJyQzZqPWbdtPuBg5BH7M0PossoEhuVAYyHgehxU4xqVFMjThYTdcUnun8dN7qkl19ulmSQBPN71H8T71BcvgsB1FL/i1KsRnCHxHoBUasMmNlnPrRcDnw89ar63kRCkTJg+hou31izN1DarKTNJ9kbfalcGTstETBbKZj1ET8/Sql36I438EnAHrVlZj+rrg/8ASb+Fcn1cajHrNvcsGNsjg+E/jmmjFMzZf7YrUkl2qXcEQ+3tLL+OKX20/ClTkcVFaSSXXa4RqpMccaLu9CTmhBKzUdbillFoix5YhQDmpI4l8LGTGfKstcIqIjJtd/CAaysDN4mIOPJaquyhl0ER3qclvL0rYSyeooUtJAxZucngVsL4/wDtX/KmUjUco/TTZ36SLdiWQ2oOySL90+Te4rkyFO9QKdrj0r6U1FYdV0+Sw1OEzQOCu6Ph1HqM1zG9/RYrGb9Wa5byhVzFHOvduT6E9K6tkybi0USR3eAQt3TheQ2zxfjSyRG7wKpLEnge+atcnYXtZASG0xpVB5aBww/jW8vYnWo4leHTbuSZtpIMe35j6VuPoORClmQGjmjxIDz4ulDB1t5GjXxDdyTVrh7I9oWk3HS3iRjkd66jH1JrK/o41WaQ/FXdlbqeT+03n8FrNr6amV+KXbIjxnaRyMdf/wArv/6Ou08Gp6YkSTbo7dMSFsAxY/e8j8xXP9N7CaTaSIbu7ub5R1jwIlJ/+2KvOiQ2yyw2kUEVtG58EEShR8yPP60nlS4QdL7LTLFDqTLdS5ES8RBjjI9TQmoJZylFhdTg4fYcc8EUWulD4pZHle4Tbykp4BoXtUkK6Ue7KxMpyNvBB8vzxUoyuXI7/WgOdgy5FI7o+NvaitOvhewy58MkZw6n7pqiaz2n1Cy1S63WgksRkRso8QIHX3FCcXJguhlI292ahr6IS2UyY5ZGH5Vixure6tkaC4SYlQXKHoflRP3ag24yG9FK7PxMbdQ25mzg45xVz0yxAuYptoHdg8486WywiLU7LusJHuYsqDAPH9aa3uqW2l2jTXDBVXnA6sfb1NUlK+vZJD64kCadcDjPdHHvVF1G5mVP+UhWRzzhq2h7RXF3pmvyzAI0casifuDjiqW+v3B8h+NLHE7sZVRcYNSja334KBeqt5U57M6hDd65aRoQpkcE59q5RLqM82fEeetW39FheTtJby4JSPJbPIFP4a5CmfQl0YUG5XDyYwoPOKgilc7WaUofNdvFL5p0S4FzgqAuOOlEw6p3uD3YYEdQeKW1Y5J8R3k7fEcqreFhRfe2n75+ppJJexXjhYfBsbk+tEd7N5pbn6UqkFo2eylkBZU2Ki8H6Ukm4GHjVh7inYv9a1GMfA2MdtEw4e4bkj5Cgb/T5bS3VpW7xseIp6+wp22zWJ3iiYEFBg9QOKiWKNFCruwOniNSk56KaiZwOtLbC0jVlUDAUdMdK04r0koHpQz3CjoRQAEgqOle7KT91r11faixWOJB3bN0GaUXWqpAmR4z5geVes9XAgf4hQY358f2TWujdnUBeNfIhhbbGDksOciodZVpLaJrsJtSYEFR9rg4z9ap2mdoopJlgicRleuGwcewonVtRvNW0y+tVtriyHAhncghm8jgHI/CnhL6BomNnDDqNzdRPjvkxIg9fWkWr2aSo+VBz196W6d2tlE8Vlqdo0V4x7uTHR2HHArPaTWxYTW9rj9tPlueioP5+1Vd2idC7Q9Ht9Pe4ljCiWQ4wD9kCmxI2UnkkO3epINDWevqbz4K7B3n7DoOp9DUskG+RlL0G306R3doGIDNLtUZ68Ggr/UNO1m8WzRt08Dgo56E+YFVrtFrEdzeFLNWypIM5JyfUKPKi9MsDDZGfGJNuR61SOOopskx5c6PNJbaiLVN0tzGI0jUcvj2qvf8E6/jc2nSqvutWns5e6kqWby5e7AZ/CMNtx/GrrE/aeQCSKEMp6F5MitGdBim0css+xbxtv1JpFX93bjP1pppz/q/TWeyHcuk2FIHLL/Or1dabrN1tbUVWQr5KcKKrOqW0VjtnvZTIm7aI41AI+XtQnmvgZKuWM7XWb2ZE75cxbeTnrRtlrlmzZ+ICbPtLu4rn97qEkyMqsyQ44jU8ke5pesMk7YwVWoqF9geePo6pHr2nXM3c2t1C8nmM4x9aZxyrt8V4eenArkDJa6fGGuWCk8qByzfKh3124ziKNQg6B5Dmm8fwVfkH0jLcQ2MOINyxr0QIeKRaxqS3kbQWXiuSNyqW5H/AIppp2vWt1AwvHWCRcBlkyvJ9qlm0q0E3fQ24Ep6Oq8n60HZ09HK7zWL/TCU1O1lgP76DetAzdqoiMrPGfY8V0rVYO4jne9ti9ui53KpZjz+7iqlqfYeLUWEsawqh+4EwQPf3rWgFVk7TJs/xIyfXdUEWspKMI7zNnolMbj9HNxBPugVZU/dK8/jQEfZ+Kzmktk3i6jGXijPiHpmmk4hSNJPi55IlaLurc9QD0+ZoxNPvY90jzpNk/s124IojTrO7+GZ9Qh+ERTjNwyjNO4eyktzsfnAOUKSeGpPkNJCrR2ie73Iid6nhJx4l+dWDtBNfx6FdvCI+6ijDnrvyPyo2w7N3Rinjuo0jUjEc1ucN9fenNzpG3s5d2DMZGeBlZnHiOR54rRTvkzOeWGqafLLHqtzEnxXdhVY+Xv86C7Sa3ZXFj372wkKTKArcMMnqD60g1K3e2HcoeYTls+tKLu6knCqxJCnIB9avHG7sRtUW6eRfhg1udyFQVGOfrQunQ29pM883iupOeeiD0qspqF0M4lYZ61Fc305bcZTk1TxyfsTgZazb2dzfiSHwSbv2gHRh/WjJNWtrdQC24j7tVZ53f7TE1CWOc55ptLSTF4Omfoqvn1PtvvnYqkdpJgDy6DNdfbc0rFJGRVHDqmSK4j+hxXPaGaUOYo1gIZgM7uR4avXaztnrCQTpoUmnqqMYjumCzbgfQ8Y981KWO5Uh1KkO+1faWDRoYoM/GTMvJDbdvHBP9K5Nreoy3E5udSlRWbkCQ4/AVXr7VNbld5ZhMCx8T7M5Pz9aTSSNLKxldmdjyzHOTTRwe2QknN/yH8muW0ZOyBpCfMnA/v6VHF2meN13Wquo65fGfwFIj+X9+dezV9Ih0iPotV0u4kZ76zuYmZv8SGQPgHywcU+tbHQZ4RJFqVvIp85Ju5YexUiqFnOPasgZHVT88GhrFgcEfU95pNtqCRi4A3QlTHIrHcrex/sVHFeaho85jmPxViOso/xE+a+fzH4U6MY7oJk7Sck+oxQ6wsJBJv4DECouFo6rJdL1ay1aAS6cyyI3QM238sH+/SsXlrdPkW6JDIcHeHDfMYYY/OkeraZHJNLNprC2uQVO6LGG/1L0/nWsXaw6Tvh7QjlHCJcRLuV8+XsfapuLRqGkkxbUIrOe0vIu8XImEQaPPmCVPB+eKIbQ7eVCC7hjx3ikA/SioLp7yAS2kkEsZ5z3hOfwqCX9aRgmGK1cHqoldT7eXrQT+g5A5OzduLOOK+Y3yJ1a4Vc/XHH5VtawLDCDpsAZQcbQQi/nRuniWW3ik1SHuLrb+0jSTeqn2b0oqTTrZ5Y59rLLHypEjD8s8/WtqgWL/1pCb8aekirdFcsmGwv/djH86m/Vh7xpty98w5ZUzuHpXr6cWYzsaUMwGEXJ59fao4HvlnDh7aOzA3N4izH2x0FD3yE5j2psILu/mEke052Boxgg+4qlXHZi4O5rOSG5UHybaa6pqum/wDEFxNqOhSz2N0ng/5mEqs4+RGCPnSUavrGgBodR7OW8iA8NaoFDfIHI/OnjJ2K7OY3GjanbpulsLhB+8Y8r+IpbLYXrNj4O4+kTV12TtxbqBnTmhY9Ue36f7cihou17XM3Et5CvUdzal8/ioqimxWjmNt2f1e5O2LT593+cbafaX2Ot4boJr0tyzcEW9kgb/cx6fQVeo+1r/tIbWwvbt4zhnvTHAoPvjJ/KqX2p1+7nJiElnG0nMsdnGeP9Uh5b6U6mmL/AKH69qlp2euhaaChjzFtwceAHHQj73vVR1FPiLaK96uSyOfccjn61EwLftJmIJGBnz9gKJso5pUlikAWKZQAP3W8v6fUULS5E2SYsS5uI4zHDNIqMQSobgkU00zXrizZluray1GE9Yr2AOPoeq/jSwQlM7vI81qwwMVQdju81LsxeElez01g3/xL4sPwfypTImlf+m9z/wBwFBucvWhomCwbQfYhZ/8AUSKMS5VFwiqo9AopWmT1NEIfDWsx9ZNKwWVcqTHgfLj0oeORDEIjw4XLc8kmpGKLbiQ7VZk54JBz7f35ULsSMSOjgeIZAO7P1x+VSLA8ESJOzSqSyt4gTweOtDoqlLtrmFCvxB8Mg6jAyflyMUbesVJZT4doGzPkeP50qgu2mQKu3c7Mc59W54z/ADrDIFl0m40+4e60C8+FcEMYHG5HHoBn8KcWPbHTnmgstRuIrTUn4MB4yceWeMVHBODGAMM2dxVjwQPQf0oDUdIsNWhgXULWCVY4t28x5ZMDPhOMipvHZmWy4luZIisNup3A8mbafoQDS9BqtnaxQ2lnFM2/xyXF3uyD1OQOtU2xl1zsyT8HM2q6dHx8JcNiRB/kf+Rq36J2r03WYd9u0iSgZeOYbWQ+h/8AFJq0ChtELcECZcSHqGb8q3XTrVHeWOMRu5y5XKk/Ol+qp8fYyWwF6u8f4tm2x1z0Kucc/jS5I9X0/Tbe00+xuLpYiFMl/qCs5Xzbdzz7VkAM1CWW3vIYI7Z5oX+1PG6bYj7qSPyqG1trxbieZtUju7ZV4s1hXw5/PPp0pnawWzYE29ph5Svn+HFSrpNglzNPBZ28E84AlmiiCvJjpk+dZRBZT7K0sNcV5bmwnsEzjF1bbC3vgnitrrsPpcrpJH30ZXoUmYA/MA8091W4XS+7zBPN3sm0fDxF8e746CluqXmraeTdwXNiLMRsWiMbs+fXJYAD04peglC7dWtho8a2UMa3GoS8DnJjX1I/e9q5+YdkncxKJbgnlR0T5mrl3Ml3JeXtxHcRMWJe4uYm3Tk9FU9D/pGBjOfWhLe0RThI8KT42xyxqfl1PNz5mnyJ7LSwj95L+0kP3z0HyFMY4MXEAVAQr7j6H+zijZdsa4SJ5WY7RHGMkn0r15bXun3sHxtlJbrdQSZWQYKgEcjnjBxQxylOXIuKGSUrkUzUkEc80Y6bz/GlzkUbfE99KrHxFutAYz1r0V0d7IW65rWpXTFRcjqKYBJF9rFTR421DF1zitxwMCgY+tGl2hiQMAbVHqaSPaPcS73bYFPKKxwT60ydd0s4clQzYQY5FaSNHNL3CSBW3EfZ5wBUyyFl0zxJsZidvi468Dp/fpQWmxmJLZvtKFHA9MZ4/Gj9UXFrc+LBEWASfXI/nWO62tGkYxt8gMef9P4UQogMskL7ypLMCCTxU+xhCiSN1AB+XGfyzUrxiRFkJyqN4g3OfasqFkjEhyN4zjGT9P786BhfNF3Ns0UmW8BbrjoKVz9m7bUZ5J27yC4QLsuYGKOGA604nKtHtWPonibPU8cfnRcKKLfcNpznx9AaFhEtr2i1fs+NmtxvqFkDsN9br+0Xn76ef0/Crjp2r6fqVulxZXMcsTDIZf5+hpLNbLcQMkmyNJMbeMY/s1V7Ls88Nw13o9+bWZHJMRXMMnzHp1/KpuBqOhX0wmhaOJykhXwuF3hT8qWS3l/pek7ZRfarcBsYSFVY5Pl5YHzobTu1Pw22LXIUsWyB324GEny5HTP94qzrIrr3iMGUDqGyPp60nKAwOztop0DzSybmUExkbPmDUWoabo9lv1O5t1EiIASMnOPLaTjP0rNzJJKzpBHsPOJemPlUEtkLiCKPU7h7gxjGM4z86DaqgNNlB1R9S7S6kO4heRIziO3RuI19WPQVPYdidRuLgS394ttbYIFvGAxPPXNXGTU9K0hGjcwWyKM7FxuP0rn2v/pFuprqWy7O2BlYSFRM3K/QCpxx2Qj+NFPaRd7PSNJ0ra8UcZdTnvpm5B9s1Rv0h6/oeoy28YuGW6tge7lXoDnkemOKXxdke02uz99r+pTQKV3bc9PbHlT7Qv0c6LHZTGZZbosSgklOQcjgqB75rohiSLUjkmoyQyTkwSq4PJx/Ggc4qy9pNCOk3ckTwgBHwHUcMPI1X3jQdK6EybIc7qzNjCjzrYBU8qgdiziiYkBx0r2K9xXtwoGP/9k=',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-es-susu',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Es Susu',
                price: 6000,
                badge: 'Menu WR. Kiskinda',
                description: 'Es Susu dari WR. Kiskinda.',
                image: 'https://jagel-media.sgp1.cdn.digitaloceanspaces.com/api/listimage/v/Es-Susu-0-9015e7a3ac696898.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-es-teh',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Es Teh',
                price: 4000,
                badge: 'Menu WR. Kiskinda',
                description: 'Es Teh dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2013/07/25/12/06/drink-167053_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-lemon-tea',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Lemon Tea',
                price: 5000,
                badge: 'Menu WR. Kiskinda',
                description: 'Lemon Tea dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2014/12/11/02/56/lemon-tea-563799_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-jus-semangka',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Jus Semangka',
                price: 10000,
                badge: 'Menu WR. Kiskinda',
                description: 'Jus Semangka dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1568909344668-6f14a07b56a0?q=80&w=435&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-jus-melon',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Jus Melon',
                price: 10000,
                badge: 'Menu WR. Kiskinda',
                description: 'Jus Melon dari WR. Kiskinda.',
                image: 'https://images.unsplash.com/photo-1589581858172-7dcaf2f8a63d?q=80&w=446&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-jus-nanas',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Jus Nanas',
                price: 10000,
                badge: 'Menu WR. Kiskinda',
                description: 'Jus Nanas dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2022/06/01/08/57/cocktail-7235144_960_720.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-jus-wortel',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Jus Wortel',
                price: 10000,
                badge: 'Menu WR. Kiskinda',
                description: 'Jus Wortel dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2018/06/27/11/49/smoothie-3501407_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-jus-tomat',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Jus Tomat',
                price: 10000,
                badge: 'Menu WR. Kiskinda',
                description: 'Jus Tomat dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2023/02/23/09/39/cocktail-7808331_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-ice-coffee',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Ice Coffee',
                price: 8000,
                badge: 'Menu WR. Kiskinda',
                description: 'Ice Coffee dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2019/01/02/04/23/food-3908006_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-milk-tea',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Milk Tea',
                price: 7000,
                badge: 'Menu WR. Kiskinda',
                description: 'Milk Tea dari WR. Kiskinda.',
                image: 'https://cdn.pixabay.com/photo/2020/07/25/14/21/coffee-5436909_1280.jpg',
                fallbackColor: 'C85A32'
            },

            {
                id: 'wr-kiskinda-temulawak',
                warung: 'WR. Kiskinda',
                warungTagline: 'Aneka makanan rumahan, olahan ayam, nasi, mi, dan minuman segar',
                name: 'Temulawak',
                price: 5000,
                badge: 'Menu WR. Kiskinda',
                description: 'Temulawak dari WR. Kiskinda.',
                image: 'https://jagel-media.sgp1.cdn.digitaloceanspaces.com/api/listimage/v/Es-Temulawak-0-5976030d03b934a7.jpg',
                fallbackColor: 'C85A32'
            }
        ];

        const WHATSAPP_NUMBER = '6287866192268';
        let cart = {};
        let currentCategory = 'all';
        let searchQuery = '';

        function formatRupiah(amount) {
            return 'Rp ' + Number(amount).toLocaleString('id-ID');
        }

        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bgColor = type === 'error' ? 'bg-terracotta-600' : 'bg-paddy-900';
            toast.className = `${bgColor} text-white px-4 py-3 rounded-2xl shadow-xl text-xs sm:text-sm font-semibold flex items-center gap-2.5 transform transition-all duration-300 translate-x-10 opacity-0`;
            toast.innerHTML = `<i data-lucide="${type === 'error' ? 'alert-circle' : 'check-circle-2'}" class="w-4 h-4 text-citrus-400 shrink-0"></i><span>${message}</span>`;
            container.appendChild(toast);
            if (window.lucide) lucide.createIcons();
            requestAnimationFrame(() => toast.classList.remove('translate-x-10', 'opacity-0'));
            setTimeout(() => {
                toast.classList.add('translate-x-10', 'opacity-0');
                setTimeout(() => toast.remove(), 300);
            }, 2400);
        }

        function setCategory(category) {
            currentCategory = category;
            document.querySelectorAll('.category-tab').forEach(btn => {
                btn.classList.remove('bg-paddy-700', 'text-white', 'shadow-sm', 'active');
                btn.classList.add('bg-ivory-100', 'text-stone-700', 'hover:bg-ivory-200', 'border', 'border-ivory-200');
            });
            const mapId = {
                'all': 'tab-all',
                'Nasi Pada': 'tab-nasipada',
                'Jeruk Jumbo Krosok': 'tab-jeruk',
                'Warung Nayaku': 'tab-nayaku',
                'Kopi Pinggir Jalan': 'tab-kopi',
                 'WR. Kiskinda': 'tab-kiskinda'
            };
            const activeTab = document.getElementById(mapId[category]);
            if (activeTab) {
                activeTab.classList.remove('bg-ivory-100', 'text-stone-700', 'hover:bg-ivory-200', 'border', 'border-ivory-200');
                activeTab.classList.add('bg-paddy-700', 'text-white', 'shadow-sm', 'active');
            }
            renderMenu();
        }

        function handleSearch(val) {
            searchQuery = val.trim().toLowerCase();
            renderMenu();
        }

        function renderMenu() {
            const container = document.getElementById('menu-sections-container');
            const filtered = MENU_ITEMS.filter(item => {
                const matchCat = currentCategory === 'all' || item.warung === currentCategory;
                const matchQuery = !searchQuery ||
                    item.name.toLowerCase().includes(searchQuery) ||
                    item.warung.toLowerCase().includes(searchQuery) ||
                    item.description.toLowerCase().includes(searchQuery);
                return matchCat && matchQuery;
            });

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-16 bg-white rounded-3xl border border-ivory-200">
                        <p class="font-serif text-lg font-bold text-paddy-900">Menu tidak ditemukan</p>
                        <p class="text-sm text-stone-500 mt-1">Coba kata kunci lain atau pilih kategori warung yang berbeda.</p>
                    </div>`;
                return;
            }

            const grouped = filtered.reduce((acc, item) => {
                if (!acc[item.warung]) acc[item.warung] = { tagline: item.warungTagline, items: [] };
                acc[item.warung].items.push(item);
                return acc;
            }, {});

            container.innerHTML = Object.entries(grouped).map(([warungName, group]) => `
                <section class="space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 border-b border-ivory-200 pb-3">
                        <div>
                            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-paddy-900">${warungName}</h2>
                            <p class="text-xs sm:text-sm text-stone-600 mt-0.5">${group.tagline}</p>
                        </div>
                        <span class="text-xs font-semibold px-3 py-1 rounded-full bg-ivory-100 text-paddy-800 border border-ivory-200 self-start sm:self-auto">
                            ${group.items.length} Menu Tersedia
                        </span>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                        ${group.items.map(item => {
                            const qty = cart[item.id] || 0;
                            const fallbackUrl = 'https://placehold.co/800x600/' + item.fallbackColor + '/FFFFFF?text=' + encodeURIComponent(item.name);
                            return `
                                <article class="bg-white rounded-3xl border border-ivory-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
                                    <div>
                                        <div class="relative aspect-[16/10] bg-ivory-100 overflow-hidden">
                                            <img src="${item.image}" alt="${item.name}"
                                                 onerror="this.src='${fallbackUrl}'"
                                                 class="w-full h-full object-cover hover:scale-105 transition-transform duration-500">
                                            <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full text-[11px] font-bold bg-ivory-50/95 text-paddy-900 shadow-sm">
                                                ${item.badge}
                                            </span>
                                        </div>
                                        <div class="p-4 sm:p-5">
                                            <div class="flex items-start justify-between gap-2">
                                                <h3 class="font-bold text-base sm:text-lg text-stone-900 leading-snug">${item.name}</h3>
                                            </div>
                                            <p class="text-xs sm:text-sm text-stone-600 mt-1.5 line-clamp-2">${item.description}</p>
                                        </div>
                                    </div>

                                    <div class="px-4 sm:px-5 pb-4 sm:pb-5 pt-2 flex items-center justify-between gap-3">
                                        <span class="text-base sm:text-lg font-extrabold text-paddy-700">${formatRupiah(item.price)}</span>

                                        ${qty === 0 ? `
                                            <button onclick="updateQty('${item.id}', 1)"
                                                    class="inline-flex items-center gap-1.5 px-4 py-2 rounded-2xl bg-paddy-700 hover:bg-paddy-800 text-white text-xs sm:text-sm font-bold shadow-sm transition-all active:scale-95">
                                                <i data-lucide="plus" class="w-4 h-4 text-citrus-400"></i>
                                                <span>Tambah</span>
                                            </button>
                                        ` : `
                                            <div class="inline-flex items-center gap-2 bg-ivory-100 border border-ivory-200 rounded-2xl p-1">
                                                <button onclick="updateQty('${item.id}', -1)"
                                                        class="w-8 h-8 rounded-xl bg-white hover:bg-ivory-200 text-stone-800 flex items-center justify-center font-bold shadow-xs transition-colors" aria-label="Kurangi">
                                                    <i data-lucide="minus" class="w-3.5 h-3.5"></i>
                                                </button>
                                                <span class="min-w-[24px] text-center text-sm font-extrabold text-paddy-900">${qty}</span>
                                                <button onclick="updateQty('${item.id}', 1)"
                                                        class="w-8 h-8 rounded-xl bg-paddy-700 hover:bg-paddy-800 text-white flex items-center justify-center font-bold shadow-xs transition-colors" aria-label="Tambah">
                                                    <i data-lucide="plus" class="w-3.5 h-3.5"></i>
                                                </button>
                                            </div>
                                        `}
                                    </div>
                                </article>
                            `;
                        }).join('')}
                    </div>
                </section>
            `).join('');

            if (window.lucide) lucide.createIcons();
        }

        function updateQty(itemId, delta) {
            const item = MENU_ITEMS.find(m => m.id === itemId);
            if (!item) return;
            const current = cart[itemId] || 0;
            const next = current + delta;
            if (next <= 0) {
                delete cart[itemId];
            } else {
                cart[itemId] = next;
                if (delta > 0) showToast(`${item.name} ditambahkan`);
            }
            renderMenu();
            updateCartUI();
        }

        function clearCart() {
            cart = {};
            renderMenu();
            updateCartUI();
            showToast('Keranjang dikosongkan');
        }

        function getCartSummary() {
            let totalQty = 0;
            let totalPrice = 0;
            const entries = [];
            for (const [id, qty] of Object.entries(cart)) {
                const item = MENU_ITEMS.find(m => m.id === id);
                if (item && qty > 0) {
                    totalQty += qty;
                    totalPrice += item.price * qty;
                    entries.push({ item, qty, subtotal: item.price * qty });
                }
            }
            return { totalQty, totalPrice, entries };
        }

        function updateCartUI() {
            const { totalQty, totalPrice, entries } = getCartSummary();

            document.getElementById('header-badge').textContent = totalQty;
            document.getElementById('floating-count').textContent = totalQty;
            document.getElementById('floating-item-label').textContent = `${totalQty} Item`;
            document.getElementById('floating-total').textContent = formatRupiah(totalPrice);
            document.getElementById('receipt-item-count').textContent = `${totalQty} gelas/porsi`;
            document.getElementById('receipt-subtotal').textContent = formatRupiah(totalPrice);
            document.getElementById('modal-total-price').textContent = formatRupiah(totalPrice);

            const floatingBar = document.getElementById('floating-cart-bar');
            if (totalQty > 0) {
                floatingBar.classList.remove('translate-y-32', 'opacity-0', 'pointer-events-none');
                floatingBar.classList.add('translate-y-0', 'opacity-100', 'pointer-events-auto');
            } else {
                floatingBar.classList.add('translate-y-32', 'opacity-0', 'pointer-events-none');
                floatingBar.classList.remove('translate-y-0', 'opacity-100', 'pointer-events-auto');
            }

            const clearBtn = document.getElementById('btn-clear-cart');
            const itemsContainer = document.getElementById('modal-cart-items');

            if (entries.length === 0) {
                clearBtn.classList.add('hidden');
                itemsContainer.innerHTML = `
                    <div class="text-center py-8 bg-white rounded-2xl border border-dashed border-ivory-200">
                        <p class="text-sm font-semibold text-stone-600">Belum ada menu yang dipilih</p>
                        <p class="text-xs text-stone-400 mt-1">Pilih menu favoritmu di katalog terlebih dahulu.</p>
                    </div>`;
            } else {
                clearBtn.classList.remove('hidden');
                itemsContainer.innerHTML = entries.map(({ item, qty, subtotal }) => `
                    <div class="bg-white p-3.5 rounded-2xl border border-ivory-200 flex items-center justify-between gap-3">
                        <div class="min-w-0">
                            <p class="text-[11px] font-semibold text-terracotta-600">${item.warung}</p>
                            <h4 class="text-sm font-bold text-stone-900 truncate">${item.name}</h4>
                            <p class="text-xs font-bold text-paddy-700 mt-0.5">${formatRupiah(subtotal)}</p>
                        </div>
                        <div class="inline-flex items-center gap-1.5 bg-ivory-100 rounded-xl p-1 shrink-0">
                            <button onclick="updateQty('${item.id}', -1)" class="w-7 h-7 rounded-lg bg-white text-stone-800 flex items-center justify-center font-bold shadow-2xs">
                                <i data-lucide="minus" class="w-3.5 h-3.5"></i>
                            </button>
                            <span class="min-w-[20px] text-center text-xs font-extrabold text-paddy-900">${qty}</span>
                            <button onclick="updateQty('${item.id}', 1)" class="w-7 h-7 rounded-lg bg-paddy-700 text-white flex items-center justify-center font-bold shadow-2xs">
                                <i data-lucide="plus" class="w-3.5 h-3.5"></i>
                            </button>
                        </div>
                    </div>
                `).join('');
            }

            if (window.lucide) lucide.createIcons();
        }

        function openOrderModal() {
            updateCartUI();
            const modal = document.getElementById('order-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function closeOrderModal() {
            const modal = document.getElementById('order-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        function sendToWhatsApp() {
            const { totalQty, totalPrice, entries } = getCartSummary();
            if (entries.length === 0) {
                showToast('Pilih minimal 1 menu sebelum kirim ke WA', 'error');
                return;
            }

            const name = document.getElementById('customer-name').value.trim();
            const address = document.getElementById('customer-address').value.trim();
            const notes = document.getElementById('customer-notes').value.trim();

            let lines = [
                'Halo *Kuliner Busungbiu*, saya ingin memesan:',
                ''
            ];

            entries.forEach(({ item, qty, subtotal }) => {
                lines.push(`• ${item.name} (${item.warung}) x${qty} = ${formatRupiah(subtotal)}`);
            });

            lines.push('');
            lines.push(`Total Item: *${totalQty}*`);
            lines.push(`Total Bayar: *${formatRupiah(totalPrice)}*`);

            if (name) lines.push(`Nama: ${name}`);
            if (address) lines.push(`Lokasi/Banjar: ${address}`);
            if (notes) lines.push(`Catatan: ${notes}`);

            const text = encodeURIComponent(lines.join('\n'));
            window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${text}`, '_blank', 'noopener,noreferrer');
        }

        document.addEventListener('DOMContentLoaded', () => {
            renderMenu();
            updateCartUI();
            if (window.lucide) lucide.createIcons();
        });
    </script>
</body>
</html>
