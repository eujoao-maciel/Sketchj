# Folha — requisitos funcionais

Este documento descreve o que o produto deve fazer. Os identificadores facilitam referência em tarefas e revisões. Requisitos marcados como **Pendente** não autorizam o agente a escolher uma regra por conta própria.

## Conta e folhas

### RF-01 — Uso sem login

**Confirmado.** Uma pessoa sem login pode abrir o Folha e usar as mesmas ferramentas de edição de uma pessoa autenticada, mas trabalha com uma única folha local e não tem biblioteca, tema escuro ou salvamento na conta. Se ainda não houver folha local, começa uma folha em branco; ao voltar no mesmo navegador e dispositivo, continua a folha existente. O produto não define prazo de expiração. Os dados podem ser perdidos se a pessoa limpar os dados do navegador, remover o navegador ou perder o dispositivo.

### RF-02 — Limite de uma folha para visitante

**Confirmado.** Visitantes não têm biblioteca nem podem manter várias folhas. Para começar outra, precisam entrar em uma conta ou confirmar que desejam apagar o conteúdo da folha atual. Depois da confirmação, o Folha apaga a folha local e começa outra folha em branco.

### RF-03 — Salvar a folha de visitante na conta

**Confirmado.** O botão Salvar do visitante abre a tela de autenticação. Depois da autenticação, o Folha pede um nome e adiciona a folha local à conta como uma nova folha, mantendo todas as folhas existentes e sem substituir ou mesclar conteúdo. Se a pessoa cancelar a etapa de nome, a folha permanece disponível localmente. A operação só deve ser considerada concluída depois da confirmação de que a nova folha foi salva na conta. O destino da cópia local após o sucesso e o resultado do cancelamento da autenticação permanecem em aberto (OQ-11 em `01-visao-do-produto.md`).

### RF-04 — Autenticação

**Confirmado.** A tela oferece Continuar com Google e Continuar com GitHub. Não haverá cadastro por e-mail e senha no escopo definido. A pessoa pode entrar em uma conta existente ou criar uma conta por um desses provedores.

### RF-05 — Biblioteca autenticada

**Confirmado.** A biblioteca apresenta folhas em cartões com nome e imagem de prévia. Em celular, usa cartões em grade 3×2; essa grade é da biblioteca e não altera o canvas. Em computador, a grade tem mais colunas conforme o espaço. A proporção exata dos cartões está em aberto (OQ-13 em `01-visao-do-produto.md`).

### RF-06 — Retomar ou escolher uma folha

**Confirmado.** Ao entrar autenticado, se houver uma folha que a pessoa estava editando, o Folha retoma essa folha; se não houver, abre a biblioteca. Ao abrir um desenho salvo, enquadra todo o conteúdo na tela. A biblioteca permanece acessível para escolher outra folha. Se e quando restaurar posição/zoom lembrados em outra etapa de retomada está em aberto (OQ-02 em `01-visao-do-produto.md`).

### RF-07 — Renomear e excluir folhas

**Confirmado.** Na biblioteca, a pessoa pode renomear uma folha. Para excluir, o Folha pede confirmação; depois da confirmação, a exclusão é permanente, sem lixeira. A exclusão também remove a cópia local da folha no dispositivo atual e impede que dispositivos sincronizem cópias antigas de volta.

### RF-08 — Conteúdo em outros dispositivos

**Confirmado.** Folhas salvas na conta ficam disponíveis ao entrar em outro dispositivo. O conteúdo é sincronizado; posição e zoom do canvas não são sincronizados entre dispositivos. Ao abrir um desenho salvo, todo o conteúdo é enquadrado na tela.

### RF-34 — Excluir a conta

**Confirmado.** A pessoa pode solicitar a exclusão da conta. O Folha exige confirmação explícita e, depois dela, exclui a conta e todas as folhas associadas.

## Canvas e navegação

### RF-09 — Folha infinita

**Confirmado.** A área de trabalho não tem bordas fixas. A pessoa pode deslocar e ampliar/reduzir a visualização para continuar trabalhando em qualquer direção.

### RF-10 — Aparência da folha

**Confirmado.** A folha começa branca e sem grade. Não há opção de grade no fundo no MVP.

### RF-11 — Tema

**Confirmado.** Visitantes usam apenas tema claro. Pessoas autenticadas podem escolher tema claro ou escuro. A preferência pertence à conta, aplica-se a todas as folhas e sincroniza entre dispositivos. Cada dispositivo mantém uma cópia local da preferência para aplicá-la offline.

