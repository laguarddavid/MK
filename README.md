<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mortal Kombat</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #0f0f0f, #1c1c1c);
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .card {
            background: rgba(0, 0, 0, 0.85);
            border-radius: 20px;
            box-shadow: 0 0 40px rgba(0, 255, 255, 0.4);
            max-width: 800px;
            padding: 30px;
            display: flex;
            gap: 30px;
            animation: aparecer 1.2s ease-in-out;
        }

        @keyframes aparecer {
            from {
                opacity: 0;
                transform: scale(0.8);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .imagen img {
            width: 280px;
            border-radius: 15px;
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.6);
        }

        .contenido {
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .contenido h1 {
            font-size: 2.3em;
            margin-bottom: 15px;
            color: #00ffff;
            text-shadow: 0 0 10px #00ffff;
        }

        .contenido p {
            font-size: 1.2em;
            line-height: 1.6;
        }

        .badge {
            margin-top: 20px;
            padding: 10px 20px;
            border: 2px solid #00ffff;
            border-radius: 30px;
            width: fit-content;
            color: #00ffff;
            font-weight: bold;
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.6);
        }
    </style>
</head>
<body>

    <div class="card">
        <div class="imagen">
            <img src="imagen.jpg" alt="Imagen Mortal Kombat">
        </div>

        <div class="contenido">
            <h1>Adriel, soy mejor que tú</h1>
            <p>
                No es suerte, no es casualidad.  
                Es práctica, reflejos y dominio total del combate.  
                En Mortal Kombat, la victoria tiene nombre… y no es el tuyo.
            </p>
            <div class="badge">🔥 FATALITY GARANTIZADO 🔥</div>
        </div>
    </div>
imagen.jpg
<a href="https://www.youtube.com" target="_blank" style="
    margin-top:20px;
    display:inline-block;
    padding:12px 25px;
    border-radius:30px;
    background:#00ffff;
    color:black;
    font-weight:bold;
    text-decoration:none;
    box-shadow:0 0 15px #00ffff;
">
IR AL DESAFÍO ⚔️
</a>

</body>
</html>
