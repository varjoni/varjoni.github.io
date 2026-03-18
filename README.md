# varjoni.github.io

<!DOCTYPE html>
<html lang="fi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS: Flebox</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Geo:ital@0;1&family=Jacquard+12+Charted&family=Jacquard+24&family=Pixelify+Sans:wght@400..700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="site-container">
        <header class="header">
            <h1>Club Lorem</h1>
            <nav class="main-nav">
                <ul class="nav-list">
                    <li><a href="#">Ohjelma</a></li>
                    <li><a href="#">Liput</a></li>
                    <li><a href="#">Saapuminen</a></li>
                    <li><a href="#">Yhteystiedot</a></li>
                </ul>
            </nav>
        </header>

        <main class="main-content">
            <h2>Tulevat tapahtumat</h2>

            <article class="event-card">
                <div class="event-text">
                    <h3>Modem w/ Aavikko</h3>
                    <p>Hiljattain Amerikan kiertueeltaan palannut ja lokakuussa toisen albuminsa nimeltään Interface julkaissut Modem ja tänä vuonna 30 vuotista uraansa juhlistava Aavikko suuntaavat alkuvuodesta kiertueelle.</p>
                    <p><strong>Aika:</strong> 7. helmikuuta 2026, klo 20:00</p>
                    <p><strong>Paikka:</strong> Olympia, Tampere</p>
                </div>
                <div class="event-image">
                    <img src="poster_modem.jpg" alt="Modem keikkajuliste">
                </div>
            </article>

            <article class="event-card">
                <div class="event-text">
                    <h3>Dome Runner "World Panopticon" levyjulkkarikeikka w/ Throat, Azatoth</h3>
                    <p>Svart Records julkaisee kotimaisen äärimetalliyhtye Dome Runnerin uuden järkälemäisen albumin marraskuussa – levyn julkaisua juhlistetaan Kuudennella Linjalla!</p>
                    <p><strong>Aika:</strong> 6. joulukuuta 2025, klo 19:00</p>
                    <p><strong>Paikka:</strong> Kuudes Linja, Helsinki</p>
                </div>
                <div class="event-image">
                    <img src="poster_domerunner.jpg" alt="Dome Runner keikkajuliste">
                </div>
            </article>

            <article class="event-card">
                <div class="event-text">
                    <h3>TUNKKASET w/ Dalttonit, Puistopojat</h3>
                    <p>Kulttuuritalo Fannyn valtaa pölyiset kassudekit täyttävä, läskeistä biiteistä ja tuhdeista bassolinjoista tunnettu jyväskyläläinen memphis rap-lähettiläs TUNKKASET!</p>
                    <p><strong>Aika:</strong> 21. maaliskuu 2025, klo 20:00</p>
                    <p><strong>Paikka:</strong> Kulttuuritalo Fanny, Vaasa</p>
                </div>
                <div class="event-image">
                    <img src="poster_tunkkaset.jpg" alt="Tunkkaset keikkajuliste">
                </div>
            </article>
        </main>

        <footer class="footer">
            <p>Järjestäjä: Varjoni Oy, Yhteystiedot: jxnitaskinen@gmail.com</p>
        </footer>
    </div>

</body>
</html>
