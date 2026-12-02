[Voltar ao índice do repositório](../README.md)

# Exercício 02: Amazon (busca, filtros e ordenação)
**Site:** amazon.com.br  
**Objetivo:** Validar busca, filtros e ordenação, e comparar o comportamento com o Mercado Livre  
**Testador:** Thiago Alonso  
**Data de execução:** 06/11/2026  
**Ambiente:** Browser Brave | Versão __________

O checklist de interface pedido no roteiro (barra de busca, menu, login, alinhamentos, contraste, banners e o dropdown "Contas e Listas") está no arquivo [checklist-ui.md](checklist-ui.md).

---

## ✅ Resumo da Execução

Um caso só é marcado como "Falhou" quando o resultado principal dele falha. O que deu certo dentro de cada caso fica registrado no Resultado Obtido.

| ID | Descrição | Tipo | Status | Bug |
|---|---|---|---|---|
| CT-AMZ-001 | Busca por termo válido (`geladeira`) | Positivo | ✅ Passou | |
| CT-AMZ-002 | Filtros de marca e recurso | Positivo | ✅ Passou | |
| CT-AMZ-003 | Filtro de preço (até R$ 500) | Positivo | ✅ Passou | |
| CT-AMZ-004 | Ordenação por "Menor preço" com filtros | Positivo | ✅ Passou | |
| CT-AMZ-005 | Ordenação por "Menor preço" na busca ampla | Positivo | ✅ Passou | |
| CT-AMZ-006 | Ordenação por "Maior preço" na busca ampla | Positivo | ✅ Passou | |
| CT-AMZ-007 | Total de resultados ao ordenar | Positivo | ❌ Falhou | BUG-AMZ-001 |
| CT-AMZ-008 | Busca por `abc123` | Negativo | ✅ Passou | |
| CT-AMZ-009 | Mensagem de "sem resultados" com texto aleatório | Negativo | ✅ Passou | |
| CT-AMZ-010 | Tratamento de caracteres especiais | Negativo | ✅ Passou | |
| CT-AMZ-011 | Busca composta só por símbolos | Negativo | ❌ Falhou | BUG-AMZ-002 |

**Total de casos:** 11  
**Passou:** 9 &nbsp; | &nbsp; **Falhou:** 2  
**Bugs encontrados:** 2 (BUG-AMZ-001 e BUG-AMZ-002)

---

## 📋 Casos de Teste Positivos

---

### CT-01: Busca por termo válido
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-001 |
| **Funcionalidade** | Busca por palavra-chave e autocomplete |
| **Pré-condição** | Usuário acessa amazon.com.br sem estar logado |

**Passos:**

1. Acessar `https://www.amazon.com.br`
2. Digitar `geladeira` na barra de busca e observar as sugestões
3. Pressionar **Enter**
4. Observar a página de resultados

**Resultado Esperado:**

- A barra de busca aceita o termo sem erros
- As sugestões de autocomplete são relacionadas ao termo
- A página de resultados mostra geladeiras
- A quantidade de resultados é exibida

**Resultado Obtido:**  
As sugestões foram coerentes (frost free, brastemp, inox, consul, inverse, midea, lg, eletrolux frost free, 220v e inverter). A busca mostrou "1-48 de mais de 30.000 resultados", e os cinco primeiros itens eram geladeiras e refrigeradores Electrolux e Consul, de R$ 1.547,55 a R$ 2.609,10.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 1: `geladeira` digitado, com a lista de sugestões
- [x] Print 2: listagem com mais de 30.000 resultados

**Observações:**  
A relevância foi conferida só na primeira tela. Uma das sugestões usa a grafia "eletrolux", sem o "c".

---

### CT-02: Filtros de marca e recurso
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-002 |
| **Funcionalidade** | Filtros da barra lateral |
| **Pré-condição** | Busca por `geladeira` feita, usuário deslogado |

**Passos:**

1. Buscar `geladeira`
2. Em Marcas, marcar Midea, Electrolux e LG
3. Em Recursos, marcar "Alarme de porta entreaberta"
4. Observar o total e os produtos listados

**Resultado Esperado:**

- Os filtros escolhidos aparecem marcados
- O total de resultados diminui
- Os produtos listados respeitam os filtros

**Resultado Obtido:**  
Os quatro filtros ficaram marcados e o total caiu para 23 resultados. Os cinco primeiros itens são geladeiras Electrolux e Midea, de R$ 2.708,70 a R$ 5.669,10.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 3: filtros Midea, Electrolux, LG e "Alarme de porta entreaberta"

