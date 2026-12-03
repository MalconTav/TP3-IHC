# ✨  Microinterações e Microanimações — YouTalking

Este documento apresenta as microinterações projetadas no protótipo do **YouTalking** no Figma Design. No contexto da Comunicação Aumentativa e Alternativa (CAA) e do Transtorno do Espectro Autista (TEA), cada microanimação foi planejada para **fornecer feedback imediato, orientar o olhar sem causar sobrecarga sensorial** e tornar o estado do sistema transparente tanto para o comunicador quanto para o interlocutor leigo.

<br>

## 🎬 Demonstrações das Microinterações

### 1. Progresso Guiado no Tutorial (Onboarding)
* **Gatilho:** Toque no botão `Continuar` ou gesto de deslize horizontal (*Drag*) entre as 5 telas iniciais.
* **Comportamento Visual:** Transição lateral suave (*Smart Animate*, `250ms`, curva *Ease Out*) acompanhada pelo preenchimento progressivo dos indicadores de página na base da tela.
* **Propósito em UX:** Comunica claramente em qual etapa da introdução o usuário está e quanto falta para acessar o aplicativo, evitando sensação de desorientação.

<div align="center">
<img width="430" height="798" alt="Captura de tela 2026-12-03 122400" src="https://github.com/user-attachments/assets/6bce9a43-520c-41ac-8a51-efb16ef6043b" />
  <p><em>GIF 1 — Transição entre etapas e atualização do indicador de progresso no Onboarding.</em></p>
</div>

<br>

### 2. Seleção de Papel (`Sou comunicador` vs. `Sou ouvinte`)
* **Gatilho:** Toque em um dos cartões de perfil na tela de personalização.
* **Comportamento Visual:** O cartão selecionado recebe borda ativa de `2px` (Azul `#1565C0` para comunicador ou Verde-Esmeralda `#00695C` para ouvinte), leve elevação de sombra e preenchimento sutil do fundo, enquanto o botão `Confirmar` passa do estado desabilitado para ativo (`150ms`).
* **Propósito em UX:** Confirma visualmente a escolha antes do avanço e reduz erros de seleção em dispositivos móveis.

<div align="center">
<img width="448" height="798" alt="Captura de tela 2026-12-03 122452" src="https://github.com/user-attachments/assets/98d1e045-62f1-483d-88e4-86de3351d325" />
  <p><em>GIF 2 — Destaque visual e ativação de botão ao selecionar o papel de uso.</em></p>
</div>

<br>

### 3. Acionamento de Pictograma e Emissão de Voz (Feedback Multimodal)
* **Gatilho:** Toque em qualquer cartão de pictograma dentro de uma prancha contextual (ex.: *Hospital* ou *Restaurante*).
* **Comportamento Visual:** Leve compressão de escala no toque (`96%` em `100ms`), destaque da borda do cartão, animação pulsante no ícone de alto-falante (`volume_up`) durante a reprodução do áudio e exibição ampliada da frase na área de leitura rápida.
* **Propósito em UX:** Garante ao usuário de CAA que seu toque foi registrado mesmo em ambientes barulhentos (como hospitais ou transportes), sincronizando estímulo visual e sonoro.

<div align="center">
 <img width="438" height="790" alt="Captura de tela 2026-12-03 122631" src="https://github.com/user-attachments/assets/8038af93-7906-4194-8fb2-3f62234ca665" />

  <p><em>GIF 3 — Feedback tátil/visual no cartão de pictograma e indicação de saída de áudio.</em></p>
</div>

<br>

### 4. Leitura de QR Code e Confirmação de Pareamento
* **Gatilho:** Enquadramento do código QR do interlocutor na câmera do aplicativo.
* **Comportamento Visual:** Linha guia de varredura deslocando-se suavemente dentro da moldura central, seguida pela mudança da borda para Verde Estado (`#1B7A43`) e exibição de selo de confirmação (`Sessão Conectada`) antes de abrir o diálogo pareado.
* **Propósito em UX:** Elimina dúvidas sobre o sucesso da conexão entre os dois aparelhos, agilizando o início do atendimento presencial.

<div align="center">
  <img width="412" height="786" alt="Captura de tela 2026-12-03 122709" src="https://github.com/user-attachments/assets/bdcbff2b-84a9-4b97-8ce4-d04de67ec45f" />

  <p><em>GIF 4 — Varredura e feedback positivo de pareamento entre dispositivos.</em></p>
</div>

<br>

### 5. Escuta Ativa e Tradução Bidirecional com IA
* **Gatilho:** Toque e manutenção (ou ativação) do botão de microfone (`Falar resposta`) pelo interlocutor.
* **Comportamento Visual:** O botão assume a cor Roxo Empatia (`#6A1B9A`) com ondas sonoras rítmicas e suaves que reagem à captação de voz; ao finalizar, os pictogramas correspondentes surgem de forma escalonada na tela do comunicador.
* **Propósito em UX:** Indica claramente ao atendente leigo quando o sistema está ouvindo sua fala e quando a tradução visual já está pronta para o usuário de CAA.

<div align="center">
  <img width="342" height="750" alt="image" src="https://github.com/user-attachments/assets/db997bd1-a2e1-4853-8084-b3b34c49b9f0" />

  <p><em>GIF 5 — Animação de escuta ativa do microfone e exibição dos pictogramas traduzidos.</em></p>
</div>

<br>


## ♿ Critérios de Conforto Sensorial e Acessibilidade nas Animações

Para respeitar o perfil neurodivergente do público-alvo e as boas práticas da WCAG:
* **Duração Controlada:** Todas as transições operam entre `150ms` e `300ms`, evitando lentidão que atrase a comunicação urgente ou rapidez excessiva que cause susto visual.
* **Suavidade de Movimento:** Uso exclusivo de curvas *Ease In-Out* e *Smart Animate* no Figma, sem efeitos de piscamento (*flashing*), rotações bruscas ou paralaxe agressiva.
* **Redundância de Informação:** Nenhuma microanimação transmite estado apenas por movimento ou cor — todas são acompanhadas por mudança de ícone e rótulo textual.
