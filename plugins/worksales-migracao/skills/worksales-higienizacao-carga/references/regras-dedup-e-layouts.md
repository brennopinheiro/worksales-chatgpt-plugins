# Regras de Deduplicação e Layouts de Carga (v1.0)

## Normalização de identidade (Brasil)
- **Telefone:** E.164 (`+55` + DDD 2 dígitos + 9 dígitos para celular). Unificar variantes com e sem o 9º dígito antes de deduplicar para não criar 2 contatos da mesma pessoa.
- **E-mail:** `trim()` + minúsculas.
- **Chave externa:** preservar `external_id` original em todo contato, Card e conversa para rastreabilidade e rollback.

## Regra de sobrevivência de campo
1. Registro com compra confirmada ou contrato ativo ganha.
2. Em empate, registro com mais campos preenchidos ganha.
3. Em empate, registro atualizado mais recentemente ganha.
4. Conflito de significado (ex.: donos diferentes em Cards ativos) vai para `conflitos.csv` com decisão humana.

## Layouts aceitos na WorkSales [FATO]
- **Contatos (`crm_import_contacts_start` ou painel `crm_import`):** `full_name`, `email` ou `phone` (+DDI), `company`, `owner_email`, `external_id`, `created_at`, `tags`, `campos`, `contatos_existentes` (`preserve`, `fill_empty`, `update`), `criar_cards`.
- **Cards (painel `crm_import`, tipo `deals`):** `external_id`, `contact_external_id` ou `contact_phone`, `source_pipeline`, `source_stage`, `status` (`open`, `won`, `lost`), `amount`.
- **Mensagens (painel `crm_import`, `kind: messages`):** `external_id`, `conversation_external_id`, `contact_external_id` ou `contact_phone`, `body`, `direction` (`inbound`/`outbound`), `sent_at` (ISO com fuso), `sender_name`.
- **Atenção:** linhas duplicadas por e-mail/telefone dentro do mesmo arquivo são puladas na importação. A ordem de carga é sempre: Contatos -> Cards -> Tarefas futuras -> Histórico/Mensagens.
