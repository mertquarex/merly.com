<!DOCTYPE html>
<html lang="tr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>Merly Ofis Yazılımı — Hüseyin Atabey | Gaziantep İşletme Yönetim Yazılımları</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Space Grotesk & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
    <!-- Tailwind Konfigürasyonu -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                    },
                    colors: {
                        obsidian: '#0c0a09',
                        surface: '#161412',
                        card: '#1c1917',
                        borderline: '#2e2925',
                        amberaccent: '#d97706',
                        amberlight: '#fbbf24',
                    }
                }
            }
        }
    </script>
    <style>
        html, body {
            background-color: #0c0a09;
            color: #fafaf9;
            overflow-x: hidden;
            max-width: 100%;
        }
        /* iOS Safari otomatik yakınlaştırma engeli */
        input, select, textarea {
            font-size: 16px;
        }
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0c0a09;
        }
        ::-webkit-scrollbar-thumb {
            background: #2e2925;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #d97706;
        }
        .glass-nav {
            background: rgba(12, 10, 9, 0.88);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border-bottom: 1px solid #2e2925;
        }
        .hero-glow {
            position: absolute;
            width: min(600px, 90vw);
            height: min(600px, 90vw);
            background: radial-gradient(circle, rgba(217, 119, 6, 0.14) 0%, rgba(12, 10, 9, 0) 70%);
            top: -140px;
            right: -120px;
            pointer-events: none;
            z-index: 0;
        }
        .hero-glow-left {
            position: absolute;
            width: min(500px, 85vw);
            height: min(500px, 85vw);
            background: radial-gradient(circle, rgba(251, 191, 36, 0.08) 0%, rgba(12, 10, 9, 0) 70%);
            bottom: -100px;
            left: -120px;
            pointer-events: none;
            z-index: 0;
        }
        .fade-in {
            animation: fadeIn 0.35s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .safe-bottom {
            padding-bottom: max(0.75rem, env(safe-area-inset-bottom));
        }
    </style>
</head>
<body class="antialiased selection:bg-amberaccent selection:text-white pb-24 lg:pb-0">

    <!-- 1. Yapışkan Navigasyon Barı -->
    <header class="fixed top-0 left-0 right-0 z-50 glass-nav transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <!-- Marka Logosu -->
                <a href="#" class="flex items-center gap-2.5 sm:gap-3 group min-w-0">
                    <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-gradient-to-br from-amberaccent to-amberlight flex items-center justify-center shadow-lg shadow-amberaccent/20 shrink-0">
                        <svg class="w-5 h-5 sm:w-6 sm:h-6 text-obsidian" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M17.25 6.75 22.5 12l-5.25 5.25m-10.5 0L1.5 12l5.25-5.25m7.5-3-4.5 16.5" />
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="font-display font-bold text-base sm:text-lg tracking-tight text-[#fafaf9] flex items-center gap-1.5 truncate">
                            MERLY
                            <span class="w-2 h-2 rounded-full bg-amberlight animate-pulse shrink-0"></span>
                        </div>
                        <p class="text-[11px] text-[#a8a29e] tracking-wide -mt-0.5 truncate">Merly Ofis Yazılımı • Gaziantep</p>
                    </div>
                </a>

                <!-- Masaüstü Menü Linkleri -->
                <nav class="hidden lg:flex items-center gap-8 text-sm font-medium text-[#a8a29e]">
                    <a href="#cozumler" class="hover:text-amberlight transition-colors">Çözümler</a>
                    <a href="#ozellikler" class="hover:text-amberlight transition-colors">Avantajlar</a>
                    <a href="#paketler" class="hover:text-amberlight transition-colors">Paketler</a>
                    <a href="#iletisim" class="hover:text-amberlight transition-colors">İletişim</a>
                </nav>

                <!-- CTA Butonu & Mobil Menü İkonu -->
                <div class="flex items-center gap-2 sm:gap-3 shrink-0">
                    <a href="#iletisim" onclick="openWhatsAppQuick(event)" class="hidden sm:inline-flex items-center gap-2 px-4 sm:px-5 py-2.5 rounded-xl bg-amberaccent hover:bg-amber-600 text-white text-sm font-semibold transition-all shadow-lg shadow-amberaccent/20">
                        <span>WhatsApp / Demo</span>
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3" />
                        </svg>
                    </a>
                    <button type="button" id="mobileMenuBtn" class="lg:hidden min-w-[44px] min-h-[44px] p-2.5 rounded-xl bg-surface border border-borderline text-[#fafaf9] flex items-center justify-center" aria-label="Menüyü Aç" aria-expanded="false">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" />
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobil Menü Paneli -->
        <div id="mobileMenu" class="hidden lg:hidden bg-surface border-b border-borderline px-4 pt-2 pb-6 space-y-1">
            <a href="#cozumler" class="block py-3 px-2 rounded-lg text-base text-[#fafaf9] hover:bg-card hover:text-amberlight">Çözümler</a>
            <a href="#ozellikler" class="block py-3 px-2 rounded-lg text-base text-[#fafaf9] hover:bg-card hover:text-amberlight">Avantajlar</a>
            <a href="#paketler" class="block py-3 px-2 rounded-lg text-base text-[#fafaf9] hover:bg-card hover:text-amberlight">Paketler</a>
            <a href="#iletisim" class="block py-3 px-2 rounded-lg text-base text-[#fafaf9] hover:bg-card hover:text-amberlight">İletişim</a>
            <div class="grid grid-cols-2 gap-2.5 pt-3">
                <a href="tel:05352250442" class="text-center py-3 px-4 rounded-xl bg-card border border-borderline text-[#fafaf9] text-sm font-semibold">Ara: 0535 225 04 42</a>
                <a href="#iletisim" onclick="openWhatsAppQuick(event)" class="text-center py-3 px-4 rounded-xl bg-emerald-600 text-white text-sm font-semibold">WhatsApp</a>
            </div>
        </div>
    </header>

    <!-- 2. Hero Bölümü -->
    <section class="relative pt-24 pb-14 sm:pt-32 sm:pb-20 lg:pt-40 lg:pb-28 overflow-hidden">
        <div class="hero-glow"></div>
        <div class="hero-glow-left"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="text-center max-w-4xl mx-auto">
                <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-card border border-borderline text-amberlight text-[11px] sm:text-xs font-semibold tracking-wide uppercase mb-5 sm:mb-6">
                    <span class="w-2 h-2 rounded-full bg-amberlight shrink-0"></span>
                    Merly Ofis Yazılımı • Hüseyin Atabey — Gaziantep
                </div>

                <h1 class="font-display text-3xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-[#fafaf9] leading-[1.15] mb-5 sm:mb-6">
                    Tek Kurulum, <span class="text-transparent bg-clip-text bg-gradient-to-r from-amberlight to-amberaccent">Aylık Aidatsız</span> İşletme Yönetim Yazılımları
                </h1>

                <p class="text-sm sm:text-lg text-[#a8a29e] leading-relaxed max-w-2xl mx-auto mb-8 sm:mb-10">
                    Tarayıcı içi <strong class="text-[#fafaf9]">localStorage</strong> ile internetsiz çalışan, tek tıkla <strong class="text-[#fafaf9]">JSON yedek</strong> alıp geri yükleyen, yeni kayıtlarda yedekleme uyarısı veren ve işletmenize özel uyarlanan B2B çözümler.
                </p>

                <!-- Hero CTA Butonları -->
                <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-center gap-3 sm:gap-4 mb-10 sm:mb-14">
                    <a href="#cozumler" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 sm:py-4 rounded-xl bg-amberaccent hover:bg-amber-600 text-white font-semibold text-base transition-all shadow-xl shadow-amberaccent/25">
                        <span>Canlı Demoyu İncele</span>
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M2.036 12.322a1.012 1.012 0 0 1 0-.639C3.423 7.51 7.36 4.5 12 4.5c4.638 0 8.573 3.007 9.963 7.178.07.207.07.431 0 .639C20.577 16.49 16.64 19.5 12 19.5c-4.638 0-8.573-3.007-9.963-7.178Z" />
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z" />
                        </svg>
                    </a>
                    <a href="#iletisim" onclick="openWhatsAppQuick(event)" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 sm:py-4 rounded-xl bg-card hover:bg-surface border border-borderline text-[#fafaf9] font-semibold text-base transition-all">
                        <svg class="w-5 h-5 text-emerald-400 shrink-0" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/>
                        </svg>
                        <span>WhatsApp'tan Yazın</span>
                    </a>
                </div>

                <!-- Güven Rozetleri / Temel Özellik Şeridi -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 max-w-4xl mx-auto">
                    <div class="bg-card/80 border border-borderline rounded-2xl p-4 flex items-center gap-3 text-left">
                        <div class="w-10 h-10 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"/></svg>
                        </div>
                        <div class="min-w-0">
                            <div class="text-sm font-semibold text-[#fafaf9]">Tek Seferlik Kurulum</div>
                            <div class="text-xs text-[#a8a29e]">Ömür boyu kullanım</div>
                        </div>
                    </div>
                    <div class="bg-card/80 border border-borderline rounded-2xl p-4 flex items-center gap-3 text-left">
                        <div class="w-10 h-10 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M18.364 18.364A9 9 0 0 0 5.636 5.636m12.728 12.728A9 9 0 0 1 5.636 5.636m12.728 12.728L5.636 5.636"/></svg>
                        </div>
                        <div class="min-w-0">
                            <div class="text-sm font-semibold text-[#fafaf9]">Aylık Abonelik Yok</div>
                            <div class="text-xs text-[#a8a29e]">Sürpriz yenileme yok</div>
                        </div>
                    </div>
                    <div class="bg-card/80 border border-borderline rounded-2xl p-4 flex items-center gap-3 text-left">
                        <div class="w-10 h-10 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 1 0-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 0 0 2.25-2.25v-6.75a2.25 2.25 0 0 0-2.25-2.25H6.75a2.25 2.25 0 0 0-2.25 2.25v6.75a2.25 2.25 0 0 0 2.25 2.25Z"/></svg>
                        </div>
                        <div class="min-w-0">
                            <div class="text-sm font-semibold text-[#fafaf9]">Offline & Yerel Veri</div>
                            <div class="text-xs text-[#a8a29e]">İnternetsiz hızlı erişim</div>
                        </div>
                    </div>
                    <div class="bg-card/80 border border-borderline rounded-2xl p-4 flex items-center gap-3 text-left">
                        <div class="w-10 h-10 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 0 0 5.25 21h13.5A2.25 2.25 0 0 0 21 18.75V16.5M16.5 12 12 16.5m0 0L7.5 12m4.5 4.5V3"/></svg>
                        </div>
                        <div class="min-w-0">
                            <div class="text-sm font-semibold text-[#fafaf9]">Anında JSON Yedek</div>
                            <div class="text-xs text-[#a8a29e]">Kayıt uyarı sistemli</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 3. Sektörel Çözümler (Filtrelenebilir Kartlar) -->
    <section id="cozumler" class="py-16 sm:py-20 bg-surface border-t border-b border-borderline">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-5 mb-10 sm:mb-12">
                <div>
                    <p class="text-amberlight text-xs font-bold uppercase tracking-widest mb-2">Sektörel Çözümler</p>
                    <h2 class="font-display text-2xl sm:text-4xl font-bold text-[#fafaf9]">İşletmenize Hazır Amiral Gemisi Sistemler</h2>
                </div>

                <!-- Filtre Sekmeleri (Mobilde yatay kaydırılabilir) -->
                <div class="flex items-center gap-2 overflow-x-auto pb-1 -mx-4 px-4 sm:mx-0 sm:px-0 sm:flex-wrap" id="sectorTabs">
                    <button type="button" data-filter="all" class="tab-btn shrink-0 px-4 py-2.5 rounded-xl text-sm font-semibold transition-all bg-amberaccent text-white border border-amberaccent">Tümü</button>
                    <button type="button" data-filter="foto_etkinlik" class="tab-btn shrink-0 px-4 py-2.5 rounded-xl text-sm font-semibold transition-all bg-card text-[#a8a29e] border border-borderline hover:border-amberaccent/50">Fotoğraf &amp; Etkinlik</button>
                    <button type="button" data-filter="guzellik_moda" class="tab-btn shrink-0 px-4 py-2.5 rounded-xl text-sm font-semibold transition-all bg-card text-[#a8a29e] border border-borderline hover:border-amberaccent/50">Güzellik &amp; Moda</button>
                </div>
            </div>

            <!-- Kartlar Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5 sm:gap-6" id="solutionsGrid"></div>
        </div>
    </section>

    <!-- 4. Öne Çıkan Teknik Özellikler (Bento Grid) -->
    <section id="ozellikler" class="py-16 sm:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12 sm:mb-16">
                <p class="text-amberlight text-xs font-bold uppercase tracking-widest mb-2">Teknik Güç</p>
                <h2 class="font-display text-2xl sm:text-4xl font-bold text-[#fafaf9] mb-3 sm:mb-4">Neden Yerel &amp; Çevrimdışı Sistem?</h2>
                <p class="text-[#a8a29e] text-sm sm:text-base">Her ay sunucu kirası ödemeden, verilerinizi yalnızca kendi bilgisayarınızda tutarak maksimum hız ve güvenlik elde edin.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-5">
                <div class="md:col-span-2 bg-card border border-borderline rounded-2xl p-6 sm:p-8 hover:border-amberaccent/50 transition-all">
                    <div class="w-12 h-12 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"/></svg>
                    </div>
                    <h3 class="font-display text-xl sm:text-2xl font-bold text-[#fafaf9] mb-3">Tek Seferlik Ödeme &amp; Ömür Boyu Kullanım</h3>
                    <p class="text-[#a8a29e] text-sm sm:text-base leading-relaxed">Aylık veya yıllık yenileme baskısı olmadan yazılımın tam sahibi olun. İşletmeniz büyüdükçe kullanıcı veya kayıt limiti engeline takılmadan yıllarca kullanmaya devam edin.</p>
                </div>

                <div class="bg-card border border-borderline rounded-2xl p-6 sm:p-8 hover:border-amberaccent/50 transition-all">
                    <div class="w-12 h-12 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="m3.75 13.5 10.5-11.25L12 10.5h8.25L9.75 21.75 12 13.5H3.75Z"/></svg>
                    </div>
                    <h3 class="font-display text-xl font-bold text-[#fafaf9] mb-3">Çevrimdışı (Offline) Hız</h3>
                    <p class="text-[#a8a29e] text-sm leading-relaxed">İnternet kesilse bile çekim, randevu ve kasa işlemleriniz durmaz. Tarayıcıda doğrudan, milisaniyeler içinde çalışır.</p>
                </div>

                <div class="bg-card border border-borderline rounded-2xl p-6 sm:p-8 hover:border-amberaccent/50 transition-all">
                    <div class="w-12 h-12 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m9-.75a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9 3.75h.008v.008H12v-.008Z"/></svg>
                    </div>
                    <h3 class="font-display text-xl font-bold text-[#fafaf9] mb-3">Akıllı Yedekleme Uyarısı</h3>
                    <p class="text-[#a8a29e] text-sm leading-relaxed">Her yeni kayıt eklendiğinde anlık yedekleme hatırlatması çıkar. Tek tıkla <strong class="text-[#fafaf9]">.JSON yedek</strong> indirip güvenle saklayın.</p>
                </div>

                <div class="md:col-span-2 bg-card border border-borderline rounded-2xl p-6 sm:p-8 hover:border-amberaccent/50 transition-all">
                    <div class="w-12 h-12 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight mb-5">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18.75a60.07 60.07 0 0 1 15.797 2.101c.727.198 1.453-.342 1.453-1.096V18.75M3.75 4.5v.75A.75.75 0 0 1 3 6h-.75m0 0v-.375c0-.621.504-1.125 1.125-1.125H20.25M2.25 6v9m18-10.5v.75c0 .414.336.75.75.75h.75m-1.5-1.5h.375c.621 0 1.125.504 1.125 1.125v9.75c0 .621-.504 1.125-1.125 1.125h-.375m1.5-1.5H21a.75.75 0 0 0-.75.75v.75m0 0H3.75m0 0h-.375a1.125 1.125 0 0 1-1.125-1.125V15m1.5 1.5v-.75A.75.75 0 0 0 3 15h-.75M15 10.5a3 3 0 1 1-6 0 3 3 0 0 1 6 0Zm3 0h.008v.008H18V10.5Zm-12 0h.008v.008H6V10.5Z"/></svg>
                    </div>
                    <h3 class="font-display text-xl sm:text-2xl font-bold text-[#fafaf9] mb-3">Çoklu Ödeme, Yevmiye &amp; Vergi Muhasebesi</h3>
                    <p class="text-[#a8a29e] text-sm sm:text-base leading-relaxed">Nakit, IBAN (dekont eklemeli) ve POS tahsilatlarını ayrı ayrı takip edin. Personel yevmiyeleri, malzeme giderleri ve aylık stüdyo/dükkan vergilerinizi tek ekrandan net kâr-zarar tablosuna dönüştürün.</p>
                </div>

                <div class="md:col-span-3 bg-gradient-to-r from-card to-surface border border-borderline rounded-2xl p-6 sm:p-8 flex flex-col md:flex-row items-start md:items-center justify-between gap-5">
                    <div class="flex items-start sm:items-center gap-4 sm:gap-5">
                        <div class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amberaccent/20 flex items-center justify-center text-amberlight shrink-0">
                            <svg class="w-6 h-6 sm:w-7 sm:h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9.53 16.122a3 3 0 0 0-5.78 1.128 2.25 2.25 0 0 1-2.4 2.245 4.5 4.5 0 0 0 8.4-2.245c0-.399-.078-.78-.22-1.128Zm0 0a15.998 15.998 0 0 0 3.388-1.62m-5.043-.025a15.994 15.994 0 0 1 1.622-3.395m3.42 3.42a15.995 15.995 0 0 0 4.764-4.648l3.876-5.814a1.151 1.151 0 0 0-1.597-1.597L14.146 6.32a15.996 15.996 0 0 0-4.649 4.763m3.42 3.42a6.776 6.776 0 0 0-3.42-3.42"/></svg>
                        </div>
                        <div>
                            <h3 class="font-display text-lg sm:text-xl font-bold text-[#fafaf9]">İşletmenize Özel Marka, Logo &amp; Karşılama Ekranı</h3>
                            <p class="text-[#a8a29e] text-sm mt-1">Yazılım tamamen sizin markanızla açılır; renkler, hizmet kalemleri, personel rolleri ve teklif şablonları birebir size göre uyarlanır.</p>
                        </div>
                    </div>
                    <a href="#iletisim" class="w-full md:w-auto text-center shrink-0 px-6 py-3.5 rounded-xl bg-amberaccent hover:bg-amber-600 text-white text-sm font-semibold transition-all">Özel Tasarım İste</a>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. Nasıl Çalışır? -->
    <section id="nasil-calisir" class="py-16 sm:py-20 bg-surface border-t border-b border-borderline">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12 sm:mb-16">
                <p class="text-amberlight text-xs font-bold uppercase tracking-widest mb-2">Kurulum Süreci</p>
                <h2 class="font-display text-2xl sm:text-4xl font-bold text-[#fafaf9]">3 Adımda Kendi Sisteminize Geçin</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-5 sm:gap-8">
                <div class="bg-card border border-borderline rounded-2xl p-6 sm:p-8">
                    <span class="font-display text-4xl sm:text-5xl font-bold text-amberaccent/20 block mb-3 sm:mb-4">01</span>
                    <h3 class="font-display text-xl font-bold text-[#fafaf9] mb-2">İhtiyaç Analizi &amp; Demo</h3>
                    <p class="text-[#a8a29e] text-sm leading-relaxed">Gaziantep içinde işletmenize gelerek veya Türkiye geneline online bağlantı ile canlı demo sunar, iş akışınızı dinleriz.</p>
                </div>
                <div class="bg-card border border-borderline rounded-2xl p-6 sm:p-8">
                    <span class="font-display text-4xl sm:text-5xl font-bold text-amberaccent/20 block mb-3 sm:mb-4">02</span>
                    <h3 class="font-display text-xl font-bold text-[#fafaf9] mb-2">Size Özel Uyarlama</h3>
                    <p class="text-[#a8a29e] text-sm leading-relaxed">Logo, kurumsal renkler, hizmet paketleriniz, ekipman envanteriniz ve personel yapınız sisteme birebir tanımlanır.</p>
                </div>
                <div class="bg-card border border-borderline rounded-2xl p-6 sm:p-8">
                    <span class="font-display text-4xl sm:text-5xl font-bold text-amberaccent/20 block mb-3 sm:mb-4">03</span>
                    <h3 class="font-display text-xl font-bold text-[#fafaf9] mb-2">Tek Seferlik Kurulum &amp; Teslim</h3>
                    <p class="text-[#a8a29e] text-sm leading-relaxed">Bilgisayarınıza veya tabletinize kurulum yapılır, örnek verilerle kısa eğitim verilerek sistem eksiksiz teslim edilir.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 6. Şeffaf Paketler -->
    <section id="paketler" class="py-16 sm:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12 sm:mb-16">
                <p class="text-amberlight text-xs font-bold uppercase tracking-widest mb-2">Paketler</p>
                <h2 class="font-display text-2xl sm:text-4xl font-bold text-[#fafaf9] mb-3">İhtiyacınıza Uygun Tek Seferlik Paketler</h2>
                <p class="text-amberlight text-sm font-medium">Aylık veya yıllık sürpriz abonelik ücreti yoktur.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 items-stretch">
                <div class="bg-card border border-borderline rounded-2xl p-6 sm:p-8 flex flex-col">
                    <h3 class="font-display text-xl font-bold text-[#fafaf9]">Başlangıç Paketi</h3>
                    <p class="text-[#a8a29e] text-sm mt-2 mb-6">Küçük işletmeler ve bireysel stüdyolar için temel takip.</p>
                    <ul class="space-y-3 text-sm text-[#d6d3d1] mb-8 flex-1">
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Müşteri &amp; randevu / çekim takibi</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Temel kasa &amp; tahsilat kaydı</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Offline çalışma (yerel veri)</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Tek tıkla JSON yedekleme &amp; geri yükleme</li>
                    </ul>
                    <a href="#iletisim" onclick="selectPackage('Başlangıç Paketi')" class="w-full text-center px-6 py-3.5 rounded-xl bg-surface hover:bg-borderline border border-borderline text-[#fafaf9] font-semibold text-sm transition-all">Teklif Al / İletişime Geç</a>
                </div>

                <div class="bg-card border-2 border-amberaccent rounded-2xl p-6 sm:p-8 flex flex-col relative shadow-2xl shadow-amberaccent/10">
                    <span class="absolute -top-3.5 left-1/2 -translate-x-1/2 px-4 py-1 rounded-full bg-amberaccent text-white text-xs font-bold uppercase tracking-wider whitespace-nowrap">En Popüler</span>
                    <h3 class="font-display text-xl font-bold text-[#fafaf9]">Profesyonel İşletme</h3>
                    <p class="text-[#a8a29e] text-sm mt-2 mb-6">Tam kapsamlı muhasebe, ekip ve ekipman yönetimi.</p>
                    <ul class="space-y-3 text-sm text-[#fafaf9] mb-8 flex-1">
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Tüm Başlangıç Paketi özellikleri</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Personel yevmiye &amp; ekip atama modülü</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Ekipman / malzeme stok ve zimmet</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Aylık vergi, gider &amp; net kâr-zarar raporu</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Yazdırılabilir PDF teklif &amp; WhatsApp özet</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Özel logo, renkler &amp; akıllı yedek uyarısı</li>
                    </ul>
                    <a href="#iletisim" onclick="selectPackage('Profesyonel İşletme Paketi')" class="w-full text-center px-6 py-3.5 rounded-xl bg-amberaccent hover:bg-amber-600 text-white font-semibold text-sm transition-all shadow-lg shadow-amberaccent/20">Teklif Al / İletişime Geç</a>
                </div>

                <div class="bg-card border border-borderline rounded-2xl p-6 sm:p-8 flex flex-col">
                    <h3 class="font-display text-xl font-bold text-[#fafaf9]">Kurumsal / Çoklu Şube</h3>
                    <p class="text-[#a8a29e] text-sm mt-2 mb-6">Özel modüller ve ileri seviye uyarlama isteyenler için.</p>
                    <ul class="space-y-3 text-sm text-[#d6d3d1] mb-8 flex-1">
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Tüm Profesyonel Paket özellikleri</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> İşletmeye özel ek modül geliştirme</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Eski Excel / defter verilerinin taşınması</li>
                        <li class="flex items-start gap-2.5"><span class="text-amberlight">✓</span> Öncelikli kurulum ve teknik destek</li>
                    </ul>
                    <a href="#iletisim" onclick="selectPackage('Kurumsal / Çoklu Şube')" class="w-full text-center px-6 py-3.5 rounded-xl bg-surface hover:bg-borderline border border-borderline text-[#fafaf9] font-semibold text-sm transition-all">Teklif Al / İletişime Geç</a>
                </div>
            </div>
        </div>
    </section>

    <!-- 7. İletişim & Demo Talep Formu -->
    <section id="iletisim" class="py-16 sm:py-20 bg-surface border-t border-borderline">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-start">
                <div class="lg:col-span-5">
                    <p class="text-amberlight text-xs font-bold uppercase tracking-widest mb-2">İletişim</p>
                    <h2 class="font-display text-2xl sm:text-4xl font-bold text-[#fafaf9] mb-4">Ücretsiz Demo Talep Edin</h2>
                    <p class="text-[#a8a29e] text-sm sm:text-base leading-relaxed mb-6 sm:mb-8">
                        İşletmenize en uygun yazılımı birlikte inceleyelim. Gaziantep merkezde yerinde, Türkiye genelinde ise online canlı demo yapıyoruz.
                    </p>

                    <div class="space-y-4">
                        <div class="flex items-start gap-4 bg-card border border-borderline rounded-2xl p-4 sm:p-5">
                            <div class="w-11 h-11 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight shrink-0">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z"/><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1 1 15 0Z"/></svg>
                            </div>
                            <div>
                                <div class="text-sm font-semibold text-[#fafaf9]">Konum / Hizmet Bölgesi</div>
                                <div class="text-sm text-[#a8a29e] mt-0.5">Gaziantep (Yerinde Kurulum) &amp; Tüm Türkiye</div>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 bg-card border border-borderline rounded-2xl p-4 sm:p-5">
                            <div class="w-11 h-11 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight shrink-0">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 0 0 2.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 0 1-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 0 0-1.091-.852H4.5A2.25 2.25 0 0 0 2.25 4.5v2.25Z"/></svg>
                            </div>
                            <div>
                                <div class="text-sm font-semibold text-[#fafaf9]">Hüseyin Atabey — Telefon / WhatsApp</div>
                                <a href="tel:05352250442" class="text-sm text-amberlight hover:underline mt-0.5 inline-block">0535 225 04 42</a>
                            </div>
                        </div>

                        <div class="flex items-start gap-4 bg-card border border-borderline rounded-2xl p-4 sm:p-5">
                            <div class="w-11 h-11 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight shrink-0">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"/></svg>
                            </div>
                            <div>
                                <div class="text-sm font-semibold text-[#fafaf9]">Çalışma Saatleri</div>
                                <div class="text-sm text-[#a8a29e] mt-0.5">Pazartesi – Cumartesi: 09:00 – 19:00</div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-7 bg-card border border-borderline rounded-2xl p-5 sm:p-8 shadow-2xl">
                    <form id="demoForm" class="space-y-4 sm:space-y-5">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-5">
                            <div>
                                <label class="block text-xs font-semibold text-[#a8a29e] uppercase tracking-wider mb-2">Ad Soyad *</label>
                                <input type="text" id="fName" required placeholder="Örn: Ahmet Yılmaz" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-borderline text-[#fafaf9] placeholder-[#57534e] focus:outline-none focus:border-amberaccent transition-colors">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-[#a8a29e] uppercase tracking-wider mb-2">İşletme Adı *</label>
                                <input type="text" id="fBusiness" required placeholder="Örn: Yılmaz Fotoğrafçılık" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-borderline text-[#fafaf9] placeholder-[#57534e] focus:outline-none focus:border-amberaccent transition-colors">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-5">
                            <div>
                                <label class="block text-xs font-semibold text-[#a8a29e] uppercase tracking-wider mb-2">Sektör *</label>
                                <select id="fSector" required class="w-full px-4 py-3 rounded-xl bg-obsidian border border-borderline text-[#fafaf9] focus:outline-none focus:border-amberaccent transition-colors">
                                    <option value="">Sektör seçiniz...</option>
                                    <option value="RAW Fotoğraf Stüdyo">RAW Fotoğraf Stüdyo</option>
                                    <option value="Tatlı Telaş Organizasyon">Tatlı Telaş Organizasyon</option>
                                    <option value="Gelinlik & Moda Evi">Gelinlik &amp; Moda Evi</option>
                                    <option value="Estetik & Güzellik Kliniği">Estetik &amp; Güzellik Kliniği</option>
                                    <option value="Özel İşletme Yazılımı">Diğer / Özel İstek</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-[#a8a29e] uppercase tracking-wider mb-2">Telefon *</label>
                                <input type="tel" id="fPhone" required placeholder="05XX XXX XX XX" class="w-full px-4 py-3 rounded-xl bg-obsidian border border-borderline text-[#fafaf9] placeholder-[#57534e] focus:outline-none focus:border-amberaccent transition-colors">
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-[#a8a29e] uppercase tracking-wider mb-2">Mesajınız / İstekleriniz</label>
                            <textarea id="fMessage" rows="4" placeholder="Kaç kişilik ekibiniz var, hangi modüller öncelikli? Kısaca yazabilirsiniz..." class="w-full px-4 py-3 rounded-xl bg-obsidian border border-borderline text-[#fafaf9] placeholder-[#57534e] focus:outline-none focus:border-amberaccent transition-colors resize-none"></textarea>
                        </div>

                        <div class="flex flex-col sm:flex-row gap-3 pt-1">
                            <button type="submit" class="flex-1 py-3.5 px-6 rounded-xl bg-amberaccent hover:bg-amber-600 text-white font-semibold text-sm transition-all shadow-lg shadow-amberaccent/20">
                                Demo Talebi Gönder
                            </button>
                            <button type="button" onclick="sendViaWhatsApp()" class="flex-1 inline-flex items-center justify-center gap-2 py-3.5 px-6 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-sm transition-all">
                                <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24"><path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771z"/></svg>
                                WhatsApp ile Gönder
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- 8. Footer -->
    <footer class="py-8 sm:py-10 bg-obsidian border-t border-borderline">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-[#a8a29e] text-center sm:text-left">
            <div>
                <span class="font-display font-bold text-[#fafaf9]">Merly Ofis Yazılımı</span> — Hüseyin Atabey • Gaziantep • <a href="tel:05352250442" class="text-amberlight hover:underline">0535 225 04 42</a>
            </div>
            <div class="flex flex-wrap items-center justify-center gap-5">
                <a href="#cozumler" class="hover:text-amberlight transition-colors">Çözümler</a>
                <a href="#ozellikler" class="hover:text-amberlight transition-colors">Avantajlar</a>
                <a href="#paketler" class="hover:text-amberlight transition-colors">Paketler</a>
                <a href="#iletisim" class="hover:text-amberlight transition-colors">İletişim</a>
            </div>
        </div>
    </footer>

    <!-- Mobil Sabit Alt Arama / WhatsApp Barı -->
    <div class="lg:hidden fixed bottom-0 inset-x-0 z-40 bg-obsidian/95 backdrop-blur-md border-t border-borderline px-3 pt-2.5 safe-bottom">
        <div class="max-w-md mx-auto grid grid-cols-2 gap-2.5">
            <a href="tel:05352250442" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-card border border-borderline text-[#fafaf9] text-sm font-semibold">
                <span>📞</span>
                <span>Ara</span>
            </a>
            <a href="#iletisim" onclick="openWhatsAppQuick(event)" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-emerald-600 text-white text-sm font-semibold">
                <span>💬</span>
                <span>WhatsApp</span>
            </a>
        </div>
    </div>

    <!-- 9. Etkileşimli Önizleme Modalı -->
    <div id="previewModal" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center p-0 sm:p-4 bg-black/80 backdrop-blur-sm">
        <div class="bg-card border-t sm:border border-borderline rounded-t-2xl sm:rounded-2xl max-w-2xl w-full max-h-[88vh] sm:max-h-[90vh] overflow-y-auto p-5 sm:p-8 relative fade-in">
            <button type="button" onclick="closeModal()" class="sticky top-0 float-right min-w-[40px] min-h-[40px] rounded-xl bg-surface border border-borderline text-[#a8a29e] hover:text-white flex items-center justify-center" aria-label="Kapat">✕</button>
            <div id="modalContent" class="clear-both"></div>
        </div>
    </div>

    <!-- Bildirim (Toast) Kutusu -->
    <div id="toast" class="fixed bottom-20 lg:bottom-6 inset-x-4 sm:inset-x-auto sm:right-6 z-50 hidden items-center gap-3 px-4 sm:px-5 py-3.5 sm:py-4 rounded-xl bg-card border border-amberaccent text-[#fafaf9] shadow-2xl sm:max-w-sm">
        <span class="text-amberlight text-lg shrink-0">✓</span>
        <span id="toastText" class="text-sm font-medium"></span>
    </div>

    <script>
        const WHATSAPP_NUMBER = "905352250442";

        const solutionsData = [
            {
                id: "foto",
                category: "foto_etkinlik",
                badge: "Fotoğraf & Etkinlik",
                title: "RAW Fotoğraf Stüdyo",
                model: "Çekim, Ekip & Ekipman Sistemi",
                pitch: "Düğün, dış çekim, ürün ve mekân stüdyoları için nakit/IBAN dekont/POS tahsilat, yevmiye ve vergi takibi.",
                features: [
                    "Çekim & müşteri takibi + kontrol listesi",
                    "Günlük ekip atama & yevmiye ödemeleri",
                    "Kamera, lens, ışık stok & zimmet kontrolü",
                    "Nakit, IBAN dekont, POS & aylık vergi kaydı"
                ],
                details: "RAW Fotoğraf Stüdyo modeli; çekim günü planlamasını, yardımcı ekip yevmiyelerini, ekipman çıkışını ve dekontlu tahsilatları tek panelde birleştirir.",
                icon: `<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6.827 6.175A2.31 2.31 0 0 1 5.186 7.23c-.38.054-.757.112-1.134.175C2.999 7.58 2.25 8.507 2.25 9.574V18a2.25 2.25 0 0 0 2.25 2.25h15A2.25 2.25 0 0 0 21.75 18V9.574c0-1.067-.75-1.994-1.802-2.169a47.865 47.865 0 0 0-1.134-.175 2.31 2.31 0 0 1-1.64-1.055l-.822-1.316a2.192 2.192 0 0 0-1.736-1.039 48.774 48.774 0 0 0-5.232 0 2.192 2.192 0 0 0-1.736 1.039l-.821 1.316Z"/><path stroke-linecap="round" stroke-linejoin="round" d="M16.5 12.75a4.5 4.5 0 1 1-9 0 4.5 4.5 0 0 1 9 0ZM18.75 10.5h.008v.008h-.008V10.5Z"/></svg>`
            },
            {
                id: "organizasyon",
                category: "foto_etkinlik",
                badge: "Fotoğraf & Etkinlik",
                title: "Tatlı Telaş Organizasyon",
                model: "Etkinlik Takvimi & Malzeme Kâr-Zarar",
                pitch: "Söz, nişan, kına ve düğün organizasyon firmaları için takvim, malzeme atama ve net kâr-zarar sistemi.",
                features: [
                    "Çakışmasız etkinlik takvimi & yaklaşan işler",
                    "Malzeme stok & etkinlik bazlı zimmet",
                    "Günlük personel yevmiye & vergi takibi",
                    "Yazdırılabilir PDF teklif & WhatsApp özet"
                ],
                details: "Tatlı Telaş Organizasyon modeli; saha malzemelerinin hangi etkinlikte olduğunu gösterir, kapora/IBAN dekontlarını saklar ve yeni kayıt eklendiğinde yedekleme uyarısı verir.",
                icon: `<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6.75 3v2.25M17.25 3v2.25M3 18.75V7.5a2.25 2.25 0 0 1 2.25-2.25h13.5A2.25 2.25 0 0 1 21 7.5v11.25m-18 0A2.25 2.25 0 0 0 5.25 21h13.5A2.25 2.25 0 0 0 21 18.75m-18 0v-7.5A2.25 2.25 0 0 1 5.25 9h13.5A2.25 2.25 0 0 1 21 11.25v7.5"/></svg>`
            },
            {
                id: "gelinlik",
                category: "guzellik_moda",
                badge: "Güzellik & Moda",
                title: "Gelinlik & Moda Evi",
                model: "Prova, Ölçü & Kiralama CRM",
                pitch: "Özel dikim ve kiralama yapan moda evleri için prova takvimi, ölçü kartı ve nakit/IBAN/POS tahsilat takibi.",
                features: [
                    "Prova & teslimat randevu takvimi",
                    "Müşteri ölçü & model sipariş kartları",
                    "Kapora, IBAN dekont & taksit planı",
                    "Tek tıkla WhatsApp prova hatırlatması"
                ],
                details: "Gelinlik ve moda evleri için hazırlanan bu panel; prova günlerini, terzi/ekip yevmiyelerini ve kalan bakiyeleri tek ekranda tutar.",
                icon: `<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9.813 15.904 9 18.75l-.813-2.846a4.5 4.5 0 0 0-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 0 0 3.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 0 0 3.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 0 0-3.09 3.09Z"/></svg>`
            },
            {
                id: "estetik",
                category: "guzellik_moda",
                badge: "Güzellik & Moda",
                title: "Estetik & Güzellik Kliniği",
                model: "Seans, Paket & Prim Takibi",
                pitch: "Güzellik merkezleri için danışan seans takibi, çoklu ödeme kanalları ve uzman prim/vergisi muhasebesi.",
                features: [
                    "Danışan & kalan seans takip kartları",
                    "Nakit, IBAN dekont & POS tahsilatları",
                    "Uzman prim & günlük yevmiye hesabı",
                    "Aylık vergi & net kâr-zarar raporu"
                ],
                details: "Estetik ve güzellik klinikleri için kağıt ajandaların yerini alan çevrimdışı sistem; her danışanın kalan seansını ve JSON yedeğini tek tıkla yönetir.",
                icon: `<svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 8.25c0-2.485-2.099-4.5-4.688-4.5-1.935 0-3.597 1.126-4.312 2.733-.715-1.607-2.377-2.733-4.313-2.733C5.1 3.75 3 5.765 3 8.25c0 7.22 9 12 9 12s9-4.78 9-12Z"/></svg>`
            }
        ];

        function renderSolutions(filter = "all") {
            const grid = document.getElementById("solutionsGrid");
            const filtered = filter === "all"
                ? solutionsData
                : solutionsData.filter(item => item.category === filter);

            grid.innerHTML = filtered.map(item => `
                <article class="bg-card border border-borderline rounded-2xl p-5 sm:p-7 hover:border-amberaccent/60 transition-all flex flex-col justify-between fade-in">
                    <div>
                        <div class="flex items-start justify-between gap-3 mb-4 sm:mb-5">
                            <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-xl bg-amberaccent/15 flex items-center justify-center text-amberlight shrink-0">
                                ${item.icon}
                            </div>
                            <span class="px-3 py-1 rounded-full bg-surface border border-borderline text-[11px] font-semibold text-amberlight uppercase tracking-wider shrink-0">
                                ${item.badge}
                            </span>
                        </div>
                        <h3 class="font-display text-xl sm:text-2xl font-bold text-[#fafaf9] mb-1">${item.title}</h3>
                        <p class="text-xs text-amberlight/90 font-medium mb-3">${item.model}</p>
                        <p class="text-sm text-[#a8a29e] leading-relaxed mb-5">${item.pitch}</p>
                        <ul class="space-y-2.5 text-sm text-[#d6d3d1] mb-6 sm:mb-7">
                            ${item.features.map(f => `
                                <li class="flex items-start gap-2.5">
                                    <span class="text-amberlight font-bold">•</span>
                                    <span>${f}</span>
                                </li>
                            `).join('')}
                        </ul>
                    </div>
                    <button type="button" onclick="openModal('${item.id}')" class="w-full py-3.5 rounded-xl bg-surface hover:bg-amberaccent border border-borderline hover:border-amberaccent text-[#fafaf9] font-semibold text-sm transition-all">
                        Detaylı İncele / Demo Talep Et
                    </button>
                </article>
            `).join("");
        }

        document.querySelectorAll("#sectorTabs .tab-btn").forEach(btn => {
            btn.addEventListener("click", () => {
                document.querySelectorAll("#sectorTabs .tab-btn").forEach(b => {
                    b.classList.remove("bg-amberaccent", "text-white", "border-amberaccent");
                    b.classList.add("bg-card", "text-[#a8a29e]", "border-borderline");
                });
                btn.classList.add("bg-amberaccent", "text-white", "border-amberaccent");
                btn.classList.remove("bg-card", "text-[#a8a29e]", "border-borderline");
                renderSolutions(btn.dataset.filter);
            });
        });

        function openModal(id) {
            const item = solutionsData.find(s => s.id === id);
            if (!item) return;
            const modal = document.getElementById("previewModal");
            const content = document.getElementById("modalContent");

            content.innerHTML = `
                <span class="inline-block px-3 py-1 rounded-full bg-amberaccent/15 text-amberlight text-xs font-semibold uppercase tracking-wider mb-3">${item.badge} • ${item.model}</span>
                <h3 class="font-display text-2xl sm:text-3xl font-bold text-[#fafaf9] mb-3">${item.title}</h3>
                <p class="text-[#a8a29e] text-sm sm:text-base leading-relaxed mb-5">${item.details}</p>
                <div class="bg-obsidian border border-borderline rounded-xl p-4 sm:p-5 mb-6">
                    <h4 class="text-xs sm:text-sm font-bold text-amberlight uppercase tracking-wider mb-3">Modül İçeriği</h4>
                    <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm text-[#fafaf9]">
                        ${item.features.map(f => `<li class="flex items-start gap-2"><span class="text-amberlight">✓</span><span>${f}</span></li>`).join('')}
                    </ul>
                </div>
                <div class="flex flex-col sm:flex-row gap-3">
                    <button type="button" onclick="requestQuoteForSector('${item.title}')" class="flex-1 py-3.5 rounded-xl bg-amberaccent hover:bg-amber-600 text-white font-semibold text-sm transition-all">
                        Bu Yazılım İçin Teklif Al
                    </button>
                    <button type="button" onclick="closeModal()" class="py-3.5 px-6 rounded-xl bg-surface border border-borderline text-[#fafaf9] font-semibold text-sm hover:bg-borderline transition-all">
                        Kapat
                    </button>
                </div>
            `;
            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeModal() {
            const modal = document.getElementById("previewModal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
        }

        document.getElementById("previewModal").addEventListener("click", (e) => {
            if (e.target.id === "previewModal") closeModal();
        });

        function requestQuoteForSector(sectorTitle) {
            closeModal();
            document.getElementById("fSector").value = sectorTitle;
            document.getElementById("iletisim").scrollIntoView({ behavior: "smooth" });
            showToast(`"${sectorTitle}" formda seçildi.`);
        }

        function selectPackage(pkgName) {
            document.getElementById("fMessage").value = `${pkgName} hakkında bilgi ve demo talep ediyorum.`;
        }

        const mobileMenuBtn = document.getElementById("mobileMenuBtn");
        const mobileMenu = document.getElementById("mobileMenu");
        mobileMenuBtn.addEventListener("click", () => {
            const isHidden = mobileMenu.classList.toggle("hidden");
            mobileMenuBtn.setAttribute("aria-expanded", String(!isHidden));
        });
        mobileMenu.querySelectorAll("a").forEach(a => {
            a.addEventListener("click", () => {
                mobileMenu.classList.add("hidden");
                mobileMenuBtn.setAttribute("aria-expanded", "false");
            });
        });

        function showToast(text) {
            const toast = document.getElementById("toast");
            document.getElementById("toastText").textContent = text;
            toast.classList.remove("hidden");
            toast.classList.add("flex");
            setTimeout(() => {
                toast.classList.add("hidden");
                toast.classList.remove("flex");
            }, 4000);
        }

        document.getElementById("demoForm").addEventListener("submit", (e) => {
            e.preventDefault();
            const name = document.getElementById("fName").value.trim();
            showToast(`Teşekkürler ${name}! Demo talebiniz alındı, en kısa sürede dönüş yapacağız.`);
            e.target.reset();
        });

        function sendViaWhatsApp() {
            const name = document.getElementById("fName").value.trim() || "Merhaba";
            const business = document.getElementById("fBusiness").value.trim();
            const sector = document.getElementById("fSector").value || "İşletme Yönetim Yazılımı";
            const phone = document.getElementById("fPhone").value.trim();
            const message = document.getElementById("fMessage").value.trim();

            const text = `Merhaba Hüseyin Bey (Merly Ofis Yazılımı), sitenizden ulaşıyorum.%0A*Ad Soyad:* ${encodeURIComponent(name)}%0A*İşletme:* ${encodeURIComponent(business || '-')}%0A*İlgilenilen Çözüm:* ${encodeURIComponent(sector)}%0A*Telefon:* ${encodeURIComponent(phone || '-')}%0A*Not:* ${encodeURIComponent(message || 'Ücretsiz demo ve fiyat bilgisi almak istiyorum.')}`;
            window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${text}`, "_blank");
        }

        function openWhatsAppQuick(e) {
            e.preventDefault();
            const text = encodeURIComponent("Merhaba Hüseyin Bey, Merly Ofis Yazılımı bünyesindeki aylık ücreti olmayan yönetim yazılımları için demo ve fiyat bilgisi almak istiyorum.");
            window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${text}`, "_blank");
        }

        renderSolutions("all");
    </script>
</body>
</html>
