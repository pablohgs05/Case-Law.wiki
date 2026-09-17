# DevOps - Unit Tests

# Testes Unitários

## Introdução

Teste unitário verifica uma unidade isolada do código e confirma se ela
produz o resultado esperado. Ele ajuda a encontrar erros rapidamente e a
manter a qualidade durante o desenvolvimento.

No Case-Law, os testes unitários são feitos no backend Python com **PyTest**.
Esta documentação trata somente de testes unitários.

## Aplicação do Teste Unitário

A unidade escolhida é a classe `Settings`, em
`backend/app/config.py`. Ela possui lógica porque transforma a configuração
`CORS_ORIGINS` em uma lista e lê o ambiente da aplicação.

### 1. Seleção do código

São priorizados códigos com lógica, como:

- regras de negócio;
- serviços;
- funções utilitárias;
- validações e transformações.

Infraestrutura sem lógica própria não é o foco deste teste.

### 2. Criação dos casos de teste

Os casos ficam em `backend/tests/test_config.py` e seguem:

- **Given:** preparar o ambiente;
- **When:** criar `Settings`;
- **Then:** verificar o resultado.

Exemplo:

```python
def test_cors_origins_reads_a_single_origin(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    # Given
    monkeypatch.setenv("CORS_ORIGINS", "https://caselaw.example.com")

    # When
    settings = Settings()

    # Then
    assert settings.cors_origins == ["https://caselaw.example.com"]
```

O `monkeypatch` simula a variável de ambiente somente durante o teste.
Não é necessário mockar banco ou API externa neste módulo.

### 3. Execução

```bash
cd backend
uv run pytest -m unit -v
```

Resultado validado: **4 testes aprovados**.

## Qualidade e DevOps

Os testes devem ser rápidos, isolados, repetíveis e verificar comportamentos
importantes. Cobertura ajuda a encontrar código sem teste, mas não garante
qualidade perfeita.

O fluxo é:

```text
Código alterado
    ↓
Teste unitário
    ↓
Resultado aprovado ou falho
    ↓
Correção, se necessário
    ↓
Próxima etapa do processo DevOps
```

O teste unitário é a verificação de qualidade. CI é uma etapa separada que
poderá executar esse comando futuramente.

