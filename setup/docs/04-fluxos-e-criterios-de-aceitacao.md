# Folha — fluxos e critérios de aceitação

Os cenários abaixo verificam o comportamento do produto sem prescrever tecnologia. Casos que dependem de decisões pendentes estão identificados e não devem ser tratados como aprovados.

## FL-01 — Começar como visitante

**Dado** que a pessoa não está autenticada e ainda não tem uma folha local,  
**quando** abre o Folha,  
**então** vê uma folha em branco pronta para edição, em tema claro.

**Dado** que a pessoa tem uma folha local,  
**quando** volta pelo mesmo navegador e dispositivo,  
**então** consegue continuar essa folha sem criar conta.

**Dado** que a pessoa usa o Folha sem conta,  
**então** a interface informa que a folha depende dos dados locais do navegador/dispositivo e pode ser perdida se esses dados forem removidos ou se o dispositivo for perdido.

**Dado** que a pessoa é visitante,  
**quando** procura uma biblioteca ou tenta manter outra folha em paralelo,  
**então** o produto explica que visitantes têm uma única folha e oferece entrar na conta ou começar outra. Para começar outra, pede confirmação e, se a pessoa confirmar, apaga a folha atual e abre uma folha em branco.

## FL-02 — Salvar a folha de visitante na conta

**Dado** que a pessoa está editando como visitante e está online,  
**quando** toca/clica em Salvar,  
**então** o Folha abre a tela com Continuar com Google e Continuar com GitHub.

**Quando** a pessoa escolhe Google ou GitHub,  
**então** pode entrar em uma conta existente ou criar uma conta por esse provedor; não há cadastro por e-mail e senha do Folha.

**Dado** que a pessoa escolhe um dos provedores disponíveis,  
**quando** a autenticação é concluída,  
**então** o Folha continua o fluxo de salvamento e solicita um nome para adicionar a folha local à conta como uma nova folha.

**Dado** que a pessoa cancela a autenticação,  
**então** o resultado sobre a folha local ainda não está definido (OQ-11 em `01-visao-do-produto.md`).

**Dado** que a pessoa cancela a nomeação,  
**quando** volta ao Folha,  
**então** a folha ainda está disponível localmente e não foi apagada.

**Dado** que a pessoa confirma um nome e o salvamento remoto termina,  
**então** a folha aparece na biblioteca da conta como uma nova folha e todas as folhas existentes permanecem disponíveis, sem substituição ou mesclagem.

O destino da folha local depois do salvamento bem-sucedido ainda está em aberto (OQ-11 em `01-visao-do-produto.md`).

## FL-03 — Abrir e editar folhas de uma conta

**Dado** que a pessoa autenticada tem uma folha em edição,  
**quando** retorna ao Folha,  
**então** o produto retoma essa folha.

**Dado** que não existe uma folha em edição para retomar,  
**quando** a pessoa entra,  
**então** o produto mostra a biblioteca.

**Dado** que uma folha é aberta,  
**então** todo o conteúdo do desenho é enquadrado na tela. Se e quando a posição/zoom lembrados são restaurados em outra etapa de retomada está em aberto (OQ-02 em `01-visao-do-produto.md`).

**Dado** que a folha está salva na conta e disponível em outro dispositivo,  
**quando** a pessoa entra na conta nesse dispositivo e abre a folha,  
**então** o conteúdo sincronizado aparece e todo o desenho é enquadrado na tela. A posição e o zoom do canvas não são sincronizados entre dispositivos.

## FL-04 — Encontrar, renomear e excluir uma folha

**Dado** que a pessoa autenticada abre a biblioteca,  
**então** vê cartões com nome e prévia. No celular, os cartões aparecem em grade 3×2 na biblioteca; essa grade não é aplicada ao canvas. Em computador, a biblioteca mostra mais colunas conforme o espaço. A proporção dos cartões está em aberto (OQ-13 em `01-visao-do-produto.md`).

**Quando** a pessoa renomeia uma folha,  
**então** o novo nome passa a identificar o cartão.

**Quando** a pessoa solicita excluir uma folha,  
**então** o Folha pede confirmação. Sem confirmação, mantém a folha. Com confirmação, exclui permanentemente a folha e sua cópia local no dispositivo atual.

**Dado** que uma cópia antiga da folha ainda existe em outro dispositivo,\
**quando** esse dispositivo sincroniza após a exclusão,\
**então** a cópia antiga não recria a folha nem a devolve à biblioteca.

**Quando** a pessoa solicita excluir a própria conta,\
**então** o Folha exige confirmação explícita; após a confirmação, exclui a conta e todas as folhas associadas.

