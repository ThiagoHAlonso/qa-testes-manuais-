[Voltar ao índice do repositório](../README.md)

# Exercício 01: Teste Funcional de Busca
**Site:** mercadolivre.com.br  
**Objetivo:** Validar a funcionalidade de busca e filtros  
**Testador:** Thiago Alonso  
**Data de execução:** 01/11/2026 (reexecução; primeira execução em 27/06/2026)  
**Ambiente:** Browser Brave | Versão __________

---

## ✅ Resumo da Execução

Um caso só é marcado como "Falhou" quando o resultado principal dele falha. O que deu certo dentro de cada caso fica registrado no Resultado Obtido.

| ID | Descrição | Tipo | Status | Bug |
|---|---|---|---|---|
| CT-ML-001 | Busca por termo válido (`notebook`) | Positivo | ✅ Passou | |
| CT-ML-002 | Filtros de marca, condição e processador | Positivo | ✅ Passou | |
| CT-ML-003 | Filtro de preço | Positivo | ⬜ Não executado | |
| CT-ML-004 | Ordenação por preço com filtros aplicados | Positivo | ✅ Passou | |
| CT-ML-005 | Ordenação por "Menor preço" na busca ampla | Positivo | ❌ Falhou | BUG-ML-002 |
| CT-ML-006 | Ordenação por "Maior preço" na busca ampla | Positivo | ❌ Falhou | BUG-ML-003 |
| CT-ML-007 | Banner patrocinado com filtros aplicados | Positivo | ❌ Falhou | BUG-ML-004 |
| CT-ML-008 | Busca com termos sem sentido (deslogado) | Negativo | ❌ Falhou | BUG-ML-001 |
| CT-ML-009 | Termo sem sentido, logado e deslogado | Negativo | ✅ Passou | |
| CT-ML-010 | Mensagem de "sem resultados" com caracteres especiais | Negativo | ✅ Passou | |
| CT-ML-011 | Tratamento de `"`, `+` e `'` na busca | Negativo | ✅ Passou | |
| CT-ML-012 | Tratamento de `&` na busca e recuperação do erro | Negativo | ❌ Falhou | BUG-ML-005 e BUG-ML-006 |

**Total de casos:** 12  
**Executados:** 11 &nbsp; | &nbsp; **Passou:** 6 &nbsp; | &nbsp; **Falhou:** 5 &nbsp; | &nbsp; **Não executado:** 1  
**Bugs encontrados:** 6 (BUG-ML-001 a BUG-ML-006)

---

## 📋 Casos de Teste Positivos

---

### CT-01: Busca por termo válido
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-001 |
| **Funcionalidade** | Busca por palavra-chave e autocomplete |
| **Pré-condição** | Usuário acessa mercadolivre.com.br sem estar logado |

**Passos:**

1. Acessar `https://www.mercadolivre.com.br`
2. Localizar a barra de busca no topo da página
3. Digitar `notebook` e observar as sugestões
4. Pressionar **Enter**
5. Observar a página de resultados

**Resultado Esperado:**

- A barra de busca aceita o termo sem erros
- As sugestões de autocomplete são relacionadas ao termo
- A página de resultados mostra produtos relacionados a "notebook"
- A quantidade de resultados é exibida na tela

**Resultado Obtido:**  
As sugestões foram coerentes (notebook, notebook gamer, samsung, lenovo, acer e asus). A busca retornou +9.999 resultados na categoria Informática > Portáteis e Acessórios > Notebooks, e todos os itens da primeira tela eram notebooks (Dell, HP, ASUS e Positivo, de R$ 1.739 a R$ 4.769).

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 1: `notebook` digitado, com a lista de sugestões
- [x] Print 2: listagem com +9.999 resultados

**Observações:**  
A relevância foi conferida só na primeira tela de resultados.

---

### CT-02: Filtros de marca, condição e processador
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-002 |
| **Funcionalidade** | Filtros da listagem |
| **Pré-condição** | Busca por `notebook` feita, usuário deslogado |

**Passos:**

1. Buscar `notebook`
2. Aplicar os filtros Usado, Apple e M4
3. Remover e aplicar Lenovo e Core i7
4. Remover e aplicar Dell e Core 2 Duo
5. Observar o total e os produtos listados em cada conjunto

**Resultado Esperado:**

- Cada filtro aplicado aparece como chip no topo da listagem
- O total de resultados diminui
- Os produtos listados respeitam os filtros

**Resultado Obtido:**

| Filtros | Resultados | Produtos da primeira tela |
|---|---|---|
| Usado, Apple e M4 | 18 | MacBooks usados, de R$ 9.399 a R$ 15.000 |
| Lenovo e Core i7 | 658 | Notebooks Lenovo |
| Dell e Core 2 Duo | 37 | Notebooks Dell |

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 3: filtros Usado, Apple e M4
- [x] Print 5: filtros Lenovo e Core i7
- [x] Print 9: filtros Dell e Core 2 Duo

