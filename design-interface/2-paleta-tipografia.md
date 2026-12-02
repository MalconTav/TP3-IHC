# 🎨 2. Paleta de Cores e Tipografia — YouTalking

Este documento define a direção visual de cores e tipografia do **YouTalking**, estruturada para garantir conforto sensorial a pessoas neurodivergentes (TEA), leitura instantânea por interlocutores leigos e conformidade com os critérios de acessibilidade da **WCAG 2.1 (níveis AA e AAA)** e do **Material Design 3**.

---

## 🌈 Paleta de Cores

A paleta do **YouTalking** deriva das cores do logotipo institucional, calibradas em tonalidades de alto contraste e baixa agressividade visual para evitar fadiga ou sobrecarga sensorial.

### 1. Cores Principais e de Identidade

| Papel | Nome da Cor | HEX | RGB | Significado, Psicologia e Propósito |
| :--- | :--- | :--- | :--- | :--- |
| **Primária** | **Azul Confiança** | `#1565C0` | `21, 101, 192` | Transmite calma, estabilidade sensorial, segurança e clareza. Utilizada em botões principais, cabeçalhos ativos, ícones selecionados e ações primárias do comunicador. |
| **Secundária** | **Verde-Esmeralda Acolhimento** | `#00695C` | `0, 105, 92` | Remete a empatia, equilíbrio, autonomia e bem-estar. Aplicada na identificação do perfil ouvinte/interlocutor, cartões de apoio e ações complementares. |
| **Destaque (IA)** | **Roxo Empatia** | `#6A1B9A` | `106, 27, 154` | Associado à inclusão, neurodiversidade e tecnologia assistiva. Destaca os recursos de **Tradução Bidirecional com Inteligência Artificial**. |

### 2. Cores Neutras (Superfícies e Tipografia)

| Papel | Nome da Cor | HEX | RGB | Propósito na Interface |
| :--- | :--- | :--- | :--- | :--- |
| **Fundo Base** | **Branco Suave** | `#F8FAFC` | `248, 250, 252` | Fundo geral das telas; reduz o brilho excessivo do branco puro e melhora o conforto visual em uso prolongado. |
| **Superfície** | **Branco Puro** | `#FFFFFF` | `255, 255, 255` | Fundo dos cartões de contexto, pranchas de pictogramas e campos de diálogo, criando separação limpa sem ruído visual. |
| **Texto Primário** | **Grafite Profundo** | `#1E293B` | `30, 41, 59` | Títulos, frases geradas pelos pictogramas e falas transcritas pela IA, assegurando leitura imediata à distância. |
| **Texto Secundário** | **Ardósia Neutro** | `#475569` | `71, 85, 105` | Subtítulos, descrições de apoio, instruções de onboarding e rótulos auxiliares. |

### 3. Cores Semânticas (Feedback e Estado do Sistema)

| Estado | Nome da Cor | HEX | RGB | Aplicação no Sistema |
| :--- | :--- | :--- | :--- | :--- |
| **Sucesso / Online** | **Verde Estado** | `#1B7A43` | `27, 122, 67` | Indicador de conexão ativa (`Online`), confirmação de envio de mensagem e pareamento concluído via QR Code. |
| **Alerta / Offline** | **Âmbar Contingência** | `#B45309` | `180, 83, 9` | Indicador de modo sem internet (`Offline — Pacote Local Ativo`), alertando sobre limitações de IA sem interromper a comunicação. |
| **Erro / Saída Segura** | **Vermelho Alerta** | `#B91C1C` | `185, 28, 28` | Mensagens de erro de validação, falha na leitura de QR Code e confirmação crítica antes de encerrar a sessão/conta. |

---

## ♿ Validação de Acessibilidade e Contraste (WebAIM)

Todos os pares de texto e botões da interface foram validados no **WebAIM Contrast Checker**, atingindo no mínimo o nível **WCAG AA (`4.5:1`)** para textos normais e **WCAG AAA (`7.0:1`)** para leitura principal:

