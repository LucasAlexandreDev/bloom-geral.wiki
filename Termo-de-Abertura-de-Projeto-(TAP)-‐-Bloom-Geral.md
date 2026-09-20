
<p align="center">
<img width="900" height="300" alt="logo_bloom" src="https://github.com/user-attachments/assets/b52399c0-e592-4d06-b1a3-d0ae48b5926e" />
</p>

# Termo de Abertura de Projeto (TAP) — Bloom

> **Bloom — Saúde Mental dos Estudantes**
>
> Plataforma digital voltada ao bem-estar, organização, autoconhecimento e acolhimento de estudantes.

---

## Controle de Versão

| Versão | Data | Autor | Descrição |
|---|---|---|---|
| 1.0 | 18/09/2026 | [Lucas Alexandre](https://github.com/LucasAlexandreDev) | Criação do documento |

---

# 1. Informações do Projeto

| Campo | Informação |
|---|---|
| **Projeto** | Bloom — Saúde Mental dos Estudantes |
| **Aplicação** | Bloom |
| **Significado** | Florescer, representando recomeço, desenvolvimento, autoconhecimento e evolução |
| **Data de Início** | 04/09/2026 |
| **Data de Término** | 30/11/2026 |
| **Instituição** | SENAI Jandira |
| **Curso** | Técnico em Desenvolvimento de Sistemas |
| **Tipo** | Trabalho de Conclusão de Curso (TCC) |
| **Metodologia** | Scrum |
| **Plataformas** | Web e Mobile |
| **Banco de Dados** | MySQL |
| **Versionamento** | Git e GitHub |
| **Documentação das APIs** | Swagger |

### 1.1 Stakeholders

| Stakeholder | Participação |
|---|---|
| **SENAI Jandira** | Acompanhamento acadêmico do projeto |
| **Professores** | Orientação, acompanhamento e avaliação técnica |
| **Equipe de desenvolvimento** | Planejamento, desenvolvimento, testes e entrega |
| **Estudantes** | Público principal da plataforma |
| **Instituições de ensino** | Utilização do ambiente institucional |

### 1.2 Equipe de Desenvolvimento

| Integrante | Responsabilidade Principal |
|---|---|
| **[Lucas Alexandre](https://github.com/LucasAlexandreDev)** | Gestão do Projeto e Back-End |
| **[Gisele](https://github.com/Gisele06)** | Banco de Dados e Front-End Institucional |
| **[Gabriel](https://github.com/GabrielWuWR)** | Front-End Estudante |
| **[Alice](https://github.com/trixiealice)** | Front-End Estudante e Mobile |
| **[Israel](https://github.com/japahashi)** | Front-End Institucional |

As responsabilidades definem a área principal de cada integrante, mas todos poderão colaborar em discussões, revisões, testes e decisões técnicas.

### 1.3 Gestor do Projeto (PM)

**[Lucas Alexandre](https://github.com/LucasAlexandreDev)**

Responsável pelo planejamento, acompanhamento das atividades, organização das sprints e integração entre as áreas do projeto.

---

# 2. Resumo Executivo

O **Bloom** é uma plataforma digital voltada ao bem-estar dos estudantes, desenvolvida como Trabalho de Conclusão de Curso do Técnico em Desenvolvimento de Sistemas do SENAI Jandira.

A plataforma reúne recursos de:

- bem-estar;
- organização;
- estudos;
- autoconhecimento;
- acolhimento;
- busca por apoio.

O projeto possui dois ambientes principais:

- **Estudante:** espaço pessoal para bem-estar, organização, estudos, autoconhecimento e acolhimento.
- **Instituição:** espaço para acompanhamento agregado, prevenção, acolhimento, comunicação, eventos e contexto acadêmico.

O estudante poderá, de forma opcional, vincular-se a uma instituição por meio de um código de acesso.

---

# 3. Justificativa

Estudantes podem enfrentar dificuldades relacionadas à pressão acadêmica, organização, sobrecarga, questões emocionais e necessidade de apoio.

O Bloom busca reunir esses recursos em uma única plataforma, oferecendo ferramentas de organização, autocuidado, estudos, autoconhecimento e acolhimento.

Para as instituições, a plataforma permitirá visualizar informações agregadas que possam apoiar ações preventivas e o acompanhamento do bem-estar estudantil.

O projeto também possibilita aplicar conhecimentos de gestão, UX/UI, Banco de Dados, Back-End, Front-End, Mobile, APIs, microsserviços, testes e implantação.

---

# 4. Definição do Projeto

## 4.1 Objetivo

Desenvolver o **Bloom** até **30/11/2026**, oferecendo uma plataforma voltada ao bem-estar e à rotina dos estudantes, com ambientes Web e Mobile.

### Estudante

- Cadastro e autenticação;
- Perfil;
- Check-in emocional;
- Diário;
- Anotações;
- Calendário;
- Tarefas;
- Pomodoro;
- Exercícios;
- Música e sons;
- Conquistas;
- Mascote;
- ChatBot;
- Acolhimento;
- Vínculo institucional.

### Instituição

- Visão geral;
- Panorama de bem-estar;
- Necessidades identificadas;
- Períodos de atenção;
- Ações preventivas;
- Acolhimento;
- Pessoas de apoio;
- Rede de apoio;
- Eventos;
- Comunicação;
- Contexto acadêmico;
- Configurações.

### Estrutura Técnica

- API Gateway;
- API de Autenticação;
- API Estudante;
- API Instituição;
- API Chatbot;
- Banco de Dados MySQL;
- Swagger;
- Git / GitHub;
- Integração Web, Mobile e Back-End;
- Deploy dos componentes.

---

## 4.2 Escopo

### Inclui

#### Planejamento

- Requisitos;
- Regras de negócio;
- EAP/WBS;
- Cronograma;
- TAP;
- Prototipação;
- Documentação técnica.

#### Desenvolvimento

- Banco de Dados;
- Back-End;
- Front-End Web;
- Aplicação Mobile;
- APIs;
- API Gateway;
- Testes;
- Integração;
- Deploy.

#### Design

- Identidade visual;
- Interfaces Web;
- Interfaces Mobile;
- Componentização;
- Responsividade;

#### Integrações

- Serviço de música;
- Google Maps;
- Serviço de IA;
- Cloudinary;
- Serviço de e-mail;

### Não Inclui

- Diagnóstico clínico;
- Tratamento psicológico ou psiquiátrico;
- Atendimento clínico pela plataforma;
- Monitoramento individual pela instituição;
- Exposição do diário ou histórico pessoal do estudante;
- Sistema completo de gestão escolar;
- Gestão financeira;
- Módulo familiar;
- Serviços próprios de emergência;
- Marketplace ou pagamentos;
- API separada para Web e Mobile.

> Funcionalidades secundárias poderão ser reduzidas ou adiadas para versões futuras conforme o andamento do projeto.

---

## 4.3 Entregáveis

| Categoria | Entregável |
|---|---|
| Gestão | WEB, TAP, README e Cronograma |
| Requisitos | Documento de requisitos: RF, RNF e RN |
| UX/UI | Protótipos e Identidade visual |
| Banco de Dados | Modelos conceitual, lógico e físico |
| Back-End | API Gateway, API Autenticação, API Estudante, API Instituição, API Chatbot e Swagger |
| Front-End | Web Estudante e Web Instituição  |
| Mobile | Aplicação Mobile |
| Integração | Web, Mobile e APIs |
| Testes | Testes de endpoints e integração |
| Deploy | Ambientes e aplicações disponibilizados |
| Versionamento | Repositórios GitHub |

---

# 5. Documentações

- [Requisitos](https://drive.google.com/drive/folders/1IgGRtH8Y6VZXTuRTXdRBRwPtk7pY_Nam?usp=sharing)
- [WBS](https://miro.com/welcomeonboard/azhPY3V1Q2tXd0kxNExqbzJqS0gzd1BYODZWY2RNZXV4cy9EZldBUVpsRmVyK0hWY2ViZjJHMjI0a01Fc003cHp5emlNYWZzVDFKaWIyZStBZGRtY0ViL2FtcUlUSXZENEp4Wmp2TnRUbXJSQks0T1FBUGd6ZGZWMGEvM2I2ZFZ3VHhHVHd5UWtSM1BidUtUYmxycDRnPT0hdjE=?share_link_id=217741407892)
- [Protótipos](https://www.figma.com/design/TW3Q7xZefEDFw7CBK2OshW/TCC?node-id=0-1&t=mHqe21X5G6LwTwHQ-1)
- [Swagger]()

# 6. Premissas e Restrições

## 6.1 Premissas

- O projeto seguirá o cronograma acadêmico.
- O desenvolvimento será realizado em sprints.
- O Banco de Dados utilizará MySQL.
- As APIs serão documentadas com Swagger.
- O projeto terá versões Web e Mobile.
- O Back-End utilizará arquitetura baseada em APIs e microsserviços.
- O vínculo institucional será opcional.
- A instituição visualizará informações agregadas.
- Serviços externos poderão ser utilizados quando necessários.
- O escopo poderá ser priorizado durante as sprints.

## 6.2 Restrições

- Prazo final: **30/11/2026**.
- Disponibilidade limitada da equipe em parte do projeto.
- Curva de aprendizado no desenvolvimento Mobile.
- Dependência de serviços externos.
- Dependência da integração entre as diferentes áreas.
- Necessidade de controle do escopo.
- O projeto possui finalidade acadêmica.
- A plataforma não substitui serviços profissionais de saúde.

---

# 7. Milestones

| Milestone | Entrega | Data |
|---|---|---:|
| **M1 — Planejamento** | TAP, requisitos, WBS e organização inicial | 18/09/2026 |
| **M2 — Banco de Dados** | Modelos conceitual e lógico | 18/09/2026 |
| **M3 — Estrutura Técnica** | APIs, repositórios e documentação inicial | Setembro/2026 |
| **M4 — Desenvolvimento** | Autenticação, Banco e principais módulos | Outubro/2026 |
| **M5 — MVP Web** | Principais funcionalidades integradas | Novembro/2026 |
| **M6 — Mobile** | Aplicação Mobile integrada | Novembro/2026 |
| **M7 — Testes e Deploy** | Validação, correções e implantação | 23–27/11/2026 |
| **M8 — Entrega** | Entrega final do TCC | **30/11/2026** |

---

# 8. Principais Riscos

## 8.1 Risco Técnico

**Risco:** dificuldades na integração entre Banco de Dados, APIs, Gateway, Web e Mobile.

**Mitigação:** desenvolvimento incremental, Swagger, testes individuais e testes de integração.

## 8.2 Risco de Prazo

**Risco:** quantidade de funcionalidades superior ao tempo disponível.

**Mitigação:** priorização das funcionalidades essenciais, acompanhamento das sprints e redução de escopo quando necessário.

## 8.3 Risco de Equipe

**Risco:** diferenças de experiência e disponibilidade entre os integrantes.

**Mitigação:** divisão de tarefas, colaboração, revisões e acompanhamento do gestor.

## 8.4 Risco de Integrações

**Risco:** limitações ou indisponibilidade de serviços externos.

**Mitigação:** testes antecipados, utilização de mocks e alternativas quando necessárias.

## 8.5 Risco de Privacidade

**Risco:** exposição inadequada de informações pessoais relacionadas ao bem-estar.

**Mitigação:** autenticação, autorização, controle de acesso e utilização de dados agregados no ambiente institucional.

---

# 9. Fluxo de Caixa

Para o planejamento acadêmico, foram definidos os seguintes valores de referência:

| Integrante | Valor de Referência |
|---|---:|
| **Lucas** | R$ 30,00/h |
| **Gisele** | R$ 30,00/h |
| **Gabriel** | R$ 30,00/h |
| **Israel** | R$ 15,00/h |
| **Alice** | R$ 15,00/h |

> Os valores são referências acadêmicas utilizadas para estimativa de custos do projeto.

O custo total será consolidado a partir das horas previstas no WBS de cada área.

---

# 10. Identidade Visual

A identidade do Bloom é baseada no conceito de **florescer**, representando crescimento, recomeço, autoconhecimento e evolução.

### 10.1 Paleta de Cores

| Cor | Código       |
|---     |-----------|
| | `#` |
| | `#` |
| | `#` |
| | `#` |

### 10.2 Tipografia

- **** — títulos e destaques;
- **** — textos e interface.

A identidade busca transmitir **acolhimento, tranquilidade e profissionalismo**.

A **capivara** é utilizada como mascote da plataforma, principalmente em elementos de interação, conquistas e gamificação.

---

# 11. Conclusão

O **Bloom — Saúde Mental dos Estudantes** tem como objetivo oferecer uma plataforma que reúna recursos de bem-estar, organização, estudos, autoconhecimento e acolhimento em um único ambiente.

O projeto também estabelece uma conexão com instituições de ensino por meio de informações agregadas, ações preventivas, acolhimento, comunicação e contexto acadêmico.

Com a integração de Web, Mobile, APIs, Banco de Dados e serviços externos, o Bloom permitirá à equipe aplicar de forma prática os conhecimentos adquiridos durante o curso.

A entrega do projeto está prevista para **30/11/2026**, considerando as prioridades e o cronograma definidos pela equipe.