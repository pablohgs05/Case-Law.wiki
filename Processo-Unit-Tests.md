# Processo - Unit Tests

## Objetivo

Definir como a equipe planeja, implementa, revisa e aprova testes unitários no
Case-Law.

## Responsabilidades

### Equipe de desenvolvimento

Define os critérios na reunião de planejamento/refinamento, escolhe as
unidades cobertas e estabelece os cenários que precisam ser comprovados.

### Autor da alteração

Implementa o teste, executa a suíte, registra o resultado e corrige as falhas
da alteração que produziu.

### Revisor

Verifica se o teste atende ao critério, se a unidade está isolada e se as
expectativas comprovam o comportamento. Devolve a PR quando o critério não é
atendido ou quando um teste falha.

### Responsável pelo produto

Explica o objetivo da história e valida se o comportamento testado corresponde
à necessidade do produto.

## Ferramentas adotadas

- PyTest para unidades Python;
- `monkeypatch` e `unittest.mock` para simulações Python;
- Vitest e Testing Library para unidades React/TypeScript;
- mocks do Vitest para chamadas externas;
- Coverage Gutters para visualizar relatórios de cobertura.

## Critérios de aceitação

O teste precisa ser isolado, determinístico, repetível, rápido e claro. Ele
precisa falhar quando o comportamento definido no planejamento for quebrado.
O resultado da execução fica registrado na revisão da alteração.

## Fluxo de correção

```text
Teste falha ou critério não atendido
    ↓
Revisor devolve a PR
    ↓
Autor identifica a causa
    ↓
Autor corrige e executa novamente
    ↓
Revisor valida a nova evidência
    ↓
PR aprovada
```

O processo é aplicado ao backend, frontend e pipeline conforme cada unidade
recebe lógica. A ferramenta acompanha a linguagem; os critérios e as
responsabilidades permanecem os mesmos.

