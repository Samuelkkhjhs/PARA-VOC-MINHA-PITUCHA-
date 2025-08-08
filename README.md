
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Para Você Nathalia</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap');

  /* Reset e fontes */
  * {
    margin: 0; padding: 0; box-sizing: border-box;
  }
  body {
    font-family: 'Montserrat', sans-serif;
    background: #0b1120;
    color: #fff;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Fundo com prédios e teias */
  body::before {
    content: '';
    position: fixed;
    top: 0; left: 0;
    width: 100vw; height: 100vh;
    background:
      radial-gradient(circle at 30% 70%, rgba(255,0,0,0.15), transparent 70%),
      radial-gradient(circle at 70% 30%, rgba(0,0,255,0.15), transparent 70%),
      url('https://i.imgur.com/GcTbXHK.png') no-repeat center bottom;
    background-size: cover;
    opacity: 0.15;
    pointer-events: none;
    z-index: -2;
  }

  /* Teia animada (SVG via CSS) */
  #web {
    position: fixed;
    top: 0; right: 0;
    width: 200px; height: 200px;
    opacity: 0.2;
    animation: spin 60s linear infinite;
    z-index: -1;
  }
  @keyframes spin {
    from { transform: rotate(0deg);}
    to { transform: rotate(360deg);}
  }

  /* Container geral */
  .container {
    max-width: 900px;
    margin: 0 auto;
    padding: 40px 20px;
    display: flex;
    flex-direction: column;
    gap: 50px;
  }

  /* Cabeçalho */
  header {
    text-align: center;
  }
  header h1 {
    font-size: 3rem;
    color: #e6342f;
    letter-spacing: 4px;
    text-shadow:
      0 0 6px #e6342f,
      0 0 12px #e6342f,
      0 0 18px #ffd700;
    animation: glow 3s ease-in-out infinite alternate;
  }
  @keyframes glow {
    from {
      text-shadow:
        0 0 6px #e6342f,
        0 0 12px #e6342f,
        0 0 18px #ffd700;
    }
    to {
      text-shadow:
        0 0 14px #ff0000,
        0 0 26px #ff4500,
        0 0 38px #ffd700;
    }
  }

  /* Conteúdo principal */
  main {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 40px;
    align-items: center;
  }

  /* Texto da seção */
  .text-section {
    position: relative;
    flex: 1 1 300px;
    background: rgba(128, 0, 32, 0.8); /* vermelho vinho com transparência */
    border-radius: 20px;
    padding: 40px 30px 30px 30px;
    box-shadow:
      0 0 15px rgba(255, 0, 0, 0.3),
      inset 0 0 10px rgba(255, 255, 0, 0.2);
    backdrop-filter: blur(8px);
    color: #ffd700;
    font-size: 1.2rem;
    line-height: 1.6;
    animation: fadeInUp 1s ease forwards;
    white-space: pre-wrap; /* Mantém quebras de linha do texto */
  }

  /* Animação fadeInUp */
  @keyframes fadeInUp {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  /* Detalhe da teia no canto inferior esquerdo */
  .text-section::before {
    content: '';
    position: absolute;
    bottom: 15px;
    left: 15px;
    width: 80px;
    height: 80px;
    background: url('https://i.imgur.com/9XZsyrq.png') no-repeat center center;
    background-size: contain;
    opacity: 0.3;
    pointer-events: none;
  }

  /* Título do texto */
  .text-title {
    font-weight: 700;
    font-size: 2rem;
    margin-bottom: 20px;
    text-align: center;
    color: #ffd700;
    text-shadow:
      0 0 6px #ffd700,
      0 0 12px #ff4500;
    animation: glowTitle 3s ease-in-out infinite alternate;
  }
  @keyframes glowTitle {
    from {
      text-shadow:
        0 0 6px #ffd700,
        0 0 12px #ff4500;
    }
    to {
      text-shadow:
        0 0 14px #fffacd,
        0 0 26px #ff6347;
    }
  }

  /* Imagem do Homem-Aranha */
  .image-section {
    flex: 1 1 300px;
    max-width: 350px;
    animation: fadeIn 2s ease forwards;
  }
  @keyframes fadeIn {
    from {opacity: 0;}
    to {opacity: 1;}
  }
  .image-section img {
    width: 100%;
    border-radius: 25px;
    box-shadow: 0 0 30px #e6342f;
    filter: drop-shadow(0 0 5px #ffd700);
  }

  /* Responsivo */
  @media (max-width: 768px) {
    main {
      flex-direction: column;
    }
  }

</style>
</head>
<body>

<header>
  <h1>Para Você Nathalia</h1>
</header>

<main class="container">
  <section class="text-section" id="sobre-amor">
    <div class="text-title">PARA VOCÊ MINHA PITUCHA</div>
    <p>
Olha meu bem, hoje pelo simples fato de você ter feito aquela cartinha pra mim, por mais q era digital, eu fiquei MUITO grato, ent pq não criar um site pra ti né? Kakakakakakaka.

Mais agora sério, isso n e nem 1% do meu amor por ti, meu amor por ti é incompreensível, e acredito q o seu por mim tbm, acordo todo dia grato por ter esse amor recíproco ao meu lado, e cada dia mais orgulhoso do quanto estamos evoluindo juntos.
Meu bem, eu só tenho a te agradecer por tudo q vc fez por mim, olha vc me tirou de situações q vc n tem nem ideia o quão difícil era sair sozinho, e vc msm n sabendo conseguiu, ent eu n tenho nem palavas pra te agradecer por tudo, ent acho q o minino e me expressar por aq tbm.

Eu senti amor a primeira vista com você, quando você entrou por aquela porta aquele dia, oq eu senti na hora, n foi normal, e dps dql dia eu tentei de tudo pra te conquistar, e olha só onde estamos, aquele dia do sítio eu tive certeza q era VOCÊ q eu queria para minha vida, dps da primeira vez q conversamos eu nunca mais fui o mesmo, fiquei disposto a largar tudo q eu tinha de ruim, disposto a melhorar por você, por nós, e n me arrependo de nada.

Quero realizar meu sonho, de acorda todos os dias ao lado da pessoa q eu mais amo nesse mundo, olhar no fundo dos olhos mais lindos q eu já vi, e encherga esse seu sorriso esberalmente lindo.
Eu n digo isso por agr, isso é dês da primeira q te vi, quero ter uma família ao seu lado, uma vida inteira ao seu lado, sem brigas e discussões, com nosso filhos correndo na sala, nosso carro na garagem, nossa casinha do jeito q agente quer, e prometo pra você minha princesa, q eu vou fazer o que for preciso para agente realizar esse sonho.

Mais e isso minha pitucha, até sábado viu? quero um abraço bem apertado!! TE AMO MINHA PITUCHA 🫶🏽 🥹
    </p>
  </section>

  <section class="image-section">
    <img src="https://i.imgur.com/x6nVyYy.png" alt="Homem-Aranha estilizado" />
  </section>
</main>

<!-- SVG da teia animada -->
<svg id="web" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" >
  <circle cx="50" cy="50" r="45" stroke="#e6342f" stroke-width="2" fill="none" />
  <line x1="50" y1="5" x2="50" y2="95" stroke="#e6342f" stroke-width="1" />
  <line x1="5" y1="50" x2="95" y2="50" stroke="#e6342f" stroke-width="1" />
  <line x1="20" y1="20" x2="80" y2="80" stroke="#e6342f" stroke-width="1" />
  <line x1="20" y1="80" x2="80" y2="20" stroke="#e6342f" stroke-width="1" />
  <circle cx="50" cy="50" r="35" stroke="#ffd700" stroke-width="1" fill="none" />
  <circle cx="50" cy="50" r="25" stroke="#ffd700" stroke-width="1" fill="none" />
  <circle cx="50" cy="50" r="15" stroke="#ffd700" stroke-width="1" fill="none" />
</svg>

</body>
</html>