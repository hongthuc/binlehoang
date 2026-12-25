<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH TM DV QUẢNG CÁO SỰ KIỆN BIN LÊ HOÀNG | binlehoang.com</title>
    <meta name="description" content="CÔNG TY TNHH THƯƠNG MẠI DỊCH VỤ QUẢNG CÁO SỰ KIỆN BIN LÊ HOÀNG - Chuyên thiết kế thi công bảng hiệu quảng cáo, chữ nổi Mica Inox, hộp đèn, đèn LED, ốp mặt dựng Alu tại 319 Hùng Vương, Phường Tam Kỳ, TP Đà Nẵng. Hotline: 0905.914.864.">

    <!-- Ảnh thumbnail logo khi chia sẻ liên kết trang web lên Facebook, Zalo -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=10IEyBV4I27zNoORiTW63KdsZM86c1xh_&sz=w256">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://binlehoang.com/">
    <meta property="og:title" content="CÔNG TY TNHH TM DV QUẢNG CÁO SỰ KIỆN BIN LÊ HOÀNG">
    <meta property="og:description" content="Thiết kế, thi công bảng hiệu chữ nổi, hộp đèn, LED ma trận, mặt dựng Alu chuyên nghiệp tại 319 Hùng Vương, Phường Tam Kỳ, TP Đà Nẵng. Hotline: 0905.914.864">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=10IEyBV4I27zNoORiTW63KdsZM86c1xh_&sz=w1000">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/10IEyBV4I27zNoORiTW63KdsZM86c1xh_">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=10IEyBV4I27zNoORiTW63KdsZM86c1xh_&sz=w1000">

    <!-- Font Inter chuẩn sắc nét tiếng Việt -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        /* =========================================================
           BIẾN MÀU CHỦ ĐẠO THEO BỘ NHẬN DIỆN LOGO BIN LÊ HOÀNG
           (Đỏ Đô Quảng Cáo + Vàng Gold + Xanh Navy Đậm)
           ========================================================= */
        :root {
            --brand-primary: #b91c1c;       /* Đỏ thương hiệu */
            --brand-primary-dark: #881313;  /* Đỏ đậm khi hover */
            --brand-accent: #d97706;        /* Vàng đồng điểm nhấn */
            --brand-dark: #0f172a;          /* Nền đậm banner & chữ chính */
            --brand-text: #1e293b;
            --brand-muted: #64748b;
            --brand-bg: #f8fafc;
            --border-light: #e2e8f0;
        }

        /* Đảm bảo Box-Sizing và tuyệt đối không tràn viền ngang / lệch phải */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: var(--brand-text);
            background-color: #ffffff;
            scroll-behavior: smooth;
            font-size: 14px;
            line-height: 1.5;
        }

        /* Khung bao chuẩn UX Builder Flatsome: Máy tính rộng 98% màn hình */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* =========================================================
           HEADER & THANH DANH MỤC CHUẨN FLATSOME
           ========================================================= */
        .header-nav-bar {
            background-color: var(--brand-primary);
            border-top: 1px solid rgba(255, 255, 255, 0.12);
        }

        /* Danh mục trên máy tính: chữ nhỏ gọn, viết liền 1 hàng, không ngắt dòng tên danh mục */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            list-style: none;
            margin: 0;
            padding: 0;
            gap: 2px;
        }

        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            white-space: nowrap;
            color: #ffffff;
            font-size: 12px;
            font-weight: 700;
            letter-spacing: 0.01em;
            text-transform: uppercase;
            padding: 11px 12px;
            text-decoration: none;
            transition: background-color 0.2s ease, color 0.2s ease;
        }

        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 12.5px;
                padding: 12px 16px;
            }
        }

        .desktop-nav-link:hover,
        .desktop-nav-item.active > .desktop-nav-link {
            background-color: var(--brand-primary-dark);
            color: #fde68a;
        }

        /* Mega Dropdown & Submenu trên máy tính */
        .mega-dropdown {
            position: absolute;
            top: 100%;
            left: 50%;
            transform: translateX(-50%) translateY(8px);
            width: min(92vw, 1080px);
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-top: 3px solid var(--brand-accent);
            border-radius: 0 0 10px 10px;
            box-shadow: 0 18px 40px rgba(15, 23, 42, 0.16);
            padding: 18px 20px;
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
            transition: opacity 0.2s ease, transform 0.2s ease, visibility 0.2s;
            z-index: 60;
        }

        .simple-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 265px;
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-top: 3px solid var(--brand-accent);
            border-radius: 0 0 10px 10px;
            box-shadow: 0 14px 32px rgba(15, 23, 42, 0.14);
            padding: 8px 0;
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
            transform: translateY(8px);
            transition: opacity 0.2s ease, transform 0.2s ease, visibility 0.2s;
            z-index: 60;
        }

        .desktop-nav-item:hover > .mega-dropdown {
            opacity: 1;
            visibility: visible;
            pointer-events: auto;
            transform: translateX(-50%) translateY(0);
        }

        .desktop-nav-item:hover > .simple-dropdown {
            opacity: 1;
            visibility: visible;
            pointer-events: auto;
            transform: translateY(0);
        }

        /* =========================================================
           BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
           Máy tính: tỷ lệ 1920 x 1000 px | Điện thoại: tỷ lệ 300 x 250 px
           ========================================================= */
        .hero-slider-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            border-radius: 10px;
            background-color: #0b1120;
            /* Điện thoại: tỷ lệ đúng 300 x 250 px */
            aspect-ratio: 300 / 250;
        }

        @media (min-width: 768px) {
            .hero-slider-wrapper {
                /* Máy tính: tỷ lệ đúng 1920 x 1000 px */
                aspect-ratio: 1920 / 1000;
            }
        }

        .hero-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .hero-slide {
            position: relative;
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            overflow: hidden;
            display: flex;
            align-items: center;
        }

        /* Vùng an toàn chữ trong banner: cách xa viền ảnh trên cả mobile & desktop */
        .hero-safe-zone {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            padding: 20px 30px 30px 30px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
        }

        @media (min-width: 640px) {
            .hero-safe-zone {
                padding: 28px 48px 36px 48px;
            }
        }

        @media (min-width: 1024px) {
            .hero-safe-zone {
                padding: 56px 96px 64px 96px;
                gap: 44px;
            }
        }

        @media (min-width: 1440px) {
            .hero-safe-zone {
                padding: 72px 128px 80px 128px;
                gap: 64px;
            }
        }

        .hero-title {
            font-size: clamp(15px, 3.4vw, 48px);
            line-height: 1.22;
            font-weight: 800;
            color: #ffffff;
            margin: 0 0 8px 0;
            text-shadow: 0 2px 12px rgba(0, 0, 0, 0.45);
        }

        .hero-desc {
            font-size: clamp(11px, 1.35vw, 19px);
            line-height: 1.45;
            color: #e2e8f0;
            margin: 0 0 12px 0;
        }

        @media (min-width: 1024px) {
            .hero-title {
                margin-bottom: 18px;
            }
            .hero-desc {
                margin-bottom: 26px;
            }
        }

        .hero-btn {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-size: clamp(11px, 1.05vw, 15px);
            font-weight: 700;
            padding: 7px 14px;
            border-radius: 6px;
            text-decoration: none;
            transition: transform 0.2s ease, background-color 0.2s ease;
        }

        @media (min-width: 1024px) {
            .hero-btn {
                padding: 13px 26px;
                border-radius: 8px;
            }
        }

        .hero-btn:hover {
            transform: translateY(-2px);
        }

        /* =========================================================
           TIÊU ĐỀ SECTION CHUẨN FLATSOME UX BUILDER
           ========================================================= */
        .flatsome-section-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #e2e8f0;
            margin-bottom: 16px;
            padding-bottom: 8px;
            gap: 10px;
        }

        .flatsome-section-title {
            position: relative;
            font-size: 14px;
            font-weight: 800;
            text-transform: uppercase;
            color: var(--brand-primary);
            margin: 0;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid var(--brand-primary);
            letter-spacing: 0.01em;
        }

        @media (min-width: 768px) {
            .flatsome-section-title {
                font-size: 17px;
            }
        }

        /* =========================================================
           CARD SẢN PHẨM CHUẨN FLATSOME (WOOCOMMERCE)
           Tên chữ nhỏ gọn, không tràn/không cắt chữ, % giảm giá góc trái trên
           ========================================================= */
        .flatsome-product-card {
            background: #ffffff;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: box-shadow 0.22s ease, transform 0.22s ease, border-color 0.22s ease;
            height: 100%;
        }

        .flatsome-product-card:hover {
            border-color: #cbd5e1;
            box-shadow: 0 10px 24px rgba(15, 23, 42, 0.08);
            transform: translateY(-2px);
        }

        .product-thumb-wrap {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            overflow: hidden;
            background-color: #f1f5f9;
        }

        .product-thumb-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: transform 0.35s ease;
        }

        .flatsome-product-card:hover .product-thumb-wrap img {
            transform: scale(1.04);
        }

        /* Nhãn % giảm giá chuẩn Flatsome góc trên bên trái */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: var(--brand-primary);
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.22);
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đủ 100% không bị thiếu chữ */
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 600;
            color: #1e293b;
            margin: 0 0 6px 0;
            word-wrap: break-word;
            overflow-wrap: break-word;
            white-space: normal;
        }

        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        .flatsome-price-old {
            font-size: 11px;
            color: #94a3b8;
            text-decoration: line-through;
            font-weight: 400;
        }

        .flatsome-price-sale {
            font-size: 13px;
            color: var(--brand-primary);
            font-weight: 700;
        }

        @media (min-width: 768px) {
            .flatsome-price-old {
                font-size: 12px;
            }
            .flatsome-price-sale {
                font-size: 14.5px;
            }
        }

        /* =========================================================
           CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO - FACEBOOK - HOTLINE)
           ========================================================= */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(185, 28, 28, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(185, 28, 28, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(185, 28, 28, 0); }
        }

        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Đệm đáy trên mobile để thanh liên hệ cố định không che nội dung footer */
        @media (max-width: 767px) {
            body {
                padding-bottom: 62px;
            }
        }

        /* Bảng giá sạch, dễ nhìn */
        table {
            border-collapse: collapse;
            font-size: 13px;
        }
    </style>
