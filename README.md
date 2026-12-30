<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Vận Tải Thiên Phúc Đà Nẵng - Thuê Xe Tải, Chuyển Trọ & Chuyển Nhà Trọn Gói</title>
    <meta name="description" content="Vận Tải Thiên Phúc tại Đà Nẵng (vantaithienphuc.com) chuyên thuê xe tải chở đồ 500kg - 2 tấn, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng và bốc xếp tháo lắp. Hotline: 0905.083.403.">
    <meta name="keywords" content="Vận Tải Thiên Phúc, thuê xe tải Đà Nẵng, chuyển trọ trọn gói Đà Nẵng, chuyển trọ sinh viên Đà Nẵng, chuyển nhà Đà Nẵng, vantaithienphuc.com">

    <!-- Thumbnail logo khi chia sẻ link trang web (Open Graph & Twitter Card) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://vantaithienphuc.com/">
    <meta property="og:title" content="Vận Tải Thiên Phúc Đà Nẵng - Thuê Xe Tải & Chuyển Trọ Trọn Gói">
    <meta property="og:description" content="Dịch vụ thuê xe tải chở đồ, chuyển trọ sinh viên giá rẻ, chuyển nhà chung cư trọn gói A-Z tại Đà Nẵng. Hotline/Zalo: 0905.083.403.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Vận Tải Thiên Phúc Đà Nẵng - vantaithienphuc.com">
    <meta name="twitter:description" content="Thuê xe tải chở đồ, chuyển trọ, chuyển nhà trọn gói uy tín tại Đà Nẵng. Hotline: 0905.083.403.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL">

    <!-- Google Font: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0B3B78',   /* Xanh Navy đậm theo nhận diện vận tải Thiên Phúc */
                            dark: '#072752',
                            light: '#16529E',
                            accent: '#D62828',    /* Đỏ nổi bật chuẩn nút Flatsome & giảm giá */
                            accentDark: '#B31D1D',
                            gold: '#F59E0B',
                            surface: '#F4F6F9'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang và lệch sang phải tuyệt đối trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
            background-color: #FFFFFF;
            color: #1E293B;
        }

        /* Khung chuẩn 98% chiều ngang màn hình trên máy tính */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 768px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Chuẩn tỷ lệ Banner: Điện thoại 300x250, Máy tính 1920x1000 */
        .banner-viewport {
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            position: relative;
        }
        @media (min-width: 768px) {
            .banner-viewport {
                aspect-ratio: 1920 / 1000;
                max-height: 760px;
            }
        }

        /* Hiệu ứng trượt ngang mượt mà cho Banner */
        .banner-track {
            display: flex;
            width: 200%;
            height: 100%;
            transition: transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .banner-slide {
            width: 50%;
            height: 100%;
            flex-shrink: 0;
            position: relative;
            overflow: hidden;
        }

        /* Dropdown Desktop kiểu Flatsome */
        .nav-item-dropdown .dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }
        .nav-item-dropdown:hover .dropdown-menu,
        .nav-item-dropdown.open .dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Tiêu đề Section phong cách Flatsome */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E2E8F0;
            padding-bottom: 8px;
            margin-bottom: 18px;
        }
        .flatsome-section-title h2 {
            position: relative;
            display: inline-block;
            font-weight: 700;
            text-transform: uppercase;
            color: #0B3B78;
            padding-bottom: 8px;
            margin-bottom: -10px;
            border-bottom: 2px solid #0B3B78;
        }

        /* Hiệu ứng sóng nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(214, 40, 40, 0.65); }
            70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(214, 40, 40, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(214, 40, 40, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Ẩn thanh cuộn phụ của thanh lọc danh mục ngang trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME ==================== -->
    <!-- Hàng trên: Logo gọn nhỏ + Ô tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền) -->
    <!-- Hàng dưới: Danh mục 1 hàng gọn đẹp, có dropdown trên cả máy tính và điện thoại -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">

        <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
        <div class="site-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4 w-full">
                <!-- Nút mở menu điện thoại + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
                        class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-slate-100 transition">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                        <img
                            src="https://lh3.googleusercontent.com/d/1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL"
                            alt="Logo Vận Tải Thiên Phúc"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
                            onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL&sz=w400';}else{this.src='https://placehold.co/140x48/0B3B78/FFFFFF?text=THIEN+PHUC';}"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-[13px] md:text-[15px] font-extrabold text-brand-primary tracking-tight uppercase">Vận Tải Thiên Phúc</span>
                            <span class="text-[10px] md:text-[11px] text-slate-500 font-medium">vantaithienphuc.com • Đà Nẵng</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm dịch vụ -->
                <div class="flex-1 max-w-xl mx-1 md:mx-4 relative">
                    <form id="header-search-form" class="flex items-center w-full">
                        <input
                            id="header-search-input"
                            type="text"
                            placeholder="Tìm thuê xe tải, chuyển trọ, bốc xếp..."
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-[12px] md:text-[13px] bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-0 top-0 h-9 md:h-10 w-9 md:w-10 flex items-center justify-center text-white bg-brand-primary hover:bg-brand-dark rounded-r-lg transition">
                            <i class="fa-solid fa-magnifying-glass text-xs md:text-sm"></i>
                        </button>
                    </form>
                </div>

                <!-- Nút Giỏ hàng / Dự toán dịch vụ -->
                <div class="shrink-0">
                    <button id="cart-toggle-btn" type="button"
                        class="relative inline-flex items-center gap-1.5 h-9 md:h-10 px-2.5 md:px-3.5 rounded-lg border border-brand-primary/25 bg-brand-surface hover:bg-brand-primary hover:text-white text-brand-primary transition group">
                        <i class="fa-solid fa-cart-shopping text-sm md:text-base"></i>
                        <span class="hidden md:inline text-[12px] font-semibold">Giỏ hàng</span>
                        <span id="cart-count-badge"
                            class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold text-white bg-brand-accent rounded-full">
                            0
                        </span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh Danh Mục (Desktop 1 hàng gọn đẹp không xuống dòng chữ, có dropdown) -->
        <nav class="bg-brand-primary text-white w-full border-t border-brand-dark/30">
            <div class="site-container">
                <!-- Desktop Navigation -->
                <ul class="hidden md:flex items-center justify-center flex-wrap gap-x-1 lg:gap-x-3 py-0">
                    <li class="shrink-0">
                        <a href="#trang-chu"
                           class="inline-flex items-center whitespace-nowrap px-2.5 lg:px-3.5 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide hover:bg-brand-dark transition rounded-sm">
                            TRANG CHỦ
                        </a>
                    </li>

                    <!-- Dropdown DỊCH VỤ -->
                    <li class="relative nav-item-dropdown shrink-0">
                        <button type="button"
                            class="desktop-dropdown-trigger inline-flex items-center gap-1 whitespace-nowrap px-2.5 lg:px-3.5 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide hover:bg-brand-dark transition rounded-sm">
                            <span>DỊCH VỤ</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </button>
                        <div class="dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50">
                            <a href="#dich-vu" data-filter="thue-xe-tai" class="nav-filter-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium border-b border-slate-100">Thuê xe tải chở đồ</a>
                            <a href="#dich-vu" data-filter="chuyen-tro-tron-goi" class="nav-filter-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium border-b border-slate-100">Chuyển trọ trọn gói (A-Z)</a>
                            <a href="#dich-vu" data-filter="chuyen-tro-sinh-vien" class="nav-filter-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium border-b border-slate-100">Chuyển phòng trọ sinh viên (Giá rẻ)</a>
                            <a href="#dich-vu" data-filter="chuyen-nha-chung-cu" class="nav-filter-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium border-b border-slate-100">Chuyển nhà / Căn hộ chung cư</a>
                            <a href="#dich-vu" data-filter="chuyen-van-phong" class="nav-filter-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium border-b border-slate-100">Chuyển văn phòng nhỏ</a>
                            <a href="#dich-vu" data-filter="boc-xep-thao-lap" class="nav-filter-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium">Dịch vụ bốc xếp / Tháo lắp nội thất</a>
                        </div>
                    </li>

                    <!-- Dropdown BẢNG GIÁ -->
                    <li class="relative nav-item-dropdown shrink-0">
                        <button type="button"
                            class="desktop-dropdown-trigger inline-flex items-center gap-1 whitespace-nowrap px-2.5 lg:px-3.5 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide hover:bg-brand-dark transition rounded-sm">
                            <span>BẢNG GIÁ</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </button>
                        <div class="dropdown-menu absolute left-0 top-full w-80 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50">
                            <a href="#bang-gia" data-price-tab="tai-trong" class="nav-price-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium border-b border-slate-100">Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn...)</a>
                            <a href="#bang-gia" data-price-tab="chuyen-tro" class="nav-price-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium border-b border-slate-100">Bảng giá gói chuyển trọ trọn gói</a>
                            <a href="#bang-gia" data-price-tab="phu-phi" class="nav-price-link block px-4 py-2 text-[13px] hover:bg-brand-surface hover:text-brand-primary font-medium">Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)</a>
                        </div>
                    </li>

                    <li class="shrink-0">
                        <a href="#quy-trinh"
                           class="inline-flex items-center whitespace-nowrap px-2.5 lg:px-3.5 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide hover:bg-brand-dark transition rounded-sm">
                            QUY TRÌNH
                        </a>
                    </li>

                    <li class="shrink-0">
                        <a href="#tin-tuc"
                           class="inline-flex items-center whitespace-nowrap px-2.5 lg:px-3.5 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide hover:bg-brand-dark transition rounded-sm">
                            TIN TỨC
                        </a>
                    </li>

                    <li class="shrink-0">
                        <a href="#lien-he"
                           class="inline-flex items-center whitespace-nowrap px-2.5 lg:px-3.5 py-2.5 text-[12px] lg:text-[13px] font-semibold uppercase tracking-wide hover:bg-brand-dark transition rounded-sm">
                            LIÊN HỆ
                        </a>
                    </li>
                </ul>

                <!-- Thanh danh mục nhanh gọn trên điện thoại (cuộn ngang gọn gàng + nút mở dropdown) -->
                <div class="flex md:hidden items-center justify-between py-1.5 gap-1">
                    <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pr-1">
                        <a href="#trang-chu" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase rounded bg-brand-dark/60">Trang chủ</a>
                        <button type="button" id="mobile-quick-service-btn" class="whitespace-nowrap inline-flex items-center gap-1 px-2 py-1 text-[11px] font-semibold uppercase rounded hover:bg-brand-dark/60">
                            Dịch vụ <i class="fa-solid fa-caret-down text-[10px]"></i>
                        </button>
                        <button type="button" id="mobile-quick-price-btn" class="whitespace-nowrap inline-flex items-center gap-1 px-2 py-1 text-[11px] font-semibold uppercase rounded hover:bg-brand-dark/60">
                            Bảng giá <i class="fa-solid fa-caret-down text-[10px]"></i>
                        </button>
                        <a href="#quy-trinh" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase rounded hover:bg-brand-dark/60">Quy trình</a>
                        <a href="#tin-tuc" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase rounded hover:bg-brand-dark/60">Tin tức</a>
                        <a href="#lien-he" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase rounded hover:bg-brand-dark/60">Liên hệ</a>
                    </div>
                </div>
            </div>
        </nav>

        <!-- Menu Dropdown gọn trên điện thoại (xổ xuống khi bấm nút menu hoặc Dịch vụ / Bảng giá) -->
        <div id="mobile-nav-panel" class="hidden md:hidden bg-white border-b border-slate-200 shadow-lg w-full">
            <div class="px-3 py-2 divide-y divide-slate-100 text-[13px]">
                <a href="#trang-chu" class="mobile-nav-close block py-2.5 font-semibold text-brand-primary uppercase">TRANG CHỦ</a>

                <!-- Accordion Dịch vụ -->
                <div>
                    <button type="button" data-acc="acc-dich-vu" class="mobile-acc-btn w-full flex items-center justify-between py-2.5 font-semibold text-brand-primary uppercase">
                        <span>DỊCH VỤ</span>
                        <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                    </button>
                    <div id="acc-dich-vu" class="hidden pl-3 pb-2 space-y-1.5 text-slate-700 text-[12.5px]">
                        <a href="#dich-vu" data-filter="thue-xe-tai" class="nav-filter-link mobile-nav-close block py-1">• Thuê xe tải chở đồ</a>
                        <a href="#dich-vu" data-filter="chuyen-tro-tron-goi" class="nav-filter-link mobile-nav-close block py-1">• Chuyển trọ trọn gói (A-Z)</a>
                        <a href="#dich-vu" data-filter="chuyen-tro-sinh-vien" class="nav-filter-link mobile-nav-close block py-1">• Chuyển phòng trọ sinh viên (Giá rẻ)</a>
                        <a href="#dich-vu" data-filter="chuyen-nha-chung-cu" class="nav-filter-link mobile-nav-close block py-1">• Chuyển nhà / Căn hộ chung cư</a>
                        <a href="#dich-vu" data-filter="chuyen-van-phong" class="nav-filter-link mobile-nav-close block py-1">• Chuyển văn phòng nhỏ</a>
                        <a href="#dich-vu" data-filter="boc-xep-thao-lap" class="nav-filter-link mobile-nav-close block py-1">• Dịch vụ bốc xếp / Tháo lắp nội thất</a>
                    </div>
                </div>

                <!-- Accordion Bảng giá -->
                <div>
                    <button type="button" data-acc="acc-bang-gia" class="mobile-acc-btn w-full flex items-center justify-between py-2.5 font-semibold text-brand-primary uppercase">
                        <span>BẢNG GIÁ</span>
                        <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                    </button>
                    <div id="acc-bang-gia" class="hidden pl-3 pb-2 space-y-1.5 text-slate-700 text-[12.5px]">
                        <a href="#bang-gia" data-price-tab="tai-trong" class="nav-price-link mobile-nav-close block py-1">• Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn...)</a>
                        <a href="#bang-gia" data-price-tab="chuyen-tro" class="nav-price-link mobile-nav-close block py-1">• Bảng giá gói chuyển trọ trọn gói</a>
                        <a href="#bang-gia" data-price-tab="phu-phi" class="nav-price-link mobile-nav-close block py-1">• Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)</a>
                    </div>
                </div>

                <a href="#quy-trinh" class="mobile-nav-close block py-2.5 font-semibold text-brand-primary uppercase">QUY TRÌNH (Các bước đặt xe & vận chuyển)</a>
                <a href="#tin-tuc" class="mobile-nav-close block py-2.5 font-semibold text-brand-primary uppercase">TIN TỨC</a>
                <a href="#lien-he" class="mobile-nav-close block py-2.5 font-semibold text-brand-primary uppercase">LIÊN HỆ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- 1. BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (2 ẢNH BẰNG NHAU: DESKTOP 1920x1000, MOBILE 300x250, TRƯỢT 3 GIÂY) -->
        <section class="site-container mt-2.5 md:mt-3">
            <div id="hero-banner" class="banner-viewport rounded-xl shadow-md bg-brand-dark select-none">
                <div id="banner-track" class="banner-track">

                    <!-- SLIDE 1 -->
                    <div class="banner-slide">
                        <!-- Ảnh nền thực tế từ Google Drive -->
                        <img
                            src="https://lh3.googleusercontent.com/d/1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                            alt="Thuê xe tải chở đồ Vận Tải Thiên Phúc Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                            onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1600';}else{this.src='https://placehold.co/1920x1000/072752/FFFFFF?text=VAN+TAI+THIEN+PHUC';}"
                        >
                        <!-- Lớp phủ nền đậm giúp chữ cực kỳ rõ nét -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#051B38]/95 via-[#082B59]/85 to-[#051B38]/65"></div>

                        <!-- Vùng an toàn cách xa 4 viền banner đảm bảo không bao giờ mất chữ trên mobile 300x250 lẫn desktop 1920x1000 -->
                        <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28">
                            <div class="max-w-full md:max-w-2xl lg:max-w-3xl text-white">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold tracking-widest uppercase text-amber-400 mb-1.5 md:mb-3">
                                    VẬN TẢI THIÊN PHÚC • ĐÀ NẴNG
                                </p>
                                <h1 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight md:leading-[1.18] tracking-tight mb-2 md:mb-4 drop-shadow">
                                    THUÊ XE TẢI CHỞ ĐỒ &amp; CHUYỂN TRỌ TRỌN GÓI A-Z
                                </h1>
                                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-100 leading-snug md:leading-relaxed mb-3.5 md:mb-6 max-w-xl">
                                    Đầy đủ xe tải 500kg, 1 tấn, 1.5 tấn, 2 tấn có mặt nhanh sau 20 phút tại Đà Nẵng. Giá minh bạch, không phát sinh.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                    <a href="#bao-gia-nhanh"
                                       class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide shadow transition">
                                        <span>Nhận báo giá ngay</span>
                                        <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                    </a>
                                    <a href="#bang-gia"
                                       class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wide transition">
                                        Xem bảng giá
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- SLIDE 2 -->
                    <div class="banner-slide">
                        <!-- Ảnh nền thực tế từ Google Drive -->
                        <img
                            src="https://lh3.googleusercontent.com/d/1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n"
                            alt="Chuyển nhà chung cư và phòng trọ sinh viên Đà Nẵng"
                            class="absolute inset-0 w-full h-full object-cover object-center"
                            onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n&sz=w1600';}else{this.src='https://placehold.co/1920x1000/072752/FFFFFF?text=CHUYEN+NHA+TRON+GOI';}"
                        >
                        <!-- Lớp phủ nền đậm giúp chữ cực kỳ rõ nét -->
                        <div class="absolute inset-0 bg-gradient-to-r from-[#061830]/95 via-[#0B3B78]/85 to-[#061830]/65"></div>

                        <!-- Vùng an toàn cách xa 4 viền banner -->
                        <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 sm:py-10 md:px-20 lg:px-28">
                            <div class="max-w-full md:max-w-2xl lg:max-w-3xl text-white">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold tracking-widest uppercase text-amber-400 mb-1.5 md:mb-3">
                                    HOTLINE / ZALO: 0905.083.403
                                </p>
                                <h2 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight md:leading-[1.18] tracking-tight mb-2 md:mb-4 drop-shadow">
                                    CHUYỂN NHÀ CHUNG CƯ &amp; PHÒNG TRỌ SINH VIÊN GIÁ RẺ
                                </h2>
                                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-100 leading-snug md:leading-relaxed mb-3.5 md:mb-6 max-w-xl">
                                    Hỗ trợ bốc xếp, tháo lắp nội thất chuyên nghiệp, bọc lót cẩn thận. Cam kết an toàn tài sản 100%.
                                </p>
                                <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                    <a href="#dich-vu"
                                       class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide shadow transition">
                                        <span>Xem các gói dịch vụ</span>
                                        <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                    </a>
                                    <a href="tel:0905083403"
                                       class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold tracking-wide transition">
                                        <i class="fa-solid fa-phone text-[10px] md:text-xs"></i>
                                        <span>0905.083.403</span>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng Banner gọn đẹp -->
                <button id="banner-prev" type="button" aria-label="Slide trước"
                    class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                </button>
                <button id="banner-next" type="button" aria-label="Slide tiếp theo"
                    class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                </button>

                <!-- Chấm chỉ báo Slide -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" data-slide="0" class="banner-dot w-6 h-2 rounded-full bg-white transition-all" aria-label="Banner 1"></button>
                    <button type="button" data-slide="1" class="banner-dot w-2.5 h-2 rounded-full bg-white/50 transition-all" aria-label="Banner 2"></button>
                </div>
            </div>
        </section>

        <!-- 2. DANH MỤC DỊCH VỤ & SẢN PHẨM CHUẨN FLATSOME (2 CỘT TRÊN MOBILE, % GIẢM GIÁ GÓC TRÁI TRÊN) -->
        <section id="dich-vu" class="site-container mt-7 md:mt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-base md:text-lg">DỊCH VỤ VẬN TẢI THIÊN PHÚC</h2>
                <span class="text-[11px] md:text-xs text-slate-500 hidden sm:inline">Chọn danh mục bên dưới để xem nhanh</span>
            </div>

            <!-- Thanh lọc danh mục trang chủ chữ nhỏ gọn, không xuống dòng tên danh mục -->
            <div class="flex items-center gap-1.5 md:gap-2 overflow-x-auto no-scrollbar pb-2 mb-4" id="category-filter-bar">
                <button type="button" data-cat="all"
                    class="cat-tab active whitespace-nowrap px-3 py-1.5 rounded-lg text-[11px] md:text-[12px] font-semibold bg-brand-primary text-white border border-brand-primary transition">
                    Tất cả dịch vụ
                </button>
                <button type="button" data-cat="thue-xe-tai"
                    class="cat-tab whitespace-nowrap px-3 py-1.5 rounded-lg text-[11px] md:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-primary/10 hover:text-brand-primary border border-slate-200 transition">
                    Thuê xe tải chở đồ
                </button>
                <button type="button" data-cat="chuyen-tro-tron-goi"
                    class="cat-tab whitespace-nowrap px-3 py-1.5 rounded-lg text-[11px] md:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-primary/10 hover:text-brand-primary border border-slate-200 transition">
                    Chuyển trọ trọn gói (A-Z)
                </button>
                <button type="button" data-cat="chuyen-tro-sinh-vien"
                    class="cat-tab whitespace-nowrap px-3 py-1.5 rounded-lg text-[11px] md:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-primary/10 hover:text-brand-primary border border-slate-200 transition">
                    Chuyển phòng trọ sinh viên
                </button>
                <button type="button" data-cat="chuyen-nha-chung-cu"
                    class="cat-tab whitespace-nowrap px-3 py-1.5 rounded-lg text-[11px] md:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-primary/10 hover:text-brand-primary border border-slate-200 transition">
                    Chuyển nhà / Chung cư
                </button>
                <button type="button" data-cat="chuyen-van-phong"
                    class="cat-tab whitespace-nowrap px-3 py-1.5 rounded-lg text-[11px] md:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-primary/10 hover:text-brand-primary border border-slate-200 transition">
                    Chuyển văn phòng nhỏ
                </button>
                <button type="button" data-cat="boc-xep-thao-lap"
                    class="cat-tab whitespace-nowrap px-3 py-1.5 rounded-lg text-[11px] md:text-[12px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-primary/10 hover:text-brand-primary border border-slate-200 transition">
                    Bốc xếp / Tháo lắp nội thất
                </button>
            </div>

            <!-- Lưới sản phẩm / dịch vụ chuẩn Flatsome: Mobile chia 2 cột, Tablet 3 cột, Desktop 4 cột -->
            <div id="services-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
                <!-- Render tự động bằng JS từ dữ liệu thực tế -->
            </div>

            <div id="no-results-msg" class="hidden text-center py-8 bg-slate-50 rounded-xl border border-slate-200 mt-3">
                <p class="text-sm text-slate-600 mb-2">Không tìm thấy dịch vụ phù hợp với từ khóa bạn nhập.</p>
                <button type="button" id="reset-search-btn" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark transition">
                    Xem tất cả dịch vụ
                </button>
            </div>
        </section>

        <!-- 3. BẢNG GIÁ MINH BẠCH (3 MỤC CHUẨN UXBUILDER FLATSOME) -->
        <section id="bang-gia" class="site-container mt-10 md:mt-14 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-base md:text-lg">BẢNG GIÁ VẬN CHUYỂN TẠI ĐÀ NẴNG</h2>
                <span class="text-[11px] md:text-xs text-slate-500 hidden sm:inline">Cam kết rõ ràng • Không phát sinh chi phí ẩn</span>
            </div>

            <!-- Tab chọn loại bảng giá -->
            <div class="flex flex-wrap gap-1.5 md:gap-2 mb-4">
                <button type="button" data-price="tai-trong"
                    class="price-tab-btn active px-3 py-2 rounded-lg text-[11.5px] md:text-[13px] font-semibold bg-brand-primary text-white border border-brand-primary transition">
                    Giá thuê xe theo tải trọng
                </button>
                <button type="button" data-price="chuyen-tro"
                    class="price-tab-btn px-3 py-2 rounded-lg text-[11.5px] md:text-[13px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-primary/10 border border-slate-200 transition">
                    Giá gói chuyển trọ trọn gói
                </button>
                <button type="button" data-price="phu-phi"
                    class="price-tab-btn px-3 py-2 rounded-lg text-[11.5px] md:text-[13px] font-semibold bg-slate-100 text-slate-700 hover:bg-brand-primary/10 border border-slate-200 transition">
                    Phụ phí (chờ, đi tỉnh, lên lầu)
                </button>
            </div>

            <!-- Bảng 1: Giá thuê xe theo tải trọng -->
            <div id="price-panel-tai-trong" class="price-panel bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-[12px] md:text-[13.5px]">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="py-3 px-3 md:px-4 font-semibold">Loại xe tải</th>
                                <th class="py-3 px-3 md:px-4 font-semibold">Kích thước thùng (D×R×C)</th>
                                <th class="py-3 px-3 md:px-4 font-semibold">Giá mở cửa (5km đầu)</th>
                                <th class="py-3 px-3 md:px-4 font-semibold">Km tiếp theo</th>
                                <th class="py-3 px-3 md:px-4 font-semibold text-center">Đặt nhanh</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Xe tải 500kg</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">2.0m × 1.3m × 1.3m</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">250.000đ</td>
                                <td class="py-3 px-3 md:px-4">12.000đ / km</td>
                                <td class="py-3 px-3 md:px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Thuê xe tải 500kg chở đồ')" class="px-2.5 py-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold">Đặt xe</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 bg-slate-50/50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Xe tải 1 tấn</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">3.0m × 1.6m × 1.6m</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">340.000đ</td>
                                <td class="py-3 px-3 md:px-4">14.000đ / km</td>
                                <td class="py-3 px-3 md:px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Thuê xe tải 1 tấn chở đồ')" class="px-2.5 py-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold">Đặt xe</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Xe tải 1.5 tấn</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">3.5m × 1.7m × 1.7m</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">450.000đ</td>
                                <td class="py-3 px-3 md:px-4">15.000đ / km</td>
                                <td class="py-3 px-3 md:px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Thuê xe tải 1.5 tấn chở đồ')" class="px-2.5 py-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold">Đặt xe</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 bg-slate-50/50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Xe tải 2 tấn</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">4.3m × 1.8m × 1.8m</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">650.000đ</td>
                                <td class="py-3 px-3 md:px-4">18.000đ / km</td>
                                <td class="py-3 px-3 md:px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Thuê xe tải 2 tấn chở hàng')" class="px-2.5 py-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold">Đặt xe</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- Bảng 2: Giá gói chuyển trọ trọn gói -->
            <div id="price-panel-chuyen-tro" class="price-panel hidden bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-[12px] md:text-[13.5px]">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="py-3 px-3 md:px-4 font-semibold">Gói dịch vụ trọn gói</th>
                                <th class="py-3 px-3 md:px-4 font-semibold">Hạng mục bao gồm</th>
                                <th class="py-3 px-3 md:px-4 font-semibold">Giá tham khảo</th>
                                <th class="py-3 px-3 md:px-4 font-semibold text-center">Đăng ký</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Chuyển phòng trọ sinh viên</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">Xe tải 500kg + tài xế hỗ trợ sắp xếp đồ lên xe (nội thành Đà Nẵng)</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">Từ 320.000đ</td>
                                <td class="py-3 px-3 md:px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Chuyển phòng trọ sinh viên (Giá rẻ)')" class="px-2.5 py-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold">Chọn gói</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 bg-slate-50/50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Chuyển trọ trọn gói A-Z</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">Xe tải 1 tấn + 2 nhân viên bốc xếp 2 đầu + hỗ trợ bọc màng PE cơ bản</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">Từ 550.000đ</td>
                                <td class="py-3 px-3 md:px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Chuyển trọ trọn gói (A-Z)')" class="px-2.5 py-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold">Chọn gói</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Chuyển căn hộ chung cư</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">Xe 1.5 tấn + đội bốc xếp + tháo lắp giường tủ, máy giặt, bọc lót chống trầy</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">Từ 1.250.000đ</td>
                                <td class="py-3 px-3 md:px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Chuyển nhà / Căn hộ chung cư')" class="px-2.5 py-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold">Chọn gói</button>
                                </td>
                            </tr>
                            <tr class="hover:bg-slate-50 bg-slate-50/50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Chuyển văn phòng nhỏ</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">Tháo lắp bàn ghế, tủ hồ sơ, thiết bị máy tính, đóng thùng carton an toàn</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">Từ 1.590.000đ</td>
                                <td class="py-3 px-3 md:px-4 text-center">
                                    <button type="button" onclick="selectServiceForQuote('Chuyển văn phòng nhỏ')" class="px-2.5 py-1.5 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold">Chọn gói</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- Bảng 3: Phụ phí -->
            <div id="price-panel-phu-phi" class="price-panel hidden bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-left border-collapse text-[12px] md:text-[13.5px]">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="py-3 px-3 md:px-4 font-semibold">Loại phụ phí</th>
                                <th class="py-3 px-3 md:px-4 font-semibold">Chi tiết áp dụng</th>
                                <th class="py-3 px-3 md:px-4 font-semibold">Mức phí dự kiến</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Phí chờ xe</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">Miễn phí 45 phút bốc dỡ đầu tiên; tính từ giờ chờ tiếp theo</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">80.000đ – 100.000đ / giờ</td>
                            </tr>
                            <tr class="hover:bg-slate-50 bg-slate-50/50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Phí đi tỉnh (Quảng Nam, Huế...)</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">Áp dụng theo km thực tế + phí cầu đường BOT (nếu có), giảm giá nếu đi 2 chiều</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">11.000đ – 15.000đ / km</td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Phí bưng bê lên lầu / hẻm sâu</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">Nhà không có thang máy (từ lầu 2 trở lên) hoặc hẻm nhỏ xe không vào tận cửa</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">50.000đ – 100.000đ / tầng</td>
                            </tr>
                            <tr class="hover:bg-slate-50 bg-slate-50/50">
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-primary">Thuê thêm nhân công bốc xếp</td>
                                <td class="py-3 px-3 md:px-4 text-slate-600">Hỗ trợ khiêng đồ nặng (tủ lạnh, máy giặt, giường tủ, sofa)</td>
                                <td class="py-3 px-3 md:px-4 font-bold text-brand-accent">150.000đ – 200.000đ / người</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- 4. QUY TRÌNH ĐẶT XE & VẬN CHUYỂN (4 BƯỚC ĐƠN GIẢN CHUẨN UXBUILDER) -->
        <section id="quy-trinh" class="site-container mt-10 md:mt-14 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-base md:text-lg">QUY TRÌNH ĐẶT XE &amp; VẬN CHUYỂN</h2>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 md:gap-4">
                <div class="bg-brand-surface rounded-xl p-4 md:p-5 border border-slate-200 flex flex-col">
                    <div class="flex items-center gap-3 mb-2.5">
                        <span class="w-9 h-9 rounded-lg bg-brand-primary text-white font-extrabold text-sm flex items-center justify-center shrink-0">01</span>
                        <h3 class="text-[13.5px] md:text-[14.5px] font-bold text-brand-primary">Tiếp nhận yêu cầu</h3>
                    </div>
                    <p class="text-[12.5px] text-slate-600 leading-relaxed">
                        Khách hàng gọi Hotline/Zalo <strong>0905.083.403</strong> hoặc điền form báo giá cung cấp địa chỉ đi - đến và lượng đồ đạc.
                    </p>
                </div>

                <div class="bg-brand-surface rounded-xl p-4 md:p-5 border border-slate-200 flex flex-col">
                    <div class="flex items-center gap-3 mb-2.5">
                        <span class="w-9 h-9 rounded-lg bg-brand-primary text-white font-extrabold text-sm flex items-center justify-center shrink-0">02</span>
                        <h3 class="text-[13.5px] md:text-[14.5px] font-bold text-brand-primary">Tư vấn &amp; Báo giá</h3>
                    </div>
                    <p class="text-[12.5px] text-slate-600 leading-relaxed">
                        Tư vấn chọn đúng tải trọng xe (500kg – 2 tấn) tiết kiệm nhất và chốt giá trọn gói minh bạch trước khi xe xuất bến.
                    </p>
                </div>

                <div class="bg-brand-surface rounded-xl p-4 md:p-5 border border-slate-200 flex flex-col">
                    <div class="flex items-center gap-3 mb-2.5">
                        <span class="w-9 h-9 rounded-lg bg-brand-primary text-white font-extrabold text-sm flex items-center justify-center shrink-0">03</span>
                        <h3 class="text-[13.5px] md:text-[14.5px] font-bold text-brand-primary">Đóng gói &amp; Vận chuyển</h3>
                    </div>
                    <p class="text-[12.5px] text-slate-600 leading-relaxed">
                        Xe có mặt đúng hẹn, hỗ trợ tháo lắp nội thất, bọc lót chống trầy xước và vận chuyển an toàn đến địa điểm mới.
                    </p>
                </div>

                <div class="bg-brand-surface rounded-xl p-4 md:p-5 border border-slate-200 flex flex-col">
                    <div class="flex items-center gap-3 mb-2.5">
                        <span class="w-9 h-9 rounded-lg bg-brand-primary text-white font-extrabold text-sm flex items-center justify-center shrink-0">04</span>
                        <h3 class="text-[13.5px] md:text-[14.5px] font-bold text-brand-primary">Nghiệm thu &amp; Thanh toán</h3>
                    </div>
                    <p class="text-[12.5px] text-slate-600 leading-relaxed">
                        Sắp xếp đồ đạc gọn gàng theo yêu cầu, khách hàng kiểm tra đầy đủ tài sản rồi mới tiến hành thanh toán.
                    </p>
                </div>
            </div>
        </section>

        <!-- 5. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia-nhanh" class="site-container mt-10 md:mt-14 scroll-mt-28">
            <div class="bg-brand-primary rounded-xl p-4 sm:p-6 md:p-8 text-white shadow-md">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <!-- Cột giới thiệu ngắn -->
                    <div class="lg:col-span-5 space-y-3">
                        <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold uppercase tracking-tight">
                            YÊU CẦU &amp; NHẬN BÁO GIÁ NHANH
                        </h2>
                        <p class="text-[13px] md:text-sm text-slate-200 leading-relaxed">
                            Để lại thông tin lộ trình và dịch vụ cần thuê, đội ngũ <strong>Vận Tải Thiên Phúc Đà Nẵng</strong> sẽ gọi lại tư vấn loại xe phù hợp và báo giá chính xác chỉ sau 5 phút.
                        </p>
                        <div class="pt-2 space-y-2 text-[13px]">
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-phone-volume text-amber-400 w-4 text-center"></i>
                                <span>Hotline / Zalo 24/7: <a href="tel:0905083403" class="font-bold underline hover:text-amber-300">0905.083.403</a></span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-location-dot text-amber-400 w-4 text-center"></i>
                                <span>Khu vực phục vụ: Toàn TP. Đà Nẵng &amp; các tỉnh lân cận</span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-clock text-amber-400 w-4 text-center"></i>
                                <span>Thời gian làm việc: 06:00 – 22:00 (Kể cả Thứ 7, Chủ Nhật)</span>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form Báo Giá -->
                    <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 sm:p-5 md:p-6 shadow">
                        <form id="quote-form" class="space-y-3">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-name" class="block text-[12px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="q-phone" class="block text-[12px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="q-phone" type="tel" required placeholder="VD: 0905.xxx.xxx"
                                        class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-service" class="block text-[12px] font-semibold text-slate-700 mb-1">Chọn dịch vụ *</label>
                                    <select id="q-service" required
                                        class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ</option>
                                        <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                                        <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                                        <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                                        <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                                        <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-truck" class="block text-[12px] font-semibold text-slate-700 mb-1">Tải trọng xe dự kiến</label>
                                    <select id="q-truck"
                                        class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Tư vấn giúp tôi">Cần tư vấn loại xe phù hợp</option>
                                        <option value="Xe tải 500kg">Xe tải 500kg</option>
                                        <option value="Xe tải 1 tấn">Xe tải 1 tấn</option>
                                        <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn</option>
                                        <option value="Xe tải 2 tấn">Xe tải 2 tấn</option>
                                    </select>
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="q-from" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đi (Quận/Phường Đà Nẵng)</label>
                                    <input id="q-from" type="text" placeholder="VD: Hải Châu, Liên Chiểu..."
                                        class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="q-to" class="block text-[12px] font-semibold text-slate-700 mb-1">Điểm đến</label>
                                    <input id="q-to" type="text" placeholder="VD: Ngũ Hành Sơn, Sơn Trà..."
                                        class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>

                            <div>
                                <label for="q-note" class="block text-[12px] font-semibold text-slate-700 mb-1">Ghi chú thêm (Đồ đạc, số tầng, thời gian chuyển)</label>
                                <textarea id="q-note" rows="2" placeholder="VD: Có tủ lạnh, máy giặt, cần 2 người bốc xếp vào 8h sáng mai..."
                                    class="w-full p-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>

                            <button type="submit"
                                class="w-full h-11 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-[13px] md:text-sm uppercase tracking-wide shadow transition flex items-center justify-center gap-2">
                                <i class="fa-solid fa-paper-plane"></i>
                                <span>Gửi yêu cầu nhận báo giá ngay</span>
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- 6. DANH MỤC CÁC BÀI VIẾT TIN TỨC TRANG CHỦ (3 ẢNH GOOGLE DRIVE THỰC TẾ) -->
        <section id="tin-tuc" class="site-container mt-10 md:mt-14 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-base md:text-lg">TIN TỨC &amp; KINH NGHIỆM VẬN CHUYỂN</h2>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4" id="news-grid">
                <!-- Render tự động bằng JS từ 3 bài viết & 3 ảnh Drive của bạn -->
            </div>
        </section>

        <!-- 7. BẢN ĐỒ GOOGLE MAPS & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ (LIÊN HỆ) -->
        <section id="lien-he" class="site-container mt-10 md:mt-14 mb-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-sm sm:text-base md:text-lg">LIÊN HỆ • BẢN ĐỒ &amp; FANPAGE CHÍNH THỨC</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 md:gap-6">
                <!-- Cột 1: Bản đồ Google Map Đà Nẵng -->
                <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 bg-brand-surface border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <i class="fa-solid fa-map-location-dot text-brand-primary"></i>
                            <h3 class="text-[13.5px] font-bold text-brand-primary uppercase">Bản đồ Vận Tải Thiên Phúc – Đà Nẵng</h3>
                        </div>
                        <a href="https://maps.google.com/?q=Da+Nang,+Vietnam" target="_blank" rel="noopener noreferrer"
                           class="text-[11.5px] font-semibold text-brand-accent hover:underline whitespace-nowrap">
                            Mở bản đồ <i class="fa-solid fa-up-right-from-square text-[10px]"></i>
                        </a>
                    </div>
                    <div class="w-full h-[300px] sm:h-[340px] bg-slate-100">
                        <iframe
                            title="Bản đồ Vận Tải Thiên Phúc Đà Nẵng"
                            src="https://maps.google.com/maps?q=Da%20Nang,%20Vietnam&t=&z=13&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                    <div class="p-3.5 bg-white border-t border-slate-100 text-[12.5px] text-slate-600 flex flex-wrap items-center justify-between gap-2">
                        <span><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i><strong>Địa chỉ:</strong> Thành phố Đà Nẵng</span>
                        <span><i class="fa-solid fa-phone text-brand-primary mr-1.5"></i><strong>Hotline:</strong> <a href="tel:0905083403" class="font-bold text-brand-primary">0905.083.403</a></span>
                    </div>
                </div>

                <!-- Cột 2: Fanpage Facebook Vận Tải Thiên Phúc -->
                <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 bg-brand-surface border-b border-slate-200 flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                            <h3 class="text-[13.5px] font-bold text-brand-primary uppercase">Fanpage Vận Tải Thiên Phúc</h3>
                        </div>
                        <a href="https://www.facebook.com/van.tai.thien.phuc.2024" target="_blank" rel="noopener noreferrer"
                           class="text-[11.5px] font-semibold text-[#1877F2] hover:underline whitespace-nowrap">
                            Truy cập Fanpage <i class="fa-solid fa-up-right-from-square text-[10px]"></i>
                        </a>
                    </div>

                    <!-- Khung nhúng Fanpage Facebook + thẻ thông tin dự phòng gọn đẹp -->
                    <div class="p-4 flex-1 flex flex-col justify-between bg-slate-50/60">
                        <!-- Khung Facebook Page Plugin -->
                        <div class="w-full overflow-hidden rounded-lg bg-white border border-slate-200 mb-3">
                            <iframe
                                title="Fanpage Vận Tải Thiên Phúc"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fvan.tai.thien.phuc.2024&tabs=timeline&width=500&height=230&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[230px] border-0"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>

                        <!-- Thẻ kết nối nhanh trực tiếp tới Fanpage -->
                        <div class="flex flex-wrap items-center justify-between gap-3 bg-white p-3 rounded-lg border border-slate-200">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL"
                                    alt="Vận Tải Thiên Phúc"
                                    class="w-10 h-10 rounded-full object-contain border border-slate-200 p-0.5 bg-white shrink-0"
                                    onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL&sz=w200';}else{this.src='https://placehold.co/60x60/0B3B78/FFFFFF?text=TP';}"
                                >
                                <div class="min-w-0">
                                    <p class="text-[13px] font-bold text-slate-800 truncate">Vận Tải Thiên Phúc – Đà Nẵng</p>
                                    <p class="text-[11px] text-slate-500 truncate">facebook.com/van.tai.thien.phuc.2024</p>
                                </div>
                            </div>
                            <a href="https://www.facebook.com/van.tai.thien.phuc.2024" target="_blank" rel="noopener noreferrer"
                               class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white text-[12px] font-semibold transition shrink-0">
                                <i class="fa-brands fa-facebook-f"></i>
                                <span>Nhắn tin Fanpage</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-slate-200 pt-9 pb-6 w-full border-t-4 border-brand-accent">
        <div class="site-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/15">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-2.5">
                    <div class="flex items-center gap-2.5 bg-white/95 p-2 rounded-lg w-fit">
                        <img
                            src="https://lh3.googleusercontent.com/d/1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL"
                            alt="Logo Vận Tải Thiên Phúc"
                            class="h-8 w-auto object-contain"
                            onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://drive.google.com/thumbnail?id=1hrBL3tQQbaMT4VDzfbGmga66Kfa7JlFL&sz=w300';}else{this.src='https://placehold.co/120x40/0B3B78/FFFFFF?text=THIEN+PHUC';}"
                        >
                        <span class="text-xs font-extrabold text-brand-primary uppercase pr-1">Vận Tải Thiên Phúc</span>
                    </div>
                    <p class="text-[12.5px] text-slate-300 leading-relaxed">
                        Đơn vị chuyên cho thuê xe tải chở đồ, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư và bốc xếp uy tín hàng đầu tại Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Thông tin liên hệ -->
                <div>
                    <h4 class="text-[13px] font-bold uppercase text-white mb-3 pb-1.5 border-b border-white/20 w-fit">Thông tin liên hệ</h4>
                    <ul class="space-y-2 text-[12.5px] text-slate-300">
                        <li><i class="fa-solid fa-globe text-amber-400 w-4 mr-1"></i> Website: <strong>vantaithienphuc.com</strong></li>
                        <li><i class="fa-solid fa-location-dot text-amber-400 w-4 mr-1"></i> Địa chỉ: Thành phố Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-amber-400 w-4 mr-1"></i> Hotline: <a href="tel:0905083403" class="text-white font-bold hover:underline">0905.083.403</a></li>
                        <li><i class="fa-brands fa-facebook text-amber-400 w-4 mr-1"></i> Fanpage: <a href="https://www.facebook.com/van.tai.thien.phuc.2024" target="_blank" rel="noopener noreferrer" class="hover:underline text-white">Vận Tải Thiên Phúc</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Dịch vụ chính -->
                <div>
                    <h4 class="text-[13px] font-bold uppercase text-white mb-3 pb-1.5 border-b border-white/20 w-fit">Dịch vụ chính</h4>
                    <ul class="space-y-1.5 text-[12.5px] text-slate-300">
                        <li><a href="#dich-vu" data-filter="thue-xe-tai" class="nav-filter-link hover:text-white transition">• Thuê xe tải chở đồ</a></li>
                        <li><a href="#dich-vu" data-filter="chuyen-tro-tron-goi" class="nav-filter-link hover:text-white transition">• Chuyển trọ trọn gói (A-Z)</a></li>
                        <li><a href="#dich-vu" data-filter="chuyen-tro-sinh-vien" class="nav-filter-link hover:text-white transition">• Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
                        <li><a href="#dich-vu" data-filter="chuyen-nha-chung-cu" class="nav-filter-link hover:text-white transition">• Chuyển nhà / Căn hộ chung cư</a></li>
                        <li><a href="#dich-vu" data-filter="chuyen-van-phong" class="nav-filter-link hover:text-white transition">• Chuyển văn phòng nhỏ</a></li>
                        <li><a href="#dich-vu" data-filter="boc-xep-thao-lap" class="nav-filter-link hover:text-white transition">• Bốc xếp / Tháo lắp nội thất</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-[13px] font-bold uppercase text-white mb-3 pb-1.5 border-b border-white/20 w-fit">Hỗ trợ nhanh</h4>
                    <ul class="space-y-1.5 text-[12.5px] text-slate-300">
                        <li><a href="#bang-gia" class="hover:text-white transition">• Bảng giá thuê xe tải Đà Nẵng</a></li>
                        <li><a href="#quy-trinh" class="hover:text-white transition">• Quy trình đặt xe &amp; vận chuyển</a></li>
                        <li><a href="#bao-gia-nhanh" class="hover:text-white transition">• Form nhận báo giá miễn phí</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">• Kinh nghiệm chuyển nhà, chuyển trọ</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 text-center text-[11.5px] text-slate-400">
                © 2026 <strong>Vận Tải Thiên Phúc</strong> (vantaithienphuc.com) – Dịch vụ vận chuyển uy tín tại Đà Nẵng.
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <div class="fixed right-2.5 bottom-3 sm:right-4 sm:bottom-5 z-50 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/van.tai.thien.phuc.2024" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Vận Tải Thiên Phúc"
           class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465D1] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <i class="fa-brands fa-facebook-messenger text-lg sm:text-base w-5 h-5 flex items-center justify-center"></i>
            <span class="hidden md:inline text-[12px] font-bold pr-0.5">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0905083403" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0905.083.403"
           class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
            <span class="font-extrabold text-[11px] leading-none w-5 h-5 rounded-full bg-white text-[#0068FF] flex items-center justify-center">Zalo</span>
            <span class="hidden md:inline text-[12px] font-bold pr-0.5">Zalo Chat</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0905083403" aria-label="Gọi Hotline 0905.083.403"
           class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentDark text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition">
            <i class="fa-solid fa-phone-volume text-base w-5 h-5 flex items-center justify-center"></i>
            <span class="hidden sm:inline text-[12.5px] font-extrabold tracking-wide">0905.083.403</span>
        </a>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG DỊCH VỤ (SLIDE-OVER CART) ==================== -->
    <div id="cart-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden">
        <div id="cart-drawer" class="absolute right-0 top-0 h-full w-full max-w-sm bg-white shadow-2xl flex flex-col">
            <div class="px-4 py-3.5 bg-brand-primary text-white flex items-center justify-between">
                <h3 class="text-sm font-bold uppercase flex items-center gap-2">
                    <i class="fa-solid fa-cart-shopping"></i> Giỏ dịch vụ dự toán
                </h3>
                <button id="cart-close-btn" type="button" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div id="cart-items-list" class="flex-1 overflow-y-auto p-4 space-y-3">
                <!-- Items rendered dynamically -->
            </div>

            <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
                <div class="flex items-center justify-between text-sm">
                    <span class="font-semibold text-slate-600">Tạm tính:</span>
                    <span id="cart-total-price" class="text-base font-extrabold text-brand-accent">0đ</span>
                </div>
                <button id="cart-checkout-btn" type="button"
                    class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-xs uppercase tracking-wide transition">
                    Gửi yêu cầu đặt xe ngay
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL CHI TIẾT BÀI VIẾT / DỊCH VỤ ==================== -->
    <div id="detail-modal" class="fixed inset-0 bg-black/60 z-50 hidden flex items-center justify-center p-3">
        <div class="bg-white rounded-xl max-w-lg w-full max-h-[88vh] overflow-y-auto shadow-2xl">
            <div class="sticky top-0 bg-brand-primary text-white px-4 py-3 flex items-center justify-between">
                <h3 id="modal-title" class="text-sm font-bold pr-3">Chi tiết</h3>
                <button id="modal-close-btn" type="button" class="w-7 h-7 rounded-full hover:bg-white/20 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="modal-body" class="p-4 text-[13px] text-slate-700 space-y-3">
                <!-- Dynamic content -->
            </div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toast-box" class="fixed top-20 right-3 z-50 hidden max-w-xs bg-brand-primary text-white px-4 py-3 rounded-xl shadow-xl border-l-4 border-amber-400 text-[12.5px] font-medium">
        <div class="flex items-start gap-2.5">
            <i class="fa-solid fa-circle-check text-amber-400 mt-0.5"></i>
            <span id="toast-text">Thông báo</span>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT LOGIC ==================== -->
    <script>
        (function () {
            'use strict';

            // Helper tạo đường dẫn ảnh Google Drive và fallback an toàn
            function gdriveUrl(id) {
                return 'https://lh3.googleusercontent.com/d/' + id;
            }
            function gdriveThumb(id) {
                return 'https://drive.google.com/thumbnail?id=' + id + '&sz=w1000';
            }

            // Dữ liệu 12 gói dịch vụ thực tế của Vận Tải Thiên Phúc Đà Nẵng (gắn đúng 6 ảnh Drive của bạn)
            const SERVICES = [
                {
                    id: 'sv-1',
                    category: 'thue-xe-tai',
                    categoryLabel: 'Thuê xe tải chở đồ',
                    name: 'Thuê xe tải 500kg chở đồ nội thành Đà Nẵng',
                    oldPrice: 300000,
                    price: 250000,
                    discount: 17,
                    driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                    desc: 'Phù hợp chở đồ cá nhân, phòng trọ nhỏ, hàng hóa gọn nhẹ vào hẻm nhỏ nội thành Đà Nẵng. Xe sạch sẽ, có bạt che mưa nắng.'
                },
                {
                    id: 'sv-2',
                    category: 'thue-xe-tai',
                    categoryLabel: 'Thuê xe tải chở đồ',
                    name: 'Thuê xe tải 1 tấn thùng kín chở hàng hóa',
                    oldPrice: 400000,
                    price: 340000,
                    discount: 15,
                    driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                    desc: 'Xe tải 1 tấn thùng dài 3m, chở được tủ lạnh, máy giặt, nệm, đồ gia dụng và hàng shop an toàn mọi thời tiết.'
                },
                {
                    id: 'sv-3',
                    category: 'chuyen-tro-tron-goi',
                    categoryLabel: 'Chuyển trọ trọn gói (A-Z)',
                    name: 'Chuyển trọ trọn gói (A-Z) tiêu chuẩn Đà Nẵng',
                    oldPrice: 650000,
                    price: 550000,
                    discount: 15,
                    driveId: '1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0',
                    desc: 'Bao gồm xe tải phù hợp + nhân viên hỗ trợ bốc xếp 2 đầu, sắp xếp đồ đạc gọn gàng, tiết kiệm công sức cho bạn.'
                },
                {
                    id: 'sv-4',
                    category: 'chuyen-tro-sinh-vien',
                    categoryLabel: 'Chuyển phòng trọ sinh viên',
                    name: 'Chuyển phòng trọ sinh viên giá rẻ tại Đà Nẵng',
                    oldPrice: 400000,
                    price: 320000,
                    discount: 20,
                    driveId: '1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt',
                    desc: 'Gói ưu đãi đặc biệt dành cho sinh viên các trường Đại học tại Đà Nẵng. Hỗ trợ bưng bê nhanh gọn, giá cực mềm.'
                },
                {
                    id: 'sv-5',
                    category: 'chuyen-nha-chung-cu',
                    categoryLabel: 'Chuyển nhà / Chung cư',
                    name: 'Chuyển căn hộ chung cư 1-2 phòng ngủ trọn gói',
                    oldPrice: 1500000,
                    price: 1250000,
                    discount: 17,
                    driveId: '1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n',
                    desc: 'Hỗ trợ đăng ký thang máy chung cư, bọc màng PE chống trầy sofa, tivi, tủ lạnh, tháo lắp nội thất chuyên nghiệp.'
                },
                {
                    id: 'sv-6',
                    category: 'chuyen-van-phong',
                    categoryLabel: 'Chuyển văn phòng nhỏ',
                    name: 'Dịch vụ chuyển văn phòng nhỏ trọn gói dưới 50m²',
                    oldPrice: 1900000,
                    price: 1590000,
                    discount: 16,
                    driveId: '14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN',
                    desc: 'Tháo lắp bàn làm việc, tủ hồ sơ, vận chuyển máy tính an toàn nhanh chóng, không gián đoạn hoạt động công ty.'
                },
                {
                    id: 'sv-7',
                    category: 'boc-xep-thao-lap',
                    categoryLabel: 'Bốc xếp / Tháo lắp nội thất',
                    name: 'Dịch vụ bốc xếp & tháo lắp giường tủ nội thất',
                    oldPrice: 450000,
                    price: 380000,
                    discount: 16,
                    driveId: '1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D',
                    desc: 'Đội ngũ thợ lành nghề tháo lắp giường, tủ quần áo, kệ gỗ, bàn làm việc và bốc xếp đồ nặng lên tầng an toàn.'
                },
                {
                    id: 'sv-8',
                    category: 'thue-xe-tai',
                    categoryLabel: 'Thuê xe tải chở đồ',
                    name: 'Thuê xe tải 1.5 tấn – 2 tấn chở hàng liên tỉnh',
                    oldPrice: 750000,
                    price: 650000,
                    discount: 13,
                    driveId: '1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I',
                    desc: 'Phục vụ chuyển nhà nguyên căn và vận chuyển hàng hóa từ Đà Nẵng đi Quảng Nam, Hội An, Tam Kỳ, Huế, Quảng Ngãi.'
                }
            ];

            // Dữ liệu 3 bài viết Tin tức trang chủ (gắn đúng 3 ảnh Drive của bạn)
            const NEWS_POSTS = [
                {
                    id: 'post-1',
                    date: '28/12/2026',
                    title: 'Kinh nghiệm chuyển phòng trọ sinh viên Đà Nẵng tiết kiệm và nhanh gọn',
                    driveId: '1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76',
                    excerpt: 'Chia sẻ mẹo phân loại quần áo, sách vở, đóng thùng trước giờ xe đến để tiết kiệm tối đa thời gian và chi phí thuê xe.',
                    content: 'Khi chuyển phòng trọ tại Đà Nẵng, sinh viên nên phân loại sẵn đồ dễ vỡ, đóng gọn quần áo vào bao tải hoặc thùng carton trước 1 ngày. Đặt xe tải 500kg hoặc gói chuyển trọ sinh viên của Vận Tải Thiên Phúc trước 2-4 tiếng sẽ giúp bạn chủ động giờ giấc, tránh kẹt xe giờ cao điểm và không phát sinh phí chờ.'
                },
                {
                    id: 'post-2',
                    date: '22/12/2026',
                    title: 'Cách chọn xe tải 500kg, 1 tấn, 1.5 tấn hay 2 tấn phù hợp khi chuyển nhà',
                    driveId: '1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0',
                    excerpt: 'Hướng dẫn ước lượng kích thước đồ đạc (tủ lạnh, máy giặt, giường, sofa) để chọn đúng tải trọng xe, chỉ cần chạy 1 chuyến.',
                    content: 'Phòng trọ ít đồ nên chọn xe 500kg (thùng 2m). Gia đình nhỏ có tủ lạnh, máy giặt, nệm và giường tháo rời phù hợp với xe 1 tấn đến 1.5 tấn. Đối với nhà nguyên căn hoặc văn phòng nhiều bàn ghế, xe tải 2 tấn (thùng dài 4.3m) giúp gom trọn đồ trong một chuyến, tối ưu chi phí hơn hẳn việc chạy nhiều chuyến xe nhỏ.'
                },
                {
                    id: 'post-3',
                    date: '15/12/2026',
                    title: 'Lưu ý quan trọng khi chuyển căn hộ chung cư và tháo lắp đồ nội thất',
                    driveId: '1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt',
                    excerpt: 'Những thủ tục cần báo trước với Ban Quản Lý tòa nhà, cách bọc lót đồ điện tử và sắp xếp lịch vận chuyển thuận lợi.',
                    content: 'Trước khi chuyển căn hộ chung cư, bạn nên đăng ký giấy phép vận chuyển và lịch sử dụng thang máy hàng với Ban Quản Lý trước 1 ngày. Với các thiết bị điện tử, tủ gỗ và sofa, đội ngũ bốc xếp Thiên Phúc luôn bọc màng PE, chăn dạ chống trầy và đánh dấu ốc vít cẩn thận khi tháo lắp để đảm bảo nguyên vẹn 100%.'
                }
            ];

            // State ứng dụng
            let currentCategory = 'all';
            let currentSearch = '';
            let cart = [];

            // Format tiền VNĐ
            function formatVND(amount) {
                return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
            }

            // Hiển thị Toast thông báo (thay thế hoàn toàn alert)
            let toastTimer = null;
            function showToast(message) {
                const box = document.getElementById('toast-box');
                const text = document.getElementById('toast-text');
                if (!box || !text) return;
                text.textContent = message;
                box.classList.remove('hidden');
                clearTimeout(toastTimer);
                toastTimer = setTimeout(() => {
                    box.classList.add('hidden');
                }, 3200);
            }

            // Render danh sách Dịch vụ / Sản phẩm chuẩn Flatsome (2 cột mobile, không thiếu chữ)
            function renderServices() {
                const grid = document.getElementById('services-grid');
                const noRes = document.getElementById('no-results-msg');
                if (!grid) return;

                const filtered = SERVICES.filter(item => {
                    const matchCat = currentCategory === 'all' || item.category === currentCategory;
                    const keyword = currentSearch.trim().toLowerCase();
                    const matchSearch = !keyword ||
                        item.name.toLowerCase().includes(keyword) ||
                        item.categoryLabel.toLowerCase().includes(keyword) ||
                        item.desc.toLowerCase().includes(keyword);
                    return matchCat && matchSearch;
                });

                if (filtered.length === 0) {
                    grid.innerHTML = '';
                    noRes.classList.remove('hidden');
                    return;
                }
                noRes.classList.add('hidden');

                grid.innerHTML = filtered.map(item => `
                    <article class="bg-white rounded-xl border border-slate-200 hover:border-brand-primary/40 hover:shadow-md transition flex flex-col overflow-hidden group">
                        <!-- Khung ảnh sản phẩm + % giảm giá chuẩn Flatsome ở góc trái bên trên -->
                        <div class="relative w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                            <span class="absolute top-2 left-2 z-10 inline-flex items-center justify-center bg-brand-accent text-white text-[10.5px] md:text-[11px] font-bold px-2 py-0.5 rounded shadow-sm">
                                -${item.discount}%
                            </span>
                            <img
                                src="${gdriveUrl(item.driveId)}"
                                alt="${item.name}"
                                loading="lazy"
                                class="w-full h-full object-cover group-hover:scale-105 transition duration-300 cursor-pointer"
                                onclick="openServiceDetail('${item.id}')"
                                onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='${gdriveThumb(item.driveId)}';}else{this.src='https://placehold.co/600x450/0B3B78/FFFFFF?text=VAN+TAI+THIEN+PHUC';}"
                            >
                        </div>

                        <!-- Nội dung thẻ sản phẩm chuẩn Flatsome: chữ nhỏ gọn, hiển thị trọn vẹn tên không bị mất chữ -->
                        <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[10px] sm:text-[11px] text-slate-400 uppercase tracking-wide mb-0.5">${item.categoryLabel}</p>
                                <h3 onclick="openServiceDetail('${item.id}')"
                                    class="text-[12.5px] sm:text-[13px] md:text-[13.5px] font-semibold text-slate-800 hover:text-brand-primary leading-snug break-words cursor-pointer mb-1.5">
                                    ${item.name}
                                </h3>
                            </div>

                            <div class="pt-1.5 border-t border-slate-100">
                                <!-- Giá gốc & Giá giảm kiểu Flatsome -->
                                <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                                    <span class="text-[11px] sm:text-[11.5px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                                    <span class="text-[13px] sm:text-[14px] md:text-[15px] font-bold text-brand-accent">${formatVND(item.price)}</span>
                                </div>

                                <div class="grid grid-cols-2 gap-1.5">
                                    <button type="button" onclick="addToCart('${item.id}')"
                                        class="w-full py-1.5 px-1.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-[11.5px] font-semibold transition flex items-center justify-center gap-1">
                                        <i class="fa-solid fa-cart-plus text-[10px]"></i>
                                        <span>Chọn gói</span>
                                    </button>
                                    <button type="button" onclick="openServiceDetail('${item.id}')"
                                        class="w-full py-1.5 px-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] sm:text-[11.5px] font-semibold transition">
                                        Chi tiết
                                    </button>
                                </div>
                            </div>
                        </div>
                    </article>
                `).join('');
            }

            // Render 3 bài viết Tin tức trang chủ
            function renderNews() {
                const newsGrid = document.getElementById('news-grid');
                if (!newsGrid) return;

                newsGrid.innerHTML = NEWS_POSTS.map(post => `
                    <article class="bg-white rounded-xl border border-slate-200 hover:shadow-md transition overflow-hidden flex flex-col">
                        <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                            <img
                                src="${gdriveUrl(post.driveId)}"
                                alt="${post.title}"
                                loading="lazy"
                                class="w-full h-full object-cover hover:scale-105 transition duration-300 cursor-pointer"
                                onclick="openPostDetail('${post.id}')"
                                onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='${gdriveThumb(post.driveId)}';}else{this.src='https://placehold.co/640x400/0B3B78/FFFFFF?text=TIN+TUC+THIEN+PHUC';}"
                            >
                        </div>
                        <div class="p-3.5 sm:p-4 flex-1 flex flex-col justify-between">
                            <div>
                                <div class="text-[11px] text-slate-400 mb-1">
                                    <i class="fa-regular fa-calendar mr-1"></i>${post.date}
                                </div>
                                <h3 onclick="openPostDetail('${post.id}')"
                                    class="text-[13.5px] md:text-[14.5px] font-bold text-slate-800 hover:text-brand-primary leading-snug mb-2 cursor-pointer">
                                    ${post.title}
                                </h3>
                                <p class="text-[12.5px] text-slate-600 leading-relaxed mb-3">
                                    ${post.excerpt}
                                </p>
                            </div>
                            <button type="button" onclick="openPostDetail('${post.id}')"
                                class="text-[12px] font-bold text-brand-primary hover:text-brand-accent inline-flex items-center gap-1 w-fit transition">
                                <span>Xem chi tiết</span>
                                <i class="fa-solid fa-arrow-right text-[10px]"></i>
                            </button>
                        </div>
                    </article>
                `).join('');
            }

            // Quản lý Giỏ hàng dự toán
            function updateCartUI() {
                const badge = document.getElementById('cart-count-badge');
                const list = document.getElementById('cart-items-list');
                const totalEl = document.getElementById('cart-total-price');

                const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
                const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

                if (badge) badge.textContent = totalCount;
                if (totalEl) totalEl.textContent = formatVND(totalPrice);

                if (!list) return;
                if (cart.length === 0) {
                    list.innerHTML = `
                        <div class="text-center py-10 text-slate-400 text-xs">
                            <i class="fa-solid fa-truck-fast text-3xl mb-2 text-slate-300"></i>
                            <p>Chưa có dịch vụ nào trong giỏ.</p>
                            <p class="mt-1">Hãy bấm "Chọn gói" để thêm dịch vụ cần báo giá.</p>
                        </div>
                    `;
                    return;
                }

                list.innerHTML = cart.map(item => `
                    <div class="flex items-start gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
                        <img src="${gdriveUrl(item.driveId)}" alt="${item.name}"
                             class="w-14 h-12 rounded object-cover shrink-0 bg-slate-100"
                             onerror="this.src='https://placehold.co/100x80/0B3B78/FFFFFF?text=TP'">
                        <div class="flex-1 min-w-0">
                            <p class="text-[12px] font-semibold text-slate-800 leading-snug">${item.name}</p>
                            <p class="text-[12px] font-bold text-brand-accent mt-0.5">${formatVND(item.price)}</p>
                            <div class="flex items-center gap-2 mt-1.5">
                                <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">-</button>
                                <span class="text-xs font-semibold">${item.qty}</span>
                                <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-xs font-bold">+</button>
                                <button type="button" onclick="removeFromCart('${item.id}')" class="ml-auto text-[11px] text-slate-400 hover:text-brand-accent">Xóa</button>
                            </div>
                        </div>
                    </div>
                `).join('');
            }

            window.addToCart = function (serviceId) {
                const found = SERVICES.find(s => s.id === serviceId);
                if (!found) return;
                const existing = cart.find(c => c.id === serviceId);
                if (existing) {
                    existing.qty += 1;
                } else {
                    cart.push({ ...found, qty: 1 });
                }
                updateCartUI();
                showToast('Đã thêm "' + found.name + '" vào giỏ dịch vụ.');
            };

            window.changeCartQty = function (serviceId, delta) {
                const idx = cart.findIndex(c => c.id === serviceId);
                if (idx === -1) return;
                cart[idx].qty += delta;
                if (cart[idx].qty <= 0) {
                    cart.splice(idx, 1);
                }
                updateCartUI();
            };

            window.removeFromCart = function (serviceId) {
                cart = cart.filter(c => c.id !== serviceId);
                updateCartUI();
            };

            // Mở chi tiết dịch vụ
            window.openServiceDetail = function (serviceId) {
                const item = SERVICES.find(s => s.id === serviceId);
                if (!item) return;
                document.getElementById('modal-title').textContent = item.name;
                document.getElementById('modal-body').innerHTML = `
                    <div class="relative rounded-lg overflow-hidden aspect-[16/10] bg-slate-100">
                        <span class="absolute top-2 left-2 bg-brand-accent text-white text-xs font-bold px-2.5 py-1 rounded">-${item.discount}%</span>
                        <img src="${gdriveUrl(item.driveId)}" alt="${item.name}" class="w-full h-full object-cover"
                             onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='${gdriveThumb(item.driveId)}';}else{this.src='https://placehold.co/600x400/0B3B78/FFFFFF?text=THIEN+PHUC';}">
                    </div>
                    <div class="flex items-baseline gap-2.5">
                        <span class="text-sm text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                        <span class="text-xl font-extrabold text-brand-accent">${formatVND(item.price)}</span>
                    </div>
                    <p class="leading-relaxed">${item.desc}</p>
                    <div class="bg-brand-surface p-3 rounded-lg text-[12px] space-y-1">
                        <p><strong>• Phạm vi:</strong> Toàn TP. Đà Nẵng &amp; các tỉnh miền Trung.</p>
                        <p><strong>• Liên hệ đặt nhanh:</strong> <a href="tel:0905083403" class="font-bold text-brand-primary">0905.083.403</a> (Hotline / Zalo)</p>
                    </div>
                    <div class="flex gap-2 pt-1">
                        <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
                            class="flex-1 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs uppercase">
                            Thêm vào giỏ
                        </button>
                        <button type="button" onclick="selectServiceForQuote('${item.categoryLabel}'); closeDetailModal();"
                            class="flex-1 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentDark text-white font-bold text-xs uppercase">
                            Yêu cầu báo giá
                        </button>
                    </div>
                `;
                document.getElementById('detail-modal').classList.remove('hidden');
            };

            // Mở chi tiết bài viết Tin tức
            window.openPostDetail = function (postId) {
                const post = NEWS_POSTS.find(p => p.id === postId);
                if (!post) return;
                document.getElementById('modal-title').textContent = post.title;
                document.getElementById('modal-body').innerHTML = `
                    <div class="rounded-lg overflow-hidden aspect-[16/10] bg-slate-100">
                        <img src="${gdriveUrl(post.driveId)}" alt="${post.title}" class="w-full h-full object-cover"
                             onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='${gdriveThumb(post.driveId)}';}else{this.src='https://placehold.co/600x400/0B3B78/FFFFFF?text=TIN+TUC';}">
                    </div>
                    <p class="text-[11.5px] text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>Đăng ngày ${post.date} • Vận Tải Thiên Phúc Đà Nẵng</p>
                    <p class="leading-relaxed text-slate-700">${post.content}</p>
                    <div class="pt-2">
                        <a href="tel:0905083403" class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-brand-accent text-white text-xs font-bold">
                            <i class="fa-solid fa-phone"></i> Gọi tư vấn miễn phí: 0905.083.403
                        </a>
                    </div>
                `;
                document.getElementById('detail-modal').classList.remove('hidden');
            };

            window.closeDetailModal = function () {
                document.getElementById('detail-modal').classList.add('hidden');
            };

            // Chọn dịch vụ điền sẵn vào form báo giá
            window.selectServiceForQuote = function (serviceName) {
                const selectEl = document.getElementById('q-service');
                const noteEl = document.getElementById('q-note');
                if (selectEl) {
                    const matchedOption = Array.from(selectEl.options).find(opt =>
                        serviceName.toLowerCase().includes(opt.value.toLowerCase()) ||
                        opt.value.toLowerCase().includes(serviceName.toLowerCase())
                    );
                    if (matchedOption) {
                        selectEl.value = matchedOption.value;
                    }
                }
                if (noteEl && !noteEl.value.trim()) {
                    noteEl.value = 'Tôi cần tư vấn và báo giá: ' + serviceName;
                }
                const target = document.getElementById('bao-gia-nhanh');
                if (target) target.scrollIntoView({ behavior: 'smooth' });
                showToast('Đã chọn "' + serviceName + '" vào form báo giá.');
            };

            // Chuyển tab Danh mục dịch vụ
            function setCategoryFilter(cat) {
                currentCategory = cat;
                document.querySelectorAll('.cat-tab').forEach(btn => {
                    const isActive = btn.dataset.cat === cat;
                    btn.classList.toggle('bg-brand-primary', isActive);
                    btn.classList.toggle('text-white', isActive);
                    btn.classList.toggle('border-brand-primary', isActive);
                    btn.classList.toggle('bg-slate-100', !isActive);
                    btn.classList.toggle('text-slate-700', !isActive);
                    btn.classList.toggle('border-slate-200', !isActive);
                });
                renderServices();
            }

            // Chuyển tab Bảng giá
            function setPriceTab(tabName) {
                document.querySelectorAll('.price-tab-btn').forEach(btn => {
                    const isActive = btn.dataset.price === tabName;
                    btn.classList.toggle('bg-brand-primary', isActive);
                    btn.classList.toggle('text-white', isActive);
                    btn.classList.toggle('border-brand-primary', isActive);
                    btn.classList.toggle('bg-slate-100', !isActive);
                    btn.classList.toggle('text-slate-700', !isActive);
                    btn.classList.toggle('border-slate-200', !isActive);
                });
                document.querySelectorAll('.price-panel').forEach(panel => {
                    panel.classList.add('hidden');
                });
                const activePanel = document.getElementById('price-panel-' + tabName);
                if (activePanel) activePanel.classList.remove('hidden');
            }

            // Khởi chạy Banner tự trượt 3 giây (trượt sang phải / tuần hoàn 2 ảnh bằng nhau)
            function initBannerSlider() {
                const track = document.getElementById('banner-track');
                const dots = document.querySelectorAll('.banner-dot');
                const prevBtn = document.getElementById('banner-prev');
                const nextBtn = document.getElementById('banner-next');
                const hero = document.getElementById('hero-banner');
                if (!track) return;

                let currentSlide = 0;
                const totalSlides = 2;
                let autoTimer = null;

                function goToSlide(index) {
                    currentSlide = (index + totalSlides) % totalSlides;
                    track.style.transform = 'translateX(-' + (currentSlide * 50) + '%)';
                    dots.forEach((dot, idx) => {
                        if (idx === currentSlide) {
                            dot.classList.remove('w-2.5', 'bg-white/50');
                            dot.classList.add('w-6', 'bg-white');
                        } else {
                            dot.classList.remove('w-6', 'bg-white');
                            dot.classList.add('w-2.5', 'bg-white/50');
                        }
                    });
                }

                function startAutoSlide() {
                    stopAutoSlide();
                    autoTimer = setInterval(() => {
                        goToSlide(currentSlide + 1);
                    }, 3000); // Tự trượt đúng 3 giây
                }

                function stopAutoSlide() {
                    if (autoTimer) clearInterval(autoTimer);
                }

                if (prevBtn) prevBtn.addEventListener('click', () => { goToSlide(currentSlide - 1); startAutoSlide(); });
                if (nextBtn) nextBtn.addEventListener('click', () => { goToSlide(currentSlide + 1); startAutoSlide(); });

                dots.forEach(dot => {
                    dot.addEventListener('click', () => {
                        goToSlide(Number(dot.dataset.slide));
                        startAutoSlide();
                    });
                });

                // Hỗ trợ vuốt cảm ứng trên điện thoại
                let touchStartX = 0;
                if (hero) {
                    hero.addEventListener('touchstart', e => {
                        touchStartX = e.changedTouches[0].screenX;
                        stopAutoSlide();
                    }, { passive: true });
                    hero.addEventListener('touchend', e => {
                        const diff = e.changedTouches[0].screenX - touchStartX;
                        if (Math.abs(diff) > 40) {
                            goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                        }
                        startAutoSlide();
                    }, { passive: true });
                }

                goToSlide(0);
                startAutoSlide();
            }

            // Gắn sự kiện sau khi DOM sẵn sàng
            document.addEventListener('DOMContentLoaded', function () {
                renderServices();
                renderNews();
                updateCartUI();
                initBannerSlider();

                // Click lọc danh mục trên trang chủ
                document.querySelectorAll('.cat-tab').forEach(btn => {
                    btn.addEventListener('click', () => setCategoryFilter(btn.dataset.cat));
                });

                // Click mục con trong Dropdown Dịch vụ (Header & Footer)
                document.querySelectorAll('.nav-filter-link').forEach(link => {
                    link.addEventListener('click', () => {
                        setCategoryFilter(link.dataset.filter);
                    });
                });

                // Click tab Bảng giá & mục con Dropdown Bảng giá
                document.querySelectorAll('.price-tab-btn').forEach(btn => {
                    btn.addEventListener('click', () => setPriceTab(btn.dataset.price));
                });
                document.querySelectorAll('.nav-price-link').forEach(link => {
                    link.addEventListener('click', () => setPriceTab(link.dataset.priceTab));
                });

                // Toggle menu mobile
                const mobileMenuBtn = document.getElementById('mobile-menu-btn');
                const mobileNavPanel = document.getElementById('mobile-nav-panel');
                function toggleMobileMenu(forceOpen, openAccId) {
                    if (!mobileNavPanel) return;
                    if (forceOpen === true) {
                        mobileNavPanel.classList.remove('hidden');
                    } else if (forceOpen === false) {
                        mobileNavPanel.classList.add('hidden');
                    } else {
                        mobileNavPanel.classList.toggle('hidden');
                    }
                    if (openAccId) {
                        document.querySelectorAll('#mobile-nav-panel [id^="acc-"]').forEach(el => {
                            if (el.id === openAccId) {
                                el.classList.remove('hidden');
                            } else {
                                el.classList.add('hidden');
                            }
                        });
                    }
                }

                if (mobileMenuBtn) {
                    mobileMenuBtn.addEventListener('click', () => toggleMobileMenu());
                }
                const quickServiceBtn = document.getElementById('mobile-quick-service-btn');
                const quickPriceBtn = document.getElementById('mobile-quick-price-btn');
                if (quickServiceBtn) {
                    quickServiceBtn.addEventListener('click', () => toggleMobileMenu(true, 'acc-dich-vu'));
                }
                if (quickPriceBtn) {
                    quickPriceBtn.addEventListener('click', () => toggleMobileMenu(true, 'acc-bang-gia'));
                }

                // Accordion trong menu mobile
                document.querySelectorAll('.mobile-acc-btn').forEach(btn => {
                    btn.addEventListener('click', () => {
                        const target = document.getElementById(btn.dataset.acc);
                        if (target) target.classList.toggle('hidden');
                    });
                });
                document.querySelectorAll('.mobile-nav-close').forEach(el => {
                    el.addEventListener('click', () => toggleMobileMenu(false));
                });

                // Tìm kiếm Header
                const searchForm = document.getElementById('header-search-form');
                const searchInput = document.getElementById('header-search-input');
                const resetSearchBtn = document.getElementById('reset-search-btn');

                if (searchInput) {
                    searchInput.addEventListener('input', e => {
                        currentSearch = e.target.value;
                        renderServices();
                    });
                }
                if (searchForm) {
                    searchForm.addEventListener('submit', e => {
                        e.preventDefault();
                        currentSearch = searchInput ? searchInput.value : '';
                        renderServices();
                        const sec = document.getElementById('dich-vu');
                        if (sec) sec.scrollIntoView({ behavior: 'smooth' });
                    });
                }
                if (resetSearchBtn) {
                    resetSearchBtn.addEventListener('click', () => {
                        currentSearch = '';
                        if (searchInput) searchInput.value = '';
                        setCategoryFilter('all');
                    });
                }

                // Ngăn kéo Giỏ hàng
                const cartOverlay = document.getElementById('cart-drawer-overlay');
                const cartToggle = document.getElementById('cart-toggle-btn');
                const cartClose = document.getElementById('cart-close-btn');
                const cartCheckout = document.getElementById('cart-checkout-btn');

                if (cartToggle) cartToggle.addEventListener('click', () => cartOverlay.classList.remove('hidden'));
                if (cartClose) cartClose.addEventListener('click', () => cartOverlay.classList.add('hidden'));
                if (cartOverlay) {
                    cartOverlay.addEventListener('click', e => {
                        if (e.target === cartOverlay) cartOverlay.classList.add('hidden');
                    });
                }
                if (cartCheckout) {
                    cartCheckout.addEventListener('click', () => {
                        if (cart.length === 0) {
                            showToast('Giỏ dịch vụ đang trống, vui lòng chọn ít nhất 1 dịch vụ.');
                            return;
                        }
                        const summary = cart.map(c => c.name + ' (x' + c.qty + ')').join('; ');
                        const noteEl = document.getElementById('q-note');
                        if (noteEl) noteEl.value = 'Đặt các dịch vụ: ' + summary;
                        cartOverlay.classList.add('hidden');
                        document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
                        showToast('Đã chuyển danh sách dịch vụ xuống form báo giá.');
                    });
                }

                // Đóng Modal chi tiết
                const modalCloseBtn = document.getElementById('modal-close-btn');
                const detailModal = document.getElementById('detail-modal');
                if (modalCloseBtn) modalCloseBtn.addEventListener('click', closeDetailModal);
                if (detailModal) {
                    detailModal.addEventListener('click', e => {
                        if (e.target === detailModal) closeDetailModal();
                    });
                }

                // Xử lý Form Yêu cầu & Báo giá trang chủ
                const quoteForm = document.getElementById('quote-form');
                if (quoteForm) {
                    quoteForm.addEventListener('submit', e => {
                        e.preventDefault();
                        const name = document.getElementById('q-name').value.trim();
                        const phone = document.getElementById('q-phone').value.trim();
                        const service = document.getElementById('q-service').value;
                        if (!name || !phone) {
                            showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
                            return;
                        }
                        showToast('Cảm ơn ' + name + '! Thiên Phúc đã nhận yêu cầu "' + service + '" và sẽ gọi lại số ' + phone + ' trong 5 phút.');
                        quoteForm.reset();
                    });
                }
            });
        })();
    </script>
</body>
</html>
