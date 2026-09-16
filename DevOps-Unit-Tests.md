# DevOps - Unit Tests

# Testes Unitários

## Introdução

Teste unitário é uma prática de qualidade de software que verifica uma
unidade isolada do código, normalmente uma função, método ou componente.
Seu objetivo é confirmar automaticamente se uma regra continua produzindo o
resultado esperado depois de uma alteração.

No Case-Law, a entrega foi aplicada ao backend Python, que utiliza FastAPI e
PyTest. O escopo desta documentação é exclusivamente teste unitário. Testes
de integração e a implementação do CI não fazem parte desta etapa.

## Aplicação do Teste Unitário

A unidade escolhida no estado atual do projeto é o comportamento da classe
`Settings`, localizada em `backend/app/config.py`.

Essa classe foi escolhida porque possui lógica real: lê configurações do
ambiente e transforma `CORS_ORIGINS` em uma lista de origens. Uma alteração
incorreta nesse comportamento pode impedir a comunicação entre o frontend e
a API.

### 1. Seleção do código com lógica

São priorizados para testes unitários:

- regras de negócio;
- serviços;
- funções e classes utilitárias;
- validações e transformações de dados;
- configurações que possuam transformação ou regra.

Não são priorizados, neste momento, arquivos que apenas representam
infraestrutura sem lógica própria, como servidor, banco ou configuração de
ambiente de execução.

### 2. Criação dos casos de teste

Os casos foram implementados em:

```text
backend/tests/test_config.py
```

Cada cenário segue a estrutura **Given / When / Then**:

- **Given (Dado):** define o contexto inicial;
- **When (Quando):** executa o comportamento que será testado;
- **Then (Então):** verifica o resultado esperado.

Exemplo aplicado ao projeto:

```python
def test_cors_origins_reads_a_comma_separated_list(
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    # Given: duas origens configuradas no ambiente
    monkeypatch.setenv(
        "CORS_ORIGINS", "http://localhost:5173, https://caselaw.example.com"
    )

    # When: a configuração é criada
    settings = Settings()

    # Then: a string é convertida em uma lista limpa
    assert settings.cors_origins == [
        "http://localhost:5173",
        "https://caselaw.example.com",
    ]
```

O `monkeypatch` simula a variável de ambiente somente durante o teste e
restaura o estado depois. Isso evita depender de um arquivo `.env` real,
mantém o teste isolado e torna sua execução repetível.

### 3. Cenários implementados

Foram implementados quatro cenários:

1. utiliza a origem local padrão quando `CORS_ORIGINS` não foi definido;
2. lê corretamente uma única origem;
3. separa várias origens por vírgula e remove espaços;
4. lê o valor de `ENVIRONMENT` definido no ambiente.

### 4. Execução e resultado

Na pasta `backend`, os testes podem ser executados com:

```bash
uv sync --locked
uv run pytest -m unit -v
```

O resultado validado para esta entrega foi:

```text
4 passed
```

Os testes também possuem o marcador `unit`, configurado no
`backend/pyproject.toml`, permitindo executar somente os cenários unitários.

## Mocks e simulações

Mocks e simulações devem ser usados quando a unidade possui dependências
externas que não fazem parte do comportamento que está sendo avaliado.

Neste caso, foi usada a simulação de variável de ambiente com `monkeypatch`.
Não foi criado um mock artificial porque `Settings` não depende de banco,
API externa ou outro serviço. O objetivo é testar a transformação da
configuração, não simular uma dependência inexistente.

## Verificação de qualidade

O teste unitário deve ser:

- isolado;
- determinístico;
- repetível;
- rápido;
- independente da ordem de execução;
- claro quanto ao comportamento esperado.

Cobertura de código pode ajudar a identificar trechos sem teste, mas não
garante qualidade perfeita. Um teste pode executar uma linha sem verificar
adequadamente o resultado. Por isso, os casos foram escolhidos pelo risco e
pelo comportamento observável da configuração.

## Relação com DevOps

Esta entrega representa a etapa de validação automatizada do código:

```text
Alteração no código
        ↓
Teste unitário
        ↓
Resultado aprovado ou falho
        ↓
Correção, se necessário
        ↓
Código pronto para a próxima etapa do processo DevOps
```

O teste unitário não é o CI. O teste é o artefato de qualidade que poderá ser
executado futuramente pelo pipeline. Nesta etapa, a implementação ficou
restrita aos testes e à documentação do processo.

## Perguntas para apresentação

**Por que esse teste é unitário?**

Porque testa isoladamente o comportamento de `Settings`, sem servidor HTTP,
banco de dados, rede ou frontend.

**Por que essa parte foi escolhida?**

Porque ela contém lógica de transformação: converte uma string de ambiente em
uma lista de origens e aplica valores padrão.

**Por que usar `monkeypatch`?**

Para simular o ambiente de forma controlada, sem alterar permanentemente a
máquina ou depender de um arquivo externo.

**Por que não usar mock?**

Porque não há uma dependência externa nesse módulo que precise ser substituída.
Adicionar um mock sem necessidade deixaria o exemplo mais complexo sem testar
algo relevante.

**O que ocorre quando o teste falha?**

O PyTest informa o cenário com problema e retorna código de erro. O
desenvolvedor deve investigar, corrigir o código ou atualizar o teste se o
comportamento tiver sido alterado intencionalmente.

