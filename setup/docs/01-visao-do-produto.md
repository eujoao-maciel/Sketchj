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
5. **Decisões de produto vêm antes da tecnologia:** esta documentação descreve comportamentos e resultados, sem escolher frameworks, serviços ou arquitetura.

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
- A borracha tem espessura e três intensidades: Apagar tudo (padrão), Médio e Fraco.
- Ao sair com alterações não sincronizadas, mostrar um aviso. Se a pessoa escolher sair, não manter essas alterações para sincronização posterior.

## Questões em aberto (OQ)

Os identificadores abaixo são canônicos. Outros documentos devem referenciar estas questões pelos mesmos IDs.

- **OQ-01 — Saída e folha local de visitante:** a regra de avisar e não manter alterações pendentes para sincronização está confirmada. Falta definir se e como ela se aplica à folha persistente de visitante, que não está vinculada a uma conta.
- **OQ-02 — Posição e zoom no mesmo dispositivo:** ao abrir um desenho salvo, o conteúdo é enquadrado na tela. Falta definir se a posição/zoom lembrados são restaurados em alguma outra etapa de retomada e em que momento.
- **OQ-03 — Nova folha de visitante:** visitante não mantém várias folhas e precisa entrar em uma conta ou apagar a atual para começar outra. A confirmação e o aviso antes de apagar continuam pendentes.
- **OQ-04 — Borracha em texto e formas:** falta decidir se esses elementos são removidos por inteiro ou podem ser apagados parcialmente.
- **OQ-05 — Controles fixos por padrão:** a estrutura das barras e o botão fixo para reabri-las estão confirmados. Falta definir a composição exata dos demais controles fixos.
- **OQ-06 — Valores visuais:** faltam a lista e a quantidade exata de fontes, as cores e a composição exatas da paleta, e os valores concretos de tamanhos, espessuras, suavização e intensidades. Os nomes e a ordem relativa das intensidades da borracha estão confirmados em RF-19.
- **OQ-07 — Histórico de edição:** falta definir por quanto tempo desfazer/refazer é mantido e se sobrevive ao fechamento e reabertura da folha.
- **OQ-08 — Critérios mensuráveis e suporte:** faltam a matriz de navegadores e versões, tamanhos mínimos de tela, metas de desempenho, limites de tamanho para desenhos, biblioteca, armazenamento e exportação, e metas de acessibilidade.
- **OQ-09 — Dados e conta:** antes da publicação, faltam decisões sobre privacidade, visibilidade das folhas, retenção e exclusão de conta, recuperação de conta, tratamento de dados, segurança e backup remoto.
- **OQ-10 — Criar folha autenticada online:** os documentos descrevem criação offline e biblioteca autenticada, mas não definem se e como uma pessoa autenticada cria uma folha nova enquanto está online.
- **OQ-11 — Cópia local após salvar na conta:** RF-03 define que o conteúdo é salvo na conta e que permanece local se a pessoa cancelar a nomeação. Falta definir o destino da folha local após o salvamento bem-sucedido e o resultado do cancelamento da autenticação.
- **OQ-12 — Tema entre dispositivos:** o tema escolhido vale para todas as folhas da conta, mas não está definido se a preferência é sincronizada entre dispositivos.
- **OQ-13 — Proporção dos cartões:** está confirmada a grade 3×2 da biblioteca móvel, mas a proporção exata dos cartões não foi definida.

Resolva uma pendência antes de implementar o comportamento afetado. Não use este documento para inferir escolhas técnicas.
