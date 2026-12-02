# 🎨 1. Mural de Inspiração — YouTalking

Este documento apresenta as referências visuais, estéticas e funcionais que orientam o design de interface do **YouTalking**, alinhando a identidade visual às necessidades de pessoas no espectro autista (TEA), usuários de Comunicação Aumentativa e Alternativa (CAA) e interlocutores leigos.

---

## 🧠 Conceito Estético e Experiência Desejada

Para atender tanto quem se expressa por pictogramas quanto quem precisa ler mensagens rapidamente em situações cotidianas (hospitais, restaurantes e transportes), a interface busca transmitir quatro sensações principais:

1. **Calma Sensorial e Baixa Carga Cognitiva:** Uso de fundos claros, espaçamento generoso e ausência de animações agressivas ou excesso de informações simultâneas, evitando sobrecarga sensorial em usuários neurodivergentes.
2. **Clareza Imediata e Legibilidade:** Tipografia limpa, alto contraste e hierarquia visual bem definida para que atendentes e interlocutores compreendam a mensagem em segundos, sem treinamento prévio.
3. **Acolhimento e Inclusão:** Formas arredondadas, cores amigáveis e ilustrações humanizadas que comunicam empatia, autonomia e protagonismo ao usuário.
4. **Ergonomia e Previsibilidade:** Elementos grandes, organizados em listas verticais e navegação inferior de fácil alcance, inspirados nos achados dos esboços de baixa fidelidade (Versão A).

---

## 🖼️ Painel Visual (Moodboard)

<div align="center">
  <img src="mural-inspiracao.png" width="85%" alt="Mural de Inspiração do Aplicativo YouTalking" />
  <p><em>Figura 1 — Compilação de referências visuais, componentes de acessibilidade, cartões contextuais e fluxos de comunicação.</em></p>
</div>

---

## 🔍 Análise das Referências Escolhidas

| Referência / Inspiração | Elementos Observados | Como se Aplica no YouTalking |
| :--- | :--- | :--- |
| **Material Design 3 (Google)** | Cartões elevados com cantos arredondados, áreas de toque mínimas de `48dp`, sistema de cores semântico e barra de navegação inferior (*Navigation Bar*). | Base estrutural dos botões de contexto (Hospital, Restaurante, Transporte, Social), listas verticais e indicadores de estado (Online/Offline). |
| **Aplicativos de CAA (ex.: Matraquinha, TD Snap, LetMeTalk)** | Organização de pranchas por categorias temáticas, associação direta entre pictograma + rótulo curto e retorno imediato em voz sintetizada. | Estruturação das pranchas de mensagens rápidas e rotina salva, garantindo reconhecimento intuitivo pelo comunicador. |
| **Apps de Tradução e Diálogo Presencial (ex.: Google Tradutor — Modo Conversa)** | Alternância clara de turnos de fala, exibição de texto em destaque para leitura por terceiros e feedback visual de captação de voz. | Inspiração para o fluxo de **Diálogo com IA** e para o modo de contingência em **Tela Única Local** sem internet. |
| **Apps de Onboarding Guiado (ex.: Duolingo, Headspace)** | Telas de boas-vindas sequenciais com ilustrações vetoriais limpas, pouco texto por tela e indicadores de progresso na base. | Referência para as **5 telas de Onboarding**, apresentando o uso por figuras, o pareamento por QR Code e o modo offline de forma leve. |
| **Leitura Rápida de QR Code (ex.: Apps Bancários / Pix)** | Enquadramento centralizado de câmera com instrução objetiva e alto contraste. | Modelo para a tela de **Pareamento de Sessão**, permitindo conectar comunicador e ouvinte em poucos segundos. |

---

## 🔗 Fontes de Referência

* **Material Design 3 (Sistema de Design e Acessibilidade):** [https://m3.material.io/](https://m3.material.io/)
* **Diretrizes de Acessibilidade Web (WCAG / WebAIM):** [https://webaim.org/](https://webaim.org/)
* **Referências de CAA e Comunicação Visual:** Matraquinha, TD Snap e bibliotecas de pictogramas ARASAAC ([https://arasaac.org/](https://arasaac.org/)).
