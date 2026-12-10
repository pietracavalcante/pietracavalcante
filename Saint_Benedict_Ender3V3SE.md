# São Bento — configurações para Ender 3 V3 SE (acabamento liso)

Arquivo: `Saint_Benedict.stl` (100 mm de altura, base de ~53 mm, já apoiado na mesa).
Malha verificada: fechada, sem erros. Não precisa reparar nem suavizar.

Funciona no **Creality Print**, no **OrcaSlicer** (perfil "Creality Ender-3 V3 SE 0.4 nozzle") e no **Cura**.
Os nomes abaixo são os do Orca/Creality Print. Os do Cura estão entre parênteses.

## Qualidade (contra os "degraus")
| Configuração | Valor |
|---|---|
| Altura de camada | **0,08 mm** (ou 0,12 mm se quiser metade do tempo) |
| Primeira camada | 0,2 mm |
| Altura de camada variável | desligada |
| Paredes (Wall line count) | **3** |
| Gerador de parede | Arachne |
| Ordem das paredes | interna → externa |
| Camadas de topo / fundo | 10 / 6 |
| Enchimento | 15 %, **gyroid** |

## Velocidade e aceleração (contra as "ondulações")
A V3 SE é uma impressora de mesa móvel (bed slinger) e não tem calibração automática de input shaping. Por isso, velocidade baixa na parede externa é o que mais ajuda.

| Configuração | Valor |
|---|---|
| Parede externa | **40 mm/s** |
| Parede interna | 80 mm/s |
| Enchimento | 120 mm/s |
| Topo / fundo | 60 mm/s |
| Perímetros pequenos | 50 % |
| Aceleração da parede externa | **800 mm/s²** |
| Aceleração das demais | 2000 mm/s² |
| Aceleração de deslocamento | 2500 mm/s² |
| Jerk / junction deviation | padrão do perfil |
| Desacelerar em balanços (overhang) | ligado |

## Costura (seam)
- Posição: **Atrás (Back)**. Antes de fatiar, gire a estátua para que as costas fiquem voltadas para trás (+Y).
- Orca: Scarf seam → "Contour" ("External" em algumas versões).

## Suportes
| Configuração | Valor |
|---|---|
| Tipo | **Árvore orgânica** (Orca: Tree organic / Cura: Tree) |
| Ângulo | 30° |
| Distância Z do topo | 0,2 mm |
| Distância XY | 0,4 mm |
| Somente na mesa | desligado (o braço e o cajado precisam de apoio) |

## Filamento (PLA)
| Configuração | Valor |
|---|---|
| Bico | 205–210 °C |
| Mesa | 60 °C |
| Ventoinha | 100 % a partir da camada 3 |
| Tempo mínimo de camada | 8 s |
| Retração | 0,8 mm a 40 mm/s (extrusora direta) |
| Z-hop | 0,2 mm |

## Antes de imprimir
1. Faça o auto-nivelamento (CR Touch) e ajuste o Z-offset.
2. Confira se as correias X e Y estão bem esticadas e se as rodinhas não têm folga. Correia frouxa também causa ondulação.
3. Se der, calibre o fluxo e o pressure advance (linear advance) no Orca, em Calibração.
4. Coloque a impressora numa superfície firme. Mesa que balança transfere vibração para a peça.

Tempo estimado: algo como 12–18 h a 0,08 mm (6–9 h a 0,12 mm). Confira no fatiador.

Para um acabamento realmente liso, de "loja", lixe depois de impresso (400 → 800 → 1200) e passe primer em spray.
