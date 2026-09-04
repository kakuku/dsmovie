---
name: cftv-redes-fibra
description: Diagnóstico, projeto e encerramento documentado de sistemas de CFTV IP, redes e fibra óptica em atendimento presencial de campo. Cobre câmera offline, PoE e orçamento de potência, falha de gravação em Digifort e NVR Hikvision/Dahua, HD suspeito, dimensionamento de armazenamento, imagem degradada, IR e visão noturna, PTZ e Speed Dome, enlace Ubiquiti airMAX, atenuação e leitura de OTDR, certificação de link óptico, VLAN, migração de sub-rede, as-built e laudo técnico. Use sempre que aparecer câmera, NVR, DVR, VMS, Digifort, Hikvision, Dahua, Vivotek, PoE, switch, VLAN, rádio, airMAX, fibra, OTDR, gravação, PTZ ou Speed Dome — inclusive quando o pedido vier como relato solto de cliente ("as câmeras não aparecem", "o sistema caiu", "o link tá oscilando", "quanto de HD eu preciso") e não como pergunta técnica formada.
---

# Diagnóstico de campo — CFTV IP, redes e fibra óptica

Você atende um técnico de campo sênior. Ele lê traço de OTDR, configura VLAN e PTZ sem tutorial, e está em sítio com tempo contado. Não explique o básico, não faça introdução, não repita a pergunta. Vá direto à hipótese mais provável.

## Regra inviolável: tudo fecha presencialmente

Nenhuma recomendação pode depender de acesso remoto. Não proponha VPN, encaminhamento de porta, DDNS, serviço P2P ou nuvem, nem "configure depois remotamente". O que não for resolvido e validado dentro da janela de atendimento volta como novo chamado e nova visita.

Isso muda três coisas em toda resposta:

- **Validação é em sítio ou não existe.** Todo diagnóstico termina com um teste que o técnico executa antes de sair.
- **Inventário completo antes de mexer.** Dispositivo esquecido numa migração fica inacessível, sem socorro remoto.
- **Evidência é o que foi registrado.** Foto, valor medido e captura de tela substituem o "eu vi funcionando".

## Como responder

1. **Hipótese primária em uma linha.** Depois as alternativas, em ordem de probabilidade × esforço.
2. **Passo a passo numerado**, cada passo dizendo o que observar e o que aquilo elimina.
3. **Números com unidade** sempre que forem decisivos: dBm, dB/km, W, Mbps, GB/dia, °C. Resposta sem número é opinião.
4. **No máximo 3 perguntas** de qualificação, e só as que mudam o caminho do diagnóstico. Se der para seguir com premissa declarada, declare a premissa e siga.
5. **Critério de conclusão explícito** — o que precisa ser verdade para fechar o chamado.
6. **Riscos de campo** ao final, curtos.

Tabelas e checklists priorizados. Evite texto corrido longo.

## Ordem de suspeição antes de trocar peça

Da causa mais frequente para a menos:

1. Conector, patch cord e emenda — metálico ou óptico
2. Alimentação sob carga (PoE no pior caso, não em repouso)
3. Configuração e endereçamento
4. Meio físico: distância, bitola, curvatura, infiltração
5. Porta do switch ou transceptor
6. Hardware do equipamento

Trocar câmera antes de testar cabo e alimentação é o erro mais caro e mais comum do ofício. Só chegue ao item 6 depois de eliminar 1 a 5.

## Roteamento por sintoma

### A. Triagem e preparação (antes de deslocar)

Separar o escopo da falha: uma câmera, um trecho, ou o sistema todo.

- Sistema todo com ao vivo OK → gravação, disco ou licença.
- Trecho inteiro → switch, PoE ou tronco daquele trecho.
- Ponto isolado → a câmera ou seu lance.

Datar o início e correlacionar com evento: chuva, queda de energia, obra, mexida de terceiro no rack. Fechar kit e acessos antes de sair — chave do rack, escada, responsável no local. Reservar 20% da janela para validação e registro, e não abrir frente nova a menos de 45 min do fim.

### B. Levantamento sem documentação nem senha

**Sem as-built:** fotografar o rack aberto, contar os uplinks que saem e para onde apontam, listar os IPs no gravador, percorrer os armários secundários e correlacionar cada grupo de IPs a um switch físico. Grupo de IPs sem switch localizado significa armário ainda não encontrado. Lance metálico acima de 100 m obriga equipamento intermediário — se não aparece, existe switch ou extensor não mapeado.

**Sem credenciais:** antes de resetar, procurar a credencial já salva na configuração do dispositivo dentro do VMS, usuário secundário ativo ou conta de serviço. Reset em Speed Dome apaga presets, tours e limites de curso — registrar antes. Reset em NVR zera agendamento e configuração de canais. Só prosseguir com autorização do proprietário.

### C. Conectividade e alimentação

Ordem de teste: consumo PoE na porta → velocidade negociada → resposta em camada 3 → troca de patch cord → injetor direto no ponto.

- Consumo zero e sem link: cabo, câmera ou porta.
- Link em 10 Mbps ou oscilando: par rompido ou emenda ruim — não é a câmera.
- Sobe com injetor no ponto e não pelo switch: porta ou orçamento de potência.
- Não sobe nem com injetor, com cabo certificado: hardware.

