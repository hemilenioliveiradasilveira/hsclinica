<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>H.S. Clínica Rondon | Links Oficiais</title>
    <style>
        /* Cores e Estilo Geral Baseado em Clínicas de Luxo */
        :root {
            --cor-fundo: #fbf9f6;
            --cor-principal: #a38a75; /* Tom bronze/fendi elegante */
            --cor-texto: #333333;
            --cor-botao-fundo: #ffffff;
            --cor-sombra: rgba(163, 138, 117, 0.15);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--cor-fundo);
            color: var(--cor-texto);
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 40px 20px;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 450px;
            text-align: center;
        }

        /* Foto de Perfil */
        .perfil-img {
            width: 110px;
            height: 110px;
            border-radius: 50%;
            border: 3px solid var(--cor-principal);
            object-fit: cover;
            margin-bottom: 16px;
            box-shadow: 0 4px 10px var(--cor-sombra);
        }

        h1 {
            font-size: 1.4rem;
            font-weight: 600;
            margin-bottom: 4px;
            color: var(--cor-texto);
            letter-spacing: 0.5px;
        }

        .subtitulo {
            font-size: 0.9rem;
            color: #666;
            margin-bottom: 24px;
            line-height: 1.4;
        }

        /* Estrutura dos Botões de Links */
        .links-container {
            display: flex;
            flex-direction: column;
            gap: 16px;
            margin-bottom: 30px;
        }

        .btn-link {
            background-color: var(--cor-botao-fundo);
            color: var(--cor-texto);
            text-decoration: none;
            padding: 16px 20px;
            border-radius: 50px;
            font-size: 0.95rem;
            font-weight: 500;
            border: 1px solid rgba(163, 138, 117, 0.3);
            box-shadow: 0 4px 12px var(--cor-sombra);
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Destaque para o Botão Principal de Agendamento */
        .btn-link.destaque {
            background-color: var(--cor-principal);
            color: #ffffff;
            border: none;
            font-weight: 600;
        }

        .btn-link:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 18px rgba(163, 138, 117, 0.3);
        }

        /* Rodapé Informativo importante para Clínicas */
        .rodape {
            margin-top: 20px;
            font-size: 0.75rem;
            color: #888;
            line-height: 1.6;
        }

        .rodape strong {
            color: #555;
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- Foto de Perfil (Substitua o link da imagem pela sua foto ou logo se preferir) -->
        <img src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?w=150" alt="H.S. Clínica Rondon" class="perfil-img">

        <h1>H.S. CLÍNICA RONDON</h1>
        <p class="subtitulo">Estética Avançada & Terapias Integrativas<br>Resultados desde a primeira sessão ✨</p>

        <div class="links-container">
            <!-- Botão Principal de Conversão direta -->
            <a href="https://wa.me/5544997207564?text=Olá! Gostaria de agendar uma avaliação." target="_blank" class="btn-link destaque">
                📱 Agendar Avaliação via WhatsApp
            </a>

            <a href="https://wa.me/5544999747525?text=Olá! Quero saber mais sobre o Protocolo Bumbum UP." target="_blank" class="btn-link">
                🍑 Protocolo Bumbum UP 360°
            </a>

            <a href="https://wa.me/5544997207564?text=Quero informações sobre Harmonização Corporal." target="_blank" class="btn-link">
                🌸 Harmonização Corporal & Facial
            </a>

            <a href="https://wa.me/5544997207564?text=Gostaria de saber mais sobre tratamentos para dor e ozonioterapia." target="_blank" class="btn-link">
                🩺 Terapias Integrativas (Dor e Feridas)
            </a>

            <a href="https://instagram.com/hsclinicarondon" target="_blank" class="btn-link">
                📸 Nosso Instagram Oficial
            </a>

            <a href="https://maps.google.com/?q=Avenida+Brasil,+1840,+Centro,+Rondon+PR" target="_blank" class="btn-link">
                📍 Como Chegar (Avenida Brasil, 1840)
            </a>
        </div>

        <!-- Rodapé Profissional com Dados da Clínica -->
        <div class="rodape">
            <p><strong>H.S. CLÍNICA RONDON</strong></p>
            <p>CNPJ: 50.433.167/0001-14</p>
            <p>Responsável Técnica: Hemileni Oliveira da Silveira</p>
            <p>Centro • Rondon - PR</p>
        </div>
    </div>

</body>
</html>
