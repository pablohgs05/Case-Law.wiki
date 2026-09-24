# Processo de Testes Unitários - Case-Law

## Introdução

> “Teste unitário é a verificação isolada de uma unidade de código. No
> Case-Law, unidade é uma função, método, classe, serviço, transformação ou
> componente com comportamento próprio.”

Unidade é uma parte do código que possui um comportamento próprio e que conseguimos testar isoladamente.

O tamanho do arquivo não define a unidade. O comportamento verificável define.
O teste prepara a unidade, executa a ação e verifica o resultado sem testar o
sistema inteiro.

## Quem define os critérios?

A equipe de desenvolvimento define os critérios na reunião de
planejamento/refinamento.

- O responsável pelo produto apresenta o objetivo da história.
- Os desenvolvedores definem o comportamento esperado e os cenários.
- O autor implementa o código e os testes.
- O revisor verifica se os testes atendem aos critérios.

O responsável pelo processo de testes não define sozinho o comportamento do
produto. Ele organiza o processo, aplica os critérios acordados e verifica as
evidências.

## Critérios definidos no planejamento

Para cada alteração, a equipe registra:

1. unidade coberta;
2. comportamento esperado;
3. cenários de sucesso, erro e limite;
4. dependências simuladas;
5. resultado exigido para aprovação.

Os cenários seguem:

- **Given:** contexto inicial;
- **When:** ação executada;
- **Then:** resultado esperado.

Organizam o teste em três partes: o contexto inicial, a ação realizada e o resultado esperado.

## Fluxo completo

```text
Planejamento define unidade e critérios
                ↓
Desenvolvedor implementa código e teste
                ↓
Testes executados localmente
                ↓
Resultado registrado na PR
                ↓
Revisor compara teste e critério
                ↓
        Critérios atendidos?
          /             \
        Sim              Não
        ↓                ↓
   PR aprovada      PR devolvida
        ↓                ↓
  Segue no fluxo    Autor corrige
     DevOps             ↓
                  Testes executados
                        ↓
                 Nova revisão da PR
```

Quando a falha foi causada pelo código alterado, o autor da alteração corrige.
Quando a falha pertence a uma alteração já integrada, o problema é encaminhado
ao autor responsável por aquela alteração.

## Critérios para aprovar

O teste é aprovado quando:

- verifica uma unidade específica;
- atende ao critério definido no planejamento;
- é isolado, determinístico e repetível;
- possui expectativa clara;
- falha quando a regra é quebrada;
- tem resultado registrado na PR.

Dependências externas são substituídas por mocks, fakes ou simulações. O teste
verifica a unidade, não a dependência substituída.

## Como mostrar que está aplicado

No projeto, o processo é demonstrado no backend com PyTest:

```bash
cd backend
uv run pytest -m unit -v
```

Os testes unitários da branch de trabalho passaram com **101 testes
aprovados**. O backend contém testes isolados de transformação de ementas e
configuração; testes que dependem de PostgreSQL ficam separados.

## Relação com DevOps

O teste unitário é a etapa de qualidade que valida o código antes da aprovação.
O resultado registrado na PR serve como evidência para a revisão. Depois da
aprovação, a alteração segue para as próximas etapas do fluxo DevOps e para a
execução automatizada já definida pelo projeto.

Cobertura ajuda a localizar código sem teste, mas não substitui cenários
relevantes nem expectativas corretas.
