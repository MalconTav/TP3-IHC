# 🧪 Heurísticas de Nielsen, UX, Acessibilidade e Comunicabilidade — YouTalking

Este documento apresenta a análise de qualidade de uso do protótipo final do **YouTalking**, detalhando a aplicação das **10 Heurísticas de Usabilidade de Nielsen**, os critérios de **acessibilidade (WCAG 2.1 e ergonomia motora/sensorial)** e as evidências de **comunicabilidade e signos metalinguísticos (Engenharia Semiótica)** presentes nas telas.



## 🧭 Heurísticas de Usabilidade de Nielsen

Cada tela do protótipo no Figma foi projetada para atender às 10 heurísticas de Jakob Nielsen, garantindo fluidez tanto para usuários de Comunicação Aumentativa e Alternativa (CAA) quanto para interlocutores leigos sob pressão de tempo:

<div align="center">
  <img width="1920" height="505" alt="image" src="https://github.com/user-attachments/assets/190c9af7-3758-43f7-bf24-1cf3f913caac" />

  <p><em>Figura 1 — Evidências visuais das heurísticas aplicadas na Tela Inicial, Prancha Contextual, Diálogo com IA e Perfil.</em></p>
</div>

| # | Heurística de Nielsen | Onde e Como se Manifesta no YouTalking |
| :---: | :--- | :--- |
| **1** | **Visibilidade do status do sistema** | • **Indicador de progresso no Tutorial:** Os 4 pontos na base das telas de apresentação destacam em roxo a etapa atual (`1/4` a `4/4`), e o botão final muda de `Continuar` para `Vamos lá?` ao concluir a sequência.<br>• **Estado ativo na Autenticação:** No seletor superior, a opção `Entrar` possui preenchimento escuro ativo (diferenciando-a de `Criar conta`), e os campos de `E-mail` e `Senha` contam com bordas bem definidas que sinalizam as áreas de interação. |
| **2** | **Correspondência entre o sistema e o mundo real** | • **Pictogramas cotidianos:** A tela *"Existem várias formas de falar"* exibe 4 ícones familiares (talheres/alimentação, hospital/saúde, ônibus/transporte e grupo de pessoas/social) acompanhados de linguagem natural (*"toque nas figuras e deixe o app falar por você"*).<br>• **Vocabulário convencional:** A tela de acesso utiliza termos conhecidos como `"E-mail"`, `"Senha"`, `"Entrar"` e `"Criar conta"`, tornando a navegação intuitiva sem jargões técnicos. |
| **3** | **Controle e liberdade do usuário** | • **Navegação livre e atalho de saída:** A seta de retorno (`←`) no canto superior esquerdo permite voltar à tela anterior a qualquer momento, enquanto o botão `Pular` (em laranja no canto superior direito) permite avançar direto para o login sem percorrer todo o tutorial.<br>• **Recuperação de acesso:** A opção `"Esqueceu sua senha?"` permite recuperar a conta sem precisar criar um novo cadastro. |
| **4** | **Consistência e padrões** | • **Identidade visual uniforme:** Uso consistente da paleta em tons de verde-petróleo (`#05665D` / `#084C4C`), laranja (`#F66B00`) e fundo claro (`#FAF8F6`) em todas as telas.<br>• **Padronização de componentes:** Botões primários em pílula na base (`Conhecer >`, `Continuar`, `Vamos lá?`, `Entrar`), campos `E-mail` e `Senha` com mesmas dimensões e bordas, e botões de autenticação externa (`Entrar com Google` e `Entrar com Apple`) seguindo o mesmo padrão visual. |
| **5** | **Prevenção de erros** | • **Separação e rotulagem clara dos campos:** Os campos `E-mail` e `Senha` são bem espaçados e possuem rótulos posicionados diretamente acima de cada entrada, evitando confusão no preenchimento.<br>• **Alvos amplos e isolados:** Botões largos na base das telas reduzem toques acidentais durante o fluxo. |
| **6** | **Reconhecimento em vez de memorização** | • **Rótulos persistentes:** Os nomes dos campos (`E-mail` e `Senha`) permanecem visíveis acima das áreas de digitação durante o preenchimento, sem exigir memorização.<br>• **Signos visuais reconhecíveis:** Os logotipos oficiais do **Google** e da **Apple** facilitam a identificação imediata das alternativas de login, e os pictogramas do logotipo **YouTalking** reforçam a proposta inclusiva do aplicativo. |
| **7** | **Flexibilidade e eficiência de uso** | • **Múltiplas possibilidades de acesso:** O usuário pode autenticar-se por e-mail/senha ou agilizar a entrada via **Google** e **Apple**, além de alternar rapidamente entre `Entrar` e `Criar conta` no topo da tela.<br>• **Atalho para usuários recorrentes:** A opção `Pular` no tutorial permite ir diretamente para a autenticação. |
| **8** | **Estética e design minimalista** | • **Baixa carga sensorial e cognitiva:** Distribuição limpa e centralizada dos elementos sobre fundo claro, com textos curtos (um conceito por tela no tutorial) e ausência de excesso de informações, mantendo uma aparência acolhedora e acessível. |
| **9** | **Ajudar usuários a reconhecer, diagnosticar e recuperar-se de erros** | • **Suporte à falha de acesso:** O link `"Esqueceu sua senha?"` está posicionado em destaque laranja logo abaixo do campo de senha, facilitando a recuperação rápida em caso de erro de credencial.<br>• **Orientação preventiva de conexão:** A tela *"Funciona mesmo sem internet"* informa previamente como manter vocabulários e rotinas disponíveis caso ocorra falta de conexão. |
| **10** | **Ajuda e documentação** | • **Tutorial guiado em 5 telas:** As telas iniciais (*"Bem-vindo!"*, *"Existem várias formas de falar"*, *"Dois aparelhos, uma conexão"*, *"Mais compreensão, menos barreiras"* e *"Funciona mesmo sem internet"*) funcionam como documentação visual objetiva para usuários de primeiro acesso, complementadas por identificações claras na tela de login. |



