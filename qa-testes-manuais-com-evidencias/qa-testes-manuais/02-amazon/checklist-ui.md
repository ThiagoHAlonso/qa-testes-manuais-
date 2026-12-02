[Voltar ao índice do repositório](../README.md)

# Exercício 02: Amazon (checklist de interface)
**Site:** amazon.com.br  
**Objetivo:** Validar elementos visuais e consistência da página inicial  
**Testador:** Thiago Alonso  
**Data de execução:** 23/11/2026 e 30/11/2026  
**Ambiente:** Brave 1.100.58 (Chromium 158.0.8127.42, 64 bits) | SO Windows | Resolução 1920 x 1080 | Zoom 100% | Usuário deslogado

---

## Como usar

1. Abra `https://www.amazon.com.br` com zoom em 100% e sem estar logado.
2. Percorra os itens em ordem e troque o ⬜ pelo status: ✅ OK, ❌ inconsistência ou ➖ não se aplica.
3. Tire print de cada item ❌ e um print geral de cada seção (por exemplo, `UI-23_banner-principal.png`).
4. Passe cada ❌ para o relatório de inconsistências no fim do documento.

## Cuidados antes de começar

- **Brave Shields:** o bloqueador do Brave pode esconder anúncios e banners. Se um banner não carregar, desligue o Shields só para esse site e teste de novo antes de registrar.
- **Contraste:** no DevTools (botão direito e Inspecionar), clique na cor do texto no painel Styles e veja a razão de contraste. O mínimo é 4,5:1 para texto normal e 3:1 para texto grande e ícones (WCAG, nível AA).
- **Alinhamento e espaçamento:** no DevTools, passe o mouse sobre o elemento para ver margens e padding. Compare elementos repetidos, como os cards de uma mesma linha.
- **Campanhas mudam:** os banners trocam com o tempo, então anote a data e o nome da campanha no print.

---

## 2.1 Barra de busca, menu e botão de login

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| UI-01 | Logo da Amazon | Visível no canto superior esquerdo, nítido, e leva à página inicial ao clicar | ✅ | Print 2, Print 5 | Logo com 159,63 x 50 px, margem de 1 px e padding de 1, 8, 0 e 6 px. O link é acessível pelo teclado e tem o nome Amazon.com.br. |
| UI-02 | Seletor de departamento ("Todos") | Abre a lista ao clicar, e o rótulo muda ao escolher um departamento | ✅ | Print 2, Print 9 | A lista abre com Todos os departamentos selecionado e mostra os demais (Black Friday, Alexa Skills, Alimentos e Bebidas e outros). O seletor ganha contorno laranja ao receber o foco. |
| UI-03 | Campo de busca | Fica destacado ao receber foco, e o texto digitado é legível | ✅ | Print 2 |  |
| UI-04 | Botão de lupa | Visível, clicável e com o mesmo efeito do Enter | ✅ | Print 2 |  |
| UI-05 | Sugestões de autocomplete | Lista alinhada à barra, sem cortes, e fecha ao clicar fora ou apertar Esc | ✅ |  |  |
| UI-06 | Menu secundário (Black da Amazon, Prime, Livros e demais links) | Todos os links visíveis, sem quebra de linha ou corte, com estado de hover, e cada um leva à página certa | ✅ | Print 2, Print 3 | O botão Todos abre um painel lateral com Destaques, Conteúdo digital e Comprar por categoria. O print 3 mostra uma barra de rolagem horizontal na base do painel, a confirmar. |
| UI-07 | Botão de login ("Olá, faça seu login") | Visível no canto superior direito, com texto legível, e o clique leva à tela de login | ✅ | Print 1, Print 2 | O clique leva à tela Faça login ou crie uma conta. |
| UI-08 | Carrinho | Ícone e contador visíveis, e o clique abre o carrinho | ✅ | Print 2 |  |
| UI-09 | Devoluções e Pedidos | Link visível e funcional, abrindo a página esperada (login, quando deslogado) | ✅ | Print 2 |  |
| UI-10 | Localização ("Atualizar CEP") | Visível no cabeçalho, e o clique abre o campo para informar o CEP | ✅ | Print 2 |  |

---

