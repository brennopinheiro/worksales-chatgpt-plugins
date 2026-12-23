# WorkSales Migração para o Codex

Plugin que guia o cliente, passo a passo e em português simples, na migração do CRM antigo para a WorkSales. Traz 17 skills (jornada de migração, cadastro do contexto da empresa, opção de manter a operação como está ou reorganizar com de/para e o Playbook de CRM WorkSales v6, de Brenno Pinheiro) e dois conectores:

| Conector                     | Endereço                              | Como entra                                                          |
| ---------------------------- | ------------------------------------- | ------------------------------------------------------------------- |
| WorkSales                    | `https://hub.worksales.app/mcp`       | Login da WorkSales (OAuth), botão Conectar                          |
| Origem (Front, Kommo, Clint, Datacrazy, RD Station CRM, Pipedrive) | `https://mcp-origem.worksales.app/mcp` | Chave do sistema antigo na variável de ambiente (ex.: `FRONT_API_TOKEN`; Meta: `META_API_TOKEN`). Opcional, só leitura |

## Instalar

Passo a passo para leigos: [Manual do cliente](MANUAL-DO-CLIENTE.md). Claude Code e Codex lado a lado: [Guia de instalação](GUIA-DE-INSTALACAO.md).

- **Codex (app ou terminal), na pasta `migracao_worksales` em Documentos:** `codex plugin marketplace add brennopinheiro/worksales-chatgpt-plugins`, depois instale o **worksales-migracao** em Plugins e conecte a WorkSales.
- **Não use o ChatGPT pelo navegador para a migração:** ele não grava arquivos no computador.

## Licença

Todos os direitos reservados. Veja `LICENSE`.
