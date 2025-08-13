# ITU-CONSTRUCTION
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ITU Construction - Business Card</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #d1f0e1;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .card {
            background-color: white;
            padding: 30px 50px;
            border-radius: 12px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
            display: flex;
            align-items: center;
            gap: 40px;
            animation: fadeIn 1.5s ease-in-out;
        }

        .info {
            flex: 1;
        }

        h1 {
            margin: 0;
            font-size: 2rem;
            color: #0f3d3e;
            animation: slideInLeft 1s ease-in-out;
        }

        h2 {
            margin: 5px 0 20px;
            font-weight: normal;
            font-size: 1.2rem;
            color: #1a5f5c;
        }

        .contact p {
            margin: 8px 0;
            font-size: 1rem;
            color: #333;
        }

        .logo {
            text-align: center;
            animation: float 3s ease-in-out infinite;
        }

        .logo img {
            width: 100px;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }

            to {
                opacity: 1;
            }
        }

        @keyframes slideInLeft {
            from {
                transform: translateX(-50px);
                opacity: 0;
            }

            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        @keyframes float {

            0%,
            100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-10px);
            }
        }
    </style>
</head>

<body>
    <div class="card">
        <div class="info">
            <h1>ITU Construction</h1>
            <h2>Rony Perez — CEO</h2>
            <div class="contact">
                <p>📞 650-207-4849</p>
                <p>✉️ info@ituconstruction.com</p>
                <p>🌐 www.ituconstruction.com</p>
            </div>
        </div>
        <div class="logo">
            <img src="https://via.placeholder.com/100x100.png?text=Logo" alt="Logo">
            <p><strong>Building Your Vision</strong></p>
        </div>
    </div>
</body>

</html>
