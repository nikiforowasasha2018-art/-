<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IC "REPAIR DESIGN PROJECT"</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Nunito+Sans:wght@400;700&family=Yeseva+One&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --accent: #E3B873;
            --accent-hover: #cfa15f;
            --bg-dark: #131313;
            --bg-darker: #0d0d0d;
            --bg-light: #ffffff;
            --text-light: #ffffff;
            --text-dark: #363636;
            --text-muted: #959595;
            --font-main: 'Nunito Sans', sans-serif;
            --font-title: 'Yeseva One', serif;
            --transition: 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-main);
            color: var(--text-dark);
            background-color: var(--bg-light);
            line-height: 1.6;
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .btn {
            display: inline-block;
            padding: 13px 28px;
            font-size: 11px;
            font-family: var(--font-main);
            text-transform: uppercase;
            text-align: center;
            cursor: pointer;
            border: none;
            transition: var(--transition);
            font-weight: 700;
            letter-spacing: 1px;
            border-radius: 2px;
        }

        .btn-primary {
            background-color: var(--accent);
            color: var(--text-light);
            box-shadow: 0px 5px 15px rgba(227, 184, 115, 0.2);
        }

        .btn-primary:hover {
            background-color: var(--accent-hover);
        }

        .btn-outline {
            background-color: transparent;
            border: 1px solid var(--text-light);
            color: var(--text-light);
        }

        .btn-outline:hover {
            background-color: var(--accent);
            border-color: var(--accent);
        }

        .section-title {
            font-family: var(--font-title);
            font-size: 27px;
            font-weight: 400;
            text-transform: uppercase;
            color: var(--text-dark);
            margin-bottom: 40px;
            text-align: center;
            letter-spacing: 1px;
        }

        .section-title-left {
            text-align: left;
        }

        .section-title-light {
            color: var(--accent);
        }

        .form-group {
            margin-bottom: 30px;
        }

        .form-control {
            width: 100%;
            padding: 10px 0;
            background: transparent;
            border: none;
            border-bottom: 1px solid rgba(255, 255, 255, 0.3);
            color: var(--text-light);
            font-size: 14px;
            font-family: var(--font-main);
            outline: none;
            transition: var(--transition);
        }

        .form-control::placeholder {
            color: var(--text-muted);
        }

        .form-control:focus {
            border-bottom-color: var(--accent);
        }

        .checkbox-group {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 25px;
            font-size: 13px;
            color: var(--text-light);
        }

        .checkbox-group input {
            accent-color: var(--accent);
            width: 18px;
            height: 18px;
            cursor: pointer;
        }

        /* --- ШАПКА САЙТА (Черная полоса) --- */
        .top-header {
            background-color: var(--bg-dark);
            padding: 24px 0;
            width: 100%;
            position: relative;
            z-index: 10;
        }

        .header-inner {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 11px;
            font-weight: bold;
            text-transform: uppercase;
            color: var(--accent);
            letter-spacing: 1px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 40px;
        }

        nav a {
            color: rgba(255, 255, 255, 0.8);
            text-decoration: none;
            font-size: 11px;
            text-transform: uppercase;
            transition: var(--transition);
        }

        nav a:hover {
            color: var(--accent);
        }

        .header-contacts {
            display: flex;
            align-items: center;
            gap: 40px;
        }

        .phone {
            font-size: 11px;
            text-decoration: none;
            color: var(--text-light);
            border-bottom: 1px solid var(--accent);
            padding-bottom: 2px;
        }

        /* --- ГЛАВНЫЙ ЭКРАН --- */
        .hero {
            position: relative;
            color: var(--text-light);
            height: calc(100vh - 76px); /* Высота экрана минус высота шапки */
            min-height: 600px;
            display: flex;
            flex-direction: column;
            background-color: var(--bg-dark);
        }

        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            z-index: 1;
        }

        .hero-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.65);
            z-index: 2;
        }

       .hero .container {
            position: relative;
            z-index: 3;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;
            text-align: left;
            height: 100%;
            padding-left: 10%;
        }

       .hero-content {
            max-width: 600px; /* Ограничиваем ширину текста, чтобы он не растягивался на весь экран */
            margin-right: auto; /* Это прижмет весь блок влево */
            margin-left: 0;
            }

        .hero-content h1 {
            font-family: var(--font-title);
            font-size: 40px;
            font-weight: 400;
            text-transform: uppercase;
            margin-bottom: 25px;
            line-height: 1.3;
        }

        .hero-content h1 span {
            color: var(--accent);
        }

        .hero-content p {
            font-size: 22px;
            margin-bottom: 40px;
            line-height: 1.4;
            font-family: var(--font-main);
        }

        .hero-buttons {
            display: flex;
            gap: 20px;
            justify-content: flex-start;
        }

        .hero-buttons .btn {
            padding: 18px 35px;
        }

        /* --- ОСТАЛЬНЫЕ СЕКЦИИ --- */
        .projects {
            padding: 100px 0;
            background-color: var(--bg-dark);
            color: var(--text-light);
        }

        .projects-wrapper {
            display: grid;
            grid-template-columns: 1fr 1.2fr;
            gap: 50px;
            align-items: center;
        }

        .projects-text p {
            color: var(--text-light);
            font-size: 14px;
            margin-bottom: 40px;
            line-height: 1.8;
        }

        .projects-stats {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 50px;
        }

        .stat-item h4 {
            font-family: var(--font-title);
            font-size: 18px;
            color: var(--accent);
            text-transform: uppercase;
            margin-bottom: 10px;
            font-weight: 400;
        }

        .stat-item p {
            font-size: 13px;
            color: var(--text-light);
            margin-bottom: 0;
            line-height: 1.5;
        }

        .projects-image img {
            width: 100%;
            height: auto;
            display: block;
            object-fit: cover;
        }
        
        .slider-nav {
            display: flex;
            align-items: center;
            gap: 20px;
            margin-top: 30px;
        }

        .slider-nav .arrow {
            color: #fff;
            font-size: 20px;
            cursor: pointer;
            transition: var(--transition);
        }

        .slider-nav .arrow:hover {
            color: var(--accent);
        }

        .slider-nav .dots {
            display: flex;
            gap: 15px;
        }

        .slider-nav .dots span {
            width: 8px;
            height: 8px;
            background-color: rgba(255,255,255,0.3);
            border-radius: 50%;
            cursor: pointer;
            transition: var(--transition);
        }

        .slider-nav .dots span.active {
            background-color: var(--text-light);
        }

        .slider-nav .dots span:hover {
            background-color: var(--accent);
        }

        .online-control {
            padding: 100px 0;
            background-color: var(--bg-dark);
            color: var(--text-light);
            text-align: center;
        }

        .video-wrapper {
            max-width: 800px;
            margin: 0 auto 40px;
            position: relative;
        }

        .video-wrapper img {
            width: 100%;
            display: block;
            opacity: 0.8;
        }

        .play-btn {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 85px;
            height: 85px;
            background-color: var(--accent);
            border-radius: 50%;
            border: none;
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 5px 20px rgba(227, 184, 115, 0.3);
        }

        .play-btn::after {
            content: '';
            border-left: 20px solid var(--text-light);
            border-top: 12px solid transparent;
            border-bottom: 12px solid transparent;
            margin-left: 8px;
        }

         .online-control {
            background-color: transparent;
            padding: 0;
        }

        .online-control-dark {
            background-color: var(--bg-dark);
            padding: 80px 0 0 0;
            color: var(--text-light);
            text-align: center;
        }

        .online-control-light {
            background-color: var(--bg-light);
            padding: 40px 0 100px 0;
            text-align: center;
        }

        .control-icon {
            display: block;
            margin: 0 auto 30px;
            width: 100px; /* Размер иконки, подгоните под себя */
            height: auto;
            object-fit: contain;
        }

        /* Стили для текста и формы на белом фоне */
        .online-control-light p {
            max-width: 700px;
            margin: 0 auto 40px;
            color: var(--text-muted);
            font-size: 14px;
            line-height: 1.8;
        }

        .online-control-light .form-control {
            border-bottom: 1px solid rgba(0, 0, 0, 0.3);
            color: var(--text-dark);
        }

        .online-control-light .form-control::placeholder {
            color: var(--text-muted);
        }

        .online-control-light .form-control:focus {
            border-bottom-color: var(--accent);
        }

        .online-control-light .checkbox-group {
            color: var(--text-dark);
            justify-content: center;
            margin-top: 30px;
        }

        .inline-form {
            max-width: 800px;
            margin: 0 auto;
            display: flex;
            align-items: flex-end;
            justify-content: center;
            gap: 40px;
            text-align: left;
        }
        
        .inline-form .form-group {
            flex: 1;
            margin-bottom: 0;
        }

        .inline-form .btn {
            padding: 15px 40px;
        }

        .online-control .checkbox-group {
            justify-content: center;
            margin-top: 30px;
        }

        .repair-types {
            padding: 100px 0;
            background-color: var(--bg-light);
        }

        .cards-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .card {
            background: #fff;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            display: flex;
            flex-direction: column;
        }

        .card-img {
            height: 300px;
            width: 100%;
            object-fit: cover;
        }

        .card-content {
            padding: 30px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            background-color: #f7f7f7;
        }

        .card-content h3 {
            font-family: var(--font-title);
            font-size: 18px;
            margin-bottom: 20px;
            color: var(--text-dark);
        }

        .card-content ul {
            list-style: none;
            margin-bottom: 30px;
            flex-grow: 1;
        }

        .card-content ul li {
            font-size: 13px;
            color: var(--text-muted);
            margin-bottom: 10px;
            line-height: 1.5;
        }

        .card-price {
            font-family: var(--font-title);
            font-size: 18px;
            margin-bottom: 20px;
            display: block;
            background-color: var(--accent);
            color: #fff;
            padding: 15px 20px;
            margin-left: -30px;
            margin-right: 120px;
            text-align: center;
            box-shadow: 5px 5px 10px rgba(227, 184, 115, 0.3);
        }

        .advantages {
            padding: 100px 0;
            background-color: var(--bg-light);
        }
        
        .advantages-wrapper {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 80px;
            align-items: center;
        }

        .advantages-list {
            list-style: none;
            margin-top: 40px;
        }

        .advantages-list li {
            display: flex;
            gap: 20px;
            margin-bottom: 30px;
            align-items: flex-start;
        }

        .adv-num {
            font-family: var(--font-title);
            font-size: 18px;
            color: var(--accent);
            border: 1px solid var(--accent);
            border-radius: 50%;
            width: 50px;
            height: 50px;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-shrink: 0;
        }
        
        .adv-text h4 {
            margin-bottom: 5px;
            font-size: 14px;
            font-weight: bold;
        }
        
        .adv-text p {
            font-size: 13px;
            color: var(--text-muted);
        }

        .advantages-form {
            background-color: var(--bg-dark);
            padding: 50px;
            color: var(--text-light);
        }
        
        .advantages-form h3 {
            font-family: var(--font-title);
            font-size: 20px;
            margin-bottom: 15px;
            text-align: center;
            font-weight: 400;
        }
        .portfolio {
            background-color: var(--bg-dark);
            background-image: linear-gradient(rgba(19, 19, 19, 0.85), rgba(19, 19, 19, 0.85)), url('автобус/image\ 5.1.png');
            
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;

            color: var(--text-light);
            display: flex;
            justify-content: center;
            gap: 50px;
            padding: 100px max(20px, calc((100vw - 1200px) / 2));
            align-items: center;
        }

        .portfolio-text {
            flex: 0 0 35%; /* Текст занимает 35% ширины */
            padding: 0;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .portfolio-text ul {
            list-style: none;
        }
        
        .portfolio-text ul li {
            margin-bottom: 20px;
        }

        .portfolio-text ul a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 14px;
            transition: var(--transition);
            border-bottom: 1px solid transparent;
            padding-bottom: 5px;
        }

        .portfolio-text ul a:hover, .portfolio-text ul a.active {
            color: var(--accent);
            border-bottom-color: var(--accent);
        }

        .portfolio-grid {
            flex: 0 0 60%; /* Сетка с фото занимает 60% ширины */
            display: grid;
            grid-template-columns: repeat(3, 1fr); /* 3 равные колонки */
            grid-template-rows: 250px 250px; /* Жесткая высота строк, чтобы фото не растягивались */
            gap: 10px;
        }

        .portfolio-grid img {
            width: 100%;
            height: 100%;
            object-fit: cover; /* Картинки будут обрезаться, сохраняя пропорции, а не сплющиваться */
            display: block;
        }

        /* Позиционирование фото как на макете */
        .portfolio-grid img:nth-child(1) {
            grid-column: 1;
            grid-row: 1 / span 2; /* Левое фото высокое */
        }

        .portfolio-grid img:nth-child(2) {
            grid-column: 2;
            grid-row: 1; /* Центральное верхнее */
        }

        .portfolio-grid img:nth-child(3) {
            grid-column: 2;
            grid-row: 2; /* Центральное нижнее */
        }

        .portfolio-grid img:nth-child(4) {
            grid-column: 3;
            grid-row: 1 / span 2; /* Правое фото высокое */
        }

        .reviews {
            padding: 100px 0;
            background-color: var(--bg-light);
        }

        .reviews-subtitle {
            text-align: center;
            color: var(--text-dark);
            margin-top: -30px;
            margin-bottom: 50px;
            font-size: 18px;
        }

        .review-card {
            background: #fff;
            box-shadow: 0 15px 30px rgba(0,0,0,0.07);
            padding: 40px 30px 0 30px;
            display: flex;
            flex-direction: column;
        }

        .review-header {
            display: flex;
            align-items: center;
            gap: 20px;
            margin-bottom: 20px;
        }

        .review-header img {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: cover;
        }

        .review-header h4 {
            font-family: var(--font-title);
            font-size: 18px;
            font-weight: 400;
        }

        .review-header p {
            font-size: 13px;
            color: var(--text-muted);
        }

        .review-text {
            font-size: 13px;
            color: var(--text-muted);
            margin-bottom: 20px;
            line-height: 1.7;
            flex-grow: 1;
        }

        .review-stars {
            display: flex;
            gap: 5px;
            margin-bottom: 20px;
        }

        .review-stars span {
            color: var(--accent);
            font-size: 18px;
        }

        .review-contacts {
            background-color: var(--accent);
            color: #fff;
            margin: 0 -30px;
            padding: 15px 30px;
            display: flex;
            align-items: center;
            gap: 20px;
            font-size: 14px;
        }

        .contact-section {
            background-color: var(--bg-dark);
            padding: 80px 0;
            color: var(--text-light);
            text-align: center;
        }

        .contact-form-wrapper {
            max-width: 500px;
            margin: 0 auto;
        }

        .contact-form-wrapper .section-title {
            color: var(--text-light);
            margin-bottom: 30px;
        }

        .contact-form-wrapper .form-control {
            text-align: left;
        }

        .map-wrapper img {
            width: 100%;
            height: 400px;
            object-fit: cover;
            display: block;
            filter: grayscale(100%);
        }

        footer {
            background-color: var(--bg-dark);
            color: var(--text-light);
            padding: 40px 0;
            border-top: 1px solid rgba(255,255,255,0.1);
        }

        .footer-inner {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .footer-links {
            display: flex;
            gap: 30px;
        }
        
        .footer-links a {
            color: var(--text-light);
            text-decoration: none;
            font-size: 11px;
            text-transform: uppercase;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: var(--accent);
        }

        img[src="автобус"] {
            background-color: #e0e0e0;
            color: #333;
            font-size: 20px;
            font-weight: bold;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            min-height: 150px;
            border: 2px dashed #999;
            width: 100%;
            height: 100%;
        }

        @media (max-width: 1024px) {
            .projects-wrapper, .advantages-wrapper { grid-template-columns: 1fr; }
            .portfolio { grid-template-columns: 1fr; }
            .portfolio-grid { height: 500px; }
            .cards-grid { grid-template-columns: repeat(2, 1fr); }
            .hero-content h1 { font-size: 32px; }
            nav ul { gap: 20px; }
        }

        @media (max-width: 768px) {
            .header-inner { flex-direction: column; gap: 20px; }
            nav ul { flex-wrap: wrap; justify-content: center; gap: 15px; }
            .header-contacts { flex-direction: column; gap: 10px; }
            
            .hero { height: auto; padding: 60px 0; }
            .hero-content h1 { font-size: 28px; }
            .hero-content p { font-size: 16px; }
            .hero-buttons { flex-direction: column; width: 100%; max-width: 300px; }
            .hero-buttons .btn { width: 100%; }
            
            .inline-form { flex-direction: column; align-items: stretch; gap: 20px; }
            .inline-form .form-group { margin-bottom: 0; }
            
            .cards-grid { grid-template-columns: 1fr; }
            .card-price { margin-right: 0; text-align: center; margin-left: 0; }
            
            .portfolio-grid { grid-template-columns: 1fr; grid-template-rows: auto; }
            .portfolio-grid img { height: 250px; }
            
            .footer-inner { flex-direction: column; gap: 20px; text-align: center; }
            .footer-links { flex-wrap: wrap; justify-content: center; }
        }
    </style>
</head>
<body>

    <!-- ВЫНЕСЕННАЯ ШАПКА (ЧЕРНАЯ ПОЛОСА) -->
    <header class="top-header">
        <div class="container header-inner">
            <div class="logo">IC "REPAIR DESIGN PROJECT"</div>
            <nav>
                <ul>
                    <li><a href="#">Home</a></li>
                    <li><a href="#">Projects</a></li>
                    <li><a href="#">Measurement</a></li>
                    <li><a href="#">Team</a></li>
                    <li><a href="#">Reviews</a></li>
                    <li><a href="#">Contacts</a></li>
                </ul>
            </nav>
            <div class="header-contacts">
                <a href="tel:+79287683239" class="phone">+7 (928) 768-32-39</a>
                <button class="btn btn-primary">Request a call</button>
            </div>
        </div>
    </header>

    <!-- ГЛАВНЫЙ ЭКРАН -->
    <section class="hero">
        <img src="автобус/image 4.3.jpg" alt="Фон главного экрана" class="hero-bg">
        <div class="hero-overlay"></div>

        <div class="container">
            <div class="hero-content">
                <h1>Turnkey repair in the<br>city of <span>Rostov-on-Don</span></h1>
                <p>Get ready-made turnkey repairs on time<br>with work time saving up to 45 days and 20% from<br>cost of materials due to the organization of work</p>
                <div class="hero-buttons">
                    <button class="btn btn-primary">Calculate the cost</button>
                    <button class="btn btn-outline">Submit your application</button>
                </div>
            </div>
        </div>
    </section>

    <section class="projects">
        <div class="container">
            <div class="projects-wrapper">
                <div class="projects-text">
                    <h2 class="section-title section-title-left section-title-light">Completed<br>Projects</h2>
                    <p>Only a small part of the work performed by our company is presented on the site. For 14 years on in the construction market we have made happy more than 1000 families.</p>
                    
                    <div class="projects-stats">
                        <div class="stat-item">
                            <h4>City:</h4>
                            <p>Rostov-on-Don<br>LCD Admiral</p>
                        </div>
                        <div class="stat-item">
                            <h4>Apartment area:</h4>
                            <p>81 m2</p>
                        </div>
                        <div class="stat-item">
                            <h4>Repair time:</h4>
                            <p>3.5 months</p>
                        </div>
                        <div class="stat-item">
                            <h4>Repair Cost:</h4>
                            <p>Upon request</p>
                        </div>
                    </div>
                    
                      <div class="slider-nav">
                        <span class="arrow">&larr;</span>
                        <div class="dots">
                            <span class="active"></span>
                            <span></span>
                            <span></span>
                        </div>
                        <span class="arrow">&rarr;</span>
                    </div>
                </div>
                <div class="projects-image">
                    <img src="автобус/image 2.1.png" alt="Completed Project">
                </div>
            </div>
        </div>
    </section>

    <section class="online-control">
        <!-- Черная часть с видео -->
        <div class="online-control-dark">
            <div class="container">
                <h2 class="section-title section-title-light">Online control</h2>
                
                <!-- Сюда вставите иконку камеры (или можно использовать любую картинку) -->
                <img src="автобус/Group.svg" alt="Camera Icon" class="control-icon">
                
                <div class="video-wrapper">
                    <img src="автобус/image 6.png" alt="Video Preview">
                    <button class="play-btn" aria-label="Play video"></button>
                </div>
            </div>
        </div>

        <!-- Белая часть с текстом и формой -->
        <div class="online-control-light">
            <div class="container">
                <p>At each facility, a camera is installed that broadcasts the progress of work on the clock. At any time, you can go to our website and monitor the progress of work in your apartment. You can watch the live broadcast from one of our facilities! Leave a request below and you will receive a link to the broadcast.</p>
                
                <form class="inline-form">
                    <div class="form-group">
                        <input type="text" class="form-control" placeholder="What is your name:" aria-label="Name">
                    </div>
                    <div class="form-group">
                        <input type="tel" class="form-control" placeholder="Your phone number:" aria-label="Phone">
                    </div>
                    <button type="submit" class="btn btn-primary">Submit</button>
                </form>
                
                <div class="checkbox-group">
                    <input type="checkbox" id="agree1" checked>
                    <label for="agree1">I agree to the processing of personal data</label>
                </div>
            </div>
        </div>
    </section>

    <section class="repair-types">
        <div class="container">
            <h2 class="section-title">Types of repair</h2>
            
            <div class="cards-grid">
                <article class="card">
                    <img src="автобус/image.jpg" alt="Redecorating" class="card-img">
                    <div class="card-content">
                        <h3>Redecorating</h3>
                        <ul>
                            <li>Dismantling of old coatings</li>
                            <li>Wallpapering</li>
                            <li>Painting walls and ceilings</li>
                            <li>Laying flooring</li>
                            <li>Replacing plumbing</li>
                        </ul>
                        <span class="card-price">FROM 900 RUB/M2</span>
                    </div>
                </article>
                
                <article class="card">
                    <img src="автобус/Mask Group.png" alt="Overhaul" class="card-img">
                    <div class="card-content">
                        <h3>Overhaul</h3>
                        <ul>
                            <li>Dismantling of old coatings</li>
                            <li>Wallpapering</li>
                            <li>Painting walls and ceilings</li>
                            <li>Laying flooring</li>
                            <li>Replacing plumbing</li>
                            <li>Replacing windows and doors</li>
                        </ul>
                        <span class="card-price">FROM 1800 RUB/M2</span>
                    </div>
                </article>
                
                <article class="card">
                    <img src="автобус/Mask Group (1).png" alt="Designer Repair" class="card-img">
                    <div class="card-content">
                        <h3>Designer Repairr</h3>
                        <ul>
                            <li>Dismantling of old coatings</li>
                            <li>Wallpapering</li>
                            <li>Painting walls and ceilings</li>
                            <li>Laying flooring</li>
                            <li>Replacing plumbing</li>
                            <li>Replacing windows and doors</li>
                            <li>Furniture assembly</li>
                        </ul>
                        <span class="card-price">FROM 4000 RUB/M2</span>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <section class="advantages">
        <div class="container">
            <div class="advantages-wrapper">
                <div>
                    <h2 class="section-title section-title-left">We realize your<br>wildest fantasies</h2>
                    <ul class="advantages-list">
                        <li>
                            <div class="adv-num">01</div>
                            <div class="adv-text">
                                <h4>Fast repair</h4>
                                <p>We complete the work 10-20% faster than competitors.</p>
                            </div>
                        </li>
                        <li>
                            <div class="adv-num">02</div>
                            <div class="adv-text">
                                <h4>Turnkey finishing</h4>
                                <p>We will select materials and complete the design.</p>
                            </div>
                        </li>
                        <li>
                            <div class="adv-num">03</div>
                            <div class="adv-text">
                                <h4>Fixed cost</h4>
                                <p>The price in the contract will not change.</p>
                            </div>
                        </li>
                        <li>
                            <div class="adv-num">04</div>
                            <div class="adv-text">
                                <h4>Guarantee</h4>
                                <p>We provide a guarantee for all types of work.</p>
                            </div>
                        </li>
                    </ul>
                </div>
                
                <div class="advantages-form">
                    <h3>Leave a request</h3>
                    <form>
                        <div class="form-group">
                            <input type="text" class="form-control" placeholder="Your name:" required>
                        </div>
                        <div class="form-group">
                            <input type="tel" class="form-control" placeholder="Your phone number:" required>
                        </div>
                        <div class="checkbox-group">
                            <input type="checkbox" id="agree2" checked>
                            <label for="agree2">I agree to the processing of personal data</label>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">Submit</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <section class="portfolio">
        <div class="portfolio-text">
            <h2>We realize your<br>wildest fantasies</h2>
            <ul>
                <li><a href="#" class="active">American classic</a></li>
                <li><a href="#">Empire</a></li>
                <li><a href="#">Classical</a></li>
                <li><a href="#">Loft</a></li>
                <li><a href="#">Minimalism</a></li>
                <li><a href="#">Provence</a></li>
                <li><a href="#">Romanticism</a></li>
                <li><a href="#">Scandinavian style</a></li>
                <li><a href="#">Mediterranean style</a></li>
                <li><a href="#">High-tech</a></li>
            </ul>
        </div>
        <div class="portfolio-grid">
            <img src="автобус/Mask Group (2).png" alt="Interior 1">
            <img src="автобус/image 5.png" alt="Interior 2">
            <img src="автобус/Mask Group (3).png" alt="Interior 3">
            <img src="автобус/Mask Group (4).png" alt="Interior 4">
        </div>
    </section>

    <section class="reviews">
        <div class="container">
            <h2 class="section-title">Reviews</h2>
            <p class="reviews-subtitle">80% of our customers recommend us to their friends and family.</p>
            
            <div class="cards-grid">
                <article class="review-card">
                    <div class="review-header">
                        <img src="автобус/Mask Group.svg" alt="User">
                        <div>
                            <h4>Fedosova Maria</h4>
                            <p>Konstantinovskaya</p>
                        </div>
                    </div>
                    <p class="review-text">"I want to thank the guys for their work. We put your shower part in repair. I am very grateful that I referred to the repair as to my own. Great thanks I express the project to Georgia for its professionalism and approach. The repair process was turned out in terms, faster than anticipated."</p>
                    <div class="review-stars">
                        <span>★</span><span>★</span><span>★</span><span>★</span><span>★</span>
                    </div>
                    <div class="review-contacts">
                        <span>40 M2 | 48 DAYS</span>
                    </div>
                </article>

                <article class="review-card">
                    <div class="review-header">
                        <img src="автобус/Mask Group (5).png" alt="User">
                        <div>
                            <h4>Afanasyev Sergey Alexandrovich</h4>
                        </div>
                    </div>
                    <p class="review-text">"I want to thank the guys for their work. We put your shower part in repair. I am very grateful that I referred to the repair as to my own. Great thanks I express the project 
to Georgia for its professionalism and approach.
The repair process was turned out in terms, faster than anticipated. Team mobile and professional. Works performed qualitatively without comments. Quality satisfied. Prices democratic. I recommend these masters."</p>
                    <div class="review-stars">
                        <span>★</span><span>★</span><span>★</span><span>★</span><span>★</span>
                    </div>
                    <div class="review-contacts">
                        <span>90 M2 | 128 DAYS</span>
                    </div>
                </article>

                <article class="review-card">
                    <div class="review-header">
                        <img src="автобус/Mask Group (1).svg" alt="User">
                        <div>
                            <h4>Kiriev Egor Leonidovich</h4>
                        </div>
                    </div>
                    <p class="review-text">"I want to thank the guys for their work. We put your shower part in repair. I am very grateful that I referred to the repair as to my own. Great thanks I express the project 
to Georgia for its professionalism and approach.
The repair process was turned out in terms, faster than anticipated. Team mobile and professional. Works performed qualitatively without comments. Quality satisfied. Prices democratic. I recommend these masters."</p>
                    <div class="review-stars">
                        <span>★</span><span>★</span><span>★</span><span>★</span><span>★</span>
                    </div>
                    <div class="review-contacts">
                        <span>56 M2 | 86 DAYS</span>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <section class="contact-section">
        <div class="container">
            <div class="contact-form-wrapper">
                <h2 class="section-title">Have any questions?</h2>
                <form>
                    <div class="form-group">
                        <input type="text" class="form-control" placeholder="Name" required>
                    </div>
                    <div class="form-group">
                        <input type="tel" class="form-control" placeholder="Phone" required>
                    </div>
                    <div class="form-group">
                        <input type="email" class="form-control" placeholder="Email" required>
                    </div>
                    <div class="checkbox-group" style="justify-content: center;">
                        <input type="checkbox" id="agree3" checked>
                        <label for="agree3">I agree to the processing of personal data</label>
                    </div>
                    <button type="submit" class="btn btn-primary" style="width: 100%;">Submit</button>
                </form>
                <div style="margin-top: 40px;">
                    <p style="font-size: 16px; font-weight: bold; color: var(--accent);">Rostov-on-Don, Nansen St., 239 Shopping Center Decorum Tel +7 (928) 768 32 29</p>
                </div>
            </div>
        </div>
    </section>

    <section class="map-wrapper">
        <img src="автобус/Mask Group (6).png" alt="Map">
    </section>

    <footer>
        <div class="container footer-inner">
            <div class="logo">IC "REPAIR DESIGN PROJECT"</div>
            <div class="footer-links">
                <a href="#">Home</a>
                <a href="#">Projects</a>
                <a href="#">Measurement</a>
                <a href="#">Team</a>
                <a href="#">Reviews</a>
                <a href="#">Contacts</a>
            </div>
            <button class="btn btn-primary">Request a call</button>
        </div>
    </footer>

</body>
</html># -
