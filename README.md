<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mening Portfoliom</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #38bdf8;
        }
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
        }
        header {
            padding: 2rem 10%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--accent);
        }
        nav a {
            color: var(--text-main);
            text-decoration: none;
            margin-left: 2rem;
            transition: color 0.3s;
        }
        nav a:hover {
            color: var(--accent);
        }
        .hero {
            padding: 6rem 10%;
            max-width: 900px;
        }
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
        }
        .hero span {
            color: var(--accent);
        }
        .hero p {
            color: var(--text-muted);
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }
        .btn {
            display: inline-block;
            background: var(--accent);
            color: var(--bg-color);
            padding: 0.8rem 2rem;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            transition: opacity 0.3s;
        }
        .btn:hover {
            opacity: 0.9;
        }
        section {
            padding: 4rem 10%;
        }
        h2 {
            font-size: 2rem;
            margin-bottom: 2rem;
            border-left: 4px solid var(--accent);
            padding-left: 1rem;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }
        .card {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: 12px;
            transition: transform 0.3s;
        }
        .card:hover {
            transform: translateY(-5px);
        }
        .card h3 {
            margin-bottom: 0.5rem;
            color: var(--accent);
        }
        .card p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }
        footer {
            text-align: center;
            padding: 3rem 10%;
            color: var(--text-muted);
            border-top: 1px solid #334155;
            margin-top: 4rem;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">Ismingiz.uz</div>
        <nav>
            <a href="#about">Men haqimda</a>
            <a href="#projects">Loyihalar</a>
            <a href="#contact">Aloqa</a>
        </nav>
    </header>

    <div class="hero">
        <h1>Salom, men <span>[Ismingiz]</span></h1>
        <p>[Kasbingiz — masalan: Grafik dizayner / Veb-dasturchi / Kopirayter]. Men bizneslar uchun zamonaviy va samarali yechimlar yarataman.</p>
        <a href="#projects" class="btn">Ishlarimni ko'rish</a>
    </div>

    <section id="about">
        <h2>Men haqimda</h2>
        <p style="color: var(--text-muted); max-width: 700px;">
            Bu yerga o'zingiz haqingizda 2-3 jumla yozing. Necha yillik tajribangiz bor, qaysi texnologiyalar yoki dasturlarda ishlaysiz va mijozlarga qanday foyda keltirasiz.
        </p>
    </section>

    <section id="projects">
        <h2>Saralangan loyihalar</h2>
        <div class="grid">
            <div class="card">
                <h3>1-Loyiha nomi</h3>
                <p>Loyiha haqida qisqacha ma'lumot: nima muammo bor edi va siz uni qanday hal qildingiz.</p>
            </div>
            <div class="card">
                <h3>2-Loyiha nomi</h3>
                <p>Loyiha haqida qisqacha ma'lumot: erishilgan natijalar va ishlatilgan vositalar.</p>
            </div>
            <div class="card">
                <h3>3-Loyiha nomi</h3>
                <p>Loyiha haqida qisqacha ma'lumot: mijoz uchun yaratilgan qiymat.</p>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2>Bog'lanish</h2>
        <p style="color: var(--text-muted); margin-bottom: 1.5rem;">Yangi loyihalar va hamkorlik uchun doim ochiqman:</p>
        <a href="https://t.me" class="btn">Telegram orqali yozish</a>
    </section>

    <footer>
        <p>&copy; 2026 [Ismingiz]. Barcha huquqlar himoyalangan.</p>
    </footer>

</body>
</html>

