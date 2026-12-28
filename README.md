<img src="./assets/profile-orbit.svg" width="280" align="right" alt="" />

**DESENVOLVIMENTO BACK-END**

# Rafael Maia

Da infraestrutura ao código: desenvolvo APIs e automações com Python, Rust e FastAPI, pensando em como elas vão rodar fora do `localhost`.

**Disponível para estágio ou vaga júnior** · Santos, SP

[Ver projetos ↓](#projetos-em-destaque) · [LinkedIn ↗](https://www.linkedin.com/in/rafael-maia-508554232) · [E-mail](mailto:rafaelnetomaiar@gmail.com)

## Projetos em destaque

### Decifra

**Segurança explicável para arquivos, jogos e mods, sem enviar o arquivo.** O navegador calcula o SHA-256 localmente; apenas o hash segue para consulta em bases públicas, como MalwareBazaar e CIRCL Hashlookup. O relatório foi pensado para duas formas de leitura: uma simples, que explica o alerta, e outra técnica, que apresenta evidências e referências.

**MVP em desenvolvimento** · Etapas 2.0 a 2.2 concluídas · 48/48 testes na etapa 2.2 · Repositório privado

<details>
<summary><strong>Arquitetura e próximos passos</strong></summary>

```mermaid
flowchart TD
    A["Navegador · cálculo local de SHA-256"] -->|"Apenas o hash"| B["FastAPI · consulta a bases públicas"]
    B --> C["Relatório · modos Simples e Técnico"]
    classDef violet fill:#282042,stroke:#A89AF5,color:#F8FAFC
    class A,B,C violet
```

- **Relatório explicável:** o resumo apresenta confiança, achados e próximos passos. Na visão detalhada, o usuário pode agrupar por fonte ou por gravidade, conferir divergências entre bases e distinguir o dado original da interpretação. Cada explicação foi pensada para citar tanto a fonte da ameaça quanto a documentação técnica primária.
- **Privacidade por design:** o SHA-256 é calculado em blocos num Web Worker com WASM. Nem os bytes nem o nome do arquivo são enviados. A gravidade segue regras determinísticas, com explicação baseada em conhecimento curado quando a camada opcional de IA estiver desligada.
- **Arquitetura:** abordagem *contract-first* com Python 3.12, FastAPI e Pydantic no back-end hexagonal; React, TypeScript e Vite no front-end; PostgreSQL e Redis para persistência e cache.
- **Entregue:** contrato REST v1.1.0, taxonomia de gravidade, modelagem de ameaças STRIDE/OWASP, base inicial de conhecimento e estrutura inicial de CI/CD com critérios de qualidade alinhados ao NIST SSDF.
- **Próximos passos:** integrar MalwareBazaar e CIRCL Hashlookup ao MVP, construir o painel *Glass-Box* para inspecionar como o relatório foi gerado e preparar uma demo controlada, com meta de R$ 0/mês.

**Uso responsável:** o Decifra é uma ferramenta web informativa, não um antivírus. Não distribui instaladores nem executa arquivos. “Sem registro” não significa “seguro”.

</details>

### AgentWire

**Central self-hosted de notícias sobre coding agents.** O projeto acompanha lançamentos, mudanças incompatíveis e alertas de segurança de ferramentas como Claude Code, Codex e Cursor. A proposta é transformar feeds em resumos técnicos para revisão e publicação no portal web ou no Telegram.

**Fase 1 em andamento** · Coletor assíncrono implementado · Parser RSS em construção

**[Abrir o repositório do AgentWire →](https://github.com/rafaelmaia-dev/agent-wire)**

<details>
<summary><strong>O que já funciona e o que vem depois</strong></summary>

- **Arquitetura:** worker assíncrono e API/portal em processos separados, compartilhando PostgreSQL. O fluxo previsto é coletar, sanitizar, deduplicar, resumir e entregar. A publicação manual passa por revisão humana.
- **Resumos técnicos:** os briefs planejados destacam recursos novos, mudanças incompatíveis, impacto no fluxo de trabalho ou no preço, alertas de segurança e um exemplo rápido. Cada publicação aponta para a fonte original. O Groq fica restrito à geração do resumo estruturado; não controla o pipeline.
- **Entregue:** configuração por ambiente, modelos e migrações com SQLAlchemy assíncrono e Alembic, persistência com verificação de URLs duplicadas e coletor HTTPX. Os testes unitários do coletor simulam chamadas externas.
- **Em andamento:** parser RSS com sanitização de HTML e URLs. GitHub Releases, Hacker News e Hugging Face são fontes previstas para depois do pipeline principal.
- **Próximas etapas:** agendamento com APScheduler, entrega via Telegram, API FastAPI com publicação autenticada, Docker Compose e painel público `/status`. A estratégia de qualidade prevê testes isolados e checagens de dependências, segredos e imagens de contêiner no CI.

**Licença:** MIT. O projeto foi pensado para rodar em infraestrutura própria, sem depender de webhooks públicos.

</details>

### Outros projetos

- **[API Google](https://github.com/rafaelmaia-dev/api-google)** — exercício em Python de requisições `GET` e tratamento de respostas de uma API externa.
- **[Calculadora Algorítmica Interativa](https://github.com/rafaelmaia-dev/calculadora-while)** — calculadora de terminal em Python, com menu, validação de entradas e controle de fluxo com `while`.

## Sobre mim

Estudo Sistemas de Informação na FALS. Trabalhar com redes, VPNs e suporte de TI me ensinou a pensar em como um sistema se comporta quando a rede cai, algo falha ou alguém precisa investigar um incidente.

- **Procfit · Auxiliar de Instalação** — instalação e configuração de sistemas de PDV e pré-venda, com suporte a conexões VPN (desde ago/2026).
- **Instituto Almai · Estagiário de Infraestrutura** — configuração de ambientes, manutenção de redes e diagnóstico de incidentes de infraestrutura e hardware no suporte N1/N2 (nov/2025 a jul/2026).

Antes de trabalhar com TI, atuei no varejo no Assaí Atacadista e no Magazine Luiza, com atendimento, controle de estoque e conferência de mercadorias.

## Stack técnica

| Área | Ferramentas e práticas |
| :--- | :--- |
| **Back-end e APIs** | Python, Rust, FastAPI, Django, Pydantic, HTTPX, APIs REST |
| **Dados** | PostgreSQL, Redis, MySQL, SQLAlchemy, Alembic |
| **Web** | JavaScript, TypeScript, React, Vite, Web Workers |
| **Qualidade e segurança** | Git, GitHub Actions, Docker, Pytest, Ruff, mypy, Gitleaks, Trivy |
| **Sistemas e redes** | Linux, VPN, Wireshark, TCP/IP, DNS, DHCP |

## Formação

- **Bacharelado em Sistemas de Informação** — FALS, 6º semestre, com conclusão prevista para dez/2027.
- **FastAPI: APIs Modernas e Assíncronas com Python** — Geek University (Udemy), 12,5 h, concluído em nov/2026.
- **Cursos complementares** — Redes de Computadores com Wireshark e Git e GitHub (Udemy).
- **Inglês** — CNA Master in English.

## Contato

Quer conversar sobre uma oportunidade em back-end, trocar ideias sobre segurança ou saber mais sobre os projetos? Fale comigo pelo **[LinkedIn](https://www.linkedin.com/in/rafael-maia-508554232)** ou por **[e-mail](mailto:rafaelnetomaiar@gmail.com)**.
