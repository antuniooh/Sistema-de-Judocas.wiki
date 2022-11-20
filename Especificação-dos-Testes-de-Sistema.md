**Testes de Sistema realizados**

Especificação dos testes referentes ao sistema


### Caso de Uso: E1 - Adicionar Aluno

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja cadastrando o aluno:

* Preencher o campo "Registro CBJ" = 1123
* Preencher o campo "Nome" = Antonio
* Preencher o campo "CPF" = 111.110.500-71
* Preencher o campo "RG" = 11.057.010-1
* Preencher o campo "Órgão Emissor" = SSP
* Preencher o campo "E-mail" = calebe@hotmail.com
* Preencher o campo "Data de nascimento" = Jul 23, 2001
* Preencher o campo "Telefone 1" = (11) 4002-8922
* Preencher o campo "Telefone 2" = (11) 4089-2222
* Selecionar a opção "Confirmar cadastro"
Verificar se foi retornada a mensagem de confirmação de cadastro do aluno e o seu número de filiado foi fornecido.

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202879980-e5d902e0-11e4-487a-8017-600a69f6d6e0.png)


#### - Cenário 02
Assegurar que o sistema esteja retornando erro quando há campos vazios:

* Não preencher nenhum campo
* Selecionar a opção "Confirmar cadastro"

Verificar se foi retornada uma mensagem informando que dados é necessário corrigir os dados.

##### Resultados
O teste foi concluído e não obteve exito, o sistema não informou que os dados eram inválidos

![image](https://user-images.githubusercontent.com/51217271/202880209-ac55d464-cd1c-4d47-8a86-43b126be1174.png)

### Caso de Uso: E2 - Atualizar Aluno

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja atualizando o registro do aluno corretamente:

* Preencher o campo "Registro FPIJ" = 1
* Selecionar a opção de "Buscar"
* Selecionar o aluno retornado
* Alterar o campo nome para "Antonio Jr II"
* Selecionar a opção de "Atualizar"
* Realizar a busca pelo aluno e confirmar se o novo nome aparece no sistema

Verificar se foi retornada uma mensagem informando que os dados foram atualizados.

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202880550-849f6f17-fbd9-474b-bbb8-c0b1404c405a.png)
![image](https://user-images.githubusercontent.com/51217271/202880564-19701f76-0c15-4489-98ea-fc71481a3db6.png)

#### - Cenário 02

Assegurar que o sistema não esteja atualizando o registro do aluno caso dados inválidos sejam inseridos:

* Preencher o campo "Registro FPIJ" = 1
* Selecionar a opção de "Buscar"
* Selecionar o aluno retornado
* Alterar todos os campos para vazio
* Selecionar a opção de "Atualizar"
* Realizar a busca pelo aluno e confirmar se a atualização aparece no sistema

Verificar se foi retornada uma mensagem informando que os dados inseridos eram invalidos e a atualização não foi feita.

##### Resultados
O teste foi concluído e não obteve exito

![image](https://user-images.githubusercontent.com/51217271/202880659-e1513baa-e192-4c08-ba42-18c56922f131.png)
![image](https://user-images.githubusercontent.com/51217271/202880667-c59ee02a-3c85-4f14-bead-285966a2c09f.png)


### Caso de Uso: E4 - Buscar Aluno

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja retornando os alunos cadastrados:

* Realizar inserções de alguns alunos no sistemas
* Selecionar a opção de "Buscar" sem quaisquer filtros

Verificar se foi retornada uma lista informando todos os alunos.

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202880321-407d0dbe-6429-4cc6-b6dc-096dfb1f1ddf.png)

#### - Cenário 02

Assegurar que o sistema esteja retornando os alunos cadastrados utilizando o filtro de nome:

* Preencher o campo "Nome" = "Antonio"
* Selecionar a opção de "Buscar"

Verificar se foi retornada uma lista com alunos de nome "Antonio".

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202880345-feab7c7a-f7d3-4626-a0c3-1864bbd2c256.png)

#### - Cenário 03

Assegurar que o sistema esteja retornando os alunos cadastrados utilizando o filtro de Registro FPIJ:

* Preencher o campo "Registro FPIJ" = 1
* Selecionar a opção de "Buscar"

Verificar se foi retornada uma lista com um unico aluno de registro FPIJ 1.

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202880366-63a93999-5718-4f0d-b020-de4803e83dd5.png)

