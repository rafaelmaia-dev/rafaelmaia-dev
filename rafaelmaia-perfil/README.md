<div align="center">

<img width="100%" alt="Rafael Maia — Back-end que sabe onde o código roda" src="./assets/header.svg" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=1100&color=EF4444&center=true&vCenter=true&width=760&lines=STEM+ONLINE+%C2%B7+Do+cabo+de+rede+ao+c%C3%B3digo+back-end;Traduzindo+riscos+de+arquivos+sem+upload+no+Decifra;Orquestrando+pipelines+determin%C3%ADsticos+no+AgentWire;Status%3A+aberto+a+est%C3%A1gio+ou+vaga+j%C3%BAnior+em+back-end" alt="Terminal animado de Rafael Maia" />

<br/><br/>

<img src="https://img.shields.io/badge/STEM%20STATUS-est%C3%A1gio%20ou%20j%C3%BAnior-DC2626?style=flat-square&labelColor=09090B" alt="Status" />
<img src="https://img.shields.io/badge/FOCO-Back--end%20%C2%B7%20APIs%20%C2%B7%20Seguran%C3%A7a-991B1B?style=flat-square&labelColor=09090B" alt="Foco" />
<img src="https://img.shields.io/badge/SETOR-Santos%20%C2%B7%20SP-3F3F46?style=flat-square&labelColor=09090B" alt="Local" />

<br/><br/>

<a href="https://www.linkedin.com/in/rafael-maia-508554232">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://github.com/rafaelmaia-dev/agent-wire">
  <img src="https://img.shields.io/badge/AgentWire-B91C1C?style=for-the-badge&logo=github&logoColor=white" alt="AgentWire" />
</a>
<a href="https://github.com/rafaelmaia-dev?tab=repositories">
  <img src="https://img.shields.io/badge/Reposit%C3%B3rios-18181B?style=for-the-badge&logo=github&logoColor=white" alt="Repositórios" />
</a>
<a href="mailto:rafaelnetomaiar@gmail.com">
  <img src="https://img.shields.io/badge/E--mail-27272A?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" />
</a>

</div>

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-dossie.svg" width="100%" alt="DOSSIÊ // STEM-NODE: RAFAEL" /></h2>

<table>
  <tr>
    <td width="54%" valign="top">
      <h3>Do cabo ao código — sem medo do que está no escuro</h3>
      <p>
        Quem já configurou VPN, rastreou pacote no Wireshark e investigou queda em produção não escreve código só para o <code>localhost</code> — escreve pensando em <strong>rede, falha, segurança e operação real</strong>.
      </p>
      <ul>
        <li><strong>Atuação atual:</strong> Auxiliar de Instalação na <strong>Procfit</strong> <em>(desde ago/2026)</em> — PDV, pré-venda e VPNs.</li>
        <li><strong>Origem:</strong> Estagiário de Infraestrutura no <strong>Instituto Almai</strong> (redes, suporte de TI e sistemas).</li>
        <li><strong>Formação:</strong> Sistemas de Informação na <strong>FALS</strong> (6º semestre · previsão dez/2027).</li>
        <li><strong>Foco técnico:</strong> Back-end em Python, APIs assíncronas, bancos relacionais, Docker e segurança by design.</li>
      </ul>
    </td>
    <td width="46%" valign="top">
<pre><code>$ systemctl status rafael.service

● rafael.service — STEM-NODE // Back-end
   Loaded:   FALS · SI (6º sem. · dez/2027)
   Active:   active (running) · Santos/SP
   Sector:   Procfit · PDV, pré-venda &amp; VPNs
   Focus:    Python · APIs · Dados · AppSec
   Files:    #01 Decifra | #02 AgentWire
   Host OS:  Zorin OS · JetBrains Mono
   Off-duty: The Evil Within · RE4 Remake</code></pre>
    </td>
  </tr>
</table>

> [!CAUTION]
> **SINAL ABERTO:** buscando **estágio ou vaga júnior em desenvolvimento back-end** (APIs, dados e soluções de segurança).

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-arquivo-01.svg" width="100%" alt="ARQUIVO #01 — Decifra" /></h2>

