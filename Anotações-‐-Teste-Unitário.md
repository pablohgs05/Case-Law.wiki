# Anotações - Teste Unitário

## O que é uma unidade?

Unidade é a menor parte do código que pode ser verificada de forma isolada.
No projeto, uma unidade pode ser:

- uma função;
- um método;
- uma classe;
- um serviço;
- uma função de transformação;
- um componente com comportamento próprio.

Uma unidade não é definida pelo tamanho do arquivo. Ela é definida pelo
comportamento que consegue ser preparado, executado e verificado sem precisar
testar o sistema inteiro.

Exemplo: uma função que divide uma ementa em seções é uma unidade porque
recebe um texto, aplica uma regra e devolve um resultado que pode ser
comparado. Já o banco de dados utilizado pela aplicação é uma dependência da
unidade, não a unidade que o teste unitário pretende validar.

## Quem define os critérios?

Os critérios são definidos pela equipe de desenvolvimento durante a reunião de
planejamento ou refinamento da história.

O responsável pelo produto explica o objetivo da história e o resultado que o
usuário precisa. Os desenvolvedores transformam esse objetivo em critérios
verificáveis. O revisor confere se a implementação e os testes atendem aos
critérios.

Uma pessoa responsável pelos testes não define sozinha o que o sistema deve
fazer. Sua responsabilidade é organizar o processo, aplicar os critérios
combinados e verificar se as evidências foram apresentadas.

Para cada alteração, o planejamento registra:

1. qual unidade será coberta;
2. qual comportamento é esperado;
3. quais cenários de sucesso, erro e limite serão testados;
4. quais dependências serão simuladas;
5. qual resultado será apresentado na revisão.

## Quem corrige uma falha?

O autor da alteração corrige o teste que falhou por causa do código que ele
modificou. Se o problema estiver relacionado a uma alteração já integrada de
outro autor, o defeito é encaminhado ao autor responsável pela mudança.

O revisor não corrige o código no lugar do autor. Ele identifica o problema,
registra o motivo da reprovação e devolve a alteração para correção.

## O que acontece quando a PR não atende aos critérios?

A PR não é aprovada. Ela é devolvida ao autor com a pendência registrada:

```text
Critério não atendido ou teste falhou
        ↓
Revisor registra o motivo
        ↓
PR devolvida ao autor
        ↓
Autor corrige o código ou o teste
        ↓
Testes executados novamente
        ↓
Nova evidência apresentada
        ↓
Revisão e aprovação
```

Uma PR recusada não significa que o trabalho foi descartado. Significa que a
alteração ainda não comprovou o comportamento definido no planejamento.

## Como o processo é aplicado na equipe?

O processo é aplicado em toda alteração que possui lógica:

1. a equipe define o critério no planejamento;
2. o desenvolvedor implementa o código;
3. o desenvolvedor cria ou atualiza o teste unitário;
4. o desenvolvedor executa a suíte;
5. o resultado é anexado à PR;
6. o revisor compara o teste com o critério;
7. a PR é aprovada ou devolvida;
8. após a aprovação, a alteração segue para a próxima etapa do fluxo.

O processo não depende de uma pessoa específica. Ele pertence à equipe e
continua sendo aplicado mesmo quando outra pessoa implementa a próxima
funcionalidade.

## Como saber se o processo está funcionando?

Há evidência quando a PR apresenta:

- o critério que foi definido;
- a unidade que foi escolhida;
- os cenários cobertos;
- o comando de execução;
- o resultado dos testes;
- a decisão de aprovação ou devolução;
- a correção realizada quando houve falha.

No Case-Law, o backend já possui testes unitários executáveis com PyTest. A
suíte também separa testes que podem rodar isoladamente daqueles que dependem
de PostgreSQL. Isso permite demonstrar o processo com código real, sem
inventar uma classe apenas para a apresentação.

## Resposta curta para a apresentação

> Unidade é uma função, método, classe ou componente com comportamento
> verificável isoladamente. Os critérios são definidos pela equipe de
> desenvolvimento no planejamento, com base na história e no risco da
> alteração. O autor cria e executa os testes. O revisor verifica as
> evidências. Se um critério não for atendido ou um teste falhar, a PR é
> devolvida ao autor, que corrige e apresenta o resultado novamente. Só depois
> da aprovação a alteração segue no fluxo DevOps.
