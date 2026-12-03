# 🎨 1. Mural de Inspiração — YouTalking

Este documento apresenta as referências visuais, estéticas e funcionais que orientam o design de interface do **YouTalking**, alinhando a identidade visual às necessidades de pessoas no espectro autista (TEA), usuários de Comunicação Aumentativa e Alternativa (CAA) e interlocutores leigos.



## 🧠 Conceito Estético e Experiência Desejada

Para atender tanto quem se expressa por pictogramas quanto quem precisa ler mensagens rapidamente em situações cotidianas (hospitais, restaurantes e transportes), a interface busca transmitir quatro sensações principais:

 **Calma Sensorial e Baixa Carga Cognitiva:** Uso de fundos claros, espaçamento generoso e ausência de animações agressivas ou excesso de informações simultâneas, evitando sobrecarga sensorial em usuários neurodivergentes.
 
 **Clareza Imediata e Legibilidade:** Tipografia limpa, alto contraste e hierarquia visual bem definida para que atendentes e interlocutores compreendam a mensagem em segundos, sem treinamento prévio.
 
 **Acolhimento e Inclusão:** Formas arredondadas, cores amigáveis e ilustrações humanizadas que comunicam empatia, autonomia e protagonismo ao usuário.
 
 **Ergonomia e Previsibilidade:** Elementos grandes, organizados em listas verticais e navegação inferior de fácil alcance, inspirados nos achados dos esboços de baixa fidelidade (Versão A).
 



## 🖼️ Painel Visual (Moodboard)

<div align="center">

<img width="2560" height="1440" alt="Design sem nome" src="https://github.com/user-attachments/assets/6f952afd-5a4d-473b-b0a3-e72544a76b6a" />


  <p><em>Figura 1 — Painel de referências visuais (MediFlow Healthcare UI, Material Design 3 e interfaces de CAA).</em></p>
</div>

---

## 🔍 Análise das Referências Escolhidas

| Referência / Inspiração | Elementos Observados | Como se Aplica no YouTalking |
| :--- | :--- | :--- |
| **MediFlow — Healthcare Mobile UI (Dribbble)** | Paleta em **verde-esmeralda sobre fundo claro**, cabeçalho com saudação e avatar, barra de busca arredondada, cartões de destaque e categorias com ícones + rótulos, lista vertical espaçada e barra de navegação inferior[cite: 27, 28]. | Base estética direta da **Tela Inicial (`Home`)** e das telas de **Contexto** (*Hospital*, *Restaurante*, *Transporte* e *Social*), combinando acolhimento visual, alto contraste e hierarquia clara. |
| **Material Design 3 (Google)** | Cartões elevados com cantos arredondados, áreas de toque mínimas de `48dp`, botões em formato de pílula e barra de navegação inferior (*Navigation Bar*). | Padronização dos botões principais (`Continuar`, `Entrar`, `Conectar`), cartões de seleção de perfil e ergonomia motora na zona de alcance do polegar. |
| **Aplicativos de CAA (ex.: Matraquinha, TD Snap, LetMeTalk)** | Organização de pranchas por categorias temáticas, associação direta entre pictograma + rótulo curto e retorno imediato em voz sintetizada. | Estruturação das pranchas de **Ação Rápida** e mensagens contextuais, garantindo reconhecimento intuitivo pelo comunicador. |
| **Apps de Tradução e Diálogo Presencial (ex.: Google Tradutor — Modo Conversa)** | Alternância clara de turnos de fala, exibição de texto em destaque para leitura por terceiros e feedback visual de captação de voz. | Inspiração para o fluxo de **Diálogo com IA** e para o modo de contingência em **Tela Única Local** sem internet. |
| **Apps de Onboarding Guiado e Leitura de QR Code** | Telas sequenciais limpas com pouco texto e indicadores de progresso na base; enquadramento centralizado de câmera. | Referência para as **4 telas de Tutorial (`Tutorial 00–03`)** e para o **pareamento rápido via QR Code** entre comunicador e ouvinte. |

---

## 🔗 Fontes de Referência

* **MediFlow — Healthcare Mobile UI (Dribbble):** [https://dribbble.com/shots/27382817-MediFlow-Healthcare-Mobile-UI](https://dribbble.com/shots/27382817-MediFlow-Healthcare-Mobile-UI)
* **Material Design 3 (Sistema de Design e Acessibilidade):** [https://m3.material.io/](https://m3.material.io/)
* **Diretrizes de Acessibilidade Web (WCAG / WebAIM):** [https://webaim.org/](https://webaim.org/)
* **Referências de CAA e Comunicação Visual:** Matraquinha, TD Snap e bibliotecas de pictogramas ARASAAC ([https://arasaac.org/](https://arasaac.org/)).
