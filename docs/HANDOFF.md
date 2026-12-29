# Handoff — CONVERGE
Estado inicial: fundação documental, sem jogo, código, mapa jogável, build ou animação integrada. Conceitos visuais externos são referências, não assets aprovados definitivamente. Repositório dedicado e sem dependência de Dead Case. Próxima tarefa elegível C0: iniciar Godot 4 em branch de produção, input/câmera FPS, arena cinza e teste real; só após autorização de início de produção. Não fazer campanha, loja, ranking, expansão de modos ou importar arte em massa.

Registro por lote: `C-ID | decisão | HEAD | alteração | teste e evidência | estado | próximo passo | bloqueio`. Atualizar ao retomar/encerrar; não reescrever GDD por conveniência.

Histórico e memória obrigatória para continuidade: [histórico do produto](HISTORICO.md), [memórias por agente](agentes/MEMORIAS.md), [histórico da equipe](agentes/HISTORICO.md). Não repetir pesquisa já consolidada.

29/12, 15h09: [catálogo e distribuição por agentes](../Converge_concepts/README.md) incorporados à leitura obrigatória. 12 JPGs inspecionados, 11 únicos, 1 referência reprovada; sem implementação. C0 continua aguardando autorização. Na primeira produção, consultar referências do lote, usar CV-C IDs e comprovar aplicação; sem alterar o núcleo ou adiantar arte.

29/12, 19h18: orquestração econômica preparada: [supervisor e receitas dos oito especialistas](agentes/ORQUESTRACAO_SUPERVISIONADA.md), [estado HOLD](agentes/STATUS_TRABALHADORES.md). Sem trabalho de produção; preflight futuro somente após autorização e disponibilidade de quota.

29/12, 19h39: Pablo autoriza início de CONVERGE na próxima liberação do Codex; DEAD CASE pausado. Vértice V02 foi rejeitado por simplicidade visual/topológica. D08 passa a ser requisito de Arquitetura do jogo. Meridian está em construção isolada, ainda não aprovado; manter C0–C2 prioritários e consumir o mínimo de quota. [Contrato D08](ARQUITETURA_VARIAVEL.md).

29/12, 19h42: Meridian D08: [laboratório e resultados](LAB_MERIDIAN_D08.md). Modelo editável e visualizador Godot isolado entregues a Pablo; 72/72 caminhos raster, 16/16 colisões/travessias no Godot. Não aprovado como mapa final nem integrado. C0–C2 permanecem prioritários; usar como candidato e não reinterpretar D08.

29/12, 19h49: Pablo solicitou **somente dois bombsites A/B** no Meridian, mais espaço entre corredores e pesquisa de mapas competitivos; próxima frente depois dessa revisão = personagem estilizado original. Ver [pesquisa aplicada](PESQUISA_MAPAS_D09.md). Não usar Meridian antigo com três objetivos para o mapa clássico. Circuito segue documentado como modo experimental independente, não confirmar formato final sem teste.

29/12, 19h55: Pablo gostou da revisão Meridian V3 (A/B, corredores ampliados) e autorizou laboratório de personagens. Aceite visual da direção do mapa não comprova balanceamento nem integração; manter validação real pendente.

29/12, 20h01: [Laboratório de operadores V01](LAB_OPERADORES_V01.md). Dois modelos originais editáveis foram entregues, GLBs importaram com 15 ossos e uma malha cada; arte **rascunho, não aprovada**. Não importar como personagens definitivos nem adiantar C5 sobre C0–C2. Próxima revisão deve melhorar escultura facial, cabelo, roupa e diferenciação de silhueta; validar deformação em animações e modo FPS. Pacote entregue separadamente a Pablo.

29/12, 20h02: Pablo comentou que os operadores parecem massinha; registrar rejeição artística da V01, preservar somente laboratório técnico. 20h03: autorizou passar aos equipamentos visuais fictícios. [Laboratório de equipamentos V01](LAB_EQUIPAMENTOS_V01.md): três modelos decorativos originais importados no Godot; conceito CV-C05 como referência artística, sem partes ou engenharia funcionais. Não integrar como arte definitiva antes de revisão; C0–C2 continuam a prioridade de produção.

29/12, 20h12: Pablo rejeitou explicitamente a aparência de massinha tanto nos personagens quanto nos equipamentos. Pediu silhuetas humanas angulares estilizadas e equipamentos visuais fictícios longos/finos/quadrados, sem exagero de detalhes para a fase de teste. [Revisão V02](LAB_ARTE_V02.md) substitui V01 como candidato de laboratório: dois operadores e três props 3/3 importados, renders e arquivos editáveis entregues. Aceite artístico pendente; C0–C2 continuam prioritários. Não usar os V01 rejeitados.

29/12, 20h22: [Laboratório FPS Viewmodel V01](LAB_FPS_VIEWMODEL_V01.md) atende solicitação de pesquisa de câmera FPS e animações em primeira pessoa. Três viewmodels com braços/luvas, 18 clipes visuais, câmera independente, Meridian V3, 34/34 testes headless no projeto isolado. Preview e pacotes editáveis entregues. Não é integração/main build; não é rig anatômico final. Prioridades C0–C2 e economia de quota mantidas. Reutilizar o resultado onde pertinente em C0/C1; C5 arte só após base validada.

29/12, 20h32: Pablo reprovou rig/contato V01 (dedos invisíveis e Shard parecendo flutuar), forneceu referência FPS de VALORANT. [Laboratório Viewmodel V02](LAB_FPS_VIEWMODEL_V02.md) substitui V01 como candidato: 35 ossos por modelo, anatomia segmentada, 18 clipes, articulação independente de dedo verificada, 42/42 testes headless. Closups, vídeo e projetos editáveis entregues. Gate obrigatório: contato convincente em cada pose/transição, dedos e material humano, framing de referência, sem copiar; não declarar física ou qualidade final ainda. C0–C2 mantidos.

29/12, 20h35: Pablo REPROVOU a V02 artisticamente. A Shard continua parecendo deitada e o contato de mãos ainda não convence; resultado distante do padrão visual de um FPS comercial como referência VALORANT. Não integrar V01/V02 como arte final; preservar só evidência de protótipo e arquitetura técnica. V03 deve abandonar falanges segmentadas/visualmente robóticas, usar malha de luvas/mãos contínua, proporção humana, materiais foscos, pose e framing originais convincentes. Revisão de Shard e Longform primeiro; nenhum teste técnico substitui aprovação de imagem e movimento. C0–C2 mantidos.
