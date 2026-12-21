# Acesso ao sistema de origem, por sistema

Regra: conector oficial com login substitui a chave de API. Na migração, a origem é sempre tratada como somente leitura, mesmo que o conector permita escrever.

| Sistema | Caminho A · Conector com login | Caminho B · Chave (só time técnico WorkSales, fora do ChatGPT) | Caminho C · Planilha |
| --- | --- | --- | --- |
| HubSpot | MCP remoto oficial com OAuth | Private App com escopos só de leitura | Export CSV de contatos, empresas e negócios |
| ActiveCampaign | MCP oficial (URL da conta em Configurações > Developer) | URL da conta + API Key de um usuário só para a migração | Export de contatos |
| Pipedrive | MCP e conector oficial com OAuth | Token de API de um usuário | Export de negócios e pessoas |
| RD Station | MCP divulgado pela RD Station | Se o MCP não expuser o dado necessário | Export CSV |
| Typeform | MCP oficial | Recurso não coberto pelo MCP | Export das respostas em CSV |
| Tally | MCP oficial (beta), `https://api.tally.so/mcp`, OAuth | API key quando o host não suportar OAuth | Export das respostas |
| Meta / WhatsApp | WhatsApp Business Tools MCP, `https://mcp.facebook.com/whatsapp_business_tools`, OAuth | Token de System User com permissão mínima | Export do catálogo de templates |
| Front CRM (wts.chat, Helena) | Já vem no plugin: no Codex, token em `FRONT_API_TOKEN`. Ver `origem-front-crm.md` | Mesmo token, na variável `FRONT_API_TOKEN` | Export de contatos e cards |
| Outro CRM ou planilha | Verificar se há plugin ou app no diretório de plugins do ChatGPT | Avaliar com o técnico | Export de contatos, negócios, etapas, campos e tags |

## Exports mínimos pedidos no Caminho C
Contatos (com telefone, e-mail, dono e data de criação), negócios/cards (com pipeline, etapa, valor, dono e status), lista de pipelines e etapas, lista de campos personalizados, lista de tags com contagem de uso, lista de quem pediu para não receber mensagens. Guardar sem editar em `clientes/<slug>/02-origem/`, com a data no nome do arquivo.

Fonte: guia de setup do plugin (Parte 1). Antes de afirmar que um conector existe no host do cliente, confirmar que as ferramentas dele aparecem na sessão.
