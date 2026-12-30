# Laboratório: Acesso Remoto a Máquinas Linux

Laboratório prático do módulo **Acesso Remoto a Máquinas Linux**, do curso de Cibersegurança da DIO, feito em dezembro de 2026.

O objetivo foi praticar o acesso remoto via SSH em dois cenários: uma VM Linux local no VirtualBox e uma instância na nuvem da AWS (EC2), indo além do básico com verificação de identidade do servidor, login por chave, hardening, auditoria de logs e limpeza de recursos.

> **Sobre os dados deste documento:** IPs, endereço MAC, IDs de recursos da AWS, fingerprints e nomes de usuário foram removidos ou trocados por marcadores como `<IP_DA_VM>` e `<usuario>`. Substitua pelos valores do seu próprio ambiente.

---

## 1. Ambiente utilizado

| Item | Detalhe |
|---|---|
| Máquina física | PC com Windows 11, conectado por Wi-Fi à rede de casa |
| Virtualização | VirtualBox com Ubuntu Server 26.04.1 LTS |
| Clientes SSH | OpenSSH nativo do Windows (Prompt de Comando e PowerShell), PuTTY e PuTTYgen |
| Nuvem | Conta nova na AWS, plano Free, região Ohio (`us-east-2`) |

---

## 2. Linha do tempo

| Etapa | O que foi feito | Resultado |
|---|---|---|
| 1. Preparação | `ip a` na VM mostrou um IP da faixa interna do NAT do VirtualBox | Rede trocada para **Placa em modo Bridge** |
| 2. Servidor SSH | `openssh-server` já instalado, ativado por `ssh.socket` | Porta 22 escutando |
| 3. Windows → VM | Fingerprint conferido na VM antes do `yes` | Conexão pelo `ssh` e pelo PuTTY |
| 4. Login por chave | `ssh-keygen -t ed25519` com passphrase, chave pública no `authorized_keys` | Log mostrou `Accepted publickey` |
| 5. Hardening | Arquivo `00-hardening.conf` desligando senha e root | Teste negativo: `Permission denied (publickey)` |
| 6. IP fixo | Netplan com IP estático, aplicado com `netplan try` | IP sobreviveu ao reboot |
| 7. IPv6 | Ping IPv6 falhava (Bridge sobre Wi-Fi) | Preferência por IPv4 via `/etc/gai.conf` |
| 8. Conta AWS | Plano Free, MFA duplo, alerta de orçamento | Conta protegida antes de criar recursos |
| 9. Instância EC2 | t3.micro Ubuntu 26.04, chave ED25519 `.pem`, SSH só do "Meu IP" | Instância criada |
| 10. Acesso AWS | Fingerprint pelo log do sistema, `ssh -i ... ubuntu@<IP_PUBLICO_DA_INSTANCIA>` | Conectado pelo `ssh` |
| 11. Auditoria AWS | `sshd -T` e `journalctl` filtrado | Só os meus 2 logins em 6 dias |
| 12. PuTTY + .ppk | Conversão no PuTTYgen com passphrase adicionada | Conectado pelo PuTTY |
| 13. Encerramento | Instância encerrada e recursos excluídos | Conta limpa, custo de ~US$ 2 coberto por créditos |

---

## 3. Parte local (VirtualBox)

### 3.1 Rede
- No modo **NAT** a VM recebe um IP de uma rede interna do VirtualBox, e o Windows não a alcança por esse IP.
- No modo **Bridge** a VM recebe um IP do roteador e vira "mais uma máquina" da rede de casa.
- Cuidado: em Bridge, qualquer aparelho da mesma rede enxerga a VM. Em rede pública, prefira NAT com redirecionamento de porta ou Host-only.

### 3.2 Servidor SSH
- `systemctl status ssh` mostrou `inactive (dead)` com `TriggeredBy: ssh.socket`. Não é erro: no Ubuntu novo o `ssh.socket` escuta a porta 22 e liga o serviço quando chega uma conexão.
- Confirmação:
```bash
sudo ss -tlnp | grep :22
```

### 3.3 Verificação do fingerprint (antes de confiar)
```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub   # rodar na VM
```
- O fingerprint mostrado na VM foi comparado com o que o Windows exibiu na primeira conexão. Só aceitei (`yes`) depois de confirmar que eram iguais.
- O Windows grava a identidade em `C:\Users\<usuario_windows>\.ssh\known_hosts`. O PuTTY tem cadastro próprio e pergunta de novo.
- Quando o IP da VM mudou, o SSH mostrou *"This host key is known by the following other names"*: ele confia na chave, não no IP.

### 3.4 Login por chave
```cmd
ssh-keygen -t ed25519 -C "<comentario_da_chave>"
type "%USERPROFILE%\.ssh\id_ed25519.pub" | ssh <usuario>@<IP_DA_VM> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```
- Permissões corretas: `.ssh` = `700`, `authorized_keys` = `600`.
- Prova pelo log:
```bash
sudo journalctl --since "15 min ago" | grep Accepted
```

