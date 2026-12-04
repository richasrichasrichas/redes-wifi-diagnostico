FRAMEWORK DE DIAGNÓSTICO: WI-FI LENTO OU INSTABILIDADE WIRELESS
Bloco FCAPS: F — Fault (confirmar e delimitar), com P — Performance (causa da lentidão)
e S — Security (descartar AP falso/evil twin) como ramos obrigatórios.

OBJETIVO
  Diferenciar "sinal fraco" (camada física) de "ar compartilhado mal administrado"
  (camada de enlace/acesso ao meio) e de "rede comprometida" (segurança no rádio),
  medindo em vez de assumir, e corrigindo pela causa real em vez de só trocar o
  roteador de lugar.

REGRA DE EVIDÊNCIA EMPÍRICA (vale em toda etapa)
  Nenhuma afirmação de cliente ou de TI local ("o Wi-Fi está fraco", "já reiniciei o
  roteador", "não tem ninguém mais na rede") entra no ticket como fato sem evidência
  coletável: print de scanner de Wi-Fi (sinal em dBm, canal, SSIDs vizinhos), print de
  teste de velocidade/latência com hora e local, ou export de iperf/ping.

MATERIAL DE APOIO (base técnica desta problemática)
  - `recursos/roteiro-apresentacao-wireless.pdf` — roteiro completo com fórmulas,
    tabelas de taxa x SNR x modulação, CSMA/CA, canais e segurança no rádio.
  - `recursos/animacao-01-wifi-por-dentro.html` — um quadro, bit a bit, do notebook
    ao AP (camada física: embaralhamento, código convolucional, OFDM, SNR).
  - `recursos/animacao-02-redes-em-movimento.html` — roaming, histerese de troca de AP,
    custo de reassociação.
  - `recursos/animacao-03-radio-alem-do-wifi.html` — Bluetooth, AFH, micro-ondas e
    outras fontes de interferência fora do Wi-Fi.
  - `recursos/animacao-04-wifi-operacao-e-seguranca.html` — CSMA/CA, nó oculto,
    canais sobrepostos, captura, AP falso (rogue AP/evil twin), PMF, 802.1X.


GATILHO
  Este POP é acionado quando:
  - Cliente ou usuário relata Wi-Fi lento, instável, que "cai e volta", ou com alcance
    menor que o esperado.
  - Monitoramento de WLAN (controller, NMS) aponta queda de taxa, aumento de retries/
    retransmissões, ou SSID duplicado/não autorizado (possível evil twin).
  - A triagem de outro incidente (ex.: equipamento fora do ar, queda de link de WAN)
    identifica que o segmento com problema é especificamente o trecho sem fio (o
    cabeamento e o link de WAN estão normais).
  Abrir o ticket com T0 = horário do relato/alerta, antes de confirmar a causa.


CLASSIFICAÇÃO DE SEVERIDADE (P1–P4)

| Severidade | Critério objetivo | Exemplo neste POP |
|---|---|---|
| P1 — Crítico | AP falso/evil twin confirmado capturando tráfego, ou WLAN crítica (operação, PDV, chão de fábrica) totalmente inacessível. | Rogue AP com o mesmo SSID da rede corporativa, handshake completo, tráfego interceptado. |
| P2 — Alto | Degradação severa e generalizada (múltiplos usuários, taxa muito abaixo do esperado), sem indício de comprometimento. | Dois APs vizinhos no mesmo canal, vazão coletiva cai à metade. |
| P3 — Médio | Degradação localizada (um usuário, uma sala, um horário) ou intermitente. | Um usuário específico, numa sala com parede de concreto, com SNR baixa. |
| P4 — Baixo | Lentidão pontual sem recorrência, ou explicada por causa já conhecida e aceita (ex.: distância grande, já sinalizada ao cliente). | Reclamação isolada, sinal normal nas checagens seguintes. |

  A severidade sobe para P1 imediatamente ao confirmar SSID não autorizado respondendo
  com o nome da rede oficial (ver item 4) — nunca tratar como "falha de Wi-Fi comum"
  enquanto isso não for descartado.


1. CONFIRMAR O SINAL E DESCARTAR CAUSA FÍSICA (CAMADA 1 — conferir `camadas-osi/01-fisica.md`)

  1.1 Medir, não perguntar
    - Coletar RSSI/sinal (dBm), SNR e canal no ponto da reclamação, com um scanner de
      Wi-Fi (ex.: `nmcli dev wifi`, `iwconfig`/`iw dev wlan0 link`, app de scanner no
      celular). Comparar com o baseline do local (se houver).
    - Regra de referência: sinal abaixo de −80 dBm ou SNR abaixo de ~12 dB (mínimo para
      16-QAM 1/2, 24 Mbps) já explica taxa baixa sem precisar de outra causa.

  1.2 Isolar a variável física
    - Distância até o AP, obstáculos no caminho (drywall ~3 dB, tijolo ~8 dB, concreto
      ~15 dB, metal ~30 dB em 2,4 GHz — cada parede atravessada soma perda).
    - Banda usada (2,4 GHz tem mais alcance e mais ruído/disputa; 5 GHz tem menos
      alcance mas menos vizinhos e nenhuma disputa com Bluetooth/micro-ondas).
    - Potência de transmissão do AP e do cliente — enlace é assimétrico: o AP
      costuma transmitir mais forte (ex. 20 dBm) que o celular (12–15 dBm), então o
      downlink parecer bom não garante que o uplink funcione.

  1.3 Concluir
    - Sinal/SNR baixos e explicados por distância/obstáculo: causa física confirmada —
      ação é reposicionar AP, adicionar outro AP/repetidor, ou aceitar a limitação e
      documentar. Não precisa seguir para o item 2.
    - Sinal/SNR normais mas o problema persiste: seguir para o item 2 (acesso ao meio).


2. VERIFICAR DISPUTA E INTERFERÊNCIA NO MEIO COMPARTILHADO (CAMADA 2 — conferir
   `camadas-osi/02-enlace-de-dados.md`)

  2.1 Canais e sobreposição
    - Levantar os SSIDs e canais vizinhos (scanner de Wi-Fi). Em 2,4 GHz, só 1, 6 e 11
      não se sobrepõem; qualquer outra combinação disputa parcialmente o espectro.
    - Sobreposição parcial (ex.: canais 6 e 8) é pior que mesmo canal: APs no mesmo
      canal se reconhecem pelo preâmbulo (a partir de ~−82 dBm) e se revezam; com
      sobreposição parcial só percebem acima de ~−62 dBm e transmitem ao mesmo tempo.
    - Ação: mover para 1/6/11 (2,4 GHz) ou migrar para 5 GHz, onde os canais não se
      cruzam.

  2.2 Nó oculto
    - Sintoma: dois clientes alcançam o AP mas não se escutam entre si (ex.: separados
      por parede de metal) — o CSMA/CA falha porque depende de escutar antes de falar.
    - Evidência: muitos quadros descartados/retransmitidos nas estatísticas do AP, sem
      explicação por sinal baixo.
    - Ação: habilitar RTS/CTS no AP, ou reposicionar/segmentar para que os clientes se
      escutem.

  2.3 Interferência fora do Wi-Fi
    - Bluetooth: salta de canal 1.600 vezes/s; sem AFH, cai sobre canais Wi-Fi ativos.
      Verificar se o AFH está habilitado nos dispositivos Bluetooth do ambiente.
    - Micro-ondas: emite em torno de 2,45 GHz, atinge em cheio os canais 7–10 (parcial
      no 6 e 11); os canais 1–3 e toda a banda de 5 GHz escapam. Testar correlação
      entre horário de uso do micro-ondas e queda de Wi-Fi.
    - Ação: mover para canal/banda que não sofra a interferência identificada.

  2.4 Aparelho lento dominando o ar (anomalia de desempenho 802.11)
    - Um cliente distante/com SNR baixa usa taxa baixa e ocupa o ar por muito mais
      tempo por quadro, atrasando todos os outros (CSMA/CA dá a mesma *chance* de
      falar, não o mesmo *tempo*).
    - Evidência: vazão coletiva cai quando um cliente específico está ativo, mesmo sem
      saturar banda em volume de dados.
    - Ação: isolar esse cliente num SSID/VLAN de banda limitada, aproximar o aparelho
      do AP, ou adicionar AP dedicado para a área de sinal fraco.

  2.5 Concluir
    - Causa de acesso ao meio identificada (canal, nó oculto, interferência, aparelho
      lento): aplicar a ação correspondente e validar com novo teste.
    - Acesso ao meio normal e sinal normal, mas sintoma persiste ou há indício de rede
      duplicada/suspeita: seguir para o item 3 (mobilidade) e o item 4 (segurança).


3. VERIFICAR MOBILIDADE E ROAMING (quando o sintoma é "funciona aqui, falha andando")

  - Confirmar se o aparelho troca de AP ao se mover, e se a troca é suave ou com
    corte perceptível.
  - Histerese esperada: o aparelho só troca de AP quando outro fica ~6 dB mais forte
    que o atual — sem essa margem haveria troca constante ("pingue-pongue"); com
    margem grande demais, o aparelho fica "pendurado" no AP longe depois de passar
    por uma parede.
  - Custo de reassociação: de dezenas a centenas de ms; perceptível em chamadas de
    voz/vídeo.
  - Padrões que ajudam, se o hardware suportar: 802.11k (lista de vizinhos, evita
    varredura cega), 802.11v (AP sugere a troca), 802.11r (chaves pré-preparadas,
    troca mais rápida).
  - Ação: se o aparelho não troca mesmo com sinal muito melhor disponível (sticky
    client), considerar banda esteira/steering no controller ou revisar a margem de
    histerese configurada.


4. DESCARTAR REDE COMPROMETIDA NO RÁDIO (SECURITY — conferir
   `camadas-osi/00-transversal-seguranca-wireless.md`) — SEMPRE, não só quando suspeito

  4.1 Varrer por SSID duplicado/não autorizado
    - Scanner de Wi-Fi: existe mais de um BSSID (MAC) anunciando o mesmo SSID da rede
      oficial? Algum deles não está na lista de APs autorizados (BSSID desconhecido)?
    - >>> EXIGIR EVIDÊNCIA: print do scanner com SSID, BSSID e canal de cada ponto de
      acesso encontrado, com horário.

  4.2 Se houver SSID duplicado/suspeito
    - Tratar como possível evil twin (AP que copia nome e segurança da rede oficial)
      ou rogue AP (qualquer AP não autorizado, mesmo com nome diferente, ligado na
      rede interna). PARAR o diagnóstico de performance e escalar para o item 5
      (segurança) imediatamente — severidade sobe para P1.

  4.3 Verificar proteção dos quadros de gerência e do método de autenticação
    - PMF (802.11w) habilitado? Sem PMF, um "desconecte" (deauth) forjado derruba
      clientes do AP oficial para empurrá-los ao AP falso.
    - Método de autenticação: rede aberta (sem proteção), WPA2/WPA3-Personal (só prova
      que o cliente conhece a senha — não impede evil twin se a senha for conhecida) ou
      WPA2/3-Enterprise com 802.1X (prova a identidade da rede via certificado, se o
      cliente validar o certificado).
    - >>> EXIGIR EVIDÊNCIA: print da configuração de segurança do SSID oficial (PMF,
      método de autenticação) no controller/AP.

  4.4 Concluir
    - Nenhum SSID/BSSID suspeito e PMF/autenticação adequados: ambiente descartado
      como comprometido; seguir o fechamento normal pela causa de performance
      encontrada nos itens 1–3.
    - SSID/BSSID suspeito confirmado: NÃO prosseguir com ações de performance; acionar
      o SOC/N2 de segurança, isolar o alcance físico do AP falso se possível (ex.:
      localizar e desligar fisicamente) e seguir o processo de resposta a
      comprometimento de conta/acesso suspeito se houver indício de credencial
      capturada.


5. ESCALONAMENTO ESPECÍFICO DE SEGURANÇA NO RÁDIO

  - AP falso confirmado → aciona o SOC/N2 de segurança imediatamente (não é mais
    um chamado de performance). Documentar BSSID, canal, horário de detecção e, se
    possível, localização aproximada (potência do sinal em diferentes pontos ajuda a
    triangular).
  - Deauth forjado detectado (clientes caindo em massa do AP oficial sem causa física)
    → mesma escalada; habilitar PMF como mitigação imediata se o parque suportar.
  - Suspeita de credencial Wi-Fi vazada (ex.: ex-funcionário, senha compartilhada
    amplamente) → trocar a senha/chave da rede e, se aplicável, migrar para
    802.1X/Enterprise; registrar como achado de risco mesmo sem AP falso confirmado.


SAÍDAS
  - Causa física (sinal/SNR, distância, obstáculo) confirmada: reposicionar equipamento
    ou adicionar cobertura; documentar limitação se não houver ação viável.
  - Causa de acesso ao meio (canal, nó oculto, interferência, aparelho lento)
    confirmada: aplicar ação correspondente (item 2) e validar com novo teste.
  - Causa de mobilidade/roaming confirmada: ajustar configuração de steering/histerese
    ou atualizar firmware/driver do cliente problemático.
  - Rede comprometida (AP falso/evil twin/deauth) confirmada: severidade P1, escalar
    para segurança, nunca tratar como "Wi-Fi lento comum".


MATRIZ DE ESCALONAMENTO

| Quando | Quem acionar | Prazo | Canal |
|---|---|---|---|
| SSID/BSSID não autorizado confirmado (item 4.2) | SOC/N2 de segurança + gestor | Imediato | Telefone/chamada direta |
| Deauth forjado ou PMF ausente identificado | N2 de rede/segurança | Imediato | Ticket + chamada |
| Degradação P2 (múltiplos usuários) sem causa óbvia após itens 1–2 | N2 de rede (survey de RF completo) | Em até 2h | Ticket |
| P3/P4 sem solução simples (ex.: limitação estrutural do prédio) | Registrar como achado, propor projeto de cobertura (novo AP) | Próximo ciclo de capacidade | Ticket |


REGISTRO OBRIGATÓRIO NO TICKET
  - Evidências: print do scanner de Wi-Fi (sinal, SNR, canal, SSIDs/BSSIDs vizinhos),
    print de teste de velocidade/latência, com horário, no local da reclamação.
  - Camada identificada como causa (física, acesso ao meio, mobilidade ou segurança) e
    a verificação específica que confirmou.
  - Se houver SSID/BSSID suspeito: BSSID, canal, horário de detecção e ação tomada.
  - Ação corretiva aplicada e teste de validação pós-ação (mesmo scanner/teste do
    início, para comparação direta).

Os limiares de dBm/SNR e os valores de severidade são ponto de partida (baseados no
roteiro em `recursos/roteiro-apresentacao-wireless.pdf`); ajuste-os ao parque de
equipamentos e ao ambiente de RF de cada operação antes de publicar o POP.


CONCEITOS EM PROFUNDIDADE (referência técnica — não precisa ser lido no atendimento)

Esta seção resume, com fórmulas, o material completo de
`recursos/roteiro-apresentacao-wireless.pdf` (seção "Conceitos em profundidade",
10 blocos). Serve para responder com segurança quando o analista/cliente pedir o
"porquê" por trás de uma ação deste framework.

1. Orçamento do enlace e dBm
   P_rx = P_tx + G_tx + G_rx − L_caminho − Σ L_parede
   No espaço livre: L_caminho = 20·log10(d) + 20·log10(f) − 27,55 (d em m, f em MHz).
   Perdas típicas por parede em 2,4 GHz: drywall 3 dB, tijolo 8 dB, concreto 15 dB,
   metal 30 dB. Ruído térmico: −174 dBm/Hz, que em 20 MHz de banda somam −101 dBm;
   com figura de ruído do receptor (~6 dB), o piso prático fica em ~−95 dBm. SNR é a
   distância entre o sinal recebido e esse piso.

2. Da SNR à taxa (802.11a/g)
   taxa = (48 × bits_por_ponto × taxa_do_código) / 4µs
   Exemplo: 48 × 4 × 1/2 / 4µs = 24 Mbps (16-QAM, código 1/2).

   | Taxa | Modulação | Bits/ponto | Código | SNR mínima |
   |---|---|---|---|---|
   | 6 Mbps | BPSK | 1 | 1/2 | 4 dB |
   | 9 Mbps | BPSK | 1 | 3/4 | 6 dB |
   | 12 Mbps | QPSK | 2 | 1/2 | 7 dB |
   | 18 Mbps | QPSK | 2 | 3/4 | 10 dB |
   | 24 Mbps | 16-QAM | 4 | 1/2 | 12 dB |
   | 36 Mbps | 16-QAM | 4 | 3/4 | 16 dB |
   | 48 Mbps | 64-QAM | 6 | 2/3 | 20 dB |
   | 54 Mbps | 64-QAM | 6 | 3/4 | 22 dB |

   O aparelho escolhe a maior taxa com ~3 dB de folga sobre o mínimo (chance de
   acerto ~99% com essa folga). Limite teórico de Shannon: C = B·log2(1+SNR); com
   20 MHz e 13 dB, ~88 Mbps teóricos contra 24 Mbps reais entregues pelo 802.11a/g —
   a diferença vem de códigos simples, subportadoras de guarda/pilotos e prefixo
   cíclico.

3. OFDM
   64 subportadoras de 312,5 kHz (20 MHz / 64); 48 de dados, 4 pilotos (±7, ±21),
   resto guarda/centro vazio. Símbolo de 4 µs (3,2 µs útil + 0,8 µs de prefixo
   cíclico, que absorve ecos de até 240 m de caminho extra). Ortogonalidade:
   ∫₀ᵗ e^(j2π(k/T)t) e^(-j2π(m/T)t) dt = 0 para k≠m — subportadoras adjacentes não se
   atrapalham se ficarem exatamente alinhadas; desvio de frequência quebra isso.
   Equalização por subportadora: X̂ₖ = Yₖ/Hₖ.

4. Código convolucional e Viterbi
   K=7 (geradores 133 e 171 octal), 64 estados, distância livre ≥10 bits entre
   sequências válidas — por isso corrige múltiplos bits errados. O entrelaçador
   espalha bits vizinhos entre subportadoras distantes, porque o Viterbi corrige bem
   erros espalhados e mal erros em sequência. Puncionamento (apagar bits num padrão
   fixo) eleva a taxa do código de 1/2 para 2/3 ou 3/4.

5. Sincronismo e CFO
   Δf = ∠C / (2π · 0,8µs), medido pela correlação do treinamento curto do preâmbulo
   repetido a cada 0,8 µs. AGC ajusta o ganho ao ADC; cada bit do conversor vale
   ~6 dB de SQNR (SQNR ≈ 6,02N + 1,76 dB).

6. CSMA/CA (802.11a/g, 5 GHz)
   Slot 9 µs, SIFS 16 µs, DIFS 34 µs, janela de contenção (CW) de 15 a 1023 slots
   (dobra a cada falha), até 7 tentativas antes de descartar o quadro. Detecção de
   canal ocupado: quadro Wi-Fi reconhecido pelo preâmbulo a partir de −82 dBm;
   qualquer outra energia só conta como ocupado acima de −62 dBm (100× mais forte) —
   isso explica por que sobreposição parcial de canal é pior que mesmo canal.
   Chance de colisão com n aparelhos e CW=15: p ≈ 1 − (1 − 1/16)^(n-1) (≈36% com
   n=8). Eficiência real: quadro de 1500 bytes a 54 Mbps nominal entrega ~30 Mbps
   úteis (~55%) por causa de DIFS + backoff + preâmbulo + SIFS + ACK.

7. Nó oculto, nó exposto, captura e anomalia de desempenho
   Nó oculto: dois transmissores alcançam o receptor mas não se escutam — colidem
   sem perceber; corrigido por RTS/CTS. Captura: dois quadros simultâneos, o mais
   forte (≥10 dB de vantagem no modelo) é decodificado, o fraco se perde — favorece
   quem está mais perto do AP. Anomalia de desempenho: um cliente em taxa baixa ocupa
   o ar ~8× mais tempo por quadro (mesma chance de falar, tempo muito maior),
   atrasando todos.

8. Canais, SINR, micro-ondas e Bluetooth
   SINR = S / (N + ΣI). Em 2,4 GHz, canal n tem centro em 2407+5n MHz mas ocupa
   ~20 MHz — só 1/6/11 não se cruzam. Micro-ondas: ~2,45 GHz, liga/desliga a cada
   meio ciclo da rede elétrica (8,3 ms em 60 Hz), atinge em cheio os canais 7–10.
   Bluetooth clássico: 79 canais de 1 MHz entre 2402–2480 MHz, salta 1.600 vezes/s;
   sem AFH, ~1/4 dos saltos cai sobre cada canal Wi-Fi ativo; com AFH, evita os
   canais onde detecta Wi-Fi (perdas de ~15% caem a zero no modelo).

9. Mobilidade e roaming
   Histerese de troca: só troca de AP quando outro fica 6 dB mais forte (evita
   pingue-pongue). Efeito Doppler a pé é desprezível: f_D = (v/c)·f ≈ 11 Hz a
   1,4 m/s em 2,4 GHz, contra 312,5 kHz de espaçamento entre subportadoras — não é
   essa a causa de problema de mobilidade em ambiente de escritório. Padrões:
   802.11k/v/r aceleram e suavizam a troca.

10. Segurança no rádio
    WPA2/WPA3-Personal provam que o cliente conhece a senha, não que a rede é
    legítima — por isso não impedem evil twin se a senha for conhecida. 802.1X
    (Enterprise) prova a identidade da rede via certificado, se o cliente validar o
    certificado apresentado pelo servidor RADIUS. PMF (802.11w) autentica os quadros
    de gerência (deauth/disassoc) com a chave da sessão — sem PMF, qualquer um pode
    forjar um "desconecte" com o endereço do AP. A criptografia Wi-Fi protege só o
    trecho até o AP: se o AP é do atacante, ele vê o tráfego decifrado (só HTTPS/VPN
    continuam protegendo o conteúdo). Detecção: pelo rádio (WIDS/WIPS comparando
    BSSID anunciado com a lista de autorizados) e pela rede cabeada (switch acusando
    MAC desconhecido numa porta — pega o rogue AP mesmo fora do alcance de rádio dos
    APs oficiais).


METADADOS DO DOCUMENTO
  Responsável: Ricardo Abdalla (owner do repositório)
  Versão: 1.0
  Última revisão: 2026-12-04