#### - Cenário 04

Assegurar que o sistema esteja retornando uma lista de alunos vazia quando não há cadastros feitos:

* Preencher o campo "Registro FPIJ" = 10000
* Selecionar a opção de "Buscar"

Verificar se foi retornada uma lista vazia

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202880393-b7e49169-8cdc-47ec-8fd1-e6108ee8b5b8.png)


### Caso de Uso: E5 - Adicionar Professor

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja cadastrando o professor:

* Confirmar que o professor não é aluno
* Preencher o campo "Registro CBJ" = 1111
* Preencher o campo "Nome" = Antonio Sensei
* Preencher o campo "CPF" = 111.110.500-71
* Preencher o campo "RG" = 11.057.010-1
* Preencher o campo "Órgão Emissor" = SSP
* Preencher o campo "E-mail" = calebe@hotmail.com
* Preencher o campo "Data de nascimento" = Jul 23, 2001
* Preencher o campo "Telefone 1" = (11) 4002-8922
* Preencher o campo "Telefone 2" = (11) 4089-2222
* Selecionar a opção "Confirmar cadastro"

Verificar se foi retornada a mensagem de confirmação de cadastro do professor e o seu número de filiado foi fornecido.

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202927291-e3e57b55-5517-43ff-bcf4-50bbaf1157ec.png)

#### - Cenário 02
Assegurar que o sistema esteja retornando erro quando há campos vazios:

* Confirmar que o professor não é aluno
* Não preencher nenhum campo
* Selecionar a opção "Confirmar cadastro"

Verificar se foi retornada uma mensagem informando que dados é necessário corrigir os dados.

##### Resultados
O teste foi concluído e não obteve exito, o sistema não informou que os dados eram inválidos

![image](https://user-images.githubusercontent.com/51217271/202927304-5a4976bc-13ac-44f2-a8d1-59a92e31ecfe.png)

#### - Cenário 03

Assegurar que o sistema esteja não esteja cadastrando o professor que já foi aluno:

* Confirmar que o professor é aluno

Verificar se foi retornada a lista de cadastro de professores e seus números de filiado foram fornecidos.

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202927452-9678b9e6-da5b-4de3-86f7-ff859f4f48e3.png)

### Caso de Uso: E6 - Atualizar Professor

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja atualizando o registro do professor corretamente:

* Preencher o campo "Registro FPIJ" = 8
* Selecionar a opção de "Buscar"
* Selecionar o professor retornado
* Alterar o campo nome para "Antonio Jr II"
* Selecionar a opção de "Atualizar"
* Realizar a busca pelo aluno e confirmar se o novo nome aparece no sistema

Verificar se foi retornada uma mensagem informando que os dados foram atualizados.

##### Resultados
O teste foi concluído e não obteve exito


