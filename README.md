# Traineira
<!DOCTYPE html>
<html lang="pt-pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Traineira Racing Team | Official Website</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --primary: #e63946; 
            --dark: #0b0d17;
            --accent: #f1faee;
            --gray: #1d1e2c;
            --gold: #ffb703;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Arial Black', sans-serif; }
        body { background-color: var(--dark); color: white; scroll-behavior: smooth; line-height: 1.6; overflow-x: hidden; }

        /* Navegação */
        header {
            background: rgba(11, 13, 23, 0.95);
            padding: 15px 5%;
            position: fixed;
            width: 100%;
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 3px solid var(--primary);
        }
        .logo { font-size: 1.5rem; font-style: italic; text-transform: uppercase; }
        .logo span { color: var(--primary); }
        nav ul { display: flex; list-style: none; }
        nav ul li { margin-left: 20px; }
        nav ul li a { color: white; text-decoration: none; font-size: 0.8rem; text-transform: uppercase; transition: 0.3s; }
        nav ul li a:hover { color: var(--primary); }

        /* Hero Section */
        .hero {
            height: 80vh;
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1533130061792-64b345e4a833?q=80&w=2070&auto=format&fit=crop');
            background-size: cover; background-position: center;
            display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center;
        }
        .hero h1 { font-size: clamp(2.5rem, 8vw, 5rem); text-transform: uppercase; font-style: italic; }

        /* Secções */
        .container { padding: 80px 10%; text-align: center; }
        h2 { font-size: 2rem; margin-bottom: 40px; text-transform: uppercase; border-bottom: 4px solid var(--primary); display: inline-block; padding-bottom: 10px; }

        /* Calendário / Tabela */
        .table-container { overflow-x: auto; margin-top: 20px; }
        table { width: 100%; border-collapse: collapse; background: var(--gray); border-radius: 8px; overflow: hidden; }
        th, td { padding: 15px; text-align: left; border-bottom: 1px solid #333; }
        th { background: var(--primary); color: white; text-transform: uppercase; }
        tr:hover { background: #2d2f3f; }

        /* Galeria */
        .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 15px; }
        .gallery-item { height: 200px; background: #333; border-radius: 5px; position: relative; overflow: hidden; cursor: pointer; border: 2px solid transparent; transition: 0.3s; }
        .gallery-item:hover { border-color: var(--primary); transform: scale(1.02); }
        .gallery-item img { width: 100%; height: 100%; object-fit: cover; opacity: 0.7; transition: 0.5s; }
        .gallery-item:hover img { opacity: 1; }

        /* Patrocinadores */
        .sponsors { display: flex; flex-wrap: wrap; justify-content: center; gap: 40px; opacity: 0.6; filter: grayscale(1); }
        .sponsors i { font-size: 3.5rem; }

        /* Contact Form */
        .contact-box { background: var(--gray); padding: 40px; border-radius: 10px; max-width: 700px; margin: 0 auto; }
        input, textarea { width: 100%; padding: 15px; margin-bottom: 15px; background: #0b0d17; border: 1px solid #444; color: white; }
        .btn { background: var(--primary); color: white; padding: 15px 30px; border: none; font-weight: bold; cursor: pointer; text-transform: uppercase; transition: 0.3s; width: 100%; }
        .btn:hover { background: white; color: var(--primary); }

        footer { padding: 40px; background: #000; text-align: center; border-top: 3px solid var(--primary); }
    </style>
</head>
<body>

    <header>
        <div class="logo">Traineira <span>Racing</span></div>
        <nav>
            <ul>
                <li><a href="#provas">Provas</a></li>
                <li><a href="#galeria">Galeria</a></li>
                <li><a href="#patrocinadores">Parceiros</a></li>
                <li><a href="#contacto">Contacto</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <h1>POWERED BY ADRENALINE</h1>
        <p>A representar a Traineira Racing Team em cada curva.</p>
    </section>

    <section id="provas" class="container">
        <h2>Calendário de Provas 2026</h2>
        <div class="table-container">
            <table>
                <thead>
                    <tr>
                        <th>Data</th>
                        <th>Rally / Evento</th>
                        <th>Localização</th>
                        <th>Status</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>15-17 Março</td>
                        <td>Rally Serras de Fafe</td>
                        <td>Fafe, Portugal</td>
                        <td style="color: var(--gold);">Próxima Prova</td>
                    </tr>
                    <tr>
                        <td>05-07 Maio</td>
                        <td>Rally de Portugal</td>
                        <td>Matosinhos</td>
                        <td>Inscrições Abertas</td>
                    </tr>
                    <tr>
                        <td>20 Junho</td>
                        <td>Rally Spirit</td>
                        <td>Porto / Gaia</td>
                        <td>Confirmado</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </section>

    <section id="galeria" class="container" style="background: #111;">
        <h2>Galeria</h2>
        <div class="gallery">
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1568605117036-5fe5e7bab0b7?q=80&w=500" alt="Rally 1"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1541899481282-d53bffe3c15d?q=80&w=500" alt="Rally 2"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1469033011356-6202e7d0d3a8?q=80&w=500" alt="Rally 3"></div>
            <div class="gallery-item"><img src="https://images.unsplash.com/photo-1511919884226-fd3cad34687c?q=80&w=500" alt="Rally 4"></div>
        </div>
    </section>

    <section id="patrocinadores" class="container">
        <h2>Nossos Parceiros</h2>
        <div class="sponsors">
            <i class="fab fa-aws"></i>
            <i class="fab fa-nvidia"></i>
            <i class="fab fa-digital-ocean"></i>
            <i class="fab fa-redhat"></i>
        </div>
    </section>

    <section id="contacto" class="container" style="background: #0b0d17;">
        <h2>Contacto Comercial</h2>
        <div class="contact-box">
            <form action="https://formspree.io/f/xqelpkkz" method="POST">
                <input type="text" name="name" placeholder="Nome Completo" required>
                <input type="email" name="email" placeholder="Email de Contacto" required>
                <textarea name="message" rows="4" placeholder="Assunto (Patrocínio, Media, Eventos...)" required></textarea>
                <button type="submit" class="btn">Enviar Mensagem</button>
            </form>
        </div>
    </section>

    <footer>
        <p>Traineira Racing Team &copy; 2026 | Desenvolvido para Alta Performance</p>
    </footer>

</body>
</html>
