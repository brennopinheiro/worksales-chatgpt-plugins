# Origem: Front CRM (wts.chat, Helena, FlwChat)

O plugin já traz o conector do Front (servidor `front-crm`). Ele só funciona com a chave da conta Front do cliente.

## Como o cliente coloca a chave (nunca no chat)
1. No Front: Configurações > Integrações > gerar token. O token começa com `pn_`.
2. **Codex:** guardar o token na variável de ambiente `FRONT_API_TOKEN` antes de abrir o Codex (o técnico ajuda).
3. ChatGPT no navegador: não há como passar o token; usar a exportação em planilha (Caminho C).

Se o cliente colar o token no chat, siga a regra geral: não use, peça para revogar e gerar outro.

## Teste de conexão (Etapa 1)
Fazer uma leitura pequena: `get_crm_panel` (lista os funis). Leu: 🟢. Erro 401: 🟡, a chave está errada, vencida ou não está na variável `FRONT_API_TOKEN`. Ferramentas `front-crm` ausentes: 🔴, plugin desatualizado ou conector desligado.

## O que ler (só leitura)
| O que | Ferramenta |
| --- | --- |
| Funis (painéis) | `get_crm_panel`, `get_crm_panel_by` (etapas) |
| Campos do card, por funil | `get_crm_panel_by_custom-fields` |
| Motivos de perda, por funil | `get_crm_panel_by_lost-reason` |
| Cards | `get_crm_panel_card` (paginado), `get_crm_panel_card_by`, anotações em `get_crm_panel_card_by_note` |
| Contatos | `get_core_contact` (paginado), campos em `get_core_contact_custom-field` |
| Etiquetas | `get_core_tag` |
| Usuários e times | `get_core_agent`, `get_core_department` |
| Carteiras | `get_core_portfolio`, `get_core_portfolio_by_contact` |
| Canais e modelos de mensagem | `get_chat_channel`, `get_chat_template` |
| Chatbots e sequências | `get_chat_chatbot`, `get_chat_sequence` |
| Conversas (só se o cliente pedir) | `get_chat_session`, `get_chat_session_by_message` |

## Regras
- **Na migração, use só ferramentas que começam com `get_`.** Nunca chame `post_`, `put_` ou `delete_` no Front: elas criam, alteram, apagam e mandam mensagem de verdade.
- Leia paginado, com páginas pequenas no teste. O limite da API é de cerca de 1000 chamadas a cada 5 minutos por conta.
- Diferenças do Front: contato não tem dono (o dono vem da carteira); não há produto nem empresa (produto, se existir, é um campo do card); funis `MANAGEMENT` são de atendimento, não de vendas.
- **Painéis "Minhas tarefas" ficam fora.** O Front cria um para cada usuário; são listas pessoais, não funis. Não entram no de/para nem nas planilhas, e não contam no total de funis que você mostra ao cliente. Diga só quantos foram deixados de fora.
- Salve o que leu em `clientes/<slug>/02-origem/` como CSV datado, igual a um export, para o de/para e as planilhas de importação.
