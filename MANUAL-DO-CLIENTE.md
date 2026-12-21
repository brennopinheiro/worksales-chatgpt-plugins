# Manual do cliente · Migração para a WorkSales com o ChatGPT

Este manual mostra como instalar o assistente de migração da WorkSales no ChatGPT e começar a usar. Leva uns 15 minutos.

> Usa o Claude também, ou só ele? Veja o [Guia de instalação](https://github.com/brennopinheiro/worksales-chatgpt-plugins/blob/main/GUIA-DE-INSTALACAO.md).

## O que você ganha

Um assistente que conduz a mudança do seu CRM atual para a WorkSales, em português simples e uma pergunta por vez. Ele desenha com você a operação, lê o sistema antigo, limpa os dados e monta tudo na WorkSales, **sempre mostrando uma prévia antes e esperando o seu "sim"**.

## Antes de começar

- [ ] ChatGPT com acesso a **Plugins**. Em contas de empresa (Business ou Enterprise), o administrador precisa liberar plugins.
- [ ] Seu login da WorkSales. De preferência de administrador.
- [ ] Acesso ao seu sistema atual (HubSpot, RD Station, Pipedrive, planilha...) ou os dados exportados em planilha.

## Passo 1 · Instalar o plugin

1. No ChatGPT, abra **Plugins** e procure **WorkSales Migração**. Se ele não aparecer, o seu especialista WorkSales envia o caminho de instalação.
2. Clique em **Instalar**.

> Conta de empresa: se o plugin não aparecer, peça ao administrador do ChatGPT para liberar o **WorkSales Migração** no workspace.

## Passo 2 · Conectar a WorkSales

Ao instalar, o ChatGPT pede para conectar a WorkSales. Entre com o seu login da WorkSales e autorize. Você não copia nenhuma chave.

Se pulou essa parte: abra **Plugins**, entre em **WorkSales Migração** e clique em **Conectar**.

## Passo 3 · Criar um projeto para a migração

No ChatGPT, o andamento da migração fica num projeto.

1. Crie um **projeto novo** com o nome `Migração WorkSales · [sua empresa]`.
2. Abra **todas** as conversas da migração dentro dele.
3. Quando o assistente entregar um arquivo (como o `00-estado.yaml`, que guarda onde vocês pararam), **baixe e adicione aos arquivos do projeto**, no lugar da versão anterior.

## Passo 4 · Testar as conexões

Dentro do projeto, escreva **"testar conexões"**. O assistente responde com um sinal para cada item:

- 🟢 **Verde:** tudo certo, pode seguir.
- 🟡 **Amarelo:** conectou, mas falta algo. Ele diz o que ajustar.
- 🔴 **Vermelho:** não conectou. Ele mostra o caminho mais simples.

O teste só lê. Nada muda na WorkSales nem no seu sistema antigo.

## Passo 5 · Começar

Escreva **"quero começar minha migração para a WorkSales"**. Para retomar outro dia, abra o projeto e escreva **"onde paramos?"**.

Quer só levar a operação do jeito que está hoje, sem redesenhar? Escreva **"quero importar do jeito que está"**: o assistente faz um de/para simplificado e prepara as planilhas para você subir.

Vem do Front CRM (wts.chat, Helena)? No Codex, o assistente lê o Front direto se o token do Front estiver na variável de ambiente `FRONT_API_TOKEN` (peça ajuda ao técnico). No ChatGPT pelo navegador, use a exportação em planilha. Nunca cole a chave no chat.

## Como o assistente lê o seu sistema antigo

- **Conector com login:** se o seu sistema tiver plugin ou app no ChatGPT, conecte com um usuário **só de leitura**.
- **Planilha:** exporte contatos, negócios (com etapa, valor e dono), pipelines e etapas, campos personalizados, tags e a lista de quem não quer receber mensagens. Anexe os arquivos no projeto, sem editar.

## As 3 regras de ouro de segurança

1. **Nunca cole senha ou chave na conversa.** Se colar sem querer, apague essa chave no sistema de origem e gere outra.
2. **No sistema antigo, só permissão de leitura.**
3. **Depois da virada, desconecte o que foi temporário.**

## Problemas comuns

| O que aconteceu                              | O que fazer                                                                                                  |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Não encontro Plugins ou o WorkSales Migração | Conta de empresa: peça ao administrador do ChatGPT para liberar.                                             |
| O teste deu vermelho na WorkSales            | Em Plugins > WorkSales Migração, clique em Conectar e entre na conta certa.                                  |
| O assistente não lembra onde paramos         | Abra a conversa dentro do projeto e confira se o `00-estado.yaml` mais recente está nos arquivos do projeto. |
| Colei uma chave no chat                      | Revogue a chave no sistema de origem, gere outra e use o conector ou a planilha.                             |

Dúvidas: fale com o seu especialista WorkSales.