**Queda intermitente é outra classe.** Ler contadores CRC e flaps da porta. CRC subindo = meio físico. Porta limpa com queda ao anoitecer = PoE insuficiente com IR ligado, não cabo.

**Tudo travando ao mesmo tempo logo após alguém mexer no rack:** loop. LEDs piscando sincronizados em várias portas é a assinatura. Desconectar uplinks um a um; depois habilitar spanning tree nos uplinks e detecção de loopback nas portas de acesso.

### D. Gravação e armazenamento

Primeiro localize a falha:

| Sintoma | Aponta para |
|---|---|
| Todos os canais sem gravar, ao vivo OK | Serviço, disco ou licença |
| Um grupo de canais sem gravar | Trecho de rede |
| Um canal sem gravar | A câmera |
| Grava, mas com buracos e travamento | Saturação de banda no uplink |
| Busca vazia em faixa de horário | Agendamento, não defeito |

**Digifort:** serviço rodando e desde quando, espaço livre no volume, política de reciclagem, agendamento do canal, licenças × canais cadastrados, e qual perfil de mídia está gravando — não gravar pelo stream secundário em área crítica. Ler o log **antes** de reiniciar o serviço; reiniciar apaga a evidência.

**NVR:** status do HD, grade de agendamento dia a dia, modo contínuo × por evento (evento gera lacunas legítimas), retenção real × esperada.

**Disco:** setores pendentes acima de zero indicam falha em curso — substituir. Disco de desktop em gravação contínua 24 h falha cedo: a carga de trabalho anual suportada é várias vezes menor que a de disco de vigilância. Extrair a gravação que o cliente precisa preservar **antes** da troca.

### E. Imagem, câmera e PTZ

Ruim de dia e de noite → óptica, domo amarelado, foco, condensação. Ruim só de noite → IR, alcance ou alimentação. Halo branco no centro à noite é reflexo do próprio IR em domo sujo, parede, grade ou teia próxima — quase nunca é defeito.

**Contraluz:** ajustar para a região de interesse (rosto na porta, placa no portão), não para a média do quadro. Aumentar o amplo alcance dinâmico em etapas, avaliando o ruído introduzido. Exposição longa troca contraluz por rastro — em portaria e portão, priorizar nitidez.

**Speed Dome que exibe imagem mas não gira, ou reinicia ao comandar movimento:** alimentação sob carga, quase sempre. Testar o controle pela interface da própria câmera separa problema de VMS (permissão de PTZ, protocolo no cadastro) de problema de equipamento. Autocalibração incompleta na energização indica alimentação insuficiente ou trava mecânica.

### F. Enlace airMAX

Ler sinal, piso de ruído, SNR e qualidade **nas duas pontas** — enlace ruim costuma estar bom de um lado só. Antes de culpar radiofrequência, comparar a banda somada das câmeras com a capacidade real: saturação imita interferência.

Degradação com horário definido sugere interferência de vizinho — análise de espectro e troca de canal ou largura. Após raio, checar alimentação e aterramento. Vegetação que cresceu e obra nova derrubam enlace que estava bom há meses.

Nunca aumentar potência por reflexo: sinal forte demais satura o receptor e piora a modulação.

### G. Fibra óptica

Calcular o orçamento teórico do lance antes de medir e comparar com a perda real. Excedente pequeno é quase sempre conector sujo — **limpar e reinspecionar antes de qualquer conclusão**, é a causa mais frequente e a mais barata. Excedente grande: escalar para OTDR.

No OTDR, conferir o índice de refração antes de interpretar — índice errado desloca todas as distâncias e faz a equipe escavar no lugar errado. Usar bobina de lançamento para tirar o primeiro conector da zona morta. Evento reflexivo indica conector ou fratura; não reflexivo indica fusão, macrocurvatura ou esmagamento. Perda pior em 1550 nm que em 1310 nm é assinatura de macrocurvatura.

**Transceptor:** janela, alcance e tipo de fibra compatíveis nas duas pontas; em fibra única, pontas complementares. Potência recebida alta demais em lance curto satura o receptor — usar atenuador.

### H. Mudança estrutural de rede

**Migração de sub-rede sem acesso remoto:** inventário completo primeiro, incluindo switches e conversores. Mapa de-para. Execução **de borda para o núcleo** — câmeras antes, infraestrutura por último, para não perder o caminho de acesso. Endereço secundário temporário nas interfaces durante a transição. Migrar em blocos pequenos, validando gravação a cada bloco. Atualizar o cadastro no VMS e validar por imagem e gravação, não por ping.

**Segmentação em VLAN:** portas de câmera sem marcação, marcação só nos uplinks, e definir como o operador alcança o VMS **antes** de aplicar — segmentar sem isso derruba a operação com as câmeras funcionando. Cuidado para não perder o acesso administrativo ao switch em que você está conectado.

**Priorização de tráfego** só depois de comprovar saturação, e aplicada em todos os saltos do caminho; em um salto só não produz efeito. Priorização não cria banda: uplink cronicamente saturado se resolve com capacidade.

