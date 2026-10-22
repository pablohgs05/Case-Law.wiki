# Processo de testes do Case-Law

> Atualização de 22/10/2026: consultar [Aplicação demonstrável](Aplicacao-demonstravel) para critérios ligados ao código, resultados, roteiro e bloqueios. A anotação original em [Fluxo de teste unitário](Fluxo-de-teste-unitario) permanece preservada. Backend: classes; frontend: componentes; enquadramento das funções existentes a confirmar pelos devs.

## 1. O que é uma unidade

Unidade é a menor parte do código que possui um comportamento próprio e pode
ser preparada, executada e verificada isoladamente. No Case-Law, unidade é
função, método, classe, serviço, transformação ou componente.

O tamanho do arquivo não define a unidade. O comportamento verificável define.

## 2. Teste unitário e teste de integração

**Teste unitário** verifica uma unidade isolada. Banco, rede e outros serviços
são substituídos por mocks, fakes ou simulações.

**Teste de integração** verifica a comunicação real entre partes do sistema.
No Case-Law, a API e as consultas usam PostgreSQL de teste real e os fixtures
de `backend/tests/fixtures`.

A classificação é objetiva: dependência simulada é unitário; dependência real é
integração.

## 3. Quem define os critérios

Na planning da história, o PO apresenta o objetivo e a equipe de
desenvolvimento define em conjunto:

1. a unidade ou integração coberta;
2. o tipo de teste;
3. o comportamento esperado;
4. os cenários de sucesso, erro e limite;
5. as dependências simuladas ou reais;
6. o resultado exigido para aprovação.

O responsável pelo processo organiza o método. O autor implementa e comprova.
Outro integrante revisa. Os critérios não são definidos sozinho pelo
responsável pelos testes.

## 4. Given / When / Then

- **Given (Dado):** contexto, entrada e dependências preparadas;
- **When (Quando):** ação executada;
- **Then (Então):** resultado esperado.

```python
# Given: uma ementa com seções
texto = "DIREITO CIVIL.\nI. CASO EM EXAME\nFatos."

# When: a transformação é executada
resultado = split(texto)

# Then: a seção é encontrada
assert resultado["caso_em_exame"] == "Fatos."
```

Esse teste é unitário porque verifica a transformação sem banco, rede ou API.

## 5. Fluxo concreto no Scrum

```text
Planning
   ↓
Critérios, cenários e classificação registrados
   ↓
Autor implementa código e testes
   ↓
Testes unitários e de integração executados
   ↓
Comandos e resultados registrados na PR
   ↓
Revisor valida critérios, classificação e evidências
   ↓
Critérios atendidos?
   ┌────────────────┴────────────────┐
  Sim                              Não
   │                                │
PR aprovada                   PR devolvida ao autor
   │                                │
Segue no DevOps                Autor corrige
                                      ↓
                              Executa novamente
                                      ↓
                              Nova revisão da PR
```

Teste falhando, classificação errada ou evidência ausente devolve a PR. O
autor corrige a própria alteração. O revisor registra o motivo e não corrige o
código no lugar do autor.

## 6. Critérios de aprovação

O teste aprovado verifica a unidade ou integração definida no Planning, usa a
classificação correta, cobre os cenários definidos, é repetível, possui
expectativa clara, falha quando a regra é quebrada e apresenta resultado na
PR. Cobertura percentual é evidência complementar, não substituto de cenário.

## 7. Comandos reais do projeto

```bash
cd backend
uv run pytest -m unit -v
uv run pytest -m integration -v

cd ../frontend
npm test
```

`unit` executa os testes isolados do backend. `integration` executa API e
consultas com PostgreSQL real, `TEST_DATABASE_URL` e fixtures. Sem PostgreSQL,
a integração não é aprovada. `npm test` executa os componentes e regras de
busca do frontend React/TypeScript com Vitest.

## 8. Evidência na PR

O autor registra a história, o critério, a unidade ou integração, o motivo da
classificação, os cenários Given / When / Then, o comando, o resultado e a
decisão do revisor. Após uma devolução, registra também a correção e o novo
resultado.

## 9. DevOps

O PO fornece a história e os critérios. O processo transforma esses
critérios em testes repetíveis. A PR reúne código, testes, resultados e
decisão. CI e ReqTrack são responsabilidade de outros integrantes; não fazem parte desta entrega. A aprovação depende da revisão dos critérios e das evidências, sem afirmar bloqueio automático de merge.

## 10. Ferramentas

- PyTest: testes do backend;
- Vitest: testes do frontend;
- `unittest.mock`, mocks e fakes: isolamento unitário;
- `monkeypatch`: simulação de ambiente;
- PostgreSQL e fixtures: testes de integração;
- Coverage Gutters: visualização da cobertura;
- CI: execução automatizada dos comandos do processo.

## 11. Resumindo..

> “Na planning, o PO apresenta a história e a equipe define
> critérios, cenários e classificação. Unidade é a menor parte do código com
> comportamento próprio que verificamos isoladamente. Unitário usa
> dependências simuladas; integração usa a API com PostgreSQL real. O autor
> implementa, executa e registra a evidência na PR. Outro integrante revisa.
> Critério atendido aprova. Falha, classificação errada ou falta de evidência
> devolve a PR ao dev, que corrige e executa de novo. Aprovada, a alteração
> segue no DevOps."