**Observações:**  
Os filtros foram conferidos nos itens da primeira tela.

---

### CT-03: Filtro de preço
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-003 |
| **Funcionalidade** | Filtro por faixa de preço |
| **Pré-condição** | Busca por `geladeira` feita, usuário deslogado |

**Passos:**

1. Buscar `geladeira`
2. Na seção Preço, ajustar a faixa para até R$ 500
3. Observar a faixa exibida, o total e os preços listados

**Resultado Esperado:**

- A faixa escolhida fica visível, com a opção de redefinir
- O total de resultados diminui
- Todos os preços listados ficam dentro da faixa

**Resultado Obtido:**  
A faixa passou a mostrar "R$ 19 a R$ 500", com o link "Redefinir faixa de preço". A busca mostrou "1-48 de mais de 1.000 resultados", e os cinco primeiros itens custam de R$ 38,60 a R$ 455,24, todos dentro da faixa: mini geladeira de 4 litros, geladeira de brinquedo, organizador de geladeira e protetor contra surtos de energia.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 4: filtro de preço até R$ 500

**Observações:**  
A lista mistura mini geladeira, brinquedos e acessórios, o que combina com uma faixa de preço tão baixa.

---

### CT-04: Ordenação por "Menor preço" com filtros
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-004 |
| **Funcionalidade** | Ordenação de resultados |
| **Pré-condição** | Filtros do CT-AMZ-002 aplicados |

**Passos:**

1. Com Midea, Electrolux, LG e "Alarme de porta entreaberta" aplicados, abrir "Classificar por"
2. Escolher "Preço: Do menor para o maior"
3. Observar a ordem dos preços e os filtros

**Resultado Esperado:**

- Os preços ficam em ordem crescente
- Os filtros continuam marcados
- Todos os itens continuam respeitando os filtros

**Resultado Obtido:**  
A ordem é crescente (R$ 2.699,10; R$ 2.708,70; R$ 3.030,20; R$ 3.329,10 e R$ 3.514,05), os filtros continuam marcados e os itens são geladeiras Midea e Electrolux.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 5: "Menor preço" com os filtros aplicados

**Observações:**  
O total passou de 23 para 19 resultados ao ordenar (ver CT-AMZ-007).

---

### CT-05: Ordenação por "Menor preço" na busca ampla
**Tipo:** ✅ Positivo  
**Prioridade:** Média

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-005 |
| **Funcionalidade** | Ordenação de resultados |
| **Pré-condição** | Usuário deslogado, nenhum filtro aplicado |

**Passos:**

1. Buscar `geladeira`
2. Em "Classificar por", escolher "Preço: Do menor para o maior"
3. Observar os primeiros resultados

**Resultado Esperado:**  
Produtos relacionados a "geladeira" em ordem crescente de preço.

**Resultado Obtido:**  
Os preços sobem em ordem crescente (R$ 13,40; R$ 14,83; R$ 14,90; R$ 17,79 e R$ 18,00). Os itens são acessórios de geladeira: sacos reutilizáveis para alimentos, abridor de garrafas com ímã de geladeira, garrafa de água para geladeira, clipes magnéticos e recipientes para carne.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 6: busca ampla ordenada por "Menor preço"

**Observações:**  
Nenhum dos primeiros itens é uma geladeira, mas todos têm relação com o termo. No Mercado Livre, o mesmo cenário trouxe itens sem relação nenhuma (BUG-ML-002). O total também muda ao ordenar (ver CT-AMZ-007).

---

### CT-06: Ordenação por "Maior preço" na busca ampla
**Tipo:** ✅ Positivo  
**Prioridade:** Média

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-006 |
| **Funcionalidade** | Ordenação de resultados |
| **Pré-condição** | Usuário deslogado, nenhum filtro aplicado |

**Passos:**

1. Buscar `geladeira`
2. Em "Classificar por", escolher o maior preço
3. Observar os primeiros resultados

**Resultado Esperado:**  
Geladeiras em ordem decrescente de preço, com valores compatíveis com o mercado.

**Resultado Obtido:**  
A ordem é decrescente (de R$ 31.995 a R$ 18.653,84 nos dez primeiros itens), e todos são geladeiras de marcas como Gorenje, Panasonic, Samsung, Brastemp e LG, com preços plausíveis.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 7: busca ampla ordenada por maior preço

**Observações:**  
Vários itens mostram "Ver opções" e "Nenhuma opção de compra em destaque", com o preço de uma oferta nova logo abaixo. A Brastemp Inverse 4 Frost Free BRO90MK aparece duas vezes, com o mesmo título e o mesmo preço. No Mercado Livre, esse cenário trouxe preços irreais no topo (BUG-ML-003).

