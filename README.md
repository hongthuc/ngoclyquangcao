<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ngoclyquangcao.com | CÔNG TY TNHH MTV QUẢNG CÁO VÀ TRANG TRÍ NỘI NGOẠI THẤT NGỌC LÝ</title>
  <meta name="description" content="CÔNG TY TNHH MTV QUẢNG CÁO VÀ TRANG TRÍ NỘI NGOẠI THẤT NGỌC LÝ - Chuyên thiết kế, thi công bảng hiệu chữ nổi, hộp đèn, LED ma trận, mặt dựng Alu, trang trí nội ngoại thất tại Đà Nẵng. Hotline: 0905.958.989." />

  <!-- Thẻ Open Graph & Thumbnail chia sẻ link trang web sử dụng Logo chính thức -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://ngoclyquangcao.com/" />
  <meta property="og:site_name" content="ngoclyquangcao.com" />
  <meta property="og:title" content="CÔNG TY TNHH MTV QUẢNG CÁO VÀ TRANG TRÍ NỘI NGOẠI THẤT NGỌC LÝ" />
  <meta property="og:description" content="Thiết kế & Thi công bảng hiệu quảng cáo, chữ nổi Mica/Inox, hộp đèn, đèn LED, mặt dựng Alu và nội ngoại thất uy tín tại Đà Nẵng - Hotline: 0905.958.989." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe&sz=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Quảng Cáo & Nội Ngoại Thất Ngọc Lý - Đà Nẵng" />
  <meta name="twitter:description" content="Chuyên thi công bảng hiệu quảng cáo, mặt dựng Alu, chữ nổi, hộp đèn LED tại Đà Nẵng. Hotline: 0905.958.989." />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe&sz=w256" />

  <!-- Font Inter & Tailwind CSS -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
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
              primary: '#b91c1c',    /* Đỏ chủ đạo theo bộ nhận diện quảng cáo Ngọc Lý */
              dark: '#991b1b',
              light: '#fef2f2',
              gold: '#d97706',       /* Vàng ánh kim nổi bật */
              navy: '#162235',       /* Xanh navy đậm sang trọng */
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Thiết lập cơ bản chống tràn viền ngang & lệch sang phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      scroll-behavior: smooth;
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #1f2937;
    }

    /* Chiều ngang giao diện máy tính bằng 98% kích thước màn hình */
    .flatsome-container {
      width: 96%;
      max-width: 98%;
      margin-left: auto;
      margin-right: auto;
    }
    @media (min-width: 768px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
      }
    }

    /* Banner tỷ lệ chuẩn: Điện thoại 300x250 (1.2:1) | Máy tính 1920x1000 (1.92:1) */
    .hero-slider-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .hero-slider-box {
        aspect-ratio: 1920 / 1000;
      }
    }

    /* Hiệu ứng chuyển slide mượt mà */
    .hero-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
      z-index: 1;
    }
    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Tiêu đề Section chuẩn Flatsome UX Builder */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e5e7eb;
      margin-bottom: 1.25rem;
      padding-bottom: 0.5rem;
    }
    .flatsome-section-title h2 {
      position: relative;
      display: inline-block;
      margin-bottom: -0.62rem;
      padding-bottom: 0.5rem;
      border-bottom: 2px solid #b91c1c;
    }

    /* Dropdown Menu chuẩn Flatsome */
    .nav-dropdown-wrapper:hover .nav-dropdown-menu,
    .nav-dropdown-wrapper:focus-within .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn vuốt mượt trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng sóng cho nút Hotline nổi */
    @keyframes ringPulse {
      0% { transform: scale(1); opacity: 0.7; }
      100% { transform: scale(1.45); opacity: 0; }
    }
    .hotline-pulse::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background-color: #b91c1c;
      animation: ringPulse 1.8s infinite;
      z-index: -1;
    }
  </style>
