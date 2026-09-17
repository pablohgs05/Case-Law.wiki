# Processo - Unit Tests

## Introdução

Este documento descreve o processo de teste unitário aplicado ao Case-Law.

## Ferramentas

- **PyTest:** executa os testes;
- **monkeypatch:** simula variáveis de ambiente;
- **uv:** instala as dependências e executa os comandos;
- **Coverage Gutters:** pode ser usado no VS Code para visualizar cobertura,
  quando uma ferramenta de cobertura for adicionada ao projeto.

## Processo

1. Identificar uma função, classe ou transformação que tenha lógica.
2. Definir o cenário e o resultado esperado.
3. Implementar o teste usando Given / When / Then.
4. Isolar dependências externas com simulação quando necessário.
5. Executar os testes e corrigir falhas.
6. Registrar o resultado.

No estado atual, a unidade escolhida é `Settings`, em
`backend/app/config.py`. Existem quatro cenários em
`backend/tests/test_config.py`.

## Execução

```bash
cd backend
uv run pytest -m unit -v
```

Resultado esperado: `4 passed`.

## Entrega do processo

A entrega contém:

- casos automatizados;
- marcador `unit`;
- dependências de teste declaradas;
- documentação do processo;
- resultado verificável.

O processo de DevOps fica:

```text
Desenvolvimento
    ↓
Teste unitário
    ↓
Análise do resultado
    ↓
Correção ou aprovação
```

Esta etapa não implementa testes de integração nem CI. O comando de teste
fica preparado para ser usado em uma etapa posterior.

