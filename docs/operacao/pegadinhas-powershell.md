# Pegadinhas de PowerShell e SSH

Armadilhas comuns ao operar a VPS via SSH desde Windows.

## 1. SSH quoting (aspas)

### Problema
```powershell
# ERRADO — PS interpreta && como operador:
ssh root@host "echo hello && echo world"
# Erro: && não é token PS

# ERRADO — Aspas duplas internas são consumidas:
ssh root@host "sed -i 's/foo/bar/g' file"
# Bash recebe sem aspas
```

### Solução
Usar call operator `&` com array splatting:
```powershell
# CERTO:
$cmd = "echo hello && echo world"
& ssh @sshArgs root@host $cmd

# CERTO — Single-quoted strings:
& ssh @sshArgs root@host 'sed -i "s/foo/bar/g" file'
```

## 2. Operadores Bash vs PowerShell

PowerShell 5.1 não suporta `&&`, `||` como operadores. Usar call operator `&`:

```powershell
# ERRADO:
Invoke-Expression "ssh root@host 'docker ps && echo ok'"

# CERTO:
$cmd = "docker ps && echo ok"
& ssh @sshArgs root@host $cmd
```

## 3. Escapar sed patterns

```powershell
# CERTO — Usar | como delimiter:
& ssh root@host 'sed -i "s|^ADMIN_CORS=.*|ADMIN_CORS=http://localhost:3000|" .env'
```

## 4. Aspas duplas no JSON remotamente

```powershell
# CERTO:
$json = '{"name":"test"}'
& ssh root@host "curl -d '$json' http://api"
```

## 5. touch budget.db criando diretório

```powershell
# CERTO — Pré-criar arquivo:
& ssh root@host "touch /root/openfinance/budget.db"
```

## 6. CRLF line endings

```powershell
# CERTO — Converter antes de SCP:
$script = Get-Content script.sh -Raw
$script = $script -replace "`r`n", "`n"
$script | Out-File script.sh -Encoding UTF8
```

## 7. Stdin/Stdout em pipes

```powershell
# CERTO — Pipe no lado remoto:
& ssh root@host "docker ps | grep running"
```

## 8. Timeout de SSH

```powershell
# CERTO:
$sshArgs = @(
    "-i", "path/to/key",
    "-o", "ConnectTimeout=30",
    "-o", "ServerAliveInterval=30"
)
```

## 9. Variáveis de ambiente

```powershell
# CERTO:
& ssh root@host "export VAR=value; echo $VAR"
```

## Checklist

- [ ] Use `& ssh @sshArgs` (não Invoke-Expression)
- [ ] Command é string opaca
- [ ] Aspas: duplas PS, simples bash
- [ ] Patterns: delimiter `|` em vez de `/`
- [ ] Pipes: lado remoto
- [ ] Timeouts: ServerAliveInterval
