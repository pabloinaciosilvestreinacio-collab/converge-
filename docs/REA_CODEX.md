# REA oficial no Codex — integração portátil

**Escopo:** ferramenta de pesquisa e QA de artefatos do CONVERGE. Não iniciar lote, não modificar arquivos de jogo nem consumir quota de produção enquanto o HOLD estiver ativo. A instalação local não integra assets.

## Método recomendado: plugin oficial no Codex Desktop/CLI

No computador onde o Codex realmente está instalado, com Node.js compatível e Codex atualizado, verifique primeiro se o REA já está instalado. Se não estiver, use a distribuição oficial:

```powershell
codex plugin list
codex plugin marketplace add morluto/rea
codex plugin add rea@rea
codex plugin list
```

Abra uma nova sessão após a instalação; verifique se a skill oficial e o MCP REA aparecem. Se o cliente não suportar comandos de plugin, a alternativa oficial de registro é a seguinte (rodar fora do repositório em diretório confiável):

```powershell
npx rea-agents@7.1.0 setup --client codex --dry-run
npx rea-agents@7.1.0 setup --client codex
```

Revise a lista de mudanças e backups antes de aprovar a configuração. Não instalar Hopper/Ghidra ou outros provedores; não são necessários para a inspeção de GLB. Não registre simultaneamente o plugin e o setup, para evitar MCP duplicado. Para setup direto apenas, valide com `npx rea-agents@7.1.0 doctor --client codex --json`. Para plugin, confirme via `codex plugin list` e uma chamada de inspeção autorizada na sessão nova. Não use doctor como prova de plugin.

## Fallback portátil para Codex Cloud ou ambientes sem MCP

A skill `.agents/skills/converge-rea/SKILL.md` está no projeto e instrui o Codex a usar a ferramenta oficial sob demanda. Não depende de um MCP conectado ao PC do Pablo. Abra um terminal em diretório confiável fora do projeto inspecionado, confirme Node.js e execute:

```text
node --version
npx -y rea-agents@7.1.0 --version
npx -y rea-agents@7.1.0 inspect-artifact "/caminho/absoluto/arquivo-autorizado.glb" --detail summary --evidence_output "/caminho/absoluto/evidencia-nova.json" --json
```

Em Windows, substitua `npx` por `npx.cmd` se necessário. O arquivo de evidência deve ser novo e permanecer no laboratório, sem credenciais ou artefatos privados em commits. Caso exista REA oficial previamente instalado, pode-se usar esse executável e verificar sua versão. Não execute npm no diretório alvo, nem scripts de instalação de repositórios desconhecidos.

## Verificação de aceite

- REA 7.1.0 já executado no laboratório da Dot em quatro arquivos GLB abertos e modelos próprios; ver `REA_ANIMACAO_FPS.md`.
- **A máquina física estava offline no momento da preparação em 29/12/2026.** A instalação no Codex Desktop e o teste de MCP no ambiente de destino ainda não foram verificados.
- A primeira chamada usa um arquivo pequeno e autorizado. Resultado válido deve conter identificação do artefato, cobertura e limitações. Falha no ambiente não autoriza burlar sandbox.
- O REA não substitui inspeção dos dedos, render, deformação, qualidade visual nem teste de jogo no Blender/Godot.
- A ferramenta é local; não é um serviço remoto nem mecanismo de acesso a arquivos de jogos sem autorização.

Fontes: [REA oficial](https://github.com/morluto/rea), [instalação e integração Codex](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md), [CLI e evidências](https://github.com/morluto/rea/blob/main/docs/getting-started/cli.md).
