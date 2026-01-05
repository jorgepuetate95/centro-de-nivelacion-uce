<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CDN - Centro de Nivelación y Programación</title>
    <style>
        /* ESTILOS GENERALES */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f0f2f5;
            color: #333;
            line-height: 1.6;
        }

        /* ENCABEZADO */
        header {
            background-color: #0d1b2a; /* Azul oscuro estilo Tech */
            color: white;
            padding: 25px 0;
            text-align: center;
            border-bottom: 4px solid #00b4d8; /* Borde color neón/tech */
        }
        header h1 { margin: 0; font-size: 2.5rem; letter-spacing: 1px; }
        header p { margin: 10px 0 0; font-size: 1.1rem; opacity: 0.9; }

        /* SECCIÓN PRINCIPAL (HERO) */
        .hero {
            /* Imagen de fondo cambiada a una de programación/tecnología */
            background: linear-gradient(rgba(13, 27, 42, 0.8), rgba(13, 27, 42, 0.8)), url('https://images.unsplash.com/photo-1555066931-4365d14bab8c?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 100px 20px;
        }
        .hero h2 { font-size: 2.5rem; margin-bottom: 20px; font-weight: 700; }
        .location-tag { 
            background-color: rgba(255,255,255,0.1); 
            padding: 5px 15px; 
            border-radius: 20px; 
            font-size: 0.9rem;
            display: inline-block;
            margin-bottom: 20px;
        }
        .btn-cta {
            background-color: #00b4d8; /* Azul cian brillante */
            color: white;
            padding: 15px 35px;
            text-decoration: none;
            font-weight: bold;
            border-radius: 5px;
            display: inline-block;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
            box-shadow: 0 4px 15px rgba(0, 180, 216, 0.4);
        }
        .btn-cta:hover { 
            transform: translateY(-3px); 
            background-color: #0096c7; 
        }

        /* SERVICIOS */
        .container {
            max-width: 1100px;
            margin: 50px auto;
            padding: 0 20px;
            text-align: center;
        }
        .section-title {
            color: #0d1b2a;
            font-size: 2rem;
            margin-bottom: 40px;
            text-transform: uppercase;
        }
        .services-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
        }
        .card {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
            width: 300px;
            text-align: left;
            transition: transform 0.3s;
            border-top: 5px solid #00b4d8;
        }
        .card:hover { transform: translateY(-5px); }
        .card h3 { color: #0d1b2a; margin-top: 0; font-size: 1.3rem; }
        .card p { font-size: 0.95rem; color: #555; }
        
        /* CONTACTO */
        .contact {
            background-color: #0d1b2a;
            color: white;
            padding: 60px 20px;
            text-align: center;
        }
        .contact strong { color: #00b4d8; font-size: 1.2rem; }
        
        /* PIE DE PÁGINA */
        footer {
            background-color: #05101c;
            color: #888;
            text-align: center;
            padding: 20px;
            font-size: 0.8rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>CDN "CENTRO DE NIVELACION"</h1>
        <p>Expertos en Nivelación Académica y Programación</p>
    </header>

    <div class="hero">
        <div class="location-tag">📍 Servicio en (Todo Quito)</div>
        <h2>Domina tus materias y aprende a Programar</h2>
        <p>Desde Matemáticas y Física hasta Python y Java. <br>El futuro es digital, prepárate con nosotros.</p>
        <br>
        <a href="https://wa.me/59390270280?text=Hola%20CDN,%20me%20interesa%20más%20información" class="btn-cta" target="_blank">Agendar Clase Ahora</a>
    </div>

    <div class="container">
        <h2 class="section-title">Nuestros Servicios 💻</h2>
        <div class="services-grid">
            
            <div class="card">
                <h3>🚀 Clases de Programación</h3>
                <p>Aprende desde cero: Lógica de programación, Python, Java, C++ y Desarrollo Web. Ideal para niños, jóvenes y universitarios.</p>
            </div>

            <div class="card">
                <h3>🧮 Ciencias Exactas</h3>
                <p>Nivelación intensiva en Matemáticas, Física y Química. Resolvemos tus dudas y te preparamos para los exámenes más difíciles.</p>
            </div>

            <div class="card">
                <h3>🎓 Apoyo Universitario</h3>
                <p>Asesoría en materias complejas de ingeniería y sistemas. Estructura de datos, algoritmos y cálculo avanzado.</p>
            </div>

        </div>
    </div>

    <div class="contact" id="contacto">
        <h2>¡Empieza tu transformación académica!</h2>
        <p>Cobertura en toda la ciudad:</p>
        <p><strong>(Todo Quito)</strong> y Valles</p>
        <br>
        <p>Escríbenos directamente al WhatsApp:</p>
        <p><strong>(090270280)</strong></p>
        <br>
        <a href="https://wa.me/59390270280" class="btn-cta" style="background-color: #25D366;">Chatear en WhatsApp</a>
    </div>

    <footer>
        <p>&copy; 2024 CDN "CENTRO DE NIVELACION". Todos los derechos reservados.</p>
    </footer>

</body>
</html>