</head>
<body>

    <!-- =====================================================================
         HEADER 2 HÀNG CHUẨN FLATSOME:
         Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG để nút Gọi ngay)
         Hàng dưới: Thanh danh mục viết liền 1 hàng gọn đẹp
         ===================================================================== -->
    <header class="sticky top-0 z-50 bg-white shadow-sm">
        <!-- HÀNG 1: LOGO + TÌM KIẾM + GIỎ HÀNG -->
        <div class="site-container py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo công ty chỉnh gọn nhỏ -->
                <a href="#trang-chu" onclick="resetFilterAndScroll('trang-chu')" class="flex items-center gap-2 shrink-0 no-underline group">
                    <img
                        src="https://drive.google.com/thumbnail?id=10IEyBV4I27zNoORiTW63KdsZM86c1xh_&sz=w300"
                        alt="Logo Công ty Quảng Cáo Sự Kiện Bin Lê Hoàng"
                        class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
                        onerror="if(!this.dataset.fb){this.dataset.fb=1;this.src='https://lh3.googleusercontent.com/d/10IEyBV4I27zNoORiTW63KdsZM86c1xh_';}else{this.src='https://placehold.co/150x44/b91c1c/ffffff?text=BIN+LE+HOANG';}"
                    >
                    <div class="hidden xl:block leading-tight">
                        <div class="text-[13px] font-extrabold text-[#b91c1c] tracking-tight">BIN LÊ HOÀNG</div>
                        <div class="text-[10.5px] font-medium text-slate-500">Quảng Cáo &amp; Sự Kiện</div>
                    </div>
                </a>

                <!-- Thanh tìm kiếm chuẩn Flatsome -->
                <form id="searchForm" class="flex-1 max-w-xl mx-1 sm:mx-3" onsubmit="handleSearchSubmit(event)">
                    <div class="relative flex items-center w-full">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
                            class="w-full h-9 sm:h-10 pl-3.5 pr-11 text-[13px] bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-[#b91c1c] focus:bg-white transition-colors"
                            oninput="handleLiveSearch(this.value)"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 rounded-full bg-[#b91c1c] hover:bg-[#881313] text-white flex items-center justify-center transition-colors">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng / Giỏ báo giá chuẩn Flatsome -->
                <button type="button" onclick="openCartDrawer()" class="relative inline-flex items-center gap-2 px-3 py-2 rounded-lg border border-slate-200 hover:border-[#b91c1c] hover:text-[#b91c1c] text-slate-700 bg-white transition-colors shrink-0">
                    <i class="fa-solid fa-bag-shopping text-base sm:text-lg text-[#b91c1c]"></i>
                    <span class="hidden sm:inline text-[12.5px] font-semibold">Giỏ hàng</span>
                    <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold text-white bg-[#b91c1c] rounded-full">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG 2: THANH DANH MỤC (MÁY TÍNH: 1 HÀNG GỌN ĐẸP, KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
        <nav class="header-nav-bar hidden lg:block" aria-label="Danh mục chính">
            <div class="site-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" onclick="resetFilterAndScroll('trang-chu')" class="desktop-nav-link">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#dich-vu" onclick="filterByGroup('all')" class="desktop-nav-link">
                            DỊCH VỤ / LOẠI BẢNG HIỆU <i class="fa-solid fa-chevron-down text-[9px]"></i>
                        </a>
                        <!-- Mega Menu 5 nhóm dịch vụ -->
                        <div class="mega-dropdown">
                            <div class="grid grid-cols-5 gap-4 text-left">
                                <div>
                                    <a href="#nhom-chu-noi" onclick="filterByGroup('chu-noi')" class="block text-[12px] font-bold uppercase text-[#b91c1c] pb-1.5 mb-2 border-b border-slate-200 hover:underline">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600 list-none p-0 m-0">
                                        <li><a href="#nhom-chu-noi" onclick="openProductById('sp-1')" class="hover:text-[#b91c1c] block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#nhom-chu-noi" onclick="openProductById('sp-2')" class="hover:text-[#b91c1c] block">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                                        <li><a href="#nhom-chu-noi" onclick="openProductById('sp-3')" class="hover:text-[#b91c1c] block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#nhom-chu-noi" onclick="openProductById('sp-4')" class="hover:text-[#b91c1c] block">Chữ nổi Alu</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-hop-den" onclick="filterByGroup('hop-den')" class="block text-[12px] font-bold uppercase text-[#b91c1c] pb-1.5 mb-2 border-b border-slate-200 hover:underline">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600 list-none p-0 m-0">
                                        <li><a href="#nhom-hop-den" onclick="openProductById('sp-5')" class="hover:text-[#b91c1c] block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#nhom-hop-den" onclick="openProductById('sp-6')" class="hover:text-[#b91c1c] block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#nhom-hop-den" onclick="openProductById('sp-7')" class="hover:text-[#b91c1c] block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#nhom-hop-den" onclick="openProductById('sp-8')" class="hover:text-[#b91c1c] block">Hộp đèn LED vẫy</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-led" onclick="filterByGroup('led')" class="block text-[12px] font-bold uppercase text-[#b91c1c] pb-1.5 mb-2 border-b border-slate-200 hover:underline">Bảng hiệu đèn LED &amp; Điện tử</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600 list-none p-0 m-0">
                                        <li><a href="#nhom-led" onclick="openProductById('sp-9')" class="hover:text-[#b91c1c] block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#nhom-led" onclick="openProductById('sp-10')" class="hover:text-[#b91c1c] block">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                                        <li><a href="#nhom-led" onclick="openProductById('sp-11')" class="hover:text-[#b91c1c] block">Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-mat-dung" onclick="filterByGroup('mat-dung')" class="block text-[12px] font-bold uppercase text-[#b91c1c] pb-1.5 mb-2 border-b border-slate-200 hover:underline">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600 list-none p-0 m-0">
                                        <li><a href="#nhom-mat-dung" onclick="openProductById('sp-12')" class="hover:text-[#b91c1c] block">Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#nhom-mat-dung" onclick="openProductById('sp-13')" class="hover:text-[#b91c1c] block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#nhom-mat-dung" onclick="openProductById('sp-14')" class="hover:text-[#b91c1c] block">Tranh dán tường, decal kính văn phòng</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#nhom-nganh-nghe" onclick="filterByGroup('nganh-nghe')" class="block text-[12px] font-bold uppercase text-[#b91c1c] pb-1.5 mb-2 border-b border-slate-200 hover:underline">Dịch vụ theo ngành nghề</a>
                                    <ul class="space-y-1.5 text-[12px] text-slate-600 list-none p-0 m-0">
                                        <li><a href="#nhom-nganh-nghe" onclick="openProductById('sp-15')" class="hover:text-[#b91c1c] block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#nhom-nganh-nghe" onclick="openProductById('sp-16')" class="hover:text-[#b91c1c] block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#nhom-nganh-nghe" onclick="openProductById('sp-17')" class="hover:text-[#b91c1c] block">Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#nhom-nganh-nghe" onclick="openProductById('sp-18')" class="hover:text-[#b91c1c] block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#du-an" class="desktop-nav-link">
                            DỰ ÁN ĐÃ LÀM <i class="fa-solid fa-chevron-down text-[9px]"></i>
                        </a>
                        <div class="simple-dropdown">
                            <ul class="list-none p-0 m-0 text-[12.5px] text-slate-700">
                                <li><a href="#du-an" onclick="openProductById('da-1')" class="block px-4 py-2 hover:bg-slate-50 hover:text-[#b91c1c]">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                                <li><a href="#du-an" onclick="openProductById('da-2')" class="block px-4 py-2 hover:bg-slate-50 hover:text-[#b91c1c]">Hộp đèn / LED vẫy</a></li>
                                <li><a href="#du-an" onclick="openProductById('da-3')" class="block px-4 py-2 hover:bg-slate-50 hover:text-[#b91c1c]">Backdrop lễ tân / Văn phòng</a></li>
                                <li><a href="#du-an" onclick="openProductById('da-4')" class="block px-4 py-2 hover:bg-slate-50 hover:text-[#b91c1c]">Chữ nổi nghệ thuật / Neon Sign</a></li>
                            </ul>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#bang-gia" class="desktop-nav-link">BẢNG GIÁ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- THANH DANH MỤC NHANH DÀNH CHO ĐIỆN THOẠI (GỌN ĐẸP, KHÔNG TRÀN VIỀN) -->
        <div class="lg:hidden bg-[#b91c1c] border-t border-white/10">
            <div class="flex flex-wrap items-center justify-center gap-x-3 gap-y-1 px-2 py-1.5 text-[11px] font-semibold text-white">
                <a href="#trang-chu" onclick="resetFilterAndScroll('trang-chu')" class="whitespace-nowrap py-0.5 hover:text-amber-200">TRANG CHỦ</a>
                <a href="#gioi-thieu" class="whitespace-nowrap py-0.5 hover:text-amber-200">GIỚI THIỆU</a>
                <a href="#dich-vu" class="whitespace-nowrap py-0.5 hover:text-amber-200">DỊCH VỤ</a>
                <a href="#du-an" class="whitespace-nowrap py-0.5 hover:text-amber-200">DỰ ÁN</a>
                <a href="#bang-gia" class="whitespace-nowrap py-0.5 hover:text-amber-200">BẢNG GIÁ</a>
                <a href="#tin-tuc" class="whitespace-nowrap py-0.5 hover:text-amber-200">TIN TỨC</a>
                <a href="#lien-he" class="whitespace-nowrap py-0.5 hover:text-amber-200">LIÊN HỆ</a>
            </div>
        </div>
    </header>

    <!-- MENU NGĂN KÉO (OFF-CANVAS) CHUẨN FLATSOME TRÊN ĐIỆN THOẠI -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-[70] hidden" onclick="closeMobileMenu()"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[84%] max-w-[320px] bg-white z-[80] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col overflow-hidden">
        <div class="flex items-center justify-between px-4 py-3 bg-[#b91c1c] text-white">
            <span class="font-bold text-sm tracking-wide">DANH MỤC BIN LÊ HOÀNG</span>
            <button type="button" onclick="closeMobileMenu()" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
                <i class="fa-solid fa-xmark text-base"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-3 text-[13px] font-medium text-slate-700 divide-y divide-slate-100">
            <a href="#trang-chu" onclick="closeMobileMenu(); resetFilterAndScroll('trang-chu')" class="block py-2.5 font-bold text-slate-800">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2.5 font-bold text-slate-800">GIỚI THIỆU</a>

            <!-- Accordion Dịch vụ -->
            <div class="py-2">
                <button type="button" onclick="toggleAccordion('accDichVu')" class="w-full flex items-center justify-between py-1 font-bold text-[#b91c1c] text-left">
                    <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                    <i id="icon-accDichVu" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="accDichVu" class="pl-3 mt-1.5 space-y-2.5 text-[12px]">
                    <div>
                        <a href="#nhom-chu-noi" onclick="closeMobileMenu(); filterByGroup('chu-noi')" class="font-bold text-slate-800 block mb-1">1. Bảng hiệu chữ nổi</a>
                        <div class="pl-2 space-y-1 text-slate-600">
                            <a href="#nhom-chu-noi" onclick="closeMobileMenu(); openProductById('sp-1')" class="block">- Chữ nổi Mica (có đèn / không đèn)</a>
                            <a href="#nhom-chu-noi" onclick="closeMobileMenu(); openProductById('sp-2')" class="block">- Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a>
                            <a href="#nhom-chu-noi" onclick="closeMobileMenu(); openProductById('sp-3')" class="block">- Chữ nổi Tôn sơn tĩnh điện</a>
                            <a href="#nhom-chu-noi" onclick="closeMobileMenu(); openProductById('sp-4')" class="block">- Chữ nổi Alu</a>
                        </div>
                    </div>
                    <div>
                        <a href="#nhom-hop-den" onclick="closeMobileMenu(); filterByGroup('hop-den')" class="font-bold text-slate-800 block mb-1">2. Bảng hiệu hộp đèn</a>
                        <div class="pl-2 space-y-1 text-slate-600">
                            <a href="#nhom-hop-den" onclick="closeMobileMenu(); openProductById('sp-5')" class="block">- Hộp đèn bạt Hiflex / bạt 3M</a>
                            <a href="#nhom-hop-den" onclick="closeMobileMenu(); openProductById('sp-6')" class="block">- Hộp đèn Mica hút nổi (tròn, vuông, elip)</a>
                            <a href="#nhom-hop-den" onclick="closeMobileMenu(); openProductById('sp-7')" class="block">- Hộp đèn siêu mỏng (tranh điện)</a>
                            <a href="#nhom-hop-den" onclick="closeMobileMenu(); openProductById('sp-8')" class="block">- Hộp đèn LED vẫy</a>
                        </div>
                    </div>
                    <div>
                        <a href="#nhom-led" onclick="closeMobileMenu(); filterByGroup('led')" class="font-bold text-slate-800 block mb-1">3. Bảng hiệu đèn LED &amp; Điện tử</a>
                        <div class="pl-2 space-y-1 text-slate-600">
                            <a href="#nhom-led" onclick="closeMobileMenu(); openProductById('sp-9')" class="block">- Bảng hiệu LED ma trận (chạy chữ)</a>
                            <a href="#nhom-led" onclick="closeMobileMenu(); openProductById('sp-10')" class="block">- Đèn LED Neon Sign (uốn chữ nghệ thuật)</a>
                            <a href="#nhom-led" onclick="closeMobileMenu(); openProductById('sp-11')" class="block">- Màn hình LED quảng cáo</a>
                        </div>
                    </div>
                    <div>
                        <a href="#nhom-mat-dung" onclick="closeMobileMenu(); filterByGroup('mat-dung')" class="font-bold text-slate-800 block mb-1">4. Mặt dựng &amp; Trang trí nội ngoại thất</a>
                        <div class="pl-2 space-y-1 text-slate-600">
                            <a href="#nhom-mat-dung" onclick="closeMobileMenu(); openProductById('sp-12')" class="block">- Ốp mặt dựng Alu (Aluminium)</a>
                            <a href="#nhom-mat-dung" onclick="closeMobileMenu(); openProductById('sp-13')" class="block">- Vách ngăn CNC / Cắt khắc Laser</a>
                            <a href="#nhom-mat-dung" onclick="closeMobileMenu(); openProductById('sp-14')" class="block">- Tranh dán tường, decal kính văn phòng</a>
                        </div>
                    </div>
                    <div>
                        <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); filterByGroup('nganh-nghe')" class="font-bold text-slate-800 block mb-1">5. Dịch vụ theo ngành nghề</a>
                        <div class="pl-2 space-y-1 text-slate-600">
                            <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); openProductById('sp-15')" class="block">- Bảng hiệu Spa / Thẩm mỹ viện</a>
                            <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); openProductById('sp-16')" class="block">- Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a>
                            <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); openProductById('sp-17')" class="block">- Bảng hiệu Shop thời trang / Showroom</a>
                            <a href="#nhom-nganh-nghe" onclick="closeMobileMenu(); openProductById('sp-18')" class="block">- Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Accordion Dự án đã làm -->
            <div class="py-2">
                <button type="button" onclick="toggleAccordion('accDuAn')" class="w-full flex items-center justify-between py-1 font-bold text-slate-800 text-left">
                    <span>DỰ ÁN ĐÃ LÀM</span>
                    <i id="icon-accDuAn" class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div id="accDuAn" class="pl-3 mt-1 space-y-1.5 text-[12px] text-slate-600 hidden">
                    <a href="#du-an" onclick="closeMobileMenu(); openProductById('da-1')" class="block py-0.5">- Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                    <a href="#du-an" onclick="closeMobileMenu(); openProductById('da-2')" class="block py-0.5">- Hộp đèn / LED vẫy</a>
                    <a href="#du-an" onclick="closeMobileMenu(); openProductById('da-3')" class="block py-0.5">- Backdrop lễ tân / Văn phòng</a>
                    <a href="#du-an" onclick="closeMobileMenu(); openProductById('da-4')" class="block py-0.5">- Chữ nổi nghệ thuật / Neon Sign</a>
                </div>
            </div>

            <a href="#bang-gia" onclick="closeMobileMenu()" class="block py-2.5 font-bold text-slate-800">BẢNG GIÁ</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2.5 font-bold text-slate-800">TIN TỨC</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2.5 font-bold text-slate-800">LIÊN HỆ</a>
        </div>
    </aside>

    <!-- =====================================================================
         PHẦN NỘI DUNG CHÍNH
         ===================================================================== -->
    <main id="trang-chu" class="pb-10">

        <!-- SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
             Máy tính: 1920x1000 px | Điện thoại: 300x250 px
             Nền màu đậm, chữ nổi bật, cách xa viền ảnh, không bị thiếu chữ -->
        <section class="site-container pt-3 pb-5">
            <div class="hero-slider-wrapper shadow-md" id="heroSlider">
                <div class="hero-slides-track" id="heroSlidesTrack">

                    <!-- BANNER 1 -->
                    <div class="hero-slide" style="background: linear-gradient(125deg, #0b1120 0%, #3b0a0a 55%, #111827 100%);">
                        <!-- Lớp ảnh mờ tinh tế phía sau để vẫn giữ nền cực đậm cho chữ dễ đọc -->
                        <img
                            src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w1600"
                            alt="Thi công bảng hiệu quảng cáo Bin Lê Hoàng"
                            class="absolute inset-0 w-full h-full object-cover opacity-20 mix-blend-luminosity"
                            onerror="this.style.display='none'"
                        >
                        <div class="absolute inset-0" style="background: linear-gradient(90deg, rgba(11,17,32,0.92) 0%, rgba(11,17,32,0.78) 55%, rgba(15,23,42,0.68) 100%);"></div>

                        <div class="hero-safe-zone">
                            <!-- Khối chữ bên trái: gọn gàng, cách xa viền -->
                            <div class="w-full md:w-[58%] max-w-2xl">
                                <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-[0.14em] text-amber-400 mb-1.5 lg:mb-3">
                                    QUẢNG CÁO &amp; SỰ KIỆN BIN LÊ HOÀNG
                                </p>
                                <h1 class="hero-title">
                                    THIẾT KẾ &amp; THI CÔNG<br>
                                    <span class="text-amber-400">BẢNG HIỆU QUẢNG CÁO</span> TRỌN GÓI
                                </h1>
                                <p class="hero-desc">
                                    Chữ nổi Mica – Inox 304, Hộp đèn hút nổi, Mặt dựng Alu, Đèn LED ma trận. Xưởng gia công trực tiếp tại 319 Hùng Vương, Tam Kỳ, Đà Nẵng.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                                    <a href="#form-bao-gia" class="hero-btn bg-[#b91c1c] hover:bg-[#991b1b] text-white shadow-lg">
                                        Nhận báo giá ngay <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                    </a>
                                    <a href="#dich-vu" class="hero-btn bg-white/10 hover:bg-white/20 text-white border border-white/30">
                                        Xem loại bảng hiệu
                                    </a>
                                </div>
                            </div>

                            <!-- Khối ảnh sản phẩm thực tế bên phải (trên máy tính/tablet), nằm gọn hoàn toàn trong banner -->
                            <div class="hidden md:grid grid-cols-2 gap-3 lg:gap-4 w-[38%] max-w-[520px] shrink-0">
                                <div class="rounded-lg overflow-hidden border-2 border-amber-400/50 shadow-xl aspect-[4/3] bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w800" alt="Chữ nổi mica vàng viền inox" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/400x300/1e293b/f8fafc?text=Chu+Noi+Mica'">
                                </div>
                                <div class="rounded-lg overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w800" alt="Chữ nổi inox vàng đồng 304" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/400x300/1e293b/f8fafc?text=Chu+Noi+Inox'">
                                </div>
                                <div class="rounded-lg overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w800" alt="Thi công tấm Alu" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/400x300/1e293b/f8fafc?text=Mat+Dung+Alu'">
                                </div>
                                <div class="rounded-lg overflow-hidden border-2 border-amber-400/50 shadow-xl aspect-[4/3] bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w800" alt="Đèn Neon Sign LED" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/400x300/1e293b/f8fafc?text=Neon+Sign+LED'">
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="hero-slide" style="background: linear-gradient(125deg, #0f172a 0%, #1e1b4b 50%, #450a0a 100%);">
                        <img
                            src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w1600"
                            alt="Dự án thi công thực tế Bin Lê Hoàng"
                            class="absolute inset-0 w-full h-full object-cover opacity-20 mix-blend-luminosity"
                            onerror="this.style.display='none'"
                        >
                        <div class="absolute inset-0" style="background: linear-gradient(90deg, rgba(15,23,42,0.93) 0%, rgba(15,23,42,0.80) 58%, rgba(30,41,59,0.72) 100%);"></div>

                        <div class="hero-safe-zone">
                            <div class="w-full md:w-[58%] max-w-2xl">
                                <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-[0.14em] text-amber-400 mb-1.5 lg:mb-3">
                                    GIẢI PHÁP NÂNG TẦM THƯƠNG HIỆU
                                </p>
                                <h2 class="hero-title">
                                    MẶT DỰNG ALU – <span class="text-amber-400">HỘP ĐÈN LED</span><br>
                                    BACKDROP &amp; TỔ CHỨC SỰ KIỆN
                                </h2>
                                <p class="hero-desc">
                                    Khảo sát tận nơi, thiết kế 3D sắc nét, thi công nhanh đúng tiến độ, bảo hành dài hạn cho Spa, Quán Cafe, Showroom, Văn phòng công ty.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                                    <a href="#du-an" class="hero-btn bg-amber-500 hover:bg-amber-600 text-slate-950 shadow-lg">
                                        Xem dự án đã làm <i class="fa-solid fa-images text-[10px]"></i>
                                    </a>
                                    <a href="#bang-gia" class="hero-btn bg-white/10 hover:bg-white/20 text-white border border-white/30">
                                        Bảng giá tham khảo
                                    </a>
                                </div>
                            </div>

                            <div class="hidden md:grid grid-cols-2 gap-3 lg:gap-4 w-[38%] max-w-[520px] shrink-0">
                                <div class="rounded-lg overflow-hidden border-2 border-amber-400/50 shadow-xl aspect-[4/3] bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800" alt="Quán sữa chua cô Tây" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/400x300/1e293b/f8fafc?text=Du+An+Alu'">
                                </div>
                                <div class="rounded-lg overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb&sz=w800" alt="Văn phòng bảo hiểm nhân thọ Hàn Quốc" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/400x300/1e293b/f8fafc?text=Hop+Den+LED'">
                                </div>
                                <div class="rounded-lg overflow-hidden border-2 border-white/25 shadow-xl aspect-[4/3] bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w800" alt="Backdrop Quầy Lễ Tân" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/400x300/1e293b/f8fafc?text=Backdrop'">
                                </div>
                                <div class="rounded-lg overflow-hidden border-2 border-amber-400/50 shadow-xl aspect-[4/3] bg-slate-900">
                                    <img src="https://drive.google.com/thumbnail?id=1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e&sz=w800" alt="Chữ nổi nghệ thuật" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/400x300/1e293b/f8fafc?text=Chu+Noi'">
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng slider đặt sát mép ngoài, không che vùng chữ -->
                <button type="button" onclick="prevSlide()" aria-label="Banner trước" class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/45 hover:bg-[#b91c1c] text-white flex items-center justify-center transition-colors">
                    <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
                </button>
                <button type="button" onclick="nextSlide()" aria-label="Banner sau" class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/45 hover:bg-[#b91c1c] text-white flex items-center justify-center transition-colors">
                    <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
                </button>

                <!-- Chấm chuyển slide -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" id="dot-0" onclick="goToSlide(0)" aria-label="Chuyển banner 1" class="w-6 h-2 rounded-full bg-amber-400 transition-all"></button>
                    <button type="button" id="dot-1" onclick="goToSlide(1)" aria-label="Chuyển banner 2" class="w-2.5 h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
                </div>
            </div>
        </section>

        <!-- SECTION 2: GIỚI THIỆU CÔNG TY (Đơn giản chuẩn Row 2 cột UX Builder) -->
        <section id="gioi-thieu" class="site-container py-5">
            <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 sm:p-6 lg:p-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-7">
                        <div class="flatsome-section-header">
                            <h2 class="flatsome-section-title">GIỚI THIỆU VỀ BIN LÊ HOÀNG</h2>
                        </div>
                        <h3 class="text-base sm:text-lg font-bold text-slate-900 mb-2">
                            CÔNG TY TNHH THƯƠNG MẠI DỊCH VỤ QUẢNG CÁO SỰ KIỆN BIN LÊ HOÀNG
                        </h3>
                        <p class="text-[13.5px] text-slate-600 leading-relaxed mb-3">
                            Tọa lạc tại <strong>319 Hùng Vương, Phường Tam Kỳ, TP Đà Nẵng</strong>, Công ty Quảng Cáo &amp; Sự Kiện <strong>Bin Lê Hoàng</strong> (MST: 4001246250) là đơn vị chuyên sâu trong lĩnh vực thiết kế, gia công và thi công trọn gói các hạng mục bảng hiệu quảng cáo, chữ nổi Mica – Inox – Alu, hộp đèn hút nổi, màn hình LED, mặt dựng Aluminium và trang trí nội ngoại thất.
                        </p>
                        <p class="text-[13.5px] text-slate-600 leading-relaxed mb-4">
                            Với xưởng sản xuất trực tiếp trang bị máy cắt CNC, máy khắc Laser hiện đại cùng đội ngũ thợ lành nghề, chúng tôi cam kết mang đến sản phẩm sắc nét, độ bền cao, tiến độ nhanh và mức giá tối ưu nhất cho mọi cửa hàng, doanh nghiệp.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 text-center">
                            <div class="bg-white border border-slate-200 rounded-lg p-3">
                                <div class="text-base sm:text-lg font-extrabold text-[#b91c1c]">Trực tiếp</div>
                                <div class="text-[11.5px] text-slate-600">Xưởng gia công</div>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3">
                                <div class="text-base sm:text-lg font-extrabold text-[#b91c1c]">Miễn phí</div>
                                <div class="text-[11.5px] text-slate-600">Khảo sát &amp; tư vấn</div>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3">
                                <div class="text-base sm:text-lg font-extrabold text-[#b91c1c]">Đúng hẹn</div>
                                <div class="text-[11.5px] text-slate-600">Thi công nhanh gọn</div>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3">
                                <div class="text-base sm:text-lg font-extrabold text-[#b91c1c]">12 - 36 Tháng</div>
                                <div class="text-[11.5px] text-slate-600">Bảo hành tận tâm</div>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-5">
                        <div class="grid grid-cols-2 gap-2.5">
                            <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w600" alt="Công trình bảng hiệu mặt tiền" class="w-full aspect-[4/3] object-cover rounded-lg border border-slate-200" onerror="this.src='https://placehold.co/400x300/f1f5f9/334155?text=Bin+Le+Hoang'">
                            <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w600" alt="Thi công Backdrop văn phòng" class="w-full aspect-[4/3] object-cover rounded-lg border border-slate-200" onerror="this.src='https://placehold.co/400x300/f1f5f9/334155?text=Backdrop'">
                            <img src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w600" alt="Gia công chữ nổi Inox 304" class="w-full aspect-[4/3] object-cover rounded-lg border border-slate-200" onerror="this.src='https://placehold.co/400x300/f1f5f9/334155?text=Chu+Inox'">
                            <img src="https://drive.google.com/thumbnail?id=1yrluJrYy9eBha9EyjVqXCHSfitifufGi&sz=w600" alt="Bảng quảng cáo Spa" class="w-full aspect-[4/3] object-cover rounded-lg border border-slate-200" onerror="this.src='https://placehold.co/400x300/f1f5f9/334155?text=Bang+Hieu+Spa'">
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- THANH KẾT QUẢ TÌM KIẾM / BỘ LỌC NHANH -->
        <section id="dich-vu" class="site-container pt-4 pb-2">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-200">
                <div class="flex flex-wrap items-center gap-1.5" id="categoryFilterBar">
                    <button type="button" onclick="filterByGroup('all')" data-group="all" class="filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-[#b91c1c] text-white transition-colors">Tất cả dịch vụ</button>
                    <button type="button" onclick="filterByGroup('chu-noi')" data-group="chu-noi" class="filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Bảng hiệu chữ nổi</button>
                    <button type="button" onclick="filterByGroup('hop-den')" data-group="hop-den" class="filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Bảng hiệu hộp đèn</button>
                    <button type="button" onclick="filterByGroup('led')" data-group="led" class="filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Đèn LED &amp; Điện tử</button>
                    <button type="button" onclick="filterByGroup('mat-dung')" data-group="mat-dung" class="filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Mặt dựng &amp; Nội ngoại thất</button>
                    <button type="button" onclick="filterByGroup('nganh-nghe')" data-group="nganh-nghe" class="filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">Theo ngành nghề</button>
                </div>
                <div id="searchStatusBar" class="hidden text-[12.5px] text-slate-600 flex items-center gap-2">
                    <span id="searchStatusText"></span>
                    <button type="button" onclick="clearSearch()" class="text-[#b91c1c] font-semibold underline">Xóa lọc</button>
                </div>
            </div>
        </section>

        <!-- SECTION 3: DANH SÁCH 5 NHÓM DỊCH VỤ / LOẠI BẢNG HIỆU (Mỗi nhóm 2 cột mobile, 4 cột desktop) -->
        <div id="productGroupsContainer" class="site-container space-y-8 py-4">
            <!-- Dữ liệu sản phẩm được render tự động từ JS để đồng bộ tìm kiếm, bộ lọc và giỏ hàng -->
        </div>

        <!-- SECTION 4: DỰ ÁN ĐÃ LÀM -->
        <section id="du-an" class="site-container py-6">
            <div class="flatsome-section-header">
                <h2 class="flatsome-section-title">DỰ ÁN ĐÃ LÀM</h2>
                <span class="text-[12px] text-slate-500 hidden sm:inline">Công trình thi công thực tế bởi Bin Lê Hoàng</span>
            </div>
            <div id="projectsGrid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
                <!-- Render tự động 4 dự án thực tế -->
            </div>
        </section>

        <!-- SECTION 5: BẢNG GIÁ THAM KHẢO -->
        <section id="bang-gia" class="site-container py-6">
            <div class="flatsome-section-header">
                <h2 class="flatsome-section-title">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                <a href="#form-bao-gia" class="text-[12px] font-semibold text-[#b91c1c] hover:underline">Nhận báo giá chi tiết &rarr;</a>
            </div>
            <div class="overflow-x-auto border border-slate-200 rounded-xl bg-white">
                <table class="w-full text-left">
                    <thead>
                        <tr class="bg-[#0f172a] text-white text-[12px] sm:text-[13px]">
                            <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                            <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách / Vật liệu chuẩn</th>
                            <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap">Đơn giá tham khảo</th>
                            <th class="py-3 px-3 sm:px-4 font-semibold whitespace-nowrap hidden sm:table-cell">Bảo hành</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-200 text-[12.5px] sm:text-[13px]">
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Mica có đèn LED</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600">Mica Đài Loan 3mm, uốn nổi chân, LED Hàn Quốc siêu sáng</td>
                            <td class="py-2.5 px-3 sm:px-4 font-bold text-[#b91c1c] whitespace-nowrap">1.150.000đ / m²</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600 hidden sm:table-cell">24 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Inox 304 vàng đồng / gương</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600">Inox 304 chống gỉ, cắt laser sắc nét, hàn chân chắc chắn</td>
                            <td class="py-2.5 px-3 sm:px-4 font-bold text-[#b91c1c] whitespace-nowrap">2.850.000đ / m²</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600 hidden sm:table-cell">36 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn bạt Hiflex / bạt 3M</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600">Khung sắt mạ kẽm, viền nhôm định hình, đèn LED thanh</td>
                            <td class="py-2.5 px-3 sm:px-4 font-bold text-[#b91c1c] whitespace-nowrap">580.000đ / m²</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600 hidden sm:table-cell">12 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn hút nổi Mica 40x60cm</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600">Mica hút nổi 2 mặt, khung nhôm sơn tĩnh điện, in UV</td>
                            <td class="py-2.5 px-3 sm:px-4 font-bold text-[#b91c1c] whitespace-nowrap">950.000đ / bộ</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600 hidden sm:table-cell">18 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Ốp mặt dựng Alu (Aluminium)</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600">Tấm Alu Alcorest / Triều Chen 3mm, khung xương sắt kẽm</td>
                            <td class="py-2.5 px-3 sm:px-4 font-bold text-[#b91c1c] whitespace-nowrap">620.000đ / m²</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600 hidden sm:table-cell">24 tháng</td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Biển LED ma trận / Đèn Neon Sign</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600">Module LED P10/P5 ngoài trời hoặc dây LED Neon silicon 12V</td>
                            <td class="py-2.5 px-3 sm:px-4 font-bold text-[#b91c1c] whitespace-nowrap">1.450.000đ / m²</td>
                            <td class="py-2.5 px-3 sm:px-4 text-slate-600 hidden sm:table-cell">18 tháng</td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <p class="text-[12px] text-slate-500 mt-2 italic">* Đơn giá có thể thay đổi theo kích thước thực tế, độ cao lắp đặt và yêu cầu thiết kế riêng. Liên hệ 0905.914.864 để nhận báo giá chính xác nhất.</p>
        </section>

        <!-- SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
        <section id="tin-tuc" class="site-container py-6">
            <div class="flatsome-section-header">
                <h2 class="flatsome-section-title">TIN TỨC &amp; KINH NGHIỆM QUẢNG CÁO</h2>
            </div>

            <!-- Danh mục bài viết trang chủ -->
            <div class="flex flex-wrap items-center gap-2 mb-4" id="newsCategoryBar">
                <button type="button" onclick="filterNews('all')" data-news-cat="all" class="news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold bg-[#b91c1c] text-white">Tất cả bài viết</button>
                <button type="button" onclick="filterNews('kinh-nghiem')" data-news-cat="kinh-nghiem" class="news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">Kinh nghiệm làm bảng hiệu</button>
                <button type="button" onclick="filterNews('xu-huong')" data-news-cat="xu-huong" class="news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">Xu hướng thiết kế</button>
                <button type="button" onclick="filterNews('tu-van')" data-news-cat="tu-van" class="news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200">Báo giá &amp; Tư vấn</button>
            </div>

            <div id="newsGrid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
                <!-- Render tự động các bài viết -->
            </div>
        </section>

        <!-- SECTION 7: FORM YÊU CẦU & BÁO GIÁ + FANPAGE FACEBOOK + GOOGLE MAP -->
        <section id="lien-he" class="site-container py-6">
            <div class="flatsome-section-header">
                <h2 class="flatsome-section-title">YÊU CẦU BÁO GIÁ – FANPAGE – BẢN ĐỒ</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                <!-- CỘT 1: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
                <div id="form-bao-gia" class="lg:col-span-5 bg-slate-50 border border-slate-200 rounded-xl p-4 sm:p-5 flex flex-col justify-between">
                    <div>
                        <h3 class="text-[15px] font-extrabold text-[#b91c1c] uppercase mb-1">Gửi yêu cầu khảo sát &amp; báo giá</h3>
                        <p class="text-[12.5px] text-slate-600 mb-4">Để lại thông tin, đội ngũ kỹ thuật Bin Lê Hoàng sẽ liên hệ tư vấn và gửi báo giá trong vòng 15 phút.</p>

                        <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3">
                            <div>
                                <label class="block text-[12px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                <input type="text" id="qName" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#b91c1c]">
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-[12px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input type="tel" id="qPhone" required placeholder="VD: 0905.xxx.xxx" class="w-full px-3 py-2 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#b91c1c]">
                                </div>
                                <div>
                                    <label class="block text-[12px] font-semibold text-slate-700 mb-1">Loại bảng hiệu quan tâm</label>
                                    <select id="qService" class="w-full px-3 py-2 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#b91c1c]">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Alu)</option>
                                        <option value="Bảng hiệu hộp đèn / LED vẫy">Bảng hiệu hộp đèn / LED vẫy</option>
                                        <option value="Bảng hiệu LED ma trận / Neon Sign">Bảng hiệu LED ma trận / Neon Sign</option>
                                        <option value="Ốp mặt dựng Alu / Vách ngăn CNC">Ốp mặt dựng Alu / Vách ngăn CNC</option>
                                        <option value="Bảng hiệu Spa / Cafe / Shop / Công ty">Bảng hiệu Spa / Cafe / Shop / Công ty</option>
                                        <option value="Backdrop lễ tân / Sự kiện">Backdrop lễ tân / Sự kiện</option>
                                    </select>
                                </div>
                            </div>
                            <div>
                                <label class="block text-[12px] font-semibold text-slate-700 mb-1">Kích thước dự kiến &amp; Nội dung yêu cầu</label>
                                <textarea id="qMessage" rows="3" placeholder="Ví dụ: Làm bảng hiệu ngang 4m x cao 1.2m, ốp Alu chữ nổi Mica có đèn..." class="w-full px-3 py-2 text-[13px] bg-white border border-slate-300 rounded-lg focus:outline-none focus:border-[#b91c1c]"></textarea>
                            </div>
                            <button type="submit" class="w-full py-2.5 px-4 bg-[#b91c1c] hover:bg-[#881313] text-white text-[13.5px] font-bold rounded-lg shadow transition-colors">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i> GỬI YÊU CẦU BÁO GIÁ
                            </button>
                        </form>
                    </div>
                </div>

                <!-- CỘT 2: FANPAGE FACEBOOK TRANG CHỦ -->
                <div class="lg:col-span-3 bg-white border border-slate-200 rounded-xl p-4 flex flex-col justify-between">
                    <div>
                        <h3 class="text-[14px] font-extrabold text-[#1877f2] uppercase mb-2 flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-lg"></i> Fanpage Facebook
                        </h3>
                        <!-- Khung nhúng Fanpage Facebook chính thức -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50 mb-3">
                            <iframe
                                title="Fanpage Quảng Cáo Sự Kiện Bin Lê Hoàng"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100068964319144&tabs=timeline&width=340&height=280&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[270px] border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                            ></iframe>
                        </div>
                    </div>
                    <!-- Thẻ liên kết trực tiếp Fanpage (hỗ trợ hiển thị đẹp cả khi trình duyệt chặn iframe Facebook) -->
                    <div class="bg-slate-50 rounded-lg p-3 border border-slate-200">
                        <div class="flex items-center gap-2.5 mb-2">
                            <img src="https://drive.google.com/thumbnail?id=10IEyBV4I27zNoORiTW63KdsZM86c1xh_&sz=w120" alt="Avatar Fanpage" class="w-10 h-10 rounded-full object-contain bg-white border border-slate-200 p-0.5 shrink-0" onerror="this.src='https://placehold.co/40x40/b91c1c/ffffff?text=BLH'">
                            <div class="min-w-0">
                                <div class="text-[12.5px] font-bold text-slate-900 truncate">Quảng Cáo Sự Kiện Bin Lê Hoàng</div>
                                <div class="text-[11px] text-slate-500">Cập nhật công trình thi công mỗi ngày</div>
                            </div>
                        </div>
                        <a href="https://www.facebook.com/profile.php?id=100068964319144" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-1.5 py-2 px-3 bg-[#1877f2] hover:bg-[#145dbf] text-white text-[12px] font-bold rounded-lg transition-colors">
                            <i class="fa-brands fa-facebook-f"></i> Theo dõi Fanpage ngay
                        </a>
                    </div>
                </div>

                <!-- CỘT 3: BẢN ĐỒ GOOGLE MAP TRANG CHỦ -->
                <div class="lg:col-span-4 bg-white border border-slate-200 rounded-xl p-4 flex flex-col justify-between">
                    <div>
                        <h3 class="text-[14px] font-extrabold text-[#b91c1c] uppercase mb-2 flex items-center gap-2">
                            <i class="fa-solid fa-location-dot"></i> Bản đồ Google Map
                        </h3>
                        <p class="text-[12px] text-slate-600 mb-2.5">
                            <strong>Địa chỉ:</strong> 319 Hùng Vương, Phường Tam Kỳ, TP Đà Nẵng
                        </p>
                        <div class="w-full h-[270px] rounded-lg overflow-hidden border border-slate-200 mb-3 bg-slate-100">
                            <iframe
                                title="Bản đồ Công ty Bin Lê Hoàng - 319 Hùng Vương, Phường Tam Kỳ, TP Đà Nẵng"
                                src="https://maps.google.com/maps?q=319%20H%C3%B9ng%20V%C6%B0%C6%A1ng,%20Ph%C6%B0%E1%BB%9Dng%20Tam%20K%E1%BB%B3,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                            ></iframe>
                        </div>
                    </div>
                    <a href="https://www.google.com/maps/search/?api=1&query=319+H%C3%B9ng+V%C6%B0%C6%A1ng,+Tam+K%E1%BB%B3,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-1.5 py-2 px-3 bg-slate-900 hover:bg-[#b91c1c] text-white text-[12px] font-bold rounded-lg transition-colors">
                        <i class="fa-solid fa-diamond-turn-right"></i> Xem chỉ đường trên Google Maps
                    </a>
                </div>
            </div>
        </section>

    </main>

    <!-- =====================================================================
         FOOTER CHUẨN FLATSOME 4 CỘT
         ===================================================================== -->
    <footer class="bg-[#0f172a] text-slate-300 pt-10 pb-6 border-t-4 border-[#b91c1c]">
        <div class="site-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-slate-800">
                <!-- Cột 1: Thông tin doanh nghiệp -->
                <div>
                    <div class="inline-block bg-white rounded-lg p-1.5 mb-3">
                        <img src="https://drive.google.com/thumbnail?id=10IEyBV4I27zNoORiTW63KdsZM86c1xh_&sz=w240" alt="Logo Bin Lê Hoàng" class="h-10 w-auto object-contain" onerror="this.src='https://placehold.co/140x40/b91c1c/ffffff?text=BIN+LE+HOANG'">
                    </div>
                    <h4 class="text-[13px] font-bold text-white uppercase mb-2 leading-snug">
                        CÔNG TY TNHH THƯƠNG MẠI DỊCH VỤ QUẢNG CÁO SỰ KIỆN BIN LÊ HOÀNG
                    </h4>
                    <ul class="space-y-1.5 text-[12.5px] list-none p-0 m-0">
                        <li><i class="fa-solid fa-location-dot text-amber-400 mr-1.5"></i> 319 Hùng Vương, Phường Tam Kỳ, TP Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-amber-400 mr-1.5"></i> Hotline / Zalo: <a href="tel:0905914864" class="text-white font-bold hover:text-amber-400">0905.914.864</a></li>
                        <li><i class="fa-solid fa-globe text-amber-400 mr-1.5"></i> Website: <a href="https://binlehoang.com" class="text-white hover:text-amber-400">binlehoang.com</a></li>
                        <li><i class="fa-solid fa-file-invoice text-amber-400 mr-1.5"></i> MST: 4001246250</li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-[13px] font-bold text-white uppercase pb-2 mb-3 border-b border-slate-700">Dịch vụ bảng hiệu</h4>
                    <ul class="space-y-2 text-[12.5px] list-none p-0 m-0">
                        <li><a href="#nhom-chu-noi" onclick="filterByGroup('chu-noi')" class="hover:text-amber-400 transition-colors">Bảng hiệu chữ nổi Mica – Inox – Alu</a></li>
                        <li><a href="#nhom-hop-den" onclick="filterByGroup('hop-den')" class="hover:text-amber-400 transition-colors">Bảng hiệu hộp đèn Hiflex – Hút nổi</a></li>
                        <li><a href="#nhom-led" onclick="filterByGroup('led')" class="hover:text-amber-400 transition-colors">Biển LED ma trận – Neon Sign – Màn hình LED</a></li>
                        <li><a href="#nhom-mat-dung" onclick="filterByGroup('mat-dung')" class="hover:text-amber-400 transition-colors">Ốp mặt dựng Alu – Vách ngăn CNC</a></li>
                        <li><a href="#nhom-nganh-nghe" onclick="filterByGroup('nganh-nghe')" class="hover:text-amber-400 transition-colors">Bảng hiệu Spa – Cafe – Shop – Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-[13px] font-bold text-white uppercase pb-2 mb-3 border-b border-slate-700">Hỗ trợ khách hàng</h4>
                    <ul class="space-y-2 text-[12.5px] list-none p-0 m-0">
                        <li><a href="#gioi-thieu" class="hover:text-amber-400 transition-colors">Giới thiệu công ty</a></li>
                        <li><a href="#du-an" class="hover:text-amber-400 transition-colors">Dự án đã thi công</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-400 transition-colors">Bảng giá thi công tham khảo</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-400 transition-colors">Tin tức &amp; Tư vấn làm bảng hiệu</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-400 transition-colors">Đăng ký khảo sát miễn phí</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối nhanh -->
                <div>
                    <h4 class="text-[13px] font-bold text-white uppercase pb-2 mb-3 border-b border-slate-700">Kết nối với chúng tôi</h4>
                    <p class="text-[12.5px] mb-3">Thời gian làm việc: Thứ 2 – Thứ 7 (07:30 – 17:30). Hỗ trợ tư vấn qua Zalo &amp; Hotline 24/7.</p>
                    <div class="flex flex-wrap gap-2">
                        <a href="https://zalo.me/0905914864" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#0068ff] hover:bg-[#0054cc] text-white text-[12px] font-bold">
                            <i class="fa-solid fa-comment-dots"></i> Zalo
                        </a>
                        <a href="https://www.facebook.com/profile.php?id=100068964319144" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#1877f2] hover:bg-[#145dbf] text-white text-[12px] font-bold">
                            <i class="fa-brands fa-facebook-f"></i> Facebook
                        </a>
                        <a href="tel:0905914864" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#b91c1c] hover:bg-[#881313] text-white text-[12px] font-bold">
                            <i class="fa-solid fa-phone-volume"></i> 0905.914.864
                        </a>
                    </div>
                </div>
            </div>
            <div class="pt-5 text-center text-[12px] text-slate-400">
                &copy; 2026 <strong class="text-white">binlehoang.com</strong> – CÔNG TY TNHH THƯƠNG MẠI DỊCH VỤ QUẢNG CÁO SỰ KIỆN BIN LÊ HOÀNG.
            </div>
        </div>
    </footer>

    <!-- =====================================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO - FACEBOOK - HOTLINE
         Tương thích hoàn hảo trên máy tính (góc phải dưới) & điện thoại (thanh đáy 3 nút)
         ===================================================================== -->
    <!-- Giao diện Máy tính -->
    <div class="hidden md:flex fixed right-4 bottom-5 z-50 flex-col gap-2.5 items-end">
        <a href="https://zalo.me/0905914864" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2.5 pl-3.5 pr-4 py-2.5 rounded-full bg-[#0068ff] hover:bg-[#0052cc] text-white shadow-lg transition-transform hover:scale-105">
            <span class="w-7 h-7 rounded-full bg-white text-[#0068ff] font-extrabold text-[11px] flex items-center justify-center">Zalo</span>
            <span class="text-[12.5px] font-bold">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=100068964319144" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2.5 pl-3.5 pr-4 py-2.5 rounded-full bg-[#1877f2] hover:bg-[#145dbf] text-white shadow-lg transition-transform hover:scale-105">
            <span class="w-7 h-7 rounded-full bg-white text-[#1877f2] flex items-center justify-center"><i class="fa-brands fa-facebook-f text-sm"></i></span>
            <span class="text-[12.5px] font-bold">Facebook</span>
        </a>
        <a href="tel:0905914864" class="hotline-pulse flex items-center gap-2.5 pl-3.5 pr-4 py-2.5 rounded-full bg-[#b91c1c] hover:bg-[#881313] text-white shadow-xl transition-transform hover:scale-105">
            <span class="w-7 h-7 rounded-full bg-white text-[#b91c1c] flex items-center justify-center"><i class="fa-solid fa-phone-volume text-sm"></i></span>
            <span class="text-[13px] font-extrabold">0905.914.864</span>
        </a>
    </div>

    <!-- Giao diện Điện thoại (Thanh 3 nút nổi bật sát đáy, dễ bấm 1 tay, không tràn viền) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 shadow-[0_-4px_16px_rgba(0,0,0,0.1)] grid grid-cols-3 gap-1.5 p-1.5">
        <a href="https://zalo.me/0905914864" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068ff] text-white text-[12px] font-bold">
            <i class="fa-solid fa-comment-dots"></i> Zalo
        </a>
        <a href="https://www.facebook.com/profile.php?id=100068964319144" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877f2] text-white text-[12px] font-bold">
            <i class="fa-brands fa-facebook-f"></i> Facebook
        </a>
        <a href="tel:0905914864" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#b91c1c] text-white text-[12px] font-bold">
            <i class="fa-solid fa-phone-volume"></i> Hotline
        </a>
    </div>

    <!-- =====================================================================
         MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN
         ===================================================================== -->
    <div id="detailModal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/60 p-3 sm:p-5" onclick="if(event.target===this) closeDetailModal()">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeDetailModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-900/70 hover:bg-[#b91c1c] text-white flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalBody" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- =====================================================================
         MODAL ĐỌC BÀI VIẾT TIN TỨC
         ===================================================================== -->
    <div id="articleModal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/60 p-3 sm:p-5" onclick="if(event.target===this) closeArticleModal()">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeArticleModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-900/70 hover:bg-[#b91c1c] text-white flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="articleModalBody" class="p-5 sm:p-6"></div>
        </div>
    </div>

    <!-- =====================================================================
         NGĂN KÉO GIỎ HÀNG / BÁO GIÁ CHUẨN FLATSOME
         ===================================================================== -->
    <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-[85] hidden" onclick="closeCartDrawer()"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-[95] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 bg-[#0f172a] text-white">
            <div class="font-bold text-sm flex items-center gap-2">
                <i class="fa-solid fa-bag-shopping text-amber-400"></i> GIỎ HÀNG BÁO GIÁ
            </div>
            <button type="button" onclick="closeCartDrawer()" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="border-t border-slate-200 p-4 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold text-slate-900">
                <span>Tạm tính:</span>
                <span id="cartTotalPrice" class="text-[#b91c1c] text-base">0đ</span>
            </div>
            <button type="button" onclick="proceedCartToQuote()" class="w-full py-2.5 bg-[#b91c1c] hover:bg-[#881313] text-white font-bold text-[13px] rounded-lg transition-colors">
                Gửi danh sách nhận báo giá ngay
            </button>
        </div>
    </aside>

    <!-- HỘP THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) -->
    <div id="toastContainer" class="fixed top-20 right-3 sm:right-5 z-[110] space-y-2 pointer-events-none max-w-[90vw]"></div>

    <!-- =====================================================================
         JAVASCRIPT XỬ LÝ TOÀN BỘ DỮ LIỆU, BANNER 3 GIÂY, TÌM KIẾM, GIỎ HÀNG
         ===================================================================== -->
    <script>
        /* =========================================================
           1. HÀM TẠO LINK ẢNH GOOGLE DRIVE CÓ FALLBACK AN TOÀN
           ========================================================= */
        function driveImgUrl(fileId, width = 700) {
            return `https://drive.google.com/thumbnail?id=${fileId}&sz=w${width}`;
        }

        function imgOnError(fileId, label) {
            const safeLabel = encodeURIComponent(label);
            return `if(!this.dataset.f1){this.dataset.f1=1;this.src='https://lh3.googleusercontent.com/d/${fileId}=w700';}else if(!this.dataset.f2){this.dataset.f2=1;this.src='https://placehold.co/600x450/f1f5f9/334155?text=${safeLabel}';}`;
        }

        /* =========================================================
           2. DỮ LIỆU 5 NHÓM DỊCH VỤ / 18 SẢN PHẨM ĐÚNG ẢNH & TÊN
           ========================================================= */
        const SERVICE_GROUPS = [
            {
                key: 'chu-noi',
                anchor: 'nhom-chu-noi',
                title: 'BẢNG HIỆU CHỮ NỔI',
                subtitle: 'Gia công CNC / Laser sắc nét, độ bền cao ngoài trời'
            },
            {
                key: 'hop-den',
                anchor: 'nhom-hop-den',
                title: 'BẢNG HIỆU HỘP ĐÈN',
                subtitle: 'Phát sáng nổi bật ban đêm, thu hút khách hàng từ xa'
            },
            {
                key: 'led',
                anchor: 'nhom-led',
                title: 'BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ',
                subtitle: 'Ánh sáng rực rỡ, linh hoạt thay đổi nội dung quảng cáo'
            },
            {
                key: 'mat-dung',
                anchor: 'nhom-mat-dung',
                title: 'MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT',
                subtitle: 'Thi công mặt tiền sang trọng, nâng tầm diện mạo cửa hàng'
            },
            {
                key: 'nganh-nghe',
                anchor: 'nhom-nganh-nghe',
                title: 'DỊCH VỤ THEO NGÀNH NGHỀ',
                subtitle: 'Thiết kế nhận diện chuyên biệt cho từng mô hình kinh doanh'
            }
        ];

        const PRODUCTS = [
            // NHÓM 1: BẢNG HIỆU CHỮ NỔI
            {
                id: 'sp-1',
                group: 'chu-noi',
                subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 1450000,
                salePrice: 1150000,
                unit: '/m²',
                desc: 'Chữ nổi mặt Mica vàng Đài Loan kết hợp viền Inox 304 vàng gương sang trọng, có thể lắp đèn LED hắt sáng mặt hoặc sáng chân siêu nổi bật.'
            },
            {
                id: 'sp-2',
                group: 'chu-noi',
                subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 3400000,
                salePrice: 2850000,
                unit: '/m²',
                desc: 'Gia công từ tấm Inox 304 chống gỉ sét tuyệt đối, bề mặt vàng đồng cao cấp, bền đẹp vượt thời gian trong điều kiện thời tiết miền Trung.'
            },
            {
                id: 'sp-3',
                group: 'chu-noi',
                subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 1800000,
                salePrice: 1450000,
                unit: '/m²',
                desc: 'Chữ nổi tôn mạ kẽm uốn nổi chuyên dụng cho bảng hiệu kích thước lớn trên nóc tòa nhà, nhà xưởng, sơn tĩnh điện bền màu.'
            },
            {
                id: 'sp-4',
                group: 'chu-noi',
                subCategory: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1100000,
                salePrice: 890000,
                unit: '/m²',
                desc: 'Chữ nổi Aluminium nhẹ, cứng cáp, chịu nắng mưa tốt, đa dạng màu sắc (gương vàng, đen, đỏ, trắng) với chi phí đầu tư tiết kiệm.'
            },

            // NHÓM 2: BẢNG HIỆU HỘP ĐÈN
            {
                id: 'sp-5',
                group: 'hop-den',
                subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 720000,
                salePrice: 580000,
                unit: '/m²',
                desc: 'Hộp đèn khung sắt mạ kẽm căng bạt Hiflex xuyên sáng hoặc bạt 3M cao cấp, in kỹ thuật số sắc nét, hệ thống đèn LED tiết kiệm điện.'
            },
            {
                id: 'sp-6',
                group: 'hop-den',
                subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1150000,
                salePrice: 950000,
                unit: '/bộ',
                desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40x60cm, khung nhôm định hình sơn tĩnh điện chống nước, in UV trực tiếp hoặc dán decal sắc nét.'
            },
            {
                id: 'sp-7',
                group: 'hop-den',
                subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1650000,
                salePrice: 1350000,
                unit: '/bộ',
                desc: 'Tranh điện siêu mỏng nắp bật hoặc hít nam châm, dễ dàng thay đổi hình ảnh menu, poster quảng cáo cho quán trà sữa, showroom, spa.'
            },
            {
                id: 'sp-8',
                group: 'hop-den',
                subCategory: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1500000,
                salePrice: 1200000,
                unit: '/bộ',
                desc: 'Biển LED vẫy 2 mặt nhấp nháy nổi bật, góc nhìn rộng dọc tuyến phố, giúp khách đi đường dễ dàng nhận diện cửa hàng từ xa.'
            },

            // NHÓM 3: BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ
            {
                id: 'sp-9',
                group: 'led',
                subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 5200000,
                salePrice: 4450000,
                unit: '/m²',
                desc: 'Biển LED ma trận 1 màu, 3 màu hoặc Full Color chạy chữ thông minh, dễ dàng cập nhật thông điệp khuyến mãi ngay trên điện thoại.'
            },
            {
                id: 'sp-10',
                group: 'led',
                subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1850000,
                salePrice: 1490000,
                unit: '/bộ',
                desc: 'Đèn Neon Sign LED dây silicon dẻo 12V an toàn, không tỏa nhiệt, uốn logo & chữ nghệ thuật trên nền Mica trong suốt cực kỳ bắt mắt.'
            },
            {
                id: 'sp-11',
                group: 'led',
                subCategory: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 14500000,
                salePrice: 12500000,
                unit: '/m²',
                desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời (P2.5, P3, P4, P5), hiển thị video độ phân giải cao, sống động cả ban ngày.'
            },

            // NHÓM 4: MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT
            {
                id: 'sp-12',
                group: 'mat-dung',
                subCategory: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm Alu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 750000,
                salePrice: 620000,
                unit: '/m²',
                desc: 'Ốp mặt dựng tấm Aluminium ngoài trời chuẩn kỹ thuật phay rãnh gấp góc, khung sắt hộp mạ kẽm chắc chắn, chống thấm và cách nhiệt hiệu quả.'
            },
            {
                id: 'sp-13',
                group: 'mat-dung',
                subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1350000,
                salePrice: 1120000,
                unit: '/m²',
                desc: 'Cắt khắc CNC hoa văn tinh xảo trên vật liệu gỗ MDF, nhựa Pima, Alu hoặc Mica làm vách ngăn trang trí spa, văn phòng, nhà hàng.'
            },
            {
                id: 'sp-14',
                group: 'mat-dung',
                subCategory: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 320000,
                salePrice: 250000,
                unit: '/m²',
                desc: 'In tranh dán tường 3D vải lụa cao cấp và thi công decal mờ, decal cắt logo kính văn phòng sắc nét, thi công sạch đẹp trong ngày.'
            },

            // NHÓM 5: DỊCH VỤ THEO NGÀNH NGHỀ
            {
                id: 'sp-15',
                group: 'nganh-nghe',
                subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 6500000,
                salePrice: 5400000,
                unit: '/gói',
                desc: 'Thiết kế thi công bảng hiệu Spa, Thẩm mỹ viện phong cách tinh tế, sang trọng với nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương phát sáng.'
            },
            {
                id: 'sp-16',
                group: 'nganh-nghe',
                subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 4800000,
                salePrice: 3950000,
                unit: '/gói',
                desc: 'Bảng hiệu Quán Cafe, Trà sữa, Nhà hàng ấn tượng, kết hợp chữ nổi sáng đèn, hộp đèn hút nổi và đèn LED trang trí thu hút khách check-in.'
            },
            {
                id: 'sp-17',
                group: 'nganh-nghe',
                subCategory: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 5500000,
                salePrice: 4600000,
                unit: '/gói',
                desc: 'Thi công trọn gói mặt tiền Shop thời trang, Showroom hiện đại, làm nổi bật phong cách thương hiệu và tối ưu hiệu ứng ánh sáng buổi tối.'
            },
            {
                id: 'sp-18',
                group: 'nganh-nghe',
                subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 3800000,
                salePrice: 3150000,
                unit: '/gói',
                desc: 'Làm bảng hiệu công ty, bảng tên Inox ăn mòn, bảng Mica kính văn phòng và bảng lớn nhà xưởng chuẩn nhận diện doanh nghiệp.'
            }
        ];

        /* =========================================================
           3. DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM THỰC TẾ
           ========================================================= */
        const PROJECTS = [
            {
                id: 'da-1',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                desc: 'Thi công trọn gói bảng hiệu mặt tiền ốp tấm Alu kết hợp bộ chữ nổi sắc nét và hệ thống đèn chiếu sáng nổi bật cho Quán sữa chua cô Tây.'
            },
            {
                id: 'da-2',
                category: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                desc: 'Thi công hạng mục bảng hiệu, hộp đèn LED sáng đồng đều chuẩn bộ nhận diện thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'da-3',
                category: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                desc: 'Thiết kế và lắp đặt Backdrop Quầy Lễ Tân kết hợp chữ nổi Mica – Inox sáng chân tinh tế, tạo ấn tượng chuyên nghiệp ngay từ sảnh đón tiếp.'
            },
            {
                id: 'da-4',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                desc: 'Gia công lắp đặt bộ chữ nổi nghệ thuật uốn lượn mềm mại, ánh sáng ấm áp nổi bật không gian nội thất và nhận diện thương hiệu.'
            }
        ];

        /* =========================================================
           4. DỮ LIỆU DANH MỤC BÀI VIẾT TRANG CHỦ
           ========================================================= */
        const ARTICLES = [
            {
                id: 'bv-1',
                cat: 'kinh-nghiem',
                catLabel: 'Kinh nghiệm làm bảng hiệu',
                date: '15/12/2026',
                title: 'Kinh nghiệm chọn bảng hiệu chữ nổi Mica hay Inox 304 bền đẹp ngoài trời',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh ưu nhược điểm, độ bền màu và chi phí giữa chữ nổi Mica có đèn và chữ nổi Inox vàng đồng 304.',
                content: 'Khi đầu tư bảng hiệu mặt tiền tại khu vực miền Trung có nắng gắt và mưa bão, việc chọn đúng vật liệu quyết định trực tiếp đến tuổi thọ bảng hiệu. Chữ nổi Mica Đài Loan 3mm cho khả năng xuyên sáng rực rỡ vào ban đêm, đa dạng màu sắc và giá thành hợp lý. Trong khi đó, chữ nổi Inox 304 vàng đồng hoặc vàng gương tạo cảm giác sang trọng, không gỉ sét và rất phù hợp cho Spa, công ty, showroom cao cấp. Giải pháp kết hợp mặt Mica + viền Inox 304 đang được khách hàng của Bin Lê Hoàng lựa chọn nhiều nhất.'
            },
            {
                id: 'bv-2',
                cat: 'xu-huong',
                catLabel: 'Xu hướng thiết kế',
                date: '08/12/2026',
                title: 'Top mẫu bảng hiệu Quán Cafe, Spa và Shop thời trang thu hút khách hàng',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                excerpt: 'Gợi ý phối màu nền Alu, hộp đèn hút nổi và đèn Neon Sign LED giúp mặt tiền nổi bật cả ngày lẫn đêm.',
                content: 'Xu hướng thiết kế bảng hiệu hiện đại ưu tiên bố cục tối giản, phông chữ rõ ràng dễ đọc từ khoảng cách 20–30m và tập trung vào hiệu ứng ánh sáng LED. Đối với Quán Cafe và Shop thời trang, kết hợp mặt dựng Alu màu trầm hoặc lam sóng cùng chữ nổi hắt sáng chân và một hộp đèn hút nổi Mica 40x60cm treo vuông góc mặt tiền sẽ tăng khả năng thu hút khách đi đường gấp đôi.'
            },
            {
                id: 'bv-3',
                cat: 'tu-van',
                catLabel: 'Báo giá & Tư vấn',
                date: '01/12/2026',
                title: 'Quy trình khảo sát, thiết kế 3D và thi công bảng hiệu trọn gói tại Tam Kỳ – Đà Nẵng',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: '4 bước làm việc minh bạch từ đo đạc thực tế, duyệt bản vẽ đến gia công lắp đặt và bảo hành dài hạn.',
                content: 'Tại Công ty Quảng Cáo Sự Kiện Bin Lê Hoàng (319 Hùng Vương, Phường Tam Kỳ, TP Đà Nẵng), mọi công trình đều triển khai theo 4 bước rõ ràng: (1) Tiếp nhận yêu cầu & khảo sát đo đạc tận nơi miễn phí; (2) Lên phương án vật liệu, bản vẽ phối cảnh và báo giá chi tiết không phát sinh; (3) Gia công trực tiếp tại xưởng bằng máy CNC/Laser hiện đại; (4) Lắp đặt an toàn, nghiệm thu ánh sáng và kích hoạt chế độ bảo hành từ 12 đến 36 tháng.'
            },
            {
                id: 'bv-4',
                cat: 'kinh-nghiem',
                catLabel: 'Kinh nghiệm làm bảng hiệu',
                date: '22/11/2026',
                title: 'Lưu ý quan trọng khi lắp đặt hộp đèn LED vẫy và biển LED ma trận chạy chữ',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                excerpt: 'Cách chọn nguồn LED chống nước, độ sáng phù hợp và vị trí treo an toàn giúp bảng điện tử hoạt động bền bỉ.',
                content: 'Để biển LED ma trận và hộp đèn LED vẫy hoạt động ổn định nhiều năm, yếu tố quan trọng nhất là bộ nguồn 5V/12V chuẩn công suất và kỹ thuật chống thấm keo silicon tại các khớp nối khung nhôm. Bin Lê Hoàng luôn sử dụng module LED chính hãng có độ sáng đồng đều, hỗ trợ cài đặt đổi chữ ngay trên điện thoại và bảo trì nhanh chóng khi khách hàng cần.'
            }
        ];

        /* =========================================================
           5. TRẠNG THÁI ỨNG DỤNG (LỌC, TÌM KIẾM, GIỎ HÀNG, SLIDER)
           ========================================================= */
        let activeGroup = 'all';
        let currentSearch = '';
        let activeNewsCat = 'all';
        let cart = [];

        function formatVND(num) {
            return Number(num).toLocaleString('vi-VN') + 'đ';
        }

        function calcDiscountPercent(oldPrice, salePrice) {
            if (!oldPrice || oldPrice <= salePrice) return 0;
            return Math.round(((oldPrice - salePrice) / oldPrice) * 100);
        }

        /* =========================================================
           6. RENDER SẢN PHẨM THEO 5 NHÓM DỊCH VỤ (CHUẨN FLATSOME)
           ========================================================= */
        function renderProductGroups() {
            const container = document.getElementById('productGroupsContainer');
            const query = currentSearch.trim().toLowerCase();
            let html = '';
            let totalMatched = 0;

            SERVICE_GROUPS.forEach(group => {
                if (activeGroup !== 'all' && activeGroup !== group.key) return;

                const items = PRODUCTS.filter(p => {
                    if (p.group !== group.key) return false;
                    if (!query) return true;
                    return (
                        p.name.toLowerCase().includes(query) ||
                        p.subCategory.toLowerCase().includes(query) ||
                        group.title.toLowerCase().includes(query)
                    );
                });

                if (items.length === 0) return;
                totalMatched += items.length;

                const cardsHtml = items.map(p => {
                    const pct = calcDiscountPercent(p.oldPrice, p.salePrice);
                    return `
                        <article class="flatsome-product-card">
                            <div class="product-thumb-wrap cursor-pointer" onclick="openProductById('${p.id}')">
                                ${pct > 0 ? `<span class="flatsome-sale-badge">-${pct}%</span>` : ''}
                                <img
                                    src="${driveImgUrl(p.driveId, 600)}"
                                    alt="${p.name}"
                                    loading="lazy"
                                    onerror="${imgOnError(p.driveId, p.name)}"
                                >
                            </div>
                            <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                                <div>
                                    <div class="text-[10.5px] sm:text-[11px] text-slate-400 mb-1 leading-tight">${p.subCategory}</div>
                                    <h3 class="flatsome-product-title cursor-pointer hover:text-[#b91c1c]" onclick="openProductById('${p.id}')">${p.name}</h3>
                                </div>
                                <div class="mt-2 pt-2 border-t border-slate-100">
                                    <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                                        <span class="flatsome-price-old">${formatVND(p.oldPrice)}</span>
                                        <span class="flatsome-price-sale">${formatVND(p.salePrice)}<span class="text-[10.5px] font-medium text-slate-500">${p.unit}</span></span>
                                    </div>
                                    <button type="button" onclick="addToCart('${p.id}')" class="w-full py-1.5 px-2 rounded-md border border-[#b91c1c] text-[#b91c1c] hover:bg-[#b91c1c] hover:text-white text-[11.5px] sm:text-[12px] font-semibold transition-colors">
                                        <i class="fa-solid fa-cart-plus mr-1"></i> Thêm giỏ hàng
                                    </button>
                                </div>
                            </div>
                        </article>
                    `;
                }).join('');

                html += `
                    <section id="${group.anchor}" class="scroll-mt-32">
                        <div class="flatsome-section-header">
                            <h2 class="flatsome-section-title">${group.title}</h2>
                            <span class="text-[12px] text-slate-500 hidden md:inline">${group.subtitle}</span>
                        </div>
                        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                            ${cardsHtml}
                        </div>
                    </section>
                `;
            });

            if (totalMatched === 0) {
                html = `
                    <div class="text-center py-12 bg-slate-50 rounded-xl border border-slate-200">
                        <i class="fa-solid fa-magnifying-glass text-2xl text-slate-400 mb-2"></i>
                        <p class="text-sm font-semibold text-slate-700 mb-1">Không tìm thấy sản phẩm phù hợp với "${currentSearch}"</p>
                        <button type="button" onclick="clearSearch()" class="mt-2 px-4 py-2 bg-[#b91c1c] text-white text-xs font-bold rounded-lg">Xem tất cả sản phẩm</button>
                    </div>
                `;
            }

            container.innerHTML = html;

            // Cập nhật thanh trạng thái tìm kiếm
            const statusBar = document.getElementById('searchStatusBar');
            const statusText = document.getElementById('searchStatusText');
            if (query) {
                statusBar.classList.remove('hidden');
                statusText.textContent = `Tìm thấy ${totalMatched} sản phẩm cho "${currentSearch}"`;
            } else {
                statusBar.classList.add('hidden');
            }
        }

        /* =========================================================
           7. RENDER 4 DỰ ÁN ĐÃ LÀM
           ========================================================= */
        function renderProjects() {
            const grid = document.getElementById('projectsGrid');
            grid.innerHTML = PROJECTS.map(pr => `
                <article class="flatsome-product-card cursor-pointer" onclick="openProductById('${pr.id}')">
                    <div class="product-thumb-wrap">
                        <img
                            src="${driveImgUrl(pr.driveId, 600)}"
                            alt="${pr.name}"
                            loading="lazy"
                            onerror="${imgOnError(pr.driveId, pr.name)}"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="text-[10.5px] sm:text-[11px] font-semibold text-[#b91c1c] mb-1 leading-tight">${pr.category}</div>
                            <h3 class="flatsome-product-title">${pr.name}</h3>
                        </div>
                        <div class="text-[11.5px] text-slate-500 mt-1.5 font-medium hover:text-[#b91c1c]">
                            Xem chi tiết công trình &rarr;
                        </div>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================
           8. RENDER DANH MỤC BÀI VIẾT TRANG CHỦ
           ========================================================= */
        function renderNews() {
            const grid = document.getElementById('newsGrid');
            const filtered = activeNewsCat === 'all' ? ARTICLES : ARTICLES.filter(a => a.cat === activeNewsCat);

            grid.innerHTML = filtered.map(a => `
                <article class="flatsome-product-card cursor-pointer" onclick="openArticle('${a.id}')">
                    <div class="product-thumb-wrap">
                        <img
                            src="${driveImgUrl(a.driveId, 600)}"
                            alt="${a.title}"
                            loading="lazy"
                            onerror="${imgOnError(a.driveId, a.title)}"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="flex items-center justify-between text-[10.5px] text-slate-400 mb-1 gap-1">
                                <span class="text-[#b91c1c] font-semibold">${a.catLabel}</span>
                                <span>${a.date}</span>
                            </div>
                            <h3 class="flatsome-product-title">${a.title}</h3>
                            <p class="text-[11.5px] text-slate-500 leading-relaxed hidden sm:block">${a.excerpt}</p>
                        </div>
                        <div class="text-[11.5px] font-semibold text-[#b91c1c] mt-2">Đọc tiếp &rarr;</div>
                    </div>
                </article>
            `).join('');
        }

        function filterNews(cat) {
            activeNewsCat = cat;
            document.querySelectorAll('.news-cat-btn').forEach(btn => {
                if (btn.dataset.newsCat === cat) {
                    btn.className = 'news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold bg-[#b91c1c] text-white';
                } else {
                    btn.className = 'news-cat-btn px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200';
                }
            });
            renderNews();
        }

        /* =========================================================
           9. LỌC NHÓM DỊCH VỤ & TÌM KIẾM TRỰC TIẾP
           ========================================================= */
        function filterByGroup(groupKey) {
            activeGroup = groupKey;
            document.querySelectorAll('.filter-pill').forEach(btn => {
                if (btn.dataset.group === groupKey) {
                    btn.className = 'filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-[#b91c1c] text-white transition-colors';
                } else {
                    btn.className = 'filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors';
                }
            });
            renderProductGroups();
        }

        function handleLiveSearch(val) {
            currentSearch = val;
            if (val.trim().length > 0 && activeGroup !== 'all') {
                activeGroup = 'all';
                document.querySelectorAll('.filter-pill').forEach(btn => {
                    btn.className = btn.dataset.group === 'all'
                        ? 'filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-[#b91c1c] text-white transition-colors'
                        : 'filter-pill px-3 py-1.5 rounded-md text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors';
                });
            }
            renderProductGroups();
        }

        function handleSearchSubmit(e) {
            e.preventDefault();
            const val = document.getElementById('searchInput').value;
            handleLiveSearch(val);
            document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
        }

        function clearSearch() {
            document.getElementById('searchInput').value = '';
            currentSearch = '';
            filterByGroup('all');
        }

        function resetFilterAndScroll(targetId) {
            currentSearch = '';
            const input = document.getElementById('searchInput');
            if (input) input.value = '';
            filterByGroup('all');
            const el = document.getElementById(targetId);
            if (el) el.scrollIntoView({ behavior: 'smooth' });
        }

        /* =========================================================
           10. SLIDER BANNER TỰ TRƯỢT ĐÚNG 3 GIÂY (3000MS)
           ========================================================= */
        let currentSlide = 0;
        const totalSlides = 2;
        let slideInterval = null;

        function updateSliderUI() {
            const track = document.getElementById('heroSlidesTrack');
            track.style.transform = `translateX(-${currentSlide * 100}%)`;
            for (let i = 0; i < totalSlides; i++) {
                const dot = document.getElementById(`dot-${i}`);
                if (dot) {
                    dot.className = i === currentSlide
                        ? 'w-6 h-2 rounded-full bg-amber-400 transition-all'
                        : 'w-2.5 h-2 rounded-full bg-white/50 hover:bg-white transition-all';
                }
            }
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateSliderUI();
            restartAutoSlide();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
            updateSliderUI();
            restartAutoSlide();
        }

        function goToSlide(idx) {
            currentSlide = idx;
            updateSliderUI();
            restartAutoSlide();
        }

        function restartAutoSlide() {
            if (slideInterval) clearInterval(slideInterval);
            slideInterval = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSliderUI();
            }, 3000); // Tự động trượt mỗi 3 giây
        }

        // Hỗ trợ vuốt ngang trên điện thoại cho banner
        (function initTouchSwipe() {
            const slider = document.getElementById('heroSlider');
            let startX = 0;
            slider.addEventListener('touchstart', e => {
                startX = e.touches[0].clientX;
            }, { passive: true });
            slider.addEventListener('touchend', e => {
                const endX = e.changedTouches[0].clientX;
                const diff = startX - endX;
                if (Math.abs(diff) > 40) {
                    if (diff > 0) nextSlide();
                    else prevSlide();
                }
            }, { passive: true });
        })();

        /* =========================================================
           11. MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN & BÀI VIẾT
           ========================================================= */
        function openProductById(id) {
            const product = PRODUCTS.find(p => p.id === id);
            const project = PROJECTS.find(pr => pr.id === id);
            const item = product || project;
            if (!item) return;

            const body = document.getElementById('detailModalBody');
            if (product) {
                const pct = calcDiscountPercent(product.oldPrice, product.salePrice);
                body.innerHTML = `
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                        <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-50 aspect-[4/3]">
                            ${pct > 0 ? `<span class="flatsome-sale-badge">-${pct}%</span>` : ''}
                            <img src="${driveImgUrl(product.driveId, 900)}" alt="${product.name}" class="w-full h-full object-cover" onerror="${imgOnError(product.driveId, product.name)}">
                        </div>
                        <div>
                            <div class="text-[11.5px] font-semibold text-[#b91c1c] uppercase mb-1">${product.subCategory}</div>
                            <h3 class="text-base sm:text-lg font-extrabold text-slate-900 mb-2">${product.name}</h3>
                            <div class="flex items-baseline gap-2 mb-3">
                                <span class="text-xs text-slate-400 line-through">${formatVND(product.oldPrice)}</span>
                                <span class="text-lg font-extrabold text-[#b91c1c]">${formatVND(product.salePrice)} <span class="text-xs font-medium text-slate-500">${product.unit}</span></span>
                            </div>
                            <p class="text-[13px] text-slate-600 leading-relaxed mb-4">${product.desc}</p>
                            <div class="space-y-2">
                                <button type="button" onclick="addToCart('${product.id}'); closeDetailModal();" class="w-full py-2.5 px-4 bg-[#b91c1c] hover:bg-[#881313] text-white text-[13px] font-bold rounded-lg transition-colors">
                                    <i class="fa-solid fa-cart-plus mr-1.5"></i> Thêm vào giỏ hàng báo giá
                                </button>
                                <div class="grid grid-cols-2 gap-2">
                                    <a href="https://zalo.me/0905914864" target="_blank" rel="noopener noreferrer" class="py-2 px-3 bg-[#0068ff] text-white text-[12px] font-bold rounded-lg text-center">Chat Zalo tư vấn</a>
                                    <a href="tel:0905914864" class="py-2 px-3 bg-slate-900 text-white text-[12px] font-bold rounded-lg text-center">Gọi 0905.914.864</a>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            } else {
                body.innerHTML = `
                    <div>
                        <div class="rounded-lg overflow-hidden border border-slate-200 mb-4 aspect-[16/10] bg-slate-50">
                            <img src="${driveImgUrl(project.driveId, 1000)}" alt="${project.name}" class="w-full h-full object-cover" onerror="${imgOnError(project.driveId, project.name)}">
                        </div>
                        <div class="text-[11.5px] font-bold text-[#b91c1c] uppercase mb-1">${project.category}</div>
                        <h3 class="text-lg font-extrabold text-slate-900 mb-2">Dự án: ${project.name}</h3>
                        <p class="text-[13.5px] text-slate-600 leading-relaxed mb-4">${project.desc}</p>
                        <div class="flex flex-wrap gap-2">
                            <a href="#form-bao-gia" onclick="closeDetailModal()" class="py-2.5 px-4 bg-[#b91c1c] text-white text-[12.5px] font-bold rounded-lg">Yêu cầu thi công mẫu tương tự</a>
                            <a href="https://zalo.me/0905914864" target="_blank" rel="noopener noreferrer" class="py-2.5 px-4 bg-[#0068ff] text-white text-[12.5px] font-bold rounded-lg">Tư vấn qua Zalo</a>
                        </div>
                    </div>
                `;
            }

            const modal = document.getElementById('detailModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openArticle(id) {
            const art = ARTICLES.find(a => a.id === id);
            if (!art) return;
            document.getElementById('articleModalBody').innerHTML = `
                <div class="text-[11.5px] font-bold text-[#b91c1c] uppercase mb-1">${art.catLabel} &bull; ${art.date}</div>
                <h3 class="text-lg sm:text-xl font-extrabold text-slate-900 mb-3">${art.title}</h3>
                <div class="rounded-lg overflow-hidden mb-4 aspect-[16/9] bg-slate-100">
                    <img src="${driveImgUrl(art.driveId, 900)}" alt="${art.title}" class="w-full h-full object-cover" onerror="${imgOnError(art.driveId, art.title)}">
                </div>
                <p class="text-[13.5px] text-slate-700 leading-relaxed mb-4">${art.content}</p>
                <div class="p-3.5 bg-slate-50 border border-slate-200 rounded-lg text-[12.5px] text-slate-700">
                    Cần tư vấn chi tiết hơn? Liên hệ <strong>Bin Lê Hoàng</strong> tại 319 Hùng Vương, Phường Tam Kỳ, TP Đà Nẵng – Hotline/Zalo: <a href="tel:0905914864" class="text-[#b91c1c] font-bold">0905.914.864</a>.
                </div>
            `;
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* =========================================================
           12. GIỎ HÀNG BÁO GIÁ CHUẨN FLATSOME
           ========================================================= */
        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;

            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
        }

        function updateCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalItems = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + (i.salePrice * i.qty), 0);

            document.getElementById('cartCountBadge').textContent = totalItems;
            document.getElementById('cartTotalPrice').textContent = formatVND(totalPrice);

            const list = document.getElementById('cartItemsList');
            if (cart.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-10 text-slate-400">
                        <i class="fa-solid fa-bag-shopping text-3xl mb-2"></i>
                        <p class="text-[13px]">Chưa có sản phẩm nào trong giỏ hàng.</p>
                    </div>
                `;
                return;
            }

            list.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 border border-slate-200 rounded-lg bg-white">
                    <img src="${driveImgUrl(item.driveId, 200)}" alt="${item.name}" class="w-16 h-14 object-cover rounded shrink-0 bg-slate-100" onerror="${imgOnError(item.driveId, item.name)}">
                    <div class="flex-1 min-w-0">
                        <div class="text-[12px] font-semibold text-slate-800 leading-snug mb-1">${item.name}</div>
                        <div class="text-[12px] font-bold text-[#b91c1c] mb-1.5">${formatVND(item.salePrice)} ${item.unit}</div>
                        <div class="flex items-center gap-2">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-bold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cartBackdrop').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cartBackdrop').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        function proceedCartToQuote() {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi yêu cầu!', 'warn');
                return;
            }
            const summary = cart.map(i => `- ${i.name} (SL: ${i.qty})`).join('\n');
            document.getElementById('qMessage').value = `Tôi cần báo giá các hạng mục:\n${summary}`;
            closeCartDrawer();
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách sản phẩm vào form báo giá!');
        }

        /* =========================================================
           13. XỬ LÝ FORM YÊU CẦU BÁO GIÁ & MENU MOBILE & TOAST
           ========================================================= */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            if (!name || !phone) return;

            showToast(`Cảm ơn ${name}! Bin Lê Hoàng đã nhận yêu cầu và sẽ gọi lại số ${phone} sớm nhất.`);
            document.getElementById('quoteForm').reset();
        }

        function openMobileMenu() {
            document.getElementById('mobileDrawerBackdrop').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }

        function closeMobileMenu() {
            document.getElementById('mobileDrawerBackdrop').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }

        function toggleAccordion(id) {
            const el = document.getElementById(id);
            const icon = document.getElementById(`icon-${id}`);
            if (!el) return;
            const isHidden = el.classList.contains('hidden');
            el.classList.toggle('hidden');
            if (icon) icon.style.transform = isHidden ? 'rotate(180deg)' : 'rotate(0deg)';
        }

        function showToast(message, type = 'success') {
            const wrap = document.getElementById('toastContainer');
            const toast = document.createElement('div');
            const bg = type === 'warn' ? 'bg-amber-600' : 'bg-slate-900';
            toast.className = `${bg} text-white text-[12.5px] font-medium px-4 py-2.5 rounded-lg shadow-xl border-l-4 border-amber-400 flex items-center gap-2 pointer-events-auto transition-opacity duration-300`;
            toast.innerHTML = `<i class="fa-solid fa-circle-check text-amber-400"></i><span>${message}</span>`;
            wrap.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = '0';
                setTimeout(() => toast.remove(), 320);
            }, 3400);
        }

        /* =========================================================
           14. KHỞI TẠO KHI TẢI TRANG
           ========================================================= */
        window.onload = function () {
            document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
            renderProductGroups();
            renderProjects();
            renderNews();
            updateCartUI();
            restartAutoSlide();
        };
    </script>
</body>
</html>
