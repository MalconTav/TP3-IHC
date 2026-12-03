# 🎨 2. Paleta de Cores e Tipografia — YouTalking

Este documento define a direção visual de cores e tipografia do **YouTalking**, estruturada para garantir conforto sensorial a pessoas neurodivergentes (TEA), leitura instantânea por interlocutores leigos e conformidade com os critérios de acessibilidade da **WCAG 2.1 (níveis AA e AAA)** e do **Material Design 3**.

---

## 🌈 Paleta de Cores

<div align="center">
  <img width="2560" height="1592" alt="image" src="https://github.com/user-attachments/assets/3822ab51-fd8f-405b-ab3c-d09fad5fbbce" />

  <p><em>Figura 1 — Paleta cromática oficial do YouTalking: escala de verdes-petróleo/ciano (base comunicativa e acolhimento) e escala de laranjas quentes sobre fundo off-white (ações e destaques).</em></p>
</div>

A paleta foi construída a partir de uma **harmonia complementar entre tons frios de verde-petróleo/ciano e tons quentes de laranja**, equilibrada por uma superfície clara quente (`#FAF8F6`). Essa combinação reduz a fadiga visual, organiza a hierarquia das telas e guia intuitivamente o olhar entre leitura e ação sem gerar sobrecarga sensorial.

### 1. Escala Primária — Verdes-Petróleo e Ciano (Acolhimento, Calma e Estrutura)

| Papel | Nome da Cor | HEX | RGB | Significado, Psicologia e Propósito |
| :--- | :--- | :--- | :--- | :--- |
| **Primária Escura** | **Petróleo Profundo** | `#084C4C` | `8, 76, 76` | Transmite estabilidade, serenidade e alto foco. Utilizada nos cabeçalhos principais (*Entrar*, *Home*, *Contextos*), títulos de destaque e textos sobre superfícies claras. |
| **Primária Base** | **Esmeralda Petróleo** | `#05665D` | `5, 102, 93` | Remete a acolhimento, segurança e equilíbrio emocional. Aplicada nos botões principais de avanço (`Continuar`, `Entrar`, `Vamos lá?`) e cartões de ação primária. |
| **Secundária Média** | **Turquesa Médio** | `#058285` | `5, 130, 133` | Associa clareza comunicativa e fluidez. Usada em degradês suaves de cabeçalho, indicadores de etapas ativas e elementos de apoio na navegação. |
| **Destaque Frio** | **Ciano Luminoso** | `#18C9CA` | `24, 201, 202` | Representa tecnologia assistiva, conexão e modernidade. Aplicada em detalhes gráficos, badges de status `Online` (com texto escuro `#084C4C`) e bordas de destaque. |

### 2. Escala Secundária — Laranjas Quentes e Superfície Base (Ação, Energia e Respiro)

| Papel | Nome da Cor | HEX | RGB | Significado, Psicologia e Propósito |
| :--- | :--- | :--- | :--- | :--- |
| **Acento Escuro** | **Laranja Terracota** | `#C05600` | `192, 86, 0` | Comunica atenção com sobriedade e legibilidade. Utilizado em textos de alerta, links secundários de alto contraste e indicadores de contingência (`Offline`). |
| **Ação e Destaque** | **Laranja Vibrante** | `#F66B00` | `246, 107, 0` | Desperta energia, prontidão e foco imediato. Aplicado nos botões de chamada rápida (`Conectar`, `Abrir`), atalhos de pareamento via QR Code e link `Pular` no tutorial. |
| **Apoio Quente** | **Tangerina Suave** | `#FC953E` | `252, 149, 62` | Oferece calor humano e leveza sem agressividade visual. Usado em ilustrações, estados de *hover*/seleção suave e realces secundários nos cartões. |
| **Fundo Base** | **Branco Quente Suave** | `#FAF8F6` | `250, 248, 246` | Fundo geral das telas; substitui o branco puro (`#FFFFFF`) por uma tonalidade levemente acolhedora que reduz o reflexo excessivo e melhora o conforto sensorial em uso prolongado. |

---

## ♿ Validação de Acessibilidade e Contraste (WebAIM)

Os pares de cores utilizados em textos, botões e indicadores da interface foram verificados no **WebAIM Contrast Checker**, respeitando os critérios da **WCAG 2.1**:
* Cores escuras (`#084C4C`, `#05665D`, `#058285` e `#C05600`) garantem leitura nítida com texto branco (`#FFFFFF`) ou sobre o fundo claro (`#FAF8F6`), atingindo os níveis **AA (`4.5:1`)** e **AAA (`7.0:1`)**.
* Cores luminosas (`#18C9CA`, `#F66B00` e `#FC953E`) são combinadas com tipografia escura (`#084C4C`) ou utilizadas como elementos gráficos e indicadores de interface (`≥ 3.0:1`).

