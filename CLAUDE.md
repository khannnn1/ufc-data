# UFC Data — Contexto do Projeto

Projeto de portfólio de estatísticas de MMA/UFC (estilo @DataFut), cobrindo
scraping, limpeza e visualização de dados em Python. Objetivo: portfólio para
transição de carreira para Análise de Dados / BI.

Repositório (público): https://github.com/khannnn1/ufc-data — CI dos testes no GitHub Actions
Site publicado (público): https://khannnn1.github.io/ufc-data/

## Stack
Python 3.14 em venv isolado. Bibliotecas: requests, beautifulsoup4, pandas,
numpy, matplotlib, seaborn, jupyter, ipykernel, selenium, lxml.

## Estrutura de diretórios
```
ProjetoUFC/
├── data/
│   ├── raw/          # dados brutos do scraper (não versionado)
│   └── processed/    # dados limpos (não versionado)
├── figures/           # gráficos exportados (.png)
├── notebooks/
│   ├── 00_teste_ambiente.ipynb
│   ├── 01_scrapper_test_luta.ipynb   # coleta e limpeza
│   ├── 02_visualizacao.ipynb          # geração dos gráficos
│   └── 03_sql.ipynb                   # mesmas perguntas em SQL + conferência com Pandas
├── sql/
│   ├── schema.sql       # esquema do banco SQLite (6 tabelas, com `notas`)
│   └── consultas.sql    # consultas nomeadas ("-- nome: x")
├── src/
│   ├── scraper.py       # coleta (Selenium + BeautifulSoup)
│   ├── atualizar.py      # `python -m src.atualizar`: busca eventos novos e regenera tudo
│   ├── publicar.py       # rotina diária: atualizar + conferir + commit/push só dos arquivos do site (ver abaixo)
│   ├── limpeza.py        # tratamento de dados
│   ├── visualizacao.py   # estilo e funções de plotagem
│   ├── exportar.py       # gera dados/lutadores.json para o site interativo
│   ├── analises.py       # números das análises da página inicial (chamado pelo exportar)
│   ├── rating.py         # nota 0–10 de cada lutador em cada luta (estilo + regressão + Elo)
│   ├── cartel.py         # Índice de Cartel (força dos adversários) -> dados/cartel.json; `python -m src.cartel`
│   ├── previsao.py       # chance de vencer (Elo + idade + envergadura), testada em 2020+ -> dados/previsao.json
│   ├── banco.py          # monta data/ufc.db (SQLite) a partir dos CSVs limpos
│   ├── consultas.py      # lê e executa as consultas de sql/consultas.sql
│   ├── powerbi.py        # modelo estrela em CSV para o Power BI (powerbi/dados/)
│   ├── fotos.py          # `python -m src.fotos`: foto de cada lutador no ufc.com -> data/raw/fotos.csv
│   └── config.py         # constantes (COLUNAS_OF, COLUNAS_PCT)
├── dados/
│   ├── lutadores*.json  # totais por lutador, um por período (VERSIONADO: o site lê daqui)
│   ├── lutas.json      # histórico de todas as lutas, para perfil e eventos (VERSIONADO)
│   ├── analises.json   # análises da página inicial, um bloco por período (VERSIONADO)
│   ├── cartel.json     # Índice de Cartel por lutador (VERSIONADO)
│   └── previsao.json   # pesos da previsão, Elo de hoje de cada lutador e acerto testado (VERSIONADO)
├── css/
│   └── site.css        # estilo comum (cores, barra do topo, avatar, tabelas, cartões)
├── js/
│   ├── site.js         # barra do topo + busca + funções comuns (avatar, cartel, CATEGORIAS...)
│   ├── interativo.js   # lógica da página interativa (Chart.js)
│   ├── lutador.js      # página de perfil
│   ├── analises.js     # página inicial (lê dados/analises.json)
│   └── eventos.js      # lista de eventos e card de cada evento
├── powerbi/            # dados/*.csv (VERSIONADOS), medidas.dax, tema_ufc.json, README (roteiro)
├── scripts/agendar_publicacao.ps1  # agenda o src.publicar no Agendador de Tarefas do Windows
├── tests/              # pytest: conftest.py (mini-dataset de 3 lutas) + test_*.py
├── pytest.ini          # testpaths = tests, pythonpath = .
├── index.html          # página inicial: análises interativas com filtro de período (js/analises.js)
├── graficos.html       # os PNGs de figures/ com legendas (antiga página inicial)
├── sobre.html          # sobre o projeto: fontes, como é feito, metodologia, limitações
├── favicon.svg         # ícone (3 barras vermelho/azul/amarelo); img/icone-180.png = apple-touch-icon
├── img/og.png          # prévia de link 1200×630 (og:image) — números FIXOS, refazer se a base mudar muito
├── interativo.html     # comparador de lutadores + montador de rankings
├── lutador.html        # perfil do lutador (lutador.html?n=Nome)
├── eventos.html        # eventos por ano; eventos.html?id=<código ufcstats> = card do evento
├── requirements.txt
└── README.md           # vitrine: capturas em img/readme/*.png (1280×800, iniciais no lugar das fotos)
```

## Padrão visual (dark mode / editorial)
Definido em `src/visualizacao.py`:
- Fundo `#0d0d0d`, texto `#f5f5f5`, bordas removidas, grid sutil `#2a2a2a`
- Cores de destaque: `COR_VERMELHO = "#e63946"`, `COR_AZUL = "#457b9d"`;
  `COR_AMARELO = "#c08a1e"` como terceira cor quando há 3 grupos (validada
  para dark mode e daltonismo; cinza e amarelos mais claros não passaram)
- Gráficos de barra horizontal, sem eixo numérico, valores escritos na ponta
  da barra (funções `estilizar_grafico` e `adicionar_valores_barras`)
- `aplicar_estilo_dark()` deve ser chamado ANTES de `plt.subplots()` —
  `plt.rcParams` não é retroativo a uma figura já criada

## Descobertas técnicas de scraping (ufcstats.com)
- `requests` puro recebe página de verificação anti-bot (exige JavaScript).
  Solução: Selenium (`webdriver.Chrome`, `--headless=new`,
  `--disable-blink-features=AutomationControlled`, user-agent customizado),
  lendo `driver.page_source` depois do JS rodar.
  Desde 2026-11-10 a verificação NÃO termina em headless (página fica com 39 caracteres para sempre; o
  Google abre normal em headless, então é o site). Com janela passa em ~50 s: `criar_driver()` agora abre
  janela por padrão (headless=False) e a 1ª página da listagem espera até `ESPERA_VERIFICACAO` (150 s).
- Mapeamento HTML de uma luta:
  - Lutador: `div.b-fight-details__person` (nome em
    `a.b-link.b-fight-details__person-link`, resultado W/L em
    `i.b-fight-details__person-status`)
  - Método/round/tempo/referee: `p.b-fight-details__text`
  - Tabelas: `td.b-fight-details__table-col` com dois
    `p.b-fight-details__table-text` (um por lutador) — `pd.read_html` NÃO
    separa isso corretamente, precisa de parsing manual com BeautifulSoup
  - Página de luta tem 4 tabelas: Totals resumo, Totals por round,
    Sig. Strikes resumo, Sig. Strikes por round. A tabela "Totals por round"
    tem cabeçalho HTML sujo (contaminado por abas de navegação) — headers
    fixados manualmente no código.
