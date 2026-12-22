# Manual do cliente · Migração para a WorkSales com o ChatGPT e o Codex

Este manual mostra, passo a passo, como instalar o assistente de migração da WorkSales. Leva uns 15 minutos. Faça um passo de cada vez.

> Usa o Claude? Veja o [Guia de instalação](https://github.com/brennopinheiro/worksales-chatgpt-plugins/blob/main/GUIA-DE-INSTALACAO.md).

## O que o assistente faz

Ele leva a sua operação comercial para a WorkSales com você, do começo ao fim, em português simples e uma pergunta por vez:

1. **Entende a sua operação atual.** Conecta no CRM que você usa hoje e lê funis, etapas, campos, etiquetas, usuários, produtos, origens dos leads e motivos de perda. Registra tudo em documentos e planilhas numa pasta do seu computador.
2. **Desenha como fica a sua operação na WorkSales.** Você escolhe: levar do jeito que está ou melhorar com as boas práticas do Playbook de CRM. Ele entrega o de/para (para onde vai cada coisa), os funis e as etapas, o plano de campos, o plano de etiquetas, os motivos de perda, os times e a distribuição de leads.
3. **Faz o setup da sua operação na WorkSales:** cria funis, etapas, campos, etiquetas, motivos de perda e times, e cadastra o que a WorkSales precisa saber da empresa (produtos com preço, público, tom de voz e regras de atendimento). Sempre com uma prévia e o seu "sim".
4. **Prepara as planilhas de carga para a importação:** contatos, negócios (cards), etiquetas, campos e histórico de conversas, já limpos. Você sobe aos poucos e ele confere cada lote.
5. **Cuida do resto:** WhatsApp e canais, modelos de mensagem do WhatsApp, formulários, automações e robôs (ManyChat, n8n, Make) e agentes de IA, com base de conhecimento e instruções prontas para testar.
6. **Vira a chave com você** e acompanha as primeiras semanas.
7. **Tira dúvidas de CRM** a qualquer hora.

**Onde ficam os seus dados:** o sistema antigo é lido pelo conector do plugin, com a chave do próprio sistema; o conector só repassa a informação, não guarda a chave nem os dados e nunca altera nada lá. Documentos e planilhas ficam no seu computador. A WorkSales só recebe o que você aprovar.

Na primeira conversa, ele mesmo explica tudo isso. Para ver de novo, escreva **o que você faz?**.

## Qual usar: Codex ou ChatGPT?

|                       | Codex (recomendado)          | ChatGPT no navegador                                         |
| --------------------- | ---------------------------- | ------------------------------------------------------------ |
| Onde fica o andamento | Numa pasta do seu computador | Num projeto do ChatGPT, com arquivos que você baixa e guarda |
| Lê o Front direto     | Sim, com a chave do Front    | Não, use planilha                                            |

## Antes de começar

- [ ] O seu login da WorkSales, de preferência de administrador.
- [ ] O nome do sistema que você usa hoje (Front, HubSpot, RD Station, Pipedrive, Kommo, planilha...).
- [ ] **No Codex:** uma pasta nova no computador só para a migração. Exemplo: `Migração WorkSales`.
- [ ] **Conta de empresa (Business ou Enterprise):** o administrador precisa liberar plugins.

## Passo 1 · Instalar o assistente

**No Codex:**

1. Abra o Codex na pasta `Migração WorkSales`.
2. No terminal, rode: `codex plugin marketplace add brennopinheiro/worksales-chatgpt-plugins`
3. Instale o **worksales-migracao** em **Plugins**.

**No ChatGPT:**

1. Abra **Plugins** e procure **WorkSales Migração**. Se não aparecer, o seu especialista WorkSales envia o caminho.
2. Clique em **Instalar**.

## Passo 2 · Conectar a WorkSales

Ao instalar, ele pede para conectar a WorkSales. Entre com o seu login e autorize. Você não copia nenhuma chave.

Se pulou essa parte: abra **Plugins**, entre em **WorkSales Migração** e clique em **Conectar**.

## Passo 3 · Conectar o seu sistema antigo

Veja na tabela da seção **"Como conectar o seu sistema antigo"**, mais abaixo, qual é o caminho do seu sistema.

**Vem do Front, Kommo, Clint, Datacrazy ou RD Station CRM?** No Codex, o conector já vem no assistente. Só falta a chave:

1. Gere a chave no seu sistema (o caminho de cada um está na tabela mais abaixo).
2. Peça ao seu técnico para guardar a chave no computador, na variável do seu sistema: `FRONT_API_TOKEN`, `KOMMO_API_TOKEN` (e `KOMMO_SUBDOMINIO`), `CLINT_API_TOKEN`, `DATACRAZY_API_TOKEN` ou `RDSTATION_API_TOKEN`.
3. Feche e abra o Codex.

No ChatGPT pelo navegador, use a exportação em planilha.

> **Nunca cole a chave na conversa.**

## Passo 4 · Só no ChatGPT: criar um projeto

1. Crie um **projeto novo** com o nome `Migração WorkSales · [sua empresa]`.
2. Abra **todas** as conversas da migração dentro dele.
3. Quando o assistente entregar um arquivo (como o `00-estado.yaml`), **baixe e adicione aos arquivos do projeto**, no lugar da versão anterior.

## Passo 5 · Testar

Escreva **testar conexões**. O assistente responde com um sinal para cada item:

- 🟢 **Verde:** tudo certo.
- 🟡 **Amarelo:** falta um detalhe. Ele diz qual.
- 🔴 **Vermelho:** não conectou. Ele mostra o caminho mais simples.

O teste só lê. Nada muda na WorkSales nem no seu sistema antigo.

## Passo 6 · Começar

Escreva **quero começar minha migração para a WorkSales**. Para retomar outro dia: **onde paramos?**.

Para a WorkSales conhecer a sua empresa (produtos, preços, público e regras), escreva **cadastrar minha empresa**. O assistente junta quase tudo sozinho e só pergunta o que faltar. Se você usa outro assistente de IA há tempo, ele te dá um texto pronto para colar lá e trazer o que aquele assistente já sabe.

Quer só levar a operação do jeito que está hoje, sem redesenhar? Escreva **quero importar do jeito que está**.

## Como conectar o seu sistema antigo

Primeiro, ache o seu sistema na tabela. Depois siga a coluna **O que fazer**.

| Seu sistema | Tem conector? | O que fazer |
| --- | --- | --- |
| **Front** (wts.chat, Helena) | Sim, só no Codex | Gere a chave em **Ajustes > Integrações > Integração via API > Novo** e siga o Passo 3. |
| **HubSpot** | Sim, oficial | Abra [o HubSpot no ChatGPT](https://chatgpt.com/plugins/hubspot), clique em **Conectar** e entre com a sua conta. Um Super Admin do HubSpot instala primeiro. [Ajuda](https://knowledge.hubspot.com/integrations/connect-your-hubspot-account-to-chatgpt) |
| **Pipedrive** | Sim, oficial | Abra [o Pipedrive no ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ad0b95f0a5481919d299d60b62ece32) e clique em **Conectar**. [Ajuda](https://support.pipedrive.com/article/mcp-chatgpt) |
| **ActiveCampaign** | Sim, oficial | Siga [o passo a passo do ActiveCampaign](https://developers.activecampaign.com/page/connect-chatGPT). Precisa ser administrador. |
| **Salesforce** | Sim, oficial | Procure **Salesforce** em Plugins e clique em **Conectar**. |
| **RD Station CRM** | Sim, só no Codex | Gere a chave em **seu nome > Perfil > Token da instância** e siga o Passo 3. Ou siga [o passo a passo da RD Station](https://www.rdstation.com/inteligencia-artificial/chatgpt/). |
| **Zoho CRM, Bitrix24** | Oficial, mas só com configuração técnica | Peça ajuda ao técnico ou use a planilha. |
| **Kommo** | Sim, só no Codex | Um administrador gera a chave em **Configurações > Marketplace de integrações > Criar integração > Privada > Gerar token de longa duração**. Siga o Passo 3. |
| **Clint** | Sim, só no Codex (plano Elite) | Um administrador copia a chave em **Conta > API**. Siga o Passo 3. |
| **Datacrazy** | Sim, só no Codex | Crie a chave em **Configurações > Chaves de API**. Siga o Passo 3. |
| **Ploomes, Agendor, PipeRun, Moskit, Nectar** ou outro | Não tem conector | Use a **planilha** (abaixo). |

> Use sempre um usuário que **só lê**, se o seu sistema permitir. Alguns conectores pedem plano pago do ChatGPT.

**Planilha (serve para qualquer sistema):** exporte do seu sistema os contatos, os negócios (com etapa, valor e dono), os funis e etapas, os campos personalizados, as etiquetas e a lista de quem não quer receber mensagens. No Codex, coloque os arquivos na pasta da migração; no ChatGPT, anexe no projeto. Sem editar.

## As 3 regras de ouro de segurança

1. **Nunca cole senha ou chave na conversa.** Se colar sem querer, apague essa chave no sistema antigo e gere outra.
2. **No sistema antigo, só permissão de leitura.**
3. **Depois da virada, desconecte o que foi temporário.**

## Problemas comuns

| O que aconteceu                              | O que fazer                                                                                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Não encontro Plugins ou o WorkSales Migração | Conta de empresa: peça ao administrador do ChatGPT para liberar.                                                         |
| O teste deu vermelho na WorkSales            | Em Plugins > WorkSales Migração, clique em Conectar e entre na conta certa.                                              |
| O teste deu amarelo no Front                 | A chave está errada ou vencida, ou o Codex não foi reaberto. Gere outra e repita o Passo 3.                              |
| O assistente não lembra onde paramos         | No Codex, abra a mesma pasta. No ChatGPT, abra o projeto e confira se o `00-estado.yaml` mais recente está nos arquivos. |
| Colei uma chave no chat                      | Apague a chave no sistema antigo, gere outra e use o caminho certo ou a planilha.                                        |

Dúvidas: fale com o seu especialista WorkSales.