---

### CT-07: Total de resultados ao ordenar
**Tipo:** ✅ Positivo  
**Prioridade:** Baixa

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-007 |
| **Funcionalidade** | Consistência do total de resultados |
| **Pré-condição** | Usuário deslogado |

**Passos:**

1. Buscar `geladeira` e anotar o total
2. Ordenar por menor preço e anotar o total
3. Repetir com Midea, Electrolux, LG e "Alarme de porta entreaberta" aplicados

**Resultado Esperado:**  
Ordenar só muda a ordem, e o total de resultados permanece o mesmo.

**Resultado Obtido:**

| Situação | Antes de ordenar | Depois de ordenar |
|---|---|---|
| Sem filtros | mais de 30.000 | 831 |
| Com Midea, Electrolux, LG e alarme | 23 | 19 |

**Status:** ⬜ Passou &nbsp;&nbsp; ✅ **Falhou** &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 2 e Print 6: sem filtros, antes e depois de ordenar
- [x] Print 3 e Print 5: com filtros, antes e depois de ordenar

**Observações:**  
Pode ser regra do mecanismo de ordenação, por exemplo listar só itens com preço, mas isso não foi investigado. Nas URLs dos prints 3 e 5 o primeiro código de marca é diferente (418415 e 260334), então vale repetir o teste anotando o total a cada passo. Registrado como BUG-AMZ-001.

---

## 📋 Casos de Teste Negativos

---

### CT-08: Busca por `abc123`
**Tipo:** ❌ Negativo  
**Prioridade:** Média

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-008 |
| **Funcionalidade** | Comportamento da busca com termo sem sentido |
| **Pré-condição** | Usuário acessa amazon.com.br sem estar logado |

**Passos:**

1. Acessar `https://www.amazon.com.br`
2. Buscar `abc123`
3. Observar o total, os produtos e a mensagem

**Resultado Esperado:**  
Mensagem de "sem resultados" ou resultados relacionados ao termo.

**Resultado Obtido:**  
A busca mostrou "1-48 de 278 resultados para abc123", com itens que têm o termo no nome: vídeo infantil, livros de atividades e brinquedos de alfabeto (por exemplo, "BIG PRESCHOOL ABC123", "ABC&123" e "Alphabet Magnets").

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 8: `abc123`

**Observações:**  
Como existem produtos com esse nome, `abc123` não serve como termo inexistente na Amazon. O CT-AMZ-009 usa texto aleatório.

---

### CT-09: Mensagem de "sem resultados" com texto aleatório
**Tipo:** ❌ Negativo  
**Prioridade:** Média

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-009 |
| **Funcionalidade** | Tela de busca sem resultados |
| **Pré-condição** | Usuário acessa amazon.com.br sem estar logado |

**Passos:**

1. Buscar `AFJKasdhfjkasfhnio32948294`
2. Observar a página
3. Buscar a sequência de símbolos do CT-AMZ-010 seguida de `adfsafasdfAVBABAVBASBASDV232R3`
4. Observar a página

**Resultado Esperado:**  
Mensagem de "sem resultados" em português.

**Resultado Obtido:**  
Os dois casos mostram "Nenhum resultado para sua consulta de pesquisa", com a dica de verificar a ortografia ou usar termos mais genéricos e o link para a seção de ajuda.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 11: texto aleatório
- [x] Print 10: símbolos com texto aleatório

**Observações:**  
Abaixo da mensagem aparecem recomendações baseadas no histórico de navegação. No Mercado Livre, termos alfanuméricos aleatórios retornaram resultados em vez da mensagem (BUG-ML-001).

---

### CT-10: Tratamento de caracteres especiais
**Tipo:** ❌ Negativo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-010 |
| **Funcionalidade** | Tratamento de símbolos na busca |
| **Pré-condição** | Usuário acessa amazon.com.br sem estar logado |

**Passos:**

1. Buscar uma sequência longa de símbolos, como `!@@#$$%%%¨&&**()` repetida e misturada com `#`, `@`, `*` e `&` (print 9)
2. Buscar a mesma sequência seguida de texto aleatório (print 10)
3. Observar se aparece página de erro

**Resultado Esperado:**  
Nenhuma busca gera página de erro, e a página continua navegável.

**Resultado Obtido:**  
Nenhuma página de erro apareceu. A barra de busca e o título da página mostram a sequência completa, com `&`, `%`, `#`, `@`, `*`, `$`, `!`, `¨` e parênteses, e a página carrega normalmente.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 9: somente símbolos
- [x] Print 10: símbolos com texto aleatório

