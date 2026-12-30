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
