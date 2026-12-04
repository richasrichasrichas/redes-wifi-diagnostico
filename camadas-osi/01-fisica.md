# Camada 1 — Física

Problemática do cliente: **"Wi-Fi lento ou instabilidade wireless"**.

Verificações desta camada (extraídas do `framework-diagnostico.md`, etapa F — Fault,
item 1):

- **Sinal e SNR**: coletar RSSI (dBm) e SNR no ponto da reclamação (`nmcli dev wifi`,
  `iw dev wlan0 link`, app de scanner), nunca aceitar "três barrinhas" como medida —
  o indicador de barras do aparelho não equivale a dBm nem a SNR.
- **Limiar de referência**: sinal abaixo de −80 dBm ou SNR abaixo de ~12 dB já explica
  taxa baixa por si só (16-QAM 1/2 = 24 Mbps precisa de ~12 dB mínimo, com ~3 dB de
  folga de segurança).
- **Distância e obstáculos**: cada parede atravessada soma perda em 2,4 GHz — drywall
  ~3 dB, tijolo ~8 dB, concreto ~15 dB, metal ~30 dB. Perguntar/observar o que está no
  caminho entre o cliente e o AP, não só a distância em linha reta.
- **Banda (2,4 GHz x 5 GHz)**: 2,4 GHz alcança mais mas sofre mais ruído/disputa
  (Bluetooth, micro-ondas, mais vizinhos); 5 GHz alcança menos mas tem canais que não
  se sobrepõem e nenhuma disputa com Bluetooth/micro-ondas.
- **Enlace assimétrico**: o AP costuma transmitir mais forte (ex. 20 dBm) que o
  celular/notebook (12–15 dBm) — o downlink parecer bom (barrinhas cheias) não garante
  que o uplink do cliente chegue com qualidade ao AP.

## Saídas
- Sinal/SNR baixos, explicados por distância/obstáculo → causa física confirmada:
  reposicionar AP, adicionar outro AP/repetidor, ou documentar a limitação se não
  houver ação viável. Não precisa prosseguir para a Camada 2.
- Sinal/SNR normais mas o sintoma persiste → seguir para a Camada 2 (Enlace).

## Pergunta ao cliente (ver `fluxograma-atendimento.md`)
Q2 "O sinal (barrinhas) aparece bom no aparelho mesmo assim?"

## Evidência empírica exigida nesta camada
Não aceitar "o sinal está bom"/"está fraco" como fato sem print do scanner de Wi-Fi
mostrando dBm e SNR, com horário e local. "Três barrinhas" não é evidência válida —
pedir sempre o valor numérico.

## Material de apoio
A física por trás destes números (orçamento do enlace, SNR mínima por modulação,
OFDM) está detalhada na seção "Conceitos em profundidade" de
`../framework-diagnostico.md` (blocos 1 a 5) e demonstrada visualmente em
`../recursos/animacao-01-wifi-por-dentro.html`.