### RF-12 — Navegação por toque

**Confirmado.** No celular, um dedo pode desenhar ou interagir com a ferramenta ativa. Dois dedos movem a área de trabalho e ajustam o zoom por gesto de pinça.

### RF-13 — Navegação por mouse

**Confirmado.** No computador, o botão esquerdo executa a ferramenta ou seleção ativa. A pessoa move a área de trabalho com Espaço + arrastar ou arrastando com o botão do meio; a rodinha ajusta o zoom. Deve haver um comando para enquadrar o desenho na tela.

## Ferramentas e edição

### RF-14 — Ferramentas do MVP

**Confirmado.** O conjunto inclui caneta, texto, borracha, balde de tinta, seleção e formas de linha, seta, retângulo e círculo.

### RF-15 — Caneta

**Confirmado.** A caneta oferece espessuras predefinidas, com opções fino, médio e grosso; ponta arredondada; suavização leve que pode ser desligada; prévia do traço; e três níveis de opacidade: forte, médio e fraco. Os valores concretos, incluindo a intensidade da suavização, estão em aberto (OQ-06 em `01-visao-do-produto.md`).

### RF-16 — Texto

**Confirmado.** A ferramenta de texto permite escolher entre cerca de dez fontes padrão, tamanho, negrito, itálico, alinhamento e cor. O texto não tem fundo. Para editar um texto existente, a pessoa dá dois cliques ou dois toques nele. A lista de fontes e os valores concretos estão em aberto (OQ-06 em `01-visao-do-produto.md`).

### RF-17 — Formas

**Confirmado.** Linha, seta, retângulo e círculo são desenhados com contorno, sem preenchimento próprio. A pessoa pode selecionar, mover e redimensionar formas.

### RF-18 — Balde de tinta

**Confirmado.** O balde preenche o interior de formas fechadas. No MVP, não tenta preencher regiões de traços livres que apenas quase se fecham.

### RF-19 — Borracha

**Confirmado.** A borracha funciona ao tocar e arrastar e oferece controle de espessura e três intensidades: Apagar tudo (padrão), Médio e Fraco. Apagar tudo remove mais conteúdo; Fraco remove menos por passagem. Ao arrastar, a borracha apaga apenas o trecho atravessado. Ao clicar em um elemento, apaga o elemento inteiro, incluindo textos e formas. Os valores concretos de espessura e intensidade estão em aberto (OQ-06 em `01-visao-do-produto.md`).

### RF-20 — Selecionar e mover

**Confirmado.** A ferramenta de seleção permanece disponível no seletor de ferramentas, acessível pela barra ou pelo botão fixo que reabre as barras recolhidas. Toque ou clique em um elemento o seleciona; arrastar um elemento selecionado o move. Ao arrastar sobre uma área vazia, a pessoa pode selecionar elementos por um retângulo.

### RF-21 — Ações sobre seleção

**Confirmado.** Um elemento selecionado pode ser movido, duplicado, excluído e redimensionado por alças nos cantos e bordas. Para editar texto, usam-se dois cliques/toques. Um pressionamento prolongado abre opções contextuais. Seleções em grupo podem ser movidas, duplicadas e excluídas. Redimensionamento em grupo não está incluído no MVP. Cor e espessura só aparecem para um grupo quando a alteração se aplica a todos os elementos selecionados.

### RF-22 — Desfazer e refazer

**Confirmado.** Há controles de desfazer e refazer sempre visíveis, representados por setas para a esquerda e para a direita. No computador, Ctrl+Z desfaz e Ctrl+Shift+Z refaz. O histórico cobre alterações no conteúdo — traços, textos, formas, movimento, redimensionamento e apagamento —, mas não navegação do canvas, como pan e zoom. O histórico fica disponível enquanto a folha está aberta e durante a sessão de edição. Ao fechar e reabrir a folha, o conteúdo permanece salvo e o histórico começa vazio.

## Interface de edição

### RF-23 — Barras de ferramentas

**Confirmado em estrutura; composição inicial pendente.** As ferramentas ficam em uma barra lateral à esquerda e as propriedades da ferramenta ativa à direita. As barras não devem abrir sobre o centro do canvas. A pessoa pode recolher e reabrir as barras por um botão fixo e evidente, com ícone e rótulo. A composição exata dos demais controles fixos está em aberto (OQ-05 em `01-visao-do-produto.md`).

### RF-24 — Seletor de ferramentas e propriedades