## 2.2 Alinhamentos, espaçamentos e contraste

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| UI-11 | Alinhamento do cabeçalho | Logo, localização, busca, conta e carrinho alinhados na mesma faixa, sem itens fora de eixo | ✅ | Print 2 |  |
| UI-12 | Espaçamento do menu secundário | Distância uniforme entre os links | ✅ | Print 2 |  |
| UI-13 | Margens laterais | O conteúdo da página respeita as mesmas margens do cabeçalho | ✅ | Print 2 |  |
| UI-14 | Cards de ofertas | Cards da mesma linha com o mesmo tamanho e o mesmo espaçamento entre eles | ✅ | Print 2 |  |
| UI-15 | Títulos de seção | Alinhados com o primeiro card da seção (por exemplo, "Ofertas antecipadas") | ✅ | Print 2 |  |
| UI-16 | Contraste do cabeçalho | Texto claro sobre fundo escuro com razão de pelo menos 4,5:1 | ❌ | Print 2, Print 6, Print 7 | Texto branco sobre o laranja da campanha, com razão de contraste de cerca de 3:1 (o balão do DevTools mostra 3, com alerta). Medidos: Olá, faça seu login (12 px) e Contas e Listas (14 px). O mínimo é 4,5:1. Provável tema da campanha Black dos Sonhos, já que em 06/11 o cabeçalho era azul escuro. |
| UI-17 | Contraste do menu secundário | Links legíveis, com razão de pelo menos 4,5:1 | ✅ | Print 2 | Texto escuro sobre laranja claro. |
| UI-18 | Contraste sobre banners | Títulos e cupons legíveis sobre a imagem de fundo | ✅ | Print 2 | Texto branco sobre o banner laranja da Alexa+, avaliado a olho. Os títulos são grandes e legíveis. |
| UI-19 | Texto pequeno | Textos miúdos (condições de campanha, rótulos) legíveis e com contraste suficiente | ✅ |  |  |
| UI-20 | Cortes e sobreposições | Nenhum texto cortado nem sobreposto a outros elementos | ✅ |  |  |
| UI-21 | Tipografia | Família e tamanhos consistentes entre títulos e textos do mesmo nível | ✅ |  |  |
| UI-22 | Botões de ação | Rótulos legíveis e contraste adequado (por exemplo, a lupa e os botões dos cards) | ✅ | Print 1, Print 2 |  |

---

## 2.3 Banners e carrosséis

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| UI-23 | Banner principal | Carrega por inteiro, nítido, sem espaço em branco nem imagem quebrada | ✅ | Print 2 |  |
| UI-24 | Navegação do carrossel principal | Setas e indicadores funcionam, e a troca de slide é fluida | ✅ | Print 2 |  |
| UI-25 | Controles de vídeo do banner | Reiniciar e silenciar respondem ao clique | ✅ | Print 2 | Controles de reiniciar e silenciar visíveis no primeiro banner. |
| UI-26 | Imagens dos cards | Todas carregam, sem imagem quebrada nem texto alternativo à mostra | ✅ | Print 2 |  |
| UI-27 | Faixa de categorias ("Ofertas antecipadas") | Rola com as setas e mostra todos os itens | ✅ | Print 2 |  |
| UI-28 | Carrosséis de produtos | Rolam com as setas, sem cards cortados de forma estranha | ✅ |  |  |
| UI-29 | Clique no banner | Leva a uma página coerente com o anúncio | ✅ |  |  |
| UI-30 | Estabilidade do layout | O conteúdo não "pula" quando as imagens terminam de carregar | ✅ |  |  |
| UI-31 | Texto nos banners | Nada cortado nas bordas, em nenhum slide | ✅ | Print 2 |  |

---

## 2.4 Dropdown "Contas e Listas"

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| UI-32 | Abertura | Abre ao passar o mouse sobre "Contas e Listas" | ✅ | Print 8 | Abre ao passar o mouse sobre o item. |
| UI-33 | Fechamento | Fecha ao tirar o mouse, sem ficar preso | ✅ |  |  |
| UI-34 | Posição | Aparece alinhado ao item e não é cortado pelas bordas da janela | ✅ | Print 8 | Aparece logo abaixo do item e dentro da janela, sobre o conteúdo da página. |
| UI-35 | Conteúdo | Mostra a opção de login, o link para criar conta e os links de conta e listas | ✅ | Print 8 | Botão Faça seu login, link Comece aqui para clientes novos e duas colunas, Suas listas e Sua conta. |
| UI-36 | Links do dropdown | Pelo menos três links abrem a página certa | ✅ |  |  |
| UI-37 | Legibilidade | Texto legível e com contraste adequado | ✅ | Print 8 | Texto escuro sobre fundo branco, legível. |
| UI-38 | Trajeto do mouse | Ao mover o mouse na diagonal, do item até o dropdown, ele não fecha no meio do caminho | ✅ |  |  |

---

## Extras opcionais

