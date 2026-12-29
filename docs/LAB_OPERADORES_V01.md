# Laboratório de operadores — CONVERGE V01

**Estado:** laboratório isolado, IMPLEMENTADO-SEM-ACEITE artístico. Não integrar automaticamente.

## Brief e evidências
- Pedido: depois de Meridian V3, iniciar personagens. Direção em DIRECAO_DE_ARTE.md e CV-C02, CV-C06, CV-C10; CV-C03 reprovado.
- Operador 01 grafite/azul, casaco assimétrico, cabelo curto esculpido. Operador 02 grafite/cobre, capuz, mangas enroladas, cabelo preso. Sem nomes derivados de outros jogos, sem papéis fixos. Módulos visuais substituíveis, dois slots; não implementam habilidades.
- Blender 4.3.2, fonte editável e dois GLBs de exportação. 49.160 / 53.520 triângulos, um mesh skinned e 16 superfícies de material por operador. Esqueleto de 15 ossos com hierarquia comum e pesos preliminares.
- Godot 4.8 headless Compatibility: importou os dois GLBs; 15 ossos e uma malha por personagem; rotação de upper_arm.L alterada por script. AABB altura 1,736 / 1,739 m (inclui cabelo), centro horizontal próximo de zero. Não é teste visual de deformação nem prova de frame rate.
- Pacote editável e render real do Blender entregues a Pablo em 29/12. Geometria procedural original, sem ativos externos. Referências de estudo futuras: Blender Studio [Rain](https://studio.blender.org/characters/rain/v3/) e [Snow](https://studio.blender.org/characters/snow/v3/), CC-BY nas páginas oficiais; não incorporados. Se forem usados, verificar edição e atribuição, não copiar o aspecto final.

## Gate artístico pendente
A V01 ainda parece boneco nas faces, cabelo e roupa, não é qualidade comparável ao alvo. Refinar anatomia, escultura, olhos, cabelo, design de roupa, silhueta e materiais; testar vista de jogo, braços 1P, animações e transições. Deixar C0–C2 como prioridades de produção após quota; C5 espera aprovação artística. Sem gameplay, animações definitivas, LOD ou benchmark entregues.
