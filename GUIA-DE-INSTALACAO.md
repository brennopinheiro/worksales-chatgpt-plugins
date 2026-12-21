# Guia de instalação · WorkSales Migração no Claude e no ChatGPT

O assistente de migração da WorkSales existe para os dois assistentes. Os dois têm o mesmo método, o mesmo Playbook de CRM e o mesmo conector da WorkSales. Escolha o que você já usa.

## Qual usar?

|                         | Claude                                                                                                                              | ChatGPT                                                                                                                   |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Onde instala            | Claude Desktop, Cowork ou claude.ai                                                                                                 | ChatGPT                                                                                                                   |
| Endereço do plugin      | `brennopinheiro/worksales-plugins`                                                                                                  | `brennopinheiro/worksales-chatgpt-plugins`                                                                                |
| Onde fica o andamento   | Numa pasta do seu computador, dentro de um projeto do Cowork                                                                        | Num projeto do ChatGPT: o assistente entrega o arquivo de acompanhamento e você guarda no projeto                         |
| Conexão com a WorkSales | Botão Conectar, com o seu login                                                                                                     | Botão Conectar, com o seu login                                                                                           |
| Manual completo         | [Manual do cliente · Claude](https://github.com/brennopinheiro/worksales-plugins/blob/main/worksales-migracao/MANUAL-DO-CLIENTE.md) | [Manual do cliente · ChatGPT](https://github.com/brennopinheiro/worksales-chatgpt-plugins/blob/main/MANUAL-DO-CLIENTE.md) |

**Tem só um dos dois?** Use o que você tem. O resultado na WorkSales é o mesmo.

**Não tem nenhum?** Fale com o seu especialista WorkSales antes de assinar um plano. Ele indica o melhor caminho para a sua empresa.

## Instalar no Claude

1. Abra **Plugins** (ou **Personalizar > Plugins**).
2. Clique em **Adicionar > Adicionar marketplace** e digite `brennopinheiro/worksales-plugins`.
3. Instale o **worksales-migracao**.
4. No plugin, em **Conectores**, clique em **Conectar** e entre com o seu login da WorkSales.
5. No Cowork, crie um projeto usando uma pasta do seu computador só para a migração.
6. Dentro do projeto, escreva **"testar conexões"**.

Sem acesso ao marketplace? Baixe `worksales-migracao.zip` em [Releases](https://github.com/brennopinheiro/worksales-plugins/releases) e envie em **Plugins > Adicionar > Upload plugin**.

## Instalar no ChatGPT

1. Abra **Plugins** e procure **WorkSales Migração**. Se ele não aparecer, o seu especialista WorkSales envia o caminho de instalação.
2. Clique em **Instalar** e, quando ele pedir, entre com o seu login da WorkSales.
3. Crie um **projeto** no ChatGPT só para a migração, por exemplo `Migração WorkSales · [sua empresa]`.
4. Dentro do projeto, escreva **"testar conexões"**.
5. Sempre que o assistente entregar um arquivo de acompanhamento (`00-estado.yaml`), baixe e guarde nos arquivos do projeto.

> Conta de empresa (ChatGPT Business ou Enterprise): o administrador precisa liberar o plugin no workspace.

## Usar os dois

Dá para ter os dois instalados. A conta WorkSales é a mesma, e tudo o que for criado nela aparece para os dois.

- **Conduza a migração em um só.** Cada assistente guarda o andamento num lugar diferente: a pasta no Claude, o projeto no ChatGPT. Escolha um para ser o principal.
- **O outro serve para tirar dúvidas.** Perguntas como "isso é campo ou tag?" funcionam nos dois, porque os dois têm o mesmo Playbook.
- **Vai trocar no meio do caminho?** Leve o `00-estado.yaml` mais recente para o novo assistente e escreva **"onde paramos?"**.

## Depois de instalar

Escreva **"quero começar minha migração para a WorkSales"**. Para retomar outro dia: **"onde paramos?"**.

## As 3 regras de ouro de segurança

1. **Nunca cole senha ou chave na conversa.** Se colar sem querer, apague essa chave no sistema de origem e gere outra.
2. **No sistema antigo, só permissão de leitura.**
3. **Nada muda na WorkSales sem uma prévia e o seu "sim".**

Dúvidas: fale com o seu especialista WorkSales.
