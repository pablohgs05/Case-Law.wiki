# Processo de testes do Case-Law

## O que a equipe classifica

No planejamento ou no início de cada sprint, a equipe define o critério da
história, a parte alterada e o tipo de teste necessário.

**Teste unitário** verifica uma unidade isolada: função, método, classe,
serviço, transformação ou componente. Banco, rede e outros serviços são
substituídos por mocks, fakes ou simulações.

**Teste de integração** verifica a comunicação real entre partes do sistema.
No Case-Law, ele executa a API e as consultas contra um PostgreSQL de teste
preparado com os fixtures do projeto. Assim, valida busca, filtros, ordenação,
contratos de resposta e regras SQL que um mock não comprova.

O teste é classificado pelo que ele exercita: dependência simulada significa
unitário; dependência real significa integração.

## Quem define os critérios

O responsável pelo produto apresenta o objetivo da história. A equipe de
desenvolvimento define em conjunto:

- a unidade ou integração que será coberta;
- a classificação (`unit` ou `integration`);
- os cenários de sucesso, erro e limite;
- as dependências simuladas ou reais;
- a evidência necessária para aprovar.

O autor implementa o código e os testes. Outro integrante revisa a
classificação, os cenários e os resultados. O responsável pelo processo
organiza o fluxo, mas não decide sozinho o comportamento do produto.

Os cenários seguem Given / When / Then:

- **Given:** contexto inicial;
- **When:** ação executada;
- **Then:** resultado esperado.

## Fluxo aplicado

```text
Planejamento define critério e classifica o teste
                     ↓
Autor implementa código e teste
                     ↓
Executa testes unitários isolados
                     ↓
Executa integração com PostgreSQL, quando exigida
                     ↓
Registra comandos e resultados na PR
                     ↓
Revisor confere classificação, cobertura e evidência
                     ↓
              Critérios atendidos?
                /              \
              Sim               Não
              ↓                 ↓
        PR aprovada       PR devolvida ao autor
              ↓                 ↓
      segue no DevOps       autor corrige
                                  ↓
                         executa novamente e atualiza
                         a evidência para nova revisão
```

Uma PR com teste falhando ou critério sem evidência não é aprovada. O autor da
alteração corrige a falha. Se o defeito pertence a uma mudança já integrada, o
revisor registra o problema e o encaminha ao autor responsável.

## Aplicação concreta no repositório

### Backend

O PyTest usa marcadores para tornar a classificação visível:

```bash
cd backend
uv run pytest -m unit -v
uv run pytest -m integration -v
```

Os testes `unit` cobrem configurações, transformações, regras e endpoints
isolados. Os testes `integration` usam `TEST_DATABASE_URL` e os fixtures em
`backend/tests/fixtures` para exercitar PostgreSQL real. Sem essa variável,
eles ficam marcados como não executados, e isso não conta como aprovação de
integração.

### Frontend

Os componentes e regras de busca do React/TypeScript são executados pelo
Vitest:

```bash
cd frontend
npm test
```

Esses testes verificam os componentes e regras do frontend isoladamente.

## Evidência para a revisão

Cada alteração apresenta:

1. critério definido no planejamento;
2. unidade ou integração coberta;
3. motivo da classificação;
4. cenários Given / When / Then;
5. comando executado;
6. resultado obtido;
7. decisão do revisor;
8. correção e nova execução, se a PR foi devolvida.

## Relação com DevOps

O processo entrega testes classificados, comandos repetíveis e resultados
verificáveis. A etapa de CI executa esses comandos e bloqueia a progressão
quando os critérios não são atendidos. O processo define o contrato; o CI
automatiza sua execução.

## Roteiro curto para a apresentação

> “No planejamento, a equipe define o comportamento esperado e classifica o
> teste. Se verificamos uma função ou componente isolado, é unitário. Se
> precisamos da API conversando com o PostgreSQL real, é integração. Essa
> decisão é da equipe, não de uma única pessoa.”

Mostre os comandos:

```bash
cd backend
uv run pytest -m unit -v
uv run pytest -m integration -v
cd ../frontend
npm test
```

Explique:

> “O unitário passa sem banco porque as dependências externas são simuladas.
> A integração só é aprovada com PostgreSQL de teste e fixtures reais. O
> resultado vai para a PR, onde outro integrante confere a classificação,
> os cenários e a evidência. Se falhar, a PR volta ao autor para correção e
> nova execução; se passar, segue para as próximas etapas do DevOps.”

O que precisa ser mostrado é o ciclo completo: critério definido, teste
classificado, comando executado, resultado registrado, revisão e tratamento
da falha.