**Observações:**  
No Mercado Livre, uma busca com `&` gera uma página de erro (BUG-ML-005). Aqui o mesmo caractere é tratado sem problema.

---

### CT-11: Busca composta só por símbolos
**Tipo:** ❌ Negativo  
**Prioridade:** Baixa

| Campo | Descrição |
|---|---|
| **ID** | CT-AMZ-011 |
| **Funcionalidade** | Resultado de busca sem termo reconhecível |
| **Pré-condição** | Usuário acessa amazon.com.br sem estar logado |

**Passos:**

1. Buscar a sequência de símbolos do CT-AMZ-010, sem nenhuma letra ou número
2. Observar o total, os produtos e a mensagem

**Resultado Esperado:**  
Mensagem de "sem resultados", como a que o site mostra para texto aleatório (CT-AMZ-009).

**Resultado Obtido:**  
A busca mostrou "1-48 de 724 resultados", com e-books Kindle gratuitos (R$ 0,00) sem relação com a busca, como "E se...", "Léo e o Mistério do Círculo de Flores", "Jovens corações" e "Concerto Triplo". Nenhuma mensagem de "sem resultados".

**Status:** ⬜ Passou &nbsp;&nbsp; ✅ **Falhou** &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 9: somente símbolos

**Observações:**  
Um dos itens tem "TESTE EBOOK" no título. Registrado como BUG-AMZ-002.

---

## 🐛 Bug Reports

---

### BUG-AMZ-001

**ID do Bug:** BUG-AMZ-001  
**Data:** 06/11/2026  
**Reportado por:** Thiago Alonso  
**Severidade:** ⬜ Crítico &nbsp; ⬜ Alto &nbsp; ⬜ Médio &nbsp; ✅ **Baixo**  
**Prioridade:** ⬜ Urgente &nbsp; ⬜ Alta &nbsp; ⬜ Média &nbsp; ✅ **Baixa**

| Campo | Descrição |
|---|---|
| **Título** | Ordenar a busca "geladeira" por preço reduz o total de resultados de mais de 30.000 para 831 |
| **Funcionalidade afetada** | Ordenação de resultados |
| **Caso de teste relacionado** | CT-AMZ-007 |
| **Ambiente** | Browser: Brave \| SO: _______ \| Resolução: _______ |
| **URL** | `https://www.amazon.com.br/s?k=geladeira&s=price-asc-rank` (sem parâmetros de rastreio) |

**Pré-condição:**  
Usuário não logado acessa amazon.com.br. Nenhum filtro aplicado.

**Passos para reproduzir:**

1. Acessar `https://www.amazon.com.br`
2. Buscar `geladeira` e anotar o total ("mais de 30.000 resultados")
3. Em "Classificar por", escolher "Preço: Do menor para o maior"
4. Anotar o total exibido

**Resultado Esperado:**  
O total de resultados continua o mesmo, e só a ordem muda.

**Resultado Obtido:**  
O total passa a ser 831 resultados. Com os filtros Midea, Electrolux, LG e "Alarme de porta entreaberta", o total também mudou ao ordenar, de 23 para 19.

**Evidências:**  
[Print 2](evidencias/busca/print-02.png) e [Print 6](evidencias/busca/print-06.png). Com filtros, os prints 3 e 5.

**Observações / Notas adicionais:**  
Pode ser regra intencional do mecanismo de ordenação, por exemplo considerar só itens com preço, mas o usuário não recebe nenhuma explicação. Falta repetir o teste com filtros, anotando o total em cada passo.

---

### BUG-AMZ-002

**ID do Bug:** BUG-AMZ-002  
**Data:** 06/11/2026  
**Reportado por:** Thiago Alonso  
**Severidade:** ⬜ Crítico &nbsp; ⬜ Alto &nbsp; ⬜ Médio &nbsp; ✅ **Baixo**  
**Prioridade:** ⬜ Urgente &nbsp; ⬜ Alta &nbsp; ⬜ Média &nbsp; ✅ **Baixa**

| Campo | Descrição |
|---|---|
| **Título** | Busca composta só por símbolos retorna 724 e-books gratuitos em vez da mensagem de "sem resultados" |
| **Funcionalidade afetada** | Busca sem termo reconhecível |
| **Caso de teste relacionado** | CT-AMZ-011 |
| **Ambiente** | Browser: Brave \| SO: _______ \| Resolução: _______ |
| **URL** | `https://www.amazon.com.br/s?k=%21%40%40%23%24%24%25%25%25%C2%A8%26%26**...` (URL abreviada, ver print 9) |

