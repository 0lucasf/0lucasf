# Contagem de testes — método e evidência

Contagem de 01/01/2027, sobre os 19 projetos de software próprios públicos
de [@0lucasf](https://github.com/0lucasf).

**658 casos de teste nos 19 repositórios — 1.037 execuções por rodada
completa de CI**, contando as repetições por banco e versão de PHP.

## Método

1. **Casos por repositório**: PHPUnit `public function test*`; scripts PHP
   sem framework: chamadas `caso(`/`conferir(` expandindo laços de cenários;
   `node:test` `test(`/`it(`; JUnit `@Test`;
   xUnit `[Fact]` + `[Theory]` expandido pelos `[InlineData]`.
2. **Conferência**: o total contado no código bate com o total impresso
   pela suíte no log do run de CI do commit citado (ex.: `17 casos,
   0 falhas`, `OK (45 tests…)`, `Tests run: 39…`).
3. **Execuções**: soma dos casos **aprovados** em todos os jobs/matrizes de
   uma rodada completa do mesmo commit (repetição por banco, versão de PHP,
   job conta). Caso skipped não conta como execução.
4. Laços dentro de um único caso não inflam a contagem: só contam os casos
   que a suíte reporta.

Ressalvas: os 658 **não são casos únicos/distintos** — a suíte de segurança
de login (`tests/seguranca.php`, 17 casos) é o mesmo template nos 9 projetos
PHP sem framework, somando 153 dos 658. As 1.037 execuções contam só casos
das suítes: lint, backup/restauração e deploys de Pages são checks reais de
CI que ficam fora do número.

## Por repositório

| Projeto | Commit | Run de CI (push) | Casos | Execuções | Composição / repetição |
|---|---|---|---:|---:|---|
| agendamento-laravel | `5c4f235` | [run](https://github.com/0lucasf/agendamento-laravel/actions/runs/53055177855) | 20 | 20 | PHPUnit 20 |
| api-agendamentos | `ada376b` | [run](https://github.com/0lucasf/api-agendamentos/actions/runs/53070726834) | 45 | 135 | 45 × 3 bancos (SQLite/MySQL 8.4/PostgreSQL 16) |
| controle-entregas | `b2d58cc` | [run](https://github.com/0lucasf/controle-entregas/actions/runs/53054497266) | 34 | 51 | integração MariaDB 17 + segurança 17×2 (PHP 8.2/8.3) |
| controle-estoque-php | `3e7d905` | [run](https://github.com/0lucasf/controle-estoque-php/actions/runs/53054500920) | 35 | 52 | integração 18 + segurança 17×2 |
| controle-fiado | `c5e0040` | [run](https://github.com/0lucasf/controle-fiado/actions/runs/53054505612) | 32 | 49 | integração 15 + segurança 17×2 |
| controle-ponto | `b1b186d` | [run](https://github.com/0lucasf/controle-ponto/actions/runs/53055382149) | 27 | 44 | integração Firebird 10 + segurança 17×2 |
| controle-validade | `9a941ae` | [run](https://github.com/0lucasf/controle-validade/actions/runs/53055385754) | 29 | 46 | integração Firebird 12 + segurança 17×2 |
| crediario-parcelas | `099470c` | [run](https://github.com/0lucasf/crediario-parcelas/actions/runs/53055378897) | 52 | 69 | integração Firebird 12 + carnê 23 + segurança 17×2 |
| fila-emails-laravel | `95fb7aa` | [run](https://github.com/0lucasf/fila-emails-laravel/actions/runs/53054588003) | 11 | 11 | PHPUnit 11 |
| fluxo-caixa | `76709e7` | [run](https://github.com/0lucasf/fluxo-caixa/actions/runs/53054520841) | 34 | 51 | integração 17 + segurança 17×2 |
| ordens-servico | `d51f85f` | [run](https://github.com/0lucasf/ordens-servico/actions/runs/53054524178) | 68 | 145 | integração 17 + parada 30×2 (unidade, PHP 8.2/8.3) + parada 34 (com MariaDB) + segurança 17×2 |
| pagamento-stripe-teste | `ece3c99` | [run](https://github.com/0lucasf/pagamento-stripe-teste/actions/runs/53054602114) | 23 | 23 | PHPUnit 23 |
| pagamentos-webhook-dotnet | `6095ebd` | [run](https://github.com/0lucasf/pagamentos-webhook-dotnet/actions/runs/53070692351) | 56 | 56 | 54 `[Fact]` + 1 `[Theory]` × 2 `[InlineData]` |
| painel-cambio | `cf5d7a0` | [run](https://github.com/0lucasf/painel-cambio/actions/runs/53054821046) | 19 | 19 | node:test 19 |
| produtos-ncm | `e8a77cb` | [run](https://github.com/0lucasf/produtos-ncm/actions/runs/53055237867) | 24 | 24 | PHPUnit 24 |
| quadro-tarefas | `cd39670` | [run](https://github.com/0lucasf/quadro-tarefas/actions/runs/53054673315) | 32 | 32 | node:test 32 |
| sistema-chamados-web | `26a96c4` | [run](https://github.com/0lucasf/sistema-chamados-web/actions/runs/53054527175) | 44 | 61 | integração 27 + segurança 17×2 |
| site-negocio-local | `e43d964` | [run](https://github.com/0lucasf/site-negocio-local/actions/runs/53054688957) | 34 | 34 | node:test 34 |
| spring-boot-production-ready-starter | `ef727ba` | [run](https://github.com/0lucasf/spring-boot-production-ready-starter/actions/runs/53054869979) | 39 | 115 | 38 aprovados × 3 suítes completas + 1 condicional no job Docker |
| **Total** | | | **658** | **1.037** | |

Skipped/condicional: no starter, 1 caso condicional é skipped nas 3 suítes
completas e passa no job Docker (115 = 38×3 + 1); no ordens-servico, os 4
casos de banco da suíte de parada rodam só no job com MariaDB. Nenhum caso
definido fica sem executar numa rodada completa.
