# Revisão técnica — PROJECT LAST STORM

## Diagnóstico direto

Os dois arquivos entregues são protótipos de navegador. O primeiro é top-down; o segundo desenha uma cena 3D com primitivas do Three.js. Nenhum dos dois é um jogo AAA, usa Unreal Engine, importa personagens e ambientes profissionais, nem contém simulação física realista. A crítica do usuário procede.

O protótipo 3D agora inclui cópias locais do Three.js e dos loaders em `vendor/`, além dos modelos glTF em `vendor/scene-assets.js`. O jogo abre sem conexão à internet se a pasta `vendor` ficar ao lado do HTML. Os personagens, árvores, carro, estruturas e itens vêm do pacote Toon Shooter de Quaternius, publicado como CC0 no Poly Pizza; a cena ainda mistura esses modelos com blocos geométricos próprios.

## Defeitos confirmados e correções aplicadas

- **Pulo repetido ao manter Espaço pressionado:** o código tratava a tecla como estado contínuo, causando novos pulos assim que o personagem aterrissava. Agora o pulo usa o evento de pressionar a tecla e integra a altura vertical frame a frame. Veja [project-last-storm-3d.html](project-last-storm-3d.html), linhas 72 e 81.
- **Bots não perdiam vida fora da zona:** a tempestade só causava dano ao jogador. Os bots agora recebem dano fora do círculo. Veja a linha 76.
- **Tiros atravessavam objetos:** tiros eram resolvidos por proximidade do alvo, sem testar obstáculos. Agora a trajetória testa árvores, rochas e coberturas construídas. Edifícios do cenário ainda não têm colisores completos. Veja as linhas 56, 61 e 62.
- **Custo desnecessário de sombras:** as 340 peças decorativas de grama participavam do mapa de sombras. Desativei a geração e recepção de sombra nelas. Veja a linha 41.
- **Sem painel de opções:** adicionei menu acessível no lobby e na pausa, com predefinições, escala de resolução, sombras, vegetação, sensibilidade do mouse, limite de quadros e persistência local das opções.
- **Dependência externa para iniciar:** a biblioteca Three.js foi baixada para a pasta local do jogo; não precisa mais de rede para carregar o renderizador.
- **Círculo de zona virava um plano azul gigante:** a escala da geometria do torus usava o eixo errado. Corrigi o raio horizontal e removi a parede translúcida que cobria a câmera; também deixei uma área inicial sem árvores para não nascer dentro de folhagem.

## O que ainda está errado ou incompleto

### Gráficos

- Personagens de operadores, árvores e alguns props usam modelos glTF CC0. O lobby oferece 11 visuais selecionáveis e mostra uma prévia 3D. Quatro visuais animais agora usam corpos bípedes procedurais próprios, com cabeças, caudas, roupas em camadas, botas, luvas e detalhes por espécie; a mesma escolha equipa o personagem do jogador na partida. Outros quatro visuais recolorem os modelos de operador existentes. Os animais são feitos com geometria simples do Three.js e não têm malhas, rigging ou texturas externas detalhadas. A silhueta CSS serve de alternativa se a prévia WebGL falhar. Casas, terreno, rochas e parte das armas ainda usam formas simples; isso melhora a leitura visual, mas não cria qualidade AAA.
- O terreno é um plano. A água é uma forma plana, sem ondas, reflexos ou interação.
- Não há Nanite, Lumen, vegetação animada pelo vento, iluminação volumétrica, pós-processamento de nível AAA ou ciclo de clima implementado.
- A grama decorativa usa instancing. A ilha ainda não tem LOD para todos os assets, streaming de mundo ou profiling em diferentes GPUs.
- As opções controlam custo e resolução; elas não criam assets de alta qualidade. A cena combina modelos glTF com geometria procedural simples.

### Física e colisões

- Não há motor de física. A movimentação altera posições manualmente e usa testes circulares aproximados; não há Character Movement Component, cápsulas de colisão confiáveis, fricção, massa, aceleração física ou resposta de impacto.
- Os tiros são hitscan com um traço visual curto, não projéteis balísticos. Não há queda pela gravidade, penetração, ricochete ou simulação de recuo da arma.
- A colisão de cenário cobre árvores, rochas e algumas coberturas do jogador, mas não representa as paredes das casas. Os personagens também não colidem entre si e bots não usam NavMesh, então ainda podem ficar presos em obstáculos complexos.
- Veículos, destruição física e tecidos não estão implementados.

### Estrutura do jogo

