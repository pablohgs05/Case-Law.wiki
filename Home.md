# Processo de testes do Case-Law

## Processo aplicado no Scrum

No Planning da história, o Product Owner apresenta o objetivo. A equipe de
desenvolvimento registra os critérios, os cenários e a classificação do teste.
O autor implementa e testa. Outro integrante revisa a PR.

**Teste unitário** verifica uma função, método, classe, serviço, transformação
ou componente isolado. Banco, rede e outros serviços são simulados.

**Teste de integração** verifica a comunicação real entre partes do sistema.
No Case-Law, a API e as consultas são executadas contra PostgreSQL de teste
com os fixtures do projeto.

## Fluxo concreto

```text
Planning
   ↓
Critérios e classificação registrados
   ↓
Código e testes implementados
   ↓
Testes unitários e de integração executados
   ↓
Comandos e resultados registrados na PR
   ↓
Revisor valida critério, classificação e evidência
   ↓
Critérios atendidos?
   ┌───────────────┴───────────────┐
   │                               │
  Sim                             Não
   │                               │
PR aprovada                  PR devolvida ao autor
   │                               │
Segue no DevOps               Autor corrige e executa
                              os testes novamente
                                      ↓
                               Nova revisão da PR
```

Uma PR com teste falhando ou sem evidência é devolvida. O autor corrige a
alteração. O revisor registra a decisão.

## Comandos demonstrados

```bash
cd backend
uv run pytest -m unit -v
uv run pytest -m integration -v

cd ../frontend
npm test
```

O marcador `unit` executa testes isolados. O marcador `integration` executa
testes com PostgreSQL real, usando `TEST_DATABASE_URL` e
`backend/tests/fixtures`. Sem PostgreSQL, a integração não é aprovada.
`npm test` executa os testes dos componentes e das regras de busca do frontend
React/TypeScript com Vitest.

## Fala para o professor

> “No Planning, a equipe define o critério e classifica o teste. Unitário
> verifica uma unidade isolada com dependências simuladas. Integração verifica
> a API com PostgreSQL real. O autor implementa, executa e registra a
> evidência na PR. Outro integrante revisa. Critério atendido aprova a PR.
> Falha ou falta de evidência devolve a PR ao autor para correção e nova
> execução. Depois da aprovação, a alteração segue para o fluxo DevOps.”

Essa é a aplicação do processo: critério definido no Scrum, teste classificado,
execução, evidência, revisão, correção e aprovação.
