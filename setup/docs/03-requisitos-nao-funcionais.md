# Folha — requisitos não funcionais

Este documento registra qualidades esperadas sem escolher tecnologia. Quando não há meta numérica aprovada, não inventar um limite como se fosse requisito.

## RNF-01 — Uso em diferentes telas

**Confirmado.** O produto funciona em navegador no celular e no computador. A experiência deve preservar a área central de trabalho e adaptar a posição dos controles: desfazer/refazer no topo do celular e junto aos controles fixos inferiores no computador. Navegadores, versões e tamanhos mínimos estão em aberto (OQ-08 em `01-visao-do-produto.md`).

## RNF-02 — Interação por toque

**Confirmado.** As ferramentas precisam ser utilizáveis com o dedo, incluindo desenhar com um dedo e mover/aproximar/afastar o canvas com dois dedos. Os controles devem ser claros e utilizáveis em uma tela pequena.

## RNF-03 — Leveza em dispositivos modestos

**Confirmado como objetivo, sem meta mensurável.** A experiência deve continuar utilizável em celulares antigos. Evitar complexidade visual e efeitos pesados que não sejam necessários para os fluxos definidos. Metas de tempo de resposta, taxa de quadros e dispositivos de referência estão em aberto (OQ-08 em `01-visao-do-produto.md`).

## RNF-04 — Preservação e integridade do conteúdo

**Confirmado.** O usuário visitante espera encontrar sua única folha no mesmo navegador e dispositivo em visitas futuras, sem prazo de expiração definido pelo produto. Para contas, alterações online são salvas automaticamente e alterações offline ficam pendentes para sincronização. Ao sair com alterações não sincronizadas, a pessoa recebe um aviso; se escolher sair, essas alterações não são mantidas para sincronização posterior. A aplicação dessa regra à folha persistente de visitante está em aberto (OQ-01 em `01-visao-do-produto.md`).

Conflitos entre cópias offline não podem causar sobrescrita silenciosa. O produto preserva versões conflitantes e permite que a pessoa escolha qual manter.

## RNF-05 — Estado de salvamento compreensível

**Confirmado.** O estado deve distinguir conteúdo guardado no dispositivo, sincronização pendente e sincronização concluída. A pessoa precisa conseguir entender quando está offline e se as alterações chegaram à conta.

## RNF-06 — Limites da persistência local comunicados

**Confirmado.** A interface deve explicar que conteúdo sem conta depende dos dados locais do navegador/dispositivo e pode ser perdido quando esses dados são removidos ou o dispositivo é perdido. O armazenamento local não equivale a backup em conta.

## RNF-07 — Acesso à conta

**Confirmado.** O acesso usa Google e GitHub, sem senha própria do Folha no escopo definido. Detalhes de segurança, privacidade, retenção, recuperação de conta, tratamento de dados, visibilidade das folhas e exclusão de conta ainda precisam ser especificados antes da publicação (OQ-09 em `01-visao-do-produto.md`).

## RNF-08 — Interface clara

**Confirmado.** Ferramentas e opções devem ser identificáveis por ícone e nome no seletor. As barras laterais podem ser recolhidas e reabertas por um botão fixo e evidente, identificável por ícone e rótulo. Os controles de desfazer/refazer devem permanecer reconhecíveis em tamanho compacto no celular. A composição exata dos demais controles fixos está em aberto (OQ-05 em `01-visao-do-produto.md`).

## RNF-09 — Exportação

**Confirmado.** A exportação raster escolhida é PNG, com opção de fundo branco ou transparente e recorte feito pela pessoa. Resolução, dimensões máximas, fidelidade de fontes e comportamento para desenhos muito grandes estão em aberto (OQ-08 em `01-visao-do-produto.md`).

## RNF-10 — Decisões técnicas fora deste documento

Não estão escolhidos linguagem, framework, mecanismo de renderização, armazenamento local/remoto, provedor de backend, estrutura interna dos desenhos, estratégia de sincronização ou serviço de hospedagem. A implementação deve propor essas decisões depois de validar os requisitos e explicitar impactos relevantes.

## Critérios ainda não definidos

- **OQ-01:** aplicação da regra de saída com alterações não sincronizadas à folha local persistente de visitante.
- **OQ-02:** se e quando restaurar posição/zoom lembrados no mesmo dispositivo, considerando que ao abrir um desenho salvo todo o conteúdo é enquadrado.
- **OQ-03:** confirmação e aviso antes de apagar a folha local de visitante.
- **OQ-04:** comportamento da borracha sobre textos e formas.
- **OQ-05:** composição exata dos controles fixos por padrão.
- **OQ-06:** lista/quantidade de fontes, composição da paleta e valores concretos de opções visuais.
- **OQ-07:** duração e persistência do histórico de desfazer/refazer.
- **OQ-08:** matriz de navegadores e versões, tamanhos mínimos, metas quantitativas de desempenho, limites de tamanho para folhas, biblioteca, armazenamento e exportações, e requisitos/metas de acessibilidade.
- **OQ-09:** política de privacidade, visibilidade das folhas, retenção, exclusão e recuperação de conta, tratamento de dados, segurança e backup remoto.
- **OQ-10:** se e como uma pessoa autenticada cria uma folha nova online.
- **OQ-11:** destino da folha local após salvar na conta e resultado do cancelamento da autenticação.
- **OQ-12:** sincronização da preferência de tema entre dispositivos.
- **OQ-13:** proporção dos cartões da biblioteca móvel.
