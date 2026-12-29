# CONVERGE — catálogo de conceitos por agentes

Upload humano em 29/12/2026, origem 6a50d2c4e00f12fd7e6e8cad30940f377f99ae31. Foram inspecionadas as 12 imagens: **11 pranchas únicas** (10 referências úteis com ressalvas e 1 referência de arte rejeitada); uma cópia exata do HUD. Os arquivos originais permanecem intactos e a pasta usa .gdignore para não entrar nos recursos importados pelo Godot. ID CV-C identifica referência visual, não tarefa C0–C8 e não implementação.

## Leitura por agente
- [converge_production](por-agente/production.md)
- [converge_game_design](por-agente/game-design.md)
- [converge_gameplay](por-agente/gameplay.md)
- [converge_netcode](por-agente/netcode.md)
- [converge_level_design](por-agente/level-design.md)
- [converge_art_animation](por-agente/art-animation.md)
- [converge_ux_audio](por-agente/ux-audio.md)
- [converge_qa](por-agente/qa.md)
- [converge_research](por-agente/research.md)

Leia [AGENTS.md](../AGENTS.md), [GDD](../docs/GDD.md), [decisões](../docs/DECISOES.md), [direção de arte](../docs/DIRECAO_DE_ARTE.md), [roadmap](../docs/ROADMAP.md) e [QA](../docs/QA_ACEITE.md). Antes de cada lote, abra as pranchas relevantes ao papel e tarefa, incluindo engenharia. Repasse IDs e critérios aos subagentes. Não carregar todas as imagens a cada microajuste, não abrir frentes prematuras. Todos os papéis mantêm C0/C1/C2 primeiro e C7 contínuo; produção só quando autorizada.

| ID / imagem | Marco | Agentes | Aplicação | Gate de aceite |
| --- | --- | --- | --- | --- |
| [CV-C01](Character_animation_reference_sheet_a705c196.jpg) — Locomoção e animações | C1/C5 | gameplay, art-animation, qa | Poses idle, andar, correr, agachar, salto, equipar, ações virtuais, recarga, interação e ativar módulo. | Movimento/resposta e transições testados em build, rig estável; armadura só referência de pose, não direção final. |
| [CV-C02](Character_concept_sheet_for_FPS_ae8ae9ea.jpg) — Vistas dos 2 operadores | C5 | art-animation, gameplay, qa | Frente/lado/costas/3/4 e estados de cor. | Aproveitar vistas e silhueta, mas reduzir armadura/coletes, diferenciar roupas e rostos; mesma base de hitboxes; sem aprovação final. |
| [CV-C03](Concept_art_characters_for_CONVERGE_24176566.jpg) — Elenco realista antigo — REFERÊNCIA REPROVADA | C5 | art-animation, research, production | Quatro avatares militares homogêneos e nomes emprestados. | NÃO adotar o estilo realista, nomes Vigil/Breach/Cypher ou papéis fixos; arquivo mantido somente como exemplo negativo. |
| [CV-C04](Environment_props_concept_sheet_80d6f021.jpg) — Props industriais estilizados | C4/C5 | level-design, art-animation, qa | Placas de orientação, luz, tubulação, mobiliário e obstáculos de cenário. | Consistência de escala e linguagem gráfica; colisões previsíveis, objetos não atrapalham leitura/fluxo, controlar custo e licenças. |
| [CV-C05](Fictional_game_equipment_concept%E2%80%A6_627ee7d6.jpg) — Equipamentos digitais fictícios | C5 | art-animation, gameplay, ux-audio, research | Silhuetas, grafite, azul, cobre, marfim e variações visuais de props. | Exclusivamente representação cosmética virtual. Nomes e especificações da prancha não são aprovados; consistência 1P/HUD e animação in-game. |
| [CV-C06](First-person_arms_concept_sheet_af06bf15.jpg) — Braços e mãos em primeira pessoa | C1/C5 | art-animation, gameplay, qa | Vistas, luvas, pulsos modulares, poses de interação e de ativação. | Contato, clipping, FOV e animações com input real; evitar armadura exagerada; não tratar detalhes ilustrados como hardware real. |
| [CV-C08](Gameplay_and_HUD_concept_design_e2dca8aa.jpg) — Mockup de gameplay e HUD | C2/C6 | ux-audio, gameplay, game-design, qa | Mapa, placar, tempo, vida, slots, objetivo, tela de configuração e confirmação. | Layout útil, mas opções/nomes/custos inventados não substituem ECO/ÂNCORA/PRISMA/FLUXO, 2 slots e orçamento experimental 5; testar 720p e acesso sem depender de cor. |
| [CV-C09](Modular_environment_concept_sheet_1d6523e2.jpg) — Kit modular de cenário | C0/C4/C5 | level-design, art-animation, gameplay, qa | Módulos de parede/canto, piso, rampa, pilares, portas, escada, passarela e props. | Graybox primeiro; medidas e circulação verificadas, encaixes e colisões estáveis. Mapas originais, sem labirinto cinza ou importação de arte prematura. |
| [CV-C10](Modular_kits_concept_sheet_14fe4195.jpg) — Kits modulares | C2/C5/C6 | game-design, gameplay, netcode, art-animation, ux-audio, qa, research | Quatro módulos e efeitos conceituais, escolha de dois slots por jogador. | Núcleo explícito: ECO atividade recente de terminal; ÂNCORA estabiliza captura; PRISMA tela visual temporária; FLUXO interação breve. Ajustáveis por dados; UI, regras e estado validados, sem wallhack nem poderes fixos. |
| [CV-C11](Teammate_approaching_terminal_B_09b38fd2.jpg) — Gameplay do Circuito | C2/C3/C4/C6 | game-design, gameplay, netcode, level-design, ux-audio, qa | FPS em arena, companheiro, terminais A/B/C identificados, placar e ativação de dois terminais em sequência. | Provar loop 2v2/3v3 primeiro, contestação, estado comum aos clientes, feedback e clareza; imagem conceitual (não gameplay gravado), não copiar layout. |
| [CV-C12](Terminals_concept_sheet_for_CONV%E2%80%A6_f2d1e5fd.jpg) — Terminais e estados | C2/C3/C4/C5/C6 | game-design, gameplay, netcode, level-design, art-animation, ux-audio, qa | Neutro com círculo, ativo com losango azul, contestado com triângulo cobre; vistas do objeto. | Um estado autoritativo de objetivo convergente para todos os clientes, transições e sinais da UI testáveis; mais de uma pista além da cor. Elementos decorativos não mudam as regras. |

