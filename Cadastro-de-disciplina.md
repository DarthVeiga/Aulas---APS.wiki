### DESCRIÇÃO
Cadastrar disciplina no sistema

### ATORES
1. Secretária 

### PRÉ-CONDIÇÕES
1. Ter executado o CDU [Cadastro aluno](https://github.com/DarthVeiga/Aulas---APS/wiki/Cadastro-de-disciplina) 
2. Ter executado o CDU [Cadastro professor](https://github.com/DarthVeiga/Aulas---APS/wiki/Cadastro-de-alunos)

### FLUXO PRINCIPAL [juibadsdabyidbyids](https://github.com/prof-ivan-bosnic/work_bsi_aps_2017/wiki/Cadastrar-Turma)
1. Usuário acessa o link "Cadastro de turmas";
2. Sistema mostra consulta de turmas já cadastradas (Nome, Curso, Ano, Disciplina);
3. Usuário clica no botão "Cadastrar";
4. Sistema abre a tela de cadastro (conforme protótipo anexo);
5. Usuário preenche as informações;
6. Usuário clica no botão "Salvar";
7. Sistema validar as regras de negócio (RN1, RN2);
8. Sistema exibe mensagem "Informação salva com sucesso".

### FLUXO ALTERNATIVO
#### Alternativa ao passo 7
1. Usuário não preenche nome da turma;
2. Sistema valida RN1;
3. Sistema exibe mensagem "Nome da turma deve ter 5 caracteres".

### ESTRUTURA DE DADOS

#### TURMA

1. NOME DO ALUNO;
2. ANO ESCOLAR;
3. SALA;
4. DISCIPLINA;
5. CURSO.

### REGRAS DE NEGÓCIO
1. RN1 - Validar nome da turma (tamanho mínimo, não permitir duplicado);
2. RN2 -
