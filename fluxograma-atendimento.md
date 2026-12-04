FLUXOGRAMA DE ATENDIMENTO: "WI-FI LENTO OU INSTABILIDADE WIRELESS"
Formato: o cliente respondeu X, eu faço Y; se não, passo para a próxima pergunta.

Antes de começar
  - Registrar no ticket: local/sala/unidade, horário do relato (T0), e se é um
    usuário só ou vários.
  - Em paralelo, já pedir ao cliente (ou já medir, se houver acesso remoto/local) o
    sinal/SNR no ponto da reclamação, antes de seguir o restante da triagem.

REGRA DE EVIDÊNCIA EMPÍRICA (vale para TODO o fluxograma)
  Nenhuma afirmação de cliente ou de TI local ("o Wi-Fi está fraco", "já reiniciei o
  roteador") entra como fato sem print de scanner de Wi-Fi (sinal, SNR, canal,
  SSIDs/BSSIDs vizinhos) ou de teste de velocidade/latência, com horário.


Q1  "É um usuário só ou vários, e em que lugar (sala, andar, unidade)?"
     |
     +-- Um usuário só -----------------------> Q2, marcando como possível causa
     |                                        localizada (item 1 ou 3 do
     |                                        framework-diagnostico.md).
     |
     +-- Vários usuários/área inteira ---------> Q2, marcando como possível causa de
                                                acesso ao meio ou de equipamento
                                                (item 2 do framework-diagnostico.md).

Q2  "O sinal (barrinhas) aparece bom no aparelho mesmo assim?"
     |  >>> EXIGIR EVIDÊNCIA: print do scanner de Wi-Fi com dBm/SNR e canal
     |      (item 1.1 do framework-diagnostico.md).
     |
     +-- Não, sinal fraco --------------------> FAÇO: trato como causa física
     |                                        (item 1 do framework-diagnostico.md —
     |                                        distância, parede, banda). Vou para Q6
     |                                        (segurança, sempre obrigatória) depois
     |                                        de concluir a ação física.
     |
     +-- Sim, sinal bom mas lento/instável ----> Q3

Q3  "Existem outras redes Wi-Fi (do vizinho, de outro andar) visíveis no mesmo
     lugar, em quantidade?"
     |  >>> EXIGIR EVIDÊNCIA: print do scanner listando SSIDs/BSSIDs e canais
     |      vizinhos (item 2.1 do framework-diagnostico.md).
     |
     +-- Sim, muitas redes vizinhas -----------> FAÇO: verifico canal e sobreposição
     |                                        (item 2.1). Se o canal atual se
     |                                        sobrepõe parcialmente com vizinhos,
     |                                        mudo para 1/6/11 ou para 5 GHz. Vou
     |                                        para Q6.
     |
     +-- Não, poucas ou nenhuma ----------------> Q4

Q4  "A lentidão tem relação com um horário, aparelho ou ambiente específico (ex.:
     piora quando o micro-ondas está ligado, ou quando um colega específico está
     conectado)?"
     |
     +-- Sim, relação identificada ------------> FAÇO: investigo nó oculto,
     |                                        interferência de Bluetooth/
     |                                        micro-ondas, ou aparelho lento
     |                                        dominando o ar (itens 2.2 a 2.4 do
     |                                        framework-diagnostico.md). Aplico a
     |                                        ação correspondente. Vou para Q6.
     |
     +-- Não, sem padrão aparente --------------> Q5

Q5  "O problema acontece parado num lugar, ou ao se mover entre salas/andares
     (trocando de ponto de acesso)?"
     |
     +-- Ao se mover ---------------------------> FAÇO: verifico roaming e histerese
     |                                        de troca de AP (item 3 do
     |                                        framework-diagnostico.md).
     |
     +-- Parado, sem explicação nos itens
         anteriores ----------------------------> FAÇO: registro achado sem causa
                                                confirmada, documento as medições
                                                feitas e escalo para N2 fazer survey
                                                de RF completo no local.

