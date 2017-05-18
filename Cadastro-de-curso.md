### DESCRIÇÃO
Cadastrar os cursos no sistema

### ATORES
1. Secretária 

### PRÉ-CONDIÇÕES
1. Ter executado o CDU [Cadastro disciplina](https://github.com/DarthVeiga/Aulas---APS/wiki/Cadastro-de-disciplina) 

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastro de curso";
2. Sistema mostra consulta de cursos já cadastradas (Nome do curso);
3. Usuário clica no botão "Cadastrar";
4. Sistema abre a tela de cadastro (conforme protótipo anexo);
5. Usuário preenche as informações;
6. Usuário clica no botão "Salvar";
7. Sistema validar as regras de negócio (RN1);
8. Sistema exibe mensagem "Informação salva com sucesso".

### FLUXO ALTERNATIVO
#### Alternativa ao passo 7
1. Usuário não preenche nome do curso;
2. Sistema valida RN1;
3. Sistema exibe mensagem "Nome do curso deve ser preenchido".

### ESTRUTURA DE DADOS

#### TURMA

1. NOME DO ALUNO;
2. DISCIPLINA.

### REGRAS DE NEGÓCIO
1. RN1 - Validar campo obrigatório (NOME DO ALUNO, DISCIPLINA E TURMA).