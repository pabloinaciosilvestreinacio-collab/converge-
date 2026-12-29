# Roadmap de produção — escopo progressivo
| ID | Prioridade | Entregável | Gate de avanço |
| --- | --- | --- | --- |
| C0 | Fundação | Repo, projeto Godot limpo, input/reinício, câmera FPS, arena cinza mínima, logging de FPS. | Abre e testa na build padrão, sem erros de execução. |
| C1 | Feel | Movimento responsivo, colisão, câmera, estados e feedback de combate fictício, braço 1P provisório. | Jogador usa controles reais, animações/inputs não travam; repetir percurso. |
| C2 | Loop | 2v2/3v3 local, 3 terminais, rodadas, vitória/empate/reinício e kits 2 slots. | Partida completa e casos de contestação sem softlock; testers entendem objetivo. |
| C3 | Netcode | Lobby privado, 2 clientes, servidor autoritativo de estado de jogo, reconexão/saída, testes latência/perda simuladas. | 2 e depois 6 clientes completam partida e convergem estado sem confiar no cliente. |
| C4 | Level | Primeiro mapa original compacto; rotas e zonas distintas, legibilidade em 720p; prop kit modular. | Playtest cego, nenhuma rota dominante sem alternativa; métricas e ajustes. |
| C5 | Art & anim | 2 operadores, rig comum, braços 1P, materiais e módulos; animações integradas. | Comparação visual no jogo, mesma hitbox, transições e contato coerentes, licenças. |
| C6 | UX/audio | Menu, lobby, kit UI, HUD, settings/feedback e som original. | Acessibilidade, leitura, teclado e jogo completo; volumes persistem. |
| C7 | QA | Export Windows, performance alvo, regressão e playtests. | Dados no hardware real e ação definida para cada defeito. |
| C8 | Expansão | 5v5, modo clássico, outros mapas e elenco. | C2–C7 provados; demanda real, custo e manutenção viáveis. |

Ordem: C0–C2 primeiro; C7 contínuo; C3 após loop mínimo, C4/C5/C6 só no necessário para validar e depois acabamento. Não cancelar requisitos por adiar. Antes de C8, revisar riscos de fragmentar jogadores. Nenhuma entrega de arte substitui a jogabilidade. As primeiras tarefas devem ser pequenos lotes reversíveis e documentados.

D08 obrigatório em C2: estado de configuração pré-rodada consistente em todos os clientes; C4: mapa irregular original, múltiplas conexões e validação de todas as combinações; C7: rota alcançável, colisão, reset, legibilidade e teste humano por configuração.
