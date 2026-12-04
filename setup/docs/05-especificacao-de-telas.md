# Folha — especificação de telas do MVP

Este documento organiza as telas do MVP para revisão de produto e visual. Ele deriva dos requisitos em `01` a `04` e das referências em `setup/references/`. Requisitos existentes continuam sendo a fonte de comportamento; uma referência visual ou proposta abaixo não altera requisito nem resolve questão pendente.

## Como ler esta especificação

- **Confirmado:** comportamento ou estrutura já aprovada nos documentos de requisitos, com os IDs correspondentes.
- **Proposta visual:** direção observada nas referências ou organização sugerida para revisão. Não é requisito aprovado.
- **Em aberto:** questão de produto existente ou detalhe ainda não especificado. Não inferir uma resposta a partir da referência.
- **Referências:** [fluxo desktop](../references/fluxo-principal-desktop.png) e [fluxo mobile](../references/fluxo-principal-mobile.png). A primeira imagem anexada nesta solicitação é a desktop; a segunda é a mobile. São imagens distintas.

## 1. Editor desktop

**Objetivo**  
Abrir uma folha em branco no primeiro acesso ou continuar uma folha existente, com a área de desenho como foco e acesso rápido às ferramentas.

**Conteúdo e hierarquia visual**

1. Canvas infinito, branco e sem grade, ocupando a maior área disponível.
2. Barra de ferramentas lateral esquerda: seleção, caneta, texto, borracha, balde e formas (linha, seta, retângulo e círculo), com ícone e nome.
3. Painel lateral direito com cor e propriedades da ferramenta ativa.
4. Desfazer/refazer sempre visíveis junto dos controles fixos inferiores.
5. Estado de salvamento e acesso à biblioteca/conta conforme a sessão. A ação Salvar segue RF-28: autenticado online não vê botão manual; visitante online e qualquer pessoa offline veem Salvar.
6. Comando para enquadrar o desenho; zoom e demais controles fixos dependem de OQ-05.

**Ações disponíveis**  
Desenhar, escrever, apagar, preencher formas fechadas, selecionar, mover, duplicar, excluir e redimensionar elementos; recolher/reabrir barras; desfazer/refazer; pan e zoom; enquadrar desenho; salvar quando previsto para o estado da pessoa e conexão; acessar biblioteca quando autenticado; exportar PNG.

**Estados importantes**  
Primeiro acesso sem conta abre folha vazia pronta para edição (RF-01, FL-01). Visitante recorrente retoma sua folha local única. Conta autenticada retoma a folha em edição, se houver; sem folha para retomar, abre biblioteca (RF-06). Considerar canvas vazio/com conteúdo, ferramenta ativa, seleção simples/grupo, barras abertas/recolhidas, online/offline, salvo neste dispositivo, aguardando conexão e sincronizado (RF-21–29). Erro de gravação, de carregamento ou de exportação não tem apresentação definida nos requisitos; não representar uma solução específica como confirmada.

**Comportamento desktop**  
Botão esquerdo aplica a ferramenta/seleção; Espaço + arrastar ou botão do meio move o canvas; rodinha ajusta zoom; Ctrl+Z desfaz e Ctrl+Shift+Z refaz (RF-13, RF-22). Ao abrir uma folha salva, enquadrar todo o conteúdo. Pan/zoom não entram no histórico; ao fechar e reabrir, o histórico começa vazio (RF-22, OQ-02).

**Entrada e saída**  
Entrada pelo primeiro acesso, retorno de visitante, retomada após autenticação ou abertura de cartão na biblioteca. Saída para biblioteca, configurações/conta, autenticação/transferência, exportação ou tentativa de deixar a página. Ao sair com alterações não sincronizadas, mostrar o diálogo descrito adiante (RF-31).

**Referência visual**  
Desktop: a barra esquerda, canvas central, undo/redo e enquadramento no topo da janela são sugestões visuais da [referência desktop](../references/fluxo-principal-desktop.png). Ela não mostra o painel direito de propriedades exigido por RF-23/24. O topo e a barra de zoom não definem a posição dos controles fixos.

