# RELATÓRIO FINAL DO PROJETO DE EXTENSÃO

## **InfoHub UEMG Carangola — Aplicações para Orientação da Comunidade Acadêmica**

---

## 1. Identificação Institucional e Dados Gerais

| Campo | Informação |
| :--- | :--- |
| **Título do Projeto (SIGA Extensão)** | Infohub UEMG - Aplicações para Orientação da Comunidade Acadêmica *(ID 28189 / 2026)* |
| **Instituição / Unidade** | Universidade do Estado de Minas Gerais (UEMG) — Unidade Acadêmica de Carangola |
| **Curso Vinculado** | Bacharelado em Sistemas de Informação |
| **Disciplina Vinculada** | Programação 2 (2º Período) |
| **Coordenador / Docente Responsável** | Prof. Nilton Freitas Junior (Masp: 14587166 \| Titulação: Mestrado \| `nilton.junior@uemg.br`) |
| **Interface / Linha de Extensão** | Ensino / Tecnologia da Informação |
| **Área de Conhecimento / Temática** | Ciências Exatas e da Terra — Ciência da Computação / Tecnologia e Produção |
| **Período de Realização** | 16/09/2026 a 04/12/2026 |
| **Público-Alvo** | Discentes da Unidade Carangola, comunidade acadêmica da UEMG e visitantes da Mostra de Cursos |
| **Financiamento / Custo de Infraestrutura** | Sem financiamento institucional (custo operacional zero) |
| **Plataforma em Produção** | https://infohub-uemgcarangola.vercel.app/ |
| **Repositório Público (Código Aberto)** | [CursoSistemasUEMGCarangola/InfoHub-UEMG-Carangola: Hub de informações dos setores da Unidade Acadêmica de Carangola](https://github.com/CursoSistemasUEMGCarangola/InfoHub-UEMG-Carangola) |

---

## 2. Concepção e Justificativa do Projeto

O **InfoHub UEMG Carangola** foi concebido em atendimento às diretrizes nacionais de **curricularização da extensão universitária** estabelecidas pelo Ministério da Educação (MEC), integrando ensino, pesquisa e extensão na formação dos estudantes do 2º período do curso de Sistemas de Informação.

### 2.1 Problema Identificado
Na rotina acadêmica da Unidade Carangola, informações essenciais sobre processos administrativos, acadêmicos e de apoio estudantil encontravam-se distribuídas em diferentes setores e canais, gerando dificuldades de localização especialmente para estudantes ingressantes e para a comunidade externa interessada nos serviços e cursos da universidade.

### 2.2 Proposta de Solução
Desenvolver uma plataforma digital centralizadora, de autoatendimento e acesso gratuito, atuando como **Hub único de navegação** para **10 portais setoriais informacionais** construídos pelos próprios discentes da disciplina de Programação 2, utilizando tecnologias web padronizadas, design alinhado à identidade visual oficial da UEMG (`https://www.uemg.br/`) e recursos de **Progressive Web App (PWA)** para instalação direta em dispositivos móveis e acesso rápido via leitura de QR Code (inclusive durante a Mostra de Cursos da UEMG).

Ao mesmo tempo, o projeto proporcionou aos estudantes a vivência prática do ciclo completo de desenvolvimento de software — da elicitação de requisitos com servidores reais dos setores da unidade até a prototipação, homologação e publicação em nuvem.

---

## 3. Objetivos Alcançados

Todos os objetivos pedagógicos, extensionistas e tecnológicos definidos na concepção do projeto foram integralmente alcançados:

1. **Centralização e Democratização da Informação Institucional:** Disponibilização de um ponto único de entrada para os 10 principais temas e setores de atendimento da UEMG Carangola, com linguagem clara, fluxos padronizados e acesso direto.
2. **Vivência Profissional em Engenharia de Software e Requisitos:** Capacitação dos discentes do 2º período na condução de entrevistas com *stakeholders* reais, mapeamento de regras de negócio (`AS-IS` / `TO-BE`), especificação ágil (*User Stories* e cenários BDD) e desenvolvimento web assistido por Inteligência Artificial sob supervisão docente.
3. **Fidelidade à Identidade Visual da UEMG:** Reprodução fiel das diretrizes cromáticas, tipográficas e institucionais do portal oficial da universidade, utilizando imagens oficiais da logomarca e da fachada da Unidade Carangola.
4. **Experiência Mobile-First e Instalabilidade (PWA):** Entrega de aplicação responsiva instalável em smartphones e computadores sem dependência de lojas de aplicativos, com carregamento rápido e cache do *App Shell*.
5. **Sustentabilidade, Segurança e Custo Zero:** Arquitetura estática *Zero-Backend*, hospedada gratuitamente na Vercel (Edge CDN) e no GitHub Pages, em conformidade estrita com a Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018).