- Há 11 bots locais. Não existem 100 jogadores, servidor autoritativo, replicação, matchmaking, antitrapaça ou partidas online.
- Os bots usam IA local heurística: selecionam alvos entre jogador e bots vivos, priorizam alvos visíveis, trocam entre rifle, sniper e escopeta conforme a distância, tentam contornar obstáculos, avançam/flanqueiam/recuam, procuram cura e abrigo quando feridos e reagem ao limite da zona. A percepção é recalculada em intervalos curtos para reduzir custo. Eles ainda não usam NavMesh, planejamento global ou aprendizado e podem ficar presos em geometrias complexas; portanto, não equivalem a bots de produção competitiva.
- O lobby oferece 11 visuais persistidos no navegador. A seleção atualiza a prévia 3D e o personagem do jogador ao iniciar/reiniciar a partida. Quatro trajes são personagens animais bípedes completos, montados por geometria procedural, com roupas, acessórios e caudas por espécie; os bots continuam usando os operadores glTF.
- Verifiquei a build no Chromium headless: carreguei e alternei as 11 opções, confirmei a seleção salva, iniciei a partida com uma skin animal e conferi os 12 sobreviventes (jogador + 11 bots). Para áudio, selecionei Rock, Trap e Funk, confirmei que cada um gerou vozes/percussão e ficou salvo, e iniciei uma partida sem erros de JavaScript. O teste não mede desempenho em uma placa de vídeo real nem a qualidade sonora em alto-falantes físicos.

## Caminho para atender ao pedido

Para chegar a um protótipo 3D sério, a próxima base deve ser um projeto Unreal Engine 5, com personagem usando `CharacterMovementComponent`, colisões físicas, Enhanced Input, câmera de terceira pessoa, armas com trace/projétil explícito, bots em NavMesh e multiplayer dedicado autoritativo. Depois entram assets próprios ou licenciados, materiais PBR, iluminação e ambiente validados na máquina-alvo.

Este ambiente não forneceu a Unreal Engine nem assets 3D profissionais, então os arquivos atuais não podem ser transformados em qualidade AAA apenas com ajustes de CSS ou com mais primitivas. A cena Three.js é adequada somente como protótipo de lógica descartável, não como entrega visual final.


## Revisão do combate e da câmera

- O arsenal agora contém AK-47, escopeta, rifle de precisão e pistola. As teclas `1–4` trocam a arma; cada uma mantém carregador e reserva próprios, com cadência, alcance, dano e dispersão diferentes. A coleta de munição abastece a arma selecionada.
- Segurar o botão direito ativa a mira ao ombro, reduz o campo de visão conforme a arma e troca o retículo. Soltar o botão volta ao enquadramento normal; sem mirar, o enquadramento anterior foi restaurado.
- O botão esquerdo dispara hitscan com traçadores curtos e clarão no cano. Escopeta espalha vários projéteis hitscan. A câmera fica estável durante disparos e dano; o carregador recarrega conforme a capacidade da arma. Os bots selecionam armas de acordo com o alcance do alvo.
- O raio de tiro acompanha a direção central da câmera enquanto mira. O modo sem mira usa novamente o enquadramento anterior.
- Limites mantidos: não há balística de projéteis, animação de recarga, áudio de arma, mira óptica dedicada, física real de recuo nem colisões completas de cenário. O jogo continua sendo um protótipo estilizado de navegador, sem simulação física realista ou qualidade AAA.

## Trilha sonora

- A trilha é sintetizada em tempo real com Web Audio e tem estilos selecionáveis: rock energético (riffs distorcidos e bateria), trap (808, hi-hat em subdivisões rápidas e viradas) e funk brasileiro (baixo sincopado, batida dançante e cortes de guitarra). O padrão é rock. Pausa, vitória e derrota alteram a intensidade/harmonia; o volume (0–100%) e o estilo ficam salvos nas configurações.
- Consultei referências instrumentais no YouTube para ritmo e timbre: [rock de ação](https://www.youtube.com/watch?v=aDb8Hqs_198), [trap instrumental](https://www.youtube.com/watch?v=F9EIien3SrA), [funk carioca](https://www.youtube.com/watch?v=7Ozbi2jG0KA) e [baixo slap funk](https://www.youtube.com/watch?v=_Iw7dkteKHw). O jogo não baixa nem toca essas gravações; os instrumentos são sintetizados localmente.
- O navegador exige uma interação antes de liberar áudio, então a trilha começa quando o usuário abre Configurações ou inicia a partida. Efeitos sonoros de arma, passos e ambiente continuam pendentes.


## Ajustes solicitados nesta revisão

- O enquadramento sem mira voltou à distância e altura anteriores. A câmera não dá tranco ao disparar nem ao receber dano; a mira com zoom ao ombro segue ativa como antes.
- Alcances hitscan ampliados para AK-47 (255), escopeta (85), rifle de precisão (460) e pistola (180) unidades do mapa. A escopeta continua com maior dispersão; o rifle de precisão tem o maior alcance.
- A madeira agora usa colisão retangular alinhada à rotação da parede. Ela bloqueia passagem através da parede, sem criar uma caixa larga que prendia o jogador depois de construir.


## Ajuste de mira e alcance

- Sem ADS, a câmera mira para o terreno à frente, deixando o personagem abaixo e à esquerda do retículo. No ADS, a câmera vai ao ombro direito e mantém o retículo livre à frente do personagem. O traço hitscan parte do cano e atravessa o ponto indicado pelo retículo.
- Alcances de jogo ampliados: AK-47 600, escopeta 180, rifle de precisão 1.000 e pistola 420 unidades. A ilha tem cerca de 442 unidades de largura, então AK e sniper conseguem cruzá-la; paredes, árvores e rochas continuam bloqueando tiros.