**Decisões**  
Confirmado: canvas infinito branco/sem grade; início sem cadastro; ferramentas e painéis laterais sem cobrir o centro; desfazer/refazer inferior no desktop; atalhos de mouse/teclado; enquadramento ao abrir desenho salvo; estados de salvamento. Proposta visual: janela desktop com barra de ferramenta estreita à esquerda e comandos compactos em uma faixa superior. Em aberto: composição dos controles fixos (OQ-05), valores das ferramentas (OQ-06), restauração de posição/zoom na retomada (OQ-02) e critérios de tela/acessibilidade/desempenho (OQ-08).

## 2. Editor mobile

**Objetivo**  
Permitir escrever e desenhar confortavelmente com toque, mantendo o canvas prioritário e os comandos essenciais alcançáveis.

**Conteúdo e hierarquia visual**  
Canvas infinito como área predominante; seletor de ferramentas e propriedades organizados para não cobrir desnecessariamente seu centro; botão fixo com ícone e rótulo para recolher/reabrir barras; desfazer/refazer no topo; indicador de salvamento e ações conforme estado. A barra de ferramentas deve identificar opções por ícone e nome. A composição responsiva além dos elementos definidos continua sujeita a OQ-05.

**Ações disponíveis**  
As mesmas capacidades do editor desktop. Um dedo aplica a ferramenta ativa; dois dedos movem e aproximam/afastam o canvas por pinça. Seleção, edição de texto por dois toques e opções contextuais por pressionamento prolongado seguem RF-12, RF-16 e RF-20/21.

**Estados importantes**  
Os mesmos estados de conta, folha, ferramenta, seleção e sincronização listados para desktop. Controles devem continuar legíveis e utilizáveis em tela pequena (RNF-01/02/08). Não há dimensão mínima de tela nem metas mensuráveis aprovadas (OQ-08). Erros de carregamento/salvamento e sua recuperação visual ainda não estão definidos.

**Comportamento mobile**  
Desfazer/refazer fica compacto e legível no topo, sempre acessível (RF-22/25). Gestos de um e dois dedos têm os comportamentos definidos em RF-12. Não assumir que todo o arranjo desktop é apenas reduzido; a disposição exata das ferramentas/propriedades no celular não está fixada além das estruturas e regras confirmadas.

**Entrada e saída**  
Igual ao editor desktop, com navegação por toque. Recolher as barras não pode eliminar o acesso: o botão fixo e evidente precisa reabri-las (RF-23/24).

**Referência visual**  
Mobile: a [referência mobile](../references/fluxo-principal-mobile.png) mostra uma moldura de telefone, ferramenta à esquerda, desfazer/refazer no topo, zoom junto à borda inferior e navegação por ícones. São referências visuais; a faixa de zoom inferior e o ícone de menu não foram definidos como controles fixos aprovados.

**Decisões**  
Confirmado: interação por toque e pinça; undo/redo no topo; botão fixo para reabrir barras; centro do canvas livre. Proposta visual: ferramentas numa faixa vertical e undo/redo no cabeçalho compacto. Em aberto: arranjo dos demais controles fixos (OQ-05), valores visuais (OQ-06), tamanhos mínimos e acessibilidade (OQ-08), restauração de posição/zoom (OQ-02).

## 3. Biblioteca desktop

**Objetivo**  
Encontrar, abrir, criar, renomear e excluir folhas da conta.

**Conteúdo e hierarquia visual**  
Título da biblioteca; cartões com nome e prévia; ação para criar folha; acesso à conta e configurações; estados de disponibilidade/sincronização quando relevantes. Cartões aumentam em número de colunas conforme o espaço (RF-05). Não presumir ordenação, busca, filtros ou metadados adicionais: não estão definidos.

**Ações disponíveis**  
Abrir folha; criar folha; renomear; solicitar exclusão; ir a configurações; sair da conta. Ao abrir, enquadrar todo o conteúdo no canvas (RF-06/08).

**Estados importantes**  
Biblioteca vazia; carregando; com folhas disponíveis; offline mostrando folhas da conta que já estão neste dispositivo; folhas com sincronização pendente. Apresentação específica de falha de carregamento/sincronização permanece não especificada.

