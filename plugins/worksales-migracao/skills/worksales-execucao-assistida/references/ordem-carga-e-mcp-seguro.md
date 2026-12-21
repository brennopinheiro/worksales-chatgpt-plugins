# Ordem de Carga e Mapa Seguro de MCP (v1.0)

## Sequência rígida de execução
1. Backup do destino + provar automações desligadas (`list_automations`).
2. Estrutura: usuários/times -> pastas e pipelines -> etapas (`journey_stage` crescente, sem `pagamento`) -> motivos de perda -> campos Contato e Card -> tags.
3. Releitura de prova pelo MCP (`crm_pipeline_read`, `crm_pipeline_setup_read`, `crm_account_catalog_read`, `field_catalog_context`).
4. Teste de 1 registro completo (contato + Card).
5. Piloto de 50 a 200 registros com casos de borda.
6. Carga total: Contatos -> Opt-outs (`crm_contact_privacy`) -> Cards -> Tarefas futuras -> Histórico/Mensagens.
7. Delta da virada.

## Ferramentas de estrutura (todas devolvem prévia + `approval_id`)
- `crm_pipeline_folder_save`, `crm_pipeline_structure_save`, `crm_pipeline_stages_propose`
- `crm_loss_reason_create` (só dono/admin)
- `crm_custom_field_create` (`entity_type: "contact"` ou `"deal"`), `crm_custom_field_save`
- `crm_distribution_pipeline_save`, `crm_distribution_team_rules_save`
- Confirmação: `worksales_confirmar` (somente após ok explícito do usuário).

## Dados em lote
- MCP: `crm_import_contacts_start` + monitoramento em `crm_import_read`.
- Painel (`crm_import`): `contacts`, `deals`, `messages`, `fields`, `tags` em 3 passos (create, stage até 100 linhas, confirm) com `preview-contacts` e `preview-messages`. Operado por Dono ou Admin.

## Bloqueios de segurança
- Jamais passar `command` de escrita para `worksales_painel_consultar` em `tag_organization`, `tag_categories`, `tag_naming`, `form_themes` ou `form_folders`.
- Jamais usar `remove_unlisted: true` sem autorização explícita.