**Observações:**  
Os filtros foram conferidos nos itens da primeira tela. O banner patrocinado não segue os filtros (ver CT-ML-007).

---

### CT-03: Filtro de preço
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-003 |
| **Funcionalidade** | Filtro por faixa de preço |
| **Pré-condição** | Busca por `notebook` feita, usuário deslogado |

**Passos:**

1. Buscar `notebook`
2. Na seção Preço da barra lateral, escolher uma faixa pronta ou preencher mínimo e máximo (ex: R$ 2.000 a R$ 5.000)
3. Observar o chip de preço e os produtos listados

**Resultado Esperado:**

- O filtro de preço aparece como chip no topo da listagem
- O total de resultados diminui
- Todos os preços listados ficam dentro da faixa escolhida

**Resultado Obtido:**  
Ainda não executado.

**Status:** ⬜ Passou &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado &nbsp;&nbsp; ✅ **Não executado**

**Evidências:**
- [ ] Print com o filtro de preço aplicado

**Observações:**  
A barra lateral tem a seção Preço, com faixas prontas e campos de mínimo e máximo. O roteiro do exercício pede filtro de marca e de preço, e só o de marca foi testado até aqui.

---

### CT-04: Ordenação por preço com filtros aplicados
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-004 |
| **Funcionalidade** | Ordenação de resultados |
| **Pré-condição** | Busca por `notebook` feita, usuário deslogado |

**Passos:**

1. Aplicar os filtros Lenovo e Core i7
2. No seletor "Ordenar por", escolher "Menor preço"
3. Remover os filtros e aplicar Dell e Core 2 Duo
4. Escolher "Maior preço"
5. Observar a ordem dos preços e os produtos

**Resultado Esperado:**

- "Menor preço" lista do menor para o maior valor
- "Maior preço" lista do maior para o menor valor
- Todos os itens continuam respeitando os filtros

**Resultado Obtido:**  
Lenovo e Core i7 com "Menor preço": 658 resultados, todos notebooks, em ordem crescente (R$ 1.019, R$ 1.099, R$ 1.389 e R$ 1.549). Dell e Core 2 Duo com "Maior preço": 37 resultados, todos Dell, em ordem decrescente (R$ 999,90; R$ 890; R$ 799,90 e R$ 789).

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 5: "Menor preço" com Lenovo e Core i7
- [x] Print 9: "Maior preço" com Dell e Core 2 Duo

**Observações:**  
Sem filtros o comportamento é outro (ver CT-ML-005 e CT-ML-006).

---

### CT-05: Ordenação por "Menor preço" na busca ampla
**Tipo:** ✅ Positivo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-005 |
| **Funcionalidade** | Ordenação de resultados |
| **Pré-condição** | Usuário deslogado, nenhum filtro aplicado |

**Passos:**

1. Buscar `notebook`
2. No seletor "Ordenar por", escolher "Menor preço"
3. Observar os primeiros resultados

**Resultado Esperado:**  
Notebooks em ordem crescente de preço.

**Resultado Obtido:**  
Os preços sobem em ordem crescente (R$ 33,30 a R$ 69,76 na primeira tela), mas os itens não têm relação com a busca: luva de trabalho, bloco de papel, flanela de limpeza para notebook, cadernos de papel, prancheta subaquática e furador de papel. Nenhum é um notebook (computador).

**Status:** ⬜ Passou &nbsp;&nbsp; ✅ **Falhou** &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 4: busca ampla ordenada por "Menor preço"

**Observações:**  
A direção da ordenação está correta, e o que falha é a relevância. Registrado como BUG-ML-002. Falta confirmar se reproduz sem aplicar e remover filtros antes, porque a URL do print 4 mostra um filtro M4 removido.

---

### CT-06: Ordenação por "Maior preço" na busca ampla
**Tipo:** ✅ Positivo  
**Prioridade:** Média

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-006 |
| **Funcionalidade** | Ordenação de resultados |
| **Pré-condição** | Usuário deslogado, nenhum filtro aplicado |

**Passos:**

1. Buscar `notebook`
2. No seletor "Ordenar por", escolher "Maior preço"
3. Observar os primeiros resultados

**Resultado Esperado:**  
Notebooks em ordem decrescente de preço, com valores compatíveis com o mercado.

**Resultado Obtido:**  
A ordem decrescente funciona e todos os itens são notebooks, mas as primeiras posições têm preços irreais: dois anúncios intitulados apenas "Notebook" a R$ 20.000.000, e outros de R$ 2.300.000, R$ 1.600.000, R$ 1.500.000, R$ 999.999 e R$ 888.888.

**Status:** ⬜ Passou &nbsp;&nbsp; ✅ **Falhou** &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 8: busca ampla ordenada por "Maior preço"

**Observações:**  
Registrado como BUG-ML-003.

