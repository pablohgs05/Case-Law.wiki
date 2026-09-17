# DevOps - Unit Tests

# Testes Unitários

## Introdução

Teste unitário é uma prática de qualidade que verifica unidades isoladas do
código e confirma se o resultado esperado foi produzido. Seu objetivo é
encontrar erros rapidamente, proteger comportamentos importantes e facilitar
a manutenção do projeto.

O Case-Law possui uma arquitetura com mais de uma parte: frontend, backend e
pipeline de dados. Por isso, o processo de testes unitários considera cada
parte de acordo com sua linguagem e suas responsabilidades. Esta página
descreve o processo, não uma lista definitiva de testes já implementados.

## Aplicação do Teste Unitário

A unidade a ser testada pode ser uma função, método, classe, serviço ou
componente que possua lógica verificável.

### 1. Planejamento dos casos de teste

Na reunião de planejamento serão definidas as unidades que serão cobertas,
considerando:

- regras de negócio;
- serviços;
- funções utilitárias;
- validações;
- transformações de dados;
- componentes do frontend com comportamento;
- código com maior risco de regressão.

Testes unitários devem priorizar código que possui lógica, e não arquivos que
apenas representam infraestrutura sem comportamento próprio.

### 2. Criação dos casos pelo desenvolvedor

O desenvolvedor isola a unidade escolhida e define os cenários usando:

- **Given:** contexto inicial;
- **When:** ação ou método executado;
- **Then:** resultado esperado.

Quando a unidade depender de outro componente, podem ser utilizados mocks ou
simulações para manter o teste isolado. O mock deve representar somente a
dependência necessária para o cenário.

### 3. Execução e análise

Os testes devem ser executados localmente antes da revisão da alteração. O
desenvolvedor registra o comando utilizado, os cenários cobertos e o resultado
obtido.

Um teste aprovado indica que o comportamento verificado passou naquele cenário.
Uma falha deve ser investigada e corrigida antes de considerar a alteração
pronta.

### 4. Qualidade e cobertura

A cobertura pode ajudar a identificar partes do código que ainda não possuem
testes. Ela não representa qualidade perfeita: um teste pode executar uma
linha sem verificar corretamente o comportamento.

Por isso, a equipe deve avaliar também a relevância dos cenários, a clareza
das verificações e os riscos do código.

## Relação com DevOps

O teste unitário é uma etapa de validação automatizada dentro do processo:

```text
Planejamento
    ↓
Desenvolvimento
    ↓
Testes unitários
    ↓
Análise dos resultados
    ↓
Correção ou aprovação
    ↓
Próxima etapa do fluxo DevOps
```

O CI é responsável por executar verificações automaticamente quando for
configurado, mas não faz parte da implementação desta documentação. A entrega
dos testes unitários consiste em cenários automatizados, execução reproduzível
e registro dos resultados.

