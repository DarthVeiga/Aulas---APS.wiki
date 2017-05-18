### DESCRIÇÃO
Cadastrar responsável acadêmico no sistema

### ATORES
1. Secretária 

### PRÉ-CONDIÇÕES
1. Ter executado o CDU [Cadastro aluno](https://github.com/DarthVeiga/Aulas---APS/wiki/Cadastro-de-alunos) 

### FLUXO PRINCIPAL 
1. Usuário acessa o link "Cadastro de responsável acadêmico";
2. Sistema mostra consulta de responsáveis já cadastradas (alunos);
3. Usuário clica no botão "Cadastrar";
4. Sistema abre a tela de cadastro (conforme protótipo anexo);
5. Usuário preenche as informações;
6. Usuário clica no botão "Salvar";
7. Sistema validar as regras de negócio (RN1, RN2);
8. Sistema exibe mensagem "Informação salva com sucesso".

### FLUXO ALTERNATIVO
#### Alternativa ao passo 7
1. Usuário não preenche nome do responsável;
2. Sistema valida RN1 e RN2.
3. Sistema exibe mensagem "Nome do responsável não está preenchido".

### ESTRUTURA DE DADOS

#### RESPONSÁVEL ACADÊMICO

1. CPF DO ALUNO;
2. NOME DO RESPONSÁVEL;
3. TELEFONE.

### REGRAS DE NEGÓCIO
1. RN1 - Validar campo obrigatório (CPF DO ALUNO, NOME DO RESPONSÁVEL);
2. RN2 - Verificar o CPF DO ALUNO.