# 📱 Design Final e Protótipo Interativo — YouTalking

Este documento apresenta o protótipo interativo de alta fidelidade desenvolvido no **Figma Design**, detalhando a arquitetura de telas, as transições configuradas e a coerência direta com os artefatos de modelagem produzidos anteriormente (Matriz CSD, Personas PATHY, Metamensagem, HTAs, Diagramas MoLIC e Sketches da Versão A).

<br>

## 🔗 Acesso ao Protótipo Interativo (Figma Design)

> **Link do Protótipo Navegável:** [Abrir Protótipo Interativo do YouTalking no Figma](https://www.figma.com/proto/Hxw1INAVq6Le57mtTIH7uB/Sem-t%C3%ADtulo?node-id=0-1&t=OhQQvriltPNfN0c6-1)  
> *Permissão configurada: Qualquer pessoa com o link pode visualizar e interagir (`Anyone with the link can view`).*

No arquivo do Figma, a navegação está organizada em **dois fluxos independentes** na aba *Prototype*:
1. **Fluxo 01 — Tutorial (Onboarding):** Sequência dedicada ao primeiro acesso, apresentando as funcionalidades centrais do sistema.
2. **Fluxo 02 — Aplicação Principal:** Jornada completa de autenticação, seleção de papel (`Sou comunicador` / `Sou ouvinte`), escolha de contexto, pareamento via QR Code, comunicação com IA e contingência offline.

<br>

## 🚀 Tutorial Inicial (Onboarding)

Conforme diretriz de usabilidade para primeiros acessos, o **Tutorial (Onboarding)** está isolado em um fluxo próprio no Figma, permitindo visualizar a progressão sequencial e as interações de avanço entre as **5 telas introdutórias**:

<div align="center">
 <img width="1130" height="231" alt="image" src="https://github.com/user-attachments/assets/60df0a61-8f55-45e2-b585-e897b9e47e5b" /
  <p><em>Figura 1 — Sequência completa das 6 telas do Tutorial (Onboarding) e conexões de navegação no Figma.</em></p>
</div>

| Tela | Título na Interface | Objetivo Comunicativo e Interação |
| :---: | :--- | :--- |
| **01** | **Bem-vindo** | Recepciona o usuário com a identidade visual do YouTalking e oferece ação direta (`Continuar`) para iniciar a apresentação guiada. |
| **02** | **Existem várias formas de falar** | Apresenta os 4 contextos principais (Hospital, Restaurante, Transporte e Social) e explica como o toque nos pictogramas gera fala sintetizada. |
| **03** | **Dois aparelhos, uma conexão** | Demonstra o pareamento rápido via leitura de QR Code, permitindo que comunicador e atendente dialoguem sem precisar entregar o celular. |
| **04** | **Mais compreensão, menos barreiras** | Explica a tradução bidirecional por Inteligência Artificial, que converte a fala do interlocutor em pictogramas na tela do comunicador. |
| **05** | **Funciona mesmo sem internet** | Tranquiliza o usuário quanto à disponibilidade offline mediante pacotes locais baixados previamente, finalizando com o botão `Vamos lá!`. |
| **06** | **Entrar ou Criar Conta** | Convida o usuário a realizar seu cadastro. |

<br>

## 🖥️ Fluxo Principal e Telas do Design Final

O fluxo principal consolida as decisões ergonômicas validadas nos *sketches* da **Versão A** (lista vertical com alvos amplos, navegação inferior ao alcance do polegar e ausência de atalhos que ocultem instruções críticas).

<div align="center">
  <img width="1920" height="1080" alt="MAPEAMENTO DE TELAS - HEURÍSTICAS DE NIELSEN pdf" src="https://github.com/user-attachments/assets/09941c6b-1d73-400a-82c3-f4d5debd00d9" />
  <p><em>Figura 2 — Mapa de telas e conexões interativas do fluxo principal no Figma Design.</em></p>
</div>

<br>

### Módulos e Telas Exportadas

#### A. Acesso e Personalização de Perfil (`telas-01-a-03/`)
* **Login (`01-login.png`):** Autenticação por e-mail e senha, recuperação de acesso e botões de login social (Google e Apple).
* **Criação de Conta (`02-cadastro.png`):** Formulário com validação visual em tempo real dos requisitos de senha (mínimo de 8 caracteres, letra maiúscula e número).
* **Escolha de Papel (`03-escolha-perfil.png`):** Cartões amplos de seleção entre **`Sou comunicador`** (emissor de CAA) e **`Sou ouvinte`** (interlocutor/atendente), adaptando a interface à perspectiva de cada participante.

#### B. Tela Inicial Contextual e Pareamento (`telas-04-a-06/`)
* **Tela Inicial Contextual (`04-home-contextual.png`):**
  * Cabeçalho com saudação personalizada e **badge semântico de estado** (`Online` em verde / `Offline` em âmbar).
  * Campo de busca rápida de vocabulário.
  * Cartão de destaque **`Comunique-se à distância`** (atalho direto para pareamento via QR Code).
  * Cartão **`Sugestão por localização`** (identificação automática do ambiente atual).
  * Acesso a **`Rotinas salvas`** e **lista vertical** dos 4 contextos essenciais (**Hospital, Restaurante, Transporte e Social**).
  * Barra de navegação inferior fixa (`Início`, `Pranchas`, `Offline`, `Perfil`).
* **Leitor de QR Code (`05-escanear-qrcode.png`):** Moldura de captura centralizada com instrução clara para parear a sessão entre dois dispositivos.

#### C. Comunicação Multimodal e Contingência (`telas-07-a-10/`)
* **Prancha Contextual (`06-prancha-contexto.png`):** Grade de pictogramas de alto contraste organizados por ambiente (ex.: *Hospital* — "Estou com dor", "Preciso de ajuda", "Onde fica o banheiro?"), com reprodução imediata de áudio ao toque.
* **Diálogo Bidirecional com IA (`07-dialogo-ia.png`):** Visualização em formato de conversa onde a frase escolhida pelo comunicador aparece em destaque para o ouvinte, e o botão de microfone (`Falar resposta`) transcreve a voz do atendente em pictogramas e texto simples.
* **Modo Contingência — Tela Única Local (`08-tela-unica-offline.png`):** Ativado automaticamente quando não há conexão com a internet (ou via aba `Offline`), permitindo alternar o turno de leitura no mesmo aparelho usando pacotes locais baixados.
* **Perfil, Acessibilidade e Saída Segura (`09-perfil-acessibilidade.png`):** Controle de tamanho de fonte, ativação de alto contraste, gerenciamento de pacotes offline e modal de confirmação antes de encerrar a sessão.

<div align="center">
  <img src="grade-telas-finais.png" width="90%" alt="Telas Principais em Alta Fidelidade do YouTalking" />
  <p><em>Figura 3 — Detalhe das telas de Tela Inicial Contextual, Prancha de Pictogramas, Diálogo com IA e Modo Offline.</em></p>
</div>

<br>

## 🔄 Rastreabilidade: Coerência entre TP2 e Design Final

A tabela abaixo demonstra como cada artefato modelado na etapa de concepção (TP2) foi materializado nas interações do protótipo no Figma:

| Artefato do TP2 | Decisão Modelada | Materialização no Protótipo (TP3) |
| :--- | :--- | :--- |
| **HTA 01 — Autenticar Perfil** | Cadastro simples e distinção clara entre quem emite e quem recebe mensagens. | Telas de *Login*, *Criar Conta* e seleção binária entre `Sou comunicador` e `Sou ouvinte`. |
| **HTA 02 — Escolher Contexto** | Reduzir tempo de busca por meio de contextos prontos, localização e rotinas. | Lista vertical na *Tela Inicial* com *Sugestão por localização*, *Rotinas salvas* e os 4 ambientes do MVP. |
| **HTA 03 — Parear Sessão** | Conectar comunicador e interlocutor sem precisar entregar o aparelho pessoal. | Cartão *Comunique-se à distância* na Home levando diretamente à tela *Escaneie o QR Code*. |
| **HTA 04 — Comunicar com IA** | Traduzir pictogramas em voz e converter a resposta falada do atendente em figuras. | Tela de *Diálogo com IA* com saída de áudio instantânea e captura de voz com retorno visual em pictogramas. |
| **HTA 05 & MoLIC (Ruptura Offline)** | Garantir continuidade da conversa mesmo sem sinal de internet. | Badge de status `Offline` em âmbar, aba dedicada de pacotes locais e fluxo de *Tela Única Local*. |
| **HTA 06 & MoLIC (Saída Segura)** | Prevenir perda acidental de sessão e adaptar legibilidade. | Tela de *Perfil* com ajustes de fonte/contraste e diálogo de confirmação antes de sair da conta. |
| **Sketches — Versão A** | Ergonomia motora (alvos grandes e barra inferior na zona do polegar). | Layout vertical espaçado, botões de altura mínima `48px` e *Bottom Navigation Bar* fixa. |
