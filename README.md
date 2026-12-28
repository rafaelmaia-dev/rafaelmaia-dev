<p align="center">
  <img src="./assets/pixel-studio.svg" width="100%" alt="Rafael Maia — Pixel Studio: quarto de dev noturno em pixel art com terminal" />
</p>

<p align="center">
  <img src="./assets/studio-overview.svg" width="100%" alt="Resumo e sobre Rafael Maia" />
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

### Projetos em Destaque

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Decifra — Segurança Explicável</h4>
      <p><sub><code>Fase 2 · MVP Etapa 2.2</code> · <code>48/48 testes</code> · <code>MIT</code> · <code>R$ 0/mês</code> · <code>Privado</code></sub></p>
      <p>
        Aplicação 100% web (sem instaladores <code>.exe</code>) que calcula o <strong>SHA-256 localmente no navegador</strong> (<code>Web Worker</code> + <code>Blob.slice</code> + <code>hash-wasm</code>), consulta bases públicas (<strong>MalwareBazaar</strong> e <strong>CIRCL Hashlookup / NSRL</strong>) e traduz alertas de arquivos, jogos e mods em <strong>Modos Simples e Técnico</strong> — distinguindo <em>"sem registro"</em> de <em>"seguro"</em>.
      </p>
      <ul>
        <li><strong>Zero Upload &amp; SSRF IP Pinning:</strong> API recusa upload (<code>415</code>/<code>413</code>/<code>422</code>), allowlist HTTPS exata, bloqueio de CGNAT (<code>100.64.0.0/10</code>) e rate limit via HMAC-SHA256 com salt diário.</li>
        <li><strong>Arquitetura Hexagonal:</strong> Python 3.12, FastAPI, Pydantic v2, PostgreSQL, Redis/Upstash (Singleflight + Circuit Breaker) e front-end React + TypeScript + Vite.</li>
        <li><strong>Glass-Box &amp; Governança:</strong> Raio-X dos bastidores, espectro <em>Falso Positivo em Jogos/Mods vs. Malware Real</em> (<code>WriteProcessMemory</code>, <code>UPX</code>), 13 agentes dev vs. 8 runtime e <code>QG-01..QG-10</code> (NIST SSDF).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>AgentWire — Coding Agents News</h4>
      <p><sub><code>Fase 0 concluída · Fase 1 ativa</code> · <code>MIT</code> · <a href="https://github.com/rafaelmaia-dev/agent-wire">Ver repositório</a></sub></p>
      <p>
        Plataforma self-hosted (<strong>Telegram Bot + Web Portal</strong>) que monitora releases, breaking changes e alertas de segurança de coding agents (<strong>Claude Code, OpenAI Codex, Antigravity/Gemini, Cursor, Windsurf, Cline, MCPs</strong>). Pipeline determinístico e auditável — a LLM (Groq) atua apenas na geração de briefs técnicos estruturados.
      </p>
      <ul>
        <li><strong>Dois processos sobre PostgreSQL:</strong> <em>Worker</em> (<code>APScheduler</code> → <code>HTTPX</code> → <code>nh3</code> XSS → Dedup → <code>Groq</code> → <code>Telegram</code>) + <em>API FastAPI</em> (JWT, publicação manual Human-in-the-Loop e painel público <code>/status</code>).</li>
        <li><strong>Segurança &amp; Ambientes:</strong> sanitização XSS em Rust (<code>nh3</code>), polling sem webhooks, LGPD e isolamento estrito <code>dev</code> / <code>test</code> / <code>qa</code> / <code>prod</code>.</li>
        <li><strong>Status atual:</strong> <code>config.py</code>, <code>database.py</code>, modelos, Alembic, <code>article_repository.py</code> e <code>fetcher.py</code> prontos; <code>parser.py</code> em andamento. Metas de 70%/90% de cobertura.</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/studio-stack.svg" width="100%" alt="Stack e Ferramentas — Python, Rust, FastAPI, PostgreSQL, DevSecOps e Redes" />
</p>

### Outros Repositórios

| Projeto | Descrição | Stack | Link |
| :--- | :--- | :--- | :--- |
| **API Google** | Script em Python com requisições HTTP (`GET`) para consumo, parsing e tratamento de respostas de APIs externas. | `Python` `HTTP/REST` | [rafaelmaia-dev/api-google](https://github.com/rafaelmaia-dev/api-google) |
| **Calculadora Algorítmica Interativa** | Aplicação de terminal em Python com menu interativo, laços `while` para validação de entrada, controle de fluxo e CI/CD. | `Python` `GitHub Actions` | [rafaelmaia-dev/calculadora-while](https://github.com/rafaelmaia-dev/calculadora-while) |

### Experiência & Formação

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Experiência em TI</strong>
      <br/><br/>
      <strong>Auxiliar de Instalação · Procfit</strong><br/>
      <sub>ago/2026 – atual</sub><br/>
      Instalações de PDV e pré-venda, configuração e suporte a VPNs.
      <br/><br/>
      <strong>Estagiário de Infraestrutura · Instituto Almai</strong><br/>
      <sub>nov/2025 – jul/2026</sub><br/>
      Redes, ambientes corporativos e suporte técnico Nível 1 e 2.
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
      <strong>Extras &amp; Idioma</strong><br/>
      <sub>Redes com Wireshark (Udemy) · Git e GitHub (Udemy) · Inglês (CNA Master)</sub>
    </td>
  </tr>
</table>

### Próximos Passos

- [x] **FastAPI: APIs Modernas e Assíncronas com Python** — concluído em nov/2026
- [x] **Decifra · Fase 1** — contrato REST v1.1.0, `TM-01..TM-20` e NIST SSDF aprovados em 17/12/2026
- [ ] **Decifra · Fase 2 (MVP · Etapa 2.2)** — 48/48 testes passando; avançar para integração MalwareBazaar + CIRCL e front-end Glass-Box
- [ ] **AgentWire · Fase 1** — concluir `parser.py` (`nh3`), briefs via Groq, Telegram, API JWT e painel `/status`
- [ ] **DevSecOps** — consolidar SonarQube/SonarCloud, Bandit, `pip-audit`, Gitleaks, Trivy e OWASP ZAP nos pipelines

<br/>

<p align="center">
  <img height="155" src="https://github-readme-stats.vercel.app/api?username=rafaelmaia-dev&show_icons=true&locale=pt-br&bg_color=0D1117&title_color=FDE68A&icon_color=F59E0B&text_color=C9D1D9&border_color=21262D&border_radius=10" alt="Estatísticas do GitHub de Rafael Maia" />
  <img height="155" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rafaelmaia-dev&layout=compact&langs_count=6&locale=pt-br&bg_color=0D1117&title_color=FDE68A&text_color=C9D1D9&border_color=21262D&border_radius=10" alt="Linguagens mais usadas por Rafael Maia" />
</p>