---

## 4. Metodologia Pedagógica e Atividades Desenvolvidas pelos Discentes

Conforme documentado no *Guia do Projeto de Extensão: InfoHub UEMG Carangola* (`projeto/GUIA DO PROJETO DE EXTENSÃO.pdf`), os estudantes foram organizados em equipes temáticas e executaram o trabalho em **4 etapas estruturadas**, observando rigoroso Código de Ética e Conduta em Campo:

### Etapa 1 — Elicitação com *Stakeholders* Institucionais
* Agendamento formal e realização de entrevistas estruturadas com gestores, coordenadores e servidores responsáveis por cada setor da UEMG Carangola, além de escuta junto a outros discentes para mapear dúvidas recorrentes.
* Coleta de normativas oficiais, portarias, formulários padrão, prazos reais e procedimentos vigentes.

### Etapa 2 — Engenharia de Requisitos e Modelagem Ágil
* Organização e estruturação das informações coletadas em artefatos formais de Engenharia de Software: *User Stories*, Matriz de Regras de Negócio e critérios de aceitação no padrão **BDD (*Given-When-Then* / Dado-Quando-Então*)**.
* Validação preliminar dos fluxos mapeados junto aos responsáveis setoriais para garantir exatidão documental.

### Etapa 3 — Prototipação e Desenvolvimento Web
* Construção das páginas setoriais utilizando **HTML5 Semântico**, **CSS3 Responsivo (Mobile-First)** e **JavaScript Puro (ES6+)**, sem dependência de frameworks pesados ou bancos de dados complexos, priorizando arquitetura da informação, usabilidade e acessibilidade.
* Utilização de plataformas de desenvolvimento assistidas por Inteligência Artificial Generativa como acelerador técnico, com revisão crítica integral pelos alunos e pelo professor orientador.
* Adoção do *boilerplate* institucional padronizado disponibilizado em `templates/setor-boilerplate/` e do manual `GUIA_DO_ESTUDANTE.md`, garantindo unidade visual (Header, Hero e Footer da UEMG), proteção de links externos (`base-uemg.js`) e inclusão de componentes interativos recomendados (FAQ em acordeão, linha do tempo passo a passo, checklist de documentos e canais de atendimento).

### Etapa 4 — Homologação e Entrega Final
* Apresentação dos protótipos funcionais aos gestores dos setores para validação da precisão das informações.
* Publicação dos repositórios no GitHub e disponibilização das páginas setoriais via **GitHub Pages**, integradas ao Hub central.

---

## 5. Construção Técnica do Sistema Central (InfoHub UEMG Carangola)

