# Conceitos obrigatórios — converge_production

Fiscalize todas as referências (incluindo a rejeitada), inclua IDs nos briefings e gates; não gastar quota em arte antes de C0–C2.

[Catálogo geral](../README.md) · [Skill](../../.agents/skills/converge-production/SKILL.md) · [QA](../../docs/QA_ACEITE.md)

| Prancha | Aplicação | Gate |
| --- | --- | --- |
| [CV-C01](../Character_animation_reference_sheet_a705c196.jpg) — Locomoção e animações (C1/C5) | Poses idle, andar, correr, agachar, salto, equipar, ações virtuais, recarga, interação e ativar módulo. | Movimento/resposta e transições testados em build, rig estável; armadura só referência de pose, não direção final. |
| [CV-C02](../Character_concept_sheet_for_FPS_ae8ae9ea.jpg) — Vistas dos 2 operadores (C5) | Frente/lado/costas/3/4 e estados de cor. | Aproveitar vistas e silhueta, mas reduzir armadura/coletes, diferenciar roupas e rostos; mesma base de hitboxes; sem aprovação final. |
| [CV-C03](../Concept_art_characters_for_CONVERGE_24176566.jpg) — Elenco realista antigo — REFERÊNCIA REPROVADA (C5) | Quatro avatares militares homogêneos e nomes emprestados. | NÃO adotar o estilo realista, nomes Vigil/Breach/Cypher ou papéis fixos; arquivo mantido somente como exemplo negativo. |
| [CV-C04](../Environment_props_concept_sheet_80d6f021.jpg) — Props industriais estilizados (C4/C5) | Placas de orientação, luz, tubulação, mobiliário e obstáculos de cenário. | Consistência de escala e linguagem gráfica; colisões previsíveis, objetos não atrapalham leitura/fluxo, controlar custo e licenças. |
| [CV-C05](../Fictional_game_equipment_concept%E2%80%A6_627ee7d6.jpg) — Equipamentos digitais fictícios (C5) | Silhuetas, grafite, azul, cobre, marfim e variações visuais de props. | Exclusivamente representação cosmética virtual. Nomes e especificações da prancha não são aprovados; consistência 1P/HUD e animação in-game. |
| [CV-C06](../First-person_arms_concept_sheet_af06bf15.jpg) — Braços e mãos em primeira pessoa (C1/C5) | Vistas, luvas, pulsos modulares, poses de interação e de ativação. | Contato, clipping, FOV e animações com input real; evitar armadura exagerada; não tratar detalhes ilustrados como hardware real. |
| [CV-C08](../Gameplay_and_HUD_concept_design_e2dca8aa.jpg) — Mockup de gameplay e HUD (C2/C6) | Mapa, placar, tempo, vida, slots, objetivo, tela de configuração e confirmação. | Layout útil, mas opções/nomes/custos inventados não substituem ECO/ÂNCORA/PRISMA/FLUXO, 2 slots e orçamento experimental 5; testar 720p e acesso sem depender de cor. |
| [CV-C09](../Modular_environment_concept_sheet_1d6523e2.jpg) — Kit modular de cenário (C0/C4/C5) | Módulos de parede/canto, piso, rampa, pilares, portas, escada, passarela e props. | Graybox primeiro; medidas e circulação verificadas, encaixes e colisões estáveis. Mapas originais, sem labirinto cinza ou importação de arte prematura. |
| [CV-C10](../Modular_kits_concept_sheet_14fe4195.jpg) — Kits modulares (C2/C5/C6) | Quatro módulos e efeitos conceituais, escolha de dois slots por jogador. | Núcleo explícito: ECO atividade recente de terminal; ÂNCORA estabiliza captura; PRISMA tela visual temporária; FLUXO interação breve. Ajustáveis por dados; UI, regras e estado validados, sem wallhack nem poderes fixos. |
| [CV-C11](../Teammate_approaching_terminal_B_09b38fd2.jpg) — Gameplay do Circuito (C2/C3/C4/C6) | FPS em arena, companheiro, terminais A/B/C identificados, placar e ativação de dois terminais em sequência. | Provar loop 2v2/3v3 primeiro, contestação, estado comum aos clientes, feedback e clareza; imagem conceitual (não gameplay gravado), não copiar layout. |
| [CV-C12](../Terminals_concept_sheet_for_CONV%E2%80%A6_f2d1e5fd.jpg) — Terminais e estados (C2/C3/C4/C5/C6) | Neutro com círculo, ativo com losango azul, contestado com triângulo cobre; vistas do objeto. | Um estado autoritativo de objetivo convergente para todos os clientes, transições e sinais da UI testáveis; mais de uma pista além da cor. Elementos decorativos não mudam as regras. |

Abra os arquivos pertinentes ao lote e registre IDs/evidências. Preserve GDD, precedência, identidade original e decisões humanas.
