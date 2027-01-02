# Lendas do Sertão 3D

Segunda versão do **Lendas do Sertão Bullet Heaven**, em 3D (Three.js):
6 heróis do folclore, 12 inimigos, 4 chefes, 5 fases, 9 armas + evoluções
+ união, passivas e mapa quase infinito. Sobreviva 10 minutos.

- Jogue: https://houzado.github.io/lendas-do-sertao-3d/
- Versão 2D original (intacta): https://houzado.github.io/lendas-do-sertao/
- Controles: WASD/setas, mouse arrastando ou toque e arraste em qualquer
  lugar da tela (joystick flutuante transparente, igual ao 2D); armas
  atacam sozinhas. P/Esc pausa, M som, 1/2/3 escolhe no level-up.

## O que é 3D de verdade aqui

Nada de recorte/billboard 2D: cenário, inimigos, chefes e armas são
objetos 3D procedurais com volume e animação de membros. Os **6 heróis
são modelos 3D de verdade** gerados no Meshy a partir das artes aprovadas
(Saci de gorro/cachimbo e **uma perna só** pulando, Curupira de cabelo de
fogo, Caipora montada no porco-do-mato, Iara de cauda ondulante, Negrinho
montado no cavalo com a vela na mão, Boitatá serpente de fogo),
decimados para celular (~14–19 mil triângulos, textura 512, ~350–480 KB
por herói, carregados sob demanda) com animação procedural no corpo todo
(pulo/galope/ondulação/serpenteio) e foto de perfil 3D no menu.

## Refino "PS4" (máximo viável em web/celular)

- **Câmera estável**: offset fixo + mola criticamente amortecida no foco.
  Sem look-ahead pela direção, sem FOV dinâmico e sem screen shake — eram
  eles que deslocavam a câmera a cada toque/mudança no controle. FOV fixo,
  aceleração suave do personagem.
- **Iluminação PBR**: IBL procedural por fase (PMREM de céu/chão/sol
  sintéticos), sol + rim + fill, sombras PCFSoft mais nítidas, ACES com
  exposição e grade de cor por fase, god rays/flare fake, vento na
  vegetação via shader.
- **Materiais**: smooth shading (sem faceta de low-poly), grão fino
  procedural em shader (albedo + rugosidade + AO aproximado), chão 1024
  com normal map real (Sobel), roughness map e bump por fase, água física
  com clearcoat e reflexo do ambiente, brilhos emissivos acima de 1.
- **Qualidade adaptativa automática** (pixel ratio, sombra,
  partículas, grade) medindo FPS real — o refino não pode travar o celular.
- **Mais polígonos com LOD de verdade**: heróis/chefes/armas em alta
  (esferas 22×16, membros em cápsula, pescoço/ombros/gola/orelhas/
  sobrancelhas/dedos, barra do shorts, fivela), horda em média; props
  próximos com geometria orgânica deslocada (copa/pedra sem cara de bola
  lisa), raízes, copa e arbustos mais cheios, grama mais densa; longe,
  horizonte e nuvens em LOD baixo, e a qualidade Econômica derruba os
  props para o LOD baixo também. Terreno 96×96 com micro-relevo visual,
  cor por vértice e textura repetindo mais fina perto do jogador.
- **Saci pulando de verdade**: uma perna só (outro lado só o shorts, sem
  joelho/coto), ciclo de salto com antecipação/agachamento, voo em arco
  com a perna recolhida, aterrissagem com squash, sombra encolhendo no
  ar e avanço concentrado no voo — sem deslizar com o pé no chão.

## Adaptação ao visual Meshy (ciclos testar→corrigir)