---

### CT-07: Banner patrocinado com filtros aplicados
**Tipo:** ✅ Positivo  
**Prioridade:** Baixa

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-007 |
| **Funcionalidade** | Coerência entre filtros e anúncios patrocinados |
| **Pré-condição** | Busca por `notebook` feita, usuário deslogado |

**Passos:**

1. Aplicar um conjunto de filtros de marca
2. Observar o banner patrocinado ("Ad") no topo da lista
3. Repetir com outro conjunto de filtros

**Resultado Esperado:**  
O banner é coerente com os filtros aplicados, ou o comportamento de anúncios fica claro para o usuário.

**Resultado Obtido:**  
Com Usado, Apple e M4, o banner mostra notebooks Lenovo Ideapad Slim 3 (R$ 3.959, R$ 4.999 e R$ 6.029). Com Dell e Core 2 Duo, mostra a Positivo. Com Lenovo e Core i7, o banner da Lenovo coincide com o filtro.

**Status:** ⬜ Passou &nbsp;&nbsp; ✅ **Falhou** &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 3: filtros Usado, Apple e M4
- [x] Print 5: filtros Lenovo e Core i7
- [x] Print 9: filtros Dell e Core 2 Duo

**Observações:**  
O banner é identificado como anúncio, então pode ser regra de negócio do Mercado Livre. Registrado como BUG-ML-004, de baixa severidade.

---

## 📋 Casos de Teste Negativos

---

### CT-08: Busca com termos sem sentido (deslogado)
**Tipo:** ❌ Negativo  
**Prioridade:** Média

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-008 |
| **Funcionalidade** | Comportamento da busca sem correspondência real |
| **Pré-condição** | Usuário acessa mercadolivre.com.br sem estar logado |

**Passos:**

1. Acessar `https://www.mercadolivre.com.br`
2. Buscar `abc123` (o roteiro sugere `abcd1234`; a execução usou `abc123`)
3. Buscar `abcdef123456`
4. Buscar `gdfrt49023`
5. Observar total de resultados, produtos exibidos e mensagem ao usuário

**Resultado Esperado:**

- O sistema aceita o termo e executa a busca sem travar
- Uma mensagem clara informa que não há resultados, como a que o site já exibe em outros casos (ver CT-ML-010)
- Idealmente, o sistema sugere termos alternativos ou categorias relacionadas

**Resultado Obtido:**

| Termo | Resultados | Produtos exibidos |
|---|---|---|
| `abc123` | +9.999 | Retrovisores de carro (Ford Ka, Fiat Uno e Fiorino) e pasta modeladora de sobrancelhas. Na primeira execução, em 27/06/2026, apareceram livro infantil, peça automotiva e tênis |
| `abcdef123456` | 39 | Adesivo para trator, sulfilme, fita de cetim e um anúncio intitulado apenas "567" |
| `gdfrt49023` | 42 | Filtro de combustível, gancheira de bicicleta e grade de caminhão |

Nenhuma das buscas mostrou mensagem de "sem resultados".

**Status:** ⬜ Passou &nbsp;&nbsp; ✅ **Falhou** &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 6: `abc123` deslogado
- [x] Print 10: `abcdef123456` deslogado
- [x] Print 11: `gdfrt49023` deslogado

**Observações:**  
O sistema capitaliza o termo na página ("Abc123"), mas retorna resultados sem relação. Registrado como BUG-ML-001.

---

### CT-09: Termo sem sentido, logado e deslogado
**Tipo:** ❌ Negativo  
**Prioridade:** Baixa

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-009 |
| **Funcionalidade** | Consistência da busca entre usuário logado e deslogado |
| **Pré-condição** | Conta válida no Mercado Livre; nenhum filtro aplicado |

**Passos:**

1. Sem estar logado, buscar `abc123` e `gdfrt49023` e anotar total e primeiros itens
2. Fazer login na conta
3. Buscar os mesmos termos
4. Comparar total, itens exibidos e mensagem ao usuário

**Resultado Esperado:**  
O comportamento é equivalente nos dois estados, com no máximo diferenças de personalização no total e nos produtos.

**Resultado Obtido:**

| Termo | Deslogado | Logado |
|---|---|---|
| `abc123` | +9.999 resultados (retrovisores e pasta modeladora) | 2.548 resultados. O primeiro item (relógio de treinamento infantil com "ABC123" no nome) tem relação com o termo, e os demais (válvula EGR, caixa de acrílico e parafusos) não |
| `gdfrt49023` | 42 resultados (filtro de combustível, gancheira e grade) | 50 resultados, com produtos FuelTech nas primeiras posições |

Nos dois estados a busca devolve resultados em vez da mensagem de "sem resultados". Só mudam o total e os produtos.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 6: `abc123` deslogado
- [x] Print 7: `abc123` logado, com o endereço coberto
- [x] Print 11: `gdfrt49023` deslogado
- [x] Print 12: `gdfrt49023` logado