### 3.5 Hardening do SSH
Arquivo `/etc/ssh/sshd_config.d/00-hardening.conf` (o prefixo `00-` garante que seja lido primeiro, e no SSH vale o primeiro valor lido):
```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```
Sequência segura:
```bash
sudo sshd -t                                   # valida (sem saída = ok)
sudo sshd -T | grep -Ei 'passwordauthentication|kbdinteractive|permitrootlogin'
sudo systemctl restart ssh                     # com a sessão antiga aberta
```
Testes no Windows:
- `ssh <usuario>@<IP_DA_VM>` → pede a passphrase e entra (teste positivo)
- `ssh -o PubkeyAuthentication=no <usuario>@<IP_DA_VM>` → `Permission denied (publickey)` (teste negativo)

### 3.6 IP fixo com Netplan
- Snapshot da VM tirado antes.
- Backup do arquivo original fora de `/etc/netplan/` (o Netplan lê todo `.yaml` da pasta).
- Feito pela tela do VirtualBox, porque mudar o IP derruba a sessão SSH.
- O IP fixo foi escolhido fora da faixa que o roteador costuma distribuir e testado com `ping` antes, para não colidir com outro aparelho.

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      match:
        macaddress: <MAC_DA_VM>
      set-name: enp0s3
      dhcp4: false
      dhcp6: true
      addresses:
        - <IP_FIXO_DA_VM>/24
      routes:
        - to: default
          via: <IP_DO_GATEWAY>
      nameservers:
        addresses: [<IP_DO_GATEWAY>, 1.1.1.1]
```
```bash
sudo grep -P "\t" /etc/netplan/00-installer-config.yaml   # procura Tabs (YAML não aceita)
sudo netplan try                                          # desfaz sozinho em 120 s se não confirmar
```
- Sinais de sucesso no `ip a`: o IP fixo aparece sem a palavra `dynamic` e com `valid_lft forever`.

### 3.7 IPv6 e preferência por IPv4
- O ping para o `google.com` resolvia para IPv6 e tinha 100% de perda. Com `ping -4` funcionava.
- Correção: em `/etc/gai.conf`, tirar o `#` da linha `precedence ::ffff:0:0/96  100`.

---

## 4. Parte AWS

### 4.1 Preparação da conta
- **Plano Free:** créditos de US$ 100 no cadastro e prazo de cerca de 6 meses. O projeto fica preso a uma região (no meu caso, Ohio, `us-east-2`).
- **Não clicar em "Ativar recursos avançados":** tira a conta do plano Free e não tem volta.
- **MFA duplo:** Windows Hello (WEBAUTHN) + app autenticador no celular (TOTP), um como reserva do outro.
- **Alerta de orçamento:** modelo "Zero spend budget". Orçamento só avisa, não bloqueia gastos.

### 4.2 Criação da instância
| Campo | Escolha |
|---|---|
| Nome | `lab-ssh-dio` |
| AMI | Ubuntu Server 26.04 LTS (provedor verificado), usuário padrão `ubuntu` |
| Tipo | t3.micro (~US$ 0,0104/hora) |
| Par de chaves | ED25519, formato `.pem`, guardado na pasta `.ssh` do usuário |
| Security Group | SSH na porta 22 liberado só para o **"Meu IP"** (`/32`), não para `0.0.0.0/0` |
| Disco | 8 GiB gp3 |
| Assistentes | Ignorados ("Iniciar sem um passo a passo") para controlar cada decisão |

### 4.3 Fingerprint do servidor na nuvem
- Console → instância → **Ações → Monitorar e solucionar problemas → Obter log do sistema** → buscar `BEGIN SSH HOST KEY FINGERPRINTS`.
- O servidor tinha 3 chaves de identidade (ECDSA, ED25519 e RSA). O fingerprint ED25519 do log foi comparado com o exibido pelo SSH antes de aceitar.

### 4.4 Conexão
```cmd
ssh -i "%USERPROFILE%\.ssh\<nome_da_chave>.pem" ubuntu@<IP_PUBLICO_DA_INSTANCIA>
```
- A instância tem um IP privado (visto dentro da máquina, na VPC) e um IP público (usado para acessar de fora).
- Antes de reconectar dias depois, conferir se o IP de casa mudou, porque o Security Group só libera o IP cadastrado:
```cmd
curl -4 ifconfig.me
```

### 4.5 Auditoria
```bash
sudo sshd -T | grep -Ei 'passwordauthentication|permitrootlogin|kbdinteractive'
sudo journalctl --since "7 days ago" | grep sshd | grep -E "Accepted|Invalid|Failed"
```
- Padrão da AWS: senha desligada e `permitrootlogin prohibit-password` (root só com chave). O hardening da VM local foi mais restritivo (`no`).
- Em 6 dias ligada: só 2 logins, ambos meus, com chave. Nenhuma tentativa de robô, graças ao Security Group restrito.
- Correlação de evidências: o fingerprint da chave que aparece no log bateu com o resultado de `ssh-keygen -lf <nome_da_chave>.pem` no PC.
- As centenas de avisos do `amazon-ssm-agent` vêm da falta de uma função IAM na instância. São inofensivos.

