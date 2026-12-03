# Design docs: Sistema de Webhooks de Notificação de Pedidos

Cópia de trabalho do repositório base do desafio "Da Reunião ao Documento: Design Docs Gerados por IA" (MBA Full Cycle). O enunciado
original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Há um Order Management System em produção (Node.js, TypeScript, Express, Prisma, MySQL) sem nenhum mecanismo de
notificação externa, e a transcrição de uma reunião de cerca de 55 minutos em que cinco pessoas decidiram como
construir webhooks de mudança de status de pedidos. Nada além da transcrição foi registrado.

A tarefa é transformar essa conversa e o código em um pacote de design docs (PRD, RFC, FDD, ADRs e um tracker de
rastreabilidade) que permita começar a implementar, sem inventar requisitos e sem promover a requisito o que foi
descartado ou adiado. Nenhum código da aplicação foi alterado.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|------------|-------|
| Claude (Opus), como coordenador | Escreveu o briefing de trabalho: processo exigido, entregáveis, regras e o verificador mecânico |
| Claude Code com modelo Sonnet, como executor (sessão não interativa) | Leu transcrição e código, fez a extração, escreveu e corrigiu os documentos, gerou o tracker e o verificador |
| Sub-agentes do Claude Code (ferramenta Agent) | Filtro de descartados e adiados; revisores adversariais de ADRs, RFC, FDD e PRD; auditor de rastreabilidade |
| Sub-agente Claude (Sonnet), só leitura e sem o contexto do executor, acionado pelo coordenador | Revisão independente de conteúdo da entrega |
| Scripts Python (escritos pela IA) | Geração do tracker a partir de um mapeamento item → origem e verificação mecânica |

## Workflow adotado

1. **Contextualização.** Leitura integral do enunciado, da `TRANSCRICAO.md`, de `prisma/` e de `src/`.
2. **Extração dirigida, antes de escrever.** Um sub-agente listou apenas o que **não** deveria virar requisito
   (prompt 1 abaixo). A partir dele e da leitura direta, cada fala relevante foi classificada (decisão, requisito
   funcional, não funcional, restrição, descartado, adiado ou em aberto, detalhe secundário) com `[hh:mm] Nome`. As
   lacunas, assuntos necessários que ninguém decidiu, ficaram em lista separada.
3. **Produção na ordem ADRs → RFC → FDD → PRD → Tracker → README.** Para cada documento: primeira versão e commit;
   revisão por um sub-agente com prompt próprio; correção e novo commit.
4. **Fronteiras entre documentos.** PRD fica em produto, RFC em arquitetura e questões em aberto, ADRs em uma decisão
   cada, FDD em implementação. Lacunas nunca viram decisão: no FDD são marcadas `[P]`, ligadas às questões `QA-n` do
   RFC ou listadas como propostas na seção 5.6.
5. **Rastreabilidade.** Os itens receberam IDs, e o tracker é gerado a partir de um mapeamento feito item a item.
6. **Verificação mecânica.** Um script, mantido fora do repositório, confere timestamps e falantes, caminhos de arquivo, proporções do tracker,
   seções obrigatórias, links e que `src/`, `prisma/`, `tests/` e a transcrição não mudaram.

## Prompts customizados

### Prompt 1: filtro negativo (descartado, adiado, em aberto)

```text
Você é um auditor de escopo. Leia por inteiro o arquivo TRANSCRICAO.md (reunião sobre um Sistema de
Webhooks de Notificação de Pedidos). Não modifique nenhum arquivo.

Sua ÚNICA tarefa é listar o que NÃO deve virar requisito. Ignore as decisões aprovadas.

Classifique cada item em exatamente uma categoria:
- DESCARTADO: proposta colocada na mesa e rejeitada (diga o motivo dito na reunião e o trade-off);
- ADIADO: ficou para fase futura ou para outro time;
- EM ABERTO: levantado e não decidido;
- LIMITAÇÃO ACEITA: restrição conhecida que o time aceitou conviver;
- LACUNA: assunto necessário para implementar que NINGUÉM decidiu na reunião (aqui é análise sua:
  marque claramente e diga qual fala torna a lacuna visível).

Para cada item: `[hh:mm] Nome` exatamente como na transcrição (a fala principal e, se houver, a que fecha o
descarte), uma frase, e "risco de vazamento": como uma IA descuidada transformaria isso em requisito.

Procure também armadilhas: números que não fecham entre si, falas que se contradizem e propostas que
alguém sugeriu e outra pessoa substituiu. Responda em português, em lista, sem introdução.
```

