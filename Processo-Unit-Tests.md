# Processo - Unit Tests

## Introdução

Este documento descreve o processo de teste unitário da equipe para o projeto
Case-Law.

O processo foi definido para garantir que alterações no código com lógica
sejam verificadas de forma automática antes de serem consideradas prontas.
Nesta etapa, o foco é exclusivamente a criação, execução e análise de testes
unitários.

## Objetivo

O teste unitário tem os seguintes objetivos:

- encontrar erros rapidamente;
- proteger comportamentos já implementados;
- facilitar alterações futuras;
- fornecer uma verificação repetível;
- registrar quais cenários foram considerados importantes.

## Ferramentas

### Backend Python

- **PyTest**: framework responsável por descobrir e executar os testes;
- **monkeypatch**: recurso do PyTest usado para simular variáveis de ambiente;
- **uv**: ferramenta usada pelo projeto para instalar dependências e executar
  os comandos com as versões declaradas no `uv.lock`.

### Código analisado

- `backend/app/config.py`: configuração que será testada;
- `backend/tests/test_config.py`: casos de teste unitário;
- `backend/pyproject.toml`: dependências e marcador `unit`.

## Processo de trabalho

### 1. Identificar a unidade com lógica

O desenvolvedor analisa a alteração e identifica funções, classes,
validações ou transformações que possuem comportamento verificável.

No escopo atual, a unidade selecionada é `Settings`, porque ela transforma os
valores das variáveis de ambiente.

### 2. Definir os cenários

Para cada comportamento, o desenvolvedor registra:

- condição inicial;
- ação executada;
- resultado esperado;
- caso de erro ou variação relevante, quando aplicável.

Os cenários atuais cobrem configuração padrão, uma origem, várias origens e
ambiente configurado.

### 3. Implementar com Given / When / Then

O teste deve separar preparação, execução e verificação:

```text
Given: preparar o ambiente
When: criar Settings
Then: verificar os valores da configuração
```

Essa separação facilita a leitura e a explicação do teste durante a revisão.

### 4. Isolar dependências

Quando houver uma dependência externa, deve-se avaliar o uso de mock ou
simulação. O recurso só deve ser usado quando ajudar a testar a unidade sem
envolver outro componente.

No caso atual, `monkeypatch` simula somente o ambiente. Não há necessidade de
mockar banco ou API externa.

### 5. Executar e analisar

O desenvolvedor executa:

```bash
cd backend
uv run pytest -m unit -v
```

O resultado esperado atual é:

```text
4 passed
```

Se houver falha, a alteração não deve ser considerada validada. O cenário
deve ser investigado, corrigido e executado novamente.

### 6. Registrar o resultado

O resultado da execução deve ser informado na revisão da tarefa ou na
apresentação, junto com:

- comando executado;
- quantidade de testes aprovados;
- cenários cobertos;
- eventuais falhas e correções realizadas.

## Critérios de qualidade

Um teste unitário adequado deve:

- testar uma unidade específica;
- ter uma única intenção principal;
- não depender da internet ou de um banco real;
- produzir o mesmo resultado quando executado novamente;
- falhar quando o comportamento esperado for quebrado;
- ser fácil de entender por outro integrante.

Quantidade de testes não é o único critério. A seleção deve priorizar riscos
e regras importantes, e não somente aumentar o número de linhas executadas.

## Artefatos entregues

Esta etapa entrega:

1. casos automatizados em `backend/tests/test_config.py`;
2. marcador `unit` para execução seletiva;
3. dependências de teste declaradas no projeto;
4. documentação do processo;
5. resultado validado de quatro testes aprovados.

## Limites desta etapa

Esta entrega não implementa:

- testes de integração;
- testes de interface;
- testes de banco de dados;
- configuração de CI;
- análise de cobertura por ferramenta externa.

Esses itens podem ser tratados em etapas próprias. O objetivo atual é
demonstrar corretamente o processo unitário aplicado ao código existente.

## Relação com o DevOps

O processo unitário contribui para DevOps porque transforma uma verificação
manual em uma verificação automática, rápida e repetível. O resultado pode
ser usado como evidência de qualidade durante o desenvolvimento e, em uma
etapa futura, ser chamado pelo pipeline de CI.

Isso não significa que o teste unitário seja o CI. O teste é a verificação; o
CI é o mecanismo que poderá executá-la automaticamente. A responsabilidade
desta entrega termina com testes corretos, executáveis e documentados.

