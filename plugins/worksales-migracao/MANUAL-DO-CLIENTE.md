# Manual do cliente · Migração para a WorkSales com o Codex

Este manual mostra, passo a passo, como instalar o assistente de migração da WorkSales. Leva uns 15 minutos. Faça um passo de cada vez.

> Usa o Claude? Veja o [Guia de instalação](https://github.com/brennopinheiro/worksales-chatgpt-plugins/blob/main/GUIA-DE-INSTALACAO.md).

## O que o assistente faz

Ele leva a sua operação comercial para a WorkSales com você, do começo ao fim, em português simples e uma pergunta por vez:

1. **Entende a sua operação atual.** Conecta no CRM que você usa hoje, quando ele tem conexão, e lê só a estrutura: pipelines, etapas, campos, etiquetas, usuários e motivos de perda. Sem conexão, você mesmo passa essa estrutura, respondendo uma pergunta por vez. Registra tudo na pasta `migracao_worksales`, em Documentos, com uma planilha de controle que você compartilha com o time WorkSales no Google Drive.
2. **Desenha como fica a sua operação na WorkSales.** Você escolhe: levar do jeito que está ou melhorar com as boas práticas do Playbook de CRM. Ele entrega o de/para (para onde vai cada coisa), as pipelines e as etapas, o plano de campos, o plano de etiquetas, os motivos de perda, os times e a distribuição de leads.
3. **Faz o setup da sua operação na WorkSales:** cria pipelines, etapas, campos, etiquetas, motivos de perda e times, e cadastra o que a WorkSales precisa saber da empresa (produtos com preço, público, tom de voz e regras de atendimento). Sempre com uma prévia e o seu "sim".
4. **Prepara as planilhas de carga para a importação:** contatos, oportunidades (os cards), etiquetas, campos e histórico de conversas, já limpos. Contatos e oportunidades só entram nessa etapa, depois do desenho aprovado. Você sobe aos poucos e ele confere cada lote.
5. **Cuida do resto:** WhatsApp e canais, modelos de mensagem do WhatsApp, formulários, automações de chatbot e fluxos (ManyChat, n8n, Make) e agentes de IA, com base de conhecimento e instruções prontas para testar.
6. **Vira a chave com você** e acompanha as primeiras semanas.
7. **Tira dúvidas de CRM** a qualquer hora.

**Onde ficam os seus dados:** o sistema antigo é lido pelo conector do plugin, com a chave do próprio sistema (ou passado por você, sem conexão); o conector só repassa a informação, não guarda a chave nem os dados e nunca altera nada lá. Documentos e planilhas ficam no seu computador. A WorkSales só recebe o que você aprovar.

Na primeira conversa, ele mesmo explica tudo isso. Para ver de novo, escreva **o que você faz?**.

## Use no computador, não no navegador

A migração roda no **Codex** (app do Codex ou no terminal), no seu computador. Ele cria a pasta da migração, guarda o andamento e prepara as planilhas de importação ali.

**Não use o ChatGPT pelo navegador (chatgpt.com) para a migração.** Pelo navegador o assistente não consegue gravar arquivos no seu computador. Pode usar para tirar dúvidas, mas o projeto anda no Codex.

## Antes de começar

- [ ] O seu login da WorkSales, de preferência de administrador.
- [ ] O nome do sistema que você usa hoje (Front, HubSpot, RD Station, Pipedrive, Kommo, planilha...).
- [ ] O **Codex** instalado no computador.
- [ ] **Crie você mesmo** a pasta `migracao_worksales` dentro de **Documentos** (Mac: `Documentos/migracao_worksales`; Windows: `C:\Users\<seu usuário>\Documents\migracao_worksales`, ou `OneDrive\Documentos\migracao_worksales` se o seu Documentos estiver no OneDrive). Tudo minúsculo, sem acento, com `_`. Ela fica sempre em Documentos.
- [ ] **Conta de empresa (Business ou Enterprise):** o administrador precisa liberar plugins.

## Passo 1 · Instalar o assistente

1. Abra o Codex na pasta `migracao_worksales`.
2. No terminal, rode: `codex plugin marketplace add brennopinheiro/worksales-chatgpt-plugins`
3. Instale o **worksales-migracao** em **Plugins**.

## Passo 2 · Conectar a WorkSales

Ao instalar, ele pede para conectar a WorkSales. Entre com o seu login e autorize. Você não copia nenhuma chave.

Se pulou essa parte: abra **Plugins**, entre em **WorkSales Migração** e clique em **Conectar**.

## Passo 3 · Conectar o seu sistema antigo

Veja na tabela da seção **"Como conectar o seu sistema antigo"**, mais abaixo, qual é o caminho do seu sistema.

**Vem do Front, Kommo, Clint, Datacrazy, RD Station CRM ou Pipedrive?** O conector já vem no assistente. Só falta a chave:

1. Gere a chave no seu sistema, com um usuário administrador (o caminho de cada um está na tabela mais abaixo).
2. Na conversa, quando o assistente pedir a chave, ele cria o arquivo de chaves do Codex com a linha do seu sistema já escrita (ex.: `FRONT_API_TOKEN=`) e abre esse arquivo no seu editor de texto. Você não cria arquivo nem procura pasta.
3. Cole a chave logo depois do `=`, salve e feche o editor.
4. Feche o Codex por completo e abra de novo na mesma pasta. O assistente testa a conexão.
5. Se o editor não abriu, escreva "abre o arquivo da chave" e o assistente abre de novo. A chave da Meta, para os modelos do WhatsApp, segue o mesmo caminho.

**Seu sistema não tem conexão** (Ploomes, Agendor, planilha...)? Pule este passo: na primeira conversa você passa a estrutura do sistema (pipelines, etapas, campos, etiquetas, quem usa e motivos de perda), uma pergunta por vez.

> **Nunca cole a chave na conversa.**

## Passo 4 · Conhecer a pasta da migração

Toda conversa da migração é aberta na pasta `migracao_worksales`, que você criou em Documentos. No primeiro uso, o assistente confere a pasta e cria dentro dela:

- `controle_migracao.xlsx`: a planilha do projeto. Compartilhe com o time WorkSales no Google Drive.
- `1_sistema_antigo`: salve aqui o que baixar do sistema antigo.
- `2_importacao_worksales`: planilhas prontas para subir na WorkSales, em **Contatos › Importações**, na ordem dos números.
- `3_documentos` e `4_registros`: textos do projeto e anotações do assistente.

## Passo 5 · Começar e testar

Na pasta `migracao_worksales`, escreva **começar migração WorkSales**. O assistente confere a pasta, o seu sistema e a WorkSales, um passo por vez, e responde com um sinal para cada item:

- 🟢 **Verde:** tudo certo.
- 🟡 **Amarelo:** falta um detalhe. Ele diz qual.
- 🔴 **Vermelho:** não conectou. Ele mostra o caminho mais simples.

O teste só lê. Nada muda na WorkSales nem no seu sistema antigo.

## Passo 6 · Uma conversa por tema

Cada tema da migração tem a sua conversa, sempre aberta no projeto `migracao_worksales`. O assistente não abre conversas: no fim de cada parte ele diz qual abrir e o que escrever nela. Para saber onde cada uma parou, escreva **onde paramos?** em qualquer conversa.

| Conversa | O que escrever | Quando |
| --- | --- | --- |
| 1. Setup | "começar migração WorkSales" | primeira |
| 2. Empresa, operação e times | "cadastrar minha empresa", depois "desenhar minha operação" | depois do setup |
| 3. Raio-x e de/para | "fazer o raio-x do meu CRM" | com a estrutura nova aprovada |
| 4. Montar e importar | "montar minha conta WorkSales", depois "preparar as planilhas de importação", depois "acompanhar a importação" | com o de/para assinado |
| 5. Virada | "conferir e virar a chave" | com a importação conferida |
| A. Canais e WhatsApp | "planejar meus canais" | em paralelo, desde o setup |
| B. Modelos de mensagem do WhatsApp | "migrar meus modelos do WhatsApp" | em paralelo, desde o setup |
| C. Formulários | "migrar meus formulários" | em paralelo; rascunho depois da estrutura criada |
| D. Automações e chatbots | "migrar minhas automações" | em paralelo; rascunho depois da estrutura criada |
| E. Agentes de IA | "preparar a base de conhecimento", depois "criar um agente de IA" | em paralelo, depois da conversa 2 |

**Caminho "manter como está"** (levar do jeito que está): 1. Setup › 2. "cadastrar minha empresa" › 3. "quero importar do jeito que está", depois "acompanhar a importação" › 4. "conferir e virar a chave". As frentes A a E são as mesmas.

Se você usa outro assistente de IA há tempo, na conversa 2 ele te dá um texto pronto para colar lá e trazer o que aquele assistente já sabe da sua empresa.

## Como conectar o seu sistema antigo

Primeiro, ache o seu sistema na tabela. Depois siga a coluna **O que fazer**.

| Seu sistema | Tem conector? | O que fazer |
| --- | --- | --- |
| **Front** | Sim, com a chave | Gere a chave em **Ajustes > Integrações > Integração via API (Configurar) > Novo** e siga o Passo 3. |
| **HubSpot** | Sim, oficial | Abra [o HubSpot no ChatGPT](https://chatgpt.com/plugins/hubspot), clique em **Conectar** e entre com a sua conta. Um Super Admin do HubSpot instala primeiro. [Ajuda](https://knowledge.hubspot.com/integrations/connect-your-hubspot-account-to-chatgpt) |
| **Pipedrive** | Sim, com a chave | Copie o token em **Preferências pessoais > API** e siga o Passo 3. Se você já usa o Pipedrive no ChatGPT, pode seguir com ele; o assistente só lê a estrutura. |
| **ActiveCampaign** | Sim, oficial | Siga [o passo a passo do ActiveCampaign](https://developers.activecampaign.com/page/connect-chatGPT). Precisa ser administrador. |
| **Salesforce** | Sim, oficial | Procure **Salesforce** em Plugins e clique em **Conectar**. |
| **RD Station CRM** | Sim, com a chave | Gere a chave em **seu nome > Perfil > Token da instância** e siga o Passo 3. Ou siga [o passo a passo da RD Station](https://www.rdstation.com/inteligencia-artificial/chatgpt/). |
| **Zoho CRM, Bitrix24** | Oficial, mas com configuração avançada | Você passa a estrutura na primeira conversa (abaixo). |
| **Kommo** | Sim, com a chave | Um administrador gera a chave em **Configurações > Marketplace de integrações > Criar integração > Privada > Chaves e escopos > Gerar token de longa duração**, com validade de 60 a 90 dias. O subdomínio é só a parte antes de `.kommo.com`. Siga o Passo 3. |
| **Clint** | Sim, com a chave (plano Elite) | Um administrador copia a chave em **Conta > API**. Siga o Passo 3. |
| **Datacrazy** | Sim, com a chave | Crie a chave em **Configurações > Chaves de API**. Siga o Passo 3. |
| **Ploomes, Agendor, PipeRun, Moskit, Nectar** ou outro | Não tem conector | Você passa a estrutura na primeira conversa (abaixo). |

> Gere a chave com um usuário **administrador** (esses sistemas não têm chave só de leitura): o assistente só lê. **Apague a chave depois da virada.** Alguns conectores pedem plano pago do ChatGPT.

**Sem conexão:** na primeira conversa você passa a estrutura do sistema (pipelines, etapas de cada pipeline, campos, etiquetas, quem do time usa e motivos de perda), copiando da tela de configurações ou descrevendo. Não exporte contatos nem oportunidades (negócios) agora: o assistente pede isso só na etapa 5, depois do desenho aprovado. Se você já tem um export pronto, salve em `migracao_worksales/1_sistema_antigo`, sem editar; ele usa só a estrutura.

## As 3 regras de ouro de segurança

1. **Nunca cole senha ou chave na conversa.** Se colar sem querer, apague essa chave no sistema antigo e gere outra.
2. **No sistema antigo, o assistente só lê.** A chave é de administrador porque esses sistemas não têm chave só de leitura; apague a chave depois da virada.
3. **Depois da virada, desconecte o que foi temporário.**

## Problemas comuns

| O que aconteceu                              | O que fazer                                                                                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Não encontro Plugins ou o WorkSales Migração | Conta de empresa: peça ao administrador do ChatGPT para liberar.                                                         |
| Estou no ChatGPT pelo navegador              | A migração não roda no navegador. Instale o Codex e abra a pasta `migracao_worksales`.                                    |
| O teste deu vermelho na WorkSales            | Em Plugins > WorkSales Migração, clique em Conectar e entre na conta certa.                                              |
| O teste deu amarelo no Front                 | A chave está errada ou vencida, a chave não foi colada depois do `=`, ou o Codex não foi reaberto. Escreva "abre o arquivo da chave", confira, gere outra chave se precisar e reabra o Codex. |
| Kommo deu erro de conta ou endereço          | Em `KOMMO_SUBDOMINIO`, use só a parte antes de `.kommo.com`.                                                             |
| O assistente não lembra onde paramos         | Abra o Codex na pasta `migracao_worksales`, em Documentos, e escreva **onde paramos?**. |
| Colei uma chave no chat                      | Apague a chave no sistema antigo, gere outra e cole no arquivo que o assistente abre para você (Passo 3).                              |

Dúvidas: fale com o seu especialista WorkSales.
