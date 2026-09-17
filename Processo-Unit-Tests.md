# Processo - Unit Tests

## Introdução

Este documento descreve o processo utilizado pela equipe para planejar, criar
e avaliar testes unitários no projeto Case-Law.

## Ferramentas

### Backend

- **PyTest:** execução dos testes unitários;
- **monkeypatch:** simulação de variáveis de ambiente;
- **unittest.mock:** criação de mocks para dependências externas.

### Frontend

- **Vitest:** execução dos testes unitários de React e TypeScript;
- **Testing Library:** interação com componentes e verificação de resultados;
- **mocks do Vitest:** isolamento de chamadas externas.

### Pipeline de dados

- **PyTest:** execução dos testes unitários das funções Python;
- **unittest.mock:** isolamento de fontes e serviços externos.

### Cobertura

- **Coverage Gutters:** visualização da cobertura no VS Code;
- o relatório de cobertura é analisado junto com os cenários testados.

## Processo da equipe

1. Na reunião de planejamento, são definidas as classes, funções e
   componentes que serão cobertos em cada parte do projeto.
2. O desenvolvedor prioriza unidades que contenham regras, validações ou
   transformações.
3. Os cenários são definidos usando Given, When e Then.
4. Dependências externas são isoladas com mocks ou simulações.
5. Os testes automatizados são implementados com a ferramenta da respectiva
   parte do projeto.
6. Os testes são executados localmente.
7. Falhas são investigadas e corrigidas antes da aprovação da alteração.
8. O resultado e a cobertura são registrados na revisão.

## Critérios de aceitação

Um teste unitário:

- testa uma unidade específica;
- é isolado;
- é rápido;
- é repetível;
- não depende de internet ou infraestrutura externa;
- verifica claramente o comportamento esperado;
- falha quando a regra testada é quebrada.

## Resultado no fluxo DevOps

```text
Código desenvolvido
    ↓
Unidades definidas no planejamento
    ↓
Testes unitários automatizados
    ↓
Resultados e cobertura analisados
    ↓
Correção ou aprovação
    ↓
Execução automatizada no CI
```

O processo de testes unitários entrega os cenários automatizados, os resultados
e a análise de qualidade que alimentam a etapa de CI e a revisão da alteração.

