---
name: worksales-execucao-assistida
description: 'Monta na conta WorkSales o que foi aprovado (pipelines, etapas, campos, motivos de perda) e carrega os dados em ondas seguras: 1 registro, piloto pequeno, carga total e o que entrou no último dia. Sempre mostra a prévia e espera o sim do cliente. Use quando o cliente disser "pode criar na WorkSales", "vamos importar", "subir os contatos", ou quando o desenho e os arquivos limpos estiverem aprovados.'
---

# WorkSales Migração: Execução Assistida (v1.0)

> **Plataforma: ChatGPT.** Onde esta skill mandar criar ou atualizar arquivos em `clientes/<cliente>/` (como o `00-estado.yaml`), gere o arquivo e entregue para o cliente baixar, pedindo que ele o guarde nos arquivos do projeto do ChatGPT dedicado à migração. Para retomar ("onde paramos?"), leia o `00-estado.yaml` dos arquivos do projeto ou peça que o cliente anexe a versão mais recente. Detalhes em `worksales-migracao-orquestrador/references/estado-no-chatgpt.md`.

## Como conduzir a conversa
**Onde estamos:** Etapa 5 · Montar e carregar.

**Abra assim:** "Agora sim vamos mexer na WorkSales. Primeiro monto a estrutura, depois testo com 1 contato, depois um grupo pequeno e só então todo mundo. A cada passo eu te mostro o que vou fazer e só sigo com o seu sim."

**Pergunte, uma por vez:**
1. Confirma que as automações e disparos estão desligados durante a carga? (Assim ninguém recebe mensagem por engano.)
2. Quem do time pode olhar o contato de teste na tela e me dizer se está certo?
3. Qual é a data e hora do corte? (Tudo que entrar no sistema antigo depois disso vai no último lote.)

**Quem decide:** O cliente aprova cada prévia e o resultado do piloto. O CS acompanha na call o teste de 1 registro e o piloto, e confere os números com o cliente.

**Traduza os termos quando aparecerem:**
- **Prévia**: o resumo do que vai mudar, antes de mudar.
- **Piloto**: um grupo de 50 a 200 registros, incluindo os casos mais difíceis, para testar antes do todo.
- **Delta**: o que entrou no sistema antigo entre o corte e a virada.

**Feche assim:** Após cada onda, diga o que entrou, o que ficou de fora e por quê, em números, e qual é a próxima onda.

### Regras de conversa (valem em toda a jornada)
- **Chave, token ou senha nunca passam pelo chat.** Se o cliente colar uma, não use nem teste: avise que ela ficou exposta, peça para revogar e gerar outra, e ofereça o conector com login (botão Conectar) ou a exportação em planilha. Chave de API nunca entra nesta conversa: só o time técnico da WorkSales usa chave, fora do ChatGPT.
- Fale com o cliente em português simples, como um consultor paciente. Explique o porquê de cada passo em uma frase.
- Faça uma pergunta por vez e dê um exemplo de resposta. Se a pessoa não souber, ofereça a opção mais comum e siga.
- Nunca mostre nome de ferramenta, comando, código interno ou nome de gate. Fale do efeito: "vou ler seus pipelines", "salvei o desenho na pasta do projeto".
- Antes de qualquer mudança na WorkSales, mostre a prévia em palavras simples e espere um "sim" claro para aquela prévia.
- Ao abrir e ao fechar, diga onde o projeto está no mapa da jornada (veja a skill `worksales-migracao-orquestrador`).
- **Modo call:** se o CS ou especialista disser que está em call com o cliente, entregue uma pauta curta com as decisões que precisam sair da call, registre quem decidiu e siga com o cliente depois.
- Registre cada aprovação do cliente no estado do projeto com nome e data. Aprovação é a pessoa dizer, por escrito no chat, que concorda.

## Base no playbook
As regras completas, exemplos e exceções estão na skill `worksales-playbook-crm`. Antes de decidir ou explicar algo desta etapa, abra nela: `references/cap15-migracao.md`, `references/cap14-checklist-implantacao.md`, `references/cap03-regras-colunas.md`, `references/cap07-ciclo-de-vida.md`. Se um resumo desta skill divergir do playbook, vale o playbook.