**Pré-condição:**  
Usuário não logado acessa amazon.com.br.

**Passos para reproduzir:**

1. Acessar `https://www.amazon.com.br`
2. Digitar uma sequência longa de símbolos, como `!@@#$$%%%¨&&**()` repetida e misturada com `#`, `@`, `*` e `&`
3. Pressionar **Enter**
4. Observar os resultados

**Resultado Esperado:**  
Mensagem de "sem resultados", como a que o site mostra para texto aleatório.

**Resultado Obtido:**  
A busca mostra 724 resultados, formados por e-books Kindle gratuitos sem relação com a busca. Nenhuma mensagem de "sem resultados" aparece.

**Evidências:**  
[Print 9](evidencias/busca/print-09.png)

**Observações / Notas adicionais:**  
Não há página de erro, só resultados sem relação. O comportamento é o inverso do Mercado Livre: lá, símbolos mostram a mensagem de "sem resultados" e texto alfanumérico aleatório mostra resultados. Pode ser que o site ignore os símbolos e liste itens populares quando sobra uma busca vazia, o que não foi confirmado.

---

## ⚖️ Comparativo com o Mercado Livre

| Cenário | Mercado Livre | Amazon |
|---|---|---|
| Texto alfanumérico aleatório | Mostra resultados sem relação (BUG-ML-001) | Mostra a mensagem de "sem resultados" |
| `abc123` | +9.999 resultados sem relação | 278 resultados com "ABC123" no título |
| Só símbolos | Mostra a mensagem de "sem resultados" | 724 e-books gratuitos sem relação (BUG-AMZ-002) |
| Caractere `&` | Página de erro que persiste (BUG-ML-005) | Tratado sem erro |
| Menor preço na busca ampla | Itens sem relação com a busca (BUG-ML-002) | Acessórios de geladeira, e o total cai (BUG-AMZ-001) |
| Maior preço na busca ampla | Preços irreais no topo (BUG-ML-003) | Geladeiras com preços plausíveis |
| Total ao ordenar | Não observado | Muda ao ordenar (BUG-AMZ-001) |

---

## 🗂️ Índice de Evidências

| Print | Descrição | Casos | Arquivo |
|---|---|---|---|
| 1 | Pesquisa por `geladeira`, com sugestões | CT-AMZ-001 | [print-01.png](evidencias/busca/print-01.png) |
| 2 | Resultado da busca por `geladeira` (mais de 30.000) | CT-AMZ-001, CT-AMZ-007 | [print-02.png](evidencias/busca/print-02.png) |
| 3 | Filtros Midea, Electrolux, LG e alarme (23 resultados) | CT-AMZ-002, CT-AMZ-007 | [print-03.png](evidencias/busca/print-03.png) |
| 4 | Filtro de preço até R$ 500 | CT-AMZ-003 | [print-04.png](evidencias/busca/print-04.png) |
| 5 | "Menor preço" com filtros (19 resultados) | CT-AMZ-004, CT-AMZ-007 | [print-05.png](evidencias/busca/print-05.png) |
| 6 | "Menor preço" sem filtros (831 resultados) | CT-AMZ-005, CT-AMZ-007 | [print-06.png](evidencias/busca/print-06.png) |
| 7 | "Maior preço" sem filtros | CT-AMZ-006 | [print-07.png](evidencias/busca/print-07.png) |
| 8 | `abc123` (278 resultados) | CT-AMZ-008 | [print-08.png](evidencias/busca/print-08.png) |
| 9 | Só símbolos (724 resultados) | CT-AMZ-010, CT-AMZ-011 | [print-09.png](evidencias/busca/print-09.png) |
| 10 | Símbolos com texto aleatório (mensagem de "sem resultados") | CT-AMZ-009, CT-AMZ-010 | [print-10.png](evidencias/busca/print-10.png) |
| 11 | Texto aleatório (mensagem de "sem resultados") | CT-AMZ-009 | [print-11.png](evidencias/busca/print-11.png) |

---

## 📝 Pendências

1. BUG-AMZ-001: repetir o teste com filtros, anotando o total antes e depois de ordenar.
2. Fechar a pendência restante do checklist de UI em [checklist-ui.md](checklist-ui.md): confirmar a barra de rolagem horizontal do menu Todos.
3. Os prints 10 e 11 mostram recomendações do histórico de navegação, e todos mostram o CEP de entrega no topo. Cobrir antes de publicar, se preferir.
4. Completar a versão do Brave usada em 06/11/2026.