- Página de evento: lutas em `tr.b-fight-details__table-row`, URL da luta no
  atributo `data-link` (não é um `<a href>`); desde 2026-12 é `data-href` relativo: `link_da_luta` lê os dois.
  Também desde 2026-12: cabeçalho "Weight Class" (C maiúsculo; `_coluna` ignora maiúsculas) e ícones com hash
  (`belt.667745c3d6ce.png`; `nome_do_icone` tira o hash).
  Evento novo sem nenhuma luta lida faz `atualizar` levantar RuntimeError (antes passava como "nenhum evento novo").
- Listagem de eventos: `a.b-link.b-link_style_black`; paginação simples via
  `?page=N` na URL (sem JavaScript)
- Desde 2026-11-27 o site redireciona para `https://www.ufcstats.com` e os links vêm RELATIVOS
  (`/event-details/<id>`). A base guarda `http://ufcstats.com/<caminho>`: todo link lido do HTML passa por
  `url_canonica` (scraper.py). Sem isso nenhum evento da listagem bate com a base e a atualização para com
  "Nenhum evento da base apareceu em 10 páginas" (a publicação ficou parada de 27/11 a 13/12).
- Loops de coleta em lote sempre com `try/except` por item, para não
  interromper tudo por uma falha isolada. `extrair_varios_eventos` salva
  incrementalmente em CSV (`mode="a"`) para resistir a quedas de internet.

## Módulos em src/
- **scraper.py**: `criar_driver`, `extrair_tabela_por_lutador`,
  `extrair_dados_luta(url, driver)`, `extrair_urls_evento`, `extrair_evento`,
  `extrair_varios_eventos(eventos, driver, limite)`,
  `extrair_eventos_multiplas_paginas(driver, num_paginas)`,
  `extrair_eventos_da_pagina(html)` — eventos da listagem já com a data
  (`{"nome", "url", "data": "AAAA-MM-DD"}`),
  `extrair_lutas_da_pagina_evento(html)` / `extrair_lutas_evento(url, driver)`
  — lutadores (nome e link de cada um), categoria de peso, cinturão e bônus
  de cada luta, lidos da página do evento (categoria = texto da célula
  "Weight class"; ícones belt.png, fight.png = Luta da Noite, perf.png =
  Performance da Noite), `extrair_lutador(url, driver)` — altura,
  envergadura, base e nascimento da página do lutador (texto cru). Usa
  `WebDriverWait` em vez de sleep fixo: só o 1º acesso da sessão passa pelo
  anti-bot, depois cada página carrega em < 1 s