**Comportamento desktop**  
Mais colunas conforme o espaço. O tamanho e proporção dos cartões desktop não estão definidos.

**Entrada e saída**  
Entrada após autenticação sem folha em edição para retomar ou pela navegação do editor. Saída ao abrir uma folha, criar outra, abrir configurações ou iniciar ações de conta.

**Referência visual**  
A [referência desktop](../references/fluxo-principal-desktop.png) sugere navegação lateral, cartões em três colunas e botão “Nova folha”. A quantidade de colunas e o menu lateral são sugestões, não decisões confirmadas.

**Decisões**  
Confirmado: cartão com nome/prévia, responsividade por espaço e ações de renomear/excluir. Proposta visual: sidebar permanente e CTA “Nova folha”. Em aberto: detalhes de proporção/ordenação e estados de erro não foram definidos; a OQ-13 é específica à proporção dos cartões móveis.

## 4. Biblioteca mobile

**Objetivo**  
Permitir encontrar e escolher folhas autenticadas em uma tela pequena, sem confundir a grade da biblioteca com a folha de desenho.

**Conteúdo e hierarquia visual**  
Cartões com nome e prévia, ação de criar folha e acesso a conta/configurações. A biblioteca usa grade 3×2 no celular (RF-05). Essa grade não é aplicada ao canvas.

**Ações disponíveis**  
Abrir, criar, renomear ou excluir folha; navegar para configurações/conta. Ações devem ser utilizáveis por toque.

**Estados importantes**  
Vazia, com folhas, offline com folhas disponíveis localmente, sincronização pendente e carregamento. Tratamento visual de erro não está especificado.

**Comportamento mobile**  
Manter a grade 3×2 definida, sem inferir se significa três colunas por duas linhas ou outra interpretação, nem escolher proporção/tamanho do cartão enquanto OQ-13 estiver aberta. Os controles de conta e navegação devem caber na tela, mas sua composição não está definida.

**Entrada e saída**  
Entrada após login quando não há folha em edição para retomar ou pela navegação do editor. Saída ao tocar num cartão, criar folha ou navegar às configurações.

**Referência visual**  
A [referência mobile](../references/fluxo-principal-mobile.png) mostra cartões em arranjo 2×2 e navegação inferior. Ambos são sugestões visuais e o arranjo de cartões diverge da grade 3×2 confirmada.

**Decisões**  
Confirmado: grade 3×2 e cartões com nome/prévia. Proposta visual: navegação inferior e cartões com desenho ilustrativo. Em aberto: proporção dos cartões (OQ-13), composição dos controles de navegação e significado geométrico preciso de “3×2” caso a implementação necessite distinguir linhas de colunas.

## 5. Autenticação

**Objetivo**  
Permitir entrar numa conta existente ou criar conta via Google ou GitHub.

**Conteúdo e hierarquia visual**  
Contexto curto da ação que exige conta e opções “Continuar com Google” e “Continuar com GitHub”. Não incluir cadastro Folha por e-mail/senha (RF-04). Texto/forma final do retorno e cancelamento não estão definidos.

**Ações disponíveis**  
Iniciar autenticação em um dos provedores ou cancelar/voltar ao contexto quando esse controle fizer parte do fluxo. O resultado de cancelar a autenticação ao transferir a folha local continua em aberto.

**Estados importantes**  
Inicial; provedor em andamento; retorno autenticado; erro do provedor. Os requisitos não especificam cópia, recuperação ou tratamento visual de falha de autenticação. Em offline, não se pode presumir que o fluxo remoto esteja disponível.

**Desktop/mobile**  
Mesmos provedores e comportamento; a composição deve caber em modal ou tela adaptada. Nenhum formato específico está aprovado.

**Entrada e saída**  
Visitante escolhe Salvar online ou login solicitado ao reconectar; retorna ao fluxo de transferência ou à experiência sem conta. O cancelamento da autenticação durante transferência tem resultado pendente (OQ-11).

