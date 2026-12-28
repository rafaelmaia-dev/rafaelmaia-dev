<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Rafael Maia — Back-end em Python e Rust, APIs assíncronas e segurança aplicada" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rafael-maia-508554232"><strong>LinkedIn</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/rafaelmaia-dev/agent-wire"><strong>AgentWire</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/rafaelmaia-dev?tab=repositories"><strong>Repositórios</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:rafaelnetomaiar@gmail.com"><strong>rafaelnetomaiar@gmail.com</strong></a>
</p>

<br/>

Estudante de **Sistemas de Informação na FALS** (6º semestre · previsão dez/2027), baseado em Santos/SP. Vim da infraestrutura — suporte Nível 1/2, redes, PDV e VPNs — e hoje foco em **desenvolvimento back-end (Python, Rust, FastAPI, PostgreSQL)** e segurança aplicada (**AppSec / DevSecOps**).

Busco **estágio ou vaga júnior em back-end** trabalhando com APIs, dados e sistemas onde confiabilidade e segurança importam desde o desenho.

<p><img src="./assets/rule.svg" width="100%" alt="" /></p>

### 01 · Decifra — Segurança Explicável para Arquivos, Jogos e Mods

`Fase 2 · MVP em andamento (Etapa 2.2)` · `48/48 testes` · `MIT` · `Orçamento R$ 0/mês` · `Repositório privado`

Aplicação 100% web (sem instaladores `.exe` ou extensões) que traduz alertas de segurança sobre arquivos, jogos, mods e executáveis em **Modos Simples e Técnico** — distinguindo *"sem registro"* de *"seguro"*, sem nunca subir o arquivo para um servidor.

<p>
  <img src="./assets/arch-decifra.svg" width="100%" alt="Arquitetura Hexagonal e Zero File Upload do Decifra" />
</p>

| Frente | Implementação |
| :--- | :--- |
| **Privacidade & Zero Upload** | `Web Worker` (`Blob.slice` + `hash-wasm`) calcula apenas o **SHA-256** no navegador e descarta os bytes. A API recusa uploads (`415`/`413`/`422`) e aplica rate limit via HMAC-SHA256 com salt diário, sem armazenar IP bruto. |
| **Defesa contra SSRF & Injection** | **SSRF Guard com IP Pinning** (allowlist HTTPS exata, `follow_redirects=False`, bloqueio de IPs privados e CGNAT `100.64.0.0/10`), severidade determinística sem tool-calling, `safe_fallback`, CSP e defanging (`exemplo[.]com`). |
| **Arquitetura & Fontes** | Hexagonal + Contract-First (**Python 3.12**, **FastAPI**, **Pydantic v2**, **PostgreSQL**, **Redis/Upstash** com Singleflight e Circuit Breaker; front-end **React + TypeScript + Vite**). Fontes MVP: **MalwareBazaar** e **CIRCL Hashlookup / NSRL**. |
| **Relatório & Governança** | Relatório em 2 camadas × 2 modos com **Raio-X (Glass-Box)** e espectro **Falso Positivo em Jogos/Mods vs. Malware Real** (`WriteProcessMemory`, `UPX`). Fase 1 (contrato REST v1.1.0, `TM-01..TM-20`, NIST SSDF) aprovada em 17/12/2026. |

<p><img src="./assets/rule.svg" width="100%" alt="" /></p>

### 02 · AgentWire — Plataforma Self-Hosted de Notícias sobre Coding Agents

