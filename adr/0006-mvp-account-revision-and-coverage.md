# ADR 0006 · Revisão, cobertura e escrita da conta MVP

## Status

Decisão do incremento I1-A, derivada de D1–D3 e da especificação v0.2.

## Decisão

- Manter a conta em `accounts` e associar uma única conta pessoal BRL por titular em `mvp_accounts`. A chave composta garante titularidade e moeda. I1-A abre uma conta nova mediante confirmação explícita. A conta, a base confirmada e a revisão inicial 1 aparecem juntas. Uma conta própria antiga continua elegível para consulta com estado de base ausente. Adoção permanece bloqueada até verificar ownership, população e escritores.
- A base registra centavos assinados, início da cobertura T0 em UTC, zona IANA de referência, titular, instante do servidor e revisão inicial. O saldo é B0 mais entradas menos despesas com T0 ≤ ocorrência ≤ C, em que C é o instante da consulta. Ausência de base tem valor nulo. As comparações e a soma exata ocorrem no PostgreSQL em uma única consulta com a revisão e o corte. Os recursos novos transportam centavos e revisão em strings decimais.
- Cada escrita admitida que afete a conta financeira avança a revisão monotônica na mesma transação do efeito, da autoria e do recibo. Os locks seguem a ordem da chave idempotente, do titular quando há disputa de abertura, da conta e das dependências. A abertura usa a linha do titular e a chave única. Comandos futuros sobre conta existente devem bloquear a linha da conta e verificar a revisão esperada sob lock.
- No I1-A, o banco rejeita INSERT, UPDATE e DELETE de lançamentos da conta ativa. O POST legado mantém o replay anterior à escrita e rejeita novos efeitos nessas contas. A proteção também vale para instâncias antigas que usem o mesmo schema e SQL comum. Adoção e habilitação de um escritor exigem protocolo equivalente, proteção contra bypass e cobertura transacional. A aplicação deve usar um papel sem privilégios de DDL, TRUNCATE ou desativação de triggers em implantação.
- Contas, lançamentos e recibos do schema com ownership permanecem intactos no upgrade. A migração anterior de ownership não é caminho de atualização para bancos pré-ownership populados. Esse caso exige plano auditado separado.

## Verificação por requisito

| Critério | Implementação e evidência esperada |
| --- | --- |
| F01 · Propriedade | AuthGuard e filtros pelo principal; dois usuários por HTTP e teste de isolamento da geração no cliente |
| F02 · Conta e base | Prévia pura e confirmação transacional; PostgreSQL para bases assinadas, disputa, replay e upgrade |
| F04 · Saldo | Consulta única com limites inclusivos; PostgreSQL para ausência, zero, fronteiras e precisão |
| Q02/Q03 · Integridade | Recibo canônico, exclusão mútua e bloqueio do escritor legado; integração PostgreSQL e teste de reenvio em memória no iOS |
| Jornada iOS | Autenticação existente, formulário nativo de confirmação e leitura com estados explícitos; build, testes e fluxo HTTPS isolado |

## Extensão no I1-B

- O registro manual usa chave idempotente e revisão esperada. A API trava a conta própria. O trigger valida o início da cobertura, a hora do servidor, a moeda e o limite de centavos sob lock da conta MVP. O efeito avança a revisão e exige seu próprio recibo na confirmação pelo PostgreSQL.
- O POST legado mantém o contrato e o replay para contas convencionais. Novas escritas antigas e alterações diretas de movimentos na conta ativa permanecem bloqueadas pelo trigger. A habilitação de adoção legada continua condicionada à auditoria.
- O histórico devolve resumo, corte, revisão e até 50 registros em uma consulta. O cursor fixa o corte e usa ocorrência com microssegundos e UUID em ordem decrescente. Mudança de revisão invalida a paginação. Para contas legadas sem revisão MVP, a versão de leitura é derivada das versões das linhas e serve somente para detectar alteração entre páginas.


## Extensão no I5

- A base tem versões imutáveis. A abertura materializa a versão 1. Suspensão e correção avançam a mesma revisão da conta e condicionam o commit ao recibo canônico. A aplicação da versão atualiza a projeção vigente na mesma transação.
- As leituras apresentam saldo indisponível durante suspensão e recálculo indisponível quando o corte antecede o início vigente. As conferências preservam valores originais e identificam a base aplicável pela revisão da observação.
- Se o novo início cruza um dia sem hora, as cifras afetadas da prévia ficam indisponíveis até que o titular confirme uma hora dentro do intervalo original. A decisão usa o intervalo persistido e o relógio do servidor. A suspensão permite essa escrita auditada e protege a cobertura contra novas operações dependentes da base.

## Extensão · Importação OFX

- A prévia OFX vincula o documento exato, a revisão corrente, a cobertura, as identidades FITID e os candidatos de vínculo. Cada decisão elegível é explícita; vincular preserva o movimento existente e importar cria um movimento separado.
- A reserva durável congela a chave, a conta, o digest do documento, o token da prévia, a revisão observada ao validá-la e as decisões normalizadas antes dos efeitos. A confirmação reivindica essa reserva e valida novamente a revisão e as dependências sob o bloqueio da conta. Cada movimento importado ou vínculo avança uma revisão. O lote inteiro, as revisões, as identidades, as evidências e o recibo são confirmados atomicamente.
- Um rollback mantém a reserva e remove todos os efeitos do lote. Se outra escrita avançar a conta, a prévia original não pode confirmar. O titular pode consultar a reserva e fechá-la sem reter o arquivo; o encerramento sem efeito bloqueia o reenvio da mesma chave. Recibos de lotes já confirmados continuam reproduzíveis depois de alterações posteriores da revisão.
