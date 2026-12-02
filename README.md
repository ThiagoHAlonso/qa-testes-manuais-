# QA: testes manuais em sites públicos

Documentação de testes manuais que fiz em sites públicos, sempre como usuário comum: casos de teste positivos e negativos, bug reports, checklists de interface e evidências em prints.

Este é um projeto de estudo. Não tenho vínculo com as empresas citadas, não usei automação e não explorei falhas de segurança. As marcas pertencem aos seus donos.

## Sites testados

| Site | O que foi testado | Resultado | Documento |
|---|---|---|---|
| Mercado Livre | Busca, filtros, ordenação e tratamento de entradas | 12 casos: 6 passaram, 5 falharam e 1 não foi executado. 6 bugs | [01-mercado-livre](01-mercado-livre/README.md) |
| Amazon | Busca, filtros e ordenação | 11 casos: 9 passaram e 2 falharam. 2 bugs | [busca-filtros-ordenacao](02-amazon/busca-filtros-ordenacao.md) |
| Amazon | Checklist de interface | 38 itens: 37 OK e 1 inconsistência | [checklist-ui](02-amazon/checklist-ui.md) |
| Spotify Web | Checklist de interface | 38 itens: 35 OK e 3 não se aplicam | [03-spotify](03-spotify/README.md) |

## Achados que mais valem a leitura

- **Mercado Livre:** uma busca com o caractere `&` gera uma página de erro em espanhol que continua aparecendo até limpar os dados do navegador (BUG-ML-005, severidade Alta).
- **Mercado Livre:** termos sem sentido retornam milhares de resultados em vez da mensagem de "sem resultados" (BUG-ML-001). Ordenar por menor preço traz itens sem relação com a busca (BUG-ML-002), e por maior preço traz anúncios com preços irreais (BUG-ML-003).
- **Amazon:** ao ordenar a busca por preço, o total cai de mais de 30.000 para 831 resultados (BUG-AMZ-001).
- **Amazon:** o cabeçalho laranja da campanha de Black Friday tem texto branco com contraste de cerca de 3:1, abaixo dos 4,5:1 recomendados (INC-01 do checklist de interface).
- **Comparativo:** o mesmo teste com `&` quebra a busca no Mercado Livre e passa sem erro na Amazon. A tabela completa está em [busca-filtros-ordenacao](02-amazon/busca-filtros-ordenacao.md).

## Como cada documento é organizado

- **Casos de teste:** ID, pré-condição, passos, resultado esperado, resultado obtido, status e evidências. Um caso só é marcado como "Falhou" quando o resultado principal dele falha.
- **Bug reports:** severidade, prioridade, passos para reproduzir, resultado esperado e obtido, e observações.
- **Checklists de interface:** itens por seção, com status, print e observação, mais um relatório de inconsistências. Medidas e contraste foram conferidos no DevTools.
- **Índice de evidências:** cada print tem um número e um arquivo na pasta `evidencias` do site.

## Estrutura do repositório

```
qa-testes-manuais/
├── README.md
├── templates/
│   ├── caso-de-teste.md
│   └── bug-report.md
├── 01-mercado-livre/
│   ├── README.md
│   └── evidencias/
├── 02-amazon/
│   ├── README.md
│   ├── busca-filtros-ordenacao.md
│   ├── checklist-ui.md
│   └── evidencias/
│       ├── busca/
│       └── ui/
└── 03-spotify/
    ├── README.md
    └── evidencias/
```

## Ambiente

Navegador Brave (Chromium) em Windows, com tela de 1920 x 1080, como informado nos checklists de interface. Os testes foram feitos entre junho e novembro de 2026, e o conteúdo dos sites muda com o tempo, então cada documento registra a data de execução.

## Templates

Os modelos que uso para novos sites estão em [templates](templates/): [caso de teste](templates/caso-de-teste.md) e [bug report](templates/bug-report.md).

## Autor

Thiago Alonso