### Prompt 2: revisor do FDD no papel de quem vai codar

```text
Você é o desenvolvedor que vai implementar este FDD amanhã de manhã. Não modifique arquivos.
Leia TRANSCRICAO.md inteira, docs/FDD.md, docs/RFC.md, docs/adrs/ e TODO o código de src/, prisma/ e tests/.

1. Onde você travaria ou escreveria um bug seguindo o texto ao pé da letra? Simule: o SQL de seleção contra o
   schema Prisma proposto (nomes de colunas reais no MySQL, fuso, empates de createdAt), o bloqueio por pedido,
   o retry, o replay, a rotação, DELETE/desativação com eventos pendentes, shutdown, redação do Pino.
2. Confirme cada afirmação sobre o código existente no arquivo citado. Todo caminho de arquivo existe?
3. Contratos: >=4 endpoints com request, response e status codes coerentes entre si, com a matriz de erros e com
   os middlewares reais (o que validate() e error.middleware realmente devolvem).
4. Seções obrigatórias [lista do enunciado].
5. Marcação [D] x [P]: algum item marcado [D] que a reunião NÃO decidiu? Alguma invenção sem marca?
6. Contradições com a transcrição, o RFC ou os ADRs.

Lista numerada por gravidade, com trecho, motivo e correção concreta. Sem elogios.
```

### Prompt 3: auditor semântico do tracker

O verificador mecânico só confere se a fala existe; este prompt confere se ela sustenta a linha.

```text
Você é um auditor de rastreabilidade. Não modifique arquivos.
Leia TRANSCRICAO.md inteira, docs/TRACKER.md, os demais documentos de docs/ e o código citado.

1. Para CADA linha com Fonte=TRANSCRICAO: a fala daquele falante naquele minuto sustenta o resumo (ou, em linhas de
   proposta/risco/questão, torna o ponto visível)? Liste só as que não sustentam e indique a fala correta.
2. Para cada linha CODIGO: o arquivo mostra o que a linha diz?
3. O resumo da linha bate com o item de mesmo ID no documento?
4. Itens identificáveis dos documentos sem linha no tracker.
5. Consistência final entre PRD, RFC, FDD e ADRs (rotação, replay, ordering, 5 tentativas, autorização, 64 KB,
   códigos de erro, referências "QA-n").
6. Algo descartado ou adiado na reunião que aparece como requisito em qualquer documento.

Lista numerada, só problemas, com correção concreta.
```

Os blocos acima têm os caminhos abreviados e, no prompt 2, a lista de seções resumida.

## Iterações e ajustes

Foram **7 ciclos de revisão e correção** depois da extração: ADRs, RFC, FDD, PRD, dois de rastreabilidade e
consistência e uma revisão independente de conteúdo. O histórico de commits guarda as primeiras versões e as correções.

| Ciclo | O que a IA tinha gerado errado ou raso | O que mudou |
|-------|----------------------------------------|-------------|
| ADRs | Prometia ordem por pedido em um ADR e admitia em outro que o retry a quebra; supunha que uma URL `http` geraria `WEBHOOK_INVALID_URL`, mas `validate()` devolve `VALIDATION_ERROR`; afirmações imprecisas sobre o código; consequências genéricas | Ressalvas e riscos explícitos, solução para o código de erro, afirmações conferidas no código |
| RFC | Omitia o risco mais grave: não há vínculo usuário-customer e o registro público aceita `role: ADMIN`; sem SSRF; não notava que o prazo "fim de novembro" podia já ter vencido | Risco alto com proposta de bloqueio de deploy, tabela de alternativas refeita, questões em aberto ampliadas |
| FDD | Linha presa em `PROCESSING` travaria um pedido para sempre; SQL com relógio do banco; rotação concorrente invalidava a secret; id de DLQ para replay não exposto em lugar nenhum; itens marcados como decididos sem decisão | Recuperação de órfãs, relógio parametrizado, sequência de desempate, validação de destino, marcação `[D]`/`[P]` revisada |
| PRD | Uma questão aberta (contagem das tentativas) aparecia como fechada; replay não decidido virara critério de aceite; faltava o estado ativo/inativo; meta de latência impossível de medir | Ressalvas, requisito incluído, novas questões QA-13 e QA-14, critérios completados |
| Consistência | Rotação, replay e autorização descritos de formas diferentes entre os documentos | Alinhamento e marcas de proposta |
| Tracker | Linhas em que a fala existia mas sustentava só parte do resumo | Resumos encurtados ou fala trocada |
| Revisão independente | Propostas da IA tinham virado norma, algumas contra a reunião (ver abaixo) | Mecanismos removidos, propostas rebaixadas a questões ou riscos, tracker separando propostas |