> **Aplicação web projetada para traduzir relatórios de ameaças de arquivos de jogos e programas (inclusive modificados) em linguagem clara e técnica — sem jamais enviar o arquivo do usuário para um servidor.**

<p>
  <img src="https://img.shields.io/badge/FASE%201-especifica%C3%A7%C3%A3o%20e%20contratos-DC2626?style=flat-square&labelColor=09090B" alt="Fase 1" />
  <img src="https://img.shields.io/badge/PRIVACIDADE-zero%20file%20upload-991B1B?style=flat-square&labelColor=09090B" alt="Privacidade" />
  <img src="https://img.shields.io/badge/DOM%C3%8DNIO-Seguran%C3%A7a%20by%20Design-7F1D1D?style=flat-square&labelColor=09090B" alt="Segurança" />
  <img src="https://img.shields.io/badge/REPOSIT%C3%93RIO-privado-3F3F46?style=flat-square&labelColor=09090B" alt="Repositório privado" />
</p>

**O problema:** relatórios antivírus reúnem nomes crípticos e alertas divergentes que confundem quem baixa mods ou executáveis — e subir o arquivo para terceiros amplia riscos de privacidade. No **Decifra**, o navegador calcula apenas o **SHA-256 localmente** e o back-end consulta uma allowlist de fontes, distinguindo *"sem registro"* de *"seguro"*.

```mermaid
flowchart LR
    subgraph IN["1 · NAVEGADOR (ZERO UPLOAD)"]
        A["Arquivo Local<br/>Cálculo SHA-256"]
    end
    subgraph CORE["2 · MOTOR DECIFRA (FASTAPI)"]
        B["Consulta em Allowlist<br/>de Fontes de Ameaças"]
        C["Relatório em 2 Níveis<br/>Leigo &amp; Técnico"]
    end
    subgraph GOV["3 · ENGENHARIA MULTIAGENTE"]
        D["Orquestrador +<br/>13 Agentes Dev"]
        E["Contratos Claros &amp;<br/>Aprovação Humana"]
    end

    A -->|"Apenas o hash"| B --> C
    D -.-> B
    D -.-> E

    classDef blood fill:#7F1D1D,stroke:#EF4444,color:#F8FAFC,stroke-width:1.5px
    classDef dark fill:#18181B,stroke:#71717A,color:#E4E4E7,stroke-width:1.5px
    class A,B,C blood
    class D,E dark
    style IN fill:#09090B,stroke:#DC2626,color:#FCA5A5
    style CORE fill:#09090B,stroke:#991B1B,color:#FECACA
    style GOV fill:#09090B,stroke:#52525B,color:#D4D4D8
```

| Protocolo de Construção | Como funciona no Decifra |
|:---|:---|
| 🛡️ **Zero file upload & Segurança by design** | Regra estrita de nunca receber o arquivo nem seu nome; arquitetura **contract-first** com FastAPI e workers assíncronos. |
| 🧭 **Orquestração multiagente** | Conduzido por fases (`AGENTS.md`, `brief/`, `docs/`, `.agents/skills/`) separando agentes de desenvolvimento dos agentes de execução do produto. |
| 🔑 **Aprovação humana em cada portão** | Atualmente em especificação e contratos — nenhuma entrega avança sem revisão técnica. Detalhes do estudo de caso disponíveis via LinkedIn. |

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-arquivo-02.svg" width="100%" alt="ARQUIVO #02 — AgentWire" /></h2>

> **Pipeline self-hosted que acompanha novidades sobre agentes de código (Anthropic, OpenAI, DeepSeek e afins), deduplica artigos e prepara resumos para entrega no Telegram** — cobrindo mudanças técnicas, financeiras e sociais.

<p>
  <img src="https://img.shields.io/badge/FASE%201-pipeline%20em%20constru%C3%A7%C3%A3o-B45309?style=flat-square&labelColor=09090B" alt="Status" />
  <img src="https://img.shields.io/github/last-commit/rafaelmaia-dev/agent-wire?style=flat-square&label=%C3%BAltimo%20commit&labelColor=09090B&color=991B1B" alt="Último commit" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white&labelColor=09090B" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white&labelColor=09090B" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white&labelColor=09090B" alt="Docker" />
  <a href="https://github.com/rafaelmaia-dev/agent-wire">
    <img src="https://img.shields.io/badge/Abrir%20Arquivo-18181B?style=flat-square&logo=github&logoColor=white" alt="Ver Repositório AgentWire" />
  </a>
