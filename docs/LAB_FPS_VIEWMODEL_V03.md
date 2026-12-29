# Laboratório FPS Viewmodel V03 e V03.1 — 29/12/2026

**Estado:** candidato de arte isolado, não integração de produção. V01/V02 foram reprovadas por Pablo; V03.1 é o candidato técnico para revisão, não a aprovação artística. C0–C2 mantêm prioridade; não gastar quota de produção antecipando arte.

## Feedback de Pablo
Referência visual de VALORANT: mãos naturais e legíveis, dedos distinguíveis, contato convincente com o prop, ângulo da Shard que não pareça deitada, movimento natural, sem aspecto de massinha. Pediu revisão de diversos clipes de FPS e otimização máxima. Referência é parâmetro de qualidade, não autorização para copiar assets, personagens, marcas ou animações.

## Alterações verificadas
- V03: mão contínua em vez de várias esferas/pedaços. Três modelos originais (Compact, Longform, Shard), braços estilizados, acabamento fosco, Shard com silhueta inclinada. 35 ossos por modelo, seis clipes cada. 45/45 verificações headless e 6/6 testes de continuidade.
- V03.1: refinou volumes e materiais contínuos, reduziu triângulos (Compact 17.442 → 12.844; Longform 18.920 → 14.319; Shard 16.432 → 11.832). 12 clipes por modelo (36 no total), seis estados usados no laboratório e seis variantes para revisão no AnimationPlayer. 35 ossos, 1 malha por modelo; dedos com canais independentes.
- Câmera de mundo 72°, câmera visual independente com modos 65º e 58º, opção de balanço reduzido, suavização temporal. Visão em Meridian V3.
- Deduplicação de accessors/bufferViews idênticos: Compact 1.039.000 → 936.148 bytes; Longform 1.221.420 → 1.120.744; Shard 959.744 → 858.832. Dados referenciados verificados byte por byte. Sem alegação de ganho em FPS.
- Projeto Godot isolado V03.1, após deduplicação: 45/45 smoke, 6/6 continuidade da ilha palmar, 36 clipes com canais de dedo variando. Ver logs no pacote. A variante distribuída tem SHA-256 b03a4039a01e55f726406063fc679ec144a6d24a02c484c1862293fbdf2debd3. O pacote e a fonte Blender foram enviados ao usuário separadamente. Preview de 112 quadros originais a 24 fps, 640x360, silencioso, composto com renders de Meridian; não é capture do engine nem benchmark.

## Research aplicado
- Observados quadros sucessivos de GIFs da Riot (transição Reaver antiga, dois testes lado a lado Elderflame Frenzy e o teste Elderflame Judge). [Reaver](https://playvalorant.com/en-us/news/dev/true-to-form-the-story-of-reaver/) e [Elderflame](https://playvalorant.com/en-us/news/dev/breathing-life-into-elderflame/). Os autores descrevem iterar visual com clareza, interação legível e feedback de testes. O conceito rejeitado Reaver é um contraexemplo de excesso visual que esconde o estado da interface. Os quadros são referência de silhueta e timing; não replicar poses ou movimentos.
- [The craft and fantasy of weapon skins](https://playvalorant.com/en-gb/news/dev/the-craft-and-fantasy-of-valorant-weapon-skins/) e [Glitchpop](https://playvalorant.com/en-us/news/dev/future-vision-the-glitchpop-story/): linguagem estilizada coerente, não sacrificar legibilidade.
- Catálogo de 11 exemplos localizados para prosseguir (não assistidos integralmente): [reel de Sean McSheehan](https://www.artstation.com/artwork/zOA42q) (bloqueado por verificação no navegador); [apresentação de Brendan Russert](https://www.youtube.com/watch?v=TP1JiG0eftU); [Luke Evans: estudo FPS original](https://lukeevans.artstation.com/projects/oA63lL) (equip, idle, inspect, skill equip/idle/cast, demonstração UE4), [Stefan Jevremovic: Elderflame](https://stefanjevremovic.artstation.com/projects/PoeZRo), [Chris Stone: Singularity](https://chrisstone3d.artstation.com/projects/R3aeKy); [Valve CS2: notas de animação](https://www.counter-strike.net/newsentry/657081807721726196) para transições.
- Nenhuma animação comercial/asset protegido foi baixado ou copiado. Gestos originais exclusivamente cosméticos.

## Gate obrigatório
1. Inspecionar imagens e vídeos de cada modelo, em vários quadros, sequência de transições e interrupções rápidas. Centro livre e pose visual coerente; dedos não podem parecer tubos, luvas não podem parecer massinha ou flutuar.
2. Diferenciar movimento principal e aditivos discretos; variar ritmo e assentamento por item; nenhuma câmera tremendo por efeito visual. Nunca modificar gameplay ou timing de estados para maquiar um problema artístico.
3. Checar arte em 720p e 1080p, FOVs distintos, comparação V03/V03.1, teste de desconforto, clipes a 30/60 FPS reais. Medir FPS/p95 e memória do PC alvo quando houver execução gráfica disponível.
4. Não afirmar contato físico, ausência de interpenetração ou qualidade comercial a partir de teste de topologia. Os modelos ainda são simplificados e a avaliação visual do supervisor continua crítica. Apenas integrar em produção após C0–C2 com aprovação de Pablo e uma prova visual no motor.


## Revisão visual de Pablo — 29/12, 20h50
**V03.1 reprovada artisticamente.** Modelos, mãos, contato aparente e animações não atendem à referência visual. As 8 imagens enviadas mostram palma/dorso humanos, vista oblíqua e contato com objeto cotidiano, além de conceitos de luvas estilizadas e enquadramento FPS. Manter as versões anteriores somente como histórico técnico, não como candidato visual final. Reconstruir a base humana em malha contínua (palma/dorso e dedos proporcionais, polegar natural, articulações e punho contínuos), validar poses neutras e deformações em close, depois criar acabamento estilizado original CONVERGE. Não copiar modelos, personagens ou animações comerciais. Exigir evidência visual antes de promover candidato; C0–C2 permanecem prioritários.