## Controle de conflitos
- [CV-C07](Gameplay_and_HUD_concept_design_e2dca8aa%20%281%29.jpg) é uma duplicata byte a byte de [CV-C08](Gameplay_and_HUD_concept_design_e2dca8aa.jpg) (mesmo SHA-256). Use CV-C08 como referência canônica do mockup; mantenha o arquivo entregue, sem duplicar integração.
- CV-C03 é referência **reprovada** por estilo militar realista e nomes copiados; não usar como alvo visual. CV-C01/02/06 têm armaduras exageradas: aproveitar poses, vistas e contato; não substituir a identidade 3D cartunesca adulta, streetwear tecnológico, faces expressivas e silhuetas próprias sem aprovação humana. Identificadores 01–04, nenhum nome próprio copiado.
- CV-C08 ilustra nomes e módulos que não correspondem ao GDD. O núcleo é o CV-C10 (ECO, ÂNCORA, PRISMA, FLUXO) cruzado com GDD; 2 slots e 5 pontos experimentais, personagem independente do kit. Rótulo ou número na imagem não vira nova regra/estatística.
- CV-C11 é conceito de gameplay, não captura real. Nenhuma imagem prova jogo implementado. Sem importar referência como textura, animação ou asset de jogo automaticamente. Só assets originais/licenciados com origem registrada.
- Ao concluir lote, registrar `C-ID | CV-C IDs | interpretação/desvio | SHA | evidência/QA | estado | próxima ação` no HANDOFF/histórico. Testar a build, não apenas a imagem. Marcar REFERÊNCIA, IMPLEMENTADO-SEM-ACEITE, APROVADO-COM-PROVA, REPROVADO ou BLOQUEADO. Novas mídias entram no índice com origem, papel e conflito; o nome dos arquivos originais permanece estável. CONVERGE independente do DEAD CASE.