![image](https://user-images.githubusercontent.com/51217271/202927533-5f0ba94c-c556-4a69-88df-be123b31ddb7.png)
![image](https://user-images.githubusercontent.com/51217271/202927547-e03fa4c4-1c02-4330-a83e-16d788a8982d.png)

#### - Cenário 02

Assegurar que o sistema não esteja atualizando o registro do professor caso dados inválidos sejam inseridos:

* Selecionar um professor da lista
* Alterar todos os campos para vazio
* Selecionar a opção de "Atualizar"
* Realizar a busca pelo professor e confirmar se a atualização aparece no sistema

Verificar se foi retornada uma mensagem informando que os dados inseridos eram invalidos e a atualização não foi feita.

##### Resultados
O teste foi concluído e não obteve exito

![image](https://user-images.githubusercontent.com/51217271/202927624-c6e1e229-cb60-4602-9db8-ca47535b949e.png)
![image](https://user-images.githubusercontent.com/51217271/202927642-e23aa848-c247-4a54-b046-e1a0aa23452a.png)

### Caso de Uso: E8 - Buscar Professor

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja retornando os professores cadastrados:

* Realizar inserções de alguns professores no sistema
* Selecionar a opção de "Buscar" sem quaisquer filtros

Verificar se foi retornada uma lista informando todos os professores.

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202927974-b448389a-b216-40ec-b5b0-f7ca167f9b34.png)

#### - Cenário 02

Assegurar que o sistema esteja retornando os professores cadastrados utilizando o filtro de nome:

* Preencher o campo "Nome" = "Antonio Sensei"
* Selecionar a opção de "Buscar"

Verificar se foi retornada uma lista com professores de nome "Antonio Sensei".

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928004-90b73759-d4df-416d-a296-11b27008c6e7.png)

#### - Cenário 03

Assegurar que o sistema esteja retornando os professores cadastrados utilizando o filtro de Registro FPIJ:

* Preencher o campo "Registro FPIJ" = 8
* Selecionar a opção de "Buscar"

Verificar se foi retornada uma lista com um unico professor de registro FPIJ 8.

##### Resultados
O teste foi concluído e não obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928024-cacc1f25-cb2e-4205-a8f5-218ea8e374df.png)

#### - Cenário 04

Assegurar que o sistema esteja retornando uma lista de professores vazia quando não há cadastros feitos:

* Preencher o campo "Registro FPIJ" = 10000
* Selecionar a opção de "Buscar"

Verificar se foi retornada uma lista vazia

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928065-c07d1779-66c7-4d0f-b550-f0fcf0a2843c.png)

### Caso de Uso: E9 - Adicionar Entidade

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja cadastrando o professor:

* Confirmar que o professor não é aluno
* Preencher o campo "Entidade" = Calebe school
* Preencher o campo "CNPJ" = 111.110.500-71
* Preencher o campo "Telefone 1" = (11) 4002-8922
* Preencher o campo "Telefone 2" = (11) 4089-2222
* Preencher o campo "Rua" = Calebe Street
* Preencher o campo "Numero" = 8
* Preencher o campo "Bairro" = Bairro
* Preencher o campo "Cidade" = SBC
* Preencher o campo "Estado" = SP
* Preencher o campo "CEP" = 09841-100

* Selecionar a opção "Confirmar cadastro"

Verificar se foi retornada a mensagem de confirmação de cadastro da entidade .

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928419-8f896985-5f12-487d-bd4f-bfc9178be126.png)

#### - Cenário 02
Assegurar que o sistema esteja retornando erro quando há campos vazios:

* Não preencher nenhum campo
* Selecionar a opção "Confirmar cadastro"

Verificar se foi retornada uma mensagem informando que dados é necessário corrigir os dados.

##### Resultados
O teste foi concluído e não obteve exito, o sistema não informou que os dados eram inválidos

![image](https://user-images.githubusercontent.com/51217271/202928457-c84c2e23-0cfd-4c55-8aab-19b41fd82f92.png)

### Caso de Uso: E10 - Atualizar Entidade

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja atualizando o registro da entidade corretamente:

* Preencher o campo "Nome" = Calebe school
* Selecionar a opção de "Buscar"
* Selecionar a entidade retornada
* Alterar o campo entidade para "Calebe escolinha"
* Selecionar a opção de "Atualizar"
* Realizar a busca peloa entidade e confirmar se o novo nome aparece no sistema

Verificar se foi retornada uma mensagem informando que os dados foram atualizados.

##### Resultados
O teste foi concluído e não obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928526-97390d0f-8f75-4f64-98d2-b9eafb40d748.png)
![image](https://user-images.githubusercontent.com/51217271/202928547-07ccd46e-0743-4369-b3ed-a795e5984eca.png)

#### - Cenário 02

Assegurar que o sistema não esteja atualizando o registro da entidade caso dados inválidos sejam inseridos:

* Selecionar uma entidade da lista
* Alterar todos os campos para vazio
* Selecionar a opção de "Atualizar"
* Realizar a busca pela entidade e confirmar se a atualização aparece no sistema

Verificar se foi retornada uma mensagem informando que os dados inseridos eram invalidos e a atualização não foi feita.

##### Resultados
O teste foi concluído e não obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928582-93469c41-d538-4bd4-bce7-f89ba3c8444c.png)
![image](https://user-images.githubusercontent.com/51217271/202928593-b392e890-33b0-435f-b2df-7f76c5a0a154.png)

### Caso de Uso: E12 - Buscar Entidade

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja retornando as entidades cadastrados:

* Realizar inserções de algumas entidades no sistema
* Selecionar a opção de "Buscar" sem quaisquer filtros

Verificar se foi retornada uma lista informando todos as entidades.

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928802-830263de-ff79-44ce-bd58-0313fb1de738.png)