**Observações:**  
As diferenças parecem personalização por conta, localização ou sessão, o que não foi investigado. A ausência da mensagem nos dois estados é o BUG-ML-001 (CT-ML-008).

---

### CT-10: Mensagem de "sem resultados" com caracteres especiais
**Tipo:** ❌ Negativo  
**Prioridade:** Média

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-010 |
| **Funcionalidade** | Tela de busca sem resultados |
| **Pré-condição** | Usuário acessa mercadolivre.com.br sem estar logado |

**Passos:**

1. Buscar `dsafkjilhff98___$$ $@@$_98379ghewqiudgqd`
2. Observar a página
3. Buscar apenas sinais de `+`
4. Observar a página

**Resultado Esperado:**  
Mensagem de "sem resultados" em português.

**Resultado Obtido:**  
Nos dois casos aparece "Não encontramos resultados para a sua busca", com três sugestões: verificar a ortografia, usar termos mais gerais e navegar pelas categorias.

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 17: texto com caracteres especiais
- [x] Print 23: somente sinais de `+`

**Observações:**  
Esta é a tela que deveria aparecer nos termos do CT-ML-008.

---

### CT-11: Tratamento de `"`, `+` e `'` na busca
**Tipo:** ❌ Negativo  
**Prioridade:** Média

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-011 |
| **Funcionalidade** | Tratamento de caracteres especiais na busca |
| **Pré-condição** | Usuário deslogado; um termo por vez, voltando à home entre as buscas |

**Passos:**

1. Buscar `teste"""`
2. Buscar `teste+++`
3. Buscar `teste'` e pressionar **Enter**
4. Observar a página em cada caso

**Resultado Esperado:**  
Nenhuma busca gera página de erro, e cada uma mostra resultados relacionados a "teste" ou a mensagem de "sem resultados".

**Resultado Obtido:**

| Termo | Resultado |
|---|---|
| `teste"""` | 1.897 resultados sobre "teste". A página demorou mais que o esperado para carregar (não medido) |
| `teste+++` | 1.897 resultados sobre "teste". A URL troca `+` por `þ` (`teste-þþþ`) |
| `teste'` | A aspa simples é removida ao pressionar Enter, e a busca mostra +9.999 resultados sobre "teste" |

**Status:** ✅ **Passou** &nbsp;&nbsp; ⬜ Falhou &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 19: `teste"""`
- [x] Print 20: `teste+++`
- [x] Print 21: `teste'` digitado
- [x] Print 22: aspa simples removida ao pressionar Enter

**Observações:**  
Com `"""` e `+++` o total é 1.897 resultados, contra +9.999 para `teste` puro. A lentidão e a troca de `+` por `þ` na URL ficam como observações, sem bug aberto.

---

### CT-12: Tratamento de `&` na busca e recuperação do erro
**Tipo:** ❌ Negativo  
**Prioridade:** Alta

| Campo | Descrição |
|---|---|
| **ID** | CT-ML-012 |
| **Funcionalidade** | Tratamento do caractere `&` e recuperação após erro |
| **Pré-condição** | Usuário não logado, sem dados de navegação de testes anteriores com erro |

**Passos:**

1. Buscar `&&&` e observar a página
2. Buscar `teste&&&`
3. Buscar `ipaufbdghnvaadiouvbnadv345353**&&&@@@"""'+++`
4. Clicar várias vezes no botão voltar do navegador
5. Clicar no logo do Mercado Livre
6. Na tela de países, abrir Argentina e Chile e depois Brasil
7. Fechar o site e acessá-lo de novo pelo Google

**Resultado Esperado:**

- Os termos mostram resultados ou a mensagem de "sem resultados", sem página de erro
- Botão voltar e logo levam à página anterior e à home do Brasil
- O site funciona normalmente ao reabrir, sem precisar limpar dados do navegador

**Resultado Obtido:**  
Os três termos geram uma página de erro em espanhol ("Hubo un error accediendo a esta pagina...", com o link "Ir a la página principal"). Com o texto longo do passo 3, o botão voltar não sai da página de erro, e o logo leva a `mercadolibre.com`, a tela de escolha de países. Argentina e Chile abrem normalmente, mas Brasil volta para a página de erro. Entrar de novo pelo Google também mostra o erro. O site só voltou ao normal depois de limpar os dados de navegação.

**Status:** ⬜ Passou &nbsp;&nbsp; ✅ **Falhou** &nbsp;&nbsp; ⬜ Bloqueado

**Evidências:**
- [x] Print 24: somente `&&&`
- [x] Print 18: `teste&&&`
- [x] Print 13: texto longo com especiais
- [x] Print 14: tela de escolha de países após clicar no logo
- [x] Prints 15 e 16: home da Argentina e home do Chile
- [x] Duas gravações de tela: tentativa de voltar com o botão do navegador e tentativa de voltar ao Mercado Livre Brasil (nomes dos arquivos a definir)

