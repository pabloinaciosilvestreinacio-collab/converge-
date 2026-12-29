# CONVERGE — Laboratório FPS Viewmodel V02 — 29/12/2026

## Feedback obrigatório de Pablo
V01 não aprovada: dedos não eram visíveis; mão aparentava não segurar o objeto, particularmente Shard; ausência de física/contato visual das mãos. Repetir ciclo animação → revisão visual de mão e objeto → próxima iteração. Referência enviada por Pablo 20h31: captura de primeira pessoa de VALORANT, com viewmodel proeminente no quadrante inferior direito, material fosco e luvas de contorno humano; preservar centro livre, direção visual estilizada adulta. Referência qualitativa, não copiar assets/nomes/animações, nem reproduzir detalhes funcionais reais.

## Implementação experimental V02
- Três conjuntos originais, cada um com uma malha skinned segmentada e esqueleto de 35 ossos: braço, antebraço, palma, quatro dedos articulados e polegar em cada mão. Pose artística de contato redesenhada, falanges legíveis, tamanhos distintos, materiais têxteis e superfícies suaves sem estética de massinha. Props fictícios exclusivamente cosméticos, opacos, sem componentes funcionais.
- 7.748/9.216/6.736 triângulos (Compact/Longform/Shard), 17/16/17 superfícies, 6 gestos visuais por item. Cada GLB contém 18–19 tracks no inspect importado. Rotação independente de dedo validada por AnimationPlayer.seek; auditoria de canais GLB confirma 14 canais de dedos variáveis por clipe.
- Câmara do mundo e viewmodel independentes, 72°/65° verticais, transições melhoradas, oscilação filtrada e proporcional à velocidade, opção de reduzir movimento, seleção rápida estável, retículo discreto.
- Teste Godot 4.8 headless 42/42; importação independente 3/3; log e script de auditoria inclusos no pacote. Evidência visual: renders originais Blender, closes de mão, vídeo silencioso de movimento e composição de render real do mapa Meridian V3 com viewmodels. Composição não é captura de gameplay.
- Arquivos entregues: CONVERGE_FPS_Lab_V02.zip (Godot e testes), CONVERGE_Viewmodels_V02_Lab.zip (Blender, GLBs, comparação e vídeo). V01 preservada para comparação.

## Gate para aprovação, antes de integrar arte definitiva
1. Cinco dedos anatomicamente críveis e legíveis no close-up, tecido e palma contínuos, sem aparência de segmentos mecânicos.
2. Contato visual entre a mão e objetos fictícios durante os gestos, sem flutuação nem atravessamento aparente; revisar os frames críticos e cada transição, não só idle. Segmentar a validação por Compact, Longform e Shard. A V02 tem rig articulado mas skinning ainda segmentado e não tem simulação de física de mãos; não declarar rig/IK definitivo, ausência absoluta de clipping ou teste de GPU.
3. Enquadramento comparado com referência do autor: proporções e perspectiva, presença no canto inferior direito, visão central, reuso da identidade visual.
4. Teste de transições, redução de movimento, captura real do motor e teste humano antes de aceite. Revisão artística obrigatória do Pablo.

C0–C2 continuam prioritários na produção; reaproveitar o laboratório somente onde ajuda C0/C1. C5 não deve virar remodelagem prematura nem consumir a janela de Codex antes de fundação jogável. DEAD CASE continua separado.

29/12, 20h35: Pablo REPROVOU a V02 artisticamente. A Shard continua parecendo deitada e o contato de mãos ainda não convence; resultado distante do padrão visual de um FPS comercial como referência VALORANT. Não integrar V01/V02 como arte final; preservar só evidência de protótipo e arquitetura técnica. V03 deve abandonar falanges segmentadas/visualmente robóticas, usar malha de luvas/mãos contínua, proporção humana, materiais foscos, pose e framing originais convincentes. Revisão de Shard e Longform primeiro; nenhum teste técnico substitui aprovação de imagem e movimento. C0–C2 mantidos.