O portal central em produção (https://infohub-uemgcarangola.vercel.app/) foi desenvolvido de forma iterativa e incremental, documentada no repositório do projeto em fases bem definidas:

### 5.1 Arquitetura e Stack Tecnológica
Adotou-se uma arquitetura **JAMstack Estática Modular (*Zero-Backend*)**, garantindo custo zero de manutenção, alta disponibilidade via CDN global e legibilidade para manutenção futura por turmas subsequentes:
* **Interface e Estilização:** `index.html` com HTML5 semântico (`role="banner"`, `role="main"`, `role="contentinfo"`) e `src/css/style.css` baseado em *Design Tokens* nativos (`#003366` Azul Institucional UEMG, `#002244`, `#e65100` e tons neutros), sem dependências externas de CSS.
* **Catálogo Desacoplado (*Data-Driven*):** Os dados dos 10 setores ficam isolados no módulo declarativo `src/js/services-data.js`, enquanto `src/js/main.js` atua como motor de renderização, gerenciando o grid responsivo **5x2** em telas desktop/tablet (`min-width: 768px`) e **1 coluna fluida** em smartphones.
* **Empacotamento, Qualidade e Testes:** Configurado com **Vite 6**, **ESLint 9 (Flat Config)**, **Prettier** e suíte de testes automatizados **Vitest** (`tests/services.test.js` e `tests/pwa-modals.test.js`), validando integridade dos 10 serviços, manifesto PWA, Service Worker, modais legais e cabeçalhos HTTP.

### 5.2 Progressive Web App (PWA)
* Manifesto configurado em `public/manifest.webmanifest` com ícones vetoriais SVG (`any maskable`) e suporte a instalação na tela inicial (`beforeinstallprompt` e botão dedicado no cabeçalho).
* Service Worker nativo em `public/sw.js` implementando estratégia *Stale-While-Revalidate* para o *App Shell* e isolando requisições de mesma origem para não interferir nos portais setoriais externos.

### 5.3 Segurança, Governança, Transparência de IA e LGPD
* **Cabeçalhos de Segurança HTTP (`vercel.json`):** Aplicação de `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` e `Referrer-Policy: strict-origin-when-cross-origin`.
* **Privacy-by-Design (LGPD):** Nenhuma coleta ou armazenamento de dados pessoais identificáveis (PII), ausência de cookies de rastreamento e uso exclusivo de telemetria anônima agregada (Vercel Web Analytics).
* **Modais Nativos Acessíveis (`<dialog>`):** Inclusão de modais semânticos no rodapé para *"Sobre o Projeto de Extensão"* (incluindo nota explícita de transparência sobre o uso pedagógico de Inteligência Artificial e link para o repositório institucional), *"Termos de Uso"* e *"Política de Privacidade & LGPD"*.

### 5.4 Refinamentos de Produção e Padronização da Navegação
Na etapa final de consolidação em produção:
* Substituição da logomarca do cabeçalho para versão com fundo branco (`logo_uemg_2.jpg`) para otimizar o contraste WCAG AA sobre o azul institucional, além de refinamento textual da seção *Hero* com a foto da fachada da Unidade Carangola.
* Criação do *boilerplate* satélite (`templates/setor-boilerplate/`) para garantir consistência visual entre o Hub e os portais dos alunos.
* Integração das URLs publicadas dos portais setoriais, renomeação do setor para **Estágios Acadêmicos**, ordenação alfabética dos 10 cards na landing page e padronização da abertura de todos os links da página principal (cards, rodapé e modais) na **mesma janela**, evitando dispersão de abas em dispositivos móveis e no modo PWA.

---

## 6. Catálogo Final dos 10 Portais Setoriais

Os 10 temas setoriais mapeados e organizados em ordem alfabética na grade 5x2 da plataforma são:

| Ordem | Setor / Tema | Categoria | Portal / Integração |
| :---: | :--- | :--- | :--- |
| **01** | **Acesso Institucional Perdido** | Sistemas & TI | https://gabriel08dev.github.io/InfoHub-UEMG-Template/ |
| **02** | **Apoio ao Estudante (NAE)** | Assistência & Saúde | https://mariahernands.github.io/InfoHub-NAE/ |
| **03** | **CPA — Avaliação Institucional** | Gestão & Qualidade | https://danielcdesk.github.io/InfoHub-UEMG-Template/ |
| **04** | **Estágios Acadêmicos** | Carreira Acadêmica | https://mannuscripts.github.io/infohub-estagios/ |
| **05** | **Formatura & Colação de Grau** | Secretaria Acadêmica | https://antonionett0ti.github.io/cola-o-encerramento-de-curso-/ |
| **06** | **Guia de Matrícula & Rematrícula** | Registro Escolar | https://linpeak99.github.io/InfoHub-Guias-de-Matricula/ |
| **07** | **Horas Complementares** | Vida Acadêmica | https://gfurtadosc.github.io/InfoHub-UEMG-HorasComplementares/ |
| **08** | **Pesquisa Científica na UEMG** | Iniciação Científica | *Integrado ao catálogo com aviso interativo de validação* |
| **09** | **Revista Científica da UEMG** | Publicações | https://legolasoelfo.github.io/infohub-revista-cientifica/ |
| **10** | **Trabalho de Conclusão de Curso (TCC)** | Graduação | https://ghostgurgel.github.io/InfoHub-UEMG-Template/index.html |

---

## 7. Resultados Obtidos e Impacto Extensionista

* **Entrega Tecnológica em Produção e Código Aberto:** Plataforma web responsiva, instalável (PWA), validada por testes automatizados e disponível publicamente em https://infohub-uemgcarangola.vercel.app/. Todo o código-fonte do projeto encontra-se disponível de forma pública no repositório institucional [CursoSistemasUEMGCarangola/InfoHub-UEMG-Carangola: Hub de informações dos setores da Unidade Acadêmica de Carangola](https://github.com/CursoSistemasUEMGCarangola/InfoHub-UEMG-Carangola), possibilitando auditoria, transparência e evolução contínua por futuras turmas do curso.
* **Impacto para a Comunidade Acadêmica:** Redução da barreira de acesso às informações institucionais da UEMG Carangola para calouros, veteranos, docentes, técnicos e visitantes da Mostra de Cursos, por meio de navegação direta em smartphones e desktops.
* **Impacto Pedagógico e Formativo:** Os estudantes do 2º período de Sistemas de Informação aplicaram na prática conceitos de Programação 2, HTML5, CSS3, JavaScript, versionamento com Git/GitHub, Engenharia de Requisitos, acessibilidade, LGPD e ética profissional em campo, consolidando a indissociabilidade entre ensino e extensão.

---

## 8. Nota de Transparência sobre o Uso de Inteligência Artificial

Em consonância com as diretrizes contemporâneas de ética, transparência acadêmica e inovação pedagógica no ensino superior de computação, registra-se que este projeto utilizou ferramentas de **Inteligência Artificial Generativa (LLMs)** como apoio durante as etapas de concepção arquitetural, engenharia de software e refinamento de código:

* **Pair Programming e Aceleração Técnica:** A IA atuou como assistente técnico sob supervisão direta do professor orientador e dos estudantes, auxiliando na geração de *scaffolding* semântico, refatoração cirúrgica e elaboração de testes automatizados.
* **Engenharia de Sustentação Baseada em Contexto (RAG):** Todas as intervenções técnicas no código do Hub seguiram protocolos estritos de governança, respeitando restrições invioláveis de segurança, ausência de custos e fidelidade à identidade visual da UEMG.
* **Responsabilidade Humana Integral:** Todo o código gerado, decisões arquiteturais, validação de informações junto aos setores, critérios de acessibilidade e verificações de segurança foram criticamente revisados, testados e homologados pelos docentes e discentes responsáveis pela disciplina. A utilização de IA não substitui o rigor conceitual nem a autoria intelectual pedagógica da extensão curricularizada.

---

## 9. Conclusão

O projeto **InfoHub UEMG Carangola** cumpriu integralmente sua proposta de curricularização da extensão universitária na disciplina de Programação 2. Ao unir rigor técnico, arquitetura sustentável de custo zero, conformidade legal e colaboração direta com os setores administrativos e acadêmicos da Unidade Carangola, o projeto entregou uma solução digital funcional, acessível e perene, consolidando-se como instrumento concreto de orientação à comunidade acadêmica e de formação cidadã e profissional dos futuros bacharéis em Sistemas de Informação.
