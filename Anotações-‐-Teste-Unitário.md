# Anotações - Teste Unitário

## Definição de unidade

Unidade é a menor parte do código verificada de forma isolada. No Case-Law,
a unidade é uma função, método, classe, serviço, função de transformação ou
componente com comportamento próprio.

O tamanho do arquivo não define a unidade. O comportamento verificável define.
Uma função que divide uma ementa em seções é uma unidade: recebe um texto,
aplica uma regra e devolve um resultado comparável. O banco de dados é uma
dependência dessa unidade, não a unidade validada pelo teste unitário.

## Definição dos critérios

A equipe de desenvolvimento define os critérios na reunião de
planejamento/refinamento da história.

O responsável pelo produto apresenta o objetivo da história e o resultado
esperado pelo usuário. Os desenvolvedores transformam esse objetivo em
critérios verificáveis. O revisor confere a implementação e os testes.

O responsável pelo processo de testes não define sozinho o comportamento do
produto. Ele registra o processo, aplica os critérios acordados e verifica as
evidências apresentadas.

O planejamento registra:

1. a unidade coberta;
2. o comportamento esperado;
3. os cenários de sucesso, erro e limite;
4. as dependências simuladas;
5. o resultado exigido na revisão.

## Responsabilidades

### Equipe de desenvolvimento

Define os critérios, as unidades cobertas e os cenários de teste durante o
planejamento.

### Autor da alteração

Implementa o código, cria ou atualiza os testes, executa a suíte e corrige as
falhas causadas pela própria alteração.

### Revisor

Compara o teste com o critério, verifica o isolamento da unidade e valida o
resultado apresentado. O revisor não corrige o código no lugar do autor.

### Responsável pelo produto

Apresenta o objetivo da história e confirma que o comportamento testado
atende à necessidade do produto.

## Falha e devolução da PR

Quando um teste falha ou um critério não é atendido, a PR é devolvida ao autor.
O revisor registra o motivo da reprovação.

```text
Critério não atendido ou teste falhou
        ↓
Revisor registra o motivo
        ↓
PR devolvida ao autor
        ↓
Autor corrige a alteração
        ↓
Testes executados novamente
        ↓
Nova evidência apresentada
        ↓
Revisão e aprovação
```

O autor da alteração corrige o defeito. Quando o defeito pertence a uma
alteração já integrada, o revisor encaminha o problema ao autor responsável
pela alteração original.

## Aplicação na equipe

O processo é aplicado em toda alteração que contém lógica:

1. a equipe define o critério no planejamento;
2. o desenvolvedor implementa o código;
3. o desenvolvedor cria ou atualiza o teste unitário;
4. o desenvolvedor executa a suíte;
5. o resultado é anexado à PR;
6. o revisor compara o teste com o critério;
7. a PR é aprovada ou devolvida;
8. a alteração aprovada segue para a próxima etapa do fluxo DevOps.

O processo pertence à equipe e permanece válido independentemente do autor da
funcionalidade.

## Evidências

Toda PR apresenta:

- critério definido no planejamento;
- unidade escolhida;
- cenários cobertos;
- comando executado;
- resultado dos testes;
- decisão de aprovação ou devolução;
- correção realizada quando houve falha.

No Case-Law, o backend possui testes unitários executáveis com PyTest. A suíte
separa testes isolados dos testes que dependem de PostgreSQL, comprovando a
aplicação do processo com código real.

## Resposta para a apresentação

> Unidade é uma função, método, classe ou componente com comportamento
> verificável isoladamente. A equipe de desenvolvimento define os critérios no
> planejamento. O autor cria e executa os testes. O revisor valida as
> evidências. Quando um critério não é atendido ou um teste falha, a PR volta
> ao autor para correção. Depois da nova execução e da aprovação, a alteração
> segue no fluxo DevOps.

