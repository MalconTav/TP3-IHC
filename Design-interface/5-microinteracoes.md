# ✨  Microinterações e Microanimações — YouTalking

Este documento apresenta as microinterações projetadas no protótipo do **YouTalking** no Figma Design. No contexto da Comunicação Aumentativa e Alternativa (CAA) e do Transtorno do Espectro Autista (TEA), cada microanimação foi planejada para **fornecer feedback imediato, orientar o olhar sem causar sobrecarga sensorial** e tornar o estado do sistema transparente tanto para o comunicador quanto para o interlocutor leigo.

<br>

## 🎬 Demonstrações das Microinterações

### 1. Progresso Guiado no Tutorial (Onboarding)
* **Gatilho:** Toque no botão `Continuar` ou gesto de deslize horizontal (*Drag*) entre as 5 telas iniciais.
* **Comportamento Visual:** Transição lateral suave (*Smart Animate*, `250ms`, curva *Ease Out*) acompanhada pelo preenchimento progressivo dos indicadores de página na base da tela.
* **Propósito em UX:** Comunica claramente em qual etapa da introdução o usuário está e quanto falta para acessar o aplicativo, evitando sensação de desorientação.

<div align="center">
  <img src="micro-01-onboarding.gif" width="320" alt="Microinteração de transição e progresso no Onboarding" />
  <p><em>GIF 1 — Transição entre etapas e atualização do indicador de progresso no Onboarding.</em></p>
</div>

<br>

### 2. Seleção de Papel (`Sou comunicador` vs. `Sou ouvinte`)
* **Gatilho:** Toque em um dos cartões de perfil na tela de personalização.
* **Comportamento Visual:** O cartão selecionado recebe borda ativa de `2px` (Azul `#1565C0` para comunicador ou Verde-Esmeralda `#00695C` para ouvinte), leve elevação de sombra e preenchimento sutil do fundo, enquanto o botão `Confirmar` passa do estado desabilitado para ativo (`150ms`).
* **Propósito em UX:** Confirma visualmente a escolha antes do avanço e reduz erros de seleção em dispositivos móveis.

<div align="center">
  <img src="micro-02-selecao-perfil.gif" width="320" alt="Microinteração de seleção entre perfil comunicador e ouvinte" />
  <p><em>GIF 2 — Destaque visual e ativação de botão ao selecionar o papel de uso.</em></p>
</div>

<br>

### 3. Acionamento de Pictograma e Emissão de Voz (Feedback Multimodal)
* **Gatilho:** Toque em qualquer cartão de pictograma dentro de uma prancha contextual (ex.: *Hospital* ou *Restaurante*).
* **Comportamento Visual:** Leve compressão de escala no toque (`96%` em `100ms`), destaque da borda do cartão, animação pulsante no ícone de alto-falante (`volume_up`) durante a reprodução do áudio e exibição ampliada da frase na área de leitura rápida.
* **Propósito em UX:** Garante ao usuário de CAA que seu toque foi registrado mesmo em ambientes barulhentos (como hospitais ou transportes), sincronizando estímulo visual e sonoro.

<div align="center">
  <img src="micro-03-pictograma-voz.gif" width="320" alt="Microinteração de toque em pictograma e emissão de áudio" />
  <p><em>GIF 3 — Feedback tátil/visual no cartão de pictograma e indicação de saída de áudio.</em></p>
</div>

<br>

### 4. Leitura de QR Code e Confirmação de Pareamento
* **Gatilho:** Enquadramento do código QR do interlocutor na câmera do aplicativo.
* **Comportamento Visual:** Linha guia de varredura deslocando-se suavemente dentro da moldura central, seguida pela mudança da borda para Verde Estado (`#1B7A43`) e exibição de selo de confirmação (`Sessão Conectada`) antes de abrir o diálogo pareado.
* **Propósito em UX:** Elimina dúvidas sobre o sucesso da conexão entre os dois aparelhos, agilizando o início do atendimento presencial.

<div align="center">
  <img src="micro-04-qrcode-pareamento.gif" width="320" alt="Microinteração de leitura de QR Code e confirmação de pareamento" />
  <p><em>GIF 4 — Varredura e feedback positivo de pareamento entre dispositivos.</em></p>
</div>

<br>

### 5. Escuta Ativa e Tradução Bidirecional com IA
* **Gatilho:** Toque e manutenção (ou ativação) do botão de microfone (`Falar resposta`) pelo interlocutor.
* **Comportamento Visual:** O botão assume a cor Roxo Empatia (`#6A1B9A`) com ondas sonoras rítmicas e suaves que reagem à captação de voz; ao finalizar, os pictogramas correspondentes surgem de forma escalonada na tela do comunicador.
* **Propósito em UX:** Indica claramente ao atendente leigo quando o sistema está ouvindo sua fala e quando a tradução visual já está pronta para o usuário de CAA.

<div align="center">
  <img src="micro-05-dialogo-ia.gif" width="320" alt="Microinteração de captação de voz e tradução em pictogramas com IA" />
  <p><em>GIF 5 — Animação de escuta ativa do microfone e exibição dos pictogramas traduzidos.</em></p>
</div>

<br>

### 6. Alternância de Contingência (`Online` ↔ `Offline`)
* **Gatilho:** Perda de conexão com a internet ou ativação manual do modo offline na barra inferior.
* **Comportamento Visual:** O badge superior transiciona suavemente de Verde (`Online`) para Âmbar (`Offline` com ícone `cloud_off`), exibindo um aviso discreto no topo (*"Modo sem internet ativo — pacotes locais disponíveis"*) sem bloquear a tela atual.
* **Propósito em UX:** Comunica uma ruptura de rede de forma calma e previsível, assegurando que o diálogo continue sem interrupções.

<div align="center">
  <img src="micro-06-modo-offline.gif" width="320" alt="Microinteração de transição para modo offline" />
  <p><em>GIF 6 — Transição de status Online para Offline e ativação dos pacotes locais.</em></p>
</div>

<br>

## ♿ Critérios de Conforto Sensorial e Acessibilidade nas Animações

Para respeitar o perfil neurodivergente do público-alvo e as boas práticas da WCAG:
* **Duração Controlada:** Todas as transições operam entre `150ms` e `300ms`, evitando lentidão que atrase a comunicação urgente ou rapidez excessiva que cause susto visual.
* **Suavidade de Movimento:** Uso exclusivo de curvas *Ease In-Out* e *Smart Animate* no Figma, sem efeitos de piscamento (*flashing*), rotações bruscas ou paralaxe agressiva.
* **Redundância de Informação:** Nenhuma microanimação transmite estado apenas por movimento ou cor — todas são acompanhadas por mudança de ícone e rótulo textual.
