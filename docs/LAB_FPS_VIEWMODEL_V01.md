# CONVERGE — Laboratório FPS / Viewmodel V01 (29/12/2026)

## Requisito de Pablo
Câmera FPS tático e animações de mãos/braços de três tipos de equipamento, inspiradas na legibilidade e linguagem visual de CS/VALORANT, com identidade original. Não copiar modelos, nomes, texturas ou animações.

## Pesquisa e aplicação
- [Riot — desenvolvimento do arsenal visual](https://playvalorant.com/pt-br/news/dev/como-o-arsenal-de-valorant-foi-desenvolvido/): silhueta legível, feedback e ritmo coerentes.
- [Riot — produção de skins](https://playvalorant.com/pt-br/news/dev/o-processo-de-producao-e-idealizacao-das-skins-de-arma-de-valorant/): preservar clareza visual e consistência competitiva.
- [Riot — Elderflame](https://playvalorant.com/en-us/news/dev/breathing-life-into-elderflame/): mãos e feedback sincronizados com linguagem visual; idle discreto.
- [Godot Camera3D](https://docs.godotengine.org/en/4.8/classes/class_camera3d.html) e [AnimationTree](https://docs.godotengine.org/en/stable/tutorials/animation/animation_tree.html): base para transições e blend futuros.
- [Valve — atualização de animação](https://www.counter-strike.net/newsentry/528750051218948816?l=portuguese): custo de animação em CPU/rede; não extrapolar benchmark.

## Arte e implementação isolada
Meridian V3; Godot 4.8 Compatibility; câmera mundo vertical 72°, viewmodel 65° em SubViewport transparente e World3D independente, braços abaixo do centro da tela, rotação suave pequena, opção movimento reduzido. 3 GLBs (Compact, Longform, Shard), uma malha por item após otimização, seis clipes importados por item: idle, equip, inspect, action_virtual, reload_visual, move_bob (18 ao todo). São gestos visuais abstratos sobre o conjunto e não modelagem de mecanismos reais. Sem combate, projéteis, rig anatômico/IK, animação independente dos dedos ou simulação física de equipamento. Clipes provados pelos testes de importação e transição; renders e vídeo silencioso produzidos no Blender, não capturas do motor.
Projeto isolado e arquivos editáveis foram entregues diretamente ao usuário; não há dependência de DEAD CASE. Pacotes: CONVERGE_FPS_Lab_V01.zip (projeto Godot e log) e CONVERGE_Viewmodels_Lab.zip (Blender, GLBs, scripts, renders e preview). Não confundir com build de produção.

## Evidência
Godot headless: 34/34 verificações com GLBs otimizados: três modelos, movimentação, câmeras independentes, seis clipes por item, resolução dos nomes de clipes, retorno ao idle, alternância, movimento e redução de movimento. Teste sem renderização; sem benchmark GPU/PC alvo ou playtest humano. Aceite artístico pendente.

## Critério de próxima revisão
Rig de braços e mãos, poses anatômicas, contato convincente e transições sem interseções; testes em perspectiva de jogo, todos os modelos e movimentos; separar animação visual de câmera do mundo; modo reduzido e clareza competitiva. Isolar mudanças: reusar o laboratório em C0/C1 quando apropriado, sem desviar para arte massiva (C5) antes de base jogável. Não implantar assets definitivos sem aprovação de Pablo.
