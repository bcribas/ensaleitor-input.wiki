# A configuração

Cada Turma independente deverá possuir um arquivo com o nome sendo o Código e a Turma da disciplina.

Cada arquivo de disciplina deverá possuir as seguintes configurações:
  * **professor** email do professor, exemplo: ribas
  * **aulas** número de aulas por semana, exemplo: 4
  * **agrupamento** como as aulas devem ser agrupadas, exemplo: 2 2
  * **salas** salas em que pode acontecer, ex: M108
  * **turnos** slots de horário que a disciplina pode acontecer, ex: 2m2 2m3 2m4 2m5 4m2 4m3 4m4 4m5
    * Coloque os turnos em ordem
  * **fullname** nome da disciplina, exemplo: Algoritmos e Estruturas de Dados 1
  * **periodo** período da disciplina, exemplo: 2CP
    * Atenção, o _formuleitor_ evita que disciplinas do mesmo período ocorram no mesmo horário
  * **localthreshold** mínima distância entre as aulas do agrupamento.
    * **10** -> evita pegar intervalos, exemplo 2m3 2m4 não poderia ocorrer por causa do intervalo entre elas
    * **50** -> pode pegar intervalos do mesmo período do dia, 2m3 2m4 pode acontecer MAS 2m6 2t1 não
    * **200** -> pode pegar aulas de períodos diferentes, ex: 2m6 2t1 e 2t6 2n1, mas evita dias diferentes
    * **600** -> permite pegar aulas de dias diferentes como agrupamento, ex: 2n5 3m1
  * **alias** Outras turmas da disciplina que acontecem no mesmo horário, na mesma sala, com o mesmo professor
  * **departamento** departamento da disciplina

Note que o **localthreshold** é um intervalo. Veja as configurações de
distância e conjunto de salas:
  * [[turnos]] - Lista de turnos disponíveis e distância entre eles
  * [[turnos-semana]] - Dias da semana (para o *interpreteitor-web*)
  * [[salas]] - Conjunto de salas

Por exemplo, para a disciplina PG21NB-1ELA, deverá ter o arquivo de mesmo nome e o seguinte conteúdo:
```
professor rista
aulas 4
agrupamento 2 2
salas V109
turnos 2t2 2t3 2t4 2t5 3t2 3t3 5t2 5t3 6m4 6m5
fullname Programação 1
periodo 1MCEA
localthreshold 20
alias  CP21NB-1CVEA CP21NB-1MCEA
departamento DAINF
```

# Criando Novas disciplinas

Para criar novas disciplinas, basta que você crie um novo arquivo seguindo as orientações descritas acima!

# Removendo Disciplinas

Para remover as disciplinas você pode fazer de 2 maneiras:
 1) Remover o arquivo da disciplina, basta abrir o arquivo de configuração, clicar em 'Edit Page' e depois em 'Delete Page', assim as informações serão apagadas.
 2) Na configuração da disciplina, troque a variável 'departamento' para o nome 'desabilitado'

Em ambos os casos lembre-se de atualizar a página do departamento removendo a disciplina.