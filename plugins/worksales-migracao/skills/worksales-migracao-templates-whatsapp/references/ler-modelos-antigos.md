# Como ler os modelos de mensagem antigos (v1.0)

Tente nesta ordem e pare no primeiro que funcionar. Nenhum caminho pede token no chat.

## 1. Pela WorkSales (Cenário A)
Se o número do WhatsApp já está conectado à WorkSales pela mesma conta de mensagens, os modelos aprovados já aparecem lá: leia com `whatsapp_template_catalog_read`. Nada a conectar.

## 2. Pelo sistema antigo
Se o cliente já preencheu a chave do sistema antigo no plugin, leia com `origem_templates` (Front, Kommo e Clint; RD Station, Pipedrive e Datacrazy não entregam modelos pela API). Testado no Front: traz nome, texto e canal de cada modelo. Respostas rápidas sem canal não são modelos da Meta: separe na triagem.

## 3. Pelo conector oficial da Meta
A Meta tem um conector próprio, "WhatsApp Business Tools", que entra com a conta do Facebook (botão de login, sem chave).
- Endereço: `https://mcp.facebook.com/whatsapp_business_tools`
- Como adicionar: o ChatGPT e o Codex estão entre os assistentes aceitos pela Meta. Siga o guia oficial: https://developers.facebook.com/documentation/mcp/connect-an-mcp-client
- Quem consegue: quem é **administrador do Meta Business** e do app de WhatsApp da empresa. Ainda está em teste e liberado aos poucos pela Meta; se der erro de permissão ou não aparecer, vá para o caminho 4.
- Use só para **ler**: listar e abrir modelos. Esse conector também cria, apaga e envia mensagens: nunca use essas ações na migração. Os modelos novos nascem como rascunho na WorkSales.
- Para conferir a conexão, peça a lista de empresas que a pessoa administra.

## 4. Pelo próprio cliente
Peça para abrir o Gerenciador do WhatsApp (business.facebook.com > WhatsApp > Modelos de mensagem) e mandar prints, ou copiar o texto de cada modelo que ainda usa. Para a triagem bastam nome, categoria, idioma, texto, variáveis e botões.

## Cenário B (copiar entre contas da mesma empresa)
A cópia em lote da Meta (`migrate_message_templates`) exige acesso técnico à conta. Faça só com o time técnico da WorkSales e com o ok do cliente. Sem isso, trate como Cenário C: recrie como rascunho na WorkSales o que vale a pena manter.