**Dado** que um dispositivo ainda mantém cópias locais de folhas dessa conta,\
**quando** ele volta a se conectar após a exclusão da conta,\
**então** não pode enviar essas cópias de volta nem restaurar a conta ou suas folhas.

## FL-05 — Desenhar, escrever e editar

**Dado** que a folha está aberta,  
**então** a pessoa pode usar caneta, texto, borracha, balde de tinta, seleção, linha, seta, retângulo e círculo.

**Dado** que a pessoa desenha no canvas,  
**então** a folha é branca e sem grade, não tem bordas fixas e pode ser deslocada e ampliada/reduzida em qualquer direção.

**Quando** a pessoa usa um dedo no celular,  
**então** o gesto aplica a ferramenta ativa. Com dois dedos, a pessoa move a área de trabalho e ajusta o zoom por pinça.

**Quando** a pessoa usa o computador,  
**então** o botão esquerdo aplica a ferramenta ou seleção ativa, Espaço + arrastar ou botão do meio move o canvas, a rodinha ajusta o zoom e há um comando para enquadrar o desenho na tela.

**Quando** a pessoa escolhe uma ferramenta,  
**então** o seletor identifica as ferramentas disponíveis por ícone e nome, e as propriedades da ferramenta ativa aparecem no painel à direita, sem cobrir o centro do canvas.

**Quando** a pessoa abre as propriedades de cor,  
**então** vê uma paleta pequena e um controle circular para escolher uma cor personalizada. A lista exata de cores está em aberto (OQ-06 em `01-visao-do-produto.md`).

**Quando** a pessoa recolhe as barras laterais,  
**então** elas deixam de ocupar a área de trabalho e continuam acessíveis pelo botão fixo e evidente, identificado por ícone e rótulo. A composição exata dos demais controles fixos está em aberto (OQ-05 em `01-visao-do-produto.md`).

**Quando** a pessoa escolhe a caneta,  
**então** pode escolher espessura fina, média ou grossa, ponta arredondada, suavização ligada ou desligada, prévia do traço e opacidade forte, média ou fraca. O traço usa as opções escolhidas. Os valores concretos das opções estão em aberto (OQ-06 em `01-visao-do-produto.md`).

**Quando** a pessoa escolhe texto,  
**então** pode escolher fonte, tamanho, negrito, itálico, alinhamento e cor, e o texto usa as opções escolhidas sem fundo. A lista de fontes e os valores concretos estão em aberto (OQ-06 em `01-visao-do-produto.md`).

**Quando** a pessoa dá dois cliques ou dois toques em um texto existente,  
**então** o texto entra em edição.

**Quando** a pessoa desenha linha, seta, retângulo ou círculo,  
**então** a forma é criada com contorno e sem preenchimento próprio. Depois, pode ser selecionada, movida e redimensionada.

**Quando** a pessoa usa o balde dentro de uma forma fechada,  
**então** o interior da forma é preenchido. O balde não preenche regiões de traços livres que apenas quase se fecham.

**Quando** a pessoa escolhe a borracha,  
**então** pode apagar ao tocar e arrastar, ajustar a espessura e escolher Apagar tudo, Médio ou Fraco; Apagar tudo é o padrão. Ao arrastar, apaga apenas o trecho atravessado; ao clicar em um elemento, apaga o elemento inteiro, incluindo texto e formas. Por passagem, Apagar tudo remove mais conteúdo que Médio, e Fraco remove menos que Médio. Os valores concretos estão em aberto (OQ-06 em `01-visao-do-produto.md`).

**Quando** a pessoa toca ou clica em um elemento com a seleção ativa,  
**então** o elemento é selecionado; arrastá-lo o move. Arrastar sobre uma área vazia seleciona elementos dentro de um retângulo.

**Quando** a pessoa seleciona um elemento,  
**então** pode movê-lo, duplicá-lo, excluí-lo e redimensioná-lo pelas alças nos cantos e nas bordas. Um pressionamento prolongado abre opções contextuais.

**Quando** a pessoa seleciona vários elementos,  
**então** pode mover, duplicar e excluir o grupo, mas não redimensioná-lo. Cor e espessura só aparecem para o grupo quando a alteração se aplica a todos os elementos selecionados.

**Quando** a pessoa usa desfazer/refazer,  
**então** os controles de desfazer e refazer ficam sempre visíveis como setas para a esquerda e para a direita; no celular ficam no topo, compactos e legíveis, e no computador junto aos controles fixos na parte inferior. Desfazer/refazer cobre traços, textos, formas, movimento, redimensionamento e apagamento, mas não pan e zoom. No computador, Ctrl+Z desfaz e Ctrl+Shift+Z refaz. O histórico fica disponível enquanto a folha está aberta e durante a sessão de edição; ao fechar e reabrir a folha, o conteúdo permanece salvo e o histórico começa vazio.