O jogo foi adaptado aos modelos novos, não só colado: heróis maiores com
anel dourado sob o jogador, câmera mais perto (offset fixo, sem
deslocamento), material Meshy fosco/vibrante com brilho próprio, luz e
exposição mais quentes em todas as fases, chão/props mais saturados
(mata/águas clareados, overlay reduzido), inimigos clareados e
proporcionais, efeitos de arma mais saturados/legíveis e UI quente com
perfis 3D maiores no menu. Testado em ciclos com screenshots desktop e
mobile (menu + jogo), sem erros de console; o arquivo único
`lendas-do-sertao-3d.html` embute Three.js + GLBs/perfis (base64) e o
`index.html` carrega só o herói escolhido de `assets/heroes/`.

## UX de bullet heaven mobile

HUD mínimo e legível (safe-area, números tabulares), objetivo sempre
visível (próximo chefe/sobrevivência), minimapa circular, indicadores de
chefe/elite fora da tela, números de dano, pulso de XP, alerta de vida
baixa, botão de pausa tocável, level-up com etiqueta
(NOVA ARMA/MELHORIA/EVOLUÇÃO/UNIÃO/PASSIVA) e escolha por toque ou tecla,
hitstop sutil em elite/chefe (sem mexer na câmera).

## Ajustes de gameplay (local, aguardando modelos novos)

- **Colisão de cenário**: árvores, palmeiras, pedras, cactos, cercas,
  capela/altar/poço/pilares (paredes) e água bloqueiam jogador e inimigos,
  com deslizamento ao encostar. Iara nada na água; Espírito das Águas e
  Boto também. O deque da lagoa continua caminhável. Flechas param em
  tronco/parede.
- **Dano**: ao tomar dano, o jogador fica **invencível por 1 segundo**
  (anel pulsante sob o personagem).
- **Caipora**: arma inicial agora é **Flecha da Caipora** (🏹, rápida e
  perfurante); evolução **Chuva de Flechas da Mata** (leque perfurante +
  chuva de flechas sobre a horda). União Encanto da Mata = Sinfonia das
  Águas + Chuva de Flechas.
- **Seleção limpa**: só personagens, fases e botão de jogar — sem título
  nem texto explicativo. Modo de teste (`TEST_MODE`): todos os personagens
  e fases liberados por enquanto.

## Assets externos

**Modelos 3D animados do folclore brasileiro por Lucas Correa
(@CorreaLucas no Sketchfab), licença CC BY** — crédito: Lucas Correa.
31 modelos em `assets/models/*.glb` (6 heróis, inimigos, chefes e props
de cenário: oca, açaizeiro, mandioca, guaraná), otimizados para celular
(decimados, textura 256–512, só animação de movimento + idle).
Heróis anteriores gerados com **Meshy** (CC BY 4.0) seguem em
`assets/heroes/*.glb` como reserva. Armas e parte do cenário/inimigos
seguem procedurais refinados com IBL/PBR/normal map.

## Baús e bestiário

Baús de power-up dourados e brilhantes (feixe de luz, anel pulsante,
indicador no minimapa e na borda da tela) surgem durante a partida e
sempre caem de elites/chefes: cura total, +dano, ímã de gemas, bomba,
nível grátis ou velocidade. O **bestiário** (📖 no menu/pausa) traz
todas as lendas do jogo com explicação completa e modelo 3D girando.

## Ressalvas honestas

Não é PS4/Unreal de verdade — é o teto viável em navegador de celular:
heróis Meshy estilizados sem rig (animação procedural, não mocap),
bloom e
god rays são fakes aditivos (sem UnrealBloomPass/SSAO, que derrubariam o
FPS mobile), evolução direto no nível 5 sem
exigir passiva parceira, sem loja/unlocks (baús de power-up e bestiário entraram), balanceamento por
simulação. Performance real é o veredito jogando no aparelho, com a
qualidade automática segurando a queda.

## Revisão de polimento (2027-01-02)
- Fogo, vento, névoa e água translúcidos com blending aditivo.
- Conjuração sincronizada: herói pulsa e emite partículas ao disparar flecha/pulso/projétil.
- Rajadas de vento no cenário (vegetação + partículas), baús brilhantes, bestiário completo.
- Modelos 3D: Lucas Correa (Sketchfab), CC BY.
