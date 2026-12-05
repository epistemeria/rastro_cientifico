# Manual de utilização do Rastro Científico

**Edição CNPq | Versão 0.4.3**

Este manual explica como utilizar as funções disponíveis no Rastro Científico 0.4.3. Ele começa com a aplicação já aberta e não trata de download, instalação ou extração de arquivos.

O Rastro Científico organiza pesquisas, registra utilizações de Inteligência Artificial Generativa (IAG) e Inteligência Artificial Preditiva (IAP), prepara rascunhos de declarações e preserva versões históricas. Os dados são mantidos no armazenamento local do navegador.

## 1. Conheça as áreas da aplicação

A navegação principal contém seis áreas:

- **Pesquisas:** cadastrar, consultar, editar e excluir pesquisas.
- **Utilizações de IA:** registrar, consultar, editar e excluir cada utilização de ferramenta.
- **Declarações:** gerar rascunhos, revisá-los, imprimir ou salvar em PDF e guardar versões históricas.
- **Backup e dados:** exportar e restaurar cópias dos registros.
- **Como usar:** consultar este guia dentro da própria aplicação.
- **Sobre:** conhecer o projeto e a edição em uso.

## 2. Cadastre uma pesquisa

1. Abra a área **Pesquisas**.
2. Em **Título da pesquisa**, informe o título do trabalho. O preenchimento é obrigatório.
3. Se desejar, selecione o **Tipo de trabalho acadêmico**: Artigo, TCC, Dissertação ou Tese.
4. Se desejar, informe a **Área do conhecimento**.
5. Use **Descrição ou observações** para acrescentar informações que ajudem a identificar o trabalho.
6. Clique em **Salvar pesquisa**.
7. Confira o registro em **Minhas pesquisas**.

Cadastre uma pesquisa para cada trabalho que deseja documentar. As utilizações de IA serão vinculadas à pesquisa selecionada.

### Editar ou excluir uma pesquisa

- Clique em **Editar** no registro correspondente. O formulário será preenchido com os dados existentes. Altere o que for necessário e clique em **Salvar pesquisa**.
- Durante a edição, o botão **Cancelar edição** abandona as alterações ainda não salvas e retorna o formulário ao estado de cadastro.
- Clique em **Excluir** para remover uma pesquisa. A aplicação pede confirmação antes de concluir a operação.

**Atenção:** excluir uma pesquisa também exclui todas as utilizações de IA vinculadas a ela. Essa operação não pode ser desfeita. As declarações históricas já salvas não são excluídas junto com a pesquisa.

## 3. Registre uma utilização de IA

Cada registro representa uma ferramenta utilizada em uma pesquisa. Se foram utilizadas ferramentas diferentes, crie um registro separado para cada uma, mesmo que tenham sido usadas na mesma etapa.

1. Abra **Utilizações de IA**.
2. Em **Pesquisa relacionada**, selecione a pesquisa correspondente. O campo é obrigatório.
3. Em **Tipo de IA**, selecione:
   - **IAG · Generativa:** para usos em que a ferramenta gera ou transforma conteúdo, como texto, imagem, código ou áudio.
   - **IAP · Preditiva:** para usos relacionados a classificação, previsão, reconhecimento de padrões, inferência ou tarefas de aprendizado de máquina.
4. Em **Ferramenta**, selecione a opção correspondente ao recurso efetivamente utilizado.
5. Se selecionar **Outros**, preencha o campo adicional com o nome da ferramenta. Esse campo passa a ser obrigatório.
6. Em **Modelo**, informe o modelo utilizado, se souber. O campo é opcional, mas recomendado.
7. Em **Versão**, informe a versão quando conhecida.
8. Em **Fase da pesquisa**, selecione a etapa em que ocorreu o uso. O campo é obrigatório.
9. Em **Finalidade específica**, descreva o que a ferramenta fez naquela etapa e para que o resultado foi utilizado. O campo é obrigatório.
10. Se desejar, descreva sua **Intervenção humana** e os procedimentos de **Verificação e validação**.
11. Se o tipo selecionado for IAP, responda à pergunta sobre treinamento de modelo no projeto: **Sim**, **Não** ou **Não informado**.
12. Clique em **Salvar utilização**.