**Confirmado em estrutura.** Há um acesso claro à seleção das ferramentas disponíveis, identificadas por ícone e nome. A seleção não deve cobrir o centro do desenho. Cor e propriedades da ferramenta ativa aparecem no painel da direita. A paleta é pequena e inclui também um controle circular para escolher uma cor personalizada. A composição exata da paleta e os valores visuais estão em aberto (OQ-06 em `01-visao-do-produto.md`).

### RF-25 — Controles fixos e posição de desfazer/refazer

**Parcialmente confirmado.** Caneta, texto, propriedades como cor e tipografia, acesso às demais ferramentas e ações de salvar foram citados como elementos importantes. A composição exata dos controles fixos por padrão ainda está pendente (OQ-05 em `01-visao-do-produto.md`). Desfazer/refazer ficam no topo do celular, compactos e legíveis; no computador, junto aos controles fixos na parte inferior. A ação Salvar segue a visibilidade por estado definida em RF-28.

## Salvamento e uso offline

### RF-26 — Salvamento autenticado online

**Confirmado.** Quando autenticada e online, a pessoa não vê botão de salvar manualmente. As folhas são salvas automaticamente durante a edição.

### RF-27 — Edição e criação offline

**Confirmado.** Offline, a biblioteca mostra folhas da conta que já estão disponíveis no dispositivo, permitindo abrir e editar. Também é possível criar uma folha nova, com ou sem autenticação. Para visitantes, continua valendo o limite de uma folha de RF-02: se já houver uma folha local, é necessário entrar em uma conta ou confirmar que deseja apagá-la para começar outra. Para pessoas autenticadas, uma folha nova começa localmente para permitir edição imediata e é enviada à conta em seguida, com indicador de estado. As alterações feitas offline ficam no dispositivo, aguardando conexão para sincronização.

### RF-28 — Ação Salvar e visibilidade

**Confirmado.** A ação Salvar fica visível para visitantes online e para qualquer pessoa offline. Em visitante online, abre a autenticação e depois pede um nome para adicionar a folha local à conta como uma nova folha, conforme RF-03. Offline, guarda o progresso no dispositivo e informa que aguarda conexão. Para visitante, ao voltar a conexão, o Folha solicita login para vincular a folha à conta. A pessoa pode continuar sem entrar; a folha permanece local. Uma folha autenticada criada online ou offline começa localmente e mostra o estado enquanto é enviada à conta.

| Estado da pessoa | Conexão | Ação Salvar |
|---|---|---|
| Visitante | Online | Visível; abre autenticação para salvar a folha na conta. |
| Visitante | Offline | Visível; guarda o progresso local e, quando a conexão voltar, solicita login para vinculá-lo à conta. |
| Autenticada | Online | Oculta; alterações são salvas automaticamente. |
| Autenticada | Offline | Visível; guarda o progresso no dispositivo e aguarda sincronização. |

### RF-29 — Estado da sincronização

**Confirmado.** O Folha apresenta estados compreensíveis, incluindo Salvo neste dispositivo, Aguardando conexão e Sincronizado.

### RF-30 — Conflitos de edição offline

**Confirmado.** Se o mesmo desenho for alterado offline em dois dispositivos antes da sincronização, o Folha preserva as duas versões e avisa a pessoa. Ela pode abrir cada versão e escolher qual manter. Não há mesclagem automática no MVP; uma versão não deve ser descartada sem confirmação.

### RF-31 — Saída com alterações não sincronizadas

**Confirmado.** Se houver alterações ainda não sincronizadas e a pessoa tentar sair, o Folha avisa e oferece continuar na página ou sair mesmo assim. Se escolher sair, as alterações pendentes não serão enviadas depois. Para visitantes, a folha continua sujeita à persistência local de RF-01; esta regra não cria sincronização com uma conta.

## Exportação

### RF-32 — Exportar PNG

**Confirmado.** A pessoa pode exportar a área escolhida do desenho como PNG, com fundo branco ou transparente. Limites de tamanho e resolução estão em aberto (OQ-08 em `01-visao-do-produto.md`).

### RF-33 — Recortar e baixar

**Confirmado.** Antes do download, o Folha abre um recorte retangular livre. A pessoa move e redimensiona o recorte por gestos no celular ou mouse no computador. Ao tocar/clicar em Exportar, o PNG é baixado diretamente, sem prévia de confirmação. Resolução e dimensões máximas estão em aberto (OQ-08 em `01-visao-do-produto.md`).
