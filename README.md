<div align="center">

<img src="assets/banner.png" alt="Lucas França — Desenvolvedor Full Stack" width="100%">

**[Portfólio](https://0lucasf.github.io) · [LinkedIn](https://www.linkedin.com/in/lucas-franca-dev)**

</div>

## Sobre

Lucas França é desenvolvedor Full Stack de Bom Conselho, PE, com foco em back-end. Formou-se Técnico em Redes de Computadores integrado ao Ensino Médio pela ETE Francisco de Matos Sobrinho, com formatura em 18/12/2026.

Ele constrói sistemas completos para pequenas empresas — da modelagem de dados à entrega funcionando — e publica os projetos com README, instruções de execução e limitações declaradas. Na escola, participou de quatro projetos de pesquisa FACEPE no Espaço CRIA (EmpatiBot CRIA, BoviGuard, Educação Digital Crítica e Laboratório de Fotografia Química), foi monitor de Matemática e vice-presidente do Grêmio Estudantil.

## Tecnologias

<div align="center">

**Backend**

<img src="https://skillicons.dev/icons?i=php,laravel,java,spring,mysql" height="52" alt="PHP, Laravel, Java, Spring Boot e MySQL"> <img src="assets/jakarta-icon.png" height="52" alt="Jakarta EE">

**Frontend**

<img src="https://skillicons.dev/icons?i=js,html,css" height="52" alt="JavaScript, HTML5 e CSS3">

**Ferramentas**

<img src="https://skillicons.dev/icons?i=git,vscode" height="52" alt="Git e VS Code"> <img src="assets/composer-icone.png" height="49" alt="Composer"> <img src="https://skillicons.dev/icons?i=postman" height="52" alt="Postman">

</div>

## Competências, por nível de evidência

Os níveis abaixo refletem o que os repositórios públicos deste perfil comprovam — não uma lista de desejos.

| Nível | Tecnologias e práticas |
|---|---|
| **Prática comprovada em projetos públicos** | PHP orientado a objetos e Laravel (Eloquent, Blade, migrations, autenticação, filas/jobs); APIs REST com token (Sanctum) e webhook assinado; MySQL e SQL; Firebird com stored procedures, triggers, views e generators (PSQL); JavaScript, HTML5 e CSS3 sem framework; Git e GitHub; testes com PHPUnit; Composer |
| **Em desenvolvimento, com projeto público recente** | Java 21 e Spring Boot; PostgreSQL; Flyway; Docker e Docker Compose; Maven; GitHub Actions (CI em dois repositórios) |
| **Em estudo, ainda sem projeto público** | Jakarta EE; React e TypeScript; Python; C/C++ |

## Projetos em destaque

| Projeto | O que demonstra | Stack |
|---|---|---|
| [spring-boot-production-ready-starter](https://github.com/0lucasf/spring-boot-production-ready-starter) | Base de aplicação Java com migrações versionadas, health probes, container sem root e CI com testes de integração contra PostgreSQL real, recuperação de crash e varredura Trivy | Java 21 · Spring Boot · PostgreSQL · Flyway · Docker |
| [produtos-ncm](https://github.com/0lucasf/produtos-ncm) | Cadastro de produtos com NCM validado na tabela oficial da Receita Federal (10.516 códigos), login, painel, CRUD e sugestão por código ou descrição | Laravel · SQLite |
| [api-agendamentos](https://github.com/0lucasf/api-agendamentos) | API REST de agendamentos com login por token; cada usuário só acessa os próprios horários, sem sobreposição | Laravel · Sanctum |
| [pagamento-stripe-teste](https://github.com/0lucasf/pagamento-stripe-teste) | Loja com checkout hospedado do Stripe em modo teste e confirmação de pedido por webhook assinado | Laravel · Stripe (teste) |
| [agendamento-laravel](https://github.com/0lucasf/agendamento-laravel) | Agenda de barbearia sem conflito de horário, com 20 testes de feature e CI (testes, Pint, PHPStan/Larastan e Composer Audit) | Laravel · MySQL |
| [crediario-parcelas](https://github.com/0lucasf/crediario-parcelas) | Crediário com carnê e parcelas geradas por stored procedure no banco | PHP · Firebird |

Os demais repositórios públicos cobrem estoque, fiado, entregas, fluxo de caixa, ordens de serviço, validade de lotes, ponto de funcionários, chamados de suporte, fila de e-mails e interfaces em JavaScript puro. Cada um tem README com o problema que resolve, como rodar e as limitações. São projetos de estudo e portfólio, testados antes de publicar — não sistemas em produção de clientes.

## Qualidade e testes

- **agendamento-laravel:** 20 testes de feature cobrindo as regras de conflito de horário; CI no GitHub Actions com testes, Pint, PHPStan/Larastan nível 5 e Composer Audit.
- **spring-boot-production-ready-starter:** 25 testes; CI com integração contra PostgreSQL real via TCP, stack Docker Compose com readiness, recuperação após `SIGKILL` do banco e auditoria Trivy da imagem.
- **Projetos Laravel do portfólio** (API, fila de e-mails, pagamento): suítes PHPUnit próprias, com dublês onde um serviço externo seria chamado — a suíte do pagamento, por exemplo, nunca chama a API do Stripe.

## Contribuições open source

Contribuições a projetos de outras comunidades, com o estado de cada pull request em 26/12/2026. Nenhum foi mesclado ainda; a autoria é da contribuição descrita, não dos projetos.

| Pull request | Contribuição | Estado em 26/12/2026 |
|---|---|---|
| [nextcloud/server#68705](https://github.com/nextcloud/server/pull/68705) | Correção em PHP no comando `db:convert-type`: interpretar porta e socket unix no hostname, com teste unitário | Aberto, aguardando revisão; DCO verde |
| [crazy-goat/workerman-bundle#1319](https://github.com/crazy-goat/workerman-bundle/pull/1319) | Validação de host/porta inválidos em `servers[].listen` antes de subir o worker, com exceção própria e testes | Aberto, aguardando revisão |
| [laraxot/laravelpizza.com#616](https://github.com/laraxot/laravelpizza.com/pull/616) | Internacionalização em Blade/Laravel: rótulo padrão do widget Meetup via chave de tradução `pub_theme`, em inglês e italiano | Aberto, aguardando revisão; GitGuardian verde |
| [ChurchCRM/CRM#14481](https://github.com/ChurchCRM/CRM/pull/14481) | Teste Cypress cobrindo as opções dos dropdowns de membro adicionado no editor de família | Aberto em **draft**, aguardando revisão |
| [ApoorvSaxena0109/runthere#260](https://github.com/ApoorvSaxena0109/runthere/pull/260) | Tradução do README para português brasileiro, registrada no validador de traduções do projeto | Aberto, aguardando revisão |

## Formação e cursos

- **Técnico em Redes de Computadores integrado ao Ensino Médio** — ETE Francisco de Matos Sobrinho (2024–2026, formatura em 18/12/2026)
- Desenvolvimento Backend com PHP: POO e Integração com MySQL (30h) — IFRS
- PHP: Fundamentos Práticos para o Desenvolvimento Web (30h) — IFRS
- HTML5: Fundamentos para Construção de Páginas Web Modernas (40h) — IFRS
- Administrando Banco de Dados (15h) — Fundação Bradesco

