# Folha — requisitos não funcionais

Este documento registra qualidades do produto e a arquitetura técnica aprovada. Quando não há meta numérica aprovada, não inventar um limite como se fosse requisito.

## RNF-01 — Uso em diferentes telas

**Confirmado.** O produto funciona em navegador no celular e no computador. A experiência deve preservar a área central de trabalho e adaptar a posição dos controles: desfazer/refazer no topo do celular e junto aos controles fixos inferiores no computador. O alvo inicial são as versões atuais de Chrome, Firefox, Safari e Edge, em computador e celular. Tamanhos mínimos de tela e detalhes da matriz de suporte permanecem em aberto (OQ-08 em `01-visao-do-produto.md`).

## RNF-02 — Interação por toque

**Confirmado.** As ferramentas precisam ser utilizáveis com o dedo, incluindo desenhar com um dedo e mover/aproximar/afastar o canvas com dois dedos. Os controles devem ser claros e utilizáveis em uma tela pequena.

## RNF-03 — Leveza em dispositivos modestos

**Confirmado como objetivo, sem meta mensurável.** Priorizar desempenho em celulares modestos. Evitar complexidade visual e efeitos pesados que não sejam necessários para os fluxos definidos. Não há limite rígido de objetos ou traços. Metas de tempo de resposta, taxa de quadros e dispositivos de referência continuam em aberto (OQ-08 em `01-visao-do-produto.md`).

## RNF-04 — Preservação e integridade do conteúdo

**Confirmado.** O usuário visitante espera encontrar sua única folha no mesmo navegador e dispositivo em visitas futuras, sem prazo de expiração definido pelo produto. Para contas, alterações online são salvas automaticamente e alterações offline ficam pendentes para sincronização. Ao sair com alterações não sincronizadas, a pessoa recebe um aviso e pode continuar na página ou sair; se escolher sair, essas alterações não serão enviadas depois. Para visitantes, a folha continua sujeita à persistência local de RF-01; essa regra não cria sincronização com uma conta.

Conflitos entre cópias offline não podem causar sobrescrita silenciosa. O produto preserva versões concorrentes e permite que a pessoa escolha qual manter, sem mesclagem automática. Ao excluir uma folha, o produto impede que uma cópia antiga em outro dispositivo seja sincronizada de volta.

## RNF-05 — Estado de salvamento compreensível

**Confirmado.** O estado deve distinguir conteúdo guardado no dispositivo, sincronização pendente e sincronização concluída. A pessoa precisa conseguir entender quando está offline e se as alterações chegaram à conta.

## RNF-06 — Limites da persistência local comunicados

**Confirmado.** A interface deve explicar que conteúdo sem conta depende dos dados locais do navegador/dispositivo e pode ser perdido quando esses dados são removidos ou o dispositivo é perdido. O armazenamento local não equivale a backup em conta.

## RNF-07 — Acesso à conta

**Confirmado.** O acesso usa Google e GitHub, sem senha própria do Folha no escopo definido. A exclusão de conta exige confirmação explícita e exclui todas as folhas associadas. Backups técnicos podem existir apenas pelo período necessário à operação do serviço; o prazo e a política de expurgo precisam ser definidos antes do lançamento. Privacidade, visibilidade das folhas, recuperação de conta, tratamento e segurança dos dados também permanecem para decisão (OQ-09 em `01-visao-do-produto.md`).

## RNF-08 — Interface clara

**Confirmado.** Ferramentas e opções devem ser identificáveis por ícone e nome no seletor. As barras laterais podem ser recolhidas e reabertas por um botão fixo e evidente, identificável por ícone e rótulo. Os controles de desfazer/refazer devem permanecer reconhecíveis em tamanho compacto no celular. A composição exata dos demais controles fixos está em aberto (OQ-05 em `01-visao-do-produto.md`).

## RNF-09 — Exportação

**Confirmado.** A exportação raster escolhida é PNG, com opção de fundo branco ou transparente e recorte feito pela pessoa. Resolução, dimensões máximas, fidelidade de fontes e comportamento para desenhos muito grandes estão em aberto (OQ-08 em `01-visao-do-produto.md`).