**Observações:**  
Os CT-ML-010 e CT-ML-011 mostram que `"`, `+`, `'`, `$`, `@` e `_` não geram erro. Entre os caracteres testados, só o `&` quebra a busca. Registrado como BUG-ML-005 e BUG-ML-006. Falta testar um único `&`, termos reais como `h&m` e `black & decker`, e a persistência do erro com `&&&`.

---

## 🐛 Bug Reports

---

### BUG-ML-001

**ID do Bug:** BUG-ML-001  
**Data:** 27/06/2026 (reproduzido em 01/11/2026)  
**Reportado por:** Thiago Alonso  
**Severidade:** ⬜ Crítico &nbsp; ⬜ Alto &nbsp; ✅ **Médio** &nbsp; ⬜ Baixo  
**Prioridade:** ⬜ Urgente &nbsp; ⬜ Alta &nbsp; ✅ **Média** &nbsp; ⬜ Baixa

| Campo | Descrição |
|---|---|
| **Título** | Busca por termo sem sentido retorna +9.999 resultados irrelevantes em vez de mensagem de "nenhum resultado" |
| **Funcionalidade afetada** | Mecanismo de busca por palavra-chave |
| **Caso de teste relacionado** | CT-ML-008 e CT-ML-009 |
| **Ambiente** | Browser: _______ \| SO: _______ \| Resolução: _______ |
| **URL** | `https://lista.mercadolivre.com.br/abc123` |

**Pré-condição:**  
Usuário não logado acessa mercadolivre.com.br. Nenhum filtro previamente aplicado.

**Passos para reproduzir:**

1. Acessar `https://www.mercadolivre.com.br`
2. Clicar na barra de busca
3. Digitar `abc123` e pressionar **Enter**
4. Observar a página de resultados carregada

**Resultado Esperado:**  
O sistema deve exibir uma mensagem informando que nenhum produto foi encontrado para o termo buscado (ex: *"Nenhum resultado para 'abc123'. Verifique a ortografia ou tente outro termo."*). Nenhum produto deve ser listado.

**Resultado Obtido:**  
O sistema exibiu **+9.999 resultados sem nenhuma relação com o termo buscado**. Entre os itens retornados: *Diário de um Banana 15 - Vai Fundo* (livro infantil), *Botão Posição Comando de Ar Condicionado Celta 2001 a 2006* (peça automotiva) e *Tênis Feminino Original Academia Casual Esportivo Fila* (calçado). O sistema também capitalizou automaticamente o termo para "Abc123" na interface, sugerindo algum tratamento de input, porém sem impacto no comportamento incorreto. Em 01/11/2026 o problema se repetiu, com retrovisores de carro e uma pasta modeladora de sobrancelhas entre os resultados.

**Evidências:**  
[Print 6](evidencias/print-06.png): tela completa da página de resultados com o termo `abc123` e os produtos irrelevantes exibidos. Também reproduzido logado, em [Print 7](evidencias/print-07.png) (2.548 resultados).

**Observações / Notas adicionais:**  
O comportamento pode estar relacionado a uma estratégia de negócio do Mercado Livre de nunca exibir uma tela vazia ao usuário (sempre mostrar algo para manter engajamento). Do ponto de vista de UX e qualidade, porém, isso é enganoso, já que o usuário não recebe feedback claro de que o termo não gerou resultados válidos. O site já tem a tela correta, "Não encontramos resultados para a sua busca" (CT-ML-010), mas ela só aparece com termos que contêm caracteres especiais. Termos alfanuméricos sem sentido (`abc123`, `abcdef123456` e `gdfrt49023`) retornam resultados.

---

### BUG-ML-002

**ID do Bug:** BUG-ML-002  
**Data:** 01/11/2026  
**Reportado por:** Thiago Alonso  
**Severidade:** ⬜ Crítico &nbsp; ⬜ Alto &nbsp; ✅ **Médio** &nbsp; ⬜ Baixo  
**Prioridade:** ⬜ Urgente &nbsp; ⬜ Alta &nbsp; ✅ **Média** &nbsp; ⬜ Baixa

| Campo | Descrição |
|---|---|
| **Título** | Ordenar a busca "notebook" por "Menor preço" lista itens sem relação com notebooks |
| **Funcionalidade afetada** | Ordenação de resultados de busca |
| **Caso de teste relacionado** | CT-ML-005 |
| **Ambiente** | Browser: Brave \| SO: _______ \| Resolução: _______ |
| **URL** | `https://lista.mercadolivre.com.br/informatica/portateis-acessorios/notebooks/notebook_OrderId_PRICE_NoIndex_True?sb=all_mercadolibre` |

**Pré-condição:**  
Usuário não logado acessa mercadolivre.com.br. Nenhum filtro aplicado.

