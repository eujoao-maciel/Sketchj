# Folha — visão do produto

## Propósito

O Folha é um caderno digital acessado pelo navegador para escrever, rabiscar e desenhar em uma área de trabalho infinita. A pessoa deve conseguir abrir o site e começar rapidamente, em celular ou computador, sem precisar configurar uma página.

## Problema e público

O produto responde à vontade de usar a tela como um caderno sempre disponível: registrar uma ideia, fazer anotações durante uma aula ou desenhar livremente, e voltar ao conteúdo depois.

O público inicial imaginado inclui pessoas que já usam ferramentas de desenho e anotação. Estudantes que fazem anotações no celular durante aulas são a principal hipótese de uso, mas o Folha não foi definido como exclusivo para estudantes ou para celulares.

## Proposta de valor

Um espaço de escrita e desenho simples, rápido e contínuo, com uma experiência de toque cuidadosa e com continuidade entre sessões. Quem usa uma conta pode manter uma biblioteca sincronizada; quem não usa uma conta pode começar sem cadastro e manter uma única folha local.

## Princípios do produto

1. **Começar rápido:** abrir uma folha ou retomar o trabalho sem um fluxo de configuração longo.
2. **Área central livre:** barras e propriedades ficam nas laterais; controles não devem cobrir o centro do rabisco.
3. **Funcionar em celular e computador:** toque e mouse têm interações próprias, sem tratar o celular como uma versão reduzida.
4. **Preservar o trabalho:** deixar claro se o conteúdo está local, aguardando sincronização ou sincronizado; não descartar conflitos silenciosamente.
5. **Decisões de produto vêm antes da tecnologia:** os requisitos descrevem comportamentos e resultados. A arquitetura aprovada está registrada em RNF-10, sem alterar esses comportamentos.

## Escopo pretendido para o MVP

- Acesso pelo navegador em celular e computador.
- Folha infinita, branca por padrão, com ferramentas de escrita e desenho.
- Modo sem login com uma folha local persistente e modo autenticado com biblioteca de folhas.
- Na biblioteca autenticada em celular, cartões em grade 3×2. Essa grade pertence à biblioteca, não ao canvas.
- Login e criação de conta por Google ou GitHub.
- Salvamento automático para quem está autenticado e online; suporte a trabalho offline e sincronização posterior.
- Edição por toque e mouse, seleção, formas, borracha, desfazer/refazer e exportação PNG com recorte.
- Tema claro ou escuro para usuários autenticados; tema claro para visitantes.

## Fora do escopo confirmado

- Grade ou pauta no fundo da folha.
- Lixeira e histórico de versões recuperáveis. A exclusão de uma folha da conta é permanente após confirmação.
- Mesclagem automática de duas versões editadas offline. No conflito, as versões são preservadas e a pessoa escolhe qual manter.
- Exportação em formato diferente de PNG no MVP.
- Não há requisitos definidos para colaboração em tempo real.

## Estados das decisões

- **Confirmado:** decidido diretamente pela pessoa ou aceito por ela durante a descoberta.
- **Pendente:** há conflito, ambiguidade ou falta uma decisão que afeta o comportamento.
- **Não especificado:** o assunto ainda não foi discutido. Não transformar uma sugestão do agente em requisito confirmado.

## Decisões confirmadas nesta revisão

