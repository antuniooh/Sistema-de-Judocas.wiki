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
* Preencher o campo "Data de nascimento" = 23/07/2001
* Preencher o campo "Telefone 1" = (11) 4002-8922
* Preencher o campo "Telefone 2" = (11) 4089-2222
* Selecionar a opção "Confirmar cadastro"
Verificar se foi retornada a mensagem de confirmação de cadastro do aluno e o seu número de filiado foi fornecido.


#### - Cenário 02
Assegurar que o sistema esteja retornando erro quando há campos vazios:

* Preencher o campo "Registro CBJ" = 1123
* Preencher o campo "Nome" = Carlos Araújo
* Preencher o campo "CPF" = 42040.500-70
* Preencher o campo "RG" = 50057.060-7
* Preencher o campo "Órgão Emissor" = SSP
* Preencher o campo "E-mail" = 123carlos.araujo@hotmail
* Preencher o campo "Data de nascimento" = 05/03/1986
* Preencher o campo "Telefone 1" = (94) 2576-4833
* Preencher o campo "Telefone 2" = (79) 2717-5668
* Selecionar a opção "Confirmar cadastro"

Verificar se foi retornada uma mensagem informando que dados é necessário corrigir os dados.

##### Resultados


| Cenários         | Resultado                                                                                                                                             |   | Evidência
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| 001           | Sucesso                                                                                                                               |  ![image](https://user-images.githubusercontent.com/51217271/202879951-40c9532d-e7bb-4ea7-8fcd-b211f5bbd8b7.png)|
| 002            | Primário: Secretário Secundário:Aluno, Professor                                                                                                                 |   |
| 003          | Alta                                                                                                                                                             |   |