**Passos para reproduzir:**

1. Acessar `https://www.mercadolivre.com.br`
2. Buscar `notebook`
3. No seletor "Ordenar por", escolher "Menor preço"
4. Observar os primeiros resultados

**Resultado Esperado:**  
Produtos relacionados a notebooks (computadores) em ordem crescente de preço.

**Resultado Obtido:**  
A ordem crescente de preço funciona, mas os primeiros resultados não têm relação com a busca: luva de couro (R$ 33,30), bloco Rhodia (R$ 34,90), flanela de limpeza para notebook (R$ 51,79 e R$ 53,49), caderno Rhodia (R$ 54,90), bloco de anotações (R$ 57,90), prancheta subaquática (R$ 66,44) e furador de papel (R$ 69,76).

**Evidências:**  
[Print 4](evidencias/print-04.png). Para comparação, [Print 5](evidencias/print-05.png) mostra a ordenação funcionando com filtros.

**Observações / Notas adicionais:**  
"Notebook" também significa caderno em português, o que explica parte dos itens de papelaria. Luva, prancheta subaquática e furador de papel, porém, não têm relação com o termo. O problema aparece na busca ampla, sem filtros. Com os filtros Lenovo e Core i7, a ordenação por "Menor preço" retornou 658 resultados, todos notebooks, em ordem crescente (R$ 1.019, R$ 1.099, R$ 1.389 e R$ 1.549). Na ordenação por "Maior preço" os resultados são notebooks, mas com preços irreais (BUG-ML-003). A URL do print 4 indica que o filtro M4 foi aplicado e depois removido antes da ordenação, então falta confirmar se o problema aparece buscando `notebook` e ordenando direto, sem mexer em filtros.

---

### BUG-ML-003

**ID do Bug:** BUG-ML-003  
**Data:** 01/11/2026  
**Reportado por:** Thiago Alonso  
**Severidade:** ⬜ Crítico &nbsp; ⬜ Alto &nbsp; ⬜ Médio &nbsp; ✅ **Baixo**  
**Prioridade:** ⬜ Urgente &nbsp; ⬜ Alta &nbsp; ⬜ Média &nbsp; ✅ **Baixa**

| Campo | Descrição |
|---|---|
| **Título** | Ordenar a busca "notebook" por "Maior preço" lista anúncios com preços irreais no topo |
| **Funcionalidade afetada** | Ordenação de resultados e qualidade dos anúncios |
| **Caso de teste relacionado** | CT-ML-006 |
| **Ambiente** | Browser: Brave \| SO: _______ \| Resolução: _______ |
| **URL** | _(colar a URL da página ordenada)_ |

**Pré-condição:**  
Usuário não logado acessa mercadolivre.com.br. Nenhum filtro aplicado.

**Passos para reproduzir:**

1. Acessar `https://www.mercadolivre.com.br`
2. Buscar `notebook`
3. No seletor "Ordenar por", escolher "Maior preço"
4. Observar os primeiros resultados

**Resultado Esperado:**  
Notebooks em ordem decrescente de preço, com valores compatíveis com o mercado. Anúncios com preço absurdo deveriam ser sinalizados ou barrados antes de chegar ao topo da listagem.

**Resultado Obtido:**  
A ordem decrescente funciona, mas as primeiras posições têm preços irreais: dois anúncios "Notebook" a R$ 20.000.000, Lenovo Ideapad Celeron a R$ 2.300.000, Samsung Book i5 a R$ 1.600.000, Samsung Windows a R$ 1.500.000, ASUS E510 com 4 GB a R$ 999.999 e Netbook Sony Vaio a R$ 888.888. A ordenação deixa de servir para quem quer ver os notebooks mais caros de verdade.

**Evidências:**  
[Print 8](evidencias/print-08.png). Para comparação, [Print 9](evidencias/print-09.png) mostra a ordenação coerente com filtros.

**Observações / Notas adicionais:**  
Os valores R$ 999.999 e R$ 888.888 parecem preços de preenchimento, mas isso não foi confirmado. Pode ser erro de cadastro do vendedor ou falha de moderação. A ordenação em si está correta.

---

### BUG-ML-004

**ID do Bug:** BUG-ML-004  
**Data:** 01/11/2026  
**Reportado por:** Thiago Alonso  
**Severidade:** ⬜ Crítico &nbsp; ⬜ Alto &nbsp; ⬜ Médio &nbsp; ✅ **Baixo**  
**Prioridade:** ⬜ Urgente &nbsp; ⬜ Alta &nbsp; ⬜ Média &nbsp; ✅ **Baixa**

| Campo | Descrição |
|---|---|
| **Título** | Banner patrocinado não respeita os filtros de marca e condição aplicados |
| **Funcionalidade afetada** | Filtros e anúncios patrocinados |
| **Caso de teste relacionado** | CT-ML-007 |
| **Ambiente** | Browser: Brave \| SO: _______ \| Resolução: _______ |
| **URL** | _(colar a URL da página filtrada)_ |