### A revisão independente de conteúdo

Depois da entrega, um revisor sem o contexto de quem escreveu deu o veredito "apto com correções". Os ciclos
anteriores tinham marcado as propostas com `[P]`, mas várias estavam em fluxo, matriz de erros, critérios de aceite e
dependências, onde passam a valer como requisito. Parte das correções dos próprios ciclos 2 a 4 foi desfeita:

| Problema | Correção |
|----------|----------|
| O FDD construía uma garantia de ordem com bloqueio por pedido, quando a reunião registrou a ordem como limitação ([09:13] Larissa), e o bloqueio podia atrasar entregas em horas | Seleção simples por ordem de criação; a ordem no reenvio fica como questão (QA-7) e risco |
| Proteção contra SSRF virara fluxo, erro e critério; a reunião só exigiu `https` | Vira sugestão à revisão de segurança |
| "Bloqueio de deploy" e mudança no registro de usuários contrariavam o "por enquanto sim" de [09:37] Sofia | Fica como risco com mitigação sugerida |
| Recusa de nova rotação e formato da assinatura dupla apareciam como comportamento definido | Movidos para a questão QA-8 |
| RFC longo e com detalhe de implementação; PRD com caminhos de arquivo | RFC só com QA-1 a QA-8 (as demais viraram propostas no FDD); PRD em linguagem de produto |
| O tracker contava propostas como itens vindos da transcrição | Tipo `Proposta`, e o mínimo de 70% de `TRANSCRICAO` passou a ser medido sem elas |

Dois pontos que a reunião deixou ambíguos continuam abertos de propósito: se as "5 tentativas" incluem o envio
original (RFC QA-6) e como assinar durante as 24 h de rotação (QA-8).

Um tropeço do próprio processo: a primeira rodada do auditor de rastreabilidade encontrou o tracker vazio, porque o
comando que o geraria havia sido bloqueado. A auditoria linha a linha foi repetida depois da geração.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [docs/PRD.md](docs/PRD.md): problema, escopo e métricas.
2. [docs/RFC.md](docs/RFC.md): proposta, alternativas e **questões em aberto que precisam de decisão**.
3. [docs/adrs/](docs/adrs/), as decisões:
   - [ADR-001: Outbox no MySQL](docs/adrs/ADR-001-outbox-no-mysql.md)
   - [ADR-002: Retry com backoff e DLQ](docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dlq.md)
   - [ADR-003: HMAC-SHA256 com secret por endpoint](docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md)
   - [ADR-004: At-least-once com X-Event-Id](docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md)
   - [ADR-005: Worker separado em polling](docs/adrs/ADR-005-worker-separado-em-polling.md)
   - [ADR-006: Reuso dos padrões do projeto](docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
   - [ADR-007: Snapshot do payload e filtro na inserção](docs/adrs/ADR-007-snapshot-do-payload-e-filtro-na-insercao.md)
4. [docs/FDD.md](docs/FDD.md): fluxos, contratos, erros, integração com o código e critérios técnicos.
5. [docs/TRACKER.md](docs/TRACKER.md): origem de cada item.

A transcrição que serviu de fonte está em [TRANSCRICAO.md](TRANSCRICAO.md).
