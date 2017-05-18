### DESCRIÇÃO
Cadastrar do aluno no sistema

### ATORES
1. Secretária

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastro de alunos";
2. Sistema mostra consulta de alunos já cadastrados;
3. Usuário clica no botão "Cadastrar";
4. Sistema abre a tela de cadastro (conforme protótipo anexo);
5. Usuário preenche as informações;
6. Usuário clica no botão "Salvar";
7. Sistema validar as regras de negócio (RN1, RN2);
8. Sistema exibe mensagem "Informação salva com sucesso".

### FLUXO ALTERNATIVOS
#### Alternativa ao passo 7
1. Usuário não preenche nome do aluno e CPF;
2. Sistema valida RN1 e RN2;
3. Sistema exibe mensagem "Nome do aluno e CPF não estão preenchidos"

### ESTRUTURA DE DADOS
#### ALUNO
1. NOME DO ALUNO;
2. ENDEREÇO;
3. TELEFONE;
4. CPF.

### REGRAS DE NEGÓCIO
1. RN1 - Validar campo obrigatório (NOME, CPF).
2. RN2 - Verificar se tem número do CPF cadastrado.