</head>
<body class="bg-white text-slate-800 antialiased">

  <!-- ===================================================================== -->
  <!-- 1. HEADER CHUẨN FLATSOME (Hàng trên: Logo nhỏ gọn + Tìm kiếm + Giỏ hàng; Hàng dưới: Danh mục 1 dòng) -->
  <!-- ===================================================================== -->
  <header class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
    <!-- Hàng trên: Logo - Tìm kiếm - Giỏ hàng (Không để nút Gọi ngay để tránh tràn viền) -->
    <div class="flatsome-container py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút Menu Mobile + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            id="mobileMenuBtn"
            type="button"
            aria-label="Mở danh mục"
            class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 active:scale-95 transition"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 group shrink-0" title="Quảng Cáo & Nội Ngoại Thất Ngọc Lý">
            <img
              src="https://drive.google.com/thumbnail?id=1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe&sz=w400"
              onerror="handleDriveError(this, '1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe', 'NGỌC LÝ')"
              alt="Logo Công Ty Quảng Cáo Ngọc Lý"
              class="h-8 sm:h-10 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
            />
            <div class="hidden xl:flex flex-col leading-tight">
              <span class="text-xs font-extrabold text-brand-primary uppercase tracking-tight">QUẢNG CÁO NGỌC LÝ</span>
              <span class="text-[10px] text-slate-500 font-medium">ngoclyquangcao.com</span>
            </div>
          </a>
        </div>

        <!-- Thanh tìm kiếm trung tâm -->
        <div class="flex-1 max-w-xl relative">
          <form id="searchForm" class="relative flex items-center w-full">
            <input
              id="searchInput"
              type="text"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
              autocomplete="off"
              class="w-full h-9 sm:h-10 pl-3 sm:pl-4 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-primary text-white flex items-center justify-center hover:bg-brand-dark transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
          <!-- Kết quả tìm kiếm nhanh -->
          <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
        </div>

        <!-- Nút Giỏ hàng chuẩn Flatsome -->
        <div class="shrink-0">
          <button
            id="openCartBtn"
            type="button"
            class="inline-flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-slate-200 bg-slate-50 hover:border-brand-primary hover:bg-brand-light text-slate-800 transition"
          >
            <div class="relative flex items-center">
              <i class="fa-solid fa-bag-shopping text-brand-primary text-sm sm:text-base"></i>
              <span
                id="cartCountBadge"
                class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-primary text-white text-[10px] font-bold flex items-center justify-center"
              >0</span>
            </div>
            <span class="hidden sm:inline text-xs font-semibold text-slate-700 ml-1">Giỏ hàng</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Hàng dưới: Thanh Danh Mục Máy Tính (Chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng tên danh mục) -->
    <nav class="hidden md:block w-full bg-brand-navy text-white border-t border-slate-800">
      <div class="flatsome-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-3 lg:gap-x-6 xl:gap-x-8 py-2">
          <li class="shrink-0">
            <a href="#trang-chu" class="block py-1 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-amber-400 hover:text-amber-300 transition">
              TRANG CHỦ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block py-1 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-400 transition">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
          <li class="relative nav-dropdown-wrapper shrink-0">
            <a href="#dich-vu-bang-hieu" class="flex items-center gap-1 py-1 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-400 transition">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-1/2 -translate-x-1/2 top-full pt-2 z-50 w-[680px] lg:w-[760px]">
              <div class="bg-white text-slate-800 rounded-xl shadow-2xl border border-slate-200 p-5 grid grid-cols-3 gap-4 text-left">
                <div>
                  <a href="#cat-chu-noi" class="block text-xs font-bold uppercase text-brand-primary pb-1.5 mb-2 border-b border-slate-100 hover:underline">Bảng hiệu chữ nổi</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Inox (vàng gương, trắng xước...)</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Alu</a></li>
                  </ul>
                  <a href="#cat-hop-den" class="block text-xs font-bold uppercase text-brand-primary pb-1.5 mt-4 mb-2 border-b border-slate-100 hover:underline">Bảng hiệu hộp đèn</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn Mica hút nổi</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn LED vẫy</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#cat-led" class="block text-xs font-bold uppercase text-brand-primary pb-1.5 mb-2 border-b border-slate-100 hover:underline">Đèn LED & Điện tử</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-led" class="hover:text-brand-primary block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#cat-led" class="hover:text-brand-primary block">Đèn LED Neon Sign nghệ thuật</a></li>
                    <li><a href="#cat-led" class="hover:text-brand-primary block">Màn hình LED quảng cáo</a></li>
                  </ul>
                  <a href="#cat-mat-dung" class="block text-xs font-bold uppercase text-brand-primary pb-1.5 mt-4 mb-2 border-b border-slate-100 hover:underline">Mặt dựng & Nội ngoại thất</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Tranh dán tường, decal kính</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#cat-nganh-nghe" class="block text-xs font-bold uppercase text-brand-primary pb-1.5 mb-2 border-b border-slate-100 hover:underline">Dịch vụ theo ngành nghề</a>
                  <ul class="space-y-1.5 text-xs text-slate-600">
                    <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Dropdown Dự án đã làm -->
          <li class="relative nav-dropdown-wrapper shrink-0">
            <a href="#du-an-da-lam" class="flex items-center gap-1 py-1 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-400 transition">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full pt-2 z-50 w-64">
              <div class="bg-white text-slate-800 rounded-xl shadow-xl border border-slate-200 p-3 space-y-1.5 text-xs">
                <a href="#du-an-da-lam" class="block px-2.5 py-1.5 rounded-lg hover:bg-brand-light hover:text-brand-primary font-medium">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                <a href="#du-an-da-lam" class="block px-2.5 py-1.5 rounded-lg hover:bg-brand-light hover:text-brand-primary font-medium">Hộp đèn / LED vẫy</a>
                <a href="#du-an-da-lam" class="block px-2.5 py-1.5 rounded-lg hover:bg-brand-light hover:text-brand-primary font-medium">Backdrop lễ tân / Văn phòng</a>
                <a href="#du-an-da-lam" class="block px-2.5 py-1.5 rounded-lg hover:bg-brand-light hover:text-brand-primary font-medium">Chữ nổi nghệ thuật / Neon Sign</a>
              </div>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block py-1 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-400 transition">
              BẢNG GIÁ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block py-1 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-400 transition">
              TIN TỨC
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block py-1 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:text-amber-400 transition">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn ngang gọn đẹp trên Điện thoại -->
    <nav class="md:hidden w-full bg-brand-navy text-white border-t border-slate-800">
      <div class="flex items-center gap-3 overflow-x-auto no-scrollbar px-3 py-2">
        <a href="#trang-chu" class="text-[11px] font-semibold uppercase whitespace-nowrap text-amber-400 shrink-0">Trang chủ</a>
        <a href="#gioi-thieu" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-amber-400 shrink-0">Giới thiệu</a>
        <a href="#dich-vu-bang-hieu" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-amber-400 shrink-0">Dịch vụ / Bảng hiệu</a>
        <a href="#du-an-da-lam" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-amber-400 shrink-0">Dự án đã làm</a>
        <a href="#bang-gia" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-amber-400 shrink-0">Bảng giá</a>
        <a href="#tin-tuc" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-amber-400 shrink-0">Tin tức</a>
        <a href="#lien-he" class="text-[11px] font-semibold uppercase whitespace-nowrap hover:text-amber-400 shrink-0">Liên hệ</a>
      </div>
    </nav>
  </header>

  <!-- Drawer Menu Mobile (Hỗ trợ xem đầy đủ danh mục con trên điện thoại) -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85%] bg-white z-50 shadow-2xl -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-navy text-white">
      <span class="text-xs font-bold uppercase tracking-wide">Danh Mục Ngọc Lý</span>
      <button id="closeMobileDrawer" type="button" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center hover:bg-white/20">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
      <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-brand-primary bg-brand-light">TRANG CHỦ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-slate-100">GIỚI THIỆU</a>

      <div class="border border-slate-100 rounded-lg overflow-hidden">
        <button type="button" onclick="toggleMobileSubmenu('subServices')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-slate-700 hover:bg-slate-50">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400"></i>
        </button>
        <div id="subServices" class="bg-slate-50 px-3 py-2 space-y-1.5 text-xs text-slate-600">
          <a href="#cat-chu-noi" class="mobile-nav-link block py-1 hover:text-brand-primary font-medium">• Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" class="mobile-nav-link block py-1 hover:text-brand-primary font-medium">• Bảng hiệu hộp đèn</a>
          <a href="#cat-led" class="mobile-nav-link block py-1 hover:text-brand-primary font-medium">• Bảng hiệu đèn LED & Điện tử</a>
          <a href="#cat-mat-dung" class="mobile-nav-link block py-1 hover:text-brand-primary font-medium">• Mặt dựng & Nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1 hover:text-brand-primary font-medium">• Dịch vụ theo ngành nghề</a>
        </div>
      </div>

      <a href="#du-an-da-lam" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-slate-100">DỰ ÁN ĐÃ LÀM</a>
      <a href="#bang-gia" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-slate-100">BẢNG GIÁ</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-slate-100">TIN TỨC</a>
      <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-semibold text-slate-700 hover:bg-slate-100">LIÊN HỆ</a>
    </div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
      <p class="font-bold text-slate-800">QUẢNG CÁO NGỌC LÝ</p>
      <p><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i> Lô 12 Đường Hải Phòng, Hải Châu, Đà Nẵng</p>
      <p><i class="fa-solid fa-phone text-brand-primary mr-1"></i> Hotline: 0905.958.989</p>
    </div>
  </aside>

  <!-- ===================================================================== -->
  <!-- 2. BANNER SLIDER TỰ TRƯỢT 3 GIÂY (2 ẢNH KÍCH THƯỚC BẰNG NHAU)          -->
  <!-- Máy tính: 1920 x 1000 px | Điện thoại: 300 x 250 px                    -->
  <!-- Chữ nổi bật, cách xa viền banner, không thiếu chữ trên mọi màn hình    -->
  <!-- ===================================================================== -->
  <section id="trang-chu" class="w-full pt-2 sm:pt-3 pb-4">
    <div class="flatsome-container">
      <div id="heroSlider" class="hero-slider-box rounded-xl sm:rounded-2xl shadow-lg bg-brand-navy select-none">

        <!-- SLIDE 1 -->
        <div class="hero-slide active">
          <!-- Ảnh nền mờ tạo chiều sâu -->
          <img
            src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1600"
            onerror="handleDriveError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'Banner 1')"
            alt="Thi công bảng hiệu chữ nổi chuyên nghiệp Đà Nẵng"
            class="absolute inset-0 w-full h-full object-cover object-center opacity-30 scale-105"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#0f172a]/95 via-[#1e293b]/85 to-[#7f1d1d]/80"></div>

          <!-- Vùng nội dung an toàn cách xa viền banner trên cả mobile (300x250) và desktop (1920x1000) -->
          <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 md:px-20 lg:px-28 xl:px-36">
            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-10 items-center">
              <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-5">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400">
                  QUẢNG CÁO &amp; NỘI NGOẠI THẤT NGỌC LÝ • ĐÀ NẴNG
                </p>
                <h1 class="text-[16px] leading-snug sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white md:leading-tight drop-shadow">
                  THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                </h1>
                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-200 leading-relaxed max-w-2xl">
                  Chuyên Chữ nổi Mica, Inox vàng gương 304, Hộp đèn hút nổi, Mặt dựng Alu &amp; Đèn LED ma trận sắc nét, bền đẹp theo thời gian.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-[11px] sm:text-xs md:text-sm shadow-md transition">
                    <span>NHẬN BÁO GIÁ NGAY</span>
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a href="#dich-vu-bang-hieu" class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg border border-white/60 text-white hover:bg-white hover:text-brand-navy font-semibold text-[11px] sm:text-xs md:text-sm transition">
                    XEM DỊCH VỤ
                  </a>
                </div>
              </div>

              <!-- Khung hình ảnh minh họa nổi bật trên máy tính (nằm gọn trong banner) -->
              <div class="hidden md:grid md:col-span-5 grid-cols-2 gap-3 lg:gap-4">
                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-square bg-slate-900">
                  <img
                    src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w600"
                    onerror="handleDriveError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'Inox 304')"
                    alt="Chữ nổi inox vàng đồng 304"
                    class="w-full h-full object-cover"
                  />
                </div>
                <div class="rounded-xl overflow-hidden border-2 border-amber-400/40 shadow-2xl aspect-square bg-slate-900 mt-6">
                  <img
                    src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w600"
                    onerror="handleDriveError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'Mặt dựng Alu')"
                    alt="Thi công mặt dựng Alu"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- SLIDE 2 -->
        <div class="hero-slide">
          <img
            src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w1600"
            onerror="handleDriveError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'Banner 2')"
            alt="Trang trí nội ngoại thất & thi công trọn gói Đà Nẵng"
            class="absolute inset-0 w-full h-full object-cover object-center opacity-30 scale-105"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-[#450a0a]/95 via-[#7f1d1d]/85 to-[#0f172a]/85"></div>

          <!-- Vùng nội dung an toàn cách xa viền banner -->
          <div class="relative z-10 w-full h-full flex items-center px-8 py-6 sm:px-14 md:px-20 lg:px-28 xl:px-36">
            <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-10 items-center">
              <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-5">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                  THIẾT KẾ &amp; THI CÔNG TRỌN GÓI TẠI ĐÀ NẴNG
                </p>
                <h2 class="text-[16px] leading-snug sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white md:leading-tight drop-shadow">
                  TRANG TRÍ NỘI NGOẠI THẤT &amp; ĐÈN LED ĐẲNG CẤP
                </h2>
                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-2xl">
                  Vách ngăn CNC, Tranh dán tường 3D, Backdrop lễ tân, Đèn Neon Sign &amp; Màn hình LED quảng cáo. Khảo sát tận nơi, báo giá minh bạch.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#du-an-da-lam" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-[11px] sm:text-xs md:text-sm shadow-md transition">
                    <span>XEM DỰ ÁN THỰC TẾ</span>
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a href="#bang-gia" class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg border border-white/60 text-white hover:bg-white hover:text-brand-navy font-semibold text-[11px] sm:text-xs md:text-sm transition">
                    BẢNG GIÁ 2026
                  </a>
                </div>
              </div>

              <div class="hidden md:grid md:col-span-5 grid-cols-2 gap-3 lg:gap-4">
                <div class="rounded-xl overflow-hidden border-2 border-amber-400/40 shadow-2xl aspect-square bg-slate-900">
                  <img
                    src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w600"
                    onerror="handleDriveError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'Neon Sign')"
                    alt="Thi công đèn Neon Sign LED"
                    class="w-full h-full object-cover"
                  />
                </div>
                <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-square bg-slate-900 mt-6">
                  <img
                    src="https://drive.google.com/thumbnail?id=1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u&sz=w600"
                    onerror="handleDriveError(this, '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u', 'Vách CNC')"
                    alt="Vách ngăn CNC"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều hướng Slide (nhỏ gọn, sát mép ngoài vùng chữ) -->
        <button
          id="prevSlideBtn"
          type="button"
          aria-label="Banner trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          id="nextSlideBtn"
          type="button"
          aria-label="Banner tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-primary text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>

        <!-- Dấu chấm chỉ báo slide -->
        <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" data-slide="0" aria-label="Slide 1" class="hero-dot w-6 h-1.5 rounded-full bg-amber-400 transition-all"></button>
          <button type="button" data-slide="1" aria-label="Slide 2" class="hero-dot w-2.5 h-1.5 rounded-full bg-white/50 hover:bg-white transition-all"></button>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- 3. DANH MỤC NHANH TRANG CHỦ (Chữ nhỏ gọn, không xuống dòng tên mục)   -->
  <!-- ===================================================================== -->
  <section class="w-full py-2 sm:py-3">
    <div class="flatsome-container">
      <div class="bg-slate-50 border border-slate-200 rounded-xl p-2.5 sm:p-3">
        <div class="flex flex-wrap items-center justify-start md:justify-center gap-1.5 sm:gap-2">
          <a href="#cat-chu-noi" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 hover:border-brand-primary hover:text-brand-primary text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">
            Bảng hiệu chữ nổi
          </a>
          <a href="#cat-hop-den" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 hover:border-brand-primary hover:text-brand-primary text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">
            Bảng hiệu hộp đèn
          </a>
          <a href="#cat-led" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 hover:border-brand-primary hover:text-brand-primary text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">
            Đèn LED &amp; Điện tử
          </a>
          <a href="#cat-mat-dung" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 hover:border-brand-primary hover:text-brand-primary text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">
            Mặt dựng &amp; Nội ngoại thất
          </a>
          <a href="#cat-nganh-nghe" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 hover:border-brand-primary hover:text-brand-primary text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">
            Dịch vụ theo ngành nghề
          </a>
          <a href="#du-an-da-lam" class="px-2.5 sm:px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 hover:border-brand-primary hover:text-brand-primary text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">
            Dự án đã làm
          </a>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================================================================== -->
  <!-- 4. KHU VỰC DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME 2 CỘT MOBILE / 4 CỘT PC) -->
  <!-- ===================================================================== -->
  <main id="dich-vu-bang-hieu" class="w-full py-4 sm:py-6 space-y-8 sm:space-y-10">
    <!-- Container được render tự động từ dữ liệu sản phẩm chuẩn Flatsome -->
    <div id="productCategoriesRoot" class="flatsome-container space-y-8 sm:space-y-10"></div>

    <!-- =================================================================== -->
    <!-- 5. DỰ ÁN ĐÃ LÀM                                                     -->
    <!-- =================================================================== -->
    <section id="du-an-da-lam" class="w-full pt-2">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy tracking-tight">
            DỰ ÁN ĐÃ LÀM
          </h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">
            Tư vấn thi công &rarr;
          </a>
        </div>
        <div id="projectsGrid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- 6. BẢNG GIÁ THAM KHẢO (DỄ TÁI TẠO TRONG UX BUILDER FLATSOME)        -->
    <!-- =================================================================== -->
    <section id="bang-gia" class="w-full bg-slate-50 py-8 sm:py-10 border-y border-slate-200">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy tracking-tight">
            BẢNG GIÁ THI CÔNG THAM KHẢO
          </h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">
            Nhận báo giá chi tiết &rarr;
          </a>
        </div>

        <div class="overflow-x-auto bg-white rounded-xl border border-slate-200 shadow-sm">
          <table class="w-full text-left border-collapse min-w-[560px]">
            <thead>
              <tr class="bg-brand-navy text-white text-xs uppercase">
                <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
                <th class="py-3 px-4 font-semibold">Quy cách / Vật liệu</th>
                <th class="py-3 px-4 font-semibold">Đơn vị</th>
                <th class="py-3 px-4 font-semibold text-right">Đơn giá tham khảo</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-900">Chữ nổi Mica viền Inox vàng gương</td>
                <td class="py-3 px-4">Mica Đài Loan 3mm, viền Inox 304, LED Hàn Quốc</td>
                <td class="py-3 px-4">m²</td>
                <td class="py-3 px-4 text-right font-bold text-brand-primary">1.850.000đ - 2.600.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-900">Chữ nổi Inox vàng đồng 304</td>
                <td class="py-3 px-4">Inox 304 dày 1mm, uốn nổi 3D, có/không LED hắt chân</td>
                <td class="py-3 px-4">m²</td>
                <td class="py-3 px-4 text-right font-bold text-brand-primary">2.800.000đ - 3.900.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-900">Ốp mặt dựng Alu (Aluminium)</td>
                <td class="py-3 px-4">Tấm Alu Alcorest/Trieuchen 3mm, khung sắt kẽm chống rỉ</td>
                <td class="py-3 px-4">m²</td>
                <td class="py-3 px-4 text-right font-bold text-brand-primary">580.000đ - 850.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-900">Hộp đèn in bạt Hiflex / Bạt 3M</td>
                <td class="py-3 px-4">Khung sắt hộp 25x25, viền nhôm V, đèn LED chiếu sáng</td>
                <td class="py-3 px-4">m²</td>
                <td class="py-3 px-4 text-right font-bold text-brand-primary">480.000đ - 1.250.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-900">Hộp đèn hút nổi Mica 40x60cm</td>
                <td class="py-3 px-4">Mica hút nổi 2 mặt, khung nhôm định hình, in UV</td>
                <td class="py-3 px-4">Cái</td>
                <td class="py-3 px-4 text-right font-bold text-brand-primary">1.150.000đ - 1.450.000đ</td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-900">Biển LED ma trận / Màn hình LED</td>
                <td class="py-3 px-4">Module P10 / P3 / P4 chính hãng, đổi nội dung qua Wifi</td>
                <td class="py-3 px-4">m²</td>
                <td class="py-3 px-4 text-right font-bold text-brand-primary">5.500.000đ - 14.500.000đ</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="mt-2.5 text-[11px] sm:text-xs text-slate-500 italic">
          * Lưu ý: Đơn giá có thể thay đổi tùy thuộc kích thước thực tế, vị trí lắp đặt và vật tư theo yêu cầu. Liên hệ 0905.958.989 để được khảo sát miễn phí tại Đà Nẵng.
        </p>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- 7. GIỚI THIỆU CÔNG TY NGỌC LÝ                                       -->
    <!-- =================================================================== -->
    <section id="gioi-thieu" class="w-full py-2">
      <div class="flatsome-container">
        <div class="bg-white border border-slate-200 rounded-2xl p-5 sm:p-8 grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3.5">
            <span class="text-xs font-bold uppercase tracking-wider text-brand-primary">VỀ CHÚNG TÔI</span>
            <h2 class="text-lg sm:text-2xl font-extrabold text-brand-navy leading-snug">
              CÔNG TY TNHH MTV QUẢNG CÁO VÀ TRANG TRÍ NỘI NGOẠI THẤT NGỌC LÝ
            </h2>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              Với bề dày kinh nghiệm hoạt động trong lĩnh vực quảng cáo và trang trí nội ngoại thất tại TP. Đà Nẵng, <strong>Quảng Cáo Ngọc Lý (ngoclyquangcao.com)</strong> tự hào là đối tác tin cậy của hàng nghìn doanh nghiệp, spa, nhà hàng, quán cafe, showroom và văn phòng trên toàn khu vực Miền Trung.
            </p>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              Chúng tôi sở hữu xưởng gia công trực tiếp với máy cắt CNC, Laser Fiber, máy hút nổi Mica hiện đại cùng đội ngũ thợ lành nghề, cam kết sản phẩm sắc nét, đúng tiến độ và chế độ bảo hành dài hạn.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-2">
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
                <p class="text-lg sm:text-xl font-extrabold text-brand-primary">25+</p>
                <p class="text-[11px] sm:text-xs text-slate-600">Năm kinh nghiệm</p>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
                <p class="text-lg sm:text-xl font-extrabold text-brand-primary">1.500+</p>
                <p class="text-[11px] sm:text-xs text-slate-600">Công trình bàn giao</p>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 col-span-2 sm:col-span-1">
                <p class="text-lg sm:text-xl font-extrabold text-brand-primary">100%</p>
                <p class="text-[11px] sm:text-xs text-slate-600">Gia công trực tiếp</p>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5 grid grid-cols-2 gap-3">
            <img
              src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w600"
              onerror="handleDriveError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'Công trình Ngọc Lý')"
              alt="Thi công mặt dựng Alu Đà Nẵng"
              class="w-full aspect-square object-cover rounded-xl border border-slate-200"
            />
            <img
              src="https://drive.google.com/thumbnail?id=1yrluJrYy9eBha9EyjVqXCHSfitifufGi&sz=w600"
              onerror="handleDriveError(this, '1yrluJrYy9eBha9EyjVqXCHSfitifufGi', 'Bảng hiệu Spa')"
              alt="Thi công bảng hiệu Spa cao cấp"
              class="w-full aspect-square object-cover rounded-xl border border-slate-200"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- 8. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & KIẾN THỨC)            -->
    <!-- =================================================================== -->
    <section id="tin-tuc" class="w-full pt-2">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy tracking-tight">
            TIN TỨC &amp; BÀI VIẾT MỚI
          </h2>
          <span class="text-[11px] sm:text-xs font-medium text-slate-500 whitespace-nowrap">Kinh nghiệm làm bảng hiệu</span>
        </div>

        <div id="newsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- 9. FORM YÊU CẦU BÁO GIÁ + FANPAGE FACEBOOK + BẢN ĐỒ GOOGLE MAPS     -->
    <!-- =================================================================== -->
    <section id="lien-he" class="w-full bg-slate-50 py-8 sm:py-10 border-t border-slate-200">
      <div class="flatsome-container space-y-6 sm:space-y-8">

        <!-- Hàng 1: Form Yêu Cầu & Báo Giá + Fanpage Facebook -->
        <div id="form-bao-gia" class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-stretch">
          <!-- Form Yêu Cầu Báo Giá -->
          <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl p-5 sm:p-6 shadow-sm flex flex-col justify-between">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold uppercase text-brand-navy pb-2 mb-4 border-b-2 border-brand-primary inline-block">
                FORM YÊU CẦU &amp; BÁO GIÁ NHANH
              </h2>
              <p class="text-xs sm:text-sm text-slate-600 mb-4">
                Để lại thông tin hạng mục cần thi công, đội ngũ kỹ thuật Ngọc Lý sẽ gọi điện tư vấn và gửi báo giá chi tiết trong vòng 15 phút.
              </p>

              <form id="quoteForm" class="space-y-3.5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                  </div>
                  <div>
                    <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                    <input id="qPhone" type="tel" required placeholder="Ví dụ: 0905.xxx.xxx" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu / Dịch vụ</label>
                    <select id="qService" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                      <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                      <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                      <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED</option>
                      <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                      <option value="Bảng hiệu trọn gói theo ngành nghề">Bảng hiệu trọn gói theo ngành nghề</option>
                    </select>
                  </div>
                  <div>
                    <label for="qAddress" class="block text-xs font-semibold text-slate-700 mb-1">Khu vực thi công</label>
                    <input id="qAddress" type="text" placeholder="Quận/Huyện tại Đà Nẵng hoặc tỉnh khác" class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                  </div>
                </div>

                <div>
                  <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến &amp; Yêu cầu chi tiết</label>
                  <textarea id="qNote" rows="3" placeholder="Ví dụ: Bảng hiệu ngang 4m x cao 1.2m, ốp Alu chữ nổi Mica có đèn LED..." class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                </div>

                <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs sm:text-sm shadow transition">
                  <i class="fa-solid fa-paper-plane mr-1.5"></i> GỬI YÊU CẦU BÁO GIÁ
                </button>
              </form>
            </div>
          </div>

          <!-- Fanpage Facebook Chính Thức Ngoài Trang Chủ -->
          <div class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl p-5 sm:p-6 shadow-sm flex flex-col">
            <div class="flex items-center justify-between mb-3">
              <h2 class="text-base sm:text-lg font-extrabold uppercase text-brand-navy pb-2 border-b-2 border-brand-primary inline-block">
                FANPAGE FACEBOOK
              </h2>
              <a href="https://www.facebook.com/thicongnoingoaithatdn/" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-blue-600 hover:underline">
                Mở Facebook &rarr;
              </a>
            </div>

            <!-- Thẻ giới thiệu nhanh Fanpage -->
            <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200 mb-3">
              <img
                src="https://drive.google.com/thumbnail?id=1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe&sz=w200"
                onerror="handleDriveError(this, '1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe', 'NL')"
                alt="Fanpage Quảng Cáo Ngọc Lý"
                class="w-11 h-11 rounded-lg object-contain bg-white border border-slate-200 p-1 shrink-0"
              />
              <div class="min-w-0 flex-1">
                <p class="text-xs sm:text-sm font-bold text-slate-900 truncate">Quảng Cáo &amp; Nội Ngoại Thất Ngọc Lý</p>
                <p class="text-[11px] text-slate-500 truncate">facebook.com/thicongnoingoaithatdn</p>
              </div>
              <a href="https://www.facebook.com/thicongnoingoaithatdn/" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-[11px] font-bold whitespace-nowrap transition">
                <i class="fa-brands fa-facebook-f mr-1"></i> Theo dõi
              </a>
            </div>

            <!-- Khung nhúng Facebook Page Plugin chuẩn -->
            <div class="flex-1 w-full min-h-[290px] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
              <iframe
                title="Fanpage Facebook Quảng Cáo Ngọc Lý Đà Nẵng"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fthicongnoingoaithatdn%2F&tabs=timeline&width=500&height=320&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                class="w-full h-[320px] border-0"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>
          </div>
        </div>

        <!-- Hàng 2: Bản đồ Google Maps ngoài trang chủ -->
        <div class="bg-white border border-slate-200 rounded-2xl p-4 sm:p-6 shadow-sm">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold uppercase text-brand-navy">
                BẢN ĐỒ CHỈ ĐƯỜNG GOOGLE MAPS
              </h2>
              <p class="text-xs sm:text-sm text-slate-600 mt-0.5">
                <i class="fa-solid fa-location-dot text-brand-primary mr-1"></i>
                Địa chỉ: <strong>Lô 12 Đường Hải Phòng, Phường Hải Châu, TP Đà Nẵng</strong> — Hotline: <strong>0905.958.989</strong>
              </p>
            </div>
            <a
              href="https://www.google.com/maps/search/?api=1&query=C%C3%94NG+TY+QU%E1%BA%A2NG+C%C3%81O+%26+N%E1%BB%98I+TH%E1%BA%A4T+NG%E1%BB%8CC+L%C3%9D+L%C3%B4+12+H%E1%BA%A3i+Ph%C3%B2ng+H%E1%BA%A3i+Ch%C3%A2u+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-lg bg-brand-navy hover:bg-slate-800 text-white text-xs font-semibold whitespace-nowrap transition"
            >
              <i class="fa-solid fa-diamond-turn-right"></i> Mở Google Maps
            </a>
          </div>
          <div class="w-full h-[280px] sm:h-[360px] rounded-xl overflow-hidden border border-slate-200">
            <iframe
              title="Bản đồ Công ty Quảng Cáo và Trang Trí Nội Ngoại Thất Ngọc Lý Đà Nẵng"
              src="https://maps.google.com/maps?q=C%C3%94NG%20TY%20QU%E1%BA%A2NG%20C%C3%81O%20%26%20N%E1%BB%98I%20TH%E1%BA%A4T%20NG%E1%BB%8CC%20L%C3%9D%2C%20L%C3%B4%2012%20H%E1%BA%A3i%20Ph%C3%B2ng%2C%20H%E1%BA%A3i%20Ch%C3%A2u%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ===================================================================== -->
  <!-- 10. FOOTER CHUẨN FLATSOME                                             -->
  <!-- ===================================================================== -->
  <footer class="w-full bg-brand-navy text-slate-300 pt-10 pb-6 border-t-4 border-brand-primary">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-slate-700/80 text-xs sm:text-sm">
        <!-- Cột 1: Thông tin doanh nghiệp -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe&sz=w300"
              onerror="handleDriveError(this, '1npTsU6H9WlceO81JJLdj8bQzcgDqDLIe', 'NGỌC LÝ')"
              alt="Logo Ngọc Lý"
              class="h-9 w-auto object-contain bg-white rounded p-1"
            />
            <span class="font-extrabold text-white text-sm uppercase">ngoclyquangcao.com</span>
          </div>
          <p class="font-bold text-white leading-snug">
            CÔNG TY TNHH MTV QUẢNG CÁO VÀ TRANG TRÍ NỘI NGOẠI THẤT NGỌC LÝ
          </p>
          <ul class="space-y-2 text-xs text-slate-300">
            <li><i class="fa-solid fa-location-dot text-amber-400 mr-2"></i>Lô 12 Đường Hải Phòng, Phường Hải Châu, TP Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-amber-400 mr-2"></i>Hotline / Zalo: <a href="tel:0905958989" class="text-white font-bold hover:text-amber-400">0905.958.989</a></li>
            <li><i class="fa-solid fa-globe text-amber-400 mr-2"></i>Website: ngoclyquangcao.com</li>
            <li><i class="fa-brands fa-facebook text-amber-400 mr-2"></i>Fanpage: <a href="https://www.facebook.com/thicongnoingoaithatdn/" target="_blank" rel="noopener noreferrer" class="hover:text-amber-400 underline">thicongnoingoaithatdn</a></li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h3 class="text-xs font-extrabold uppercase text-white tracking-wider mb-3 pb-1.5 border-b border-slate-700 inline-block">
            LOẠI BẢNG HIỆU
          </h3>
          <ul class="space-y-2 text-xs">
            <li><a href="#cat-chu-noi" class="hover:text-amber-400 transition">Bảng hiệu chữ nổi Mica, Inox, Alu, Tôn</a></li>
            <li><a href="#cat-hop-den" class="hover:text-amber-400 transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
            <li><a href="#cat-led" class="hover:text-amber-400 transition">Bảng hiệu LED ma trận, Neon Sign, Màn hình LED</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-amber-400 transition">Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-amber-400 transition">Thi công bảng hiệu theo ngành nghề</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục nhanh -->
        <div>
          <h3 class="text-xs font-extrabold uppercase text-white tracking-wider mb-3 pb-1.5 border-b border-slate-700 inline-block">
            LIÊN KẾT NHANH
          </h3>
          <ul class="space-y-2 text-xs">
            <li><a href="#trang-chu" class="hover:text-amber-400 transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu công ty</a></li>
            <li><a href="#du-an-da-lam" class="hover:text-amber-400 transition">Dự án đã thi công</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá thi công tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức &amp; Kiến thức quảng cáo</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-400 transition">Gửi yêu cầu báo giá</a></li>
          </ul>
        </div>

        <!-- Cột 4: Giờ làm việc & Cam kết -->
        <div>
          <h3 class="text-xs font-extrabold uppercase text-white tracking-wider mb-3 pb-1.5 border-b border-slate-700 inline-block">
            THỜI GIAN LÀM VIỆC
          </h3>
          <ul class="space-y-2 text-xs">
            <li>Thứ 2 - Thứ 7: 07:30 - 17:30</li>
            <li>Chủ nhật: Hỗ trợ tư vấn &amp; khảo sát theo lịch hẹn</li>
            <li class="pt-1 text-slate-400">Hỗ trợ khảo sát, đo đạc và lên thiết kế 3D nhanh chóng tại tất cả các quận huyện TP. Đà Nẵng.</li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-slate-400">
        <p>© 2026 CÔNG TY TNHH MTV QUẢNG CÁO VÀ TRANG TRÍ NỘI NGOẠI THẤT NGỌC LÝ. All rights reserved.</p>
        <p>Thiết kế chuẩn giao diện Flatsome • ngoclyquangcao.com</p>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- 11. CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO - FACEBOOK - HOTLINE                -->
  <!-- Tương thích hoàn hảo trên máy tính và điện thoại, không tràn viền     -->
  <!-- ===================================================================== -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0905958989"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0905.958.989"
      class="group flex items-center gap-2 rounded-full bg-[#0068ff] hover:bg-[#0055d4] text-white shadow-lg p-1.5 sm:pr-3.5 transition active:scale-95"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#0068ff] font-extrabold text-[11px] flex items-center justify-center shrink-0">
        Zalo
      </span>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/thicongnoingoaithatdn/"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Quảng Cáo Ngọc Lý"
      class="group flex items-center gap-2 rounded-full bg-[#1877f2] hover:bg-[#145dbf] text-white shadow-lg p-1.5 sm:pr-3.5 transition active:scale-95"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-[#1877f2] text-base flex items-center justify-center shrink-0">
        <i class="fa-brands fa-facebook-f"></i>
      </span>
      <span class="hidden md:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0905958989"
      aria-label="Gọi Hotline 0905.958.989"
      class="relative hotline-pulse group flex items-center gap-2 rounded-full bg-brand-primary hover:bg-brand-dark text-white shadow-xl p-1.5 sm:pr-4 transition active:scale-95"
    >
      <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-white text-brand-primary text-sm sm:text-base flex items-center justify-center shrink-0">
        <i class="fa-solid fa-phone-volume"></i>
      </span>
      <span class="hidden md:inline text-xs font-extrabold whitespace-nowrap">0905.958.989</span>
    </a>
  </div>

  <!-- ===================================================================== -->
  <!-- 12. GIỎ HÀNG SLIDE-OVER (CHUẨN FLATSOME)                              -->
  <!-- ===================================================================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92%] bg-white z-50 shadow-2xl translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-navy text-white">
      <h3 class="text-sm font-bold uppercase flex items-center gap-2">
        <i class="fa-solid fa-bag-shopping text-amber-400"></i> Giỏ hàng báo giá
      </h3>
      <button id="closeCartBtn" type="button" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-600">Tạm tính:</span>
        <span id="cartTotalPrice" class="font-extrabold text-brand-primary text-base">0đ</span>
      </div>
      <button
        id="checkoutQuoteBtn"
        type="button"
        class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs sm:text-sm transition"
      >
        GỬI YÊU CẦU BÁO GIÁ GIỎ HÀNG
      </button>
    </div>
  </aside>

  <!-- ===================================================================== -->
  <!-- 13. MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT & HỘP THÔNG BÁO            -->
  <!-- ===================================================================== -->
  <div id="detailModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button id="closeDetailModal" type="button" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white flex items-center justify-center transition">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detailModalContent" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- Hộp thông báo Toast thay thế hoàn toàn alert() -->
  <div id="toastBox" class="fixed top-4 left-1/2 -translate-x-1/2 z-[60] hidden max-w-[92%] sm:max-w-md bg-brand-navy text-white px-4 py-3 rounded-xl shadow-2xl border-l-4 border-amber-400 text-xs sm:text-sm font-medium"></div>

  <!-- ===================================================================== -->
  <!-- 14. JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC WEBSITE                            -->
  <!-- ===================================================================== -->
  <script>
    /**
     * Tạo URL ảnh trực tiếp từ Google Drive File ID (ưu tiên thumbnail độ phân giải cao)
     */
    function driveImgUrl(id, size = 800) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
    }

    /**
     * Xử lý fallback nhiều tầng khi ảnh Google Drive gặp sự cố tải
     */
    function handleDriveError(imgEl, fileId, labelText) {
      if (!imgEl.dataset.fallbackStep) {
        imgEl.dataset.fallbackStep = '1';
        imgEl.src = `https://lh3.googleusercontent.com/d/${fileId}`;
      } else if (imgEl.dataset.fallbackStep === '1') {
        imgEl.dataset.fallbackStep = '2';
        imgEl.src = `https://placehold.co/600x600/f1f5f9/1e293b?text=${encodeURIComponent(labelText || 'Ngoc Ly')}`;
      }
    }

    /**
     * Định dạng tiền tệ VNĐ
     */
    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + 'đ';
    }

    /**
     * Hiển thị hộp thông báo Toast thân thiện
     */
    let toastTimer = null;
    function showToast(message) {
      const box = document.getElementById('toastBox');
      box.textContent = message;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3200);
    }

    /**
     * Danh sách danh mục và sản phẩm chính xác theo yêu cầu thực tế của Quảng Cáo Ngọc Lý
     */
    const productCategories = [
      {
        id: 'cat-chu-noi',
        title: 'Bảng hiệu chữ nổi',
        items: [
          {
            id: 'sp-1',
            subCategory: 'Chữ nổi Mica',
            name: 'Chữ nổi mica vàng, viền inox vàng gương',
            driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
            oldPrice: 2400000,
            price: 1950000,
            discount: 19,
            unit: '/m²',
            desc: 'Gia công chữ nổi mặt mica vàng Đài Loan cao cấp kết hợp viền inox vàng gương 304 sang trọng, có thể lắp đèn LED sáng mặt hoặc không đèn theo nhu cầu.'
          },
          {
            id: 'sp-2',
            subCategory: 'Chữ nổi Inox',
            name: 'Chữ nổi inox vàng đồng 304',
            driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
            oldPrice: 3600000,
            price: 2950000,
            discount: 18,
            unit: '/m²',
            desc: 'Chữ nổi inox 304 vàng đồng, trắng xước, vàng gương chống rỉ sét tuyệt đối ngoài trời, cắt laser sắc nét, độ bền trên 10 năm.'
          },
          {
            id: 'sp-3',
            subCategory: 'Chữ nổi Tôn',
            name: 'Chữ Tôn Sơn Tĩnh Điện',
            driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
            oldPrice: 2200000,
            price: 1850000,
            discount: 16,
            unit: '/m²',
            desc: 'Chữ nổi tôn sơn tĩnh điện bền màu, chịu gió bão cực tốt, chuyên dùng cho bảng hiệu kích thước lớn, tòa nhà, nhà xưởng, showroom.'
          },
          {
            id: 'sp-4',
            subCategory: 'Chữ nổi Alu',
            name: 'Chữ nổi Alu',
            driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
            oldPrice: 1450000,
            price: 1200000,
            discount: 17,
            unit: '/m²',
            desc: 'Chữ nổi Alu trọng lượng nhẹ, đa dạng màu sắc (gương vàng, đen bóng, đỏ, xanh...), chi phí tối ưu cho mọi mặt tiền kinh doanh.'
          }
        ]
      },
      {
        id: 'cat-hop-den',
        title: 'Bảng hiệu hộp đèn',
        items: [
          {
            id: 'sp-5',
            subCategory: 'Hộp đèn bạt Hiflex / 3M',
            name: 'Hộp đèn in bạt Hiflex',
            driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
            oldPrice: 750000,
            price: 590000,
            discount: 21,
            unit: '/m²',
            desc: 'Hộp đèn in bạt Hiflex hoặc bạt 3M xuyên sáng cao cấp, khung sắt mạ kẽm chắc chắn, viền nhôm V thẩm mỹ, sáng rõ vào ban đêm.'
          },
          {
            id: 'sp-6',
            subCategory: 'Hộp đèn Mica hút nổi',
            name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
            driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
            oldPrice: 1450000,
            price: 1190000,
            discount: 18,
            unit: '/cái',
            desc: 'Hộp đèn mica hút nổi 2 mặt (hình chữ nhật 40x60cm, tròn, vuông, elip), khung nhôm định hình sơn tĩnh điện, in UV trực tiếp siêu bền màu.'
          },
          {
            id: 'sp-7',
            subCategory: 'Hộp đèn siêu mỏng',
            name: 'Hộp đèn siêu mỏng',
            driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
            oldPrice: 1650000,
            price: 1350000,
            discount: 18,
            unit: '/bộ',
            desc: 'Hộp đèn siêu mỏng (tranh điện) thiết kế tinh tế dày chỉ 1.5–2.5cm, dễ dàng thay thế nội dung poster cho nhà hàng, spa, trung tâm thương mại.'
          },
          {
            id: 'sp-8',
            subCategory: 'Hộp đèn LED vẫy',
            name: 'Hộp Đèn LED Vẫy',
            driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
            oldPrice: 1900000,
            price: 1550000,
            discount: 18,
            unit: '/bộ',
            desc: 'Hộp đèn LED vẫy 2 mặt hiệu ứng nhấp nháy thu hút người đi đường từ xa, tiết kiệm điện năng, chống nước tốt.'
          }
        ]
      },
      {
        id: 'cat-led',
        title: 'Bảng hiệu đèn LED & Điện tử',
        items: [
          {
            id: 'sp-9',
            subCategory: 'LED ma trận',
            name: 'Biển LED ma trận',
            driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
            oldPrice: 6800000,
            price: 5600000,
            discount: 18,
            unit: '/m²',
            desc: 'Bảng hiệu LED ma trận chạy chữ 1 màu, 3 màu hoặc Full Color, điều khiển đổi nội dung quảng cáo dễ dàng qua điện thoại Wifi.'
          },
          {
            id: 'sp-10',
            subCategory: 'Đèn LED Neon Sign',
            name: 'Thi công đèn Neon Sign LED',
            driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
            oldPrice: 1800000,
            price: 1450000,
            discount: 19,
            unit: '/bộ',
            desc: 'Uốn chữ nghệ thuật đèn LED Neon Sign silicon dẻo an toàn, ánh sáng rực rỡ, tạo điểm nhấn check-in cực đẹp cho quán cafe, bar, shop thời trang.'
          },
          {
            id: 'sp-11',
            subCategory: 'Màn hình LED',
            name: 'Màn hình LED quảng cáo',
            driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
            oldPrice: 16500000,
            price: 13900000,
            discount: 16,
            unit: '/m²',
            desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời độ phân giải cao, trình chiếu video sống động, bảo hành uy tín tận nơi.'
          }
        ]
      },
      {
        id: 'cat-mat-dung',
        title: 'Mặt dựng & Trang trí nội ngoại thất',
        items: [
          {
            id: 'sp-12',
            subCategory: 'Ốp mặt dựng Alu',
            name: 'Thi công tấm Alu',
            driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
            oldPrice: 780000,
            price: 620000,
            discount: 21,
            unit: '/m²',
            desc: 'Ốp mặt dựng Aluminium (Alu) ngoài trời và trong nhà giúp làm mới mặt tiền sang trọng, cách nhiệt tốt, kết hợp hoàn hảo với chữ nổi phát sáng.'
          },
          {
            id: 'sp-13',
            subCategory: 'Cắt khắc CNC / Laser',
            name: 'Vách ngăn CNC',
            driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
            oldPrice: 1550000,
            price: 1280000,
            discount: 17,
            unit: '/m²',
            desc: 'Gia công vách ngăn CNC hoa văn tinh xảo trên gỗ MDF, nhựa Pima, Alu hoặc kim loại cho phòng khách, spa, nhà hàng và văn phòng.'
          },
          {
            id: 'sp-14',
            subCategory: 'Tranh dán tường & Decal kính',
            name: 'Tranh Dán Tường 3D',
            driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
            oldPrice: 450000,
            price: 350000,
            discount: 22,
            unit: '/m²',
            desc: 'In ấn và thi công tranh dán tường 3D sắc nét, decal dán kính văn phòng cắt logo, dán mờ chống nắng chuyên nghiệp.'
          }
        ]
      },
      {
        id: 'cat-nganh-nghe',
        title: 'Dịch vụ theo ngành nghề',
        items: [
          {
            id: 'sp-15',
            subCategory: 'Spa / Thẩm mỹ viện',
            name: 'Bảng Quảng Cáo Spa',
            driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
            oldPrice: 8500000,
            price: 6900000,
            discount: 19,
            unit: '/trọn gói',
            desc: 'Thiết kế và thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện chuẩn sang trọng, tôn vinh thương hiệu làm đẹp đẳng cấp.'
          },
          {
            id: 'sp-16',
            subCategory: 'Cafe / Trà sữa / Nhà hàng',
            name: 'Bảng hiệu Quán Cafe',
            driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
            oldPrice: 7200000,
            price: 5800000,
            discount: 19,
            unit: '/trọn gói',
            desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng phong cách hiện đại, vintage hoặc tối giản kết hợp đèn LED ấm áp thu hút khách hàng.'
          },
          {
            id: 'sp-17',
            subCategory: 'Shop thời trang / Showroom',
            name: 'Bảng hiệu Shop thời trang',
            driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
            oldPrice: 7900000,
            price: 6500000,
            discount: 18,
            unit: '/trọn gói',
            desc: 'Bảng hiệu Shop thời trang, Showroom trưng bày nổi bật với mặt dựng Alu/Lam sóng kết hợp chữ nổi Inox/Mica phát sáng tinh tế.'
          },
          {
            id: 'sp-18',
            subCategory: 'Công ty / Văn phòng / Nhà xưởng',
            name: 'Bảng hiệu Công ty',
            driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
            oldPrice: 4800000,
            price: 3900000,
            discount: 19,
            unit: '/trọn gói',
            desc: 'Làm bảng hiệu công ty, biển chức danh, biển phòng ban, bảng hiệu nhà xưởng chuẩn nhận diện doanh nghiệp, bền bỉ và chuyên nghiệp.'
          }
        ]
      }
    ];

    /**
     * Danh sách Dự án đã làm thực tế
     */
    const completedProjects = [
      {
        id: 'da-1',
        subCategory: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        desc: 'Hạng mục thi công trọn gói bảng hiệu mặt tiền, ốp mặt dựng Alu kết hợp hệ chữ nổi phát sáng nổi bật cho Quán sữa chua cô Tây tại Đà Nẵng.'
      },
      {
        id: 'da-2',
        subCategory: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        desc: 'Thiết kế, gia công và lắp đặt hệ thống hộp đèn quảng cáo, bảng hiệu nhận diện chuẩn thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'da-3',
        subCategory: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        desc: 'Thi công vách Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sắc nét, tạo ấn tượng chuyên nghiệp ngay từ cái nhìn đầu tiên.'
      },
      {
        id: 'da-4',
        subCategory: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        desc: 'Gia công chữ nổi nghệ thuật và đèn Neon Sign trang trí nội ngoại thất với hiệu ứng ánh sáng tinh tế, độ hoàn thiện cao.'
      }
    ];

    /**
     * Danh sách Bài viết / Tin tức trang chủ
     */
    const newsArticles = [
      {
        id: 'tt-1',
        date: '20/12/2026',
        category: 'Tư vấn bảng hiệu',
        title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho mặt tiền ngoài trời?',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        summary: 'So sánh chi tiết độ bền, khả năng phát sáng ban đêm và chi phí giữa chữ nổi Mica viền Inox và chữ Inox nguyên khối tại khí hậu Đà Nẵng.',
        content: 'Tại khu vực ven biển như Đà Nẵng, độ ẩm và hơi muối dễ làm oxy hóa các vật liệu kém chất lượng. Chữ nổi Inox 304 kết hợp mặt Mica Đài Loan xuyên sáng là lựa chọn hàng đầu vì vừa chống rỉ sét tuyệt đối vừa phát sáng nổi bật vào buổi tối. Quảng Cáo Ngọc Lý luôn tư vấn đúng vật tư giúp khách hàng tối ưu chi phí mà vẫn giữ thẩm mỹ dài lâu.'
      },
      {
        id: 'tt-2',
        date: '15/12/2026',
        category: 'Thi công mặt dựng',
        title: 'Quy trình ốp mặt dựng Alu chuẩn kỹ thuật, bền đẹp chống thấm dột',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        summary: 'Tìm hiểu quy trình dựng khung sắt mạ kẽm, phay rãnh gấp cạnh tấm Alu và đi keo silicone chuyên dụng giúp mặt tiền phẳng đẹp.',
        content: 'Để mặt dựng Alu không bị bong tróc hay cong vênh trước gió bão, khâu kết cấu khung sắt hộp mạ kẽm và kỹ thuật phay rãnh bắn keo chịu lực đóng vai trò quyết định. Đội ngũ kỹ thuật Ngọc Lý thi công cẩn trọng từng mối nối, đảm bảo bề mặt phẳng mịn và bảo hành dài hạn.'
      },
      {
        id: 'tt-3',
        date: '08/12/2026',
        category: 'Xu hướng quảng cáo',
        title: 'Hộp đèn hút nổi Mica & Đèn LED vẫy – Bí quyết hút khách cho quán Cafe, Spa',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        summary: 'Tăng gấp đôi khả năng nhận diện thương hiệu trên tuyến phố đông đúc với hộp đèn hút nổi 2 mặt gọn gàng và siêu sáng.',
        content: 'Hộp đèn hút nổi Mica kích thước 40x60cm hoặc hình tròn kết hợp đèn LED chiếu sáng bên trong giúp khách đi xe từ hai chiều dễ dàng nhìn thấy thương hiệu của bạn. Đây là giải pháp đầu tư chi phí hợp lý nhưng mang lại hiệu quả tiếp cận khách hàng trực tiếp rất cao.'
      },
      {
        id: 'tt-4',
        date: '01/12/2026',
        category: 'Nội ngoại thất',
        title: 'Trang trí vách ngăn CNC và Backdrop lễ tân nâng tầm hình ảnh doanh nghiệp',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        summary: 'Những mẫu vách ngăn CNC và Backdrop quầy lễ tân hiện đại đang được nhiều văn phòng, showroom tại Đà Nẵng lựa chọn.',
        content: 'Quầy lễ tân là bộ mặt của doanh nghiệp khi đón tiếp khách hàng và đối tác. Việc kết hợp vách ốp lam sóng/đá PVC cùng logo chữ nổi Inox hắt sáng và vách ngăn CNC tạo nên không gian làm việc sang trọng, đồng bộ nhận diện thương hiệu.'
      }
    ];

    // Tạo danh sách phẳng tất cả sản phẩm để phục vụ tìm kiếm & giỏ hàng
    const allProducts = productCategories.flatMap(cat =>
      cat.items.map(item => ({ ...item, categoryTitle: cat.title }))
    );

    // Trạng thái Giỏ hàng
    let cart = [];

    /**
     * Render các danh mục sản phẩm chuẩn Flatsome
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền hay thiếu chữ
     * - Giá & giá gốc gạch ngang chuẩn Flatsome
     * - % giảm giá ở góc trái bên trên
     * - 2 cột trên điện thoại, 4 cột trên máy tính
     */
    function renderProductCategories() {
      const root = document.getElementById('productCategoriesRoot');
      root.innerHTML = productCategories.map(cat => `
        <section id="${cat.id}" class="scroll-mt-32">
          <div class="flatsome-section-title">
            <h2 class="text-sm sm:text-base md:text-lg font-extrabold uppercase text-brand-navy tracking-tight">
              ${cat.title}
            </h2>
            <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">
              Báo giá &rarr;
            </a>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
            ${cat.items.map(item => `
              <article class="group bg-white border border-slate-200 rounded-xl overflow-hidden hover:shadow-md hover:border-slate-300 transition flex flex-col">
                <!-- Khung ảnh vuông chuẩn Flatsome + % Giảm giá ở góc trái bên trên -->
                <div class="relative aspect-square w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openProductDetail('${item.id}')">
                  <span class="absolute top-2 left-2 z-10 inline-flex items-center justify-center min-w-[38px] h-[22px] sm:min-w-[42px] sm:h-[24px] px-1.5 rounded-full bg-brand-primary text-white text-[10px] sm:text-[11px] font-bold shadow">
                    -${item.discount}%
                  </span>
                  <img
                    src="${driveImgUrl(item.driveId, 700)}"
                    onerror="handleDriveError(this, '${item.driveId}', '${item.name.replace(/'/g, '')}')"
                    alt="${item.name}"
                    loading="lazy"
                    class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                  />
                </div>

                <!-- Nội dung sản phẩm chuẩn Flatsome -->
                <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                  <div>
                    <p class="text-[10px] uppercase tracking-wide text-slate-400 font-medium mb-0.5 break-words">
                      ${item.subCategory}
                    </p>
                    <h3
                      onclick="openProductDetail('${item.id}')"
                      class="cursor-pointer text-[12px] sm:text-[13.5px] leading-snug font-medium text-slate-800 hover:text-brand-primary transition break-words whitespace-normal"
                    >
                      ${item.name}
                    </h3>
                  </div>

                  <div class="mt-2 pt-2 border-t border-slate-100 space-y-2">
                    <!-- Giá gốc gạch ngang & Giá giảm chuẩn Flatsome -->
                    <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                      <span class="text-[10.5px] sm:text-[11.5px] text-slate-400 line-through">
                        ${formatVND(item.oldPrice)}
                      </span>
                      <span class="text-[12.5px] sm:text-[14px] font-bold text-brand-primary">
                        ${formatVND(item.price)}<span class="text-[10px] font-normal text-slate-500">${item.unit}</span>
                      </span>
                    </div>

                    <button
                      type="button"
                      onclick="addToCart('${item.id}')"
                      class="w-full py-1.5 px-2 rounded-lg bg-slate-100 hover:bg-brand-primary hover:text-white text-slate-700 text-[11px] sm:text-xs font-semibold transition flex items-center justify-center gap-1"
                    >
                      <i class="fa-solid fa-cart-plus text-[10px]"></i>
                      <span>Thêm vào giỏ</span>
                    </button>
                  </div>
                </div>
              </article>
            `).join('')}
          </div>
        </section>
      `).join('');
    }

    /**
     * Render Dự án đã làm
     */
    function renderProjects() {
      const grid = document.getElementById('projectsGrid');
      grid.innerHTML = completedProjects.map(proj => `
        <article
          onclick="openProjectDetail('${proj.id}')"
          class="group cursor-pointer bg-white border border-slate-200 rounded-xl overflow-hidden hover:shadow-md transition flex flex-col"
        >
          <div class="aspect-square w-full overflow-hidden bg-slate-100">
            <img
              src="${driveImgUrl(proj.driveId, 700)}"
              onerror="handleDriveError(this, '${proj.driveId}', '${proj.name.replace(/'/g, '')}')"
              alt="${proj.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10px] uppercase tracking-wide text-brand-gold font-semibold mb-0.5 break-words">
                ${proj.subCategory}
              </p>
              <h3 class="text-[12px] sm:text-[13.5px] leading-snug font-semibold text-slate-800 group-hover:text-brand-primary transition break-words whitespace-normal">
                ${proj.name}
              </h3>
            </div>
            <span class="mt-2 inline-block text-[11px] font-medium text-brand-primary">Xem công trình &rarr;</span>
          </div>
        </article>
      `).join('');
    }

    /**
     * Render Tin tức & Bài viết trang chủ
     */
    function renderNews() {
      const grid = document.getElementById('newsGrid');
      grid.innerHTML = newsArticles.map(post => `
        <article
          onclick="openNewsDetail('${post.id}')"
          class="group cursor-pointer bg-white border border-slate-200 rounded-xl overflow-hidden hover:shadow-md transition flex flex-col"
        >
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
            <img
              src="${driveImgUrl(post.driveId, 600)}"
              onerror="handleDriveError(this, '${post.driveId}', 'Tin tuc')"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10px] text-slate-400 font-medium mb-1">
                ${post.category} • ${post.date}
              </p>
              <h3 class="text-[12px] sm:text-[13.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-1.5 break-words">
                ${post.title}
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-500 leading-relaxed line-clamp-2">
                ${post.summary}
              </p>
            </div>
            <span class="mt-2.5 inline-block text-[11px] font-semibold text-brand-primary">Đọc tiếp &rarr;</span>
          </div>
        </article>
      `).join('');
    }

    /**
     * Quản lý Slider Banner Tự Trượt 3 Giây
     */
    function initHeroSlider() {
      const slides = document.querySelectorAll('.hero-slide');
      const dots = document.querySelectorAll('.hero-dot');
      let currentIndex = 0;
      let sliderTimer = null;

      function goToSlide(index) {
        currentIndex = (index + slides.length) % slides.length;
        slides.forEach((slide, i) => {
          slide.classList.toggle('active', i === currentIndex);
        });
        dots.forEach((dot, i) => {
          if (i === currentIndex) {
            dot.classList.add('w-6', 'bg-amber-400');
            dot.classList.remove('w-2.5', 'bg-white/50');
          } else {
            dot.classList.remove('w-6', 'bg-amber-400');
            dot.classList.add('w-2.5', 'bg-white/50');
          }
        });
      }

      function startAutoSlide() {
        clearInterval(sliderTimer);
        sliderTimer = setInterval(() => {
          goToSlide(currentIndex + 1);
        }, 3000); // Tự trượt đúng 3 giây
      }

      document.getElementById('prevSlideBtn').addEventListener('click', () => {
        goToSlide(currentIndex - 1);
        startAutoSlide();
      });
      document.getElementById('nextSlideBtn').addEventListener('click', () => {
        goToSlide(currentIndex + 1);
        startAutoSlide();
      });

      dots.forEach(dot => {
        dot.addEventListener('click', () => {
          goToSlide(Number(dot.dataset.slide));
          startAutoSlide();
        });
      });

      // Hỗ trợ vuốt cảm ứng trên điện thoại
      const sliderBox = document.getElementById('heroSlider');
      let touchStartX = 0;
      sliderBox.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      sliderBox.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          goToSlide(diff < 0 ? currentIndex + 1 : currentIndex - 1);
          startAutoSlide();
        }
      }, { passive: true });

      startAutoSlide();
    }

    /**
     * Logic Giỏ hàng (Thêm / Tăng giảm / Xóa / Gửi báo giá)
     */
    function addToCart(productId) {
      const product = allProducts.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${product.name}" vào giỏ hàng báo giá!`);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find(i => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.id !== productId);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cartCountBadge');
      const list = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      badge.textContent = totalCount;
      totalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-12 text-slate-400 space-y-2">
            <i class="fa-solid fa-bag-shopping text-3xl opacity-40"></i>
            <p class="text-xs sm:text-sm">Chưa có sản phẩm nào trong giỏ hàng.</p>
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 rounded-xl border border-slate-200 bg-white">
          <img
            src="${driveImgUrl(item.driveId, 200)}"
            onerror="handleDriveError(this, '${item.driveId}', 'SP')"
            alt="${item.name}"
            class="w-14 h-14 rounded-lg object-cover shrink-0 border border-slate-100"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-brand-primary mt-0.5">${formatVND(item.price)}${item.unit}</p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs hover:bg-slate-100">-</button>
              <span class="text-xs font-bold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    /**
     * Mở / Đóng Drawer Giỏ hàng & Menu Mobile
     */
    function toggleCart(show) {
      const overlay = document.getElementById('cartOverlay');
      const drawer = document.getElementById('cartDrawer');
      if (show) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function toggleMobileDrawer(show) {
      const overlay = document.getElementById('mobileDrawerOverlay');
      const drawer = document.getElementById('mobileDrawer');
      if (show) {
        overlay.classList.remove('hidden');
        setTimeout(() => overlay.classList.remove('opacity-0'), 10);
        drawer.classList.remove('-translate-x-full');
      } else {
        overlay.classList.add('opacity-0');
        drawer.classList.add('-translate-x-full');
        setTimeout(() => overlay.classList.add('hidden'), 200);
      }
    }

    function toggleMobileSubmenu(id) {
      const el = document.getElementById(id);
      el.classList.toggle('hidden');
    }

    /**
     * Xem chi tiết Sản phẩm / Dự án / Tin tức bằng Modal
     */
    function openModal(html) {
      const modal = document.getElementById('detailModal');
      document.getElementById('detailModalContent').innerHTML = html;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openProductDetail(productId) {
      const item = allProducts.find(p => p.id === productId);
      if (!item) return;
      openModal(`
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative aspect-square rounded-xl overflow-hidden bg-slate-100 border border-slate-200">
            <span class="absolute top-2.5 left-2.5 z-10 px-2 py-0.5 rounded-full bg-brand-primary text-white text-xs font-bold">-${item.discount}%</span>
            <img src="${driveImgUrl(item.driveId, 900)}" onerror="handleDriveError(this, '${item.driveId}', '${item.name.replace(/'/g, '')}')" alt="${item.name}" class="w-full h-full object-cover" />
          </div>
          <div class="space-y-3">
            <p class="text-[11px] font-bold uppercase text-brand-primary">${item.categoryTitle} • ${item.subCategory}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-brand-navy leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2.5">
              <span class="text-sm text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
              <span class="text-lg font-extrabold text-brand-primary">${formatVND(item.price)}<span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${item.desc}</p>
            <div class="pt-2 flex flex-col gap-2">
              <button type="button" onclick="addToCart('${item.id}'); closeModal();" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs sm:text-sm transition">
                <i class="fa-solid fa-cart-plus mr-1.5"></i> THÊM VÀO GIỎ HÀNG BÁO GIÁ
              </button>
              <a href="tel:0905958989" class="w-full py-2.5 rounded-lg bg-brand-navy hover:bg-slate-800 text-white font-bold text-xs sm:text-sm text-center transition">
                <i class="fa-solid fa-phone mr-1.5"></i> GỌI TƯ VẤN: 0905.958.989
              </a>
            </div>
          </div>
        </div>
      `);
    }

    function openProjectDetail(projectId) {
      const proj = completedProjects.find(p => p.id === projectId);
      if (!proj) return;
      openModal(`
        <div class="space-y-4">
          <div class="aspect-video w-full rounded-xl overflow-hidden bg-slate-100 border border-slate-200">
            <img src="${driveImgUrl(proj.driveId, 1000)}" onerror="handleDriveError(this, '${proj.driveId}', '${proj.name.replace(/'/g, '')}')" alt="${proj.name}" class="w-full h-full object-cover" />
          </div>
          <div>
            <p class="text-xs font-bold uppercase text-brand-primary">${proj.subCategory}</p>
            <h3 class="text-lg font-extrabold text-brand-navy mt-1">${proj.name}</h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mt-2">${proj.desc}</p>
          </div>
          <div class="flex flex-wrap gap-2 pt-1">
            <a href="#form-bao-gia" onclick="closeModal()" class="px-5 py-2.5 rounded-lg bg-brand-primary text-white text-xs sm:text-sm font-bold hover:bg-brand-dark transition">
              Yêu cầu thi công tương tự
            </a>
            <a href="https://zalo.me/0905958989" target="_blank" rel="noopener noreferrer" class="px-5 py-2.5 rounded-lg bg-[#0068ff] text-white text-xs sm:text-sm font-bold hover:bg-blue-700 transition">
              Tư vấn qua Zalo
            </a>
          </div>
        </div>
      `);
    }

    function openNewsDetail(postId) {
      const post = newsArticles.find(n => n.id === postId);
      if (!post) return;
      openModal(`
        <div class="space-y-4">
          <div class="aspect-video w-full rounded-xl overflow-hidden bg-slate-100">
            <img src="${driveImgUrl(post.driveId, 900)}" onerror="handleDriveError(this, '${post.driveId}', 'Tin tuc')" alt="${post.title}" class="w-full h-full object-cover" />
          </div>
          <div class="space-y-2">
            <p class="text-xs text-slate-400 font-medium">${post.category} • ${post.date}</p>
            <h3 class="text-base sm:text-xl font-extrabold text-brand-navy leading-snug">${post.title}</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${post.content}</p>
            <p class="text-xs sm:text-sm text-slate-600 pt-2 border-t border-slate-100">
              Liên hệ trực tiếp <strong>Quảng Cáo Ngọc Lý</strong> – Lô 12 Đường Hải Phòng, Hải Châu, Đà Nẵng – Hotline: <strong>0905.958.989</strong> để được tư vấn miễn phí.
            </p>
          </div>
        </div>
      `);
    }

    /**
     * Tìm kiếm sản phẩm trực tiếp trên Header
     */
    function initSearch() {
      const input = document.getElementById('searchInput');
      const dropdown = document.getElementById('searchDropdown');
      const form = document.getElementById('searchForm');

      function renderSearchResults(keyword) {
        const q = keyword.trim().toLowerCase();
        if (!q) {
          dropdown.classList.add('hidden');
          return;
        }
        const matched = allProducts.filter(p =>
          p.name.toLowerCase().includes(q) ||
          p.subCategory.toLowerCase().includes(q) ||
          p.categoryTitle.toLowerCase().includes(q)
        );

        if (matched.length === 0) {
          dropdown.innerHTML = `<p class="p-3 text-xs text-slate-500 text-center">Không tìm thấy sản phẩm phù hợp với "${keyword}".</p>`;
        } else {
          dropdown.innerHTML = matched.map(item => `
            <div onclick="openProductDetail('${item.id}'); document.getElementById('searchDropdown').classList.add('hidden');" class="flex items-center gap-3 p-2.5 hover:bg-slate-50 cursor-pointer border-b border-slate-100 last:border-0">
              <img src="${driveImgUrl(item.driveId, 160)}" onerror="handleDriveError(this, '${item.driveId}', 'SP')" alt="${item.name}" class="w-10 h-10 rounded object-cover shrink-0" />
              <div class="min-w-0 flex-1">
                <p class="text-xs font-semibold text-slate-800 truncate">${item.name}</p>
                <p class="text-[11px] font-bold text-brand-primary">${formatVND(item.price)}${item.unit}</p>
              </div>
            </div>
          `).join('');
        }
        dropdown.classList.remove('hidden');
      }

      input.addEventListener('input', e => renderSearchResults(e.target.value));
      form.addEventListener('submit', e => {
        e.preventDefault();
        renderSearchResults(input.value);
      });
      document.addEventListener('click', e => {
        if (!form.contains(e.target) && !dropdown.contains(e.target)) {
          dropdown.classList.add('hidden');
        }
      });
    }

    /**
     * Khởi tạo toàn bộ ứng dụng khi trang tải xong
     */
    window.addEventListener('DOMContentLoaded', () => {
      renderProductCategories();
      renderProjects();
      renderNews();
      updateCartUI();
      initHeroSlider();
      initSearch();

      // Sự kiện mở/đóng giỏ hàng
      document.getElementById('openCartBtn').addEventListener('click', () => toggleCart(true));
      document.getElementById('closeCartBtn').addEventListener('click', () => toggleCart(false));
      document.getElementById('cartOverlay').addEventListener('click', () => toggleCart(false));

      // Gửi yêu cầu báo giá từ giỏ hàng -> tự điền sang Form báo giá
      document.getElementById('checkoutQuoteBtn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Giỏ hàng đang trống. Vui lòng chọn ít nhất 1 hạng mục.');
          return;
        }
        const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
        document.getElementById('qNote').value = `Yêu cầu báo giá các hạng mục: ${summary}`;
        toggleCart(false);
        document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        showToast('Đã chuyển danh sách giỏ hàng sang Form yêu cầu báo giá!');
      });

      // Sự kiện menu mobile
      document.getElementById('mobileMenuBtn').addEventListener('click', () => toggleMobileDrawer(true));
      document.getElementById('closeMobileDrawer').addEventListener('click', () => toggleMobileDrawer(false));
      document.getElementById('mobileDrawerOverlay').addEventListener('click', () => toggleMobileDrawer(false));
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', () => toggleMobileDrawer(false));
      });

      // Đóng modal chi tiết
      document.getElementById('closeDetailModal').addEventListener('click', closeModal);
      document.getElementById('detailModal').addEventListener('click', e => {
        if (e.target.id === 'detailModal') closeModal();
      });

      // Xử lý Form yêu cầu báo giá trang chủ
      document.getElementById('quoteForm').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('qName').value.trim();
        const phone = document.getElementById('qPhone').value.trim();
        if (!name || !phone) {
          showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại!');
          return;
        }
        showToast(`Cảm ơn ${name}! Yêu cầu báo giá đã được gửi. Quảng Cáo Ngọc Lý sẽ liên hệ số ${phone} sớm nhất.`);
        e.target.reset();
      });
    });
  </script>
</body>
</html>