**Referências**  
Ambas mostram uma caixa de autenticação com Google/GitHub e “Continuar sem conta”. A caixa e a ordem dos provedores são sugestões. “Continuar sem conta” não resolve o resultado do cancelamento definido como OQ-11.

**Decisões**  
Confirmado: Google/GitHub, sem senha própria; conta existente ou nova. Em aberto: OQ-11 e, em nível mais amplo, recuperação/privacidade da conta (OQ-09).

## 6. Transferir folha local para a conta: nome e confirmação

**Objetivo**  
Adicionar a folha do visitante à conta como uma nova folha, preservando as folhas que já existem.

**Conteúdo e hierarquia visual**  
Após autenticação concluída, pedir nome para a nova folha. Exibir ação de confirmar e cancelar. Indicar o progresso e só declarar sucesso após confirmação do salvamento remoto.

**Ações disponíveis**  
Confirmar nome; cancelar nomeação e retornar mantendo a folha local disponível. Não substituir nem mesclar com outras folhas (RF-03).

**Estados importantes**  
Nomeação; salvamento em andamento; sucesso confirmado; falha de salvamento; cancelamento da nomeação. A folha local permanece disponível quando a pessoa cancela a nomeação. Apresentação e recuperação de erro no salvamento não estão detalhadas.

**Desktop/mobile**  
Campo e ações por teclado/mouse ou teclado/toque; ordem visual responsiva não definida.

**Entrada e saída**  
Entrada após autenticação iniciada pelo Salvar do visitante online. Sucesso segue para biblioteca ou confirmação equivalente; destino da cópia local pós-sucesso está pendente (OQ-11). Cancelar nome retorna ao editor com a folha local disponível.

**Referências**  
As referências mostram autenticação, mas não mostram a etapa obrigatória de nomeação nem o resultado persistido. Não usar o atalho visual como especificação completa.

**Decisões**  
Confirmado: criar nova folha com nome, conservar as existentes e só concluir após confirmação; cancelamento da nomeação preserva a cópia local. Em aberto: destino da cópia local após sucesso e cancelamento de autenticação (OQ-11).

## 7. Configurações de tema e conta

**Objetivo**  
Permitir que pessoas autenticadas definam tema e acessem ações da conta.

**Conteúdo e hierarquia visual**  
Tema claro/escuro; ações relacionadas à conta, incluindo solicitar exclusão da conta. Detalhes de perfil, privacidade e demais preferências não estão definidos. Visitantes permanecem no tema claro.

**Ações disponíveis**  
Escolher tema; navegar à confirmação de exclusão de conta; voltar ao editor/biblioteca.

**Estados importantes**  
Tema claro/escuro aplicado; preferência sincronizada ou indisponível offline. A preferência pertence à conta e cada dispositivo mantém uma cópia local para uso offline (RF-11). Falha de sincronização da preferência não tem apresentação especificada.

**Desktop/mobile**  
Mesmas opções. A hierarquia visual pode se adaptar ao espaço; composição e navegação exatas não foram definidas.

**Entrada e saída**  
Entrada por conta/configurações na biblioteca ou editor. Saída ao retornar, alterar tema ou iniciar exclusão.

**Referências**  
A [referência mobile](../references/fluxo-principal-mobile.png) mostra uma tela “Configurações” com Tema, Conta, Sobre e Ajuda. Tema e conta são compatíveis em direção; a lista e os itens “Sobre/Ajuda” são sugestões sem requisito correspondente.

**Decisões**  
Confirmado: tema claro/escuro só autenticado, sincronizado entre dispositivos e disponível localmente offline. Proposta visual: linhas de configuração simples. Em aberto: OQ-09 sobre privacidade, visibilidade, recuperação, tratamento/segurança de dados e política de expurgo.

## 8. Confirmação para começar outra folha como visitante

**Objetivo**  
Explicar o limite de uma única folha local e evitar apagar conteúdo por engano.

**Conteúdo e hierarquia visual**  
Aviso de que confirmar apagará a folha local atual e abrirá uma folha em branco; oferecer cancelar e alternativa de entrar numa conta.

**Ações disponíveis**  
Cancelar ou confirmar o descarte. Confirmar apaga o conteúdo local atual e começa nova folha (RF-02).

