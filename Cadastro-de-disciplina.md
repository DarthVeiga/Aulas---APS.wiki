### DESCRIÇÃO
Cadastrar disciplina no sistema

### ATORES
1. Secretária 

### PRÉ-CONDIÇÕES
1. Ter executado o CDU [Cadastro curso](https://github.com/DarthVeiga/Aulas---APS/wiki/Cadastro-de-curso) 
2. Ter executado o CDU [Cadastro professor](https://github.com/DarthVeiga/Aulas---APS/wiki/Cadastro-de-professores)

### FLUXO PRINCIPAL 
1. Usuário acessa o link "Cadastro de disciplina";
2. Sistema mostra consulta de disciplinas já cadastradas (alunos, professores);
3. Usuário clica no botão "Cadastrar";
4. Sistema abre a tela de cadastro (conforme protótipo anexo);
5. Usuário preenche as informações;
6. Usuário clica no botão "Salvar";
7. Sistema validar as regras de negócio (RN1);
8. Sistema exibe mensagem "Informação salva com sucesso".

### FLUXO ALTERNATIVO
#### Alternativa ao passo 7
1. Usuário não preenche nome da disciplina;
2. Sistema valida RN1;
3. Sistema exibe mensagem "Nome da disciplina não está preenchido".

### ESTRUTURA DE DADOS

#### DISCIPLINA

1. NOME DA DISCIPLINA;
2. NOME DO PROFESSOR;
3. SALA;

### REGRAS DE NEGÓCIO
1. RN1 - Validar campo obrigatório (NOME DO ALUNO, NOME DO PROFESSOR E SALA).