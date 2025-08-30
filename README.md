
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Delli - Salgados, Tortas, Bolos e Mais</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f8e1f4;
            color: #3c3c3c;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #9c55b3;
            padding: 20px;
            text-align: center;
        }
        header h1 {
            color: white;
            font-size: 40px;
            font-family: 'Courier New', Courier, monospace;
        }
        .section-title {
            text-align: center;
            color: #6a2e92;
            font-size: 30px;
            margin-top: 40px;
        }
        .product-container {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            margin: 20px;
        }
        .product {
            background-color: #fff;
            padding: 10px;
            border-radius: 10px;
            margin: 15px;
            text-align: center;
            width: 250px;
        }
        .product img {
            max-width: 100%;
            border-radius: 10px;
        }
        .price {
            color: #9c55b3;
            font-size: 18px;
            font-weight: bold;
        }
        footer {
            background-color: #9c55b3;
            padding: 10px;
            text-align: center;
            color: white;
        }
        footer .social-links img {
            margin: 0 10px;
            width: 40px;
        }
        .email-form {
            display: flex;
            justify-content: center;
            margin: 30px 0;
        }
        .email-form input[type="email"] {
            padding: 10px;
            font-size: 16px;
            width: 250px;
            border-radius: 5px;
            border: 1px solid #ddd;
        }
        .email-form button {
            padding: 10px 20px;
            background-color: #6a2e92;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }
        .contact-info {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
        }
        .map, .contact-icons {
            width: 48%;
        }
        iframe {
            width: 100%;
            height: 300px;
            border: none;
        }
        .contact-icons a {
            margin: 10px;
            display: inline-block;
        }
    </style>
</head>
<body>
    <header>
        <h1>My Delli</h1>
        <p>Salgados, Tortas, Bolos, Biscoitos e Refrigerantes</p>
    </header>

    <section>
        <h2 class="section-title">Nosso Menu</h2>
        <div class="product-container">
            <div class="product">
                <img src="salgados.jpg" alt="Salgados">
                <h3>Salgados</h3>
                <p class="price">R$ 15,00</p>
            </div>
            <div class="product">
                <img src="tortas.jpg" alt="Tortas">
                <h3>Tortas</h3>
                <p class="price">R$ 30,00</p>
            </div>
            <div class="product">
                <img src="bolos.jpg" alt="Bolos">
                <h3>Bolos</h3>
                <p class="price">R$ 40,00</p>
            </div>
            <div class="product">
                <img src="biscoitos.jpg" alt="Biscoitos">
                <h3>Biscoitos</h3>
                <p class="price">R$ 10,00</p>
            </div>
            <div class="product">
                <img src="refrigerantes.jpg" alt="Refrigerantes">
                <h3>Refrigerantes</h3>
                <p class="price">R$ 5,00</p>
            </div>
        </div>
    </section>

    <section class="email-form">
        <input type="email" placeholder="Digite seu e-mail para promoções">
        <button>Enviar</button>
    </section>

    <div class="contact-info">
        <div class="map">
            <h3>Localização</h3>
            <iframe src="https://www.google.com/maps/embed?pb=..." title="My Delli Localização"></iframe>
        </div>
        <div class="contact-icons">
            <h3>Redes Sociais</h3>
            <a href="https://wa.me/xxxxxxxxxxxx" target="_blank"><img src="whatsapp-icon.png" alt="WhatsApp"></a>
            <a href="https://instagram.com/mydelli" target="_blank"><img src="instagram-icon.png" alt="Instagram"></a>
            <a href="https://facebook.com/mydelli" target="_blank"><img src="facebook-icon.png" alt="Facebook"></a>
            <a href="https://twitter.com/mydelli" target="_blank"><img src="twitter-icon.png" alt="Twitter"></a>
            <a href="https://kwai.com/mydelli" target="_blank"><img src="kwai-icon.png" alt="Kwai"></a>
            <a href="https://t.me/mydelli" target="_blank"><img src="telegram-icon.png" alt="Telegram"></a>
        </div>
    </div>

    <footer>
        <p>&copy; 2025 My Delli | Rua Zuza Saraiva N°49, Centro, Exu-PE</p>
        <p>Site desenvolvido por [Seu Nome]</p>
    </footer>
</body>
</html>
