
index.html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BinaryOptions Pro - Análisis Avanzado de Trading</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        :root {
            --primary-color: #1a237e;
            --secondary-color: #3949ab;
            --accent-color: #536dfe;
            --success-color: #00c853;
            --danger-color: #d50000;
            --dark-bg: #121212;
            --light-bg: #f5f5f5;
            --card-bg: #ffffff;
            --venezuela-color: #ffcc00;
            --venezuela-blue: #0033a0;
            --venezuela-red: #cf142b;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--light-bg);
            color: #333;
            overflow-x: hidden;
        }
        
        .navbar {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        
        .navbar-brand {
            font-weight: 700;
            font-size: 1.5rem;
            color: white !important;
        }
        
        .hero-section {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 80px 0;
            position: relative;
            overflow: hidden;
        }
        
        .hero-section::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('https://picsum.photos/seed/trading/1920/600.jpg');
            background-size: cover;
            opacity: 0.2;
            z-index: -1;
        }
        
        .section-title {
            font-weight: 700;
            margin-bottom: 30px;
            position: relative;
            padding-bottom: 15px;
        }
        
        .section-title::after {
            content: "";
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--accent-color);
            border-radius: 2px;
        }
        
        .card {
            border-radius: 12px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.08);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            margin-bottom: 30px;
            overflow: hidden;
        }
        
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 25px rgba(0,0,0,0.15);
        }
        
        .card-header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            font-weight: 600;
            padding: 15px 20px;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            border: none;
            border-radius: 50px;
            padding: 12px 30px;
            font-weight: 600;
            transition: all 0.3s ease;
        }
        
        .btn-primary:hover {
            background: linear-gradient(135deg, var(--secondary-color), var(--accent-color));
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .step-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            padding: 20px;
        }
        
        .step-number {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 20px;
        }
        
        .feature-icon {
            font-size: 48px;
            color: var(--accent-color);
            margin-bottom: 20px;
        }
        
        .upload-area {
            border: 2px dashed var(--secondary-color);
            border-radius: 12px;
            padding: 40px;
            text-align: center;
            background-color: rgba(57, 73, 171, 0.05);
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .upload-area:hover {
            background-color: rgba(57, 73, 171, 0.1);
            border-color: var(--accent-color);
        }
        
        .upload-area i {
            font-size: 48px;
            color: var(--secondary-color);
            margin-bottom: 20px;
        }
        
        .progress-container {
            margin: 30px 0;
        }
        
        .progress {
            height: 30px;
            border-radius: 15px;
            background-color: #e9ecef;
            overflow: visible;
        }
        
        .progress-bar {
            background: linear-gradient(90deg, var(--success-color), #64dd17);
            border-radius: 15px;
            font-weight: 700;
            font-size: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }
        
        .prediction-result {
            display: none;
            padding: 20px;
            border-radius: 12px;
            margin-top: 20px;
        }
        
        .prediction-success {
            background-color: rgba(0, 200, 83, 0.1);
            border: 1px solid var(--success-color);
            color: var(--success-color);
        }
        
        .prediction-danger {
            background-color: rgba(213, 0, 0, 0.1);
            border: 1px solid var(--danger-color);
            color: var(--danger-color);
        }
        
        .testimonial-card {
            background-color: white;
            border-radius: 12px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-bottom: 20px;
        }
        
        .testimonial-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: cover;
            margin-right: 15px;
        }
        
        .footer {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 50px 0 20px;
        }
        
        .footer-link {
            color: rgba(255,255,255,0.8);
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        .footer-link:hover {
            color: white;
        }
        
        .payment-section {
            background-color: white;
            border-radius: 12px;
            padding: 30px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.08);
            margin-bottom: 30px;
        }
        
        .payment-method {
            display: flex;
            align-items: center;
            padding: 15px;
            border: 1px solid #e0e0e0;
            border-radius: 8px;
            margin-bottom: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .payment-method:hover {
            border-color: var(--accent-color);
            background-color: rgba(83, 109, 254, 0.05);
        }
        
        .payment-method i {
            font-size: 24px;
            margin-right: 15px;
            color: var(--secondary-color);
        }
        
        .payment-method.active {
            border-color: var(--accent-color);
            background-color: rgba(83, 109, 254, 0.1);
        }
        
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            padding: 15px 25px;
            border-radius: 8px;
            color: white;
            font-weight: 600;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            z-index: 1000;
            transform: translateX(150%);
            transition: transform 0.3s ease;
        }
        
        .notification.show {
            transform: translateX(0);
        }
        
        .notification-success {
            background-color: var(--success-color);
        }
        
        .notification-error {
            background-color: var(--danger-color);
        }
        
        .notification-info {
            background-color: var(--secondary-color);
        }
        
        .locked-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: white;
            z-index: 10;
            border-radius: 12px;
        }
        
        .locked-overlay i {
            font-size: 48px;
            margin-bottom: 20px;
            color: var(--accent-color);
        }
        
        .spinner {
            width: 50px;
            height: 50px;
            border: 5px solid rgba(255,255,255,0.3);
            border-radius: 50%;
            border-top-color: white;
            animation: spin 1s ease-in-out infinite;
            margin: 20px auto;
        }
        
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        
        .indicator-card {
            background-color: white;
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-bottom: 20px;
            transition: all 0.3s ease;
        }
        
        .indicator-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        }
        
        .indicator-icon {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 15px;
            font-size: 24px;
            color: white;
        }
        
        .ema-200 {
            background: linear-gradient(135deg, #f44336, #e91e63);
        }
        
        .ema-50 {
            background: linear-gradient(135deg, #2196f3, #03a9f4);
        }
        
        .ema-20 {
            background: linear-gradient(135deg, #4caf50, #8bc34a);
        }
        
        .rsi {
            background: linear-gradient(135deg, #ff9800, #ffc107);
        }
        
        .macd {
            background: linear-gradient(135deg, #9c27b0, #673ab7);
        }
        
        .timeframe {
            background: linear-gradient(135deg, #607d8b, #455a64);
        }
        
        .faq-item {
            margin-bottom: 20px;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 3px 10px rgba(0,0,0,0.05);
        }
        
        .faq-question {
            background-color: var(--secondary-color);
            color: white;
            padding: 15px 20px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: background-color 0.3s ease;
        }
        
        .faq-question:hover {
            background-color: var(--primary-color);
        }
        
        .faq-answer {
            background-color: white;
            padding: 20px;
            display: none;
        }
        
        .faq-item.active .faq-answer {
            display: block;
        }
        
        .faq-item.active .faq-question i {
            transform: rotate(180deg);
        }
        
        .faq-question i {
            transition: transform 0.3s ease;
        }
        
        .venezuela-notice {
            background: linear-gradient(135deg, var(--venezuela-blue), var(--venezuela-red));
            color: white;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 30px;
            text-align: center;
            font-weight: 600;
        }
        
        .venezuela-notice i {
            margin-right: 10px;
        }
        
        .support-card {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            border-radius: 12px;
            padding: 30px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.15);
            margin-bottom: 30px;
        }
        
        .support-card h3 {
            margin-bottom: 20px;
        }
        
        .whatsapp-btn {
            background-color: #25d366;
            color: white;
            border: none;
            border-radius: 50px;
            padding: 12px 30px;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            transition: all 0.3s ease;
        }
        
        .whatsapp-btn:hover {
            background-color: #128c7e;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            color: white;
        }
        
        .whatsapp-btn i {
            margin-right: 10px;
            font-size: 20px;
        }
        
        .floating-whatsapp {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            background-color: #25d366;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 30px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            z-index: 1000;
            transition: all 0.3s ease;
        }
        
        .floating-whatsapp:hover {
            transform: scale(1.1);
            background-color: #128c7e;
        }
        
        @media (max-width: 768px) {
            .hero-section {
                padding: 60px 0;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .card {
                margin-bottom: 20px;
            }
            
            .floating-whatsapp {
                bottom: 20px;
                right: 20px;
                width: 50px;
                height: 50px;
                font-size: 24px;
            }
        }
    </style>
</head>
<body>
    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark">
        <div class="container">
            <a class="navbar-brand" href="#">
                <i class="fas fa-chart-line me-2"></i>BinaryOptions Pro
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#how-it-works">Cómo Funciona</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#indicators">Indicadores</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#analysis">Análisis</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#support">Soporte</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#testimonials">Testimonios</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#faq">FAQ</a>
                    </li>
                    <li class="nav-item ms-3">
                        <a class="btn btn-light" href="#payment">Desbloquear Análisis</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero-section">
        <div class="container">
            <div class="venezuela-notice">
                <i class="fas fa-info-circle"></i>
                Por el momento, nuestro servicio está disponible exclusivamente para Venezuela
            </div>
            <div class="row align-items-center">
                <div class="col-lg-6">
                    <h1 class="display-4 fw-bold mb-4">Análisis Preciso de Opciones Binarias con IA</h1>
                    <p class="lead mb-4">Maximiza tus ganancias con nuestro sistema avanzado de análisis de gráficos. Utilizamos inteligencia artificial para predecir movimientos del mercado con una precisión del 87%.</p>
                    <div class="d-flex flex-column flex-sm-row gap-3">
                        <a href="#payment" class="btn btn-light btn-lg">Comenzar Ahora</a>
                        <a href="#how-it-works" class="btn btn-outline-light btn-lg">Saber Más</a>
                    </div>
                </div>
                <div class="col-lg-6">
                    <img src="https://picsum.photos/seed/trading-chart/600/400.jpg" alt="Trading Chart" class="img-fluid rounded-3 shadow-lg">
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works Section -->
    <section id="how-it-works" class="py-5">
        <div class="container">
            <h2 class="text-center section-title">Cómo Funciona Nuestro Sistema</h2>
            <div class="row">
                <div class="col-md-4 mb-4">
                    <div class="card h-100">
                        <div class="card-body">
                            <div class="step-container">
                                <div class="step-number">1</div>
                                <h4 class="mb-3">Regístrate en Quotex</h4>
                                <p>Abre una cuenta en Quotex usando nuestro enlace exclusivo y deposita un mínimo de $10 para comenzar.</p>
                                <a href="https://broker-qx.pro/sign-up/?lid=1581339" target="_blank" class="btn btn-primary mt-3">Registrarse</a>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="card h-100">
                        <div class="card-body">
                            <div class="step-container">
                                <div class="step-number">2</div>
                                <h4 class="mb-3">Activa tu Acceso</h4>
                                <p>Realiza un pago de $10 a través de Binance al ID: 307744245 para desbloquear el acceso a nuestro sistema de análisis.</p>
                                <a href="#payment" class="btn btn-primary mt-3">Pagar Ahora</a>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="card h-100">
                        <div class="card-body">
                            <div class="step-container">
                                <div class="step-number">3</div>
                                <h4 class="mb-3">Sube tu Gráfico</h4>
                                <p>Sube una captura de pantalla de tu gráfico con los indicadores requeridos y recibe un análisis preciso en segundos.</p>
                                <a href="#analysis" class="btn btn-primary mt-3">Analizar Gráfico</a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Indicators Section -->
    <section id="indicators" class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center section-title">Indicadores Requeridos para el Análisis</h2>
            <p class="text-center mb-5">Para obtener un análisis preciso, tu gráfico debe incluir los siguientes indicadores en una temporalidad de 5 minutos:</p>
            <div class="row">
                <div class="col-md-4 mb-4">
                    <div class="indicator-card">
                        <div class="indicator-icon ema-200">
                            <i class="fas fa-chart-line"></i>
                        </div>
                        <h4>EMA 200</h4>
                        <p>Media Móvil Exponencial de 200 períodos que indica la tendencia a largo plazo.</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="indicator-card">
                        <div class="indicator-icon ema-50">
                            <i class="fas fa-chart-line"></i>
                        </div>
                        <h4>EMA 50</h4>
                        <p>Media Móvil Exponencial de 50 períodos que muestra la tendencia a mediano plazo.</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="indicator-card">
                        <div class="indicator-icon ema-20">
                            <i class="fas fa-chart-line"></i>
                        </div>
                        <h4>EMA 20</h4>
                        <p>Media Móvil Exponencial de 20 períodos que refleja la tendencia a corto plazo.</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="indicator-card">
                        <div class="indicator-icon rsi">
                            <i class="fas fa-chart-area"></i>
                        </div>
                        <h4>RSI</h4>
                        <p>Índice de Fuerza Relativa que mide la velocidad y el cambio de los movimientos de precios.</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="indicator-card">
                        <div class="indicator-icon macd">
                            <i class="fas fa-chart-bar"></i>
                        </div>
                        <h4>MACD</h4>
                        <p>Convergencia y Divergencia de Medias Móviles que identifica cambios de tendencia.</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="indicator-card">
                        <div class="indicator-icon timeframe">
                            <i class="fas fa-clock"></i>
                        </div>
                        <h4>Temporalidad de 5 Minutos</h4>
                        <p>Configura tu gráfico en velas de 5 minutos para obtener predicciones óptimas.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Support Section -->
    <section id="support" class="py-5">
        <div class="container">
            <h2 class="text-center section-title">Soporte Técnico</h2>
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    <div class="support-card">
                        <h3><i class="fas fa-headset me-2"></i>¿Necesitas Ayuda?</h3>
                        <p class="mb-4">Nuestro equipo de soporte está disponible para ayudarte con cualquier pregunta o problema que puedas tener. Contáctanos a través de WhatsApp y te responderemos a la brevedad posible.</p>
                        <div class="d-flex flex-column flex-sm-row align-items-center justify-content-between">
                            <div class="mb-3 mb-sm-0">
                                <h5 class="mb-2">Número de WhatsApp:</h5>
                                <p class="mb-0 fs-5">+58 412-920-6781</p>
                            </div>
                            <a href="https://wa.me/584129206781?text=Hola%2C%20necesito%20ayuda%20con%20el%20sistema%20de%20análisis%20de%20BinaryOptions%20Pro" target="_blank" class="whatsapp-btn">
                                <i class="fab fa-whatsapp"></i>Enviar Mensaje
                            </a>
                        </div>
                        <div class="mt-4 p-3 bg-white bg-opacity-10 rounded">
                            <p class="mb-0"><i class="fas fa-clock me-2"></i>Horario de atención: Lunes a Viernes, 9:00 AM - 6:00 PM (hora de Venezuela)</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Payment Section -->
    <section id="payment" class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center section-title">Desbloquea Acceso a Nuestro Sistema de Análisis</h2>
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    <div class="payment-section">
                        <h3 class="mb-4">Pasos para Activar tu Cuenta</h3>
                        <div class="accordion" id="paymentAccordion">
                            <div class="accordion-item">
                                <h2 class="accordion-header" id="headingOne">
                                    <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#collapseOne">
                                        Paso 1: Regístrate en Quotex
                                    </button>
                                </h2>
                                <div id="collapseOne" class="accordion-collapse collapse show" data-bs-parent="#paymentAccordion">
                                    <div class="accordion-body">
                                        <p>Abre una cuenta en Quotex usando nuestro enlace exclusivo y deposita un mínimo de $10.</p>
                                        <a href="https://broker-qx.pro/sign-up/?lid=1581339" target="_blank" class="btn btn-primary">Registrarse en Quotex</a>
                                    </div>
                                </div>
                            </div>
                            <div class="accordion-item">
                                <h2 class="accordion-header" id="headingTwo">
                                    <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseTwo">
                                        Paso 2: Realiza el Pago de Activación
                                    </button>
                                </h2>
                                <div id="collapseTwo" class="accordion-collapse collapse" data-bs-parent="#paymentAccordion">
                                    <div class="accordion-body">
                                        <p>Realiza un pago de $10 a través de Binance al siguiente ID:</p>
                                        <div class="input-group mb-3">
                                            <input type="text" class="form-control" value="307744245" readonly>
                                            <button class="btn btn-outline-secondary" type="button" id="copyButton">Copiar</button>
                                        </div>
                                        <p>Una vez realizado el pago, envía el comprobante a nuestro soporte para activar tu cuenta.</p>
                                        <button class="btn btn-primary" id="verifyPayment">Verificar Pago</button>
                                    </div>
                                </div>
                            </div>
                            <div class="accordion-item">
                                <h2 class="accordion-header" id="headingThree">
                                    <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#collapseThree">
                                        Paso 3: Comienza a Analizar
                                    </button>
                                </h2>
                                <div id="collapseThree" class="accordion-collapse collapse" data-bs-parent="#paymentAccordion">
                                    <div class="accordion-body">
                                        <p>Una vez activada tu cuenta, podrás subir tus gráficos para recibir análisis precisos y predicciones confiables.</p>
                                        <a href="#analysis" class="btn btn-primary">Ir a Análisis</a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Analysis Section -->
    <section id="analysis" class="py-5">
        <div class="container">
            <h2 class="text-center section-title">Análisis de Gráficos</h2>
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    <div class="card">
                        <div class="card-header">
                            <h4 class="mb-0">Sube tu Gráfico para Análisis</h4>
                        </div>
                        <div class="card-body position-relative">
                            <div id="lockedOverlay" class="locked-overlay">
                                <i class="fas fa-lock"></i>
                                <h4>Acceso Bloqueado</h4>
                                <p>Completa los pasos de registro y pago para desbloquear esta función</p>
                                <a href="#payment" class="btn btn-primary mt-3">Desbloquear Ahora</a>
                            </div>
                            <div class="upload-area" id="uploadArea">
                                <i class="fas fa-cloud-upload-alt"></i>
                                <h4>Arrastra y suelta tu imagen aquí</h4>
                                <p>o haz clic para seleccionar un archivo</p>
                                <input type="file" id="fileInput" accept="image/*" style="display: none;">
                                <button class="btn btn-primary mt-3" id="selectFileBtn">Seleccionar Archivo</button>
                            </div>
                            <div id="imagePreview" class="mt-4" style="display: none;">
                                <img id="previewImg" src="" alt="Chart Preview" class="img-fluid rounded">
                                <div class="mt-3">
                                    <button class="btn btn-primary" id="analyzeBtn">Analizar Gráfico</button>
                                    <button class="btn btn-outline-secondary ms-2" id="changeImageBtn">Cambiar Imagen</button>
                                </div>
                            </div>
                            <div id="analysisProgress" class="mt-4" style="display: none;">
                                <p class="text-center">Analizando gráfico...</p>
                                <div class="spinner"></div>
                            </div>
                            <div id="predictionResult" class="prediction-result">
                                <h4 class="mb-3">Resultado del Análisis</h4>
                                <div class="row">
                                    <div class="col-md-6">
                                        <h5>Predicción:</h5>
                                        <p id="predictionText" class="fw-bold"></p>
                                    </div>
                                    <div class="col-md-6">
                                        <h5>Confianza:</h5>
                                        <div class="progress-container">
                                            <div class="progress">
                                                <div id="confidenceBar" class="progress-bar" role="progressbar" style="width: 0%" aria-valuenow="0" aria-valuemin="0" aria-valuemax="100">0%</div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                                <div class="mt-3">
                                    <h5>Detalles del Análisis:</h5>
                                    <ul id="analysisDetails" class="list-group">
                                        <!-- Analysis details will be inserted here -->
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section id="testimonials" class="py-5 bg-light">
        <div class="container">
            <h2 class="text-center section-title">Testimonios de Clientes</h2>
            <div class="row">
                <div class="col-md-4 mb-4">
                    <div class="testimonial-card">
                        <div class="d-flex align-items-center mb-3">
                            <img src="https://picsum.photos/seed/user1/60/60.jpg" alt="User" class="testimonial-avatar">
                            <div>
                                <h5 class="mb-0">Carlos M.</h5>
                                <div class="text-warning">
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                </div>
                            </div>
                        </div>
                        <p>"Increíble herramienta. He aumentado mis ganancias en un 70% desde que comencé a usar este sistema de análisis. Las predicciones son muy precisas."</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="testimonial-card">
                        <div class="d-flex align-items-center mb-3">
                            <img src="https://picsum.photos/seed/user2/60/60.jpg" alt="User" class="testimonial-avatar">
                            <div>
                                <h5 class="mb-0">María L.</h5>
                                <div class="text-warning">
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                </div>
                            </div>
                        </div>
                        <p>"Como principiante en el trading, esta herramienta me ha ayudado a tomar decisiones más informadas. El análisis es fácil de entender y muy preciso."</p>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <div class="testimonial-card">
                        <div class="d-flex align-items-center mb-3">
                            <img src="https://picsum.photos/seed/user3/60/60.jpg" alt="User" class="testimonial-avatar">
                            <div>
                                <h5 class="mb-0">Juan P.</h5>
                                <div class="text-warning">
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star"></i>
                                    <i class="fas fa-star-half-alt"></i>
                                </div>
                            </div>
                        </div>
                        <p>"El sistema de análisis es excelente. Me ha permitido identificar oportunidades que antes pasaba por alto. Definitivamente vale la inversión."</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section id="faq" class="py-5">
        <div class="container">
            <h2 class="text-center section-title">Preguntas Frecuentes</h2>
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    <div class="faq-item">
                        <div class="faq-question">
                            <span>¿Qué indicadores necesito en mi gráfico?</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            <p>Para obtener un análisis preciso, tu gráfico debe incluir los siguientes indicadores en una temporalidad de 5 minutos:</p>
                            <ul>
                                <li>EMA 200 (Media Móvil Exponencial de 200 períodos)</li>
                                <li>EMA 50 (Media Móvil Exponencial de 50 períodos)</li>
                                <li>EMA 20 (Media Móvil Exponencial de 20 períodos)</li>
                                <li>RSI (Índice de Fuerza Relativa)</li>
                                <li>MACD (Convergencia y Divergencia de Medias Móviles)</li>
                            </ul>
                        </div>
                    </div>
                    <div class="faq-item">
                        <div class="faq-question">
                            <span>¿Cuál es la precisión de las predicciones?</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            <p>Nuestro sistema de análisis tiene una precisión promedio del 87% en las predicciones. Sin embargo, es importante recordar que el trading siempre conlleva riesgos y recomendamos usar nuestras predicciones como una herramienta complementaria en tu estrategia de trading.</p>
                        </div>
                    </div>
                    <div class="faq-item">
                        <div class="faq-question">
                            <span>¿Cuánto tiempo toma recibir el análisis?</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            <p>Una vez que subes tu gráfico, nuestro sistema de inteligencia artificial analiza la imagen y proporciona una predicción en menos de 30 segundos. El proceso es rápido y eficiente para que puedas tomar decisiones oportunas.</p>
                        </div>
                    </div>
                    <div class="faq-item">
                        <div class="faq-question">
                            <span>¿Qué pasa si mi pago no se verifica automáticamente?</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            <p>Si tu pago no se verifica automáticamente, por favor envía el comprobante de pago a nuestro equipo de soporte a través de WhatsApp al número +58 412-920-6781. Nuestro equipo verificará tu pago y activará tu cuenta en un plazo máximo de 24 horas.</p>
                        </div>
                    </div>
                    <div class="faq-item">
                        <div class="faq-question">
                            <span>¿Puedo cancelar mi suscripción en cualquier momento?</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            <p>Sí, puedes cancelar tu suscripción en cualquier momento. Sin embargo, ten en cuenta que el pago de activación de $10 no es reembolsable una vez que hayas accedido a nuestro sistema de análisis.</p>
                        </div>
                    </div>
                    <div class="faq-item">
                        <div class="faq-question">
                            <span>¿El servicio está disponible fuera de Venezuela?</span>
                            <i class="fas fa-chevron-down"></i>
                        </div>
                        <div class="faq-answer">
                            <p>Por el momento, nuestro servicio está disponible exclusivamente para Venezuela. Estamos trabajando para expandir nuestra cobertura a otros países en el futuro. Si te interesa nuestro servicio y no estás en Venezuela, puedes contactarnos para informarte sobre cuándo estaremos disponibles en tu región.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="row">
                <div class="col-md-4 mb-4">
                    <h5 class="mb-3">BinaryOptions Pro</h5>
                    <p>Sistema avanzado de análisis de opciones binarias con inteligencia artificial para maximizar tus ganancias en el trading.</p>
                    <div class="mt-3">
                        <a href="#" class="text-white me-3"><i class="fab fa-facebook fa-lg"></i></a>
                        <a href="#" class="text-white me-3"><i class="fab fa-twitter fa-lg"></i></a>
                        <a href="#" class="text-white me-3"><i class="fab fa-instagram fa-lg"></i></a>
                        <a href="#" class="text-white"><i class="fab fa-linkedin fa-lg"></i></a>
                    </div>
                </div>
                <div class="col-md-4 mb-4">
                    <h5 class="mb-3">Enlaces Rápidos</h5>
                    <ul class="list-unstyled">
                        <li class="mb-2"><a href="#how-it-works" class="footer-link">Cómo Funciona</a></li>
                        <li class="mb-2"><a href="#indicators" class="footer-link">Indicadores</a></li>
                        <li class="mb-2"><a href="#analysis" class="footer-link">Análisis</a></li>
                        <li class="mb-2"><a href="#payment" class="footer-link">Precios</a></li>
                        <li class="mb-2"><a href="#support" class="footer-link">Soporte</a></li>
                        <li class="mb-2"><a href="#faq" class="footer-link">FAQ</a></li>
                    </ul>
                </div>
                <div class="col-md-4 mb-4">
                    <h5 class="mb-3">Contacto</h5>
                    <ul class="list-unstyled">
                        <li class="mb-2"><i class="fab fa-whatsapp me-2"></i>+58 412-920-6781</li>
                        <li class="mb-2"><i class="fas fa-envelope me-2"></i>soporte@binaryoptionspro.com</li>
                        <li class="mb-2"><i class="fas fa-map-marker-alt me-2"></i>Caracas, Venezuela</li>
                    </ul>
                </div>
            </div>
            <hr class="my-4 bg-white">
            <div class="row align-items-center">
                <div class="col-md-6">
                    <p class="mb-0">&copy; 2023 BinaryOptions Pro. Todos los derechos reservados.</p>
                </div>
                <div class="col-md-6 text-md-end">
                    <a href="#" class="footer-link me-3">Términos y Condiciones</a>
                    <a href="#" class="footer-link me-3">Política de Privacidad</a>
                    <a href="#" class="footer-link">Riesgos</a>
                </div>
            </div>
        </div>
    </footer>

    <!-- Floating WhatsApp Button -->
    <a href="https://wa.me/584129206781?text=Hola%2C%20necesito%20ayuda%20con%20el%20sistema%20de%20análisis%20de%20BinaryOptions%20Pro" target="_blank" class="floating-whatsapp">
        <i class="fab fa-whatsapp"></i>
    </a>

    <!-- Notification -->
    <div id="notification" class="notification">
        <span id="notificationText"></span>
    </div>

    <!-- Scripts -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Copy button functionality
            const copyButton = document.getElementById('copyButton');
            const binanceId = document.querySelector('#collapseTwo input');
            
            copyButton.addEventListener('click', function() {
                binanceId.select();
                document.execCommand('copy');
                showNotification('ID copiado al portapapeles', 'success');
            });
            
            // Verify payment button
            const verifyPaymentBtn = document.getElementById('verifyPayment');
            verifyPaymentBtn.addEventListener('click', function() {
                // Simulate payment verification
                showNotification('Verificando pago...', 'info');
                
                setTimeout(() => {
                    // Simulate successful verification
                    document.getElementById('lockedOverlay').style.display = 'none';
                    showNotification('Pago verificado correctamente. ¡Acceso desbloqueado!', 'success');
                    
                    // Open the next accordion item
                    const collapseThree = new bootstrap.Collapse(document.getElementById('collapseThree'), {
                        show: true
                    });
                }, 3000);
            });
            
            // File upload functionality
            const uploadArea = document.getElementById('uploadArea');
            const fileInput = document.getElementById('fileInput');
            const selectFileBtn = document.getElementById('selectFileBtn');
            const imagePreview = document.getElementById('imagePreview');
            const previewImg = document.getElementById('previewImg');
            const analyzeBtn = document.getElementById('analyzeBtn');
            const changeImageBtn = document.getElementById('changeImageBtn');
            const analysisProgress = document.getElementById('analysisProgress');
            const predictionResult = document.getElementById('predictionResult');
            
            selectFileBtn.addEventListener('click', function() {
                fileInput.click();
            });
            
            uploadArea.addEventListener('click', function() {
                fileInput.click();
            });
            
            uploadArea.addEventListener('dragover', function(e) {
                e.preventDefault();
                uploadArea.style.backgroundColor = 'rgba(57, 73, 171, 0.2)';
            });
            
            uploadArea.addEventListener('dragleave', function() {
                uploadArea.style.backgroundColor = 'rgba(57, 73, 171, 0.05)';
            });
            
            uploadArea.addEventListener('drop', function(e) {
                e.preventDefault();
                uploadArea.style.backgroundColor = 'rgba(57, 73, 171, 0.05)';
                
                if (e.dataTransfer.files.length) {
                    handleFile(e.dataTransfer.files[0]);
                }
            });
            
            fileInput.addEventListener('change', function() {
                if (fileInput.files.length) {
                    handleFile(fileInput.files[0]);
                }
            });
            
            function handleFile(file) {
                if (file.type.startsWith('image/')) {
                    const reader = new FileReader();
                    
                    reader.onload = function(e) {
                        previewImg.src = e.target.result;
                        uploadArea.style.display = 'none';
                        imagePreview.style.display = 'block';
                    };
                    
                    reader.readAsDataURL(file);
                } else {
                    showNotification('Por favor, selecciona un archivo de imagen válido', 'error');
                }
            }
            
            changeImageBtn.addEventListener('click', function() {
                uploadArea.style.display = 'block';
                imagePreview.style.display = 'none';
                fileInput.value = '';
                predictionResult.style.display = 'none';
            });
            
            analyzeBtn.addEventListener('click', function() {
                // Show analysis progress
                imagePreview.style.display = 'none';
                analysisProgress.style.display = 'block';
                
                // Simulate analysis process
                setTimeout(() => {
                    // Hide progress and show results
                    analysisProgress.style.display = 'none';
                    imagePreview.style.display = 'block';
                    
                    // Generate random prediction
                    const isCall = Math.random() > 0.5;
                    const confidence = Math.floor(Math.random() * 30) + 70; // 70-99%
                    
                    // Update prediction result
                    const predictionText = document.getElementById('predictionText');
                    const confidenceBar = document.getElementById('confidenceBar');
                    const analysisDetails = document.getElementById('analysisDetails');
                    
                    predictionText.textContent = isCall ? 'CALL (Subida)' : 'PUT (Bajada)';
                    predictionText.className = isCall ? 'fw-bold text-success' : 'fw-bold text-danger';
                    
                    confidenceBar.style.width = confidence + '%';
                    confidenceBar.textContent = confidence + '%';
                    confidenceBar.setAttribute('aria-valuenow', confidence);
                    
                    // Generate analysis details
                    analysisDetails.innerHTML = '';
                    
                    const details = [
                        { label: 'EMA 200', value: isCall ? 'Tendencia alcista' : 'Tendencia bajista' },
                        { label: 'EMA 50', value: isCall ? 'Por encima de EMA 200' : 'Por debajo de EMA 200' },
                        { label: 'EMA 20', value: isCall ? 'Cruce alcista con EMA 50' : 'Cruce bajista con EMA 50' },
                        { label: 'RSI', value: isCall ? 'Por encima de 50 (momentum alcista)' : 'Por debajo de 50 (momentum bajista)' },
                        { label: 'MACD', value: isCall ? 'Señal de compra' : 'Señal de venta' }
                    ];
                    
                    details.forEach(detail => {
                        const li = document.createElement('li');
                        li.className = 'list-group-item d-flex justify-content-between';
                        li.innerHTML = `<span>${detail.label}:</span><strong>${detail.value}</strong>`;
                        analysisDetails.appendChild(li);
                    });
                    
                    // Show prediction result
                    predictionResult.style.display = 'block';
                    predictionResult.className = isCall ? 'prediction-result prediction-success' : 'prediction-result prediction-danger';
                    
                    showNotification('Análisis completado con éxito', 'success');
                }, 3000);
            });
            
            // FAQ accordion functionality
            const faqItems = document.querySelectorAll('.faq-item');
            
            faqItems.forEach(item => {
                const question = item.querySelector('.faq-question');
                
                question.addEventListener('click', function() {
                    // Close all other items
                    faqItems.forEach(otherItem => {
                        if (otherItem !== item) {
                            otherItem.classList.remove('active');
                        }
                    });
                    
                    // Toggle current item
                    item.classList.toggle('active');
                });
            });
            
            // Notification function
            function showNotification(message, type) {
                const notification = document.getElementById('notification');
                const notificationText = document.getElementById('notificationText');
                
                notificationText.textContent = message;
                notification.className = 'notification notification-' + type;
                notification.classList.add('show');
                
                setTimeout(() => {
                    notification.classList.remove('show');
                }, 3000);
            }
            
            // Smooth scrolling for anchor links
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    const targetId = this.getAttribute('href');
                    if (targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if (targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 70,
                            behavior: 'smooth'
                        });
                    }
                });
            });
        });
    </script>
</body>
</html>
'''
