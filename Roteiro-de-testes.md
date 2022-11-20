Sistema para Federação Piauiense de Judô	Versão:  1.0


**Formulário de Casos de Uso**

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
O teste foi concluído e obteve erro, o sistema não informou que os dados eram inválidos

![image](https://user-images.githubusercontent.com/51217271/202880209-ac55d464-cd1c-4d47-8a86-43b126be1174.png)