- **limpeza.py**: `separar_landed_attempted` (split "X of Y" em
  landed/attempted), `limpar_percentual` (remove %, trata "---" como NaN),
  `tempo_para_segundos` (formato "M:SS" -> segundos), `limpar_dataset(df)`
  (aplica as três a um CSV bruto; reproduz exatamente os processados),
  `medida_para_cm` (5' 11" ou 72" -> cm), `limpar_lutadores(df)`
- **visualizacao.py**: `aplicar_estilo_dark`, `estilizar_grafico`,
  `adicionar_valores_barras`, `top_com_desempate(valores, lutas, n)`,
  `COR_VERMELHO`, `COR_AZUL`, `COR_AMARELO`
- **config.py**: `COLUNAS_OF`, `COLUNAS_PCT`
- **exportar.py**: `agregar_lutadores(df)`, `exportar_lutadores()` — gera
  `dados/lutadores.json` para o site interativo
- **banco.py**: `montar_tabelas(resumo, por_round, datas, lutadores)`, `criar_banco()` —
  recria `data/ufc.db` (não versionado, `data/*.db` no .gitignore);
  `python -m src.banco` na raiz
- **consultas.py**: `carregar_consultas()` ({nome: sql}),
  `consultar(nome)` (DataFrame)
- **fotos.py**: `slug_ufc(nome)` ("Sean O'Malley" -> sean-omalley), `extrair_foto(html, url_final)`,
  `lutadores_para_coletar`, `coletar_fotos(limite)`. Página /athlete/<slug> do ufc.com com `requests`
  (sem anti-bot; redireciona para ufc.com.br). Rosto = meta og:image, na versão reduzida
  `styles/event_results_athlete_headshot/s3/<mesmo caminho>` se estiver na página (a 1ª img de headshot
  pode ser de OUTRO lutador). Nome inexistente cai em /search com status 200; sem foto =
  no-profile-image.png. robots.txt: crawl-delay 15 e Disallow /athletes/all -> só páginas de atleta,
  15 s entre elas (~11 h a base toda), da luta mais recente para a mais antiga, retomável, salva a cada
  10. Homônimos (mesmo slug) ficam sem foto. O site só aponta para a URL (imagens não vão pro repo).
  Foto mal cortada: trocar à mão em `FOTOS_MANUAIS` (exportar.py, Fighter_URL -> URL), que vale por cima do fotos.csv
  (Jon Jones usa o headshot de 2024-11; o de 2025-10 corta a cabeça).

## Testes
`python -m pytest` na raiz (109 testes, ~6 s, sem rede e sem data/). `tests/conftest.py`
tem um mini-dataset sintético (3 lutas, 2 eventos, 4 lutadores) no formato dos CSVs
limpos; `test_atualizar_historico.py` roda `atualizar(historico=True)` com um navegador falso; `test_banco_sql.py` monta o SQLite em memória com o `schema.sql` real (FK ligada)
e roda TODAS as consultas nomeadas, então consulta nova já é testada contra o schema.
Função nova em src/ com lógica pura (limpeza, parsing, agregação): adicionar teste.
CI: `.github/workflows/testes.yml` roda o pytest no GitHub Actions (Ubuntu, Python 3.14)
a cada push em main/develop, instalando só `requirements-test.txt` (o requirements.txt
tem pywinpty, só Windows). Import novo em src/ -> incluir no requirements-test.txt.

## Power BI
`python -m src.powerbi` (também chamado pelo `src.atualizar`) grava em `powerbi/dados/` o
modelo estrela a partir de `montar_tabelas`: `fato_desempenho` (lutador × luta, com
vitoria/derrota/empate 0/1, duracao_seg, idade_na_luta, adversario_id), `fato_round`,
`dim_luta` (categoria em PT, `metodo_grupo` Nocaute/Finalização/Decisão/Outro), `dim_lutador`
(lutador_id inteiro, base em PT, `estilo` do rating) e `dim_calendario`; `fato_desempenho` tem também
`nota` e `parte_resultado/desempenho/adversario` (vazias em lutas sem estatística). CSV com `;`, vírgula decimal e
UTF-8 com BOM (Power BI em pt-BR). Medidas em `powerbi/medidas.dax` (nomes sem "." nem
":" em tabela/parâmetro); percentuais de luta via DISTINCTCOUNT(luta_id). O DAX não é
testado automaticamente: só vale depois de conferido no Power BI Desktop (roteiro e
números de conferência em `powerbi/README.md`).

## Banco SQL (SQLite)
Tabelas: `eventos` (evento_id, url, nome) → `lutas` (luta_id, url,
evento_id, metodo, round_final, tempo_final, duracao_seg, arbitro,
categoria, disputa_titulo, bonus_luta, bonus_performance — flags 0/1) →
`desempenho` (PK luta_id+lutador; lutador_url → `lutadores` (url PK, nome,
altura_cm, envergadura_cm, base, nascimento); resultado W/L/D/NC; kd, sig_acertados,
sig_tentados, total_*, quedas, quedas_tentadas, tent_finalizacao,
reversoes, controle_seg, cabeca/corpo/perna, distancia/clinch/chao) →
`desempenho_round` (mesmas estatísticas + round, sem resultado) e `notas` (PK/FK luta_id+lutador →
`desempenho`; estilo, nota 3–10, parte_resultado/desempenho/adversario; montada por `calcular_notas` em
`montar_tabelas`; ordem de carga em `ORDEM_TABELAS` de banco.py). Consultas `melhores_atuacoes`, `piores_atuacoes`, `vitorias_apertadas_na_nota` e `nota_por_estilo`.
`eventos.data` ('AAAA-MM-DD', vinda de `data/processed/eventos.csv`) é a
referência de tempo: ordenar lutas por `e.data`. `evento_id` é atribuído em
ordem de data decrescente (1 = mais recente; 795 = UFC 2, 1994-03-11).
Consultas novas vão em `sql/consultas.sql` com `-- nome: x` na linha acima.
O `03_sql.ipynb` confere com Pandas (assert) cada gráfico refeito em SQL, inclusive
`confronto_bases` (self-join vencedor × perdedor + `lutadores`), `disputas_titulo`,
`finalizacoes_por_categoria` (HAVING + RANK), `idade_envergadura` (julianday + faixas
em CASE) e `luta_da_noite` (CTE do perdedor + LEFT JOIN; AVG ignora NULL das lutas
sem vencedor). Conferir com `nbconvert --execute` e checar que TODAS as células rodaram:
se uma falha, o nbconvert não grava e as saídas antigas enganam na contagem de "OK".
Em assert entre Series, alinhar a ordem (`reindex`) — o SQL ordena diferente do Pandas.

Os notebooks importam esses módulos via:
```python
import sys
sys.path.append("..")
from src.scraper import ...
from src.limpeza import ...
from src.visualizacao import ...
from src.config import COLUNAS_OF, COLUNAS_PCT
```

## Dados
Escopo: até out/2026 a base era um recorte de 149 eventos recentes (UFC 287,
2023-04-08, a UFC 331, 2026-09-19). Em 2026-11-07 decidimos ampliar para o
HISTÓRICO COMPLETO com `python -m src.atualizar --historico`.
O UFC 1 (12/11/1993) NÃO aparece na listagem do ufcstats (`?page=all`, 795 eventos em
2026-11): a base começa no UFC 2 (1994-03-11).
Apresentação decidida: gráficos e textos cobrem o histórico todo e o site ganha
um filtro de período (ex.: só a era moderna) no comparador e nos rankings —
lutas antigas têm outras regras (sem limite de tempo, rounds de 10+ min) e às
vezes não têm estatísticas, então médias sem recorte distorcem.
Lutas antigas no ufcstats: algumas sem tabelas por round (só 2 tabelas na
página) ou sem nenhuma estatística (0 tabelas): entram com o resultado e as
estatísticas vazias (NaN), sem linhas no dataset por round. São 21 lutas (1994-1998);
no SQLite as estatísticas de `desempenho` aceitam NULL (= não medido, não 0).
Base completa (2026-11-07): 795 eventos (UFC 2, 1994-03-11, a 2026-10-31), 8.974 lutas,
2.776 lutadores; resumo 17.948 linhas, por round 42.122. Faltam envergadura em 658 lutadores,
nascimento em 104, altura em 24, base em 80; bases raras Open Stance (6) e Sideways (3). Categoria "Open
Weight" (peso aberto, torneios) e "Super Heavyweight" existem só nos antigos.
`Time_Format` ("3 Rnd (5-5-5)", "1 Rnd + OT (15-3)", "No Time Limit") vai no
resumo bruto/limpo; a duração da luta sai de `adicionar_duracao` (limpeza.py),
usada por banco.py e exportar.py. Sem formato (linhas coletadas antes da
coluna existir, todas com rounds de 5 min) vale 5 min por round.

## Publicação automática (desde 2026-11-10)
`src/publicar.py` + `scripts/agendar_publicacao.ps1`: tarefa "UFC Data - publicar" no Agendador de Tarefas do PC,
todo dia às 12:00 (StartWhenAvailable: se o PC estava desligado, roda ao ligar), com o pythonw do venv da pasta
principal (só com o usuário logado: o Chrome abre uma janela, ver scraping). Roda numa CÓPIA SÓ DELA: git worktree `..\ufc-data-publicacao` (branch local `publicacao`, push em
`HEAD:main`), com `data\` como junção para o `data\` da pasta principal (base única). A cada execução faz
`reset --hard origin/main` na cópia (recusa rodar na pasta principal: compara --git-dir com --git-common-dir), então
NADA se edita nela. O reset roda num processo e o resto num processo NOVO (`--copia-pronta`), para valer o código
recém-baixado. Sob pythonw não há stdin/stdout/stderr válidos e um subprocesso que os herde dá WinError 6: o
`__main__` detecta (`saidas_validas`) e se relança com stdin=DEVNULL e stdout/stderr no log (marca
`UFC_PUBLICAR_SAIDA_NO_LOG` no ambiente); o `Log` (tela + arquivo) ignora tela inválida. Coleta só eventos de ANTES de hoje (`atualizar(hoje=ontem)`: evento do dia pode estar em
andamento e `completar_lutas_evento` não relê um evento já registrado). Publica se a base tem evento mais novo que o
último de `dados/lutas.json` (compara com o site, não com a coleta do dia: o que ficou pendente sai na próxima).
Antes do push: fotos dos estreantes (`coletar_fotos(limite=40)`, falha não bloqueia), exportar, banco, Power BI,
notebooks (falha volta figures/ e notebooks/), `conferir` (eventos = antes + novos; lutas novas entre 1 e 20 por
evento; nenhum lado sem estatística nos eventos novos) e pytest. Commit só de `PUBLICAVEIS` (dados, powerbi/dados,
figures, notebooks 02/03), mensagem "Base atualizada: <evento> (<data>)"; se a main andou, `pull --rebase` e push de
novo. Falha = nada publicado + `data/publicacao.log` + código 1. Textos fixos (README, legendas do graficos.html,
img/og.png) continuam manuais. Mudança de código feita na nuvem chega à rotina sozinha (ela usa a origin/main).

## Atualização da base
`python -m src.atualizar` (na raiz, com o venv; ~15 s sem eventos novos):
lê a listagem do ufcstats até achar a base, coleta só eventos MAIS NOVOS
que o último (data <= hoje) com `extrair_varios_eventos` (append nos CSVs
brutos), refaz os processados com `limpar_dataset`, grava
`data/processed/eventos.csv` (Event_URL, Event_Name, Event_Date), completa
`data/raw/lutas_evento.csv` (uma linha por luta: lutadores com link,
categoria/cinturão/bônus; lê a página de cada evento da base que ainda não
esteja nele, ~7 s cada), completa `data/raw/lutadores.csv` (página de cada
lutador que falte, ~1 s cada; salva a cada 25), junta categoria/bônus e
`Fighter_URL` ao resumo limpo (`adicionar_dados_das_lutas`), grava
`data/processed/lutadores.csv` (`limpar_lutadores`) e regenera
`dados/lutadores.json` e `data/ufc.db`. `--graficos` também reexecuta os
notebooks 02 e 03. Textos com números fixos (cabeçalho/legendas do
`graficos.html`, README) NÃO se atualizam sozinhos. Testado de ponta a ponta
numa cópia da base sem o UFC 331: recoletou o evento idêntico ao original.
`--historico` lê a listagem inteira (`?page=all`) e coleta TODOS os eventos que
faltam, inclusive os mais antigos; `--limite N` coleta só N nesta execução.
Retomável: cada evento é salvo ao terminar (Ctrl+C perde só o evento em
andamento) e lutas que falharam dentro de um evento já salvo são recoletadas
na execução seguinte (`lutas_faltantes`, comparando com `lutas_evento.csv`).
Páginas esperam o conteúdo com `esperar()` (WebDriverWait + `PAUSA` de 0,5 s)
em vez de `sleep(5)` fixo. `anexar_csv` alinha colunas ao cabeçalho existente e,
se vier coluna nova (Time_Format), reescreve o CSV uma vez com ela.
Homônimos: ano de nascimento; se não basta (mesmo ano ou sem nascimento),
"Nome (ano, xxxx)" com os 4 primeiros caracteres do código do link.

Datasets finais processados:
- `data/processed/dataset_final_resumo_limpo.csv` — 17.948 linhas, uma
  por lutador-luta
- `data/processed/dataset_final_round_limpo.csv` — 42.122 linhas, uma
  por lutador-luta-round
- `data/processed/lutadores.csv` — (2776, 6): `Fighter_URL`, `Name`,
  `Height_cm`, `Reach_cm`, `Stance`, `DOB` ('AAAA-MM-DD'); faltam envergadura
  em 658, nascimento em 104, altura em 24 e base em 80 (lutadores antigos)

Colunas principais do dataset resumo (ATENÇÃO aos nomes exatos, em inglês,
sem acento): `Fighter`, `KD`, `Sig. str. %`, `Td %`, `Sub. att`, `Rev.`,
`Resultado` (W/L), `Method` (ex: "Decision - Unanimous", "KO/TKO",
"Submission"), `Final_Round`, `Time`, `Referee`, `Fight_URL`, `Event_URL`,
`Event_Name`, e pares `_landed`/`_attempted` para Sig_str, Total_str, Td,
Head, Body, Leg, Distance, Clinch, Ground, além de `Ctrl_seconds`.
Dados da luta vindos da página do evento: `Weight_Class` (ex: "Lightweight",
"Women's Strawweight", "Catch Weight" = peso casado; "Open Weight" = peso aberto, 117 lutas
nos torneios antigos; "Super Heavyweight" só 1), `Title_Bout`, `Fight_Bonus`, `Perf_Bonus` (0/1;
503 marcadas com cinturão, das quais 65 são finais do TUF: 438 disputas de verdade; 612 Lutas da Noite no histórico).
`Fighter_URL` é o identificador único do lutador: uma por pessoa, mesmo
com nomes repetidos. Homônimos ganham o ano de nascimento no `Fighter` dos processados
(resumo e por round), via `desambiguar_homonimos` no `src.atualizar`:
"Bruno Silva (1989)" (médio) e "Bruno Silva (1990)" (mosca). Assim tudo
que agrupa por nome (gráficos, JSON do site, SQL) os separa; `Name` em
`lutadores.csv` continua o nome do site.

Desempate nos top 10: rankings de TOTAIS usam `top_com_desempate` (valor,
depois MENOS lutas, depois nome); precisão desempata por MAIS tentativas.
Sem isso, com muitos empatados no corte (15 lutadores com 7 vitórias para
8 vagas), quem aparecia mudava a cada atualização. O site interativo usa
a mesma regra nos totais (ver Rankings abaixo).
O dataset por round tem as mesmas colunas + `Round` (1-5), sem as colunas
de metadados da luta (Method, Time, Referee etc, que só existem no resumo).

Casos de borda conhecidos: valores "---" nas colunas de percentual (Sig.
str. %, Td %) indicam zero tentativas, tratados como NaN (não 0%).

## Gráficos já criados (figures/)
1. `top10_kd.png` — top 10 por Knockdowns
2. `top10_ctrl.png` — top 10 por tempo de controle (minutos)
3. `metodos_vitoria.png` — distribuição de métodos de vitória, uma linha
   por luta (`drop_duplicates("Fight_URL")`; antes contava cada luta 2×)
4. `top10_precisao.png` — top 10 por precisão de golpes (filtro mín. 50 tentativas)
5. `comparacao_*.png` — comparação "cara a cara" entre 2 lutadores (função
   `comparar_lutadores(nome1, nome2, df)`), usando MÉDIAS por luta (não somas,
   que distorceriam por volume de amostra desigual) e mostrando o nº de lutas
   de cada um na legenda
6. `evolucao_golpes_por_round.png` — gráfico de linha, média de golpes por
   round (tende a aumentar por viés de sobrevivência dos dados: rounds
   avançados só existem em lutas de decisão/atrito)
7. `top10_vitorias.png` — top 10 por número de vitórias no período (favorece
   quem lutou mais vezes no recorte, não necessariamente taxa de vitória)
8. `top10_finalizacoes.png` — top 10 por finalizações via submission
9. `top10_nocautes.png` — top 10 por vitórias via KO/TKO (barras em azul)
10. `vencedores_vs_perdedores.png` — médias por luta de W vs L (golpes sig.,
    quedas, controle, tent. de finalização, KD), um painel por métrica
    (escalas diferentes), com a razão "N× mais" no título de cada painel;
    exclui empates (D) e NC
11. `volume_vs_precisao.png` — dispersão: golpes sig. TENTADOS por minuto
    de luta (duração por `adicionar_duracao`, pelo formato de tempo) × precisão,
    lutadores com >= 4 lutas, medianas tracejadas como quadrantes, extremos
    rotulados em vermelho. Único gráfico com eixos numéricos visíveis
12. `top10_taxa_vitoria.png` — top 10 por taxa de vitória, W / (W+L+D), NC
    excluído, mín. 6 lutas (com menos o top 10 vira só invictos), desempate
    pelo nº de vitórias; cartel "V-D" escrito na ponta da barra
13. `round_final_por_metodo.png` — barras agrupadas: % de nocautes (azul,
    inclui "TKO - Doctor's Stoppage") e de finalizações (vermelho) por round
    final, uma linha por luta (drop_duplicates em Fight_URL), rounds 4 e 5
    agrupados; percentual dentro de cada método
14. `alvo_dos_golpes.png` — barras 100% empilhadas cabeça/corpo/perna
    (vermelho/azul/amarelo): média geral + 3 lutadores mais especializados
    em cada alvo (mín. 150 golpes sig. acertados no período)
15. `origem_dos_golpes.png` — mesmo formato do 14, para distância/clinch/
    chão; resumo no topo com todos, vencedores (W) e perdedores (L) —
    vencedores acertam 18% no chão vs 6% dos perdedores
16. `top10_precisao_quedas.png` — Td_landed / Td_attempted, mín. 15
    tentativas E 3 lutas (sem o 2º filtro entra quem tentou muito numa luta
    só); "X de Y" na ponta da barra; linha tracejada na média geral (37%)
17. `arbitros_finalizacoes.png` — 10 árbitros com mais lutas, % das lutas
    encerradas antes da decisão (KO/TKO, TKO médico, submission), uma linha
    por luta; aviso no rodapé: reflete as lutas recebidas, não o árbitro
18. `finalizacoes_por_categoria.png` — barras empilhadas por categoria de
    peso: % de lutas encerradas por nocaute (azul, inclui TKO médico) e por
    finalização (vermelho), uma linha por luta, total na ponta, média geral
    tracejada; fora peso casado, peso aberto (Open Weight, torneios antigos)
    e categorias com < 20 lutas (mesmo filtro na consulta SQL). Pesado lidera (66%), meio-pesado 62%, palha fem. só 34%
19. `idade_vs_envergadura.png` — 2 painéis de barras verticais: % de
    vitória de quem é mais novo (vermelho) por faixa de diferença de idade
    (até 2 / 2–5 / 5–8 / 8+ anos) e de quem tem mais envergadura (azul) por
    diferença em polegadas (1/2/3/4+), lutas com vencedor, junção por
    `Fighter_URL` com `data/processed/lutadores.csv`; idade na data do
    evento; envergadura igual fica de fora. Mais novo vence 57% (67% com 8+
    anos), envergadura 52% (55% com 4"+); tracejado em 50%
20. `base_canhoto_vs_ortodoxo.png` — barras verticais por confronto de bases
    diferentes (canhoto × ortodoxo, troca de base × ortodoxo, troca de base
    × canhoto), % de vitórias do 1º lado com intervalo de 95% (Wilson),
    lutas com vencedor, base via `Fighter_URL`. Canhoto 53% (1.317 de 2.470,
    IC 51–55%: no recorte 2023–26, com 465 lutas, o IC incluía 50%), switch ×
    ortodoxo 52% (IC 48–56%), switch × canhoto 54% em 197 lutas; tracejado em 50%
21. `disputas_de_cinturao.png` — painéis (formato do 10) disputa de
    cinturão (amarelo) × demais lutas (azul), uma linha por luta: duração
    média 15,4 × 10,3 min, golpes sig. por minuto por lutador 3,3 × 3,5,
    KD a cada 15 min 0,26 × 0,31, Luta da Noite 17% × 6%
    (2,7×), Performance 29% × 19% (438 disputas, sem as finais do TUF); rodapé: disputa fecha o card
22. `luta_da_noite.png` — mesmos painéis, Luta da Noite (vermelho) × demais
    (azul), uma linha por luta: golpes sig./min por lutador 4,8 × 3,4, lutas
    com KD 47% × 35%, "ida e volta" (perdedor também derrubou) 17% × 5%,
    equilibradas (perdedor com 40%+ dos golpes) 59% × 46%, tempo com alguém
    no controle 31% × 42%, decisão 58% × 45% (612 Lutas da Noite; a
    finalização rápida leva a Performance da Noite)

## Workflow de Git
Usamos Git Flow: `main` (estável) + `develop` (integração) + `feature/*`
(uma por funcionalidade). Fluxo padrão:
```bash
git checkout develop
git checkout -b feature/nome-da-feature
# ... trabalho ...
git add .
git commit -m "mensagem"
git checkout develop
git merge feature/nome-da-feature
git push origin develop
# periodicamente, consolidar:
git checkout main
git merge develop
git push origin main
```

## Estrutura do site (estilo app de resultados, desde 2026-11-08)
- Todas as páginas carregam `css/site.css` e `js/site.js` (ANTES do script da página). `site.js`
  monta a barra do topo fixa (logo, menu Análises/Eventos/Rankings/Comparar, busca de lutador) e
  define as funções/constantes globais comuns: `CATEGORIAS`, `BASES`, `METODOS`, `RESULTADOS`,
  `normalizar`, `fmtData`, `cartel`, `idade`, `metros`, `anosDeUfc`, `iniciais`, `avatar`,
  `linkPerfil`, `linkNome`, `identificacao`, `linkEventoUrl`, `carregarLutadoresTudo`,
  `carregarLutas` (não redeclarar nos scripts de página). `<body data-pagina=...>` marca o item
  ativo do menu. Busca: palavra que começa com o termo antes de "contém", depois mais lutas.
- `dados/lutas.json` (`montar_lutas` em exportar.py, ~1,2 MB): `{"eventos": [[nome, data, id]],
  "lutas": [[evento, cat, método, round, tempo, cinturão, luta_noite, performance, lado1, lado2]]}`,
  lado = [nome, W/L/D/NC, kd, sl, sa, tdl, tda, ctrl, nota, [resultado, desempenho, adversário], posição]
  (null = sem estatística/sem nota/fora do top 15; nota de src/rating.py; posição = top 15 pelo Elo, ver Rating), vencedor primeiro; `estilos` = {nome: estilo};
  id = código do evento no link do ufcstats (estável); dentro do evento, ordem do card (luta
  principal primeiro) = ordem das linhas no CSV resumo, porque o scraper lê o evento de cima para baixo.
- `lutador.html?n=Nome` (`js/lutador.js`): topo com foto, cartel, "Comparar" (leva a
  interativo.html?a=Nome#comparador), fatos (idade, altura, envergadura, base, lutas, sequência
  atual), "como vence e como perde" (Nocaute/Finalização/Decisão/Outros), estatísticas × média da
  categoria (média agrupada dos lutadores da mesma `cat` com 3+ lutas com estatística; verde =
  acima) e histórico com filtros; o evento de cada luta leva ao card do evento.
- `eventos.html` (`js/eventos.js`): sem parâmetro, lista por ano (`?ano=`) com a luta principal e
  filtro por evento/lutador (filtrar ignora o ano); com `?id=`, o card no formato placar (vencedor à
  esquerda, perdedor apagado, método/round no centro, etiquetas de cinturão/bônus, golpes, quedas,
  KD e controle dos dois lados).
- Nomes no ranking, comparador, busca, histórico e eventos levam ao perfil.
- Cabeçalho de todas as páginas: description, favicon, og:/twitter: com `img/og.png` (URLs absolutas do
  GitHub Pages); página nova precisa do mesmo bloco. Rodapé montado por `montarRodape` em site.js (fontes,
  link para sobre.html e "Base atualizada em ... · último evento em ..." de `dados/analises.json`, via
  `carregarAnalises`); o `<footer>` do HTML é só o padrão sem JavaScript.
- `index.html` (`js/analises.js`, desde 2026-11-08): botões de período (mesmas chaves de `PERIODOS`, na URL
  como `?p=`), números-chave e 9 cartões (métodos, round final, categorias, vencedores × perdedores, cinturão,
  alvo, origem, golpes por round, árbitros) + atalhos para cada ranking (`interativo.html?m=...&p=...#ranking`).
  Dados em `dados/analises.json` (`montar_analises` em src/analises.py, mesmas contas dos PNGs), gerado por
  `exportar_lutadores` junto com os lutadores*.json. Os textos de destaque são montados no JS a partir dos números
  do período (nada fixo). Gráficos Chart.js só são criados DEPOIS de o cartão entrar na página (`pendentes`):
  criado num canvas solto, fica com tamanho 0 e não desenha. Os PNGs com legendas ficaram em `graficos.html`.
- Versões: `css/site.css?v=N`, `js/site.js?v=N`, `js/lutador.js?v=N`, `js/eventos.js?v=N` também
  precisam subir a cada mudança (em TODAS as páginas que os carregam).

## Rating por luta (em construção desde 2026-11-08)
`src/rating.py`, `calcular_notas(resumo, datas_eventos)`: nota = 6,6 + resultado + desempenho + adversário,
limitada a [3, 10]. Estilo (Striker / Wrestler / Finalizador / Completo, por 15 min): na nota de cada luta, só com as
lutas ANTERIORES (`estilos_por_luta`, < 3 lutas = Completo); o rótulo do site/dim_lutador é o da carreira até hoje
(`classificar_estilos`). Desempenho = regressão logística (numpy, sem sklearn) nas lutas decididas pelos juízes
sobre as diferenças por minuto (cabeça, corpo+perna, KD, quedas, controle, finalização, reversão, quedas erradas
= tentadas − certas, peso negativo; taxas suavizadas com +5 min). As colunas são PADRONIZADAS antes da L2 (sem isso
a L2 encolhia o KD para 1,5 golpe na cabeça; padronizado vale ~7,5, como nos estudos). Ataque com os pesos do estilo
(`MULTIPLICADORES`, reescalados para não favorecer estilo) e defesa com os pesos universais; desvio de 0,55 ponto.
Resultado em `RESULTADO` (nocaute/finalização vale mais quanto mais cedo). Adversário = 0,2 × Elo do adversário
em desvios-padrão (z), ±0,4; cheio para quem vence, metade (se positivo) para quem perde. Elo: K = 64, 128 nas 3
primeiras lutas, decisão dividida/majoritária = 0,6 (`_atualizar_elo`, também usado pelo top 15).
Calibração na base completa (2026-11-08, depois da crítica em Claude Doc "Crítica do rating por luta"): média 6,70,
desvio 1,04; vencedor 7,61, perdedor 5,79; >= 9 em 0,5%; perdedor acima do vencedor em 2,0% das lutas; decisões:
maior desempenho = vencedor em 85,1%; desvio das partes: resultado 0,56, desempenho 0,55, adversário 0,17.
O estilo muda a nota em poucos décimos (antes 0,02 em média): é mais rótulo que peso, de propósito.
No site (site.js: `seloNota`, `classeNota`, `fmtNota`, `mediaDasNotas`, `ESTILOS`, detalhamento em caixa
flutuante `abrirDetalheNota`): selo em cada lado do card do evento e "melhor atuação" na lista de eventos;
no perfil, nota média + últimas 5 no topo, estilo no subtítulo, barras "Nota em cada luta" e coluna no
histórico. Classe CSS é `selo-nota` (NÃO `.nota`: lutador.html, index.html e sobre.html já usam `.nota`
para parágrafos de observação). Faixas: < 6 vermelho, 6–6,9 amarelo, 7–7,9 verde, 8+ azul.
Explicação para o público em sobre.html#nota.
Rankings/comparador (interativo.js): `anexarNotas` calcula no navegador, a partir de dados/lutas.json (carregado
junto com o período), `nm` (nota média), `nn` (lutas com nota) e `estilo` de cada lutador SÓ nas lutas a partir de
`dados.periodo.inicio` — assim lutadores*.json (com fotos, só regeneráveis no PC) não mudam. Métrica `nota_media`
(campo `lutas` próprio = nn para o "mín. de lutas"), filtro `#estilo` (URL `estilo`), seção `#atuacoes` (top 20 do
período, filtros categoria/estilo/método (`grupoMetodo`, em site.js); seletor "Lista" (`LISTAS_ATUACOES`, URL `lista`):
melhores (empate: maior desempenho, depois mais recente), piores (menor nota; empate: menor desempenho) e
"apertadas" = vitórias com menor diferença de nota vencedor − perdedor, negativas primeiro (`vitoriasComNota`; empate:
menor diferença de desempenho; estilo = do vencedor; ~173 lutas com o perdedor à frente, muitas desclassificações
e decisões divididas)) e nota/estilo nos cartões. SQL: `piores_atuacoes` e `vitorias_apertadas_na_nota`.
Top 15 pelo Elo (`posicoes_no_ranking` em rating.py, 2026-11-08, pedido do usuário para contextualizar rankings):
na véspera de cada luta, os 15 de maior Elo da categoria entre quem lutou nela por último (peso casado não muda a
categoria), nos últimos 730 dias, com 3+ lutas. NÃO é o ranking oficial (só existe desde 2013, sem histórico
público). Quem muda de divisão só entra na nova depois de lutar nela. Vai como 11º item do lado em lutas.json
(4.265 lados ranqueados); no site: "#N" no card do evento e filtro "Ranqueado" nos rankings (URL `rq=sim`,
exige `nr` = lutas do período como top 15 >= `LUTAS_RANQUEADO` (3, ou o mín. de lutas se menor; desde 2026-11-08,
antes era o próprio mín. de lutas e cortava quem chegou ao topo há pouco, como Khamzat com 10 lutas e 4 ranqueado)).
Padrão do ranking (2026-11-08, pedido do usuário): nota média, só top 15, mín. 10 lutas, top 10 (`PADROES` +
`interativo.html`); "Todos" vai na URL como `rq=todos`. Atalhos da página inicial que não são de nota abrem com
`rq=todos&min=4` (analises.js).
Melhor posição da carreira ("melhor #N", 2026-11-08): `melhoresPosicoes(dadosLutas)` em site.js (mínimo de lado[10] em
todas as lutas, ignora o período), `l.melhor` em `anexarNotas`; aparece em `identificacao` (rankings), cartões do
comparador e subtítulo do perfil (do histórico). Quem venceu disputa de cinturão (luta[5], inclui interino) vira
"campeão"/"campeã" (categoria Women's) no lugar da posição: o Elo não sabe do cinturão (Charles Oliveira foi no máximo #2).
Filtro "Chegou a" (`#melhor-posicao`, URL `mp`: campeao/1/3/5/10, `OPCOES_MELHOR_POSICAO`/`chegouA` em interativo.js): melhor
posição da carreira, campeão conta como nº 1. Finais do TUF: o ufcstats marca com o ícone de cinturão; `tipo_de_disputa`
(exportar.py) grava cinturão = 2 em lutas.json quando o formato é "3 Rnd..." a partir de 2005 (65 lutas). O JS mostra
"Final do TUF" e não conta como campeão nem no filtro "Disputas de cinturão" do perfil. Desde 2026-11-09,
`separar_finais_de_torneio(df, datas_eventos)` (limpeza.py; põe Title_Bout = 0 e Final_TUF = 1, idempotente) é aplicado em
`exportar_lutadores` (analises.json), `montar_tabelas` (SQLite `disputa_titulo` e Power BI) e nos notebooks 02/03:
gráfico 21, página inicial, SQL e Power BI contam 438 disputas.
Filtro "Lutou de/até" (`#ano-de`/`#ano-ate`, URL `de`/`ate`, 2026-11-08): carreira (`l.anos`) cruza o intervalo; não
recorta as estatísticas (isso é o período do topo). No celular o subtítulo quebra linha em vez de cortar.
Página inicial: bloco `notas` em analises.json (`notas_do_periodo` em src/analises.py: média, por estilo
[estilo, atuações, lutadores, nota média, % vitórias] e as 5 melhores atuações), cartões "Melhores atuações" e
"Nota média por estilo" e atalho do ranking de nota.

## Previsão de luta (desde 2026-11-14)
`src/previsao.py`: chance de a vencer b = logística sem intercepto (`regressao_logistica` de rating.py) das diferenças
a − b: Elo/100 (o mesmo do rating, `percorrer_elo` reproduz `calcular_elo`), idade em anos na data da luta e
envergadura em cm (ausente = 0). `confrontos_do_resumo(df, datas_eventos, lutadores)` = uma linha por luta em ordem
cronológica; `montar_previsao(confrontos)` treina até `CORTE` (2020-01-01) e testa depois (acerto, log-loss, Brier,
calibração por faixa da chance do favorito, `FAIXAS_CALIBRACAO`, e o Elo sozinho como base), e aprende os pesos do
site com todas as lutas. `exportar_lutadores` grava `dados/previsao.json` ({pesos, corte, teste, elo: {nome:
[Elo hoje, lutas, data da última]}}). 1ª versão (2026-11-14, gerada na nuvem a partir de lutas.json + lutadores.json):
teste em 3.465 lutas, favorito venceu 61,8% (só Elo 57,6%), log-loss 0,654; calibrado (faixa 75%+ venceu 79,5%).
Pesos: Elo 0,468 por 100 pontos, idade −0,067 por ano, envergadura 0,009 por cm. Site: caixa `#previsao` no
comparador (`chanceDeVencer`/`desenharPrevisao` em interativo.js, mesma conta do Python), idade e envergadura de
lutadores*.json; avisos para < 3 lutas e parado há 2+ anos; explicação em sobre.html#previsao.
Zebras (2026-11-14): `zebras` em previsao.json = [[data, vencedor, perdedor, chance do vencedor, Elo v, Elo p]] das
vitórias com chance < `ZEBRA` (0,5) na véspera, com os pesos de todas as lutas (3.457; menor: Modafferi × Barber,
10%). No site é a lista "Zebras" da seção #atuacoes (URL `lista=zebras`; `zebrasComLuta` junta com lutas.json pela
data + nomes; filtros de período/categoria/estilo do vencedor/método).

## Índice de Cartel (desde 2026-11-22)
`src/cartel.py` (`montar_cartel(dados_lutas)`, entrada = o dict de lutas.json; chamado por `exportar_lutadores` e por
`python -m src.cartel`, que regenera dados/cartel.json a partir de dados/lutas.json, sem data/). Mede QUEM o lutador
venceu, não como lutou. Força do adversário = 0,75 × Elo na véspera + 0,25 × maior Elo dele dali em diante (decisão do
usuário: "misto"), com AJUSTE DE ÉPOCA a partir de 2001: soma (elite masculina do último ano − elite do ano da luta);
elite = Elo médio de quem estava no top 5 (lado[10]) em média móvel de 3 anos, medida à parte para mulheres
(`lutadoras`: quem lutou em categoria Women's; peso casado entre elas conta como feminino). Pontos: vitória =
dificuldade (chance da força vencer Elo 1600), derrota = −(1 − dificuldade), empate = metade; cinturão ×1,25 (não final
do TUF), KO/finalização ×1,1, dividida/majoritária ×0,75; DQ e NC fora. Visões: Qualidade = soma/(lutas+2), Longevidade
= soma, Auge = melhor janela de 10 lutas ÷ 10, Geral (padrão do site, `anexar_geral`) = média dos z das três, por gênero,
só quem tem as três (correlação entre as visões no top 100: 0,53–0,69, por isso pesos iguais); mín. 8 lutas (10 no Auge); homens e mulheres separados. O Elo reproduz
exatamente o de previsao.json. Site: seção `#cartel` de interativo.html (`js/cartel.js`, carregado depois de
interativo.js, que chama `iniciarCartel()` e `parametrosCartel(p)`; URL cv/cg/cc/ca/ct; estado inicial lido ao carregar
o script porque a página reescreve a URL antes de cartel.json chegar); cartel exibido = o oficial de lutadores.json.
Explicação em sobre.html#cartel. Perfil (lutador.html): bloco "Qualidade do cartel" (`qualidadeDoCartel` em lutador.js)
com valor e posição nas 3 visões entre os do mesmo gênero (`posicaoNoCartel`, mesma ordem do ranking), trecho do auge,
vitórias sobre elite, força média, melhor vitória e pior derrota; sem o mínimo de lutas, só uma nota. Protótipo e debate (Khabib, Anderson, Gaethje) no Claude Doc "Índice de Cartel".

## Próximos passos / direção atual
Ordem combinada (2026-11-08) para o site profissional: 1 estrutura comum + 2 perfil (feitos, PR #4);
3 página de eventos (feita); 4 busca global (feita junto com 1); 5 análises do index em gráficos
interativos com filtro de período (feita); 6 acabamento (feito: favicon, og:tags, "atualizado em", página Sobre).
Projeto já é considerado pronto para uso em currículo como está. Trabalho
atual é por aprendizado. `index.html` segue com os PNGs fixos e linka para
`interativo.html`, a versão **interativa** (1ª versão):
- `python -m src.exportar` (na raiz, com o venv) regenera
  `dados/lutadores.json` a partir dos datasets limpos (resumo e por round). O JSON guarda
  TOTAIS por lutador (chaves curtas: n, w, l, d, nc, ko, subw, kd, sl, sa,
  tl, ta, tdl, tda, sub, ctrl, head, body, leg, dist, clinch, ground, dur)
  e, quando houver, dados para os cartões (`dados_fisicos`): cat (categoria
  da luta mais recente, ignorando peso casado), alt/env (cm inteiros), base,
  nasc ('AAAA-MM-DD'; a idade é calculada no navegador, na data de hoje);
  médias e percentuais são calculados no JS (`METRICAS` em
  `js/interativo.js`). Rodar de novo sempre que o dataset mudar.
- Comparador: 2 lutadores (datalist com autocomplete), cartões com cartel e
  um painel Chart.js por métrica (escalas diferentes, sem eixo único).
  Lista de sugestões própria (`ul.sugestoes` role=listbox, input role=combobox), no
  lugar do `<datalist>`, que abria os 964 nomes sem limite de altura: ~7 nomes visíveis
  (max-height 238px) com rolagem; `filtrarNomes` ignora acento/maiúscula e prioriza quem
  começa com o termo. `configurarCampoLutador` esvazia o campo no foco (nome vira
  placeholder) e restaura ao sair sem escolher; setas/Enter/Esc; mousedown com
  preventDefault na lista para o clique (e a barra de rolagem) não tirar o foco.
  Redesenha no evento `input` quando o texto bate com um nome. Cartões:
  categoria em PT (`CATEGORIAS`), cartel, e linha física (idade, altura,
  envergadura, base em PT via `BASES`; `linhaFisico`).
  Caixa "No papel" (`#no-papel`, `desenharNoPapel`/`linhasNoPapel`): quem é
  mais novo / tem mais envergadura e a taxa histórica de vitória de quem tem
  essa vantagem na mesma faixa, lida de `vantagens` no JSON
  (`{"idade": [[limite, pct, lutas], ...], "env": [...], "bases": [[a, b,
  vitorias_a, lutas], ...]}`, limite null = última faixa; bases com aviso de
  acaso quando o intervalo de Wilson inclui 50%, `intervaloWilson`), gerado por `historico_vantagens` em `src/exportar.py` com as faixas do
  gráfico 19 (`FAIXAS_VANTAGEM`). Oculta sem os 2 lutadores ou com o mesmo nos dois.
- Rankings: métrica + categoria + base + idade + mín. de lutas + top N, em TABELA (estilo app de
  resultados: posição, foto redonda ou iniciais (`avatar`), nome com categoria e anos de UFC
  (`identificacao`, `anosDeUfc`), barra proporcional ao 1º, valor, lutas, cartel; no celular só valor);
  clique/Enter na linha leva o lutador ao comparador (`levarAoComparador`). Cartões do comparador
  também têm foto e "UFC 2008–2024". No JSON: `anos` = [1º ano, último ano] da carreira inteira
  (`periodo_de_atividade`, igual em todos os períodos) e `foto` (de data/raw/fotos.csv, via `juntar_fotos`). Precisões exigem
  amostra mínima de tentativas (`requisito` em cada métrica). Filtro de
  categoria (`CATEGORIAS_RANKING`, sem peso casado, `naCategoria`): entra quem tem `l.cat` (categoria da luta
  mais recente) igual OU `LUTAS_NA_CATEGORIA` (3)+ lutas nela na carreira (`l.porCat`, contado de lutas.json em
  `anexarNotas`; 2026-11-09: Holloway sumia do pena/leve por 1 luta no meio-médio). Médias usam todas as lutas.
  Desempate: métricas com `total: true` (vitórias, KO, sub, KD) por MENOS
  lutas, como nos PNGs; médias/taxas por MAIS lutas; depois nome.
  Filtro de base (`BASES_RANKING`, usa `l.base`) e de faixa de idade
  (`FAIXAS_IDADE`: ate25/26a30/31a35/36mais, idade de HOJE via `idade(l.nasc)`,
  como nos cartões; quem não tem nascimento sai quando filtrado).
- Round a round (`#rounds`): cada lutador no JSON tem `r` =
  `[[round, rounds, sl, sa, tdl, tda, ctrl, kd], ...]` (lista compacta,
  ordem fixa em `COLUNAS_ROUND` de `src/exportar.py` e em `roundsDe` no JS —
  mudar os dois juntos). Linha dos 2 lutadores do comparador + média geral
  tracejada; métrica em `METRICAS_ROUND`, na URL como `rm`. Tooltip mostra
  quantos rounds entram em cada média (4º/5º têm amostra pequena).
- Dispersão volume × precisão (`#dispersao`): mesmo recorte do PNG (4+
  lutas, volume por minuto). Os 2 lutadores do comparador aparecem
  destacados (azul/vermelho, com nome) — `desenharComparador` chama
  `desenharDispersao`, então link compartilhável também destaca. Plugin
  `guiasDispersao` desenha medianas, quadrantes e nomes. Clique leva ao
  comparador; destacado com <4 lutas aparece com aviso na nota.
- Link compartilhável: o estado vai para a URL (`?a=&b=&m=&min=&top=&rm=&cat=&base=&idade=`; `cat`, `base` e `idade` só se filtrados, via
  `history.replaceState`, sem poluir o histórico) e é lido na abertura por
  `lerEstadoDaUrl` (valores inválidos caem em `PADROES`). Botões "Copiar
  link" por seção (âncora `#comparador` / `#ranking`); título da aba mostra
  "A × B". Se entrar um parâmetro novo, atualizar ler/atualizar juntos.
- **Filtro de período** (`#periodo`, no topo, vale para a página toda): um JSON por período,
  gerados juntos por `exportar_lutadores` a partir de `PERIODOS` em `src/exportar.py`
  (tudo → `dados/lutadores.json`; moderno → `lutadores_moderno.json`, desde 2001; recente →
  `lutadores_recente.json`, últimos 3 anos a partir de hoje). `PERIODOS` no JS tem as mesmas
  chaves (mudar os dois juntos). `trocarPeriodo` busca o arquivo, `aplicarDados` troca a base e
  refaz médias gerais; na URL como `p` (só se diferente de tudo).
  Cada lutador tem também `ne` (lutas com estatísticas) e `de` (duração delas): lutas antigas sem
  estatísticas contam no cartel (`n`), mas médias por luta/minuto, dispersão e o "mín. de lutas"
  das métricas com `estat: true` usam `ne`/`de` (`lutasComEstat`, `duracaoComEstat`).
- **Cache**: o GitHub Pages guarda arquivos por ~10 min. A tag do script em
  `interativo.html` tem `?v=N`: AUMENTAR o N a cada mudança em
  `js/interativo.js`. O JSON é buscado com `cache: "no-cache"` (sempre
  revalida), então regenerá-lo não exige mudar versão.
- Testes no Chrome em segundo plano: animações e eventos do Chart.js ficam
  pausados (barras com largura 0, cliques ignorados) e a área de
  transferência é negada — não é bug do site; testar a lógica chamando
  `chart.options.onClick(...)` ou com a janela em primeiro plano.
- Chart.js 4.4.1 via jsdelivr; plugin próprio `valoresNaPonta` escreve o
  valor na ponta da barra (mesmo padrão dos PNGs).
- Testar localmente com `python -m http.server` (o `fetch` do JSON não
  funciona abrindo o HTML direto do disco). Subir o servidor como tarefa em
  segundo plano própria: lançado com `( ... &)` dentro de outro comando ele
  trava e o `fetch` do JSON fica pendente no Chrome.
- Textos sobre lutadores no JS: formas neutras ("tem 3 anos a menos", "quem é
  mais novo"), porque há lutadoras no mesmo comparador.
