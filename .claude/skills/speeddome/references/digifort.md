# Integração no Digifort

Os nomes de menu variam entre versões do Digifort. Trate os caminhos abaixo como orientação e
peça à pessoa que confirme o rótulo que ela está vendo, em vez de insistir num caminho que
talvez não exista na versão instalada.

## Antes de tudo: quem precisa enxergar a câmera é o servidor

O erro de diagnóstico mais caro no Digifort é testar conectividade da máquina errada. O
Cliente de Administração costuma rodar numa estação diferente do **Servidor de Gravação**, e
quem abre a conexão com a câmera é o servidor.

Se a estação do técnico pinga a câmera e abre a web dela, isso **não prova nada** sobre o
servidor. Repita ping, teste de porta e VLC **a partir do servidor Digifort** (acesso remoto,
ou peça para alguém executar lá) antes de mexer em qualquer configuração de câmera.

Vale o mesmo para VLANs: servidor e câmera podem estar em segmentos diferentes, com o cliente
de administração num terceiro.

## Escolha do driver

No cadastro da câmera há **Fabricante** e **Modelo**. Duas rotas possíveis, e a comparação
entre elas é diagnóstico por si só:

- **Driver nativo** (Fabricante: Hikvision) — geralmente pela porta **8000** (SDK). Costuma dar
  melhor suporte a PTZ, presets e eventos.
- **ONVIF** (Fabricante: ONVIF) — pela porta **80**. Mais genérico, e exige que o **usuário
  ONVIF** exista na câmera (ver `hikvision.md` — na Hikvision ele é separado do usuário web).

Se o nativo falha e o ONVIF funciona, a causa está no lado do SDK: porta 8000 fechada, versão
de firmware não coberta pelo driver, ou modelo mapeado errado. Se o ONVIF falha e o nativo
funciona, o problema é o usuário ONVIF ou o relógio da câmera.

Quando o modelo exato não estiver na lista, um modelo próximo da mesma família costuma
funcionar para vídeo — mas é justamente aí que o **PTZ** falha, porque os comandos de movimento
diferem entre famílias. Se o sintoma for "vídeo ok, PTZ não mexe", suspeite disto primeiro.

## Credenciais

- A câmera pode ter usuários com níveis diferentes; um usuário sem permissão de stream ou de
  PTZ autentica e falha na hora de usar. Teste com um usuário administrador para isolar.
- Senha com caractere especial já causou problema em integrações; se houver suspeita, troque
  temporariamente por uma senha alfanumérica simples só para o teste.
- Se a câmera esteve numa porta PoE de NVR Hikvision, a senha dela pode ter sido reescrita
  pelo gravador. A credencial guardada no Digifort fica desatualizada sem ninguém ter mexido
  nela.

## Perfis de mídia

Depois que a câmera conecta mas não aparece imagem, o perfil de mídia é o suspeito principal:

- **Codec** — H.265 na câmera contra versão de Digifort que só trata H.264 dá conexão sem
  imagem. Teste rápido: forçar H.264 na câmera.
- **Resolução e FPS** acima do que o perfil aceita.
- **Multicast** configurado sem que a rede o suporte — o servidor assina o grupo e nada chega.
  Alterne para unicast como teste.
- Perfil apontando para um stream que não existe naquele modelo (secundário desabilitado).

## Licença

O Digifort é licenciado por número de câmeras. Com a licença esgotada, a câmera nova
simplesmente não entra em operação — e a mensagem nem sempre deixa claro que o motivo é
licenciamento. Confira a quantidade licenciada contra a quantidade de câmeras já cadastradas e
ativas antes de investigar mais fundo. Vale checar também se a licença é do servidor certo,
em instalação com mais de um servidor de gravação.

## Onde ler o que aconteceu

- O **Cliente de Administração** tem a área de logs do servidor e o status por câmera; é o
  primeiro lugar a olhar, e a mensagem de erro por câmera costuma nomear a causa
  (autenticação, timeout, recusa de conexão).
- No disco, os arquivos de log ficam na pasta de instalação do Digifort, no servidor. Peça o
  trecho correspondente ao horário da falha em vez do arquivo inteiro.
- Distinga os três erros mais comuns, porque apontam para camadas diferentes:
  - **timeout / sem resposta** → rede ou serviço fora (camadas 2–3)
  - **conexão recusada** → porta errada ou serviço desabilitado (camada 3)
  - **falha de autenticação** → credencial, usuário ONVIF ausente, conta bloqueada, ou
    relógio fora de hora

## Serviço do servidor e firewall

- O Digifort roda como serviço no Windows. Depois de mudanças de rede no servidor, vale
  conferir se o serviço subiu.
- O firewall do Windows no servidor pode bloquear as portas de saída para a câmera e as portas
  de entrada dos clientes. Ao testar, teste com o firewall temporariamente desativado apenas
  se a rede for controlada — e reative depois, registrando o resultado.

## Convivência com o NVR

Câmera servindo NVR e Digifort ao mesmo tempo dobra o número de streams puxados. Se ambos
puxam o stream principal e alguém ainda abre o VLC, é possível estourar o limite de conexões
simultâneas da dome. Sintoma: um dos consumidores funciona e o outro não, alternadamente,
sem padrão claro. Configure o Digifort para o stream secundário na visualização ao vivo quando
não precisar da resolução máxima em tempo real.
