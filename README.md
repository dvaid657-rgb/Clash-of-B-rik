<!DOCTYPE html>
<html lang="sk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Clash of Bôrik • Predaj lístkov</title>
    <style>
        /* ZÁKLADNÉ RESETS */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
            color: #fff;
            line-height: 1.6;
        }
        a {
            text-decoration: none;
            color: inherit;
        }

        /* HLAVIČKA */
        header {
            text-align: center;
            padding: 2rem 1rem;
        }
        header h1 {
            font-size: 3rem;
            text-transform: uppercase;
            letter-spacing: 2px;
        }
        header p {
            font-size: 1.2rem;
            margin-top: .5rem;
        }

        /* HLAVNÉ CTA */
        .cta {
            display: flex;
            justify-content: center;
            margin: 2rem 0;
        }
        .cta button {
            background: #ffdd59;
            border: none;
            padding: 1rem 2rem;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 6px;
            cursor: pointer;
            transition: .3s ease;
        }
        .cta button:hover {
            background: #ffeaa7;
            transform: scale(1.05);
        }

        /* SEKCE INFO */
        .info {
            background: rgba(0,0,0,0.4);
            padding: 2rem 1rem;
            margin: 2rem auto;
            max-width: 900px;
            border-radius: 10px;
        }
        .info h2 {
            font-size: 2rem;
            margin-bottom: 1rem;
            text-align: center;
        }
        .info p {
            font-size: 1rem;
            margin-bottom: .8rem;
        }

        /* FORM PRE LÍSTKY */
        .ticket-form {
            background: rgba(255,255,255,0.9);
            padding: 2rem;
            border-radius: 10px;
            max-width: 600px;
            margin: 2rem auto;
            color: #000;
        }
        .ticket-form h3 {
            text-align: center;
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }
        .ticket-form input,
        .ticket-form select {
            width: 100%;
            padding: .8rem;
            margin: .6rem 0;
            border: 1px solid #888;
            border-radius: 6px;
        }
        .ticket-form button {
            background: #6c5ce7;
            color: #fff;
            border: none;
            padding: 1rem;
            font-size: 1.1rem;
            width: 100%;
            border-radius: 6px;
            cursor: pointer;
            margin-top: 1rem;
        }
        .ticket-form button:hover {
            background: #574b90;
        }

        /* PATIČKA */
        footer {
            text-align: center;
            padding: 1.5rem 1rem;
            font-size: .9rem;
            background: rgba(0,0,0,0.5);
        }
    </style>
</head>
<body>

    <header>
        <h1>Clash of Bôrik</h1>
        <p>Najväčšia hviezdna bitka roka – Získaj svoje lístky ešte dnes!</p>
    </header>

    <div class="cta">
        <button onclick="scrollToForm()">KÚPIŤ LÍSTKY TERAZ</button>
    </div>

    <section class="info">
        <h2>O podujatí</h2>
        <p>Priprav sa na nezabudnuteľný zážitok plný súbojov, show a hviezdnych momentov! Clash of Bôrik spojí to najlepšie z Clash of Stars s unikátnou atmosférou miestnej komunity.</p>
        <p><strong>Dátum:</strong> Sobota, 12. júna 2026</p>
        <p><strong>Miesto:</strong> Štadión Bôrik, Bratislava</p>
        <p><strong>Čas:</strong> 15:00 – 23:00</p>
    </section>

    <section class="ticket-form" id="ticket-form">
        <h3>Objednávka lístkov</h3>
        <form action="#" method="POST">

            <label for="name">Meno a priezvisko</label>
            <input type="text" id="name" name="name" required placeholder="Zadaj tvoje meno">

            <label for="email">E-mail</label>
            <input type="email" id="email" name="email" required placeholder="napr. meno@priklad.sk">

            <label for="tickets">Počet lístkov</label>
            <select id="tickets" name="tickets" required>
                <option value="">Vyber...</option>
                <option value="1">1 lístok</option>
                <option value="2">2 lístky</option>
                <option value="3">3 lístky</option>
                <option value="4">4 lístky</option>
            </select>

            <button type="submit">Rezervovať a zaplatiť</button>
        </form>
    </section>

    <footer>
        &copy; 2026 Clash of Bôrik • Všetky práva vyhradené.
    </footer>

    <script>
        function scrollToForm() {
            document.getElementById("ticket-form").scrollIntoView({ behavior: "smooth" });
        }
    </script>

</body>
</html>
