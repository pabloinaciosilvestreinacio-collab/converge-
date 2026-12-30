# Equipe de IA do CONVERGE
Nove perfis de agentes portáteis e nove skills de projeto. Agentes são declarações locais de especialidade; não ficam trabalhando sozinhos. O orquestrador usa decisão humana, GDD, roadmap e QA. Invoke quando houver benefício, sem delegar cada microtarefa. Se o harness não suportar a arquitetura aprovada, mantenha HOLD e informe.

| Agente | Skill | Missão |
| --- | --- | --- |
| [converge_production](../../.codex/agents/converge-production.toml) | [converge-production](../../.agents/skills/converge-production/SKILL.md) | Ciclo de produção e coordenação de lotes do CONVERGE. |
| [converge_game_design](../../.codex/agents/converge-game-design.toml) | [converge-game-design](../../.agents/skills/converge-game-design/SKILL.md) | Game design, Circuito, kits modulares e equilíbrio de rodadas. |
| [converge_gameplay](../../.codex/agents/converge-gameplay.toml) | [converge-gameplay](../../.agents/skills/converge-gameplay/SKILL.md) | Engenharia Godot de controles FPS, estados e interação do jogo. |
| [converge_netcode](../../.codex/agents/converge-netcode.toml) | [converge-netcode](../../.agents/skills/converge-netcode/SKILL.md) | Arquitetura multiplayer do jogo, autoridade e sincronização. |
| [converge_level_design](../../.codex/agents/converge-level-design.toml) | [converge-level-design](../../.agents/skills/converge-level-design/SKILL.md) | Level design competitivo, blockout e arte ambiental de mapa. |
| [converge_art_animation](../../.codex/agents/converge-art-animation.toml) | [converge-art-animation](../../.agents/skills/converge-art-animation/SKILL.md) | Arte 3D, rigs, animações, importação e licenças. |
| [converge_ux_audio](../../.codex/agents/converge-ux-audio.toml) | [converge-ux-audio](../../.agents/skills/converge-ux-audio/SKILL.md) | UX e HUD competitivo, acessibilidade, fluxo de lobby e áudio original. |
| [converge_qa](../../.codex/agents/converge-qa.toml) | [converge-qa](../../.agents/skills/converge-qa/SKILL.md) | QA, avaliação humana, otimização e controle de aceite. |
| [converge_research](../../.codex/agents/converge-research.toml) | [converge-research](../../.agents/skills/converge-research/SKILL.md) | Consultor obrigatório de pesquisa e aceite: cruza acordos, GDD, fontes, testes e risco. |

Primeira leitura: AGENTS.md, GDD, ROADMAP, QA_ACEITE, HANDOFF e decisões. Pesquisa obrigatória para decisões relevantes ou revisão de marco, não para cada patch. O produtor decide e registra, Codex implementa apenas quando solicitado. Supervisor Sol médio Standard; oito especialistas Luna 5.6 baixo Standard. Máximo dois ativos. Leia [orquestração e receitas](ORQUESTRACAO_SUPERVISIONADA.md) e [estado](STATUS_TRABALHADORES.md). Runtime ainda não validado; produção aguarda autorização.

## Memória e histórico
- [Memórias por perfil](MEMORIAS.md): contexto durável e próxima atuação de cada agente.
- [Histórico de atuação](HISTORICO.md): registro append-only de trabalho e prova.
- [Histórico do produto](../HISTORICO.md), [decisões](../DECISOES.md), [handoff](../HANDOFF.md).

## Conceitos por perfil

[Catálogo mestre e índices por agente](../../Converge_concepts/README.md). Cada skill e perfil deve consultar os conceitos pertinentes e registrar IDs e prova. Os agentes não estão executando automaticamente; aplicar no próximo lote autorizado.

## Ferramenta transversal REA
A [skill converge-rea](../../.agents/skills/converge-rea/SKILL.md) é adicional, sem criar outro agente. Pesquisa, arte/animação e QA podem usar o REA oficial sob demanda para inspeção de artefatos autorizados. Leia [guia de instalação e fallback](../REA_CODEX.md). Não iniciar produção enquanto HOLD.