</p>

```mermaid
flowchart LR
    subgraph IN["1 · FONTES"]
        A["RSS (ativo)<br/>GitHub · HN · HF*"]
    end
    subgraph PIPE["2 · PIPELINE DETERMINÍSTICO"]
        B["Coletor HTTPX +<br/>Dedup por URL"]
        C[("PostgreSQL<br/>SQLAlchemy Async + Alembic")]
        D["Resumo*<br/>Groq API"]
    end
    subgraph OUT["3 · ENTREGA E API"]
        E["Telegram Bot*<br/>APScheduler"]
        F["API REST<br/>FastAPI + Pydantic v2"]
    end

    A --> B --> C
    C --> D --> E
    C <--> F

    classDef blood fill:#7F1D1D,stroke:#EF4444,color:#F8FAFC,stroke-width:1.5px
    classDef steel fill:#18181B,stroke:#A1A1AA,color:#F4F4F5,stroke-width:1.5px
    class A,B,D,E,F blood
    class C steel
    style IN fill:#09090B,stroke:#DC2626,color:#FCA5A5
    style PIPE fill:#09090B,stroke:#991B1B,color:#FECACA
    style OUT fill:#09090B,stroke:#52525B,color:#D4D4D8
```

<sub>* Próximas etapas do pipeline · configuração por ambiente (<code>dev</code>, <code>test</code>, <code>qa</code>, <code>prod</code>), migrações Alembic, coletor RSS assíncrono e deduplicação por URL já implementados.</sub>

| Pilar de Engenharia | Decisão Aplicada |
|:---|:---|
| 🧠 **Determinismo acima de hype** | Não é um agente autônomo: é um pipeline determinístico e auditável *sobre* agentes, com LLM (`Groq API`) restrito ao resumo. |
| 🧩 **Desacoplamento real** | **API REST (`FastAPI`)** e **worker (`APScheduler`)** separados sobre o mesmo **PostgreSQL** (`SQLAlchemy 2.0 Async` + `Alembic`). |
| 🔒 **Self-hosted sem expor porta** | Integração planejada com Hugging Face via polling (Hub API + RSS do blog), descartando webhooks públicos. |
| 🐳 **Qualidade e portabilidade** | Empacotado em **Docker** para rodar localmente, com testes em **Pytest** evoluindo junto de cada módulo. |

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-registros.svg" width="100%" alt="OUTROS REGISTROS & OPERAÇÃO" /></h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔌 API Google</h3>
      <p>Script em Python que executa requisições HTTP (<code>GET</code>) para exercitar consumo, parsing e tratamento de respostas de APIs externas.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/HTTP%20e%20REST-991B1B?style=flat-square" alt="REST" />
        <a href="https://github.com/rafaelmaia-dev/api-google">
          <img src="https://img.shields.io/badge/Ver%20Reposit%C3%B3rio-18181B?style=flat-square&logo=github&logoColor=white" alt="Ver Repositório" />
        </a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🧮 Calculadora CLI + CI/CD</h3>
      <p>Aplicação interativa de terminal em Python com laços <code>while</code> para validação de entrada, controle de fluxo e pipeline de CI/CD.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/GitHub%20Actions-DC2626?style=flat-square&logo=githubactions&logoColor=white" alt="CI/CD" />
        <a href="https://github.com/rafaelmaia-dev/calculadora-while">
          <img src="https://img.shields.io/badge/Ver%20Reposit%C3%B3rio-18181B?style=flat-square&logo=github&logoColor=white" alt="Ver Repositório" />
        </a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 Chatbot Telegram · Caso Técnico Nola</h3>
      <p>Automação ponta a ponta integrando <strong>N8N</strong>, <strong>Groq API</strong> e <strong>Google Sheets</strong> para atendimento e processamento de mensagens no Telegram.</p>
      <p>
        <img src="https://img.shields.io/badge/tipo-caso%20t%C3%A9cnico-7F1D1D?style=flat-square&labelColor=09090B" alt="Caso Técnico" />
        <img src="https://img.shields.io/badge/N8N-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="N8N" />
        <img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🌐 Operação de TI, Redes &amp; Estudos</h3>
      <p>Vivência prática com <strong>VPNs</strong>, <strong>Wireshark</strong>, <strong>VoIP (Yeastar/Linkus)</strong>, <strong>SharePoint</strong> e <strong>TOTVS RH</strong>, além de projeto acadêmico em <strong>Java</strong> e integração em início (<strong>ClickUp–Obsidian</strong>).</p>
      <p>
        <img src="https://img.shields.io/badge/tipo-infra%20e%20estudos-3F3F46?style=flat-square&labelColor=09090B" alt="Experiência" />
        <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark" />
        <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square" alt="Java" />
      </p>
    </td>
  </tr>