**Estados importantes**  
Diálogo aberto; cancelado sem alteração; confirmado e nova folha iniciada. Não se deve oferecer múltiplas folhas locais a visitante.

**Desktop/mobile**  
Confirmação explícita em ambos; interação por clique/teclado ou toque. Forma modal específica é proposta.

**Entrada e saída**  
Entrada quando visitante tenta começar outra folha; saída por cancelamento ao editor ou confirmação para folha em branco.

**Referências**  
Não aparece nas imagens.

**Decisões**  
Confirmado: confirmação obrigatória e exclusão da folha local atual ao confirmar. Nenhuma pendência altera isso.

## 9. Confirmação para excluir folha da conta

**Objetivo**  
Evitar exclusão acidental e deixar explícito que não há lixeira.

**Conteúdo e hierarquia visual**  
Nome da folha e aviso de exclusão permanente; ações cancelar e excluir.

**Ações disponíveis**  
Cancelar preserva folha; confirmar exclui permanentemente, remove cópia local no dispositivo atual e impede cópias antigas de outros dispositivos de sincronizarem de volta (RF-07).

**Estados importantes**  
Confirmação; cancelada; exclusão em andamento; concluída. Falha e recuperação visual não estão especificadas, embora a confirmação não possa ser apresentada como sucesso antes do resultado.

**Desktop/mobile**  
Confirmação explícita; mouse/teclado ou toque. Não há forma visual obrigatória.

**Entrada e saída**  
Entrada pelo menu/ação do cartão na biblioteca; saída para biblioteca sem mudança ou com folha excluída.

**Referências**  
As imagens citam confirmação de ações/exclusão de forma genérica, sem mostrar este diálogo.

**Decisões**  
Confirmado: exclusão permanente, sem lixeira, confirmação e proteção contra ressurreição por sincronização antiga. Política de expurgo do marcador/backups permanece em OQ-09.

## 10. Confirmação para excluir conta

**Objetivo**  
Confirmar explicitamente a exclusão da conta e de todas as folhas associadas.

**Conteúdo e hierarquia visual**  
Aviso inequívoco do escopo da exclusão; ações cancelar e confirmar.

**Ações disponíveis**  
Cancelar ou confirmar a exclusão da conta e de todas as folhas (RF-34).

**Estados importantes**  
Confirmação, cancelada, exclusão em andamento e conclusão. Falha não pode ser mostrada como sucesso; apresentação de erro não está especificada. Cópias locais antigas não podem voltar a ser enviadas após a exclusão.

**Desktop/mobile**  
Confirmação explícita em ambos, acessível por clique/teclado ou toque.

**Entrada e saída**  
Entrada por configurações/conta; saída por cancelamento à tela anterior ou conclusão com encerramento da conta.

**Referências**  
Não há tela de exclusão de conta nas imagens.

**Decisões**  
Confirmado: confirmação explícita e exclusão de conta e folhas. OQ-09 mantém pendentes políticas de dados e expurgo; não reabre o comportamento confirmado.

## 11. Estado de salvamento e sincronização

**Objetivo**  
Deixar claro onde o conteúdo está guardado e se chegou à conta.

**Conteúdo e hierarquia visual**  
Indicador com estados compreensíveis: “Salvo neste dispositivo”, “Aguardando conexão” e “Sincronizado”; indicação de offline quando aplicável (RF-29, RNF-05). A posição fixa do indicador não foi decidida.

**Ações disponíveis**  
Autenticado online: edição salva automaticamente e sem botão manual. Offline: Salvar visível para todos e guarda progresso no dispositivo. Visitante online: Salvar abre autenticação para transferir a folha. Ao reconectar visitante que salvou localmente, solicitar login; pode continuar sem entrar e a folha permanece local (RF-26–29).

**Estados importantes**  
Salvo localmente; aguardando conexão; sincronizado; offline; sincronização pendente. Erros de sincronização e respectivas ações de recuperação são estados relevantes para desenhar, mas não têm comportamento visual aprovado.

**Desktop/mobile**  
Estado compreensível nos dois formatos. Localização e densidade visual são propostas pendentes de OQ-05.

