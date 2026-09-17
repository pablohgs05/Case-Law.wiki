# Processo - Unit Tests

## Introdução

Este documento descreve o processo da equipe para planejar, criar e avaliar
testes unitários no projeto Case-Law.

O projeto possui uma arquitetura com frontend, backend e pipeline de dados.
O processo é único, mas as ferramentas variam conforme a parte testada.

## Partes do projeto e ferramentas

### Backend

- Tecnologia: Python;
- ferramenta principal: **PyTest**;
- possíveis simulações: `monkeypatch` e `unittest.mock`.

### Frontend

- Tecnologia: React com TypeScript;
- ferramenta possível: **Vitest** ou **Jest**;
- foco: funções, componentes e transformações que possuam comportamento.

### Pipeline de dados

- Tecnologia: Python, DLT e SQLMesh;
- ferramenta principal para código Python: **PyTest**;
- foco: funções de extração e transformações que contenham lógica.

### Cobertura

**Coverage Gutters** pode ser usado no VS Code para visualizar um relatório de
cobertura quando a ferramenta de cobertura estiver configurada para a parte
correspondente. Ele é um recurso de visualização, não substitui os testes.

## Processo da equipe

1. Na reunião de planejamento, definir as classes, funções ou componentes que
   serão cobertos em cada parte do projeto.
2. Priorizar unidades que contenham regras, validações ou transformações.
3. Definir cenários usando Given, When e Then.
4. Isolar dependências com mocks ou simulações quando necessário.
5. Implementar os testes automatizados usando a ferramenta adequada à
   linguagem.
6. Executar os testes e analisar os resultados.
7. Corrigir falhas ou ajustar o teste quando o comportamento tiver mudado
   intencionalmente.
8. Registrar a cobertura e o resultado da validação.

## Critérios de aceitação

Um teste unitário deve ser:

- isolado;
- rápido;
- repetível;
- independente de internet e infraestrutura externa;
- claro sobre o comportamento esperado;
- capaz de falhar quando a regra testada for quebrada.

## Resultado no fluxo DevOps

```text
Código desenvolvido
    ↓
Unidades definidas no planejamento
    ↓
Testes unitários automatizados
    ↓
Resultados analisados
    ↓
Código validado ou devolvido para correção
```

O CI poderá executar os testes em uma etapa própria. Esta documentação define
o processo de testes unitários, não a configuração do CI.