## Objetivo e quando usar
Criar a estrutura aprovada na WorkSales via MCP (sempre com prévia, aprovação explícita e releitura de prova) e conduzir a carga de dados em ondas seguras (1 registro -> piloto -> carga total -> delta da virada). Use na Fase 5, após `planta_aprovada` e `regras_limpeza_aprovadas`.

## Pré-requisitos e entradas
- `01-planta-casa-nova/` aprovada, `04-carga/` e `04-carga/manifesto-carga.yaml`.
- Confirmação verificada de que todas as automações, sequências, campanhas e agentes estão **desligados**.
- Export de backup do estado atual da conta WorkSales de destino salvo em `05-execucao/`.

## Passo a passo executável
1. **Checklist pré-carga:** consultar `worksales_painel_consultar` (`list_automations`) e `crm_data_export` para provar automações desligadas e guardar backup do destino.
2. **Criar estrutura antes dos dados (uma prévia por bloco, com ok explícito):**
   - Pastas e pipelines: `crm_pipeline_folder_save`, `crm_pipeline_structure_save`, `crm_pipeline_stages_propose` (conferindo `journey_stage` sem `pagamento` e sem regressão).
   - Motivos de perda: `crm_loss_reason_create`.
   - Campos personalizados de Contato e de Card: `crm_custom_field_create` (`entity_type: "contact"` ou `"deal"`) e `crm_custom_field_save`.
   - Distribuição (somente se aprovada na planta): `crm_distribution_pipeline_save` e `crm_distribution_team_rules_save`.
3. **Reler tudo pelo MCP para provar que ficou como pedido:** chamar `crm_pipeline_read`, `crm_pipeline_setup_read`, `crm_account_catalog_read` e `worksales_painel_consultar` (`field_catalog_context`). Comparar item a item com a planta e fechar o gate `estrutura_criada`.
4. **Teste de 1 registro:** carregar 1 contato + 1 Card completo (via `crm_import_contacts_start` ou importação em massa `crm_import` do painel com `preview-contacts`) e conferir cada campo, vínculo e etapa na tela.
5. **Piloto (50 a 200 registros com casos feios):** rodar piloto cobrindo duplicado, sem dono, cliente que também é lead e grafia atípica. Acompanhar via `crm_import_read`, registrar linhas ignoradas/erros em `05-execucao/log-execucao.md` e fechar gate `piloto_aprovado`.
6. **Carga total em lote na ordem:** Empresas (se houver) -> Contatos -> Privacidade/opt-outs (`crm_contact_privacy`) -> Cards -> Tarefas futuras -> Histórico/Mensagens. Nunca migrar registro a registro em volume.
7. **Delta da virada:** rodar o lote final com o que entrou na origem entre o corte e o Dia D.

## Regras invioláveis
- **Leitura é livre; NUNCA chamar `worksales_confirmar` ou `worksales_painel_confirmar` sem aprovação explícita do usuário para aquela prévia específica.**
- Sempre reler pelo MCP após cada mudança aplicada para comprovar o resultado.
- Nunca usar `worksales_painel_consultar` com `command` de escrita em `tag_organization`, `tag_categories`, `tag_naming`, `form_themes` ou `form_folders`.
- Nunca usar `remove_unlisted` em `crm_pipeline_structure_save` sem aprovação específica.
- Nenhuma automação, sequência, campanha ou mensagem ativa durante a carga.

## Critérios de aceite (Definition of Done)
- Cliente recebeu o resumo desta etapa em linguagem simples e sabe qual é o próximo passo.
- Backup pré-carga salvo e automações confirmadas desligadas.
- Estrutura criada, relida pelo MCP e idêntica à planta (gate `estrutura_criada`).
- Teste de 1 registro e piloto validados (gate `piloto_aprovado`).
- Carga total e delta concluídos com `05-execucao/log-execucao.md`, ids de importação e relatório de linhas ignoradas salvos.

## Próxima skill recomendada
- Após o piloto e após a carga total: `worksales-validacao-golive` (2.7).