**Entrada e saída**  
Presente no editor e, quando necessário, associado à folha na biblioteca. Reconexão inicia sincronização autenticada automática ou solicitação de login para visitante.

**Referências**  
A [referência desktop](../references/fluxo-principal-desktop.png) e a [mobile](../references/fluxo-principal-mobile.png) mostram etapas de salvar, mas não os estados local/pendente/sincronizado.

**Decisões**  
Confirmado: regras de visibilidade do botão Salvar por autenticação/conexão e estados de salvamento. Em aberto: composição/posição dos controles fixos (OQ-05) e estados de erro detalhados.

## 12. Aviso ao sair com alterações pendentes

**Objetivo**  
Avisar que as alterações ainda não sincronizadas não serão enviadas depois se a pessoa decidir sair.

**Conteúdo e hierarquia visual**  
Aviso explícito de pendência; duas ações claras: continuar na página e sair mesmo assim.

**Ações disponíveis**  
Continuar mantém a pessoa no editor; sair cancela aquelas alterações pendentes na fila e deixa a página, conforme RF-31/RNF-10.

**Estados importantes**  
Aberto, continuar, confirmar saída. Para visitante, sair não cria sincronização nem remove a regra de persistência local RF-01.

**Desktop/mobile**  
Mesmo conteúdo e escolha; adaptado a mouse/teclado e toque. Tratamento visual para diferentes tipos de navegação de saída não está especificado.

**Entrada e saída**  
Entrada ao tentar sair enquanto há alterações pendentes; saída ao editor ou ao destino de navegação após confirmação.

**Referências**  
A [referência mobile](../references/fluxo-principal-mobile.png) mostra diálogo “Sair da página?” com continuar e sair mesmo assim. É uma referência compatível, não uma definição de texto ou aparência.

**Decisões**  
Confirmado: aviso, duas opções e cancelamento de envio se sair. Nenhuma proposta deve retirar uma das opções.

## 13. Aviso e escolha de versões em conflito

**Objetivo**  
Permitir que a pessoa avalie duas versões concorrentes de uma folha alterada offline em dispositivos diferentes e escolha qual manter.

**Conteúdo e hierarquia visual**  
Aviso de conflito, identificação das duas versões e acesso para abrir cada uma. O modo de comparar diferenças não está definido; não presumir mesclagem.

**Ações disponíveis**  
Abrir cada versão; confirmar qual manter. A versão não escolhida só pode ser descartada após confirmação.

**Estados importantes**  
Conflito detectado; ambas preservadas; revisão de uma versão; escolha confirmada; resolução concluída. Falha ao carregar uma versão e sua apresentação não estão especificadas.

**Desktop/mobile**  
Precisa permitir revisão e escolha em ambos; organização lado a lado no desktop ou sequencial no celular é apenas proposta e não foi aprovada.

**Entrada e saída**  
Entrada após detecção do conflito durante sincronização; saída após escolha explícita para a versão mantida. Até a decisão, ambas continuam disponíveis.

**Referências**  
Não aparece nas imagens.

**Decisões**  
Confirmado: preservar versões, avisar, escolha explícita e ausência de mesclagem automática (RF-30, FL-07). Em aberto: forma de comparar/apresentar as versões, sem alterar as regras confirmadas.

## 14. Recorte e exportação PNG

**Objetivo**  
Escolher a área do desenho e exportá-la como PNG.

**Conteúdo e hierarquia visual**  
Área de desenho com moldura retangular livre de recorte; opção de fundo branco ou transparente; ações cancelar e Exportar. Não incluir prévia de confirmação depois de exportar.

**Ações disponíveis**  
Mover/redimensionar recorte e escolher fundo; confirmar Exportar baixa diretamente o arquivo (RF-32/33).

**Estados importantes**  
Recorte inicial/ajustado; branco/transparente; exportação concluída. Estado de exportação em andamento/erro pode ser necessário no desenho, mas comportamento de falha não está definido. Resolução e limites de tamanho permanecem em OQ-08.

**Desktop/mobile**  
Mouse no desktop e gestos de toque no mobile; recorte retangular livre em ambos.

