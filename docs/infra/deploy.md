# Deploy

Processo de deploy automático via PowerShell script.

## Script: `scripts/deploy-localbuild.ps1`

Build local → Compress → SCP → Docker load → Compose up

**Comando**:
```powershell
cd C:\Projetos\OpenFinance
pwsh scripts\deploy-localbuild.ps1 -ServerIP 2.24.98.144 -SSHUser root
```

**Pré-requisitos**:
- Docker Desktop rodando
- Git
- OpenSSH
- Chave SSH: `$HOME\.ssh\id_ed25519_deploy`

## Etapas

### 1. Validação local
- Docker rodando?
- SSH acessível?
- Docker no servidor?

### 2. Cleanup no servidor
- Remove containers antigos
- Limpa builder cache
- Cria swap 2GB

### 3. Envio de código
- `git archive HEAD` → tarball (budget-agent)
- `git archive HEAD` → tarball (openfinance-admin)
- SCP com compressão

### 4. Build local
- Docker build das 2 imagens localmente
- `docker save` → tarball
- SCP (comprimido) para servidor

### 5. Load e start
- `docker load` das imagens
- `docker compose up -d`
- Aguarda healthchecks

### 6. Webhook setup
- Detecta cloudflared URL
- Auto-registra webhook no Evolution

## Rollback

Se deploy falhar:
```bash
docker compose down
```

## Performance

- Build local: ~3-5 min (Next.js é lento)
- SCP + docker load: ~2 min
- Total: ~10-15 min

Sem build no servidor = economia de RAM