## ♿ Considerações de Acessibilidade e UX Inclusiva

Por atender pessoas no espectro autista (TEA), usuários não oralizados e interlocutores diversos, a interface incorpora critérios rigorosos de acessibilidade física, visual e cognitiva:

* **Contraste de Cores (WCAG 2.1 AA / AAA):** Todos os pares de texto e botões atingem razão de contraste superior a `4.5:1` (chegando a `14.62:1` nos textos principais), validados no *WebAIM Contrast Checker*.
* **Tamanho e Espaçamento das Áreas de Toque (Lei de Fitts):** Todos os botões interativos, cartões de contexto e pictogramas respeitam a área mínima de `48 × 48 dp` com espaçamento seguro entre alvos, reduzindo barreiras para usuários com dificuldades motoras finas.
* **Redundância Multimodal (Visual + Textual + Sonora):** Nenhuma informação depende exclusivamente de cor ou ícone. Cada ação combina **pictograma + rótulo textual curto + saída de voz sintetizada (TTS)**.
* **Conforto Sensorial:** Uso de cores de baixa saturação agressiva, cantos arredondados e transições suaves (`150ms–300ms`), prevenindo desconforto ou sobrecarga visual.
* **Personalização na Tela de Perfil:** Controles dedicados para aumentar o tamanho da fonte, ativar modo de alto contraste e gerenciar pacotes de voz/pictogramas offline.
* **Textos Alternativos e Semântica:** Todos os pictogramas e ícones possuem descrições textuais equivalentes (*alt text* / rótulos acessíveis) compatíveis com leitores de tela nativos (TalkBack / VoiceOver).



## 💬 Comunicabilidade e Signos Metalinguísticos (Engenharia Semiótica)

Sob a perspectiva da **Engenharia Semiótica**, a interface atua como preposto dos projetistas, comunicando continuamente ao usuário **como o sistema funciona, o que pode ser feito em cada tela e qual é o estado atual da interação** por meio de signos estáticos, dinâmicos e metalinguísticos:

<div align="center">
  <img width="1920" height="505" alt="image" src="https://github.com/user-attachments/assets/70df5a8c-7d1e-44c3-8935-0ef815a5e1f7" />

  <p><em>Figura 2 — Exemplos de signos metalinguísticos que explicam regras de uso e estados do sistema ao usuário.</em></p>
</div>

| Elemento / Signo na Interface | Tipo de Signo | Mensagem Metalinguística Transmitida ao Usuário |
| :--- | :--- | :--- |
| **5 Telas de Onboarding** (*"Dois aparelhos, uma conexão"*, *"Funciona mesmo sem internet"*) | **Metalinguístico** | Explica explicitamente o modelo conceitual do aplicativo antes do uso, mostrando como parear celulares e o que esperar do modo offline. |
| **Cartões de Papel** (`Sou comunicador` vs. `Sou ouvinte`) | **Metalinguístico / Estático** | Clarifica que o sistema possui dois papéis complementares e adapta os controles conforme quem está segurando o aparelho. |
| **Badges de Status** (`Online` em verde / `Offline` em âmbar com ícone `cloud_off`) | **Dinâmico / Metalinguístico** | Comunica o estado técnico da rede e sinaliza implicitamente quais recursos estão disponíveis (IA completa online vs. pacotes locais offline). |
| **Moldura de Enquadramento no Leitor de QR Code** + texto guia | **Metalinguístico** | Orienta fisicamente o usuário sobre onde posicionar a câmera e informa que a leitura conectará os dois dispositivos sem troca de aparelho. |
| **Ícone de Alto-Falante (`volume_up`) dentro dos Pictogramas** | **Estático / Metalinguístico** | Sinaliza que o cartão não é apenas uma imagem estática, mas um botão interativo que "fala" em voz alta ao ser tocado. |
| **Ondas Sonoras no Botão de Microfone da IA** | **Dinâmico** | Comunica ao interlocutor leigo que o sistema está captando sua voz ativamente e irá convertê-la em figuras para o usuário de CAA. |
| **Modal de Confirmação ao Sair da Conta** | **Metalinguístico** | Alerta sobre a consequência da ação (encerramento da sessão ativa) e oferece opção segura de cancelamento antes de efetivar a saída. |