**Entrada e saída**  
Entrada pela ação Exportar no editor; saída ao cancelar para o editor ou baixar PNG diretamente.

**Referências**  
Não aparece nas imagens.

**Decisões**  
Confirmado: PNG, recorte livre, fundo branco/transparente, download direto. Em aberto: resolução, dimensões máximas, fidelidade de fontes e desenhos grandes (OQ-08).

## Leitura separada das referências e divergências

### Referência desktop

Arquivo: [fluxo-principal-desktop.png](../references/fluxo-principal-desktop.png).

- **Compatível:** início direto no editor; canvas como área dominante; ferramentas na esquerda; ações de desfazer/refazer; biblioteca com cartões e prévias; ações de seleção; autenticação por Google/GitHub; mensagem de saída pendente como conceito.
- **Sugestões visuais:** janela com moldura e controles de sistema; faixa superior com zoom/enquadramento; sidebar permanente na biblioteca; botão “Nova folha”; menu de ações sobre seleção; desenho de estrela/sorriso como conteúdo de exemplo.
- **Divergências ou não definidos:** não mostra painel direito de propriedades exigido; mostra barra de zoom fixa sem decisão de composição (OQ-05); a etapa após login vai diretamente à biblioteca, mas requisitos mandam retomar folha em edição se houver (RF-06); não mostra grade 3×2 mobile, pois é desktop; não mostra estados explícitos de sincronização, nomeação da folha local nem tela de recorte.

### Referência mobile

Arquivo: [fluxo-principal-mobile.png](../references/fluxo-principal-mobile.png).

- **Compatível:** início direto no editor; canvas predominante; ferramenta vertical; undo/redo no topo; controle de acesso à biblioteca; tema e conta nas configurações; aviso de saída pendente; grade da biblioteca separada do canvas.
- **Sugestões visuais:** moldura de telefone; zoom no rodapé; botão de menu no topo; navegação inferior; ícones, dimensões e estilos dos cartões; tela de sucesso após salvamento.
- **Divergências ou não definidos:** biblioteca desenhada em 2×2, divergindo da grade 3×2 confirmada (RF-05); painel direito de propriedades não aparece; faixa inferior de zoom não está aprovada (OQ-05); fluxo presume biblioteca após login, embora a retomada da folha em edição tenha prioridade (RF-06); “Continuar sem conta” não determina o resultado de cancelar autenticação (OQ-11); as imagens não mostram a interação real de um dedo para desenhar e dois dedos para pan/zoom.

## Questões de produto ainda pendentes

- **OQ-02:** se/quando restaurar posição e zoom lembrados no mesmo dispositivo; abrir desenho salvo sempre enquadra todo o conteúdo.
- **OQ-05:** composição exata dos controles fixos por padrão; recolher/reabrir barras pelo botão fixo já está confirmado.
- **OQ-06:** lista/quantidade de fontes, paleta, valores de tamanhos, espessuras, suavização e intensidades. Os nomes/ordem das intensidades da borracha já estão definidos.
- **OQ-08:** tamanhos mínimos, metas mensuráveis de desempenho, limites de desenhos/biblioteca/armazenamento/exportação e metas de acessibilidade.
- **OQ-09:** privacidade, visibilidade de folhas, recuperação de conta, tratamento e segurança dos dados, política e prazo de expurgo dos backups.
- **OQ-11:** destino da cópia local após sucesso ao salvar na conta e resultado do cancelamento da autenticação.
- **OQ-13:** proporção dos cartões na biblioteca mobile. A grade 3×2 já está confirmada.

## Divergências das referências em relação aos requisitos

As imagens contêm divergências com decisões já confirmadas, mas não exigem reabrir essas decisões: a especificação segue os requisitos documentados. Em particular, aplicar grade mobile 3×2 (em vez do 2×2 desenhado), retomar folha em edição após login quando houver, e preservar o painel direito de propriedades. Nenhuma contradição entre os requisitos existentes foi identificada que exija sua decisão nesta etapa. As OQs listadas acima permanecem questões pendentes, não decisões tomadas por este documento.
