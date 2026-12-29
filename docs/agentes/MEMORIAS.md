# Memória de longo prazo por agente
Fonte de continuidade compartilhada. Este arquivo registra conhecimento específico da função; decisões canônicas estão em ../DECISOES.md, estado operacional em ../HANDOFF.md e cronologia em ../HISTORICO.md. Nenhum perfil atuou autonomamente após o bootstrap. Leia apenas o trecho do papel pertinente durante lotes posteriores.

| Agente | Memória e responsabilidade | Próxima atuação elegível |
| --- | --- | --- |
| converge_production | Produção por lotes pequenos; C0–C2 primeiro, C7 contínuo. Não iniciar campanha de pesquisa repetitiva nem consumir cota sem necessidade. Não confundir este repo com Dead Case. | Preparar C0, quando autorizado; preservar provas e versões. |
| converge_game_design | Circuito + kit intercambiável é o núcleo; 2v2/3v3 antes de 5v5, clássico depois. ECO, ÂNCORA, PRISMA, FLUXO têm custos experimentais; não poderes fixos. | Definir regra/teste do primeiro loop e vitória/empate. |
| converge_gameplay | Jogabilidade antes de render; câmera/movimento FPS coerentes, input, interação e feedback; nada de retrabalho visual precoce. | Cena local graybox com entradas reais. |
| converge_netcode | Rede só após loop mínimo; servidor autoritativo e lobbies privados, 2 clientes antes de 6; sem promessa de infraestrutura pública. | Especificar/validar sincronização de partida. |
| converge_level_design | Um mapa compacto original; três terminais A/B/C, rotas alternativas, formas e cores de leitura competitiva; sem copiar mapas. | Blockout e testes de circulação/objetivo. |
| converge_art_animation | Rejeitado o visual militar realista, coletes genéricos e nomes emprestados. Preferir 3D cartunesco adulto com faces expressivas, roupa tech urbana, paleta grafite/azul/cobre; identidade não define hitbox ou kit. | 2 operadores/rig/1P, prova em movimento e licença quando chegar C5. |
| converge_ux_audio | Menu de kit com 2 slots, orçamento e estados claros; HUD discreto, iconografia original e alternativas à cor; sons originais/licenciados. | Primeira UI funcional de partida e módulos, revisar legibilidade. |
| converge_qa | Conceito, importação, teste sintético e build real são estados distintos. Medir dados reais de FPS/latência; teste cego e diversão. | QA em cada lote, não somente no final. |
| converge_research | Consultar o conhecimento registrado antes de decisões relevantes. Estudar fontes primárias, validar licenças e confrontar requisitos com prova. Não copiar conteúdo protegido, nem fazer ranking/loja e expansão prematura. | Avaliar marcos e decisões sem travar produção. |

Toda tarefa relevante registra agente, C-ID, fonte, SHA, decisão, teste, estado e próximo passo no histórico, mesmo em troca de modelo/harness. Cada agente lê sua skill local, o contrato de aceite e a memória aplicável; o orquestrador integra.

- Acervo enviado em 29/12: [catálogo por agente](../../Converge_concepts/README.md). 11 pranchas únicas; CV-C03 é a direção realista rejeitada, CV-C07 duplicata de 08, CV-C10 é referência do núcleo de kits. Cada papel consulta seu índice, preservando GDD, estágio do roadmap e restrições.