### 4.6 PuTTY com .ppk
- PuTTYgen → **Load** (filtro "All Files") → arquivo `.pem` → preencher comentário + passphrase → **Save private key** como `.ppk`.
- Não clicar em **Generate**: isso cria uma chave nova, que a AWS não conhece.
- PuTTY: Host `ubuntu@<IP_PUBLICO_DA_INSTANCIA>`, **Connection → SSH → Auth → Credentials** apontando o `.ppk`, sessão salva para reutilizar.
- A conexão caiu por ociosidade (`PuTTY (inactive)`). Resolvido com **Connection → Seconds between keepalives = 30**.

### 4.7 Encerramento e limpeza
| Passo | Status |
|---|---|
| Instância encerrada (*Terminate*, não *Stop*) | ✅ Encerrada |
| Volumes EBS | ✅ Nenhum disco órfão |
| Security Group do laboratório | ✅ Excluído (o `default` não se apaga) |
| Par de chaves | ✅ Excluído |
| IPs elásticos | ✅ Nenhum criado |
| `known_hosts` local | ✅ `ssh-keygen -R <IP_PUBLICO_DA_INSTANCIA>` |
| Arquivos `.pem` e `.ppk` | ✅ Apagados |

### 4.8 Custos e créditos
- A instância ficou **6 dias ligada esquecida**: custo estimado de **US$ 2,07**, coberto pelos créditos.
- Créditos ganhos: US$ 100 (cadastro) + US$ 20 (criar orçamento) + US$ 20 (lançar e encerrar uma instância EC2) = **US$ 140**.

---

## 5. Erros e como foram resolvidos

| Situação | Causa | Solução |
|---|---|---|
| Senha "não digitava" | No Linux a senha não aparece na tela | Digitar no escuro. O `Login incorrect` era senha errada |
| `Connection timed out` | VM em NAT, depois IP mudando a cada reboot | Bridge + IP fixo no Netplan |
| `who` não mostrava a sessão SSH | Registro de sessões mudou no Ubuntu novo | `loginctl list-sessions` |
| `grep` no Netplan: `Permission denied` | Arquivo do root com permissão `600` | Usar `sudo` |
| Ping "Recebidos = 4" para um IP livre | Quem respondia era o próprio PC (ARP sem resposta) | Ler as linhas, não só o resumo |
| `Move-Item` não reconhecido | Comando de PowerShell no Prompt de Comando | Usar `move` ou abrir o PowerShell (prompt com `PS`) |
| `Could not resolve hostname` | Faltou um ponto no IP | Redigitar o IP |
| Região indisponível na AWS | Plano Free prende o projeto em uma região | Usar a região do projeto |
| `curl ipconfig.me` | Nome errado (é `ifconfig`) e resposta em IPv6 | `curl -4 ifconfig.me` |
| `grep` trouxe centenas de linhas | Palavras em minúsculo e filtro genérico | `grep sshd \| grep -E "Accepted\|Invalid\|Failed"` |
| Instância "sumiu" após encerrar | Filtro `Estado = running` ativo no console | Limpar filtros |
| PuTTY sem aceitar digitação | Conexão caiu por ociosidade | Restart Session + keepalive de 30 s |
| Instância ligada por 6 dias | Esquecimento | Encerrar no mesmo dia do laboratório |

---

## 6. Lições principais
- Conferir o fingerprint antes de aceitar qualquer servidor.
- Chave com passphrase vale mais que senha. Testar a chave com uma sessão aberta antes de desligar a senha.
- Validar configuração antes de aplicar (`sshd -t`, `netplan try`).
- Firewall restritivo (Security Group com "Meu IP") elimina o ruído de robôs.
- Logs bem filtrados respondem "quem, de onde e com qual credencial".
- Padrão do fornecedor não é o mais seguro possível: revisar e endurecer.
- Filtros (no `grep` ou no console) decidem o que você enxerga.
- Na nuvem: MFA e orçamento antes de tudo, anotar a região e o ID da instância, encerrar e limpar no fim.
- Não publicar prints ou documentos com IPs, IDs de recursos, fingerprints ou dados da conta.

---

## 7. Comandos de referência

| Objetivo | Comando |
|---|---|
| Ver IP no Linux | `ip a` |
| Ver IP no Windows | `ipconfig` |
| IP público (IPv4) | `curl -4 ifconfig.me` |
| Porta 22 escutando | `sudo ss -tlnp \| grep :22` |
| Fingerprint do servidor | `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` |
| Fingerprint de uma chave | `ssh-keygen -lf arquivo.pem` |
| Gerar chave | `ssh-keygen -t ed25519 -C "comentario"` |
| Remover host antigo | `ssh-keygen -R <IP>` |
| Conectar com chave | `ssh -i chave.pem <usuario>@<IP>` |
| Validar sshd | `sudo sshd -t` |
| Configuração efetiva do sshd | `sudo sshd -T` |
| Auditoria de logins | `sudo journalctl --since "7 days ago" \| grep sshd \| grep -E "Accepted\|Invalid\|Failed"` |
| Sessões ativas | `loginctl list-sessions` |
| Aplicar rede com segurança | `sudo netplan try` |
| Desligar com segurança | `sudo poweroff` |
