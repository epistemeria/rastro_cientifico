# Histórico de alterações

## 0.4.4 (integrada à main; Release pendente)

- Corrige a composição da declaração de IAP para incluir todos os registros e indicar o estado de treinamento individualmente.
- Valida a estrutura dos backups antes da restauração e verifica identificadores, campos essenciais e vínculos das utilizações.
- Executa a restauração em uma única transação IndexedDB, evitando importações parciais.
- Torna atômica a exclusão de uma pesquisa e de suas utilizações vinculadas.
- Protege rascunhos não salvos contra substituição acidental e impede salvar quando os parâmetros de geração foram alterados.
- Adia a revogação da URL temporária após exportar o backup.
- Trata a mudança de versão do banco de dados em outras abas e corrige a variável CSS dos exemplos de finalidade.
- Atualiza os avisos e a documentação de backup, incluindo as declarações históricas.
- Atualiza os documentos de referência para refletir a integração da versão 0.4.4 à branch principal.

## 0.4.3

- Inclusão da identificação do tipo de trabalho acadêmico.
- Inclusão de exemplos dinâmicos de finalidade conforme a fase da pesquisa e o tipo de IA.
- Aprimoramento do fluxo de geração de declaração, com etapa de revisão do conteúdo.
- Ajustes na navegação e na organização dos registros.

## 0.4.2

- Consolidação da Edição CNPq em aplicação HTML independente.
- Cadastro de pesquisas e utilizações de IAG/IAP.
- Catálogos separados por tipo de IA.
- Geração, revisão e preservação histórica de declarações.
- Exportação e restauração de dados em JSON.
- Armazenamento local por IndexedDB.
- Documentação funcional, manuais e documentação técnica.
- Inclusão de aviso de escopo e responsabilidades.
- Organização do referencial normativo como inventário preliminar sujeito a conferência oficial.

Este histórico descreve as alterações de cada versão. Consulte a área de Releases para identificar a versão distribuída oficialmente.
