# CONVERGE — LAB anatomia V04 (29/12, 20h58 Fortaleza)

V03.1 reprovada por Pablo: anatomia e animações ruins, dedos e contato não convincentes. O novo laboratório é isolado e não substitui C0–C2.

## Referência e abordagem
Oito imagens do usuário observadas, incluindo palma/dorso, vista oblíqua, mão com controle remoto, conceitos de luvas e composição FPS. Não redistribuir fotografias privadas. Base MakeHuman CC0, [licença oficial](https://github.com/makehumancommunity/makehuman/blob/master/LICENSE.md); arquivos oficiais em makehuman/data/3dobjs/base.obj e makehuman/data/rigs/default.mhskel/default_weights.mhw. Exporta somente arte derivada, não o software.
- Recorte mão direita/antebraço: 1729 vértices e 1718 faces, 3436 triângulos GLB, 22 ossos e pesos normalizados; nenhum vértice sem influência; 15 canais de rotação de dedos.
- Mão neutra e variante de luva original em grafite/azul/cobre com atlas; sem formas arredondadas soltas.
- Um gesto neutro original de 3s a 24 fps; Blender fonte e dois GLBs.
- Godot 4.8 headless importou ambos; 22 ossos e canal do dedo médio muda no clipe (2/2 verificações). Não é avaliação de performance nem de contato visual/colisão.
- Board real de quatro renders e MP4 72 frames entregues por anexo ao usuário, pacote CONVERGE_Hand_V04_Editable.zip (SHA256 f08c3f22cfca0d821b22328888a4895b9006f83297e44c147f5befceb26d13f6).
- **Não aprovado artisticamente; não integrar como final.** Luva necessita mais acabamento, pose de contato com objeto ainda não validada. Não alegar física, animação de gameplay ou mãos completas de primeira pessoa. Validar antes de prosseguir e manter C0–C2 como prioridade exclusiva da próxima janela Codex.

Feedback 20h58: Pablo respondeu “Uou me surpreendeu” ao board/vídeo. Primeira reação visual positiva à base; preservar V04 em vez de retornar aos modelos V03.1. Não tratar como aprovação final de luva/contato/animacões de equipamentos.

## V4.1 — contato visual com objeto cotidiano (21h04)
Pablo pediu prosseguir. Mantida a anatomia V04. Laboratório isolado de controle fictício não funcional: aproximação, fechamento dos cinco dedos, movimento conjunto e soltura. Fonte Blender e GLB com um único clipe combinado de ~4,17s (100 frames/24fps). Godot 4.8 headless: 22 ossos, 1 clipe, 19 trilhas importadas e mudança do dedo médio. Comparação de superfície subdividida à carcaça arredondada em 14 quadros: 0 vértices com penetração >1 mm, pior profundidade estimada 0,26 mm; não cobre botões, superfície contínua nem força/colisão física. Board e vídeo do render, pacote editável disponibilizados. NÃO é gameplay, física real ou aprovação final; C0–C2 prioritários e não integrar arte antecipadamente.

## V4.2 e V5 — 29/12, 21h20 Fortaleza

**Estado operacional:** Pablo determinou às 21h08 parar Codex; retomada automática desativada. Às 21h14 autorizou continuar apenas o laboratório manual, sem Codex. Não reativar produção sem autorização explícita. Os ensaios abaixo são isolados, não alteram fonte de produção nem substituem os marcos C0–C2.

- V4.2: 3 perfis de objetos neutros fictícios de larguras distintas, 3 clipes independentes (3,5 / 4 / 4,5 s). Importados no Godot 4.8, 22 ossos, 5 dígitos com alteração de pose por perfil; 288 quadros avaliados geometricamente contra carcaça arredondada, zero profundidade acima de 1 mm. Aproximação de superfície, não teste de força ou colisão dinâmica. Arquivos editáveis, board e vídeo entregues por anexo.
- Referências fornecidas pelo usuário: [TikTok compartilhado](https://vm.tiktok.com/ZSthRJWjD/) e cinco clipes enviados como arquivos. Avaliação visual: anatomia estilizada, antebraço contínuo, leitura de silhueta, composição em perspectiva, animação cosmética com transições e efeitos luminosos pontuais. Não copiar assets, identidade, modelos, mapas ou música. Não republicar os vídeos.
- V5: galeria original de teste, visual em primeira pessoa, luva grafite com detalhes azul elétrico/cobre, dedos expostos, manga contínua, animação de apresentação de dispositivo fictício com efeito visual de diagnóstico. Blender e GLB exportados; mini projeto Godot Compatibility abre em headless, Espaço repete clipe de 4s. Teste: 22 ossos, 5 dígitos animados, 24 tracks importadas, escala do FX variável. Captura e vídeo são renders Blender, não screenshots ou benchmark de Godot. Pacote CONVERGE_V05_Editable.zip entregue por anexo. Ainda não aprovado artisticamente nem integrado como gameplay.


## V6–V8 — 29/12, 21h38 Fortaleza

- V6: ensaio isolado de animação visual de equipamentos fictícios. V7: nova tentativa de arte procedural. Pablo reprovou os resultados por parecerem brinquedos; não integrar nem reciclar essas malhas como arte final.
- V8: mudança de abordagem para arte digital licenciada CC0 com texturas PBR. Bases da faca e do fuzil: [3DModelsCC0 melee](https://3dmodelscc0.itch.io/free-cc0-melee-weapons-pack), [3DModelsCC0 guns](https://3dmodelscc0.itch.io/free-cc0-guns-explosives-pack), conversões [melee GLB](https://github.com/BoQsc/cc0-melee-weapons-pack-glb) e [guns GLB](https://github.com/BoQsc/cc0-guns-explosives-pack-glb). Pistola clássica: [Service Pistol / Poly Haven](https://polyhaven.com/a/service_pistol), glTF e texturas consultados em [fps-mode-godot](https://github.com/michel-adelino/fps-mode-godot); [licença CC0](https://polyhaven.com/license).
- Renders reais Blender com materiais originais; pacote de três malhas estáticas GLB para uso visual em jogo, com documentação de origem e licença. Godot 4.8 Compatibility: 3/3 verificações de importação visual passaram; avisos de cache/log sem impacto no teste. Não foi teste de desempenho, gameplay ou pose das mãos. Pistol ainda é clássica; buscar estética moderna coerente com conceitos originais se o usuário desejar.
- Prancha V8 e três ZIPs entregues ao Pablo separadamente. Arte aguarda avaliação visual. Não alegar aprovação, integração, animações FPS ou física.
- A pausa Codex permanece inalterada. Laboratório manual exclusivamente; C0–C2 não substituídos. Nenhuma alteração implementada no jogo de produção.


## V9 — Linha Cobalto (29/12, 21h48 Fortaleza)
- Feedback de Pablo: aprovou a qualidade/proporção visual V8 como referência, mas pediu remodelagem procedural original e identidade CONVERGE tecnológica. Enviou referências de faca elegante prata/azul e silhuetas de FPS contemporâneo; não copiar modelos ou marcas.
- Laboratório manual V9: grafismos próprios gerados em código, desaturação e paleta grafite/cobalto/traço cobre, texturas de aparência baked para GLB, filetes decorativos 3D projetados na superfície visual. Malhas-base V8 preservadas; **não é remodelagem completa da silhueta**.
- Três GLBs estáticos exportados; Godot 4.8 Compatibility: 3/3 importações com geometria decorativa (7 MeshInstance3D por asset). Render Blender entregue; ZIP com GLBs, scripts e licenças entregues. Não houve teste de gameplay, animações dessas variantes, nem desempenho.
- Próxima avaliação artística: exterior mais autoral e moderno, não mero recolor; ver especialmente a pistola clássica. Ensaio extra de emblemas facetados permanece experimental, não integrado.
- Codex e retomada automática continuam pausados. Nenhum trabalho de produção alterado; manter C0–C2.


## V10 — Escultura visual (29/12, 21h56 Fortaleza)
Pablo explicitou que V9 parece PNG aplicado e requer redefinição real das formas, inspirada nas referências fornecidas. V10 trabalha exclusivamente como arte digital de videogame: deformação estética de malhas-base, substituição de regiões visuais antigas por volumes exteriores fictícios, perfil facetado, grão procedural e ornamentos discretos. Não são modelos funcionais nem projetos de fabricação.
- Faca: nova forma visual alongada do ornamento/cabo; pistola: novo volume superior visual menos clássico; fuzil: volume exterior mais contínuo e compactação estética. Várias iterações descartadas por acabamento excessivamente plano, elementos sobrepostos ou bordas irregulares.
- Prancha comparativa V8/V10 com render neutral clay sob câmera e enquadramento de estúdio equivalentes, normalização para exibição, e render dos materiais. Alteração é geométrica, não apenas recolor.
- Exportados três GLBs visuais estáticos e gerador artístico. Godot 4.8 Compatibility headless: importações 3/3, 6/8/8 malhas. Verificação exclusivamente visual/importação, não gameplay, contato das mãos, animação ou desempenho. ZIP e prancha enviados. Ainda requer aprovação artística; não integrar como final.
- Codex em pausa; sem alterações em produção ou retomada automática.

### V10.1 — revisão da direção visual

- Pablo aprovou a direção V10 e pediu cabo visualmente maior na faca e detalhes superiores nas duas armas fictícias. Foram acrescentados ornamentos escultóricos não funcionais; o restante da direção visual V10 foi preservado.
- Prancha renderizada e pacote de três GLBs estáticos entregues. Godot 4.8: importação visual 3/3 (6/11/11 malhas), sem testes de gameplay, animação ou integração.
- Aguarda revisão artística. Codex e produção permanecem pausados.

### V11 — novo estudo de silhuetas

- Referências fornecidas por Pablo: faca Luxe e arte da Vandal de Valorant; preferência por pistola de perfil retangular. V11 é uma interpretação visual original em sólidos fechados, sem engenharia de armamento ou partes funcionais.
- Arte estática com ornamentação vítrea; três GLBs importados no Godot 4.8 (20/11/13 malhas). Prancha e pacote entregues. Trata-se de blockout visual, não aprovação artística ou implementação final.
- Produção e Codex continuam pausados; V10.1 preservada.

### V12 — retomada das silhuetas de videogame

- Pablo rejeitou a V11 por aparência de brinquedo; não integrar. V12 recupera a lâmina visual V10.1 com hilt ornamental revisto e substitui as duas silhuetas anteriores por malhas estáticas de game art do pacote Ultimate Guns de Quaternius, CC0 conforme manifesto/licença do FPS Mode. Acabamento grafite e microtextura exclusivamente estética.
- Godot 4.8 importou os três GLBs (16/1/1 malhas). Comparativo e ZIP entregues. Escala de galeria; sem animação, integração, modelo funcional ou aprovação final. V8 e V10.1 preservadas.
- Codex e produção em pausa.
