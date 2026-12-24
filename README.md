# Moto Voz — malhas locais (camada local, Brasil inteiro)

Camada viária **local** complementar aos pacotes de estado (vias principais):
ruas terciárias, não classificadas, residenciais, de convivência e de serviço,
para rotear offline até o endereço. Download sob demanda por célula (~5×5 km),
só das células do corredor/destino — nunca do raio inteiro.

## Fonte e licença

- Fonte: extrato Geofabrik do Brasil (`brazil-latest.osm.pbf`), dados
  © OpenStreetMap contributors, licença **ODbL 1.0**
  (https://www.openstreetmap.org/copyright).
- Dados OSM até: `2026-12-19T21:20:56Z` · versão deste conjunto: `2026-12-19-locais-1`
- MD5 do extrato usado: `fabe511a3f14ea13e598e0648d2978a6`

## Formato

- `manifest.json` — versão, fonte, grade, classes e totais.
- `indice/<sx>_<sy>.json` — índice por bloco de 5°: `sx=floor((lng+180)/5)`,
  `sy=floor((lat+90)/5)` do **centro** da célula. Conteúdo:
  `{v:1, cells:{cellId:{p:arquivoDoPacote, w:vias, n:nós}}, packs:{arquivo:{b:bytesB64, g:bytesGzip, sha256:sha256DoJsonCru, c:célulasNoPacote}}}`.
  `p` é string (ou lista, só se uma célula gigante for dividida).
- `pacotes/pNNNNN.json.b64` — cada arquivo < 1.000.000 bytes: base64
  (linhas de 76 caracteres) do gzip nível 9 do JSON
  `{v:1, cells:{cellId:{names:[...], nodes:[[lng,lat],...], ways:[[nameIdx,flags,classCode,nodeIdx...],...]}}}`.
  Conferir: base64 → gunzip → sha256 do JSON cru == `sha256` do índice.
- Célula: grade de **0,045°** (~5 km): `ix=floor((lng+180)/0.045)`,
  `iy=floor((lat+90)/0.045)`, `cellId="<ix>_<iy>"`.
- Classes (`classCode`): 4=tertiary, 5=tertiary_link/unclassified,
  6=residential, 7=living_street, 8=service (sem `service=driveway` e
  `service=parking_aisle`). Classes 0–3 são as principais do pacote de estado.
- `flags`: 1=mão única ou rotatória, 2=`oneway=-1` (sentido contrário ao
  desenho), 0=ambos os sentidos.
- Nome da via: `name` ou `ref`, até 80 caracteres; `names[0]` é sempre `""`.
- Coordenadas arredondadas a 5 casas decimais — mesma chave de fusão por
  coordenada dos pacotes de estado.

## Como as vias foram recortadas

Cada via foi dividida em **trechos por célula que cada segmento atravessa**
(sem duplicar a geometria inteira em toda célula tocada). O trecho carrega os
nós do pedaço, inclusive extremos fora da célula; nós compartilhados nas
bordas garantem a fusão por coordenada entre células vizinhas e com as vias
principais. Pontos intermediários a menos de 12 m do anterior foram afinados
só quando usados uma única vez na camada local e não usados por nenhuma via
principal (para não desconectar rua local de via principal); extremos nunca
são removidos. Excluídas vias com `access=private|no`,
`motor_vehicle=private|no` ou `vehicle=no`.

## Totais desta versão

- Células não-vazias: 198449 · pacotes: 762
- Vias (trechos nas células): 6438855 · nós (soma por célula): 63373558
- Tamanho: 609984153 bytes em base64 · 451545677 bytes gzip

## Pacote completo por estado (estado-v2c/, 2026-12-24-estado-v2-1)

Complemento classes 4+5 (tertiary + tertiary_link/unclassified) dos 27
estados, para o pacote de estado offline completo (classes 0–5 com as
vias principais do aplicativo). Formato compacto MV2 (varint/delta),
gzip-9 → base64, partes < 950 KB: `estado-v2c/<uf>-<n>.mv2.b64` +
`estado-v2c/manifest.json` (SHA-256 do binário cru por parte).
Total: 2.346.535 vias, 239 arquivos, ≈285 MB em base64. O piloto baixa
só o estado da viagem. Fonte: mesma camada local acima (OSM/ODbL).
