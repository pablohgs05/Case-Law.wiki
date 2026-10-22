# Aplicação demonstrável — 22/10/2026

A anotação validada pelo professor em [Fluxo de teste unitário](Fluxo-de-teste-unitario) foi preservada integralmente. Esta página documenta sua aplicação no fork, com os limites reais da execução.

## Entrega

- [Processo, planning proposta e comandos](https://github.com/pablohgs05/Case-Law/blob/test/scrum-demonstracao/TESTING.md)
- [Roteiro de apresentação](https://github.com/pablohgs05/Case-Law/blob/test/scrum-demonstracao/documentation/testing/APRESENTACAO.md)
- [Resultados e bloqueios](https://github.com/pablohgs05/Case-Law/blob/test/scrum-demonstracao/documentation/testing/EVIDENCIAS.md)
- [Modelo de evidências e revisão na PR](https://github.com/pablohgs05/Case-Law/blob/test/scrum-demonstracao/.github/PULL_REQUEST_TEMPLATE/testes.md)

## Recorte de planning proposto

Os devs ainda devem ratificar história/sprint, critérios, classes/componentes e responsáveis. Não se afirma que uma planning ocorreu nem que os critérios novos foram aprovados pelo professor.

- SCRUM-20: classe utilitária `StructuredEmenta`, método `rebuild`: preservar caracteres e ordem com textos vazios, acentos/quebras e espaços. Três casos unitários Dado/Quando/Então, sem banco ou rede.
- SCRUM-20: integração da API de detalhe, SQL e PostgreSQL real: devolver todas as seções da ementa preparada pelo fixture.
- SCRUM-55: componente `DecisionResultCard`: trecho vazio, espaços ou quebra de linha mostram orientação mantendo a identificação. Três casos isolados no frontend.

O backend tem funções e classes; esta demonstração usa uma classe real para seguir literalmente o acordo. A equipe deve confirmar como enquadrar funções já existentes. Frontend usa componentes; páginas com API simulada não comprovam integração real com o backend.

## Fluxo aplicado

Planning → critérios/classes/componentes e classificação → dev implementa BDD e executa → comandos/resultados na PR → outro integrante revisa → critérios atendidos e testes obrigatórios aprovados: aprovar e seguir o fluxo. Caso contrário: devolver com motivo → autor corrige, inclusive conflitos de testes da PR → nova execução e evidências → nova revisão.

O script de ensaio cria uma cópia temporária com expectativa errada: três falhas; restaura a expectativa correta: três aprovações. É demonstração, não review humano. Também houve falha intermitente real em teste existente de detalhe do frontend; a espera passou a verificar fim de carregamento em vez de título presente no loading. O relatório anterior e o log posterior estão na entrega.

## Resultados e pendências

- Backend unitário: 165 aprovados.
- Frontend: 184 testes em 16 arquivos aprovados na execução final.
- Integração: 195 ignorados, **pendente** por ausência de TEST_DATABASE_URL e PostgreSQL de teste disponível. Saída 0 com testes ignorados não aprova integração.
- Revisão humana: pendente de outro integrante; nenhuma autoaprovação.

O fixture de integração recria o schema core: usar somente banco exclusivo de testes, com pg_trgm, unaccent e vector. As instruções estão em TESTING.md. CI e ReqTrack são de outros responsáveis; esta entrega não modifica esses mecanismos nem promete bloqueio automático de merge.

O main do fork incorporou o upstream `9587dc7` com merge `d6cfb77`, preservando oito commits próprios. Backup: `backup/fork-before-sync-20261022`. Nenhum push ou PR foi feito no repositório original.

## PR da entrega

[PR #1 — fluxo Scrum de testes](https://github.com/pablohgs05/Case-Law/pull/1), dentro do fork, em rascunho enquanto integração e revisão humana estiverem pendentes.
