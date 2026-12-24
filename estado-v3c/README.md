# Moto Voz — estado-v3c (classes 6–8 por estado)

Complemento residencial do pacote completo de estado (decisão do
Jorge, 2026-12-24, "offline tudo junto"): vias **residential (6),
living_street (7) e service (8)** dos 27 estados, para o estado
baixado navegar e buscar em qualquer rua, sem download opcional
separado. Junta-se às vias principais (0–3) e ao complemento
estado-v2c (4–5).

## Fonte e licença

- Camada local OSM `2026-12-19-locais-1` (extrato Geofabrik do
  Brasil, dados © OpenStreetMap contributors, licença **ODbL 1.0**,
  https://www.openstreetmap.org/copyright), OSM até
  `2026-12-19T21:20:56Z`. Mesma fonte do estado-v2c.
- `service` já vem sem `parking_aisle`/`driveway`/`access`
  (excluídos na geração da camada local). Coordenadas a 5 casas
  decimais, mesma chave de fusão por coordenada dos outros pacotes.
- Versão deste conjunto: `2026-12-24-estado-v3-1`, gerado em
  2026-12-24. Atribuição OpenStreetMap/OpenFreeMap nunca remover.

## Arquivos

- `manifest.json` — contrato do aplicativo:

  ```json
  {"version":"2026-12-24-estado-v3-1","generated":"2026-12-24",
   "format":"mv2","formatVersion":2,"baseDate":"2026-12-19",
   "baseVersion":"2026-12-19-locais-1","source":"OpenStreetMap...",
   "minAppVersion":325,
   "states":{"RJ":{"ways":211346,"bytes":<partes+índice>,
     "parts":[{"file":"rj-0.mv2.b64","bytes":<arquivo>,
               "sha256":"<sha256 do arquivo>",
               "bbox":[minLng,minLat,maxLng,maxLat],"ways":<vias>}],
     "index":{"file":"rj-index.json.gz.b64","bytes":<arquivo>,
              "sha256":"<sha256 do arquivo>","names":<nomes>}}}}
  ```

  **`bytes` e `sha256` são do arquivo `.b64` como baixado**
  (tamanho de download e integridade do arquivo) — diferente do
  manifesto estado-v2c, onde eram do binário MV2 cru. `bytes` da
  UF é a soma dos arquivos das partes + índice. Partes numeradas
  a partir de 0. `bbox` é a caixa real de todos os nós da parte
  `minAppVersion` é `325` (v309, a versão do app que lê o
  estado-v3c; app anterior não deve baixar este complemento).
  (para carregar só as partes que tocam o corredor da rota).

- `<uf>-<n>.mv2.b64` — parte geográfica: células da grade de
  0,45° (subdivididas quando densas) ordenadas pela curva de
  Hilbert e empacotadas por custo estimado; **não** são faixas de
  longitude. Conteúdo: base64 (linhas de 76) do gzip-9 do binário
  **MV2** (varint/delta, mesmo formato do estado-v2c e do
  `decodeMv2` do aplicativo):

  ```
  'MV2' | nomes: varint n, cada varint len + utf8 (names[0]="",
          SÓ os nomes usados nesta parte)
        | nós: varint n, deltas zigzag varint de (lngE5, latE5)
          ordenados por (lng, lat)
        | vias: varint n, cada: varint nomeIdx,
          byte flags|(classe<<2), varint qtdNós, varint 1º nó,
          deltas zigzag varint dos nós seguintes
  ```

  `flags`: 1=mão única/rotatória, 2=`oneway=-1`, 0=ambos.
  Vias deduplicadas por (nome, flags, classe, sequência de nós);
  nós deduplicados por coordenada exata. Partes vizinhas se
  fundem por coordenada, como nos outros pacotes. Guardar no
  aparelho a parte binária como baixada e decodificar só as do
  corredor (plano 2026-12-24) — nunca montar o estado inteiro.

- `<uf>-index.json.gz.b64` — índice de busca offline da UF:
  base64 do gzip-9 de JSON compacto

  ```json
  {"v":1,"uf":"RJ","version":"2026-12-24-estado-v3-1",
   "origin":[lngE5,latE5],"pointUnitE5":10,
   "names":[[nome, dlng, dlat, parte, ...], ...],
   "tokens":{token:[delta, delta, ...]}}
  ```

  - `names`: nomes únicos não-vazios das vias 6–8 da UF, ordenados
    pelo nome normalizado. Depois do nome, 1+ **pontos
    representativos** em triplas `(dlng, dlat, parte)`: um por
    agrupamento geográfico de ~0,09° onde o nome ocorre (a mesma
    "Rua São José" em cidades diferentes tem um ponto por cidade).
    O ponto é o nó do meio de uma via real daquele nome, em
    `(origin + d*pointUnitE5)/1e5` (precisão ~11 m); `parte` é o
    índice 0-based da parte `.mv2.b64` daquela via. Os pontos
    vêm ordenados por longitude (sem ordem de importância): o
    app escolhe o ponto mais próximo do piloto/destino.
  - `tokens`: token normalizado (minúsculas, sem acento, só
    `[a-z0-9]`) → índices em `names` codificados em **deltas**
    (primeiro valor é o índice, os seguintes são diferenças;
    expandir por soma acumulada). Palavras genéricas de
    logradouro (rua, avenida, estrada, travessa, alameda, praça,
    rodovia, via, beco, largo, caminho, servidão, viela, passagem,
    acesso, marginal, paralela, contorno, anel, linha, ramal,
    trecho, projetada, particular, municipal, vicinal e
    preposições/artigos) não viram token, salvo se o nome só tiver
    palavras genéricas ("Rua A" → token `a`). A consulta normaliza
    igual (inclusive removendo as genéricas da consulta), cruza
    os tokens e lê os pontos do nome — sem montar
    grafo nenhum. Número de casa continua fora (OSM sem numeração
    no pacote): destino no ponto mais próximo da rua.

## Totais reais desta geração

| UF | vias 6–8 | partes | partes (MB) | nomes no índice | índice (MB) | total UF (MB) |
|---|---:|---:|---:|---:|---:|---:|
| AC | 13.472 | 1 | 0,42 | 4.737 | 0,12 | 0,54 |
| AL | 56.692 | 2 | 1,73 | 12.505 | 0,32 | 2,05 |
| AM | 42.149 | 2 | 1,20 | 13.045 | 0,34 | 1,54 |
| AP | 8.406 | 1 | 0,27 | 2.685 | 0,07 | 0,34 |
| BA | 324.714 | 14 | 11,93 | 52.900 | 1,55 | 13,49 |
| CE | 171.905 | 7 | 6,44 | 29.104 | 0,74 | 7,18 |
| DF | 66.830 | 2 | 1,45 | 11.288 | 0,18 | 1,63 |
| ES | 73.483 | 3 | 2,31 | 19.130 | 0,54 | 2,85 |
| GO | 171.051 | 7 | 4,71 | 34.549 | 0,95 | 5,66 |
| MA | 123.533 | 7 | 5,48 | 15.509 | 0,48 | 5,96 |
| MG | 485.334 | 21 | 18,12 | 113.710 | 3,36 | 21,48 |
| MS | 59.226 | 4 | 1,64 | 16.888 | 0,48 | 2,12 |
| MT | 87.609 | 5 | 2,32 | 15.060 | 0,48 | 2,80 |
| PA | 105.681 | 6 | 3,49 | 19.895 | 0,57 | 4,07 |
| PB | 83.185 | 3 | 2,86 | 22.763 | 0,58 | 3,44 |
| PE | 182.546 | 7 | 6,34 | 40.092 | 1,07 | 7,42 |
| PI | 80.993 | 5 | 2,99 | 13.870 | 0,38 | 3,37 |
| PR | 232.885 | 8 | 7,15 | 58.179 | 1,79 | 8,94 |
| RJ | 211.346 | 8 | 6,96 | 53.748 | 1,43 | 8,39 |
| RN | 82.756 | 3 | 2,84 | 20.955 | 0,53 | 3,38 |
| RO | 32.114 | 3 | 1,10 | 7.068 | 0,20 | 1,30 |
| RR | 9.289 | 1 | 0,26 | 2.523 | 0,07 | 0,33 |
| RS | 244.660 | 9 | 7,66 | 54.000 | 1,64 | 9,30 |
| SC | 213.740 | 8 | 8,47 | 62.301 | 1,72 | 10,19 |
| SE | 38.520 | 2 | 1,19 | 12.176 | 0,32 | 1,51 |
| SP | 741.610 | 24 | 24,26 | 226.398 | 6,57 | 30,83 |
| TO | 40.140 | 3 | 1,34 | 7.344 | 0,21 | 1,56 |
| **Brasil** | **3.983.869** | **166** | **134,95** | **942.422** | **26,70** | **161,65** |

MB = 10⁶ bytes de arquivo `.b64` (download). O piloto baixa só o
estado da viagem; quem já tem o estado completo 0–5 baixa só este
complemento + índice, sem rebaixar principais, 4–5 nem mapa visual.

## Mão única e acesso privado (revisão J.A.R.V.I.S)

- **Mão única preservada**: `flags` da base local vai intacta no
  byte `flags|(classe<<2)` do MV2 (1=mão única/rotatória,
  2=`oneway=-1`, 0=ambos os sentidos) e o roteador do app já
  respeita as flags na montagem do grafo e no encaixe — rota
  não gera contramão a partir deste pacote.
- **Acesso privado excluído na base**: a camada local já nasceu
  sem vias `access=private|no`, `motor_vehicle=private|no` e
  `vehicle=no` (excluídas na geração de 2026-12-19), e `service`
  sem `driveway`/`parking_aisle`. Nenhuma via privada entra aqui;
  por isso o MV2 não precisa de campo de acesso.
- **O que a base não tinha** (perdido antes deste pacote, não
  inventado): restrições mais fracas que privado
  (`access=destination|customers|permissive|delivery` etc.)
  entraram como via comum, sem marcação; `oneway` com valores
  raros (`alternating`, `reversible`) virou mão dupla na base;
  `maxspeed`, superfície e demais tags não existem na camada
  local (só nome, flags e classe por via).

## Limites conhecidos

- Célula da camada local atribuída à UF pelo centro (mesma regra do
  estado-v2c): rua exatamente na divisa pode cair na UF vizinha; o
  encaixe de emergência de até 2 km continua como rede de segurança.
- No Norte esparso (AM/PA/AC/RR/RO/AP/MT) uma parte pode cobrir
  área grande com bbox larga — é leve em bytes e a bbox é honesta;
  decodificar a parte inteira continua barato.
- Mapa visual não ganha detalhe novo: a rua residencial entra na
  rota e na busca; o desenho aparece onde o mapa já tem detalhe.
- Fonte OSM de 19/12/2026: rua nova no OSM só na próxima geração.
