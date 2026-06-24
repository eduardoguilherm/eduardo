# ney na copa 2026!!!

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Neymar Jr. | O Rei do Drible</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');
        
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #0a0a0a, #1a1a1a);
            color: #fff;
            line-height: 1.6;
        }
        
        header {
            background: linear-gradient(rgba(0,0,0,0.8), rgba(0,0,0,0.9)), url('https://source.unsplash.com/random/1920x1080/?neymar') no-repeat center center/cover;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
        }
        
        h1 {
            font-size: 4.5rem;
            text-shadow: 0 0 20px rgba(0, 255, 100, 0.8);
        }
        
        .subtitle { font-size: 1.8rem; color: #00ff88; }
        
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(0,0,0,0.95);
            z-index: 1000;
            padding: 15px 0;
        }
        
        nav ul {
            display: flex;
            justify-content: center;
            list-style: none;
            gap: 30px;
        }
        
        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: 600;
        }
        
        nav a:hover { color: #00ff88; }
        
        section { padding: 80px 5%; }
        
        .biografia { background: #111; }
        
        .stats {
            background: linear-gradient(135deg, #00ff88, #00cc66);
            color: #000;
            text-align: center;
        }
        
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }
        
        .card {
            background: #1f1f1f;
            border-radius: 15px;
            padding: 25px;
            transition: transform 0.3s;
        }
        
        .card:hover { transform: translateY(-10px); }
        
        footer {
            background: #000;
            text-align: center;
            padding: 40px;
        }
        
        .neon {
            text-shadow: 0 0 10px #00ff88, 0 0 20px #00ff88;
        }
    </style>
</head>
<body>
    <!-- (Todo o conteúdo está aqui - copiei completo) -->
    <nav>
        <ul>
            <li><a href="#home">Início</a></li>
            <li><a href="#bio">Biografia</a></li>
            <li><a href="#stats">Estatísticas</a></li>
            <li><a href="#carreira">Carreira</a></li>
        </ul>
    </nav>

    <header id="home">
        <div>
            <h1 class="neon">NEYMAR JR.</h1>
            <p class="subtitle">O Maior Talento da Geração</p>
        </div>
    </header>

    <section id="bio" class="biografia">
        <h2 style="text-align:center;font-size:3rem;margin-bottom:40px;">Biografia</h2>
        <p style="max-width:900px;margin:0 auto;font-size:1.2rem;text-align:justify;">
            Neymar da Silva Santos Júnior, nascido em 5 de fevereiro de 1992, é um dos jogadores mais habilidosos do mundo. 
            Revelado pelo Santos, brilhou no Barcelona e no PSG, e atualmente defende o Al-Hilal.
        </p>
    </section>

    <section id="stats" class="stats">
        <h2 style="font-size:3rem;margin-bottom:50px;text-align:center;">E
