### DESCRIÇÃO
Realizar a enturmação do aluno 

### ATORES
1. Secretária
2. Coordenador

### FLUXO PRINCIPAL
1. Usuário acessa o link "Enturmar turma";
2. Sistema mostra as turmas disponíveis no ano letivo atual;
3. Usuário seleciona a turma;
4. Sistema mostra os alunos que estão naquela turma;
5. Usuário pesquisa nome dos alunos;
6. Sistema mostra alunos apto a entrar na turma selecionada;
7. Usuário seleciona os alunos qu vão fazer da turma;
8. Usuário clica em "Enturmar turma";
9. Sistema valida regra RN1 - Validar número máximo de alunos por turma;
10. Sistema valida regra RN2 - Não permitir enturmação de aluno com pendência na biblioteca;
11. Sistema valida regra RN3 - Não permitir enturmação de aluno com pendência financeira;
12. Sistema atualiza listagem de alunos na turma;
13. Usuário seleciona opção "Finalizar";
14. Sistema atualiza listagem de turmas com contadores.

### FLUXO ALTERNATIVOS
#### Alternativa ao passo 9
1. Usuário seleciona alunos demais;
2. Sistema mostra a mensagem "Turma cheia";
3. Sistema não efetua a enturmação"

### ESTRUTURA DE DADOS
#### ENTURMAÇÃO
1. NOME DO ALUNO;
2. TURMA;
3. DATA/HORA;
4. USUÁRIO.

### REGRAS DE NEGÓCIO
1. RN1 - Validar quantidade de alunos na turma;
2. RN2 - Não enturmar alunos com pendência biblioteca;
3. RN3 - Não enturmar alunos com pendência financeira.

### PROTÓTIPOS

1. LISTAGEM DE TURMA

![](https://docs.info.ufrn.br/lib/exe/fetch.php?media=suporte:manuais:sigaa:medio:aluno:matricula:3_copia_copia.png)

2. ALUNOS ENTURMADOS

![](http://moodle.gestaodoensino.net/wiki/images/e/e0/Matricula1f.jpg)

3. CONSULTA DE ALUNOS 

![](https://www.sistemasca.com/img/atualizacoes/103-12.jpg)