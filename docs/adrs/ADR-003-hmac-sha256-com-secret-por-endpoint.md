# ADR-003: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period

## Status

Aceito ([09:22] Sofia). Sujeito à revisão de segurança antes do deploy ([09:46] Sofia).

## Contexto

Eventos com dados de pedidos sairão da nossa infraestrutura. O cliente precisa confirmar que a requisição veio da
plataforma e que o payload não foi adulterado ([09:19] Sofia). Já houve cliente que vazou uma secret em log da própria
aplicação ([09:22] Diego).

## Decisão

- Assinar o **corpo do request** com **HMAC-SHA256** e enviar a assinatura no header `X-Signature`.
- **Uma secret única por endpoint de webhook**, gerada pela plataforma e devolvida na criação ([09:31] Marcos).
- Secret **rotacionável pela API**; após a rotação, a anterior continua válida por **24 horas** e depois morre.

Complementam a decisão, como requisitos (não como decisões arquiteturais próprias): URL obrigatoriamente `https`
([09:23] Sofia).

## Alternativas Consideradas

### Secret global da plataforma
Gestão trivial: uma variável de configuração. **Descartada**: se vazar uma, vaza tudo ([09:21] Sofia).

### Somente TLS, sem assinatura
Alternativa plausível, não debatida na reunião. TLS protege o transporte, mas não prova ao cliente que quem chamou o
endpoint dele foi a plataforma. Não atende o requisito de [09:19] Sofia.

## Consequências

### Positivas
- Autenticidade e integridade verificáveis com bibliotecas disponíveis em qualquer stack ([09:20] Sofia); do nosso
  lado basta o módulo `crypto` do Node.
- O vazamento de uma secret afeta um único endpoint.
- O grace period permite rotacionar sem derrubar a integração, desde que o envio nesse intervalo continue verificável
  com a secret antiga (mecanismo a definir).

### Negativas e trade-offs
- HMAC é simétrico: a secret precisa ser **recuperável** pelo worker, logo não pode ser guardada como hash (como se
  faz com senha em `src/modules/users/user.service.ts`). Proteção em repouso é ponto para a revisão de segurança.
- Os caminhos de redação de `src/shared/logger/index.ts` não cobrem secrets de webhook; precisam ser ampliados.
- Durante o grace period há duas secrets válidas, e a reunião **não definiu** como o envio assina nesse intervalo.
  Questão em aberto para a revisão de segurança.
- Se o motivo da rotação for vazamento, a secret comprometida ainda vale por até 24 h; revogação imediata e nova
  rotação nesse intervalo são questões em aberto.
- A assinatura cobre o corpo, não o header `X-Timestamp`: sozinho, ele não garante proteção contra replay.