## RNF-10 — Arquitetura técnica aprovada

**Confirmado.** A arquitetura aprovada para orientar a implementação usa React e TypeScript para a interface, Canvas 2D para renderização com um modelo de objetos editáveis, e um editor HTML sobreposto para editar texto. O modelo de objetos, e não a imagem renderizada, é a fonte do conteúdo da folha.

PowerSync é a solução aprovada para sincronização. Supabase Auth/Postgres fornece autenticação e armazenamento remoto. O uso dessas partes não altera os requisitos de preservação de dados e conflitos descritos em RF-26 a RF-31.

As responsabilidades são distintas:

- **PowerSync:** manter os dados locais que a aplicação configurou para sincronizar e transportar as alterações pendentes quando houver conexão. A fila e a sincronização do PowerSync não decidem qual versão concorrente deve ser mantida.
- **Supabase Auth/Postgres:** autenticar por Google ou GitHub e armazenar dados remotos com regras de acesso por conta. Não define a política de conflito do Folha nem substitui sua lógica de edição e revisão.
- **Folha:** manter a representação editável da folha e seu histórico de sessão. Cada folha tem um identificador estável; cada revisão de conteúdo tem um identificador próprio e uma referência à revisão-base. O Folha envia revisões de forma repetível sem duplicá-las, confirma o estado de salvamento e compara a revisão-base recebida com a revisão atual. Se a pessoa confirmar que deseja sair com alterações pendentes, o Folha cancela essas alterações na fila de sincronização para que não sejam enviadas depois.
- **Revisões e conflitos:** as revisões são armazenadas como versões imutáveis, sem sobrescrever silenciosamente a versão atual. A comparação da revisão-base e o registro da nova revisão precisam ser atômicos para que envios simultâneos não eliminem um ramo. Se duas revisões partirem da mesma base, a lógica de sincronização do Folha registra ambas como ramos concorrentes, preserva seus conteúdos e avisa a pessoa. Não há mesclagem automática. A pessoa escolhe qual manter; a outra versão só pode ser descartada depois dessa confirmação. PowerSync transporta as alterações configuradas, mas não aplica essa política de conflitos.
- **Exclusão no Folha:** após confirmação, excluir a folha da biblioteca e remover a cópia local do dispositivo atual. Propagar um marcador técnico de exclusão que impeça cópias antigas em outros dispositivos de ressuscitar a folha. O marcador não contém uma cópia recuperável do desenho e não é uma lixeira. O prazo e a política de expurgo do marcador e dos backups seguem OQ-09.
- **Exclusão da conta:** após confirmação explícita, excluir a conta e todas as folhas associadas e impedir que cópias locais antigas sejam enviadas de volta. Cópias em dispositivos offline precisam respeitar a exclusão quando voltarem a se conectar; a política de dados e expurgo segue OQ-09.

O Folha executa a comparação de revisão-base como parte de suas operações de sincronização sobre o armazenamento remoto. Supabase Auth/Postgres fornece autenticação e persistência; não implementa automaticamente as regras de revisão ou a escolha de conflito do Folha.

## Critérios ainda não definidos

- **OQ-02:** se e quando restaurar posição/zoom lembrados no mesmo dispositivo, considerando que ao abrir um desenho salvo todo o conteúdo é enquadrado.
- **OQ-05:** composição exata dos controles fixos por padrão.
- **OQ-06:** lista/quantidade de fontes, composição da paleta e valores concretos de opções visuais.
- **OQ-08:** tamanhos mínimos de tela, metas mensuráveis de desempenho, limites de tamanho para folhas, biblioteca, armazenamento e exportações, e requisitos/metas de acessibilidade. O alvo inicial de navegadores e a prioridade de desempenho em celulares modestos estão definidos.
- **OQ-09:** privacidade, visibilidade das folhas, recuperação de conta, tratamento e segurança dos dados, e prazo e política de expurgo de backups técnicos.
- **OQ-11:** destino da cópia local após salvar a folha na conta e resultado do cancelamento da autenticação.
- **OQ-13:** proporção dos cartões da biblioteca móvel.