- Ao abrir um desenho salvo, enquadrar todo o conteúdo na tela.
- A biblioteca no celular usa cartões em grade 3×2; isso não adiciona grade ao canvas.
- As barras laterais podem ser recolhidas e reabertas por um botão fixo e evidente.
- A borracha tem espessura e três intensidades: Apagar tudo (padrão), Médio e Fraco. Ao arrastar, apaga apenas o trecho atravessado; ao clicar em um elemento, apaga o elemento inteiro, incluindo texto e formas.
- O histórico de desfazer/refazer existe enquanto a folha está aberta e durante a sessão de edição. Ao fechar e reabrir a folha, o conteúdo permanece salvo e o histórico começa vazio. Pan e zoom não entram no histórico.
- Ao sair com alterações não sincronizadas, avisar que elas ainda não foram sincronizadas e oferecer continuar na página ou sair. Se a pessoa sair, essas alterações não serão enviadas depois.
- Para começar outra folha como visitante, pedir confirmação antes de apagar o conteúdo da folha local atual. Visitantes continuam limitados a uma única folha local persistente.
- O alvo inicial são as versões atuais de Chrome, Firefox, Safari e Edge, em computador e celular. Priorizar desempenho em celulares modestos, sem definir um limite rígido de objetos ou traços.
- A exclusão de uma folha da biblioteca é permanente e deve impedir que cópias antigas sejam sincronizadas de volta. Backups técnicos podem existir apenas pelo período necessário à operação; prazo e política de expurgo serão definidos antes do lançamento.
- Excluir uma conta exige confirmação explícita e exclui todas as folhas associadas a ela.
- Uma folha autenticada começa localmente para permitir edição imediata e é enviada à conta em seguida, com indicador de estado.
- Ao salvar uma folha local de visitante na conta, manter as folhas existentes e adicionar a folha local como uma nova folha, após pedir um nome. Não substituir nem mesclar com folhas existentes.
- Apenas pessoas autenticadas podem escolher tema claro ou escuro. A preferência pertence à conta e sincroniza entre dispositivos; cada dispositivo mantém uma cópia local para aplicá-la offline.
- PowerSync está aprovado para a camada de sincronização, com Supabase Auth/Postgres para autenticação e armazenamento remoto. PowerSync não decide como o Folha resolve versões concorrentes: o Folha preserva as versões e pede à pessoa que escolha qual manter, sem mesclagem automática. As responsabilidades técnicas estão em RNF-10.

## Questões em aberto (OQ)

Os identificadores abaixo são canônicos. Outros documentos devem referenciar estas questões pelos mesmos IDs.

- **OQ-02 — Posição e zoom no mesmo dispositivo:** ao abrir um desenho salvo, o conteúdo é enquadrado na tela. Falta definir se a posição/zoom lembrados são restaurados em alguma outra etapa de retomada e em que momento.
- **OQ-05 — Controles fixos por padrão:** a estrutura das barras e o botão fixo para reabri-las estão confirmados. Falta definir a composição exata dos demais controles fixos.
- **OQ-06 — Valores visuais:** faltam a lista e a quantidade exata de fontes, as cores e a composição exatas da paleta, e os valores concretos de tamanhos, espessuras, suavização e intensidades. Os nomes e a ordem relativa das intensidades da borracha estão confirmados em RF-19.
- **OQ-08 — Critérios mensuráveis e suporte:** o alvo inicial de navegadores e a prioridade de desempenho em celulares modestos estão definidos, sem limite rígido de objetos ou traços. Faltam tamanhos mínimos de tela, metas mensuráveis de desempenho, limites de tamanho para desenhos, biblioteca, armazenamento e exportação, e metas de acessibilidade.
- **OQ-09 — Dados e conta:** estão definidas a exclusão permanente de folhas, a exclusão explícita da conta e a restrição de backups técnicos ao período necessário à operação. Antes do lançamento, faltam decisões sobre privacidade, visibilidade das folhas, recuperação de conta, tratamento e segurança dos dados, além do prazo e da política de expurgo dos backups.
- **OQ-11 — Salvamento de folha local na conta:** está definido que a folha local será adicionada à conta como uma nova folha, com nome, sem substituir ou mesclar folhas existentes. Falta definir o destino da cópia local após o salvamento bem-sucedido e o resultado de cancelar a autenticação.
- **OQ-13 — Proporção dos cartões:** está confirmada a grade 3×2 da biblioteca móvel, mas a proporção exata dos cartões não foi definida.

Resolva uma pendência antes de implementar o comportamento afetado. Não use este documento para inferir escolhas técnicas.
