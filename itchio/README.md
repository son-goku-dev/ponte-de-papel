# Ponte de Papel — material da página do itch.io

Material produzido a partir do jogo real (Godot 4.8, kit Reino da
Feira), sem alterar gameplay nem balanceamento. O piloto de captura
fica em `../tools/itchio_capture.gd` + `.tscn` (fora do build:
`itchio/*` e `tools/*` estão no `exclude_filter` dos dois presets
em `../export_presets.cfg`; export conferido com o mesmo conjunto
de 66 arquivos e o mesmo tamanho de `.pck` de antes, 762.464
bytes). Para recapturar: comandos no cabeçalho do
`tools/itchio_capture.gd`.

## Conteúdo

- `prompts-arte.md` — bíblia visual (paleta hex, Léo, Dona Marta,
  carrinho, barracas, o que evitar) e 7 prompts em inglês prontos
  para colar em outra IA de imagem, cada um com prompt negativo:
  capa com título e capa sem texto (630×500, gerar 1260×1000),
  banner da página (960×400, gerar 1920×800), arte de fundo/hero
  (2560×1440), ícone/avatar (1024×1024), key art vertical
  (1440×1920) e folha de personagens e props (1920×1080).
  A arte final ainda não foi gerada — são os prompts.
- `screenshots/` — 7 PNGs de gameplay real, 720×1280 cada,
  capturados rodando o jogo com piloto de desenho (eventos de
  mouse pelo `_input` do jogo, nada de mockup):
  1. `01-menu.png` — menu com título e seletor de rua;
  2. `02-desenho-da-ponte.png` — arco em andamento rumo à laranja
     dourada (rua 2);
  3. `03-travessia-tensao.png` — carrinho no meio da reta sem apoio,
     papel avermelhando sob as rodas (rua 4);
  4. `04-laranja-dourada.png` — instante de pegar a laranja dourada
     no topo do arco, com floater e confete (rua 2);
  5. `05-apoio-sob-a-lona.png` — ponte baixa com apoio até o anel da
     caixa, lona barrando o arco alto (rua 5);
  6. `06-rua-dificil-dois-apoios.png` — rua 12: fio de
     bandeirinhas, lona, vento e dois apoios;
  7. `07-vitoria-estrelas.png` — entrega com 3 estrelas (rua 4).
- `video/ponte-de-papel-gameplay.mp4` — 20,0 s, 720×1280, 30 fps,
  H.264 + AAC (áudio do próprio jogo), 2,8 MB. Gravado com o movie
  maker do Godot (`--write-movie`, 60 fps) e piloto automático
  desenhando de verdade. Roteiro: menu → rua 4 reta sem apoio
  avermelha, racha e o carrinho cai ("EITA, CAIU!") → revanche com
  arco sobre o fantasma tracejado pegando a laranja dourada →
  entrega de 3 estrelas → rua 5 ponte baixa com apoio sob a lona →
  entrega final.
- `video/ponte-de-papel-gameplay.gif` — mesmo clipe em GIF leve:
  20,0 s, 320×569, 10 fps, 1,8 MB (para embutir na descrição).

## Ainda falta

Conta no itch.io, localização EN do jogo/página e o zip padrão HTML5 (index.html na raiz, a partir de `build/publish/`).
