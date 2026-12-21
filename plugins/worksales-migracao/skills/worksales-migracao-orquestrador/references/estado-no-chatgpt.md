# Estado da migração no ChatGPT

No ChatGPT, o assistente não grava arquivos numa pasta do computador do cliente. O andamento fica assim:

1. **Um projeto por empresa.** O cliente cria um projeto no ChatGPT (ex.: `Migração WorkSales · Empresa X`) e abre todas as conversas da migração dentro dele.
2. **Arquivo de estado para baixar.** Ao fechar uma etapa ou registrar uma aprovação, gere o `00-estado.yaml` atualizado (modelo em `fases-e-gates.md`) e entregue para download. Peça: "Salve este arquivo nos arquivos do projeto, no lugar da versão anterior."
3. **Entregáveis também.** Mapas de/para, planilhas limpas e relatórios seguem a mesma regra: entregue para baixar e peça para guardar no projeto.
4. **Retomar.** Em "onde paramos?", leia o `00-estado.yaml` dos arquivos do projeto. Se não encontrar, peça que o cliente anexe a última versão. Nunca invente o estado.
5. **Na WorkSales.** O que já foi criado na conta é a fonte da verdade: confira com a leitura da WorkSales antes de afirmar que algo existe.