| Combinação de Cores (Texto / Fundo) | Taxa de Contraste | Classificação WCAG | Uso na Interface |
| :--- | :---: | :---: | :--- |
| `#1E293B` sobre `#FFFFFF` | **14.62 : 1** | **AAA** (Aprovado) | Textos principais e falas dos pictogramas |
| `#475569` sobre `#FFFFFF` | **7.58 : 1** | **AAA** (Aprovado) | Subtítulos e descrições secundárias |
| `#FFFFFF` sobre `#6A1B9A` | **9.39 : 1** | **AAA** (Aprovado) | Botões e selos de Inteligência Artificial |
| `#FFFFFF` sobre `#00695C` | **6.61 : 1** | **AA** (Normal) / **AAA** (Grande) | Ações secundárias e perfil Ouvinte |
| `#FFFFFF` sobre `#1565C0` | **5.75 : 1** | **AA** (Normal) / **AAA** (Grande) | Botões primários e perfil Comunicador |
| `#FFFFFF` sobre `#1B7A43` | **5.37 : 1** | **AA** (Normal) / **AAA** (Grande) | Badge de status `Online` e confirmações |
| `#FFFFFF` sobre `#B45309` | **5.02 : 1** | **AA** (Normal) / **AAA** (Grande) | Badge de status `Offline` (contingência) |
| `#FFFFFF` sobre `#B91C1C` | **6.47 : 1** | **AA** (Normal) / **AAA** (Grande) | Alertas de erro e botão de sair da conta |

*(Anexar nesta pasta as capturas de tela dos testes realizados em [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)).*

---

## 🔤 Tipografia

A escolha tipográfica combina duas famílias gratuitas disponíveis no **Google Fonts**, selecionadas para equilibrar acolhimento visual e máxima legibilidade em telas móveis:

### 1. Fonte Primária (Títulos e Destaques): **Nunito**
* **Características:** Fonte sem serifa com terminais suavemente arredondados e proporções equilibradas.
* **Justificativa:** Dialoga diretamente com os cantos arredondados do logotipo do **YouTalking** e dos cartões da interface, transmitindo proximidade e amigabilidade sem comprometer a nitidez dos títulos.

### 2. Fonte Secundária (Corpo de Texto, Pictogramas e Interface): **Inter**
* **Características:** Fonte sem serifa projetada especificamente para interfaces digitais, com altura-x elevada, espaçamento generoso e clara distinção entre caracteres semelhantes (como `I`, `l` e `1`).
* **Justificativa:** Garante leitura rápida e sem ambiguidades tanto para usuários de CAA quanto para interlocutores leigos que precisam ler frases curtas em ambientes movimentados.

### 3. Escala Tipográfica (Hierarquia no Figma)

| Estilo | Família | Peso | Tamanho | Altura de Linha | Uso no Aplicativo |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Display / Onboarding** | Nunito | ExtraBold (`800`) | `28 px` | `36 px` | Títulos das telas de boas-vindas (Onboarding) |
| **Título de Tela (H1)** | Nunito | Bold (`700`) | `24 px` | `32 px` | Cabeçalhos principais (ex.: *"Olá, Kathleen"*, *"Escolha o contexto"*) |
| **Título de Seção (H2)** | Nunito | Bold (`700`) | `20 px` | `28 px` | Categorias de contexto (Hospital, Restaurante, Transporte, Social) |
| **Frase de Diálogo** | Inter | SemiBold (`600`) | `18 px` | `26 px` | Texto exibido ao interlocutor na tela de comunicação/IA |
| **Corpo e Botões** | Inter | Medium (`500`) | `16 px` | `24 px` | Rótulos de botões principais, campos de formulário e instruções |
| **Rótulo de Pictograma** | Inter | SemiBold (`600`) | `14 px` | `20 px` | Legenda direta abaixo de cada figura nas pranchas de CAA |
| **Legenda / Status** | Inter | Regular (`400`) | `12 px` | `16 px` | Indicadores `Online/Offline`, dicas auxiliares e barra de navegação |

---

## 🔗 Referências Técnicas
* **WebAIM Contrast Checker:** [https://webaim.org/resources/contrastchecker/](https://webaim.org/resources/contrastchecker/)
* **Material Design 3 — Color & Typography:** [https://m3.material.io/styles/typography/overview](https://m3.material.io/styles/typography/overview)
* **Google Fonts (Nunito & Inter):** [https://fonts.google.com/](https://fonts.google.com/)
