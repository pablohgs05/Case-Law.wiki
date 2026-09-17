# DevOps - Unit Tests

# Testes Unitários

## Introdução

Teste unitário é uma prática de qualidade que verifica unidades isoladas do
código e confirma se o resultado esperado foi produzido. O objetivo é
encontrar erros rapidamente, proteger comportamentos importantes e facilitar
a manutenção do projeto.

O Case-Law possui frontend, backend e pipeline de dados. O processo de testes
unitários é aplicado a essas partes de acordo com a linguagem e a lógica de
cada unidade.

## Aplicação do Teste Unitário

A unidade testada é uma função, método, classe, serviço ou componente que
possui lógica verificável.

### 1. Planejamento dos casos de teste

Na reunião de planejamento são definidas as classes, funções e componentes
que serão cobertos pelos testes.

São priorizados:

- regras de negócio;
- serviços;
- funções utilitárias;
- validações;
- transformações de dados;
- componentes do frontend com comportamento;
- código com maior risco de regressão.

Infraestrutura sem comportamento próprio não é o foco dos testes unitários.

### 2. Criação dos casos pelo desenvolvedor

O desenvolvedor isola a unidade escolhida e define os cenários usando:

- **Given:** contexto inicial;
- **When:** ação ou método executado;
- **Then:** resultado esperado.

Quando a unidade possui dependências externas, o desenvolvedor utiliza mocks
ou simulações para manter o teste isolado. O mock representa somente a
dependência necessária para o cenário.

### 3. Execução e análise

Os testes são executados localmente antes da revisão da alteração. O
desenvolvedor registra o comando utilizado, os cenários cobertos e o resultado
obtido.

Uma falha é investigada e corrigida antes de a alteração ser considerada
pronta.

### 4. Qualidade e cobertura

A cobertura é analisada para identificar partes do código sem testes. Ela é
avaliada junto com a relevância dos cenários e a qualidade das verificações,
pois percentual de cobertura não garante qualidade perfeita.

## Relação com DevOps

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

O teste unitário é a validação automatizada da unidade desenvolvida. O CI
executa as verificações automatizadas em sua etapa própria do fluxo.