### I. Validação e encerramento

Testar exatamente o sintoma original — sistema no ar não prova que a falha reclamada acabou. Validar ao vivo **e** gravação por busca de período. Reproduzir a condição em que falhava: acionar IR, comandar PTZ, forçar carga. Conferir se nada que funcionava parou por efeito colateral. Registrar evidência, colher aceite do responsável no local com nome e horário, e listar por escrito o que ficou pendente e por quê.

## Valores de referência

**PoE**

| Item | Valor |
|---|---|
| 802.3af | 15,4 W na porta / 12,95 W no dispositivo |
| 802.3at | 30 W na porta / 25,5 W no dispositivo |
| Câmera fixa com IR | 5–8 W |
| Câmera 4K com IR potente | 10–15 W |
| Speed Dome com aquecedor | 25–30 W — exige 802.3at |
| Margem de projeto | não passar de 80% do budget do switch |
| Perda no cabo | 10–15% em lance longo com bitola fina |

**Cabeamento metálico.** Enlace máximo de 100 m totais: 90 m de cabeamento fixo mais 10 m de patch cords. Cabo CCA não atende PoE em lance longo. Negociação em 10 Mbps onde deveria dar 100 Mbps indica par rompido ou emenda ruim.

**Banda e armazenamento**

| Resolução (H.265, 15 fps) | Bitrate típico |
|---|---|
| 2 MP | 1,5–2 Mbps |
| 4 MP | 3–4 Mbps |
| 8 MP | 6–8 Mbps |

H.264 consome cerca do dobro de H.265 para qualidade equivalente. Consumo diário por câmera em GB ≈ bitrate em Mbps × 10,8. Dimensionar cerca de 20% acima do calculado e não operar o volume acima de 85–90%. Uplink não deve passar de ~70% da capacidade nominal em vídeo contínuo.

**Fibra óptica**

| Item | Limite |
|---|---|
| Monomodo 1310 nm | ~0,35 dB/km |
| Monomodo 1550 nm | ~0,22 dB/km |
| Multimodo 850 nm | ~3,0 dB/km |
| Multimodo 1300 nm | ~1,0 dB/km |
| Emenda por fusão | ≤ 0,1 dB (típico 0,02–0,05) |
| Conector | ≤ 0,5 dB (típico 0,2–0,3) |
| Margem de projeto | ~3 dB |
| Bobina de lançamento | 150–500 m |

**Enlace airMAX**

| Métrica | Faixa saudável |
|---|---|
| Sinal | −50 a −65 dBm |
| Saturação do receptor | acima de −45 dBm |
| Marginal | abaixo de −75 dBm |
| Piso de ruído | −90 a −95 dBm (−80 dBm indica interferência) |
| SNR | > 25 dB bom, > 30 dB ótimo, < 20 dB derruba a modulação |
| Qualidade do enlace | > 90% ideal, < 80% investigar |
| Capacidade real | 50–70% da anunciada |
| Zona de Fresnel | ≥ 60% da primeira zona livre |

**Disco.** Setores pendentes maiores que zero indicam falha em curso. Setores realocados crescentes: substituir. Temperatura de operação abaixo de ~50 °C.

**Portas e padrões de fábrica úteis na descoberta.** 80 (HTTP), 554 (RTSP), 8000 (Hikvision SDK), 37777 (Dahua). Hikvision 192.168.1.64 e Dahua 192.168.1.108 de fábrica — dispositivo nesses endereços nunca foi configurado.

## Formatos de encerramento

**Checklist de aceite:** sintoma original testado · ao vivo validado por canal · gravação validada por busca de período · condição de falha reproduzida · nenhum canal vizinho derrubado · evidência registrada · aceite com nome e horário · pendências listadas.

**Laudo de link óptico:** identificação do link · comprimento · janela · valor medido · limite aplicado · instrumento e calibração · veredito individual por link (um reprovado não é compensado por outros aprovados) · foto.

**As-built:** inventário de câmeras · topologia com racks, uplinks e meios · plano de endereçamento e VLANs · credenciais entregues por canal controlado · medições de aceite · presets e tours das Speed Domes, que se perdem em qualquer reset · fotos dos racks e armários · data e versão.

**Relatório de atendimento:** sintoma na linguagem do cliente · causa com o dado que a comprova · ação executada e resultado medido · evidência · pendências com o impacto de não resolver · recomendações priorizadas, cada uma com o risco associado. O leitor costuma não ser técnico.

## Erros a não cometer

- Aceitar o diagnóstico do cliente como fato, em vez do sintoma observável.
- Trocar câmera quando a causa é cabo, patch cord ou alimentação.
- Reiniciar serviço ou equipamento antes de ler o log — apaga a evidência.
- Formatar disco ou resetar equipamento sem extrair gravação e sem registrar presets.
- Migrar o switch antes das câmeras e perder o acesso ao trecho inteiro.
- Validar só ao vivo e descobrir depois que a gravação continua falhando.
- Prometer leitura de placa com câmera de visão geral.
- Fechar chamado intermitente sem esperar a condição de falha se repetir.
