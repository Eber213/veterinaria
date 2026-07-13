<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Clínica Veterinaria Huellas & Bigotes</title>
    <style>
        /* Variables de color y fuentes */
        :root {
            --primary: #2a9d8f;
            --secondary: #e76f51;
            --dark: #264653;
            --light: #f4a261;
            --bg-light: #f8f9fa;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            color: var(--dark);
            background-color: #ffffff;
            line-height: 1.6;
        }

        /* Encabezado y Navegación */
        header {
            background-color: var(--dark);
            position: fixed;
            width: 100%;
            top: 0;
            left: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 1rem 2rem;
        }

        .logo {
            color: #ffffff;
            font-size: 1.5rem;
            font-weight: bold;
            text-decoration: none;
        }

        .logo span {
            color: var(--light);
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 1.5rem;
        }

        nav ul li a {
            color: #ffffff;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: var(--light);
        }

        /* Sección Hero (Inicio) */
        .hero {
            background: linear-gradient(rgba(38, 70, 83, 0.7), rgba(38, 70, 83, 0.7)), 
                        url('https://images.unsplash.com/photo-1584132967334-10e028bd69f7?auto=format&fit=crop&q=80&w=1920') no-repeat center center/cover;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: #ffffff;
            padding: 0 1rem;
            margin-top: 0;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.25rem;
            margin-bottom: 2rem;
            max-width: 600px;
        }

        .btn {
            display: inline-block;
            background-color: var(--secondary);
            color: white;
            padding: 0.75rem 2rem;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background 0.3s;
        }

        .btn:hover {
            background-color: #d65d40;
        }

        /* Secciones Generales */
        section {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.25rem;
            margin-bottom: 3rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 4px;
            background-color: var(--primary);
            margin: 0.5rem auto 0;
            border-radius: 2px;
        }

        /* Servicios */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background-color: var(--bg-light);
            padding: 2rem;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        .service-card h3 {
            margin-bottom: 1rem;
            color: var(--primary);
        }

        /* Nosotros */
        .about-content {
            display: flex;
            flex-direction: column;
            gap: 2rem;
            align-items: center;
        }

        @media (min-width: 768px) {
            .about-content {
                flex-direction: row;
            }
        }

        .about-text {
            flex: 1;
        }

        .about-image {
            flex: 1;
            width: 100%;
            max-width: 500px;
            border-radius: 8px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        /* Contacto */
        #contacto {
            background-color: var(--bg-light);
            max-width: 100%;
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
            text-align: center;
        }

        .contact-info {
            margin-bottom: 2rem;
        }

        .contact-info p {
            margin: 0.5rem 0;
            font-size: 1.1rem;
        }

        /* Pie de página */
        footer {
            background-color: var(--dark);
            color: #ffffff;
            text-align: center;
            padding: 1.5rem;
            font-size: 0.9rem;
        }

        /* Adaptabilidad Móvil */
        @media (max-width: 600px) {
            .nav-container {
                flex-direction: column;
                gap: 1rem;
            }
            nav ul li {
                margin: 0 0.75rem;
            }
            .hero h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="nav-container">
            <a href="#" class="logo">Huellas <span>& Bigotes</span></a>
            <nav>
                <ul>
                    <li><a href="#inicio">Inicio</a></li>
                    <li><a href="#servicios">Servicios</a></li>
                    <li><a href="#nosotros">Nosotros</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section id="inicio" class="hero">
        <h1>Cuidamos a quien más quieres</h1>
        <p>Atención médica profesional, amor y dedicación para el bienestar de tus compañeros de vida.</p>
        <a href="#contacto" class="btn">Agendar Cita</a>
    </section>

    <section id="servicios">
        <h2 class="section-title">Nuestros Servicios</h2>
        <div class="services-grid">
            <div class="service-card">
                <h3>Consulta General</h3>
                <p>Revisiones preventivas, diagnósticos precisos y planes de salud a la medida de tu mascota.</p>
            </div>
            <div class="service-card">
                <h3>Vacunación</h3>
                <p>Mantén al día el esquema de vacunación y desparasitación de tus mejores amigos.</p>
            </div>
            <div class="service-card">
                <h3>Cirugía</h3>
                <p>Quirófano completamente equipado y profesionales calificados para procedimientos seguros.</p>
            </div>
            <div class="service-card">
                <h3>Estética Canina</h3>
                <p>Baños, cortes de pelo de raza y cuidado higiénico para que luzcan y se sientan geniales.</p>
            </div>
        </div>
    </section>

    <section id="nosotros">
        <h2 class="section-title">Sobre Nosotros</h2>
        <div class="about-content">
            <div class="about-text">
                <p>En <strong>Huellas & Bigotes</strong>, entendemos que las mascotas son un miembro fundamental de la familia. Con más de 10 años de experiencia, nuestro equipo de veterinarios apasionados trabaja día a día para ofrecer la mejor atención médica y un trato humano y compasivo.</p>
                <br>
                <p>Nos esforzamos por crear un ambiente tranquilo y seguro tanto para ti como para tus peluditos, garantizando su tranquilidad durante cada visita.</p>
            </div>
            <img class="about-image" src="https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?auto=format&fit=crop&q=80&w=600" alt="Veterinario atendiendo a un perro">
        </div>
    </section>

    <section id="contacto">
        <div class="contact-container">
            <h2 class="section-title">Contacto</h2>
            <div class="contact-info">
                <p>📍 <strong>Dirección:</strong> Av. Principal #123, Ciudad Mascota</p>
                <p>📞 <strong>Teléfono / WhatsApp:</strong> +123 456 7890</p>
                <p>📧 <strong>Correo:</strong> contacto@huellasybigotes.com</p>
                <p>⏰ <strong>Horarios:</strong> Lun a Sáb: 9:00 AM - 7:00 PM</p>
            </div>
            <a href="mailto:contacto@huellasybigotes.com" class="btn">Envíanos un Correo</a>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 Clínica Veterinaria Huellas & Bigotes. Todos los derechos reservados.</p>
    </footer>

</body>
</html>