**Pré-condição:**  
Usuário não logado acessa mercadolivre.com.br.

**Passos para reproduzir:**

1. Acessar `https://www.mercadolivre.com.br`
2. Buscar `notebook`
3. Aplicar os filtros Dell e Core 2 Duo
4. Observar o banner patrocinado no topo da lista

**Resultado Esperado:**  
O banner deveria ser coerente com os filtros aplicados, ou o comportamento de anúncios deveria estar claro para o usuário.

**Resultado Obtido:**  
Os resultados ficam restritos a notebooks Dell com Core 2 Duo (37 resultados), mas o banner "Ad" mostra a Positivo. Com os filtros Usado, Apple e M4 (18 resultados), o banner mostra notebooks Lenovo Ideapad Slim 3 de R$ 3.959, R$ 4.999 e R$ 6.029.

**Evidências:**  
[Print 3](evidencias/print-03.png) e [Print 9](evidencias/print-09.png).

**Observações / Notas adicionais:**  
O banner é identificado como anúncio ("Ad"), então pode ser regra de negócio do Mercado Livre. Fica registrado pela inconsistência percebida por quem aplica filtros.

---

### BUG-ML-005

**ID do Bug:** BUG-ML-005  
**Data:** 01/11/2026  
**Reportado por:** Thiago Alonso  
**Severidade:** ⬜ Crítico &nbsp; ✅ **Alto** &nbsp; ⬜ Médio &nbsp; ⬜ Baixo  
**Prioridade:** ⬜ Urgente &nbsp; ⬜ Alta &nbsp; ✅ **Média** &nbsp; ⬜ Baixa

| Campo | Descrição |
|---|---|
| **Título** | Busca contendo o caractere `&` gera página de erro que persiste mesmo ao reabrir o site |
| **Funcionalidade afetada** | Tratamento da busca e navegação |
| **Caso de teste relacionado** | CT-ML-012 |
| **Ambiente** | Browser: Brave \| SO: _______ \| Resolução: _______ |
| **URL** | `https://lista.mercadolivre.com.br/%26%26%26` (reprodução mínima) |

**Pré-condição:**  
Usuário não logado, sem dados de navegação de testes anteriores com erro.

**Passos para reproduzir:**

1. Acessar `https://www.mercadolivre.com.br`
2. Digitar `&&&` na busca e pressionar **Enter** (o erro também ocorreu com `teste&&&` e com `ipaufbdghnvaadiouvbnadv345353**&&&@@@"""'+++`)
3. Clicar várias vezes no botão voltar do navegador
4. Clicar no logo do Mercado Livre
5. Na tela de países, clicar em Brasil
6. Fechar o site e acessá-lo de novo pelo Google

**Resultado Esperado:**  
Mensagem de "sem resultados" em português, navegação normal pelo botão voltar e pelo logo, e site funcionando ao reabrir.

**Resultado Obtido:**  
Aparece uma página de erro. O botão voltar não sai dela, e o logo leva à tela de escolha de países (`mercadolibre.com`). Argentina e Chile abrem normalmente, mas Brasil volta para a página de erro. Ao entrar de novo pelo Google, o erro continua. O site só voltou ao normal depois de limpar os dados de navegação.

**Evidências:**  
Prints 13 a 18, print 24 e duas gravações de tela: uma tentando voltar com o botão do navegador e outra tentando voltar ao Mercado Livre Brasil (nomes dos arquivos a definir).

**Observações / Notas adicionais:**  
O CT-ML-012 isolou a causa: `&&&` sozinho e `teste&&&` geram o erro, enquanto `teste"""`, `teste+++`, `teste'` e sinais de `+` isolados não geram (prints 18 a 23). Ainda falta confirmar se `&&&` também deixa o erro persistente e se um único `&` basta. Como só o domínio do Brasil continua com erro, o estado ruim pode estar salvo no navegador para `mercadolivre.com.br` (cookie ou armazenamento local). Isso é hipótese e não foi confirmado. Também não foi testado logado.

---

### BUG-ML-006

**ID do Bug:** BUG-ML-006  
**Data:** 01/11/2026  
**Reportado por:** Thiago Alonso  
**Severidade:** ⬜ Crítico &nbsp; ⬜ Alto &nbsp; ⬜ Médio &nbsp; ✅ **Baixo**  
**Prioridade:** ⬜ Urgente &nbsp; ⬜ Alta &nbsp; ⬜ Média &nbsp; ✅ **Baixa**

| Campo | Descrição |
|---|---|
| **Título** | Página de erro do site brasileiro é exibida em espanhol e o logo leva ao seletor de países |
| **Funcionalidade afetada** | Páginas de erro e localização |
| **Caso de teste relacionado** | CT-ML-012 |
| **Ambiente** | Browser: Brave \| SO: _______ \| Resolução: _______ |
| **URL** | `https://lista.mercadolivre.com.br/ipaufbdghnvaadiouvbnadv345353**%26%26%26%40%40%40%22%22%22'%2B%2B%2B` |

