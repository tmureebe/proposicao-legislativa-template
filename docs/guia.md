# Sua primeira proposição pelo navegador

![Roteiro ilustrado com as telas de criação, edição e publicação](passos.svg)

1. **Crie sua cópia.** Entre no GitHub (use **Sign up** se precisar criar uma conta gratuita). Abra a página do modelo. Clique no botão **Use this template → Create a new repository**. Em **Owner**, selecione sua conta. Em **Repository name**, use um nome curto, por exemplo `bibliotecas-abertas`. Marque **Public** e clique em **Create repository**.
2. **Escreva a minuta.** Na aba **Code** da sua cópia, clique em `texto.md` e depois no lápis **Edit this file**. Substitua o exemplo pelo título, os artigos e a justificação. Use **Preview** para conferir. Clique em **Commit changes**, escreva uma descrição como “Primeira minuta” e confirme no ramo padrão. Um commit guarda uma versão que você pode consultar depois.
3. **Preencha a ficha.** Abra `proposicao.json` e edite os valores entre aspas. Mantenha as chaves, vírgulas e aspas do exemplo. Use seu nome público em `autor`, um assunto em `tema` e uma frase de resumo em `ementa`. Copie os valores de `tipo`, `esfera` e `situacao` das listas em `schema.json`. Mantenha `versao` como `"1"`. Salve com **Commit changes**.
4. **Confira.** Abra **Actions → Validar proposição** e selecione a execução mais recente. Um sinal verde indica que a ficha e o texto passaram pela validação. Se aparecer um X, abra **validar** e a etapa do comando Python para ler a mensagem. Corrija o arquivo e salve novamente.
5. **Entre no catálogo.** Na página inicial da sua cópia, clique na engrenagem ao lado de **About**. Em **Topics**, digite `proposicao-legislativa-br`, pressione Enter e clique em **Save changes**. O tópico precisa aparecer na sua página. Se criou um fork, confira também **Settings → General → Features → Issues** para habilitar a discussão.
6. **Encontre e atualize.** Após a próxima coleta bem-sucedida e a indexação do GitHub, busque seu título no portal. Se estiver ausente, abra **Baixar índice JSON e pendências** e procure o nome do repositório. Para revisar, edite e salve como no passo 2. Na página de `texto.md`, **History** mostra as versões anteriores. Para retirar a proposta do índice, remova o tópico em **About**.

**Fork** cria uma cópia vinculada ao original. **Issue** abre uma discussão. **Pull request** envia uma sugestão de mudança que a pessoa responsável pode revisar e aceitar.

