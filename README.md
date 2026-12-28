<h1 align="center">Harley Gonçalves Teixeira</h1>
<p align="center"><strong>Senior Software Engineer | AI-Native Development</strong></p>
<p align="center">AI Agents · Machine Learning · Software Architecture · Creator of <a href="https://github.com/Harley062/workflow-ia-codex">Prova</a></p>

Desenvolvo sistemas e integrações para equipes que trabalham com CRMs, ERPs e serviços financeiros. Uso **OpenAI Codex** e **Claude Code** para investigar falhas, implementar mudanças e escrever testes. Eu defino o comportamento esperado, reviso o código e decido se a mudança está pronta para produção.

## [Prova · Workflow IA para Codex](https://github.com/Harley062/workflow-ia-codex)

**Os testes que passaram ainda valem para o código que vou entregar?**

Criei o **Prova** para responder a essa pergunta. É uma skill para o Codex e uma ferramenta de terminal escrita em Python. Ela liga cada critério de aceite aos testes que o verificam, registra as execuções em um diário local e sinaliza quando uma alteração invalida os resultados.

Na demonstração, um sistema de reservas recusa um grupo de cinco pessoas quando restam exatamente cinco vagas. Depois de corrigir a regra, a demonstração reintroduz o defeito em uma cópia temporária. Se o teste falhar pelo motivo esperado, sabemos que ele consegue detectar a regressão.

[**Ver o repositório**](https://github.com/Harley062/workflow-ia-codex) · [Experimentar sem instalar](https://github.com/Harley062/workflow-ia-codex#experimente-sem-instalar) · [Guia de comandos](https://github.com/Harley062/workflow-ia-codex/blob/main/prova/references/operacao.md)

## Como trabalho com agentes de IA

1. **Começo pela regra de negócio.** No exemplo das reservas, cinco pessoas ocupam as cinco vagas restantes. Um grupo de seis excede o limite. Esses dois casos orientam a implementação.
2. **Delimito a tarefa.** Dou ao Codex ou ao Claude Code o contexto do projeto, os arquivos que podem mudar e os critérios de aceite. Peço que o agente reproduza a falha antes de propor a correção.
3. **Reviso a mudança.** Leio o diff, confiro se os testes cobrem os dois lados do limite e verifico o que mudou desde a última execução. Uso o Prova no Codex ou pelo terminal para registrar o que foi verificado e o que ficou pendente.
4. **Acompanho a entrega.** Depois da implantação, confiro nos logs e no fluxo de uso se o problema foi resolvido.

## Onde aplico esse trabalho

- **Synthexa Integration Technology** · Desenvolvo aplicações e integrações entre CRM, ERP e canais de atendimento. Verifico a consistência dos dados entre sistemas, otimizo consultas em Oracle e MySQL e configuro pipelines de entrega contínua no GitLab.
- **H.Tech Consultoria em Tecnologia** · Integrei modelos de IA a aplicações para analisar documentos, gerar relatórios e apoiar decisões.
- **BSafe Consulting** · Automatizei processos com UiPath e Python e desenvolvi soluções full stack.
- **Conveste Serviços Financeiros** · Comecei em infraestrutura e RPA. Depois, desenvolvi sistemas financeiros com ASP.NET Core e SQL Server e construí pipelines de dados com Python e Pandas.

<details>
<summary><strong>Tecnologias e práticas de engenharia</strong></summary>

| Área | Ferramentas e práticas |
| --- | --- |
| IA e automação | OpenAI Codex, Claude Code, integração com LLMs, UiPath, Power Automate |
| Backend | Python, FastAPI, Node.js, NestJS, C#, .NET |
| Frontend | TypeScript, JavaScript, React, Next.js |
| Dados | PostgreSQL, SQL Server, Oracle, MySQL, Pandas |
| Infraestrutura | AWS, Azure, Docker, Kubernetes, Terraform, GitLab CI/CD |
| Engenharia | Arquitetura orientada a eventos, APIs, testes de regressão e mutação, revisão de código, observabilidade |

</details>

## Vamos conversar?

Estou aberto a oportunidades e projetos de engenharia de software, automação e IA aplicada.

<p align="center">
  <a href="mailto:harleygteixeira@gmail.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-D14836?logo=gmail&logoColor=white&style=for-the-badge"/></a>
  <a href="https://linkedin.com/in/harleygoncalvesteixeira"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge"/></a>
  <a href="https://wa.me/5562981967484"><img alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-25D366?logo=whatsapp&logoColor=white&style=for-the-badge"/></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Harley062&style=for-the-badge" alt="Profile views"/>
  <a href="https://github.com/Harley062?tab=followers"><img src="https://img.shields.io/github/followers/Harley062?style=for-the-badge&label=Seguidores&cacheSeconds=300" alt="Followers"/></a>
  <a href="https://github.com/Harley062?tab=stars"><img src="https://img.shields.io/github/stars/Harley062?style=for-the-badge&label=Stars&cacheSeconds=300" alt="Stars"/></a>
</p>
