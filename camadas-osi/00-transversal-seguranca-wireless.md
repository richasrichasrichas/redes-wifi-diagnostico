# Transversal — Segurança no Rádio (Configuration / Security)

Problemática do cliente: **"Wi-Fi lento ou instabilidade wireless"**.

Etapa transversal: não mapeia a uma camada OSI específica, mas precisa ser verificada
em **toda** chamada deste POP, mesmo quando a causa já pareceu física ou de canal —
um AP falso pode coexistir com (ou se disfarçar de) um problema comum de performance.

Verificações (extraídas do `framework-diagnostico.md`, etapa S — Security, item 4):

- **SSID/BSSID duplicado ou não autorizado**: varrer com scanner de Wi-Fi. Existe mais
  de um ponto de acesso (BSSID/MAC) anunciando o mesmo SSID da rede oficial? Algum
  BSSID não está na lista de APs autorizados?
- **Distinção rogue AP x evil twin**: rogue AP é qualquer ponto de acesso não
  autorizado (ex.: roteador doméstico ligado na rede da empresa sem permissão); evil
  twin é o AP que copia nome e segurança da rede oficial para enganar os clientes. Os
  dois podem existir juntos.
- **PMF (802.11w)**: sem PMF, os quadros de gerência (ex.: deauthentication/
  disassociation) não são autenticados, e qualquer um pode forjar um "desconecte" com
  o endereço do AP oficial para empurrar clientes ao AP falso. Confirmar se está
  habilitado na configuração do SSID oficial.
- **Método de autenticação**: rede aberta (nenhuma proteção) < WPA2/3-Personal (prova
  só que o cliente conhece a senha — não impede evil twin se a senha for conhecida) <
  WPA2/3-Enterprise com 802.1X (prova a identidade da rede via certificado, **se** o
  cliente validar o certificado apresentado pelo servidor RADIUS).
- **Onde a criptografia termina**: WPA2/WPA3 protegem só o trecho de rádio até o AP.
  Se o AP é do atacante, ele vê o tráfego decifrado antes de encaminhar — só HTTPS/VPN
  continuam protegendo o conteúdo depois disso.
- **Detecção**: pelo rádio (WIDS/WIPS comparando BSSID anunciado com a lista de
  autorizados — pega o evil twin); pela rede cabeada (switch acusando MAC desconhecido
  numa porta, ou 802.1X nas portas com fio — pega o rogue AP mesmo fora do alcance de
  rádio dos APs oficiais).

## Saídas
- Nenhum SSID/BSSID suspeito, PMF habilitado, autenticação adequada → ambiente
  descartado como comprometido; seguir o fechamento normal pela causa de performance
  já identificada nas camadas 1/2 ou na mobilidade.
- SSID/BSSID suspeito confirmado → **parar** o diagnóstico de performance. Severidade
  sobe para P1. Acionar o SOC/N2 de segurança imediatamente, documentar BSSID, canal e
  horário de detecção, e seguir o processo de resposta a comprometimento de conta/
  acesso suspeito se houver indício de credencial capturada.
- PMF ausente ou rede aberta, sem SSID suspeito encontrado → registrar como achado de
  risco (ambiente vulnerável a deauth forjado) e recomendar correção, mesmo sem
  incidente confirmado no momento.

## Pergunta ao cliente (ver `fluxograma-atendimento.md`)
Q6 "Existe mais de um ponto de acesso anunciando o mesmo nome da rede, ou algum ponto
de acesso desconhecido na lista?" — perguntar sempre, não só quando há suspeita.
Q7 "O PMF está habilitado e o método de autenticação é adequado?"

## Evidência empírica exigida nesta etapa
Print do scanner com SSID, BSSID e canal de cada ponto de acesso encontrado, com
horário. Print da configuração de segurança do SSID oficial (PMF, método de
autenticação) no controller/AP. "Não tem nada estranho" sem esse print não encerra a
checagem.

## Material de apoio
Rogue AP, evil twin, deauth forjado, PMF e 802.1X estão demonstrados no cenário "AP
falso" de `../recursos/animacao-04-wifi-operacao-e-seguranca.html`. Detalhamento
completo (tabela de métodos de autenticação, o que cada um prova) na seção "Conceitos
em profundidade" de `../framework-diagnostico.md` (bloco 10).