`Fase 0 concluída · Fase 1 ativa` · `MIT` · [Abrir repositório](https://github.com/rafaelmaia-dev/agent-wire)

Plataforma self-hosted (**Telegram Bot + Web Portal**) que acompanha releases, breaking changes e alertas de segurança de coding agents (**Claude Code, OpenAI Codex, Antigravity/Gemini, Cursor, Windsurf, Cline, MCPs** e afins). Não é um agente autônomo: é um **pipeline determinístico e auditável** onde a LLM (Groq) atua apenas na geração de briefs técnicos estruturados.

<p>
  <img src="./assets/arch-agentwire.svg" width="100%" alt="Arquitetura do AgentWire — Worker Assíncrono, PostgreSQL e Portal Web" />
</p>

| Frente | Implementação |
| :--- | :--- |
| **Dois processos desacoplados** | **Worker** (`APScheduler` → `HTTPX` → `nh3` → Dedup → `PostgreSQL` → `Groq` → `Telegram`) e **API + Web Portal** (`FastAPI` com JWT para publicação manual Human-in-the-Loop + painel público `/status`). |
| **Segurança & Isolamento** | Sanitização de HTML/URLs contra XSS com `nh3` (Rust), allowlist `http/https`, coleta mínima (LGPD), polling sem webhooks públicos e trava de inicialização se o banco não corresponder a `APP_ENV` (`dev`, `test`, `qa`, `prod`). |
| **Progresso atual** | **Pronto:** `src/config.py`, `src/database.py`, modelos (`Feed`, `Article`, `Delivery`), migrações Alembic, `article_repository.py` e `fetcher.py` assíncrono (`MockTransport`). **Em andamento:** `parser.py` (`nh3`). |
| **Qualidade & DevSecOps** | Metas de **70% de cobertura global / 90% em módulos críticos** (`pytest` + regressão cumulativa), SonarQube/SonarCloud, Ruff, Bandit, `pip-audit`, Gitleaks, Trivy e Docker multi-stage. |

<p><img src="./assets/rule.svg" width="100%" alt="" /></p>

### 03 · Outros Repositórios

| Projeto | Descrição | Stack | Link |
| :--- | :--- | :--- | :--- |
| **API Google** | Script em Python executando requisições HTTP (`GET`) para prática de consumo, parsing e tratamento de respostas de APIs externas. | `Python` `HTTP/REST` | [rafaelmaia-dev/api-google](https://github.com/rafaelmaia-dev/api-google) |
| **Calculadora Algorítmica Interativa** | Aplicação de terminal em Python com menu interativo, loops `while` para validação de entrada, controle de fluxo e CI/CD. | `Python` `GitHub Actions` | [rafaelmaia-dev/calculadora-while](https://github.com/rafaelmaia-dev/calculadora-while) |

<p><img src="./assets/rule.svg" width="100%" alt="" /></p>

### 04 · Stack & Ferramentas

<p>
  <img src="./assets/stack-matrix.svg" width="100%" alt="Matriz Técnica — Aplicação, Dados, DevSecOps e Infraestrutura" />
</p>

<p><img src="./assets/rule.svg" width="100%" alt="" /></p>

### 05 · Trajetória & Formação

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Experiência em TI</strong>
      <br/><br/>
      <strong>Auxiliar de Instalação · Procfit</strong><br/>
      <sub>ago/2026 – atual</sub><br/>
      Instalações de PDV e pré-venda, configuração e suporte a VPNs em operação real.
      <br/><br/>
      <strong>Estagiário de Infraestrutura · Instituto Almai</strong><br/>
      <sub>nov/2025 – jul/2026</sub><br/>
      Administração de redes, ambientes corporativos e suporte técnico Nível 1 e 2.
    </td>
    <td width="50%" valign="top">
      <strong>Formação &amp; Cursos</strong>
      <br/><br/>
      <strong>Bacharelado em Sistemas de Informação · FALS</strong><br/>
      <sub>6º semestre · previsão dez/2027</sub>
      <br/><br/>
      <strong>FastAPI: APIs Modernas e Assíncronas com Python</strong><br/>
      <sub>Udemy · Geek University · 12,5 h · concluído nov/2026</sub>
      <br/><br/>
      <strong>Cursos extras &amp; Idioma</strong><br/>
      <sub>Redes com Wireshark (Udemy) · Git e GitHub (Udemy) · Inglês (CNA Master)</sub>
    </td>
  </tr>
</table>

<p><img src="./assets/rule.svg" width="100%" alt="" /></p>

### 06 · Próximos Marcos

- [x] **FastAPI: APIs Modernas e Assíncronas com Python** — concluído em nov/2026
- [x] **Decifra · Fase 1** — contrato REST v1.1.0, `TM-01..TM-20` e NIST SSDF aprovados em 17/12/2026
- [ ] **Decifra · Fase 2 (MVP · Etapa 2.2)** — 48/48 testes passando; avançar para integração MalwareBazaar + CIRCL e interface Glass-Box
- [ ] **AgentWire · Fase 1** — concluir `parser.py` (`nh3`), briefs via Groq, Telegram, API JWT e painel `/status`
- [ ] **DevSecOps** — consolidar SonarQube/SonarCloud, Bandit, `pip-audit`, Gitleaks, Trivy e OWASP ZAP nos pipelines

<p><img src="./assets/rule.svg" width="100%" alt="" /></p>

<p align="center">
  <img height="155" src="https://github-readme-stats.vercel.app/api?username=rafaelmaia-dev&show_icons=true&locale=pt-br&bg_color=0D1117&title_color=F0EFEA&icon_color=FF4D2A&text_color=8B949E&border_color=21262D&border_radius=8" alt="Estatísticas do GitHub de Rafael Maia" />
  <img height="155" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rafaelmaia-dev&layout=compact&langs_count=6&locale=pt-br&bg_color=0D1117&title_color=F0EFEA&text_color=8B949E&border_color=21262D&border_radius=8" alt="Linguagens mais usadas por Rafael Maia" />
</p>

<br/>

<p align="center">
  <sub>Aberto a conversas sobre back-end, segurança, Decifra e AgentWire — <a href="https://www.linkedin.com/in/rafael-maia-508554232">LinkedIn</a> ou <a href="mailto:rafaelnetomaiar@gmail.com">rafaelnetomaiar@gmail.com</a>.</sub>
</p>