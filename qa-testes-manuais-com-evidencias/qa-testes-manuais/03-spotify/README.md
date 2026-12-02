[Voltar ao índice do repositório](../README.md)

# Exercício 03: Spotify Web (checklist de interface)
**Site:** open.spotify.com
**Objetivo:** Validar elementos visuais e consistência da página inicial
**Testador:** Thiago Alonso
**Data de execução:** 30/11/2026
**Ambiente:** Brave 1.100.58 (Chromium 158.0.8127.42, 64 bits) | SO Windows | Resolução 1920 x 1080 | Zoom 100% | Usuário deslogado

---

## Como usar

1. Abra `https://open.spotify.com` com zoom em 100% e sem estar logado.
2. Percorra os itens em ordem e troque o ⬜ pelo status: ✅ OK, ❌ inconsistência ou ➖ não se aplica.
3. Tire print de cada item ❌ e um print geral de cada seção (por exemplo, `UI-23_banner-principal.png`).
4. Passe cada ❌ para o relatório de inconsistências no fim do documento.

## Cuidados antes de começar

- **Brave Shields:** o bloqueador do Brave pode esconder banners e embeds. Se algo não carregar, desligue o Shields só para esse site e teste de novo antes de registrar.
- **Contraste:** no DevTools (botão direito e Inspecionar), clique na cor do texto no painel Styles e veja a razão de contraste. O mínimo é 4,5:1 para texto normal e 3:1 para texto grande e ícones (WCAG, nível AA). O tema escuro padrão do Spotify facilita, mas vale medir textos sobre capas de álbum e banners coloridos.
- **Alinhamento e espaçamento:** no DevTools, passe o mouse sobre o elemento para ver margens e padding. Compare elementos repetidos, como os cards de uma mesma fileira.
- **Conteúdo muda:** as playlists em destaque e os banners da home mudam com frequência, então anote a data e o nome do que aparecer no print.
- **Sem login:** boa parte do player (tocar música completa, salvar, seguir) pode pedir login ou assinatura. Quando isso acontecer, registre como ➖ (não se aplica) e anote o motivo, em vez de ❌.

---

## 2.1 Barra de busca, navegação e botão de login

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| UI-01 | Logo do Spotify | Visível no canto superior esquerdo, nítido, e leva à página inicial ao clicar | ✅ | Print 1 | Clique no logo volta para a página inicial. |
| UI-02 | Ícones de navegação (Início, Procurar) | Visíveis na barra lateral, com estado ativo destacado na página atual | ✅ | | |
| UI-03 | Campo de busca | Fica destacado ao receber foco, e o texto digitado é legível | ✅ | Print 2 | O campo fica em destaque ao ser clicado. |
| UI-04 | Ícone de lupa / botão de busca | Visível, clicável e com o mesmo efeito do Enter | ✅ | | |
| UI-05 | Sugestões de autocomplete | Lista alinhada ao campo, sem cortes, e fecha ao clicar fora ou apertar Esc | ➖ | Print 2 | O site não usa uma lista de sugestões em dropdown. Ao digitar (por exemplo, a primeira letra), a própria página de busca já é atualizada em tempo real com os resultados relacionados, em vez de abrir uma lista flutuante sobre o campo. |
| UI-06 | Barra lateral (Início, Procurar, Sua Biblioteca) | Todos os itens visíveis, sem quebra de layout, com estado de hover, e cada um leva à página certa | ✅ | Print 4 | Barra lateral visível e sem quebra de layout. |
| UI-07 | Botões "Cadastre-se" e "Entrar" | Visíveis no canto superior direito, com texto legível, e o clique leva à tela correspondente | ✅ | Print 6, Print 7 | "Entrar" leva à tela de login ("Olá de novo") e "Inscrever-se" leva à tela de cadastro ("Se inscreva e comece a curtir"). |
| UI-08 | Botão "Instalar app" | Visível no cabeçalho (quando aplicável), e o clique abre a opção de instalação ou redireciona corretamente | ✅ | Print 8, Print 9, Print 10 | Leva à página de download. Os dois caminhos (baixar direto pelo Spotify e baixar pela Microsoft Store) abrem o diálogo de salvar arquivo corretamente, mas com nomes de arquivo diferentes entre si (SpotifySetup vs. "Spotify - Music and Podcasts Installer"), a confirmar se é esperado. |
| UI-09 | Sua Biblioteca | Link/ícone visível e funcional, abrindo a página esperada (login, quando deslogado) | ➖ | Print 5 | Qualquer interação com a barra lateral (por exemplo, "Criar playlist") exige login antes de prosseguir. |
| UI-10 | Botões de navegação (voltar/avançar) | Visíveis próximos ao logo, habilitados/desabilitados conforme o histórico de navegação | ✅ | | |

