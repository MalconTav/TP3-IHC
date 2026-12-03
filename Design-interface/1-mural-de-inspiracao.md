# 🎨 Mural de Inspiração — YouTalking

Este documento apresenta as referências visuais, estéticas e funcionais que orientam o design de interface do **YouTalking**, alinhando a identidade visual às necessidades de pessoas no espectro autista (TEA), usuários de Comunicação Aumentativa e Alternativa (CAA) e interlocutores leigos.

<br>

## 🧠 Conceito Estético e Experiência Desejada

Para atender tanto quem se expressa por pictogramas quanto quem precisa ler mensagens rapidamente em situações cotidianas (hospitais, restaurantes e transportes), a interface busca transmitir quatro sensações principais:

 **Calma Sensorial e Baixa Carga Cognitiva:** Uso de fundos claros, espaçamento generoso e ausência de animações agressivas ou excesso de informações simultâneas, evitando sobrecarga sensorial em usuários neurodivergentes.
 
 **Clareza Imediata e Legibilidade:** Tipografia limpa, alto contraste e hierarquia visual bem definida para que atendentes e interlocutores compreendam a mensagem em segundos, sem treinamento prévio.
 
 **Acolhimento e Inclusão:** Formas arredondadas, cores amigáveis e ilustrações humanizadas que comunicam empatia, autonomia e protagonismo ao usuário.
 
 **Ergonomia e Previsibilidade:** Elementos grandes, organizados em listas verticais e navegação inferior de fácil alcance, inspirados nos achados dos esboços de baixa fidelidade (Versão A).

 
<br>



## 🖼️ Painel Visual (Moodboard)

<div align="center">

<img width="2560" height="1440" alt="Design sem nome (1)" src="https://github.com/user-attachments/assets/2e83200c-8a9b-45f9-9756-82dbf1d035db" />


</div>


<br>


## 🎨 Estratégia Cromática Extraída do Mural

O painel visual orientou a construção da paleta do **YouTalking** a partir do equilíbrio entre **tranquilidade sensorial**, **hierarquia semântica** e **alto contraste**:

1. **Verdes e Tons de Petróleo/Esmeralda (Acolhimento, Saúde e Estabilidade):** Presentes nas interfaces médicas (*MediFlow* e *MediCare*) e nas escalas tonais da base do mural, os tons de verde-esmeralda e verde-petróleo transmitem calma, segurança e conforto visual — essenciais para evitar sobrecarga sensorial em usuários no espectro autista (TEA) e manter a serenidade em atendimentos clínicos.
2. **Amarelo e Âmbar Quente (Atenção, Energia e Destaque Pontual):** Observados nas telas de *onboarding* e nas categorias de serviço rápido, os tons quentes funcionam como pontos focais para guiar o olhar do usuário, sinalizar alertas importantes (como o modo de contingência *Offline*) e destacar chamadas para ação sem poluir a tela.
3. **Neutros Claros e Superfícies Brancas (Legibilidade e Respiro Visual):** O predomínio de fundos off-white e cartões brancos garante alto contraste para textos escuros e pictogramas, permitindo que interlocutores leigos leiam mensagens instantaneamente sob diferentes condições de iluminação.
4. **Harmonia Tonal e Contraste Graduado:** Os estudos de escalas cromáticas no centro inferior do painel demonstram a combinação de tons escuros (para textos e estados ativos) com tons suaves e pastel (para fundos de cartões e ícones), assegurando acessibilidade visual em toda a jornada.


<br>


## 🔍 Análise das Referências Escolhidas

| Referência / Inspiração | Elementos Visuais e Cromáticos Observados | Como se Aplica no YouTalking |
| :--- | :--- | :--- |
| **MediFlow & MediCare — Healthcare UI (Dribbble)** | Uso predominante de **verde-esmeralda e verde-petróleo** combinados a fundos neutros claros, cabeçalhos acolhedores, cartões arredondados e estados ativos bem marcados em verde. | Base estética e cromática da **Tela Inicial (`Home`)** e das pranchas de **Contexto** (*Hospital*, *Restaurante*, *Transporte* e *Social*), unindo calma visual, confiabilidade e contraste nítido. |
| **Estudos de Escalas Tonais e Paletas Orgânicas** | Harmonização entre verdes profundos, tons terrosos/âmbar suaves e superfícies claras, organizando níveis de contraste para fundo, destaque e tipografia. | Definição das **cores semânticas** do sistema (`Online` em verde, `Offline` em âmbar, superfícies em branco suave `#F8FAFC` e textos em grafite `#1E293B`). |
| **Apps de Onboarding Guiado (Ilustrações e Amarelo Quente)** | Telas sequenciais com **amarelo vibrante** para energia e boas-vindas, ilustrações amigáveis sobre fundo claro, pouco texto e indicadores de progresso em pontos. | Inspiração direta para as **4 telas de Tutorial (`Tutorial 00–03`)**, apresentando os recursos do app de forma leve e convidativa no primeiro acesso. |
| **Telas de Autenticação em Turquesa e Categorias Coloridas** | Controle segmentado (`Login \| Register`) com destaque em **verde-turquesa** e cartões de categorias diferenciados por blocos de cor limpa. | Aplicado na tela **Entrar / Criar Conta** (seletor em pílula) e na distinção visual entre perfis (`Sou comunicador` vs. `Sou ouvinte`) e áreas de ação rápida. |
| **Leitura Rápida de QR Code (Contraste Monocromático)** | Fundo neutro claro com **preto e branco de alto contraste** para leitura imediata de código QR e alternância simples entre escanear e exibir. | Modelo para as telas de **Pareamento via QR Code**, garantindo leitura rápida pela câmera sem interferência cromática. |


<br>


## 🔗 Fontes de Referência

* **MediFlow — Healthcare Mobile UI (Dribbble):** [https://dribbble.com/shots/27382817-MediFlow-Healthcare-Mobile-UI](https://dribbble.com/shots/27382817-MediFlow-Healthcare-Mobile-UI)
* **Material Design 3 (Sistema de Cores e Acessibilidade):** [https://m3.material.io/](https://m3.material.io/)
* **Diretrizes de Acessibilidade Web (WCAG / WebAIM):** [https://webaim.org/](https://webaim.org/)
* **Referências de CAA e Comunicação Visual:** Matraquinha, TD Snap e bibliotecas de pictogramas ARASAAC ([https://arasaac.org/](https://arasaac.org/)).
