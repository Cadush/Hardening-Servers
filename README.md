# Hardening Servers - Auditoria de Seguranca de Servidores Linux

Auditoria automatizada de servidores Linux utilizando **Lynis** e verificacoes customizadas. Um unico comando analisa configuracoes, identifica ameacas e gera um relatorio HTML com recomendacoes de correcao.

Todos os direitos reservados a Carlos Eduardo.

---

## O que faz

```
Servidor Linux --> Auditoria --> Relatorio HTML + JSON
```

O pipeline analisa o servidor em **8 camadas**:

| Camada | O que verifica |
|---|---|
| Lynis | Auditoria completa (score de hardening) |
| Usuarios | Root login SSH, usuarios sem senha, UID 0 |
| Firewall | Firewall ativo, portas perigosas expostas |
| Atualizacoes | Patches de seguranca pendentes |
| Permissoes | SUID, /etc/shadow, world-writable |
| Servicos | Servicos inseguros ativos (telnet, rsh) |
| Kernel | IP forwarding, ASLR, SYN cookies |
| Auditoria | auditd, fail2ban, logrotate |

---

## Quick Start

### Auditoria local (no proprio servidor)

```bash
# Executar auditoria (requer root)
make audit

# Abrir relatorio
xdg-open reports/<timestamp>/report.html
```

### Auditoria remota (via SSH)

```bash
# Auditar servidor remoto
make audit-remote HOST=root@192.168.1.100

# Relatorio salvo localmente em reports/
```

---

## Comandos disponiveis

| Comando | Descricao |
|---|---|
| `make audit` | Auditoria no servidor local (requer sudo) |
| `make audit-remote HOST=user@ip` | Auditoria em servidor remoto via SSH |
| `make report DIR=reports/<ts>` | Regenera relatorio HTML |

---

## Resultado esperado

Apos executar `make audit`, o pipeline gera:

```
reports/20260525_143000/
├── report.html            <-- Relatorio visual (abrir no navegador)
├── server-info.json       # Hostname, IP, OS, kernel
├── lynis-output.txt       # Output completo do Lynis
├── lynis-report.dat       # Dados estruturados do Lynis
├── users.json             # Findings de usuarios/SSH
├── firewall.json          # Findings de firewall/portas
├── updates.json           # Atualizacoes pendentes
├── permissions.json       # Permissoes inseguras
├── services.json          # Servicos perigosos
├── kernel.json            # Configuracoes de kernel
├── audit.json             # Logs e auditoria
├── open-ports.txt         # Lista de portas abertas
├── suid-files.txt         # Arquivos com bit SUID
└── pending-updates.txt    # Pacotes desatualizados
```

### Relatorio HTML

O relatorio inclui:

- Grafico de pizza com distribuicao de severidades
- Lynis hardening score
- Informacoes do servidor (hostname, IP, OS, kernel)
- Data do scan e usuario que executou
- Secoes por categoria com problema e correcao sugerida
- Lista de portas abertas
- Botao para exportar como PDF

---

## Requisitos

- Linux (Debian/Ubuntu, RHEL/CentOS, ou derivados)
- Acesso root (sudo) para auditoria local
- SSH configurado para auditoria remota
- jq (para geracao do relatorio HTML)
- Lynis (instalado automaticamente se ausente)

### Instalar dependencias

```bash
# Debian/Ubuntu
sudo apt install -y lynis jq

# RHEL/CentOS
sudo yum install -y lynis jq
```

---

## Exportar PDF

1. Abra o `report.html` no navegador
2. Clique no botao "Exportar PDF"
3. No dialogo de impressao, selecione "Salvar como PDF"

---

## Estrutura do Projeto

```
Hardening Servers/
├── scripts/
│   ├── audit.sh            # Orquestrador principal
│   └── report-server.sh    # Gerador de relatorio HTML
├── reports/                 # Output das auditorias
├── config/                  # Configuracoes customizadas
├── docs/                    # Documentacao adicional
└── Makefile                 # Atalhos
```

---

## Verificacoes detalhadas

### Usuarios e SSH
- PermitRootLogin habilitado
- Usuarios sem senha em /etc/shadow
- Usuarios com UID 0 alem do root
- Autenticacao por senha no SSH
- SSH na porta padrao 22

### Firewall e Rede
- Firewall desabilitado (ufw/iptables/firewalld)
- Portas de banco de dados expostas (3306, 5432, 6379, 27017)
- Servicos de cache expostos (11211, 9200)
- Docker socket exposto (2375)

### Kernel
- IP forwarding habilitado
- ICMP redirects aceitos
- SYN cookies desabilitado
- ASLR desabilitado

### Auditoria
- auditd inativo
- fail2ban inativo
- Logrotate sem configuracao
