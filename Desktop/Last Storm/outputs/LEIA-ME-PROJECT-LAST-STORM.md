# PROJECT LAST STORM — build jogável

## Abrir

Extraia o arquivo `project-last-storm-pacote.zip` para uma pasta e abra `project-last-storm-3d.html` no Chrome ou Edge. Mantenha a pasta `vendor` ao lado do HTML. A build não precisa de internet.

## Capa 3D

Abra `capa-project-last-storm.html` no Chrome ou Edge, mantendo a pasta `vendor` junto dela. A cena usa os modelos locais dos personagens e do cenário, com Three.js, título em geometria 3D, luzes, sombras e efeitos de tempestade. `print-capa-project-last-storm.png` é a captura da capa renderizada.

## Controles

- `W A S D`: andar; `Shift`: correr; `Espaço`: pular
- Mouse: mover a câmera; botão direito: mirar com zoom; clique esquerdo: disparar; `R`: recarregar
- `1` a `4`: alternar entre AK-47, escopeta, sniper e pistola (munição separada por arma)
- `E`: coletar; `Q`: construir cobertura; `Esc`: pausar

Ao mirar com o rifle de precisão, aparece a luneta circular. A retícula fica vermelha quando um bot está alinhado e sem obstáculo na linha de tiro. O contador de FPS aparece no canto superior esquerdo durante a partida.

## Configurações

No lobby, abra **Configurações**. Também é possível ajustar durante uma partida pelo menu de pausa. A build oferece predefinições de desempenho/equilibrada/qualidade, escala de resolução, sombras, vegetação, sensibilidade do mouse, volume da música e limite de FPS. As opções são salvas localmente no navegador.

## Música

A trilha original é sintetizada em tempo real no navegador. Em **Estilo musical**, escolha **Rock energético** (padrão), **Trap** ou **Funk brasileiro**; cada opção tem ritmo e timbres próprios. O rock usa riffs distorcidos, o trap usa subgrave 808 e viradas de chimbal, e o funk usa baixo sincopado com batida dançante. A partida fica mais intensa, e pausa/vitória/derrota recebem variações. Ajuste **Volume da música**; 0% silencia e o valor fica salvo. A trilha começa após clicar em **Configurações** ou **Jogar**, como exigem os navegadores. O áudio do YouTube não é incorporado; a música do jogo é sintetizada pelo próprio protótipo. Efeitos de armas e áudio espacial ainda não estão implementados.

Referências instrumentais consultadas: [rock de ação sem vocais](https://www.youtube.com/watch?v=aDb8Hqs_198), [trap instrumental com 808 e hi-hats](https://www.youtube.com/watch?v=F9EIien3SrA), [funk carioca instrumental](https://www.youtube.com/watch?v=7Ozbi2jG0KA) e [groove funk com baixo slap](https://www.youtube.com/watch?v=_Iw7dkteKHw). Servem como direção de ritmo e timbre; nenhuma dessas gravações é usada no jogo.

## Lobby e visuais

No lobby, escolha entre 11 visuais, incluindo os trajes animais **Raposa de Brasa**, **Lobo da Neve**, **Urso Polar** e **Tigre Tempestade**. A escolha atualiza a prévia 3D, fica salva neste navegador e é aplicada ao personagem da partida. Cada traje animal usa um corpo bípede 3D procedural com cabeça e cauda da espécie, roupa em camadas, botas, luvas e acessórios próprios; o tigre também tem listras, e o urso usa detalhes de parka. As quatro variações anteriores continuam usando paletas de materiais nos modelos de operador. Os animais são construídos com geometria simples do Three.js, não são modelos externos detalhados nem têm texturas artesanais. A silhueta CSS é usada se a prévia WebGL não puder iniciar.

## Dependências e assets

- Three.js 0.150.1, com licença MIT em `vendor/THREE-LICENSE.txt`.
- GLTFLoader e SkeletonUtils 0.147.0, exemplos Three.js, com licença MIT.
- Personagens, árvores, veículos, armas e props do Quaternius Toon Shooter Game Kit, CC0 1.0; fonte e notas em `CREDITOS-ASSETS.txt`.

## Estado real

Esta é uma build de protótipo 3D estilizada. Inclui lobby reformulado, 11 visuais selecionáveis, 11 bots locais com IA heurística (alvo, distância, cobertura, cura e zona), coleta, quatro armas selecionáveis com mira ADS, disparo hitscan com espalhamento e alcance ampliado, zona, cobertura, opções gráficas e trilha musical original com volume configurável. Os bots podem atacar outros bots e o jogador. Ainda usa terreno e colisões simplificados; a IA não usa NavMesh nem aprendizado, e o jogo não é AAA, não tem motor de física realista nem multiplayer. Leia `REVISAO-PROJECT-LAST-STORM.md` para a análise técnica.
