<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="theme-color" content="#146b3a">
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
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            overflow-x: hidden;
        }

        body {
            background-color: #f8f9fa;
            color: #333;
            text-align: center;
            padding-bottom: 80px; /* مساحة للفوتر الثابت */
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* الشريط العلوي الأخضر */
        header {
            background-color: #146b3a;
            color: white;
            padding: 12px 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
            position: sticky;
            top: 0;
            z-index: 1001;
            padding-top: max(12px, env(safe-area-inset-top));
        }

        .logo-small {
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: bold;
            font-size: 1rem;
            flex: 1;
            min-width: 0;
        }

        .logo-small img {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            object-fit: cover;
            flex-shrink: 0;
        }

        .logo-small span {
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            font-size: clamp(0.85rem, 3.5vw, 1.2rem);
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
            flex-shrink: 0;
        }

        /* القائمة المنسدلة */
        .menu-dropdown {
            display: none;
            position: absolute;
            top: calc(100% + 5px);
            left: 16px;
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
            width: 100%;
            max-width: 600px;
            margin: 0 auto;
            padding: 24px 16px;
            flex: 1;
        }

        /* الصورة الرئيسية الدائرية */
        .main-logo-container {
            margin-bottom: 20px;
        }

        .main-logo {
            width: clamp(100px, 30vw, 150px);
            height: clamp(100px, 30vw, 150px);
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid #146b3a;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        /* العنوان الرئيسي */
        .main-title {
            font-size: clamp(1.2rem, 5vw, 1.8rem);
            color: #1a1a1a;
            margin-bottom: 10px;
            font-weight: 600;
            line-height: 1.3;
        }

        .main-title span {
            font-size: clamp(0.9rem, 3.5vw, 1.2rem);
            color: #146b3a;
            display: inline-block;
            margin-top: 5px;
        }

        /* النص الفرعي (الوصف) */
        .description {
            font-size: clamp(0.85rem, 3.5vw, 1rem);
            color: #555;
            line-height: 1.6;
            margin-bottom: 25px;
            padding: 0 5px;
        }

        /* البطاقة */
        .info-card {
            background-color: white;
            border-radius: 15px;
            padding: 20px;
            text-align: right;
            box-shadow: 0 6px 15px rgba(0, 0, 0, 0.08);
            border-right: 5px solid #146b3a;
            margin-bottom: 20px;
            direction: rtl;
        }

        .info-card h3 {
            color: #146b3a;
            margin-bottom: 15px;
            font-size: clamp(1rem, 4vw, 1.2rem);
            border-bottom: 1px solid #eee;
            padding-bottom: 10px;
        }

        .info-card p {
            margin-bottom: 10px;
            font-size: clamp(0.8rem, 3.5vw, 0.95rem);
            color: #444;
            line-height: 1.5;
        }

        .info-card strong {
            color: #222;
        }

        .example-box {
            background-color: #e9f5ee;
            padding: 12px;
            border-radius: 8px;
            font-family: 'Courier New', monospace;
            font-size: clamp(0.85rem, 3.5vw, 1.1rem);
            color: #146b3a;
            text-align: center;
            margin-top: 12px;
            border: 1px dashed #146b3a;
            direction: ltr;
            word-break: break-all;
        }

        /* الفوتر */
        footer {
            background-color: #fff;
            padding: 15px;
            border-top: 1px solid #ddd;
            position: fixed;
            bottom: 0;
            width: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 -2px 5px rgba(0,0,0,0.05);
            padding-bottom: max(15px, env(safe-area-inset-bottom));
            z-index: 1000;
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
            font-size: clamp(0.85rem, 3.5vw, 1rem);
            transition: background-color 0.3s ease;
        }

        .telegram-link:hover {
            background-color: #006699;
        }

        .telegram-icon {
            margin-left: 8px;
            font-size: 1.2em;
            color: white;
        }

        /* استجابة إضافية للشاشات الصغيرة جداً */
        @media (max-width: 360px) {
            .logo-small span {
                font-size: 0.8rem;
            }
            .menu-btn {
                padding: 6px 10px;
            }
            .info-card {
                padding: 15px;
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

        <!-- العنوان -->
        <h1 class="main-title">
            Message VPN Tunnel Pro
            <br>
            <span>Your Privacy, Our Priority</span>
        </h1>

        <!-- الوصف -->
        <p class="description">
            Shield your digital footprint with Message VPN Tunnel Pro – the ultimate blend of security, speed, and reliability for all your online needs!
        </p>

        <!-- البطاقة -->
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

    <!-- الفوتر -->
    <footer>
        <a href="https://t.me/messageencrypted" target="_blank" class="telegram-link">
            <span>قناة تيليجرام</span>
            <i class="fa-brands fa-telegram telegram-icon"></i>
        </a>
    </footer>

    <!-- سكريبت القائمة -->
    <script>
        const menuToggle = document.getElementById('menuToggle');
        const menuDropdown = document.getElementById('menuDropdown');

        menuToggle.addEventListener('click', function(e) {
            e.stopPropagation();
            menuDropdown.classList.toggle('active');
        });

        document.addEventListener('click', function(e) {
            if (!menuDropdown.contains(e.target) && e.target !== menuToggle) {
                menuDropdown.classList.remove('active');
            }
        });
    </script>

</body>
</html>