Para abrir o modo de dispositivo no DevTools, use F12 e depois Ctrl+Shift+M.

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| EX-01 | Tela de 1366 x 768 | Cabeçalho e menu sem quebra de layout | ⬜ | | |
| EX-02 | Tablet (768 px de largura) | Layout se adapta, sem sobreposição nem rolagem horizontal | ⬜ | | |
| EX-03 | Celular (375 px de largura) | Menu vira ícone e a busca continua utilizável | ⬜ | | |
| EX-04 | Navegação por teclado | A tecla Tab percorre os itens na mesma ordem em que aparecem na tela | ⬜ | | |
| EX-05 | Foco visível | O elemento que recebe o foco fica destacado | ⬜ | | |
| EX-06 | Zoom em 200% | Conteúdo continua legível e utilizável, sem sobreposição | ✅ | Print 4 | Resultados de celular com zoom em 200%: o layout fica compacto, com botão de filtros e Classificar por no topo. A seta do carrossel patrocinado cobre parte da avaliação do segundo card e o preço dele fica cortado na borda, o que parece normal em carrossel. |

---

## 📋 Relatório de Inconsistências

Escala de severidade: **Baixa** é estético e não atrapalha o uso. **Média** prejudica a leitura ou o uso, mas tem contorno. **Alta** impede o uso da função.

| ID | Item | Local | Descrição | Esperado | Obtido | Severidade | Print |
|---|---|---|---|---|---|---|---|
| INC-01 | UI-16 | Cabeçalho | Texto branco sobre o fundo laranja do tema da campanha Black dos Sonhos | Razão de contraste de pelo menos 4,5:1 | Cerca de 3:1, com alerta do DevTools, em "Olá, faça seu login" (12 px) e "Contas e Listas" (14 px) | Média | Print 6 e Print 7 |
| INC-02 | | | | | | | |
| INC-03 | | | | | | | |

Uma inconsistência confirmada: INC-01. Os textos "Devoluções e Pedidos", "Carrinho" e "Atualizar CEP" têm a mesma cor de texto e de fundo, então a razão deve ser parecida, mas não foram medidos.

**Item a confirmar:**

1. UI-06: o painel do menu Todos mostra uma barra de rolagem horizontal na base (print 3). Abrir de novo com a janela maximizada para ver se continua.

---

## ✅ Resumo da Execução

| Seção | Itens | OK | Inconsistências | Não se aplica |
|---|---|---|---|---|
| 2.1 Busca, menu e login | 10 | 10 | 0 | 0 |
| 2.2 Alinhamento, espaçamento e contraste | 12 | 11 | 1 | 0 |
| 2.3 Banners e carrosséis | 9 | 9 | 0 | 0 |
| 2.4 Dropdown "Contas e Listas" | 7 | 7 | 0 | 0 |
| Extras opcionais | 6 | 1 | 0 | 0 |

Inconsistência encontrada: UI-16, contraste do cabeçalho. O UI-18 foi avaliado a olho. Os extras EX-01 a EX-05 não foram executados.

---

## 🗂️ Índice de Evidências

| Print | Descrição | Itens | Arquivo |
|---|---|---|---|
| 1 | Tela de login aberta pelo botão "Olá, faça seu login" | UI-07, UI-22 | [print-01.png](evidencias/ui/print-01.png) |
| 2 | Cabeçalho, banners e faixa de ofertas da página inicial | Seções 2.1, 2.2 e 2.3 | [print-02.png](evidencias/ui/print-02.png) |
| 3 | Menu lateral aberto pelo botão "Todos" | UI-06 | [print-03.png](evidencias/ui/print-03.png) |
| 4 | Resultados de "celular" com zoom em 200% | EX-06 | [print-04.png](evidencias/ui/print-04.png) |
| 5 | Inspeção do logo no DevTools, com dimensões e dados de acessibilidade | UI-01 | [print-05.png](evidencias/ui/print-05.png) |
| 6 | Inspeção do texto "Olá, faça seu login", com contraste de cerca de 3:1 | UI-16 | [print-06.png](evidencias/ui/print-06.png) |
| 7 | Inspeção do texto "Contas e Listas", com contraste de cerca de 3:1 | UI-16 | [print-07.png](evidencias/ui/print-07.png) |
| 8 | Dropdown "Contas e Listas" aberto | UI-32, UI-34, UI-35, UI-37 | [print-08.png](evidencias/ui/print-08.png) |
| 9 | Lista do seletor de departamento "Todos" aberta | UI-02 | [print-09.png](evidencias/ui/print-09.png) |

---

## 📝 Pendências

1. Confirmar se a barra de rolagem horizontal do menu Todos continua com a janela maximizada.
2. Opcional: medir também "Devoluções e Pedidos", "Carrinho" e "Atualizar CEP", que têm a mesma cor de texto e de fundo.
3. Extras EX-01 a EX-05, se quiser executar.