---

## 2.2 Alinhamentos, espaçamentos e contraste

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| UI-11 | Alinhamento do cabeçalho | Logo, busca, navegação e botões de conta alinhados na mesma faixa, sem itens fora de eixo | ✅ | | |
| UI-12 | Espaçamento da barra lateral | Distância uniforme entre os itens de navegação | ✅ | | |
| UI-13 | Margens laterais | O conteúdo principal respeita margens consistentes em relação à barra lateral e ao cabeçalho | ✅ | | |
| UI-14 | Cards de playlists/álbuns | Cards da mesma fileira com o mesmo tamanho e o mesmo espaçamento entre eles | ✅ | | |
| UI-15 | Títulos de seção | Alinhados com o primeiro card da seção (por exemplo, "Destaques para você") | ✅ | | |
| UI-16 | Contraste de texto sobre capas | Títulos e legendas legíveis sobre as capas de álbum/playlist, com razão de pelo menos 4,5:1 | ✅ | | |
| UI-17 | Contraste da barra lateral | Itens de navegação legíveis sobre o fundo escuro, com razão de pelo menos 4,5:1 | ✅ | | |
| UI-18 | Contraste sobre banners promocionais | Títulos e textos legíveis sobre a imagem de fundo do banner | ✅ | | |
| UI-19 | Texto pequeno | Textos miúdos (nome de artista, duração, "Episódio" etc.) legíveis e com contraste suficiente | ✅ | | |
| UI-20 | Cortes e sobreposições | Nenhum texto cortado nem sobreposto a outros elementos | ✅ | | |
| UI-21 | Tipografia | Família e tamanhos consistentes entre títulos e textos do mesmo nível | ✅ | | |
| UI-22 | Botões de ação (play, seguir) | Rótulos/ícones legíveis e contraste adequado, com estado de hover visível | ✅ | | |

---

## 2.3 Banners e carrosséis

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| UI-23 | Banner/destaque principal | Carrega por inteiro, nítido, sem espaço em branco nem imagem quebrada | ✅ | | |
| UI-24 | Navegação do carrossel principal | Setas funcionam, e a troca de conteúdo é fluida | ✅ | | |
| UI-25 | Botão de play ao passar o mouse | Aparece sobre o card ao passar o mouse e inicia a reprodução ao clicar | ✅ | | |
| UI-26 | Imagens dos cards (capas) | Todas carregam, sem imagem quebrada nem espaço vazio no lugar da capa | ✅ | | |
| UI-27 | Fileiras de recomendação (ex.: "Feito para você") | Rolam com as setas e mostram todos os itens | ✅ | | |
| UI-28 | Carrosséis de artistas/podcasts | Rolam com as setas, sem cards cortados de forma estranha | ✅ | | |
| UI-29 | Clique no card | Leva à página correta do álbum/playlist/artista anunciado | ➖ | Print 3 | Ao clicar em qualquer resultado da busca estando deslogado, aparece um modal forçando cadastro/login, em vez de abrir o conteúdo. É impossível consumir qualquer conteúdo sem estar logado. |
| UI-30 | Estabilidade do layout | O conteúdo não "pula" quando as capas terminam de carregar | ✅ | | |
| UI-31 | Texto nos cards | Nada cortado nas bordas (nome da playlist, descrição) | ✅ | | |

---

## 2.4 Dropdown / menu de conta e player

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| UI-32 | Abertura do menu de conta | Abre ao clicar no ícone/botão de conta (ou "Entrar") | ✅ | | |
| UI-33 | Fechamento | Fecha ao clicar fora, sem ficar preso na tela | ✅ | | |
| UI-34 | Posição | Aparece alinhado ao item e não é cortado pelas bordas da janela | ✅ | | |
| UI-35 | Conteúdo do menu | Mostra as opções esperadas (login, criar conta, configurações, quando aplicável) | ✅ | | |
| UI-36 | Links do menu | Pelo menos três links/opções abrem a página ou ação certa | ✅ | | |
| UI-37 | Legibilidade | Texto legível e com contraste adequado sobre o fundo do menu | ✅ | | |
| UI-38 | Barra do player (rodapé) | Fica fixa na parte inferior, com controles (play, próxima, volume) visíveis e alinhados | ✅ | | |

---

## Extras opcionais

Para abrir o modo de dispositivo no DevTools, use F12 e depois Ctrl+Shift+M.

