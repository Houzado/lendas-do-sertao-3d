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

Nada de recorte/billboard 2D: cenário, personagens e armas são objetos 3D
procedurais com volume, animação de membros e identidade de cada lenda
(Saci de gorro/cachimbo e **uma perna só**, Curupira de cabelo de fogo e
pés virados, Caipora com lança e porquinho, Iara de cauda ondulante,
Negrinho montado no cavalo, Boitatá serpente de fogo, chefes maiores).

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
- **Qualidade adaptativa** Automática/Alta/Econômica (pixel ratio, sombra,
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

## UX de bullet heaven mobile

HUD mínimo e legível (safe-area, números tabulares), objetivo sempre
visível (próximo chefe/sobrevivência), minimapa circular, indicadores de
chefe/elite fora da tela, números de dano, pulso de XP, alerta de vida
baixa, botão de pausa tocável, level-up com etiqueta
(NOVA ARMA/MELHORIA/EVOLUÇÃO/UNIÃO/PASSIVA) e escolha por toque ou tecla,
opção de texto maior, hitstop sutil em elite/chefe (sem mexer na câmera).

## Assets externos: pesquisados, nenhum usado

Foram verificadas fontes gratuitas com licença clara — Poly Haven (CC0:
HDRIs, texturas PBR e modelos realistas), Kenney (CC0: kits low-poly) e
Quaternius (CC0 na maioria dos packs: personagens/animais low-poly
animados). Nenhum modelo externo entrou: não existe Saci/Curupira/Iara
prontos nessas bibliotecas, modelo genérico quebraria a identidade das
lendas e o estilo low-poly delas regrediria o visual; os props realistas
do Poly Haven são pesados para horda no celular e destoariam dos
personagens. O caminho foi refinar o procedural com as técnicas acima
(IBL/PBR/normal map), que é o que aproxima do visual de console sem
depender de download nem de licença de terceiros. Se um dia entrarem
assets externos, serão só CC0/CC-BY com crédito aqui.

## Ressalvas honestas

Não é PS4/Unreal de verdade — é o teto viável em navegador de celular:
modelos estilizados procedurais (não esculturas fotorrealistas), bloom e
god rays são fakes aditivos (sem UnrealBloomPass/SSAO, que derrubariam o
FPS mobile), props do cenário sem colisão, evolução direto no nível 5 sem
exigir passiva parceira, sem baú/loja/bestiário/unlocks, balanceamento por
simulação. Performance real é o veredito jogando no aparelho, com a
qualidade automática segurando a queda.
