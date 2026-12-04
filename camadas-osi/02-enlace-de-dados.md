# Camada 2 — Enlace de Dados

Problemática do cliente: **"Wi-Fi lento ou instabilidade wireless"**.

Verificações desta camada (extraídas do `framework-diagnostico.md`, etapa P —
Performance, item 2):

- **Canais e sobreposição**: levantar SSIDs/canais vizinhos. Em 2,4 GHz só 1, 6 e 11
  não se sobrepõem; qualquer outra combinação disputa parcialmente o espectro.
  Sobreposição parcial (ex.: canais 6 e 8) é **pior** que mesmo canal: no mesmo canal
  os APs se reconhecem pelo preâmbulo (a partir de ~−82 dBm) e se revezam; com
  sobreposição parcial só percebem energia acima de ~−62 dBm e transmitem ao mesmo
  tempo, sem se coordenar.
- **Nó oculto**: dois clientes alcançam o AP mas não se escutam entre si (ex.:
  separados por parede de metal) — o CSMA/CA depende de escutar antes de falar, e
  falha nesse caso. Sintoma: muitos quadros descartados/retransmitidos sem sinal
  baixo que explique. Correção: habilitar RTS/CTS no AP, ou reposicionar/segmentar.
- **Interferência fora do Wi-Fi**:
  - Bluetooth salta de canal 1.600 vezes/s; sem AFH habilitado nos dispositivos, cai
    sobre canais Wi-Fi ativos.
  - Micro-ondas emite em torno de 2,45 GHz e atinge em cheio os canais 7–10 (parcial
    no 6 e 11); canais 1–3 e toda a banda de 5 GHz escapam.
- **Aparelho lento dominando o ar**: um cliente distante/com SNR baixa usa taxa baixa
  e ocupa o ar muito mais tempo por quadro (CSMA/CA dá a mesma *chance* de falar, não
  o mesmo *tempo*), atrasando todos os outros mesmo sem saturar volume de dados.
- **Captura**: quando dois quadros chegam juntos, o receptor decodifica o mais forte
  (≥10 dB de vantagem) e o mais fraco se perde — favorece sistematicamente quem está
  mais perto do AP, mascarando o problema do cliente distante.

## Saídas
- Causa de acesso ao meio identificada (canal, nó oculto, interferência, aparelho
  lento) → aplicar a ação correspondente e validar com novo teste no mesmo local.
- Acesso ao meio normal, sinal normal, mas sintoma persiste ou aparece ao se mover →
  seguir para mobilidade/roaming (item 3 do `framework-diagnostico.md`) e, sempre,
  para a checagem de segurança em `00-transversal-seguranca-wireless.md`.

## Pergunta ao cliente (ver `fluxograma-atendimento.md`)
Q3 "Existem outras redes Wi-Fi visíveis no mesmo lugar, em quantidade?"
Q4 "A lentidão tem relação com um horário, aparelho ou ambiente específico?"

## Evidência empírica exigida nesta camada
Print do scanner de Wi-Fi listando SSIDs/BSSIDs e canais vizinhos, com horário. Para
nó oculto/aparelho lento, print das estatísticas de retransmissão/erro do AP ou
controller, não só a percepção de "está lento".

## Material de apoio
CSMA/CA, nó oculto, canais sobrepostos e captura estão demonstrados em
`../recursos/animacao-04-wifi-operacao-e-seguranca.html`; Bluetooth/AFH e
micro-ondas em `../recursos/animacao-03-radio-alem-do-wifi.html`. Fórmulas e tabelas
completas (CW, slots, chance de colisão, eficiência) na seção "Conceitos em
profundidade" de `../framework-diagnostico.md` (blocos 6 a 8).