| ID | Item | Resultado esperado | Status | Print | Observação |
|---|---|---|---|---|---|
| EX-01 | Tela de 1366 x 768 | Cabeçalho, barra lateral e player sem quebra de layout | ⬜ | | |
| EX-02 | Tablet (768 px de largura) | Layout se adapta (barra lateral pode recolher), sem sobreposição nem rolagem horizontal | ⬜ | | |
| EX-03 | Celular (375 px de largura) | Navegação vira ícones/abas inferiores e a busca continua utilizável | ⬜ | | |
| EX-04 | Navegação por teclado | A tecla Tab percorre os itens na mesma ordem em que aparecem na tela | ⬜ | | |
| EX-05 | Foco visível | O elemento que recebe o foco fica destacado | ⬜ | | |
| EX-06 | Zoom em 200% | Conteúdo continua legível e utilizável, sem sobreposição | ⬜ | | |

---

## 📋 Relatório de Inconsistências

Escala de severidade: **Baixa** é estético e não atrapalha o uso. **Média** prejudica a leitura ou o uso, mas tem contorno. **Alta** impede o uso da função.

| ID | Item | Local | Descrição | Esperado | Obtido | Severidade | Print |
|---|---|---|---|---|---|---|---|
| INC-01 | | | | | | | |
| INC-02 | | | | | | | |
| INC-03 | | | | | | | |

---

## ✅ Resumo da Execução

| Seção | Itens | OK | Inconsistências | Não se aplica |
|---|---|---|---|---|
| 2.1 Busca, navegação e login | 10 | 8 | 0 | 2 |
| 2.2 Alinhamento, espaçamento e contraste | 12 | 12 | 0 | 0 |
| 2.3 Banners e carrosséis | 9 | 8 | 0 | 1 |
| 2.4 Dropdown de conta e player | 7 | 7 | 0 | 0 |
| Extras opcionais | 6 | | | |

Todos os itens das seções 2.1 a 2.4 foram testados; os marcados com ✅ sem print foram confirmados visualmente, sem evidência registrada. Os extras (EX-01 a EX-06) ainda não foram executados.

**Observação sobre UI-32 a UI-37:** esses itens esperam um menu de conta em dropdown. Nos prints já enviados, o botão "Entrar" leva direto à página de login (print 6), sem abrir um menu suspenso antes. Vale confirmar se existe de fato um dropdown de conta quando deslogado, ou se esses itens não se aplicam nesse estado (o que mudaria o status para ➖).

---

## 🗂️ Índice de Evidências

| Print | Descrição | Itens | Arquivo |
|---|---|---|---|
| 1 | Tela inicial; logo volta à página inicial ao ser clicado | UI-01 | [print-01.png](evidencias/print-01.png) |
| 2 | Campo de busca em destaque ao ser clicado; resultados relacionados aparecem na própria página ao digitar | UI-03, UI-05 | [print-02.png](evidencias/print-02.png) |
| 3 | Clique em um item de resultado força cadastro/login; impossível consumir conteúdo sem estar logado | UI-29 | [print-03.png](evidencias/print-03.png) |
| 4 | Barra lateral | UI-06 | [print-04.png](evidencias/print-04.png) |
| 5 | Interação com a barra lateral (ex.: "Criar playlist") exige login | UI-09 | [print-05.png](evidencias/print-05.png) |
| 6 | Página de login ("Olá de novo") | UI-07 | [print-06.png](evidencias/print-06.png) |
| 7 | Página de cadastro, aberta pelo botão "Inscrever-se" | UI-07 | [print-07.png](evidencias/print-07.png) |
| 8 | Página de download do app para Windows | UI-08 | [print-08.png](evidencias/print-08.png) |
| 9 | Diálogo de salvar arquivo ao baixar direto pelo Spotify | UI-08 | [print-09.png](evidencias/print-09.png) |
| 10 | Diálogo de salvar arquivo ao baixar pela Microsoft Store | UI-08 | [print-10.png](evidencias/print-10.png) |
| 11 | Página de atendimento/suporte, aberta pelo link "Suporte" | Extra, sem ID no checklist | [print-11.png](evidencias/print-11.png) |

---

## 📝 Pendências

1. Confirmar se existe um menu de conta em dropdown quando deslogado (UI-32 a UI-37), já que o botão "Entrar" parece levar direto à página de login.
2. Confirmar se é esperado os dois caminhos de download (direto pelo Spotify e pela Microsoft Store) gerarem nomes de arquivo diferentes para o instalador.
3. O link "Suporte" do cabeçalho não tem ID no checklist atual; avaliar se vale adicionar um item específico para ele.
4. Extras EX-01 a EX-06, se quiser executar.
