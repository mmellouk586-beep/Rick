<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Message VPN Tunnel Pro</title>
    <!-- مكتبة Font Awesome للأيقونات -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        /* إعدادات عامة */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f8f9fa;
            color: #333;
            text-align: center;
            padding-bottom: 60px; /* مساحة للفوتر */
        }

        /* الشريط العلوي الأخضر */
        header {
            background-color: #146b3a; /* أخضر داكن */
            color: white;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
            position: relative;
        }

        .logo-small {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: bold;
            font-size: 1.2rem;
        }

        .logo-small img {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            object-fit: cover;
        }

        /* زر القائمة (الهامبرغر) */
        .menu-btn {
            background: none;
            border: 1px solid rgba(255,255,255,0.4);
            color: white;
            padding: 8px 12px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1.2rem;
        }

        /* القائمة المنسدلة الجديدة (تظهر عند الضغط على الثلاث خطوط) */
        .menu-dropdown {
            display: none;
            position: absolute;
            top: 100%;
            left: 20px; /* جهة اليسار لأن الاتجاه RTL */
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            padding: 10px;
            z-index: 1000;
            min-width: 180px;
            text-align: right;
            direction: rtl;
        }

        .menu-dropdown.active {
            display: block;
        }

        .menu-dropdown a {
            display: flex;
            align-items: center;
            gap: 8px;
            text-decoration: none;
            color: #146b3a;
            font-weight: bold;
            padding: 8px 12px;
            border-radius: 6px;
            transition: background-color 0.2s ease;
        }

        .menu-dropdown a:hover {
            background-color: #e9f5ee;
        }

        /* الحاوية الرئيسية */
        .container {
            max-width: 600px;
            margin: 40px auto;
            padding: 20px;
        }

        /* الصورة الرئيسية الدائرية */
        .main-logo-container {
            margin-bottom: 30px;
        }

        .main-logo {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid #146b3a;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        /* العنوان الرئيسي */
        .main-title {
            font-size: 1.8rem;
            color: #1a1a1a;
            margin-bottom: 10px;
            font-weight: 600;
        }

        /* النص الفرعي (الوصف) */
        .description {
            font-size: 1rem;
            color: #555;
            line-height: 1.6;
            margin-bottom: 30px;
        }

        /* البطاقة (رقم 2) */
        .info-card {
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            text-align: right;
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
            border-right: 5px solid #146b3a;
            margin-bottom: 30px;
            direction: rtl;
        }

        .info-card h3 {
            color: #146b3a;
            margin-bottom: 15px;
            font-size: 1.2rem;
            border-bottom: 1px solid #eee;
            padding-bottom: 10px;
        }

        .info-card p {
            margin-bottom: 10px;
            font-size: 0.95rem;
            color: #444;
        }

        .info-card strong {
            color: #222;
        }

        .example-box {
            background-color: #e9f5ee;
            padding: 15px;
            border-radius: 8px;
            font-family: 'Courier New', monospace;
            font-size: 1.1rem;
            color: #146b3a;
            text-align: center;
            margin-top: 15px;
            border: 1px dashed #146b3a;
            direction: ltr;
            word-break: break-all;
        }

        /* الفوتر / التواصل الاجتماعي */
        footer {
            background-color: #fff;
            padding: 20px;
            border-top: 1px solid #ddd;
            position: fixed;
            bottom: 0;
            width: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 15px;
            box-shadow: 0 -2px 5px rgba(0,0,0,0.05);
        }

        .telegram-link {
            display: inline-flex;
            align-items: center;
            background-color: #0088cc;
            color: white;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 25px;
            font-weight: bold;
            transition: background-color 0.3s ease;
        }

        .telegram-link:hover {
            background-color: #006699;
        }

        .telegram-icon {
            margin-left: 8px;
            font-size: 1.2rem;
            color: white;
        }

        /* استجابة للشاشات الصغيرة */
        @media (max-width: 480px) {
            .main-title {
                font-size: 1.5rem;
            }
            .main-logo {
                width: 120px;
                height: 120px;
            }
        }
    </style>
</head>
<body>

    <!-- الشريط العلوي -->
    <header>
        <div class="logo-small">
            <img src="Meta_AI_886726692_1194912623201108_1338987381818601997_n_20261105_183154.webp" alt="Logo" onerror="this.src='https://via.placeholder.com/40/146b3a/ffffff?text=M'">
            <span>Message VPN Tunnel Pro</span>
        </div>
        <!-- زر القائمة مع القائمة المنسدلة -->
        <div style="position: relative;">
            <button class="menu-btn" id="menuToggle">☰</button>
            <div class="menu-dropdown" id="menuDropdown">
                <a href="https://t.me/messageencrypted" target="_blank">
                    <i class="fa-brands fa-telegram"></i>
                    قناة تيليجرام
                </a>
            </div>
        </div>
    </header>

    <!-- المحتوى الرئيسي -->
    <div class="container">
        
        <!-- الصورة الرئيسية -->
        <div class="main-logo-container">
            <img src="Meta_AI_886726692_1194912623201108_1338987381818601997_n_20261105_183154.webp" alt="Message VPN Logo" class="main-logo" onerror="this.src='https://via.placeholder.com/150/146b3a/ffffff?text=VPN'">
        </div>

        <!-- العنوان (رقم 1) -->
        <h1 class="main-title">
            Message VPN Tunnel Pro
            <br>
            <span style="font-size: 0.8em; color: #146b3a;">Your Privacy, Our Priority</span>
        </h1>

        <!-- الوصف الأصلي -->
        <p class="description">
            Shield your digital footprint with Message VPN Tunnel Pro – the ultimate blend of security, speed, and reliability for all your online needs!
        </p>

        <!-- البطاقة (رقم 2) -->
        <div class="info-card">
            <h3>معلومات التشفير</h3>
            <p><strong>اسم التشفير:</strong> Mellouk Dot-Bracket Cipher</p>
            <p><strong>الوصف:</strong> نظام ترميز يعتمد على فصل الحروف بنقاط، استخدام أقواس لتحديد الرسالة، وتوظيف أشكال حروف غير قياسية وعلامات ترقيم كجزء من المعنى.</p>
            <p><strong>المصمم:</strong> Marwane Mellouk</p>
            <p><strong>تاريخ الإنشاء:</strong> 2026/02/05</p>
            <p><strong>مثال أصلي:</strong></p>
            <div class="example-box">
                [ک.ل.اًر.ك.ش.ح.ي.ح.ص.ك.م.ل.ا.ك.م ع؟ن]
            </div>
        </div>

    </div>

    <!-- الفوتر / التواصل الاجتماعي -->
    <footer>
        <a href="https://t.me/messageencrypted" target="_blank" class="telegram-link">
            <span>قناة تيليجرام</span>
            <i class="fa-brands fa-telegram telegram-icon"></i>
        </a>
    </footer>

    <!-- سكريبت بسيط لفتح وإغلاق القائمة -->
    <script>
        const menuToggle = document.getElementById('menuToggle');
        const menuDropdown = document.getElementById('menuDropdown');

        menuToggle.addEventListener('click', function(e) {
            e.stopPropagation();
            menuDropdown.classList.toggle('active');
        });

        // إغلاق القائمة عند الضغط في أي مكان خارجها
        document.addEventListener('click', function(e) {
            if (!menuDropdown.contains(e.target) && e.target !== menuToggle) {
                menuDropdown.classList.remove('active');
            }
        });
    </script>

</body>
</html>
