# fast-fix

Conjunto de **skills para o Claude** que diagnosticam e otimizam computadores lentos ou com problemas — Windows, macOS e Linux — falando com o usuário em linguagem simples, sem jargão.

## Como funciona

1. **Fase 1 — diagnóstico (somente leitura).** Nada é alterado. O Claude levanta o perfil da máquina, disco, memória, inicialização, programas, energia e segurança (e rede, drivers ou impressora, conforme a queixa).
2. **Relatório** em Markdown e HTML (arquivo único, funciona offline) com nota de saúde de 0 a 100 e semáforo.
3. **Fase 2 — ações**, só as que o usuário aprovar, uma por uma. Antes da primeira, é criado um ponto de restauração.
4. **Tudo vai para um log** (`~/fast-fix/logs/AAAA-MM-DD.jsonl`) com o comando para desfazer cada ação.

## Skills

| Skill | O que faz |
|---|---|
| `fast-fix` | Orquestra todas as outras e gera o relatório |
| `fast-fix-overview` | Perfil de hardware e saúde geral (só leitura) |
| `fast-fix-disk` | Espaço, saúde do disco, lixo recuperável, limpeza segura |
| `fast-fix-memory` | Processos que consomem RAM/CPU, swap, processos suspeitos |
| `fast-fix-initialize` | Programas e serviços que iniciam com o sistema |
| `fast-fix-apps` | Bloatware, programas duplicados e sem uso |
| `fast-fix-power` | Plano de energia, superaquecimento, throttling |
| `fast-fix-security` | Antivírus, firewall, extensões, proxy, sinais de malware |
| `fast-fix-network` | Wi-Fi, DNS, latência, perda de pacotes, velocidade |
| `fast-fix-drivers` | Dispositivos que sumiram ou pararam de funcionar |
| `fast-fix-printer` | Instalar e destravar impressoras |
| `fast-fix-backup` | Verifica backup e cria ponto de restauração |
| `fast-fix-undo` | Desfaz ações lendo o log |

## Regras de segurança

- Diagnóstico nunca altera nada.
- Toda ação exige um "sim" explícito, item por item.
- Pastas do sistema (`C:\Windows`, `C:\Program Files`, `/System`, `/usr`, `/etc`…) nunca são mexidas.
- Arquivos vão para a lixeira, não são apagados; itens de inicialização são desativados, não removidos.
- Sem privilégio de administrador, nada é contornado: vira pendência no relatório.

## Instalação

Copie as pastas de `skills/` para a pasta de skills do Claude Code:

```powershell
Copy-Item -Recurse .\skills\* "$env:USERPROFILE\.claude\skills\"
```

No macOS/Linux:

```bash
cp -r skills/* ~/.claude/skills/
```

Depois é só dizer ao Claude algo como *"meu computador está lento"* ou chamar `/fast-fix`.

## Licença

[MIT](LICENSE)