</table>

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-arsenal.svg" width="100%" alt="ARSENAL & CAMADAS DO SISTEMA" /></h2>

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,fastapi,django,c,postgres,mysql,docker,linux,ubuntu,bash,git,github,githubactions,vscode&theme=dark&perline=7" alt="Arsenal Tecnológico de Rafael Maia" />
</div>

<br/>

```mermaid
flowchart TB
    subgraph L1["CAMADA 1 · APLICAÇÃO & APIs"]
        direction LR
        A1["Python 3.11+"]
        A2["FastAPI"]
        A3["Pydantic v2"]
        A4["HTTPX · Django"]
    end
    subgraph L2["CAMADA 2 · DADOS & PERSISTÊNCIA"]
        direction LR
        B1["PostgreSQL"]
        B2["MySQL"]
        B3["SQLAlchemy Async"]
        B4["Alembic"]
    end
    subgraph L3["CAMADA 3 · QUALIDADE, CI/CD & SEGURANÇA"]
        direction LR
        C1["Pytest · Ruff"]
        C2["Docker"]
        C3["GitHub Actions"]
        C4["JWT · OAuth2 · Trivy"]
    end
    subgraph L4["CAMADA 4 · SISTEMAS & REDES"]
        direction LR
        D1["Linux (Zorin / Ubuntu)"]
        D2["VPN"]
        D3["Wireshark"]
        D4["TCP/IP · DNS · DHCP"]
    end

    A1 ~~~ A2 ~~~ A3 ~~~ A4
    B1 ~~~ B2 ~~~ B3 ~~~ B4
    C1 ~~~ C2 ~~~ C3 ~~~ C4
    D1 ~~~ D2 ~~~ D3 ~~~ D4
    L1 ~~~ L2 ~~~ L3 ~~~ L4

    classDef l1 fill:#991B1B,stroke:#EF4444,color:#F8FAFC
    classDef l2 fill:#7F1D1D,stroke:#DC2626,color:#F8FAFC
    classDef l3 fill:#27272A,stroke:#EF4444,color:#F4F4F5
    classDef l4 fill:#18181B,stroke:#71717A,color:#E4E4E7
    class A1,A2,A3,A4 l1
    class B1,B2,B3,B4 l2
    class C1,C2,C3,C4 l3
    class D1,D2,D3,D4 l4
    style L1 fill:#09090B,stroke:#EF4444,stroke-width:2px,color:#FCA5A5
    style L2 fill:#09090B,stroke:#B91C1C,stroke-width:2px,color:#FECACA
    style L3 fill:#09090B,stroke:#7F1D1D,stroke-width:2px,color:#E4E4E7
    style L4 fill:#09090B,stroke:#52525B,stroke-width:2px,color:#D4D4D8
```

<div align="center">
  <sub><strong>Ambiente diário:</strong> Zorin OS · VS Code · JetBrains Mono · DBeaver · Obsidian · ferramentas de IA com revisão humana</sub>
</div>

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-linha-do-tempo.svg" width="100%" alt="LINHA DO TEMPO & PRÓXIMOS PASSOS" /></h2>