| Combinação de Cores (Texto / Fundo) | Taxa de Contraste | Classificação WCAG | Uso na Interface |
| :--- | :---: | :---: | :--- |
| `#084C4C` sobre `#FAF8F6` | **9.26 : 1** | **AAA** (Aprovado) | Títulos principais, frases dos pictogramas e textos sobre o fundo base |
| `#FFFFFF` sobre `#084C4C` | **9.78 : 1** | **AAA** (Aprovado) | Cabeçalhos escuros, abas ativas e botões de alto contraste |
| `#FFFFFF` sobre `#05665D` | **6.85 : 1** | **AA** (Normal) / **AAA** (Grande) | Botões principais (`Continuar`, `Entrar`, `Vamos lá?`) |
| `#05665D` sobre `#FAF8F6` | **6.48 : 1** | **AA** (Normal) / **AAA** (Grande) | Ícones ativos, subtítulos destacados e links de ação |
| `#084C4C` sobre `#18C9CA` | **4.77 : 1** | **AA** (Normal) / **AAA** (Grande) | Badges de status (`Online`) e etiquetas informativas |
| `#FFFFFF` sobre `#058285` | **4.63 : 1** | **AA** (Normal) / **AAA** (Grande) | Cartões de destaque e cabeçalhos intermediários |
| `#FFFFFF` sobre `#C05600` | **4.60 : 1** | **AA** (Normal) / **AAA** (Grande) | Alertas de contingência (`Offline`) e avisos críticos |
| `#084C4C` sobre `#FC953E` | **4.40 : 1** | **AA** (Texto Grande / UI) | Destaques suaves, seleções e elementos ilustrativos |
| `#084C4C` sobre `#F66B00` | **3.27 : 1** | **AA** (Texto Grande / UI) | Botões de ação rápida (`Conectar`, `Abrir`) e ícones de chamada |

*(Anexar nesta pasta as capturas de tela dos testes realizados em [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)).*



## 🔤 Tipografia

A escolha tipográfica combina quatro famílias gratuitas disponíveis no **Google Fonts**, selecionadas para equilibrar identidade visual, conforto cognitivo e máxima legibilidade para usuários de CAA e interlocutores leigos[cite: 31]:

### 1. Fonte Primária (Títulos e Cabeçalhos): **DM Sans**
* **Características:** Fonte sem serifa geométrica de baixo contraste, com formas limpas, proporções equilibradas e excelente clareza em tamanhos médios e grandes.
* **Justificativa:** Confere modernidade e organização visual aos títulos das telas (*Tutorial*, *Home*, *Contextos*), dialogando com os cantos arredondados dos cartões sem adicionar ruído visual.

### 2. Fonte de Acessibilidade e Diálogo (CAA e Leitura Rápida): **Atkinson Hyperlegible**
* **Características:** Desenvolvida especificamente para maximizar a distinção entre caracteres semelhantes (como `I`, `l`, `1` e `0`, `O`), com formas abertas e espaçamento otimizado para baixa visão e processamento cognitivo.
* **Justificativa:** É o pilar de inclusão tipográfica do aplicativo, aplicada nos **rótulos dos pictogramas**, na barra de **Ação Rápida** e nas **frases de diálogo**, garantindo leitura instantânea e sem ambiguidades tanto para usuários neurodivergentes quanto para atendentes.

### 3. Fonte de Interface e Controles (UI): **Inter**
* **Características:** Fonte sem serifa projetada para interfaces digitais, com altura-x elevada e alta nitidez em elementos pequenos.
* **Justificativa:** Utilizada nos campos de formulário (*Login* e *Cadastro*), botões de ação, indicadores de status (`Online`/`Offline`) e rótulos da barra de navegação inferior.

### 4. Fonte de Apoio Editorial e Destaque Humanizado: **Bitter**
* **Características:** Fonte serifada contemporânea (*slab serif* suave) projetada especificamente para leitura confortável em telas digitais.
* **Justificativa:** Empregada de forma pontual em citações de acolhimento, mensagens de boas-vindas e destaques informativos do tutorial, trazendo um tom mais humano e empático à comunicação.



### 5. Escala Tipográfica (Hierarquia no Figma)

| Estilo | Família | Peso | Tamanho | Altura de Linha | Uso no Aplicativo |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Display / Onboarding** | DM Sans | Bold (`700`) | `28 px` | `36 px` | Títulos das telas de boas-vindas (*Tutorial 00–03*) |
| **Título de Tela (H1)** | DM Sans | Bold (`700`) | `24 px` | `32 px` | Cabeçalhos principais (ex.: *"Olá, Andrey"*, *"Escolha o contexto"*) |
| **Título de Seção (H2)** | DM Sans | SemiBold (`600`) | `20 px` | `28 px` | Categorias de contexto (*Hospital*, *Restaurante*, *Transporte*, *Social*) |
| **Frase de Diálogo / CAA** | Atkinson Hyperlegible | Bold (`700`) | `18 px` | `26 px` | Texto exibido na barra de *Ação Rápida* e diálogo bidirecional com IA |
| **Destaque Humanizado** | Bitter | Medium (`500`) | `16 px` | `24 px` | Mensagens acolhedoras de apoio e subtítulos conceituais no onboarding |
| **Corpo e Botões (UI)** | Inter | Medium (`500`) | `16 px` | `24 px` | Rótulos de botões principais, campos de formulário e instruções |
| **Rótulo de Pictograma** | Atkinson Hyperlegible | Bold (`700`) | `14 px` | `20 px` | Legenda direta nos cartões de comunicação rápida (ex.: *"QUERO ÁGUA"*) |
| **Legenda / Status** | Inter | Regular (`400`) | `12 px` | `16 px` | Indicadores `Online/Offline`, dicas auxiliares e barra de navegação |


## 🔗 Referências Técnicas

* **WebAIM Contrast Checker:** [https://webaim.org/resources/contrastchecker/](https://webaim.org/resources/contrastchecker/)
* **Material Design 3 — Color & Typography:** [https://m3.material.io/styles/typography/overview](https://m3.material.io/styles/typography/overview)
* **Google Fonts (Nunito & Inter):** [https://fonts.google.com/](https://fonts.google.com/)
