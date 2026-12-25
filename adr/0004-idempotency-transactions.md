# ADR 0004 - Idempotency for Transactions

## Status

Accepted and implemented in the authenticated transaction API.

## Decision

Each logical `POST /transactions` operation uses a stable UUID `Idempotency-Key`, stable complete payload (including `clientMutationId`), deterministic request hashing, and an atomic PostgreSQL transaction. Idempotency keys are scoped by authenticated user.

Identical persisted requests replay the canonical response. A different payload with the same user and key returns `409 Conflict`.

Concurrency of the first write for a new key requires explicit test coverage and validation evidence.

The backend implementation and its concurrency evidence remain the source of truth for locking details and deployment status.

## Adendo · Escritas da conta MVP

O namespace permanece único por usuário, inclusive entre recursos antigos e novos. O hash da abertura MVP inclui versão de canonização, operação, escopo do titular autenticado e payload normalizado. Os hashes e recibos de transações existentes continuam legíveis.

Após autenticar e validar o envelope, adquirir o mesmo lock transacional por usuário e UUID normalizado. Um recibo compatível é reapresentado antes de verificar a revisão ou a existência de conta ativa. Um hash incompatível retorna 409. A espera por locks na operação MVP é limitada. Timeout, perda da resposta ou 5xx deixam o resultado incerto. A tentativa continua com a mesma chave e os mesmos dados. Nenhum TTL automático se aplica aos recibos do MVP.

Abrir a conta, confirmar a base e persistir a resposta canônica são uma única transação. A API responde após commit. Os demais comandos sobre a conta devem aplicar a fronteira do [ADR 0006](0006-mvp-account-revision-and-coverage.md).

O I1-B aplica o mesmo namespace ao registro manual. O hash v1 inclui operação, titular, conta, revisão esperada e dados enviados. O recibo devolve o ID do movimento e a revisão confirmada. Ele é reapresentado antes de consultar a revisão atual. O iOS grava o corpo HTTP já codificado e a chave antes do primeiro POST de abertura ou de registro. A confirmação ou a rejeição definitiva encerra a intenção. Uma resposta ambígua preserva a intenção para o mesmo titular e ambiente.

## Adendo · Lotes OFX

Cada lote usa o mesmo namespace durável. `POST /mvp/ofx-imports/reserve` registra a chave, a conta, o digest do documento OFX, o token da prévia, a revisão da conta observada ao validar a prévia e as decisões normalizadas antes de executar efeitos. O arquivo original não é persistido. Para manter clientes anteriores, `POST /mvp/ofx-imports/confirm` cria essa reserva automaticamente quando o cliente ainda não a enviou.

A reserva e sua evidência assinada são confirmadas separadamente dos efeitos financeiros. A confirmação reivindica a mesma reserva e, em uma transação PostgreSQL única, grava movimentos, vínculos, revisões, identidades e recibos. Um rollback preserva a reserva e reverte todos esses efeitos. A revisão congelada vincula a reserva ao token validado; qualquer mudança antes da confirmação faz a prévia original falhar fechada sem remover a reserva. Um recibo confirmado é reproduzido antes da validação da revisão atual. O cliente consulta `GET /mvp/ofx-imports/intents` e pode encerrar a reserva sem o arquivo em `POST /mvp/intents/close`. `closed_no_effect` é terminal e impede um novo envio com a mesma chave.

A listagem genérica de intenções continua omitindo operações OFX, porque clientes anteriores não restauram seus termos. A rota específica retorna somente os lotes OFX não reconhecidos, sob o titular e ambiente autenticados.
