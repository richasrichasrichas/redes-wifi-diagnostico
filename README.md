# POP — "Wi-Fi lento ou instabilidade wireless"

Problemática: cliente ou usuário relata Wi-Fi lento, instável, com "cai e volta", ou
com alcance menor que o esperado. Também cobre o monitoramento de WLAN apontando
queda de taxa, retransmissões em excesso, ou SSID duplicado/não autorizado.

Este POP cobre a confirmação do sinal (camada física), a disputa pelo meio
compartilhado e interferência (camada de enlace), mobilidade/roaming, e — sempre,
em toda chamada — a checagem de rede comprometida no rádio (AP falso/evil twin,
deauth forjado, PMF).

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`framework-diagnostico.md`](./framework-diagnostico.md) | Funil completo: confirmação de sinal/SNR, acesso ao meio, mobilidade, segurança no rádio, severidade, escalonamento e seção "Conceitos em profundidade" com as fórmulas. |
| [`fluxograma-atendimento.md`](./fluxograma-atendimento.md) | Roteiro Q1–Q10 desde o relato até o encerramento, com a checagem de segurança obrigatória em toda chamada. |
| [`camadas-osi/01-fisica.md`](./camadas-osi/01-fisica.md) | Sinal, SNR, distância, obstáculos, banda 2,4×5 GHz. |
| [`camadas-osi/02-enlace-de-dados.md`](./camadas-osi/02-enlace-de-dados.md) | Canais, nó oculto, interferência (Bluetooth/micro-ondas), captura. |
| [`camadas-osi/00-transversal-seguranca-wireless.md`](./camadas-osi/00-transversal-seguranca-wireless.md) | Rogue AP/evil twin, PMF, 802.1X, detecção WIDS/WIPS. |
| [`recursos/`](./recursos/) | Material de apoio: roteiro de apresentação (PDF) e 4 animações HTML interativas usadas como base técnica. |

## Recursos de apoio

- [`recursos/roteiro-apresentacao-wireless.pdf`](./recursos/roteiro-apresentacao-wireless.pdf) — roteiro completo com fórmulas, tabelas e roteiro de demonstração.
- [`recursos/animacao-01-wifi-por-dentro.html`](./recursos/animacao-01-wifi-por-dentro.html) — um quadro, bit a bit, do notebook ao AP (camada física).
- [`recursos/animacao-02-redes-em-movimento.html`](./recursos/animacao-02-redes-em-movimento.html) — roaming e histerese de troca de AP.
- [`recursos/animacao-03-radio-alem-do-wifi.html`](./recursos/animacao-03-radio-alem-do-wifi.html) — Bluetooth, AFH, micro-ondas e outras interferências.
- [`recursos/animacao-04-wifi-operacao-e-seguranca.html`](./recursos/animacao-04-wifi-operacao-e-seguranca.html) — CSMA/CA, nó oculto, canais, captura, AP falso.

## Relação com outros cenários

Se a causa raiz estiver no equipamento (AP sem energia, hardware morto), o
diagnóstico converge para um processo de falha de equipamento/serviço. Se o
sintoma estiver no link de WAN/internet além do Wi-Fi local, é um cenário de
queda de link. Se a checagem de segurança (item 4 do `framework-diagnostico.md`)
confirmar credencial comprometida, deve seguir um processo de resposta a
comprometimento de conta/acesso suspeito.

## Regra de evidência empírica

Vale integralmente: nenhuma afirmação sobre sinal, canal ou ausência de rede suspeita
entra no ticket como fato sem print de scanner de Wi-Fi (dBm, SNR, canal, SSIDs/
BSSIDs vizinhos) ou de teste de velocidade/latência, com horário e local. Ver detalhes
em `fluxograma-atendimento.md` e `framework-diagnostico.md`.
