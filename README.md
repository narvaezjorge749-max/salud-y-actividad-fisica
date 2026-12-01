# salud-y-actividad-fisica
la relacion delos habitos y la salud
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VITA SCIENCE | Ciencia del Movimiento y Salud Integral</title>
    
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    
    <!-- Phosphor Icons -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>

    <style>
        /* =========================================
           VARIABLES CSS Y PALETA DE COLORES
        ========================================= */
        :root {
            --bg-primary: #F8FAFC;
            --bg-secondary: #FFFFFF;
            --bg-dark: #09151E;
            --bg-card-dark: #11222E;
            
            --brand-primary: #0F293A;
            --brand-accent: #0D9488;
            --brand-accent-hover: #0F766E;
            --brand-accent-light: #CCFBF1;
            
            --cardio-color: #E11D48;
            --cardio-bg: #FFE4E6;
            --resp-color: #0284C7;
            --resp-bg: #E0F2FE;
            --muscle-color: #D97706;
            --muscle-bg: #FEF3C7;
            
            --text-main: #0F172A;
            --text-muted: #475569;
            --text-light: #F8FAFC;
            --text-light-muted: #94A3B8;
            
            --border-color: #E2E8F0;
            --border-dark: rgba(255, 255, 255, 0.1);
            
            --radius-sm: 10px;
            --radius-md: 16px;
            --radius-lg: 24px;
            --radius-full: 9999px;
            
            --shadow-sm: 0 4px 6px -1px rgba(15, 23, 42, 0.04);
            --shadow-md: 0 12px 24px -4px rgba(15, 23, 42, 0.08);
            --shadow-lg: 0 24px 48px -12px rgba(15, 23, 42, 0.14);
            
            --transition: all 0.35s cubic-bezier(0.16, 1, 0.3, 1);
            --container-width: 1180px;
        }

        /* =========================================
           RESET Y BASE (MOBILE FIRST)
        ========================================= */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-primary);
            color: var(--text-main);
            line-height: 1.65;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        h1, h2, h3, h4, .font-heading {
            font-family: 'Plus Jakarta Sans', sans-serif;
            line-height: 1.2;
            letter-spacing: -0.02em;
            color: var(--brand-primary);
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        .container {
            width: 100%;
            max-width: var(--container-width);
            margin: 0 auto;
            padding: 0 1.5rem;
        }

        /* =========================================
           COMPONENTES UI
        ========================================= */
        .badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.45rem 1rem;
            background-color: var(--brand-accent-light);
            color: var(--brand-accent-hover);
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 700;
            font-size: 0.78rem;
            text-transform: uppercase;
            letter-spacing: 0.06em;
            border-radius: var(--radius-full);
            margin-bottom: 1.25rem;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.6rem;
            padding: 0.9rem 1.75rem;
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 700;
            font-size: 0.95rem;
            border-radius: var(--radius-full);
            border: none;
            cursor: pointer;
            transition: var(--transition);
        }

        .btn-primary {
            background-color: var(--brand-accent);
            color: #FFFFFF;
            box-shadow: 0 10px 25px -5px rgba(13, 148, 136, 0.35);
        }

        .btn-primary:hover {
            background-color: var(--brand-accent-hover);
            transform: translateY(-2px);
        }

        .btn-secondary {
            background-color: var(--bg-secondary);
            color: var(--brand-primary);
            border: 1px solid var(--border-color);
            box-shadow: var(--shadow-sm);
        }

        .btn-secondary:hover {
            border-color: var(--brand-primary);
            transform: translateY(-2px);
        }

        /* =========================================
           HEADER / NAVEGACIÓN
        ========================================= */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            background: rgba(248, 250, 252, 0.88);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border-bottom: 1px solid rgba(226, 232, 240, 0.8);
        }

        .nav-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: 76px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.6rem;
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 800;
            font-size: 1.25rem;
            color: var(--brand-primary);
        }

        .logo-icon {
            width: 36px;
            height: 36px;
            background: linear-gradient(135deg, var(--brand-primary), var(--brand-accent));
            color: white;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.25rem;
        }

        .nav-links {
            display: none;
            gap: 2rem;
            align-items: center;
        }

        .nav-links a {
            font-weight: 500;
            font-size: 0.92rem;
            color: var(--text-muted);
            transition: var(--transition);
        }

        .nav-links a:hover {
            color: var(--brand-accent);
        }

        .mobile-menu-btn {
            background: none;
            border: none;
            font-size: 1.75rem;
            color: var(--brand-primary);
            cursor: pointer;
            display: flex;
        }

        .mobile-nav {
            position: fixed;
            top: 76px;
            left: 0;
            width: 100%;
            background: var(--bg-secondary);
            padding: 1.5rem;
            border-bottom: 1px solid var(--border-color);
            box-shadow: var(--shadow-lg);
            display: flex;
            flex-direction: column;
            gap: 1.15rem;
            transform: translateY(-150%);
            opacity: 0;
            transition: var(--transition);
            z-index: 999;
        }

        .mobile-nav.active {
            transform: translateY(0);
            opacity: 1;
        }

        /* =========================================
           HERO SECTION & SIMULADOR INTERACTIVO
        ========================================= */
        .hero {
            padding: 8.5rem 0 5rem;
            background: 
                radial-gradient(circle at 85% 20%, rgba(13, 148, 136, 0.12) 0%, transparent 45%),
                radial-gradient(circle at 15% 75%, rgba(2, 132, 199, 0.08) 0%, transparent 50%);
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 3rem;
            align-items: center;
        }

        .hero-title {
            font-size: 2.35rem;
            font-weight: 800;
            margin-bottom: 1.25rem;
        }

        .hero-title span {
            background: linear-gradient(135deg, var(--brand-accent), #0284C7);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-subtitle {
            font-size: 1.08rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
            max-width: 560px;
        }

        .hero-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
        }

        /* Simulador de Respuesta Fisiológica */
        .simulator-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 1.75rem;
            box-shadow: var(--shadow-lg);
        }

        .sim-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.25rem;
            padding-bottom: 0.85rem;
            border-bottom: 1px solid var(--border-color);
        }

        .sim-title {
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 700;
            font-size: 0.95rem;
            color: var(--brand-primary);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .sim-controls {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 0.5rem;
            background: var(--bg-primary);
            padding: 0.35rem;
            border-radius: var(--radius-full);
            margin-bottom: 1.5rem;
            border: 1px solid var(--border-color);
        }

        .sim-btn {
            padding: 0.55rem 0.75rem;
            border: none;
            border-radius: var(--radius-full);
            background: transparent;
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 700;
            font-size: 0.82rem;
            color: var(--text-muted);
            cursor: pointer;
            transition: var(--transition);
        }

        .sim-btn.active {
            background: var(--brand-primary);
            color: #FFFFFF;
            box-shadow: var(--shadow-sm);
        }

        .sim-metrics {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
            margin-bottom: 1.25rem;
        }

        .sim-box {
            background: var(--bg-primary);
            padding: 1.1rem;
            border-radius: var(--radius-md);
            border: 1px solid var(--border-color);
        }

        .sim-box-label {
            font-size: 0.78rem;
            color: var(--text-muted);
            display: flex;
            align-items: center;
            gap: 0.35rem;
            margin-bottom: 0.35rem;
        }

        .sim-box-value {
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-size: 1.55rem;
            font-weight: 800;
            color: var(--brand-primary);
        }

        .sim-box-unit {
            font-size: 0.8rem;
            font-weight: 600;
            color: var(--text-muted);
        }

        .sim-explanation {
            background: var(--brand-accent-light);
            color: var(--brand-accent-hover);
            padding: 0.9rem 1.1rem;
            border-radius: var(--radius-md);
            font-size: 0.875rem;
            font-weight: 500;
            line-height: 1.5;
        }

        /* =========================================
           SECCIONES GENERALES
        ========================================= */
        .section {
            padding: 5.5rem 0;
        }

        .section-header {
            text-align: center;
            max-width: 700px;
            margin: 0 auto 3.5rem;
        }

        .section-title {
            font-size: 1.95rem;
            font-weight: 800;
            margin-bottom: 0.85rem;
        }

        .section-desc {
            color: var(--text-muted);
            font-size: 1.02rem;
        }

        /* =========================================
           SISTEMAS FISIOLÓGICOS (3 CARDS)
        ========================================= */
        .systems-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.75rem;
        }

        .system-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 2rem;
            box-shadow: var(--shadow-sm);
            transition: var(--transition);
        }

        .system-card:hover {
            transform: translateY(-6px);
            box-shadow: var(--shadow-lg);
        }

        .system-icon {
            width: 54px;
            height: 54px;
            border-radius: var(--radius-md);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.75rem;
            margin-bottom: 1.35rem;
        }

        .cardio-theme .system-icon { background: var(--cardio-bg); color: var(--cardio-color); }
        .resp-theme .system-icon { background: var(--resp-bg); color: var(--resp-color); }
        .muscle-theme .system-icon { background: var(--muscle-bg); color: var(--muscle-color); }

        .system-card h3 {
            font-size: 1.3rem;
            margin-bottom: 0.5rem;
        }

        .system-components {
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--brand-accent);
            margin-bottom: 1rem;
            display: block;
        }

        .system-card p {
            color: var(--text-muted);
            font-size: 0.94rem;
            margin-bottom: 1.25rem;
        }

        .system-highlight {
            background: var(--bg-primary);
            padding: 0.9rem 1rem;
            border-radius: var(--radius-sm);
            font-size: 0.875rem;
            border-left: 3px solid var(--brand-accent);
        }

        .cardio-theme .system-highlight { border-left-color: var(--cardio-color); }
        .resp-theme .system-highlight { border-left-color: var(--resp-color); }
        .muscle-theme .system-highlight { border-left-color: var(--muscle-color); }

        /* =========================================
           PREGUNTAS CLAVE (ACORDEÓN INTERACTIVO)
        ========================================= */
        .faq-section {
            background-color: var(--bg-secondary);
            border-top: 1px solid var(--border-color);
            border-bottom: 1px solid var(--border-color);
        }

        .faq-container {
            max-width: 820px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .faq-item {
            background: var(--bg-primary);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
            overflow: hidden;
            transition: var(--transition);
        }

        .faq-item.active {
            border-color: var(--brand-accent);
            box-shadow: var(--shadow-md);
            background: #FFFFFF;
        }

        .faq-question {
            width: 100%;
            padding: 1.35rem 1.5rem;
            background: none;
            border: none;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            text-align: left;
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 700;
            font-size: 1.05rem;
            color: var(--brand-primary);
            cursor: pointer;
        }

        .faq-icon {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background: var(--brand-accent-light);
            color: var(--brand-accent-hover);
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            transition: var(--transition);
        }

        .faq-item.active .faq-icon {
            background: var(--brand-accent);
            color: #FFFFFF;
            transform: rotate(180deg);
        }

        .faq-answer {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.4s ease, padding 0.4s ease;
            padding: 0 1.5rem;
            color: var(--text-muted);
            font-size: 0.96rem;
        }

        .faq-item.active .faq-answer {
            max-height: 260px;
            padding: 0 1.5rem 1.5rem;
        }

        /* =========================================
           SALUD INTEGRAL VS FACTORES DE RIESGO
        ========================================= */
        .integral-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 2rem;
        }

        .pillar-box {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 2.25rem;
            box-shadow: var(--shadow-sm);
        }

        .pillar-box.risk-box {
            background: var(--bg-dark);
            color: var(--text-light);
            border-color: var(--border-dark);
        }

        .pillar-box.risk-box h3 {
            color: #FFFFFF;
        }

        .pillar-list {
            display: flex;
            flex-direction: column;
            gap: 1.25rem;
            margin-top: 1.5rem;
        }

        .pillar-item {
            display: flex;
            gap: 1rem;
            align-items: flex-start;
        }

        .pillar-item i {
            font-size: 1.4rem;
            margin-top: 0.15rem;
            flex-shrink: 0;
        }

        .pillar-box:not(.risk-box) .pillar-item i {
            color: var(--brand-accent);
        }

        .pillar-box.risk-box .pillar-item i {
            color: #FB7185;
        }

        .pillar-item strong {
            display: block;
            font-family: 'Plus Jakarta Sans', sans-serif;
            margin-bottom: 0.2rem;
        }

        .pillar-box.risk-box p {
            color: var(--text-light-muted);
            font-size: 0.92rem;
        }

        .pillar-box:not(.risk-box) p {
            color: var(--text-muted);
            font-size: 0.92rem;
        }

        /* =========================================
           AUTOCUIDADO Y EVALUACIÓN PERSONAL
        ========================================= */
        .selfcare-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.75rem;
        }

        .care-card {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 2rem;
            box-shadow: var(--shadow-sm);
        }

        .care-step {
            display: inline-block;
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 800;
            font-size: 0.8rem;
            color: var(--brand-accent);
            background: var(--brand-accent-light);
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-full);
            margin-bottom: 1rem;
        }

        .care-card h3 {
            font-size: 1.22rem;
            margin-bottom: 1rem;
        }

        .checklist {
            display: flex;
            flex-direction: column;
            gap: 0.85rem;
        }

        .checklist li {
            display: flex;
            align-items: flex-start;
            gap: 0.65rem;
            font-size: 0.92rem;
            color: var(--text-muted);
        }

        .checklist li i {
            color: var(--brand-accent);
            font-size: 1.15rem;
            margin-top: 0.15rem;
            flex-shrink: 0;
        }

        /* =========================================
           FOOTER
        ========================================= */
        footer {
            background-color: var(--bg-dark);
            color: var(--text-light-muted);
            padding: 4rem 0 2rem;
        }

        .footer-content {
            display: flex;
            flex-direction: column;
            gap: 2rem;
            padding-bottom: 2.5rem;
            border-bottom: 1px solid var(--border-dark);
        }

        .footer-links {
            display: flex;
            flex-wrap: wrap;
            gap: 1.5rem;
        }

        .footer-links a:hover {
            color: #2DD4BF;
        }

        .footer-bottom {
            padding-top: 1.75rem;
            font-size: 0.85rem;
            display: flex;
            flex-direction: column;
            gap: 0.75rem;
        }

        /* =========================================
           ANIMACIONES SCROLL REVEAL
        ========================================= */
        .reveal {
            opacity: 0;
            transform: translateY(24px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }

        .reveal.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* =========================================
           MEDIA QUERIES (DESKTOP)
        ========================================= */
        @media (min-width: 768px) {
            .hero-title { font-size: 3.1rem; }
            .systems-grid { grid-template-columns: repeat(3, 1fr); }
            .integral-grid { grid-template-columns: 1fr 1fr; }
            .selfcare-grid { grid-template-columns: repeat(3, 1fr); }
            .footer-content {
                flex-direction: row;
                justify-content: space-between;
                align-items: center;
            }
            .footer-bottom {
                flex-direction: row;
                justify-content: space-between;
            }
        }

        @media (min-width: 1024px) {
            .nav-links { display: flex; }
            .mobile-menu-btn { display: none; }
            .hero-grid { grid-template-columns: 1.1fr 0.9fr; }
            .hero-title { font-size: 3.45rem; }
            .section-title { font-size: 2.35rem; }
        }
    </style>
</head>
<body>

    <!-- NAVEGACIÓN -->
    <header>
        <div class="container nav-container">
            <a href="#" class="logo">
                <div class="logo-icon">
                    <i class="ph-bold ph-heartbeat"></i>
                </div>
                <span>VITA<span style="color: var(--brand-accent);">SCIENCE</span></span>
            </a>

            <nav class="nav-links">
                <a href="#fisiologia">Fisiología del Ejercicio</a>
                <a href="#preguntas">Preguntas Clave</a>
                <a href="#salud-integral">Salud Integral</a>
                <a href="#autocuidado">Autocuidado</a>
            </nav>

            <button class="mobile-menu-btn" id="mobileMenuBtn" aria-label="Abrir menú">
                <i class="ph ph-list"></i>
            </button>
        </div>

        <div class="mobile-nav" id="mobileNav">
            <a href="#fisiologia" class="mobile-link">Fisiología del Ejercicio</a>
            <a href="#preguntas" class="mobile-link">Preguntas Clave</a>
            <a href="#salud-integral" class="mobile-link">Salud Integral</a>
            <a href="#autocuidado" class="mobile-link">Autocuidado</a>
        </div>
    </header>

    <!-- HERO SECTION CON SIMULADOR INTERACTIVO -->
    <section class="hero">
        <div class="container hero-grid">
            <div class="reveal">
                <div class="badge">
                    <i class="ph-fill ph-activity"></i>
                    Educación en Salud & Movimiento
                </div>
                <h1 class="hero-title">
                    Ciencia del movimiento y <span>salud integral.</span>
                </h1>
                <p class="hero-subtitle">
                    Comprende cómo responden tus sistemas cardiovascular, respiratorio y muscular al ejercicio, y descubre cómo la alimentación, el descanso y la actividad física protegen tu bienestar.
                </p>
                <div class="hero-actions">
                    <a href="#fisiologia" class="btn btn-primary">
                        Explorar sistemas del cuerpo
                        <i class="ph-bold ph-arrow-down"></i>
                    </a>
                    <a href="#preguntas" class="btn btn-secondary">
                        Ver preguntas clave
                    </a>
                </div>
            </div>

            <!-- Simulador Fisiológico Interactivo -->
            <div class="simulator-card reveal">
                <div class="sim-header">
                    <div class="sim-title">
                        <i class="ph-fill ph-pulse" style="color: var(--cardio-color); font-size: 1.25rem;"></i>
                        Simulador: Respuesta al Movimiento
                    </div>
                    <span style="font-size: 0.75rem; font-weight: 700; color: var(--brand-accent);">Interactivo</span>
                </div>

                <div class="sim-controls">
                    <button class="sim-btn active" data-state="reposo">Sentado (Reposo)</button>
                    <button class="sim-btn" data-state="caminar">Caminar</button>
                    <button class="sim-btn" data-state="correr">Correr</button>
                </div>

                <div class="sim-metrics">
                    <div class="sim-box">
                        <div class="sim-box-label">
                            <i class="ph-fill ph-heart" style="color: var(--cardio-color);"></i> Ritmo Cardíaco
                        </div>
                        <div class="sim-box-value">
                            <span id="bpmValue">70</span> <span class="sim-box-unit">lpm</span>
                        </div>
                    </div>
                    <div class="sim-box">
                        <div class="sim-box-label">
                            <i class="ph-fill ph-wind" style="color: var(--resp-color);"></i> Respiración
                        </div>
                        <div class="sim-box-value">
                            <span id="respValue">14</span> <span class="sim-box-unit">resp/min</span>
                        </div>
                    </div>
                </div>

                <div class="sim-explanation" id="simText">
                    <strong>Estado basal:</strong> Tu corazón bombea con calma y tus pulmones realizan respiraciones suaves. Los músculos consumen energía mínima para mantener la postura.
                </div>
            </div>
        </div>
    </section>

    <!-- RESPUESTA FISIOLÓGICA DEL CUERPO AL EJERCICIO -->
    <section id="fisiologia" class="section">
        <div class="container">
            <div class="section-header reveal">
                <div class="badge">
                    <i class="ph-fill ph-person-simple-run"></i>
                    Fisiología en Acción
                </div>
                <h2 class="section-title">Respuesta fisiológica del cuerpo al ejercicio</h2>
                <p class="section-desc">
                    Cuando inicias una actividad física, tres sistemas principales trabajan en perfecta coordinación para suministrar oxígeno y energía a tus células.
                </p>
            </div>

            <div class="systems-grid">
                <!-- Sistema Cardiovascular -->
                <div class="system-card cardio-theme reveal">
                    <div class="system-icon">
                        <i class="ph-duotone ph-heart"></i>
                    </div>
                    <h3>Sistema Cardiovascular</h3>
                    <span class="system-components">Corazón, sangre y vasos sanguíneos</span>
                    <p>
                        Actúa como la red de transporte del organismo. Al moverte, los vasos sanguíneos que van hacia los músculos se dilatan para permitir un mayor flujo de sangre oxigenada y nutrientes.
                    </p>
                    <div class="system-highlight">
                        <strong>¿Qué pasa con el ritmo cardíaco?</strong> Aumenta proporcionalmente a la intensidad del esfuerzo para bombear más sangre por minuto hacia los tejidos activos.
                    </div>
                </div>

                <!-- Sistema Respiratorio -->
                <div class="system-card resp-theme reveal">
                    <div class="system-icon">
                        <i class="ph-duotone ph-wind"></i>
                    </div>
                    <h3>Sistema Respiratorio</h3>
                    <span class="system-components">Pulmones, vías aéreas y alvéolos</span>
                    <p>
                        Se encarga del intercambio gaseoso: capta el oxígeno del aire hacia la sangre y expulsa el dióxido de carbono ($CO_2$) producido como desecho metabólico durante el movimiento.
                    </p>
                    <div class="system-highlight">
                        <strong>¿Por qué respiramos más rápido?</strong> Porque los músculos demandan más oxígeno para producir energía y requieren eliminar rápidamente el exceso de $CO_2$.
                    </div>
                </div>

                <!-- Sistema Muscular -->
                <div class="system-card muscle-theme reveal">
                    <div class="system-icon">
                        <i class="ph-duotone ph-barbell"></i>
                    </div>
                    <h3>Sistema Muscular</h3>
                    <span class="system-components">Fibras musculares, tendones y articulaciones</span>
                    <p>
                        Transforma la energía química en fuerza y movimiento mediante ciclos de contracción y relajación coordinados por el sistema nervioso.
                    </p>
                    <div class="system-highlight">
                        <strong>¿Qué necesitan para funcionar bien?</strong> Glucosa (carbohidratos), ácidos grasos, oxígeno constante, hidratación y proteínas para reparar sus fibras tras el ejercicio.
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- PREGUNTAS CLAVE (ACORDEÓN) -->
    <section id="preguntas" class="section faq-section">
        <div class="container">
            <div class="section-header reveal">
                <div class="badge">
                    <i class="ph-fill ph-question"></i>
                    Guía de Comprensión
                </div>
                <h2 class="section-title">Preguntas clave sobre tu cuerpo y hábitos</h2>
                <p class="section-desc">
                    Haz clic en cada pregunta para descubrir la explicación científica detrás de las señales más comunes de tu cuerpo.
                </p>
            </div>

            <div class="faq-container reveal">
                <div class="faq-item active">
                    <button class="faq-question">
                        <span>1. ¿Qué le ocurre a mi corazón cuando paso de estar sentado a caminar o correr?</span>
                        <div class="faq-icon"><i class="ph-bold ph-caret-down"></i></div>
                    </button>
                    <div class="faq-answer">
                        Al levantarte y empezar a caminar o correr, el sistema nervioso envía señales inmediatas para acelerar los latidos (de unos 60–80 latidos por minuto en reposo hasta 120–170+ según la intensidad) y aumentar el volumen de sangre expulsado en cada latido. Esto garantiza que los músculos reciban suficiente oxígeno de forma continua.
                    </div>
                </div>

                <div class="faq-item">
                    <button class="faq-question">
                        <span>2. ¿Por qué siento que me falta el aire después de hacer deporte?</span>
                        <div class="faq-icon"><i class="ph-bold ph-caret-down"></i></div>
                    </button>
                    <div class="faq-answer">
                        Durante el esfuerzo intenso se genera una "deuda de oxígeno". Al detenerte, tus pulmones y tu corazón siguen trabajando a un ritmo elevado durante varios minutos para reponer las reservas de oxígeno en sangre y músculos, estabilizar la temperatura corporal y eliminar el dióxido de carbono acumulado.
                    </div>
                </div>

                <div class="faq-item">
                    <button class="faq-question">
                        <span>3. ¿De qué se alimentan mis músculos cuando se mueven?</span>
                        <div class="faq-icon"><i class="ph-bold ph-caret-down"></i></div>
                    </button>
                    <div class="faq-answer">
                        Los músculos utilizan principalmente dos fuentes de combustible: el <strong>glucógeno</strong> (almacenado a partir de los carbohidratos de la dieta, ideal para esfuerzos moderados e intensos) y los <strong>ácidos grasos</strong> (grasas, predominantes en actividades suaves y prolongadas). Con ayuda del oxígeno, estos nutrientes se convierten en ATP, la molécula de energía celular.
                    </div>
                </div>

                <div class="faq-item">
                    <button class="faq-question">
                        <span>4. ¿Qué consecuencias tiene no moverse lo suficiente?</span>
                        <div class="faq-icon"><i class="ph-bold ph-caret-down"></i></div>
                    </button>
                    <div class="faq-answer">
                        El sedentarismo reduce la eficiencia del corazón, provoca pérdida progresiva de masa y fuerza muscular, disminuye la sensibilidad a la insulina (aumentando el riesgo de diabetes tipo 2), eleva la presión arterial y favorece la fatiga, el estrés y los dolores articulares.
                    </div>
                </div>

                <div class="faq-item">
                    <button class="faq-question">
                        <span>5. ¿Cómo se relacionan lo que como, cuánto duermo y cuánto me muevo con mi salud?</span>
                        <div class="faq-icon"><i class="ph-bold ph-caret-down"></i></div>
                    </button>
                    <div class="faq-answer">
                        Funcionan como pilares interdependientes: la <strong>alimentación</strong> aporta los nutrientes y la energía necesaria; el <strong>ejercicio</strong> estimula el fortalecimiento cardiovascular, muscular y metabólico; y el <strong>descanso</strong> (7 a 9 horas) permite la reparación celular, la consolidación de la memoria y el equilibrio hormonal. Si falla uno, los otros dos se ven afectados.
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- SALUD INTEGRAL VS FACTORES DE RIESGO -->
    <section id="salud-integral" class="section">
        <div class="container">
            <div class="section-header reveal">
                <div class="badge">
                    <i class="ph-fill ph-scales"></i>
                    Equilibrio y Prevención
                </div>
                <h2 class="section-title">Salud integral frente a factores de riesgo</h2>
                <p class="section-desc">
                    La prevención de enfermedades crónicas comienza con las decisiones cotidianas sobre nutrición, movimiento y descanso.
                </p>
            </div>

            <div class="integral-grid">
                <!-- Pilares de Salud Integral -->
                <div class="pillar-box reveal">
                    <div class="badge" style="margin-bottom: 0.75rem;">Factores Protectores</div>
                    <h3>Hábitos de Vida y Salud Integral</h3>
                    <div class="pillar-list">
                        <div class="pillar-item">
                            <i class="ph-fill ph-apple-logo"></i>
                            <div>
                                <strong>Alimentación Consciente</strong>
                                <p>Priorizar alimentos frescos, proteínas de calidad, grasas saludables, fibra e hidratación constante.</p>
                            </div>
                        </div>
                        <div class="pillar-item">
                            <i class="ph-fill ph-sneaker-move"></i>
                            <div>
                                <strong>Actividad Física Regular</strong>
                                <p>Combinar ejercicio aeróbico (caminar, nadar, ciclismo) con entrenamiento de fuerza muscular.</p>
                            </div>
                        </div>
                        <div class="pillar-item">
                            <i class="ph-fill ph-moon-stars"></i>
                            <div>
                                <strong>Descanso Reparador</strong>
                                <p>Mantener horarios regulares de sueño para permitir la recuperación física y el equilibrio mental.</p>
                            </div>
                        </div>
                        <div class="pillar-item">
                            <i class="ph-fill ph-shield-check"></i>
                            <div>
                                <strong>Prevención Activa</strong>
                                <p>Gestión saludable del estrés y controles periódicos de indicadores básicos de salud.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Factores de Riesgo -->
                <div class="pillar-box risk-box reveal">
                    <div class="badge" style="background: rgba(251, 113, 133, 0.15); color: #FB7185; margin-bottom: 0.75rem;">
                        Alertas de Salud
                    </div>
                    <h3>Consecuencias del Sedentarismo y Malos Hábitos</h3>
                    <div class="pillar-list">
                        <div class="pillar-item">
                            <i class="ph-fill ph-warning-circle"></i>
                            <div>
                                <strong>Deterioro Cardiorrespiratorio</strong>
                                <p>Menor capacidad de transporte de oxígeno, fatiga temprana ante esfuerzos cotidianos y mayor riesgo cardiovascular.</p>
                            </div>
                        </div>
                        <div class="pillar-item">
                            <i class="ph-fill ph-warning-circle"></i>
                            <div>
                                <strong>Debilidad Muscular y Postural</strong>
                                <p>Pérdida de tono muscular, rigidez articular y dolores frecuentes en zona lumbar y cervical.</p>
                            </div>
                        </div>
                        <div class="pillar-item">
                            <i class="ph-fill ph-warning-circle"></i>
                            <div>
                                <strong>Desequilibrio Metabólico</strong>
                                <p>Mayor propensión a resistencia a la insulina, inflamación crónica y acumulación de grasa visceral.</p>
                            </div>
                        </div>
                        <div class="pillar-item">
                            <i class="ph-fill ph-warning-circle"></i>
                            <div>
                                <strong>Impacto en Bienestar Mental</strong>
                                <p>Aumento de niveles de cortisol (estrés), irritabilidad, baja concentración y trastornos del sueño.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CONDICIÓN FÍSICA Y AUTOCUIDADO -->
    <section id="autocuidado" class="section" style="padding-top: 1rem;">
        <div class="container">
            <div class="section-header reveal">
                <div class="badge">
                    <i class="ph-fill ph-first-aid-kit"></i>
                    Plan de Acción
                </div>
                <h2 class="section-title">Condición física y autocuidado diario</h2>
                <p class="section-desc">
                    Herramientas prácticas para evaluar tu punto de partida, romper el sedentarismo y construir rutinas sostenibles.
                </p>
            </div>

            <div class="selfcare-grid">
                <div class="care-card reveal">
                    <span class="care-step">Paso 01 • Diagnóstico</span>
                    <h3>Evaluación Personal</h3>
                    <ul class="checklist">
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Pulso en reposo:</strong> Mide tus latidos durante 60 segundos al despertar (rango saludable habitual: 60–80 lpm).</span></li>
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Tiempo sentado:</strong> Contabiliza cuántas horas pasas frente a pantallas sin levantarte.</span></li>
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Nivel de recuperación:</strong> Observa qué tan rápido vuelve tu respiración a la calma tras subir escaleras.</span></li>
                    </ul>
                </div>

                <div class="care-card reveal">
                    <span class="care-step">Paso 02 • Movimiento Diario</span>
                    <h3>Pausas Activas</h3>
                    <ul class="checklist">
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Regla 50/5:</strong> Por cada 50 minutos de estudio o trabajo sentado, levántate y muévete al menos 5 minutos.</span></li>
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Movilidad articular:</strong> Realiza rotaciones suaves de cuello, hombros, muñecas y tobillos.</span></li>
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Activación muscular:</strong> Haz 10 sentadillas suaves o elevaciones de talones para reactivar la circulación.</span></li>
                    </ul>
                </div>

                <div class="care-card reveal">
                    <span class="care-step">Paso 03 • Constancia</span>
                    <h3>Rutinas Saludables</h3>
                    <ul class="checklist">
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Mañana:</strong> Bebe un vaso de agua al despertar y realiza 5 minutos de estiramiento suave.</span></li>
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Día:</strong> Acumula al menos 30 minutos de actividad física continua o dividida en bloques.</span></li>
                        <li><i class="ph-fill ph-check-circle"></i> <span><strong>Noche:</strong> Evita pantallas brillantes 45 minutos antes de dormir para proteger la calidad del sueño.</span></li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div>
                    <a href="#" class="logo" style="color: #FFFFFF; margin-bottom: 0.75rem;">
                        <div class="logo-icon">
                            <i class="ph-bold ph-heartbeat"></i>
                        </div>
                        <span>VITA<span style="color: #2DD4BF;">SCIENCE</span></span>
                    </a>
                    <p style="font-size: 0.9rem; max-width: 420px;">
                        Recurso educativo sobre hábitos de vida saludable, respuesta fisiológica al ejercicio y autocuidado integral.
                    </p>
                </div>

                <div class="footer-links">
                    <a href="#fisiologia">Fisiología</a>
                    <a href="#preguntas">Preguntas Clave</a>
                    <a href="#salud-integral">Salud Integral</a>
                    <a href="#autocuidado">Autocuidado</a>
                </div>
            </div>

            <div class="footer-bottom">
                <p>&copy; 2026 VITA SCIENCE • Proyecto Educativo de Salud y Movimiento.</p>
                <p>Información con fines educativos y de promoción de hábitos saludables.</p>
            </div>
        </div>
    </footer>

    <!-- JAVASCRIPT INTERACTIVO -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // 1. Menú móvil
            const mobileMenuBtn = document.getElementById('mobileMenuBtn');
            const mobileNav = document.getElementById('mobileNav');
            const mobileLinks = document.querySelectorAll('.mobile-link');

            mobileMenuBtn.addEventListener('click', () => {
                mobileNav.classList.toggle('active');
                const icon = mobileMenuBtn.querySelector('i');
                icon.classList.toggle('ph-list');
                icon.classList.toggle('ph-x');
            });

            mobileLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileNav.classList.remove('active');
                    const icon = mobileMenuBtn.querySelector('i');
                    icon.classList.add('ph-list');
                    icon.classList.remove('ph-x');
                });
            });

            // 2. Simulador interactivo de respuesta fisiológica
            const simData = {
                reposo: {
                    bpm: '70',
                    resp: '14',
                    text: '<strong>Estado basal:</strong> Tu corazón bombea con calma y tus pulmones realizan respiraciones suaves. Los músculos consumen energía mínima para mantener la postura.'
                },
                caminar: {
                    bpm: '105',
                    resp: '22',
                    text: '<strong>Actividad moderada:</strong> El ritmo cardíaco y la frecuencia respiratoria suben para oxigenar las piernas. Tus músculos usan grasas y glucosa de forma equilibrada.'
                },
                correr: {
                    bpm: '155',
                    resp: '38',
                    text: '<strong>Esfuerzo intenso:</strong> El corazón bombea sangre a máxima velocidad y respiras profundo para captar oxígeno y expulsar dióxido de carbono rápidamente.'
                }
            };

            const simBtns = document.querySelectorAll('.sim-btn');
            const bpmValue = document.getElementById('bpmValue');
            const respValue = document.getElementById('respValue');
            const simText = document.getElementById('simText');

            simBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    simBtns.forEach(b => b.classList.remove('active'));
                    btn.classList.add('active');

                    const state = btn.getAttribute('data-state');
                    const data = simData[state];

                    bpmValue.textContent = data.bpm;
                    respValue.textContent = data.resp;
                    simText.innerHTML = data.text;
                });
            });

            // 3. Acordeón de Preguntas Clave
            const faqItems = document.querySelectorAll('.faq-item');
            faqItems.forEach(item => {
                const question = item.querySelector('.faq-question');
                question.addEventListener('click', () => {
                    const isActive = item.classList.contains('active');
                    faqItems.forEach(i => i.classList.remove('active'));
                    if (!isActive) {
                        item.classList.add('active');
                    }
                });
            });

            // 4. Animación de entrada al hacer scroll
            const revealElements = document.querySelectorAll('.reveal');
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                        observer.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.12 });

            revealElements.forEach(el => observer.observe(el));
        });
    </script>
</body>
</html>
