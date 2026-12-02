# 🧪 6. Heurísticas de Nielsen, UX, Acessibilidade e Comunicabilidade — YouTalking

Este documento apresenta a análise de qualidade de uso do protótipo final do **YouTalking**, detalhando a aplicação das **10 Heurísticas de Usabilidade de Nielsen**, os critérios de **acessibilidade (WCAG 2.1 e ergonomia motora/sensorial)** e as evidências de **comunicabilidade e signos metalinguísticos (Engenharia Semiótica)** presentes nas telas[cite: 26, 27].

---

## 🧭 1. Heurísticas de Usabilidade de Nielsen

Cada tela do protótipo no Figma foi projetada para atender às 10 heurísticas de Jakob Nielsen, garantindo fluidez tanto para usuários de Comunicação Aumentativa e Alternativa (CAA) quanto para interlocutores leigos sob pressão de tempo[cite: 26]:

<div align="center">
  <img src="evidencias-heuristicas.png" width="90%" alt="Mapeamento visual das Heurísticas de Nielsen nas telas do YouTalking" />
  <p><em>Figura 1 — Evidências visuais das heurísticas aplicadas na Tela Inicial, Prancha Contextual, Diálogo com IA e Perfil.</em></p>
</div>

| # | Heurística de Nielsen | Onde e Como se Manifesta no YouTalking |
| :---: | :--- | :--- |
| **1** | **Visibilidade do estado do sistema** | • **Badge de conexão no topo:** Exibe `Online` (verde) ou `Offline` (âmbar) em tempo real.<br>• **Feedback multimodal:** Destaque visual no cartão de pictograma + ícone de alto-falante ativo durante a emissão de voz, e ondas sonoras animadas enquanto o microfone da IA capta a fala do atendente[cite: 26]. |
| **2** | **Correspondência entre o sistema e o mundo real** | • **Organização por ambientes reais:** Categorias nomeadas como *Hospital*, *Restaurante*, *Transporte* e *Social*, acompanhadas de pictogramas cotidianos e linguagem natural, sem jargões técnicos de fonoaudiologia ou computação. |
| **3** | **Controle e liberdade do usuário** | • **Alternância de papel e contingência:** Possibilidade de trocar de contexto rapidamente, alternar entre pareamento via QR Code e *Tela Única Local*, corrigir/rejeitar interpretações da IA e retornar à tela anterior pelo botão de voltar ou barra inferior. |
| **4** | **Consistência e padrões** | • **Padrão Material Design 3:** Uso uniforme de ícones (*Material Symbols Rounded*), mesma paleta semântica em todas as telas, botões primários sempre na base (zona do polegar) e estrutura idêntica de cartão (`Pictograma + Rótulo + Áudio`). |
| **5** | **Prevenção de erros** | • **Alvos espaçados (Versão A):** Lista vertical com botões amplos que evitam toques acidentais.<br>• **Validação em tempo real:** Requisitos de senha exibidos durante o cadastro e modal de confirmação explícita antes de encerrar a sessão/sair da conta. |
| **6** | **Reconhecimento em vez de memorização** | • **Pranchas visuais e sugestões:** O usuário não precisa lembrar frases ou navegar por menus profundos; os pictogramas visíveis, a *Sugestão por localização* e as *Rotinas salvas* deixam as opções prontas para reconhecimento imediato. |
| **7** | **Flexibilidade e eficiência de uso** | • **Atalhos para usuários recorrentes:** Acesso direto a *Rotinas salvas*, campo de busca rápida no topo da Home e leitura instantânea de QR Code para iniciar conversas sem configurações repetitivas. |
| **8** | **Estética e design minimalista** | • **Baixa carga cognitiva:** Fundos claros (`#F8FAFC`), espaçamento generoso e exibição apenas dos elementos essenciais para a tarefa atual, evitando sobrecarga sensorial em usuários no espectro autista (TEA). |
| **9** | **Ajudar usuários a reconhecer, diagnosticar e recuperar-se de erros** | • **Contingência sem bloqueio:** Se a internet cair durante o uso, o sistema não exibe telas de erro técnico; ele ativa automaticamente o modo `Offline` com aviso claro e redireciona para os pacotes locais baixados. |
| **10** | **Ajuda e documentação** | • **Onboarding e dicas contextuais:** Fluxo inicial de 5 telas ilustradas explicando o funcionamento do app e microtextos orientativos nas telas (ex.: *"Aponte a câmera para o código da outra pessoa"* no leitor de QR Code). |

