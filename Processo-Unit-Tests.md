# Processo - Unit Tests

## Objetivo

Definir o procedimento aplicado pela equipe para planejar, implementar,
revisar e aprovar testes unitários no Case-Law.

## Responsabilidades

### Equipe de desenvolvimento

Define os critérios na reunião de planejamento/refinamento, escolhe as
unidades cobertas e estabelece os cenários comprovados pelos testes.

### Autor da alteração

Implementa o teste, executa a suíte, registra o resultado e corrige as falhas
causadas pela própria alteração.

### Revisor

Verifica o atendimento ao critério, o isolamento da unidade e a clareza das
expectativas. Devolve a PR quando o critério não é atendido ou quando um teste
falha.

### Responsável pelo produto

Explica o objetivo da história e valida a correspondência entre o
comportamento testado e a necessidade do produto.

## Ferramentas adotadas

- **PyTest:** unidades Python do backend e do pipeline;
- **monkeypatch:** simulação controlada de variáveis de ambiente;
- **unittest.mock:** mocks das dependências externas Python;
- **Vitest:** unidades React e TypeScript do frontend;
- **Testing Library:** interação e verificação de componentes React;
- **mocks do Vitest:** isolamento de chamadas externas do frontend;
- **Coverage Gutters:** visualização dos relatórios de cobertura no VS Code.

## Critérios de aceitação

O teste unitário:

- verifica uma unidade específica;
- atende ao critério definido no planejamento;
- é isolado;
- é determinístico;
- é repetível;
- é rápido;
- possui expectativa clara;
- falha quando a regra é quebrada;
- tem resultado registrado na PR.

## Procedimento obrigatório

1. A equipe define a unidade e o critério no planejamento.
2. O autor implementa a alteração e o teste.
3. O autor executa a suíte localmente.
4. O autor registra o resultado na PR.
5. O revisor compara o teste com o critério.
6. O revisor aprova a PR quando todos os critérios são atendidos.
7. O revisor devolve a PR quando existe falha ou cobertura insuficiente.
8. O autor corrige, executa novamente e apresenta a nova evidência.

## Fluxo de correção

```text
Teste falha ou critério não atendido
    ↓
Revisor devolve a PR
    ↓
Autor identifica e corrige a causa
    ↓
Autor executa a suíte novamente
    ↓
Revisor valida a nova evidência
    ↓
PR aprovada
```

O procedimento é aplicado ao backend, frontend e pipeline. A ferramenta
acompanha a linguagem de cada parte; os critérios, as responsabilidades e o
fluxo de aprovação permanecem os mesmos.