## FL-06 — Usar o Folha offline

**Dado** que a pessoa fica offline,  
**então** folhas da conta já disponíveis no dispositivo podem ser abertas e editadas, e uma folha nova pode ser criada. A barra Salvar fica visível para pessoas autenticadas e visitantes.

Para visitantes, criar outra folha continua sujeito ao limite de uma folha de RF-02: se já houver uma folha local, é necessário entrar em uma conta ou confirmar que deseja apagá-la.

**Quando** a pessoa toca/clica em Salvar offline,  
**então** o progresso é guardado no dispositivo e o estado informa que aguarda conexão.

**Dado** que a pessoa autenticada volta a ficar online,  
**então** alterações pendentes são sincronizadas automaticamente e o estado passa a indicar Sincronizado.

**Dado** que a pessoa visitante volta a ficar online depois de salvar localmente,  
**então** o Folha solicita login para vincular a folha à conta. Se ela não entrar, a folha continua local.

**Dado** que uma pessoa autenticada cria uma folha enquanto está online ou offline,\
**então** a folha começa localmente para permitir edição imediata, mostra o estado de salvamento e é enviada à conta em seguida ou quando a conexão retornar.

**Quando** o estado local ainda aguarda conexão,  
**então** a interface informa Aguardando conexão; quando o progresso foi guardado apenas no dispositivo, informa Salvo neste dispositivo; após a sincronização da conta, informa Sincronizado.


## FL-07 — Resolver edições conflitantes

**Dado** que a mesma folha foi alterada offline em dois dispositivos,  
**quando** as duas cópias tentam sincronizar,  
**então** o Folha preserva ambas e avisa a pessoa.

**Dado** que a pessoa ainda não confirmou qual versão manter,  
**então** ambas as versões continuam preservadas.

**Quando** a pessoa abre as duas versões e confirma qual manter,  
**então** a versão escolhida continua disponível e a outra só pode ser descartada após essa confirmação. Não há mesclagem automática no MVP.

## FL-08 — Sair com alterações pendentes

**Dado** que há alterações não sincronizadas,  
**quando** a pessoa tenta sair,  
**então** o Folha avisa que as alterações ainda não foram sincronizadas e oferece continuar na página ou sair mesmo assim.

**Dado** que a pessoa confirma a saída,  
**então** aquelas alterações não serão enviadas depois. Para visitantes, a folha continua sujeita à persistência local de RF-01; a saída não cria sincronização com uma conta.

## FL-09 — Exportar uma imagem

**Dado** que a pessoa escolhe Exportar,  
**então** o Folha oferece PNG e abre uma moldura retangular livre para recorte.

**Quando** a pessoa move/redimensiona o recorte e escolhe fundo branco ou transparente,  
**então** o arquivo exportado contém a área escolhida.

**Quando** a pessoa confirma Exportar,  
**então** o PNG é baixado diretamente, sem tela de prévia.

Resolução, dimensões máximas e comportamento para desenhos muito grandes estão em aberto (OQ-08 em `01-visao-do-produto.md`).

## FL-10 — Tema

**Dado** que a pessoa é visitante,  
**então** só pode usar tema claro.

**Dado** que a pessoa está autenticada,  
**quando** escolhe tema claro ou escuro,  
**então** a escolha vale para todas as folhas da conta e sincroniza entre dispositivos. Cada dispositivo mantém uma cópia local para aplicar a preferência escolhida mesmo offline.

## Pendências para fechar antes do fluxo afetado

- OQ-02: se e quando posição/zoom lembrados são restaurados, considerando o enquadramento confirmado ao abrir desenho salvo.
- OQ-05: composição exata dos controles fixos por padrão; recolher/reabrir as barras pelo botão fixo está confirmado.
- OQ-06: lista/quantidade de fontes, composição da paleta e valores concretos das opções visuais.
- OQ-08: tamanhos mínimos de tela, metas mensuráveis de desempenho, limites de tamanho e acessibilidade. O alvo inicial de navegadores e a prioridade por celulares modestos estão definidos.
- OQ-09: privacidade, visibilidade das folhas, recuperação de conta, tratamento e segurança dos dados, e prazo e política de expurgo dos backups técnicos.
- OQ-11: destino da cópia local após salvar na conta e resultado do cancelamento da autenticação.
- OQ-13: proporção dos cartões da biblioteca móvel; grade 3×2 está confirmada e não se aplica ao canvas.