---

## ♿ 2. Considerações de Acessibilidade e UX Inclusiva

Por atender pessoas no espectro autista (TEA), usuários não oralizados e interlocutores diversos, a interface incorpora critérios rigorosos de acessibilidade física, visual e cognitiva[cite: 26]:

* **Contraste de Cores (WCAG 2.1 AA / AAA):** Todos os pares de texto e botões atingem razão de contraste superior a `4.5:1` (chegando a `14.62:1` nos textos principais), validados no *WebAIM Contrast Checker*[cite: 26].
* **Tamanho e Espaçamento das Áreas de Toque (Lei de Fitts):** Todos os botões interativos, cartões de contexto e pictogramas respeitam a área mínima de `48 × 48 dp` com espaçamento seguro entre alvos, reduzindo barreiras para usuários com dificuldades motoras finas[cite: 26].
* **Redundância Multimodal (Visual + Textual + Sonora):** Nenhuma informação depende exclusivamente de cor ou ícone. Cada ação combina **pictograma + rótulo textual curto + saída de voz sintetizada (TTS)**[cite: 26].
* **Conforto Sensorial:** Uso de cores de baixa saturação agressiva, cantos arredondados e transições suaves (`150ms–300ms`), prevenindo desconforto ou sobrecarga visual.
* **Personalização na Tela de Perfil:** Controles dedicados para aumentar o tamanho da fonte, ativar modo de alto contraste e gerenciar pacotes de voz/pictogramas offline.
* **Textos Alternativos e Semântica:** Todos os pictogramas e ícones possuem descrições textuais equivalentes (*alt text* / rótulos acessíveis) compatíveis com leitores de tela nativos (TalkBack / VoiceOver)[cite: 26].

---

## 💬 3. Comunicabilidade e Signos Metalinguísticos (Engenharia Semiótica)

Sob a perspectiva da **Engenharia Semiótica**, a interface atua como preposto dos projetistas, comunicando continuamente ao usuário **como o sistema funciona, o que pode ser feito em cada tela e qual é o estado atual da interação** por meio de signos estáticos, dinâmicos e metalinguísticos[cite: 26]:

<div align="center">
  <img src="signos-metalinguisticos.png" width="90%" alt="Evidências de signos metalinguísticos na interface do YouTalking" />
  <p><em>Figura 2 — Exemplos de signos metalinguísticos que explicam regras de uso e estados do sistema ao usuário.</em></p>
</div>

| Elemento / Signo na Interface | Tipo de Signo | Mensagem Metalinguística Transmitida ao Usuário |
| :--- | :--- | :--- |
| **5 Telas de Onboarding** (*"Dois aparelhos, uma conexão"*, *"Funciona mesmo sem internet"*) | **Metalinguístico** | Explica explicitamente o modelo conceitual do aplicativo antes do uso, mostrando como parear celulares e o que esperar do modo offline. |
| **Cartões de Papel** (`Sou comunicador` vs. `Sou ouvinte`) | **Metalinguístico / Estático** | Clarifica que o sistema possui dois papéis complementares e adapta os controles conforme quem está segurando o aparelho. |
| **Badges de Status** (`Online` em verde / `Offline` em âmbar com ícone `cloud_off`) | **Dinâmico / Metalinguístico** | Comunica o estado técnico da rede e sinaliza implicitamente quais recursos estão disponíveis (IA completa online vs. pacotes locais offline)[cite: 26]. |
| **Moldura de Enquadramento no Leitor de QR Code** + texto guia | **Metalinguístico** | Orienta fisicamente o usuário sobre onde posicionar a câmera e informa que a leitura conectará os dois dispositivos sem troca de aparelho. |
| **Ícone de Alto-Falante (`volume_up`) dentro dos Pictogramas** | **Estático / Metalinguístico** | Sinaliza que o cartão não é apenas uma imagem estática, mas um botão interativo que "fala" em voz alta ao ser tocado[cite: 26]. |
| **Ondas Sonoras no Botão de Microfone da IA** | **Dinâmico** | Comunica ao interlocutor leigo que o sistema está captando sua voz ativamente e irá convertê-la em figuras para o usuário de CAA[cite: 26]. |
| **Modal de Confirmação ao Sair da Conta** | **Metalinguístico** | Alerta sobre a consequência da ação (encerramento da sessão ativa) e oferece opção segura de cancelamento antes de efetivar a saída. |
