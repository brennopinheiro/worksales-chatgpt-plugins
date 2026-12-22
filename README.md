# WorkSales Migração para o ChatGPT e o Codex

Plugin que guia o cliente, passo a passo e em português simples, na migração do CRM antigo para a WorkSales. Traz 17 skills (jornada de migração, cadastro do contexto da empresa, caminho rápido "importar como está" e o Playbook de CRM WorkSales v6, de Brenno Pinheiro) e dois conectores:

| Conector                     | Endereço                              | Como entra                                                          |
| ---------------------------- | ------------------------------------- | ------------------------------------------------------------------- |
| WorkSales                    | `https://hub.worksales.app/mcp`       | Login da WorkSales (OAuth), botão Conectar                          |
| Origem (Front, Kommo, Clint, Datacrazy, RD Station CRM, Pipedrive) | `https://mcp-origem.worksales.app/mcp` | Só no Codex: chave do sistema antigo na variável de ambiente (ex.: `FRONT_API_TOKEN`). Opcional, só leitura |

## Instalar

Passo a passo para leigos: [Manual do cliente](MANUAL-DO-CLIENTE.md). Claude e ChatGPT lado a lado: [Guia de instalação](GUIA-DE-INSTALACAO.md).

- **Codex (recomendado), numa pasta só para a migração:** `codex plugin marketplace add brennopinheiro/worksales-chatgpt-plugins`, depois instale o **worksales-migracao** em Plugins.
- **ChatGPT:** em Plugins, procure **WorkSales Migração**, instale e conecte a WorkSales.

## Licença

Todos os direitos reservados. Veja `LICENSE`.