### Como preencher a finalidade específica

A finalidade deve registrar a atividade concreta, e não apenas uma descrição genérica da ferramenta. Sempre que possível, explique:

- qual tarefa foi realizada;
- em qual etapa da pesquisa;
- que tipo de resultado foi obtido;
- como esse resultado foi utilizado no trabalho.

Ao selecionar uma fase da pesquisa, a aplicação pode exibir exemplos relacionados ao tipo de IA escolhido. Use **Ver outros exemplos** para percorrer outras sugestões. Os exemplos são apenas referências: eles não são copiados automaticamente para o campo. Escreva com suas próprias palavras o que realmente aconteceu.

### Como escolher entre IAG e IAP

Classifique o uso pela atividade efetivamente realizada, não apenas pelo nome comercial da plataforma. Uma mesma plataforma pode oferecer funcionalidades distintas. Da mesma forma, ferramentas de programação ou análise de dados, como Python e R, não devem ser classificadas automaticamente como IAP: considere a tarefa executada e se houve efetivamente uma atividade preditiva ou de aprendizado de máquina.

### Editar ou excluir uma utilização

- Clique em **Editar** no registro desejado, altere os campos e clique em **Salvar utilização**.
- Durante a edição, **Cancelar edição** abandona as alterações ainda não salvas.
- Clique em **Excluir** para remover um registro de utilização. A aplicação pede confirmação.

Excluir uma utilização não apaga declarações históricas já salvas. Essas declarações preservam uma cópia dos registros utilizados quando foram geradas.

## 4. Gere e revise uma declaração

1. Abra **Declarações**.
2. Em **Pesquisa**, selecione o trabalho para o qual deseja gerar a declaração.
3. Em **Agência de fomento**, selecione uma opção, se aplicável. O campo não é obrigatório.
4. Em **Revisão do conteúdo gerado**, indique uma ação de revisão concluída:
   - **Revisei e ajustei**;
   - **Reescrevi com palavras próprias**; ou
   - **Conferi nas fontes originais**.
5. Se ainda não revisou o conteúdo, não selecione uma opção concluída. Enquanto **Ainda não revisei** estiver selecionada, a geração permanece indisponível.
6. Se necessário, preencha **Contexto adicional**.
7. Clique em **Gerar rascunho**.
8. Leia todo o texto produzido na **Prévia da declaração**.
9. Revise e edite o próprio campo de texto. Confira se todas as ferramentas, modelos, versões, etapas e finalidades correspondem aos registros e ao que ocorreu na pesquisa.
10. Só depois da revisão, escolha se deseja imprimir/salvar em PDF ou guardar uma versão histórica.

A declaração é um rascunho editável, não um documento automaticamente validado. O sistema não verifica a veracidade das informações nem certifica conformidade com normas, orientações institucionais, exigências de periódicos ou regras de programas de pós-graduação.

### Atenção especial aos registros de IAP na versão 0.4.3

Na versão 0.4.3 existe uma limitação na composição automática da declaração: se uma pesquisa tiver mais de um registro de IAP e pelo menos um deles estiver marcado como **Sim** para treinamento de modelo, o texto gerado pode apresentar somente os registros marcados como **Sim**, deixando de fora registros marcados como **Não** ou **Não informado**.

Por isso, quando houver registros de IAP, compare a declaração gerada com a lista completa de utilizações da pesquisa. Se algum registro estiver ausente, inclua-o manualmente no rascunho antes de imprimir ou salvar a versão histórica. Não considere a contagem exibida na prévia como substituta dessa conferência.

## 5. Imprima ou salve a declaração em PDF

A ação **Imprimir / salvar em PDF** fica disponível na prévia do rascunho recém-gerado.

1. Gere e revise o rascunho.
2. Clique em **Imprimir / salvar em PDF**.
3. Na janela de impressão aberta pelo navegador, selecione uma impressora ou a opção **Salvar como PDF**.
4. Confira o conteúdo, as margens e o número de páginas.
5. Conclua a impressão ou salve o arquivo.