**Passos para reproduzir:**

1. Reproduzir o erro do BUG-ML-005
2. Ler o texto da página de erro
3. Clicar no logo do Mercado Livre

**Resultado Esperado:**  
Mensagem em português e logo levando à home do Brasil (`mercadolivre.com.br`).

**Resultado Obtido:**  
A página mostra "Hubo un error accediendo a esta pagina..." e o link "Ir a la página principal", em espanhol. O logo leva a `mercadolibre.com`, a tela de escolha de países.

**Evidências:**  
[Print 13](evidencias/print-13.png) e [Print 14](evidencias/print-14.png).

**Observações / Notas adicionais:**  
Parece uma página de erro genérica, sem tradução para cada país.

---

## 🗂️ Índice de Evidências

| Print | Descrição | Casos | Arquivo |
|---|---|---|---|
| 1 | Pesquisa por `notebook`, com sugestões | CT-ML-001 | [print-01.png](evidencias/print-01.png) |
| 2 | Resultado da busca por `notebook` (+9.999) | CT-ML-001 | [print-02.png](evidencias/print-02.png) |
| 3 | Filtros Usado, Apple e M4 (18 resultados) | CT-ML-002, CT-ML-007 | [print-03.png](evidencias/print-03.png) |
| 4 | "Menor preço" na busca ampla | CT-ML-005 | [print-04.png](evidencias/print-04.png) |
| 5 | "Menor preço" com Lenovo e Core i7 (658 resultados) | CT-ML-002, CT-ML-004, CT-ML-007 | [print-05.png](evidencias/print-05.png) |
| 6 | `abc123` deslogado | CT-ML-008, CT-ML-009 | [print-06.png](evidencias/print-06.png) |
| 7 | `abc123` logado (2.548 resultados) | CT-ML-009 | [print-07.png](evidencias/print-07.png) |
| 8 | "Maior preço" na busca ampla | CT-ML-006 | [print-08.png](evidencias/print-08.png) |
| 9 | "Maior preço" com Dell e Core 2 Duo (37 resultados) | CT-ML-002, CT-ML-004, CT-ML-007 | [print-09.png](evidencias/print-09.png) |
| 10 | `abcdef123456` deslogado (39 resultados) | CT-ML-008 | [print-10.png](evidencias/print-10.png) |
| 11 | `gdfrt49023` deslogado (42 resultados) | CT-ML-008, CT-ML-009 | [print-11.png](evidencias/print-11.png) |
| 12 | `gdfrt49023` logado (50 resultados) | CT-ML-009 | [print-12.png](evidencias/print-12.png) |
| 13 | Erro com texto longo e caracteres especiais | CT-ML-012 | [print-13.png](evidencias/print-13.png) |
| 14 | Tela de escolha de países após clicar no logo | CT-ML-012 | [print-14.png](evidencias/print-14.png) |
| 15 | Home da Argentina | CT-ML-012 | [print-15.png](evidencias/print-15.png) |
| 16 | Home do Chile | CT-ML-012 | [print-16.png](evidencias/print-16.png) |
| 17 | Caracteres especiais com a mensagem correta de "sem resultados" | CT-ML-010 | [print-17.png](evidencias/print-17.png) |
| 18 | `teste&&&` (erro) | CT-ML-012 | [print-18.png](evidencias/print-18.png) |
| 19 | `teste"""` (1.897 resultados) | CT-ML-011 | [print-19.png](evidencias/print-19.png) |
| 20 | `teste+++` (1.897 resultados) | CT-ML-011 | [print-20.png](evidencias/print-20.png) |
| 21 | `teste'` digitado | CT-ML-011 | [print-21.png](evidencias/print-21.png) |
| 22 | Aspa simples removida ao pressionar Enter | CT-ML-011 | [print-22.png](evidencias/print-22.png) |
| 23 | Somente sinais de `+` | CT-ML-010 | [print-23.png](evidencias/print-23.png) |
| 24 | Somente `&&&` (erro) | CT-ML-012 | [print-24.png](evidencias/print-24.png) |

---

## 📝 Pendências

1. CT-ML-003: executar o filtro de preço e anexar o print.
2. CT-ML-012: testar um único `&`, `h&m` e `black & decker`, e a persistência do erro com `&&&`.
3. BUG-ML-002: confirmar se reproduz sem aplicar e remover filtros antes.
4. BUG-ML-003 e BUG-ML-004: colar as URLs das páginas dos prints 8 e 9.
5. Dar nome aos arquivos das duas gravações de tela.
6. Completar a versão do Brave, o sistema operacional e a resolução.
7. Renomear o arquivo do print 9 para incluir o número.