Q6  "Existe mais de um ponto de acesso (BSSID) anunciando o mesmo nome (SSID) da
     rede oficial, ou algum ponto de acesso desconhecido na lista?" — PERGUNTAR
     SEMPRE, mesmo quando a causa já pareceu física/de canal nos passos anteriores.
     |  >>> EXIGIR EVIDÊNCIA: print do scanner com SSID, BSSID e canal de cada ponto
     |      de acesso encontrado, com horário (item 4.1 do framework-diagnostico.md).
     |
     +-- Sim, SSID duplicado ou BSSID
     |   desconhecido -------------------------> PARO o diagnóstico de performance.
     |                                        FAÇO: trato como possível evil
     |                                        twin/rogue AP (item 4.2). Severidade
     |                                        sobe para P1. Acionamento imediato do
     |                                        SOC/N2 de segurança (item 5). Não
     |                                        prossigo com ações de performance até
     |                                        isso ser descartado ou contido.
     |
     +-- Não, nada suspeito --------------------> Q7

Q7  "O PMF (802.11w) está habilitado e o método de autenticação da rede oficial é
     adequado (WPA2/3 ou 802.1X, não rede aberta)?"
     |  >>> EXIGIR EVIDÊNCIA: print da configuração de segurança do SSID no
     |      controller/AP (item 4.3 do framework-diagnostico.md).
     |
     +-- Não, PMF ausente ou rede aberta -------> FAÇO: registro como achado de risco
     |                                        (ambiente vulnerável a deauth forjado
     |                                        ou a entrada sem autenticação).
     |                                        Recomendo habilitar PMF/migrar
     |                                        autenticação. Vou para Q8.
     |
     +-- Sim, configuração adequada ------------> Q8

Q8  "A causa já foi identificada e a ação corretiva já foi aplicada (item 1, 2 ou 3
     do framework-diagnostico.md)?"
     |
     +-- Não ------------------------------> FAÇO: volto ao item correspondente do
     |                                     framework-diagnostico.md antes de
     |                                     encerrar.
     |
     +-- Sim ------------------------------> Q9

Q9  "O teste de validação pós-ação (mesmo scanner/teste de velocidade do início)
     confirma a melhora, no mesmo local da reclamação original?"
     |  >>> EXIGIR EVIDÊNCIA: novo print do scanner/teste, com horário, comparável ao
     |      do início.
     |
     +-- Não, ainda degradado -----------------> FAÇO: volto ao framework-diagnostico
     |                                        e reavalio a hipótese (pode haver mais
     |                                        de uma causa simultânea — ex.: sinal
     |                                        fraco E canal sobreposto).
     |
     +-- Sim, confirmado -----------------------> Q10

Q10 "O cliente foi informado da causa raiz e da ação tomada, e aceitou o
     encerramento?"
     |
     +-- Não ------------------------------> FAÇO: comunico causa raiz e ação,
     |                                     usando linguagem não técnica quando o
     |                                     destinatário não for de TI.
     |
     +-- Sim ------------------------------> FAÇO: registro causa raiz, severidade
                                              final e ação tomada, e encerro. [FIM]


ESCALONAMENTO POR TEMPO
  Imediato  SSID/BSSID não autorizado confirmado (Q6): aciona o SOC/N2 de segurança
            e o gestor.
  Imediato  Deauth forjado ou PMF ausente identificado (Q7): aciona o N2 de rede/
            segurança.
  Em até 2h  Degradação P2 (múltiplos usuários) sem causa óbvia após Q3–Q5: aciona
            o N2 de rede para survey de RF completo.
  Próximo ciclo de capacidade  P3/P4 sem solução simples (limitação estrutural):
            registra achado e propõe projeto de cobertura.

Os critérios de severidade e a matriz completa de escalonamento estão detalhados em
framework-diagnostico.md; ajuste-os ao parque de equipamentos e à estrutura de rede de
cada operação antes de publicar o POP.
────────────────────────────────────────

METADADOS DO DOCUMENTO
  Responsável: Ricardo Abdalla (owner do repositório)
  Versão: 1.0
  Última revisão: 2026-12-04