A tela de consulta de uma declaração histórica é somente para visualização e não apresenta o botão de impressão. Se precisar imprimir uma declaração histórica, gere novamente o rascunho a partir dos registros atuais ou utilize o texto preservado para preparar uma cópia fora da tela de consulta.

## 6. Salve e consulte versões históricas

Depois de revisar o rascunho:

1. Clique em **Salvar versão histórica**.
2. A aplicação registra a versão na lista **Declarações salvas**.
3. Para consultar uma versão, clique em **Visualizar** no registro correspondente.

A versão histórica preserva o texto revisado e uma cópia dos registros utilizados na geração. Alterações posteriores nas pesquisas ou utilizações não atualizam essa versão.

Na versão 0.4.3, a consulta histórica é somente leitura: não há controles para editar ou excluir declarações salvas. Para produzir um texto atualizado, gere e salve uma nova versão.

## 7. Exporte e restaure um backup

### Exportar

1. Abra **Backup e dados**.
2. Clique em **Exportar backup JSON**.
3. Guarde o arquivo gerado em local seguro.

O backup reúne pesquisas, utilizações de IA e declarações históricas. Portanto, ele inclui também os textos das declarações salvas e os registros preservados em cada versão.

### Restaurar

1. Na área **Backup e dados**, clique em **Restaurar backup**.
2. Selecione um arquivo JSON exportado pelo Rastro Científico.
3. Leia a confirmação apresentada pela aplicação.
4. Confirme a restauração para adicionar ou atualizar os registros.

**Importante:** a restauração é uma mesclagem, não uma substituição integral dos dados existentes. Registros com os mesmos identificadores são atualizados; registros que só existem no backup são adicionados. Os registros atuais que não constam no arquivo selecionado não são removidos. Se a intenção for recuperar um estado específico, avalie cuidadosamente os dados já existentes antes de restaurar.

## 8. Armazenamento, privacidade e continuidade

Os dados são armazenados localmente no navegador, por meio do IndexedDB. A versão 0.4.3 não oferece conta de usuário, sincronização em nuvem ou colaboração simultânea. Em consequência:

- os dados ficam associados ao navegador e ao dispositivo em que foram registrados;
- limpar os dados do navegador, perder o perfil ou trocar de dispositivo pode tornar os registros inacessíveis;
- o backup JSON é o meio disponível na aplicação para preservar e transferir os registros;
- armazenamento local não significa armazenamento criptografado.

Faça backups periódicos e mantenha cópias em local seguro. Evite registrar informações pessoais, sensíveis, sigilosas ou confidenciais que não sejam necessárias.

## 9. Boas práticas de documentação

- Registre cada ferramenta em separado.
- Informe o modelo e a versão sempre que puder identificá-los.
- Descreva a finalidade de forma específica e fiel ao uso realizado.
- Diferencie a atividade generativa da atividade preditiva conforme a tarefa executada.
- Não transforme exemplos sugeridos pela aplicação em relatos de atividades que não ocorreram.
- Confira os registros de origem antes de gerar uma declaração.
- Revise cuidadosamente o texto gerado, inclusive nomes de ferramentas, versões, etapas, finalidades e informações sobre treinamento de modelos.
- Confira referências, dados, afirmações e análises produzidas com auxílio de IA nas fontes pertinentes.
- Faça backup antes de operações importantes e mantenha cópias periódicas.

## 10. Limites e responsabilidade

O Rastro Científico é uma ferramenta de registro e apoio à elaboração de declarações. Ele não executa ferramentas de IA, não verifica automaticamente a veracidade de respostas, dados ou referências, não detecta plágio, não apura infrações e não emite certificação de conformidade normativa.

A responsabilidade pelo conteúdo final do trabalho e pela exatidão da declaração permanece com os pesquisadores. Antes de utilizar ou encaminhar uma declaração, consulte as normas oficiais e as orientações aplicáveis à pesquisa, à instituição, à agência de fomento, ao programa ou ao periódico.

---

**Rastro Científico | Edição CNPq | Manual correspondente à versão 0.4.3**
