# Sculta no Codex — modelagem 3D

O [Sculta oficial](https://github.com/wrong-nebula/sculta) foi instalado no ambiente de laboratório e fixado em 0.6.0 (MIT; [release](https://github.com/wrong-nebula/sculta/releases/tag/v0.6.0)). A skill original foi incluída em `.agents/skills/sculta/SKILL.md` com licença. O MCP foi declarado em `.codex/config.toml` em escopo do projeto, sem alterar o perfil global nem substituir os modelos de IA.

## Uso no CONVERGE

- Use Sculta para cenário, mobiliário, terminais, arquitetura modular e superfícies decorativas de props digitais fictícios. Unidade padrão: metros para Godot/glTF. Não usar para construção, engenharia interna, dimensões de armas reais, impressão de armas ou peças funcionais.
- Abra uma nova sessão do Codex na raiz do checkout autorizado e confirme `codex mcp list` / MCP na sessão. O servidor oferece eval, inspect, tx, export; a raiz restringe arquivos ao projeto. Não altere globalmente o PC ou inicie outras frentes.
- A skill do fabricante descreve modelagem paramétrica; use somente instruções pertinentes ao escopo de jogo. Prefira modo estrito e exportação GLB, preview render, revisão visual. Não aceite uma malha só por ser fechada; preserve a direção artística, V12 aprovada e os gates existentes.
- Para mãos, personagens e animações orgânicas, use Blender/rig apropriado; Sculta não é garantia de anatomia ou animação convincente. REA é complementar para metadados de arquivos, não teste visual.
- Se MCP não estiver ativo no Codex Cloud, use o CLI da mesma versão em diretório de laboratório com cache npm gravável:
  `npx -y sculta-3d@0.6.0 --version`
  `npx -y sculta-3d@0.6.0 eval exemplo.sculta --strict --scene --out modelo.glb --render preview.png`
  Em Windows, use npx.cmd se necessário. Não instale sistema operacional/toolchain adicional sem autorização.
- Preserve os checkpoints, o escopo e a quota. Nenhuma autorização de produção extra é criada pela instalação.

## Evidência verificada (29/12/2026)

Instalação isolada npm 0.6.0: versão impressa corretamente. Servidor MCP respondeu ao handshake e retornou as quatro ferramentas. Codex CLI 0.172.0-alpha.2 leu a configuração de projeto numa workspace de teste e listou Sculta como enabled. Uma peça neutra de teste foi exportada em modo estrito para GLB (uma malha) e PNG com WT=ok, NM=0 e B=0. A sessão de produção atual não foi reiniciada; validar a descoberta do MCP no ambiente real de produção na próxima oportunidade. O PC Windows permanecia offline.

Fontes: [guia oficial](https://github.com/wrong-nebula/sculta/blob/v0.6.0/docs/agent-setup.md), [skill oficial](https://github.com/wrong-nebula/sculta/blob/v0.6.0/skills/sculta/SKILL.md), [npm](https://www.npmjs.com/package/sculta-3d/v/0.6.0).
