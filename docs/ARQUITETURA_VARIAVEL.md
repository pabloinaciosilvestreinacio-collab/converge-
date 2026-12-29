# D08 — Arquitetura variável
Aprovado em conceito por Pablo em 29/12/2026. Referência visual: plantas de FPS táticos com perímetros irregulares, salas conectadas, pátios, curvas, atalhos e marcos visuais; criar original, nunca copiar layout. Vértice V02 rejeitado como simples demais.

## Contrato
- Alterar conexões físicas antes de cada rodada, com escolha de equipes; definir regras de votação/empate por teste. Travar preset na rodada. Não mexer no mapa durante o combate nesta hipótese inicial.
- Toda configuração mantém os objetivos alcançáveis pelos dois lados, rotas de volta e ausência de aprisionamento; não significa equilíbrio competitivo comprovado.
- Sinalização de passagem aberta/fechada legível sem depender somente da cor, colisão coerente com visual, estado replicado no servidor, reset determinístico.
- Primeira hipótese: duas duplas de portas, uma de cada dupla aberta, quatro presets, nomes neutros, sem cópia de outros jogos. Testar no laboratório antes de integrar ao loop Circuito.
- Aceite: teste automático de conectividade e colisões em cada estado, playtest cego por ambos lados, diferença real de percurso, sem softlocks, benchmark no PC alvo. Separar evidências técnicas de aceite artístico.

D09: Meridian clássico deve ter A e B, sem terceiro bombsite. Meio é área de circulação. Manter as quatro configurações de conexões; não copiar layout de referência. Alargar o espaço para movimentação de 2v2 até 5v5. Aceite competitivo por playtest, não só conectividade.