#### - Cenário 02

Assegurar que o sistema esteja retornando as entidades cadastradas utilizando o filtro de nome:

* Preencher o campo "Nome" = "Antonio Aulas"
* Selecionar a opção de "Buscar"

Verificar se foi retornada uma lista com entidades de nome "Antonio Aulas".

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928840-dfd554b2-caa5-48ed-9093-9eae34b61fbe.png)

#### - Cenário 03

Assegurar que o sistema esteja retornando uma lista de entidades vazia quando não há cadastros feitos:

* Preencher o campo "Nome" = Jao lindo 00
* Selecionar a opção de "Buscar"

Verificar se foi retornada uma lista vazia

##### Resultados
O teste foi concluído e obteve exito

![image](https://user-images.githubusercontent.com/51217271/202928877-efd3470d-5ab8-4089-994e-b3d90ff98adf.png)

### Caso de Uso: H13 - Emitir relatórios

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja emitindo o relatório de alunos:

* Realizar inserções de alguns alunos no sistemas
* Selecionar a opção de "Emitir Relatórios de Alunos"

Verificar se foi retornada um relatório de alunos.

##### Resultados
O teste foi concluído e não obteve exito, pois o sistema não retornou nada

![image](https://user-images.githubusercontent.com/51217271/202929043-6e45e5a1-cdfc-4e8b-b402-71b6c538a585.png)

#### - Cenário 02

Assegurar que o sistema esteja emitindo o relatório de professores:

* Realizar inserções de alguns alunos no sistemas
* Selecionar a opção de "Emitir Relatórios de Professores"

Verificar se foi retornada um relatório de professores.

##### Resultados
O teste foi concluído e não obteve exito, pois o sistema não retornou nada

![image](https://user-images.githubusercontent.com/51217271/202929043-6e45e5a1-cdfc-4e8b-b402-71b6c538a585.png)

#### - Cenário 03

Assegurar que o sistema esteja emitindo o relatório de entidades:

* Realizar inserções de alguns alunos no sistemas
* Selecionar a opção de "Emitir Relatórios de Entidades"

Verificar se foi retornada um relatório de entidades.

##### Resultados
O teste foi concluído e não obteve exito, pois o sistema não retornou nada

![image](https://user-images.githubusercontent.com/51217271/202929043-6e45e5a1-cdfc-4e8b-b402-71b6c538a585.png)

### Caso de Uso: H15 - Emitir relatório de aniversariantes do mês

### - Roteiro de Testes

#### - Cenário 01

Assegurar que o sistema esteja emitindo o relatório de aniversariantes:

* Realizar inserções de alguns alunos no sistemas
* Selecionar a opção de "Emitir Relatórios de Aniversariantes do Mês"

Verificar se foi retornada um relatório de aniversariantes.

##### Resultados
O teste foi concluído e não obteve exito, pois o sistema não retornou nada

![image](https://user-images.githubusercontent.com/51217271/202929043-6e45e5a1-cdfc-4e8b-b402-71b6c538a585.png)
