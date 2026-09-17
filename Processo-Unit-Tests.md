# Processo - Unit Tests

## Introdução

Este documento descreve o processo da equipe para planejar, criar e avaliar
testes unitários no projeto Case-Law.

## Ferramentas

As ferramentas serão escolhidas de acordo com a tecnologia da unidade
avaliada:

- **PyTest:** testes unitários do backend Python;
- **monkeypatch ou mocks:** simulação de ambiente e dependências quando
  necessário;
- **Jest ou ferramenta equivalente:** caso sejam criados testes unitários para
  o frontend JavaScript/TypeScript;
- **Coverage Gutters:** visualização de cobertura no VS Code quando houver
  relatório de cobertura disponível.

A ferramenta não substitui o processo. O mais importante é testar a lógica da
unidade escolhida e verificar o resultado esperado.

## Processo da equipe

1. Na reunião de planejamento, definir as classes, funções ou componentes que
   serão cobertos.
2. Priorizar unidades que contenham regras, validações ou transformações.
3. Definir cenários usando Given, When e Then.
4. Isolar dependências com mocks ou simulações quando necessário.
5. Implementar os testes automatizados.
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

