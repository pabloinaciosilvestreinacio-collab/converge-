# Meridian — laboratório D08, 29/12/2026
Mapa original candidato de 50×40 m de extensão, 1176 m² de piso, 6 spawns provisórios, terminais A/B/C, planta irregular com galerias, pátios, salas e atalhos. Duas duplas de portas, uma aberta por dupla, quatro presets. Não é regra final de votação/equipes.

## Resultados
- Blender 4.3.2: fonte editável, 2384 objetos mesh agrupados em 41 malhas no GLB (284316 triângulos). Quatro portas exportadas em conjuntos separados.
- Raster de 25 cm, raio do jogador 0,35 m: 72/72 pares spawn-terminal; nenhum bloqueio. Rotas por portas abertas ~2,25–2,5 m, fechadas oferecem desvios ~37,75–70,75 m nesse ensaio. Isso comprova alteração de percurso, não equilíbrio.
- Godot 4.8 Compatibility: importação e 16/16 ensaios físicos com CharacterBody3D, quatro portas × quatro presets; portas abertas permitem passagem, fechadas bloqueiam. Teclas 1–4 emulando pré-rodada e reset de posição.
- ZIP editável entregue no chat ao usuário. Modelo isolado, não incorporado à produção, não é build de jogo; não há teste humano, benchmark no PC, multiplayer nem aceite artístico.

Próximo: regras de escolha e replicação C2; testar equilíbrio e tempo de percurso, desenvolver arte com variedade de fachadas, pátios, cobertura/altura, materiais, iluminação e sinalização. Não reintroduzir o layout Vértice reprovado. Preservar arquitetura variável e foco no loop.