```mermaid
%%{init: {'gitGraph': {'showBranches': false, 'rotateCommitLabel': true}}}%%
gitGraph
    commit id: "FALS · Sistemas de Informação"
    commit id: "Instituto Almai · Infra e Redes"
    branch back-end
    checkout back-end
    commit id: "Python e FastAPI"
    commit id: "AgentWire"
    checkout main
    commit id: "Procfit · PDV e VPNs (ago/2026)"
    checkout back-end
    commit id: "FastAPI Assíncrono (nov/2026)"
    commit id: "Decifra · Segurança by Design"
    commit id: "Próximo: vaga júnior" type: HIGHLIGHT
```

- [x] **FastAPI: APIs Modernas e Assíncronas com Python** — concluído em nov/2026
- [ ] **Decifra** — avançar da especificação e contratos para os primeiros módulos com `zero file upload`
- [ ] **AgentWire** — concluir parser, resumo via Groq API e entrega agendada no Telegram
- [ ] **CI/CD e AppSec** — aprofundar Pytest, Ruff, GitHub Actions, JWT, OAuth2, SonarCloud e Trivy

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-telemetria.svg" width="100%" alt="TELEMETRIA DO GITHUB" /></h2>

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=rafaelmaia-dev&show_icons=true&locale=pt-br&bg_color=09090B&title_color=EF4444&icon_color=DC2626&text_color=E4E4E7&border_color=7F1D1D&border_radius=10&hide_border=false" alt="Estatísticas do GitHub de Rafael Maia" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=rafaelmaia-dev&layout=compact&langs_count=6&locale=pt-br&bg_color=09090B&title_color=EF4444&text_color=E4E4E7&border_color=7F1D1D&border_radius=10&hide_border=false" alt="Linguagens mais usadas por Rafael Maia" />
</div>

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-academico.svg" width="100%" alt="REGISTRO ACADÊMICO & CURSOS" /></h2>

| Formação | Instituição | Status |
|:---|:---|:---|
| **Sistemas de Informação** | FALS · Faculdade do Litoral Sul Paulista | ![em andamento](https://img.shields.io/badge/em%20andamento-B45309?style=flat-square&labelColor=09090B) 6º sem. · dez/2027 |
| **FastAPI: APIs Modernas e Assíncronas com Python** | Udemy · Geek University · 12,5 h | ![concluído](https://img.shields.io/badge/conclu%C3%ADdo-16A34A?style=flat-square&labelColor=09090B) nov/2026 |
| **Redes de Computadores com Wireshark** | Udemy | ![curso extra](https://img.shields.io/badge/curso%20extra-991B1B?style=flat-square&labelColor=09090B) |
| **Git e GitHub** | Udemy | ![curso extra](https://img.shields.io/badge/curso%20extra-7F1D1D?style=flat-square&labelColor=09090B) |
| **Inglês** | CNA Master in English | ![idioma](https://img.shields.io/badge/idioma-3F3F46?style=flat-square&labelColor=09090B) |

<img src="./assets/divider.svg" width="100%" alt="" />

<h2 align="left"><img src="./assets/sec-conexao.svg" width="100%" alt="CONEXÃO EXTERNA" /></h2>

> [!TIP]
> O jeito mais rápido de falar comigo é pelo **LinkedIn** ou por **e-mail**. Se você é recrutador, tech lead ou dev querendo trocar ideia sobre **vagas de back-end, segurança, o Decifra ou o AgentWire**, só chamar lá.

<div align="center">

<a href="https://www.linkedin.com/in/rafael-maia-508554232">
  <img src="https://img.shields.io/badge/Chamar%20no%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Chamar no LinkedIn" />
</a>
<a href="mailto:rafaelnetomaiar@gmail.com">
  <img src="https://img.shields.io/badge/Enviar%20E--mail-B91C1C?style=for-the-badge&logo=gmail&logoColor=white" alt="Enviar E-mail" />
</a>
<a href="https://github.com/rafaelmaia-dev?tab=repositories">
  <img src="https://img.shields.io/badge/Explorar%20Reposit%C3%B3rios-18181B?style=for-the-badge&logo=github&logoColor=white" alt="Explorar Repositórios" />
</a>

<br/><br/>

<img src="./assets/footer.svg" width="100%" alt="O código não dorme — fim da transmissão" />

</div>
