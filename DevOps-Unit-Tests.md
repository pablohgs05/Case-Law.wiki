# DevOps - Unit Tests

# Testes Unitários

## Introdução

Teste unitário verifica uma unidade isolada do código e confirma o resultado
esperado. No Case-Law, o processo é aplicado durante o desenvolvimento, antes
de uma alteração ser aprovada.

## Definição dos critérios

Na reunião de planejamento/refinamento, a equipe de desenvolvimento define:

- a unidade que será coberta;
- o comportamento esperado;
- cenários de sucesso, erro e limite;
- dependências que serão simuladas;
- evidência necessária para aprovar a alteração.

O responsável pelo produto apresenta o objetivo da história. Os desenvolvedores
transformam o objetivo em critérios verificáveis. O revisor confere se os
testes atendem aos critérios.

## Aplicação do processo

1. A equipe escolhe funções, métodos, classes ou componentes com lógica.
2. O desenvolvedor implementa a alteração e seus testes.
3. Os testes são executados localmente.
4. O resultado é anexado à revisão.
5. Outro integrante verifica cenários, expectativas e isolamento.
6. A PR é aprovada quando os critérios são atendidos.
7. A PR é recusada/devolvida quando há falha ou cobertura inadequada.
8. O autor corrige a alteração, executa novamente e atualiza a evidência.

Quem corrige é o autor da alteração que quebrou o comportamento. Se a falha
vier de uma alteração já integrada, o revisor encaminha o defeito ao autor
responsável pela mudança.

## Estrutura dos casos

Os casos seguem:

- **Given:** contexto inicial;
- **When:** ação executada;
- **Then:** resultado esperado.

Dependências externas são substituídas por mocks, fakes ou simulações quando
necessário. O teste verifica a unidade, não a dependência substituída.

## Critérios de aceitação

Um teste é aceito quando:

- verifica uma unidade específica;
- atende ao comportamento definido no planejamento;
- é isolado, determinístico e repetível;
- possui expectativa clara;
- falha quando a regra é quebrada;
- tem resultado registrado na revisão.

Cobertura é uma evidência complementar e não substitui cenários relevantes.

## Fluxo DevOps

```text
Critério definido
    ↓
Código e teste desenvolvidos
    ↓
Teste executado
    ↓
Resultado revisado
    ↓
PR aprovada ou devolvida
    ↓
Verificação automatizada
```

