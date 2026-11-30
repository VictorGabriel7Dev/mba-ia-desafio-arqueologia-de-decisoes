# ADR-009: Anexos no S3 com download por URL pré-assinada

## Metadados

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca, Juliana Prado
- **Evidências:**
  - Commits: `72295a3` ("feat: disco s3 e serviço s3 local no compose"), `1eec607` ("feat: anexos no s3 com url temporária"), `220dd2e` ("chore: comando para migrar anexos locais para o s3")
  - Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml` (serviço `s3`)
  - Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-11 e 2021-08-18)
- **Relações:**
  - **depends on** [ADR-008](ADR-008-infra-aws-multiplas-instancias-atras-de-lb.md)

## Contexto

Com a segunda instância da aplicação atrás do balanceador
([ADR-008](ADR-008-infra-aws-multiplas-instancias-atras-de-lb.md)), a recepção reclamou que "o
anexo sumiu": um exame subido de manhã dava 404 ao ser aberto, de forma intermitente ("uma vez
sim, uma vez não"). A causa: os anexos iam para storage/app/anexos (disco local), no disco local do servidor;
o upload caía numa instância e o download, na outra (`contexto/slack/arquitetura.md`, 2021-08-10).

## Opções consideradas

1. **Guardar anexos no S3, com download por URL pré-assinada temporária** (escolhida). "Anexos vão
   pro S3. Download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. O arquivo
   nunca fica público" (Rafael, 2021-08-10). O bucket é criado com bloqueio de acesso público e
   criptografia, e uma role só com `put`/`get` (Thiago).
2. **Disco compartilhado entre as instâncias (ex.: NFS)** - *não registrado nas fontes.*
   > **Needs Input:** as fontes não discutem um armazenamento compartilhado em bloco/arquivo como
   > alternativa ao S3. Não há como afirmar que foi avaliado e descartado.

## Decisão

Migrar os anexos para o S3 (disco `s3` em `config/filesystems.php`). O upload grava no bucket por
`tenant`/agendamento (`app/Anexos/ArmazenamentoAnexos.php`); o download deixa de servir os bytes
pelo Laravel e passa a redirecionar para uma URL pré-assinada do próprio S3, válida por poucos
minutos (`AnexoController::show` → `redirect()->away($armazenamento->urlTemporaria($anexo))`). Em
desenvolvimento, um serviço S3 local no `docker-compose.yml` faz as vezes do bucket. Um comando
copiou os arquivos já existentes do disco local para o S3 (commit `220dd2e`; ~41 mil arquivos,
slack 2021-08-18).

## Consequências

**Positivas**
- O anexo deixa de depender de qual instância atendeu o upload: upload e download funcionam
  alternando instâncias (verificado, slack 2021-08-18).
- O arquivo nunca é público; o acesso é por URL temporária assinada, com expiração curta.

**Negativas**
- Dependência de um serviço de object storage externo e do relógio/assinatura das URLs.
- O `docs/ARQUITETURA.md` (2019) ficou desatualizado: ele ainda descreve os anexos "no disco local
  do servidor, em storage/app/anexos (disco local)" e o download "pelo Laravel". O retrato atual está no
  [HLD](../HLD.md).
