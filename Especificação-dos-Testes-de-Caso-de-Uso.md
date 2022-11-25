## 1. Especificação dos Testes de Caso de Uso

<p align="justify"> Esta página irá especificar todos os testes de caso de uso que serão realizados no sistema. </p>

## 2. Testes de Casos de Uso

### 2.1. E1 - Adicionar Aluno

#### 2.1.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</tbody>
</table>

#### 2.1.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Dados do Aluno</td>
    <td>Válidos</td>
    <td>Inválidos</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Cadastrado</td>
    <td>Erro: Dados inseridos são inválidos<br>Solicita correção.</td>
    <td>Erro: faltando dados<br>Solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

#### 2.1.3. Roteiro de Teste

##### 2.1.3.1. Cenário 01

1. Garantir que o aluno não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do aluno válidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi confirmado a filiação do Aluno e se foi fornecido o número de filiado.

<h3>Valores</h3>
<table>
    <tr>
        <th>Nome</th>
        <th>CBJ</th>
        <th>CPF</th>
        <th>E-mail</th>
        <th>Data-nascimento</th>
        <th>RG</th>
        <th>Orgão</th>
        <th>Fone 1</th>
        <th>Fone 2</th>
    </tr>
    <tr>
        <td>Antonio</td>
        <td>111</td>
        <td>111.111.111-11</td>
        <td>toni@hotmail.com</td>
        <td>01/01/91</td>
        <td>22.111.111-6</td>
        <td>SSP</td>
        <td>(11)4002-8922</td>
        <td>94002-4002</td>
    </tr>
</table>
##### 2.1.3.2. Cenário 02

1. Garantir que o aluno não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do aluno inválidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi retornado um erro solicitando dados válidos.

<h3>Valores</h3>
<table>
    <tr>
        <th>Nome</th>
        <th>CBJ</th>
        <th>CPF</th>
        <th>E-mail</th>
        <th>Data-nascimento</th>
        <th>RG</th>
        <th>Orgão</th>
        <th>Fone 1</th>
        <th>Fone 2</th>
    </tr>
    <tr>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
    </tr>
</table>


##### 2.1.3.3. Cenário 03

1. Garantir que o aluno não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados obrigatórios do aluno incompletos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

<h3>Valores</h3>
<table>
    <tr>
        <th>Nome</th>
        <th>CBJ</th>
        <th>CPF</th>
        <th>E-mail</th>
        <th>Data-nascimento</th>
        <th>RG</th>
        <th>Orgão</th>
        <th>Fone 1</th>
        <th>Fone 2</th>
    </tr>
    <tr>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>toni@hotmail.com</td>
        <td>01/01/91</td>
        <td>22.111.111-6</td>
        <td>SSP</td>
        <td>(11)4002-8922</td>
        <td>94002-4002</td>
    </tr>
</table>


<br>

---

<br>

### 2.2. E2 - Atualizar Aluno

#### 2.2.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>Cenário 04</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</tbody>
</table>

#### 2.2.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="5">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
  </tr>
  <tr>
    <td>N° de Registro do Aluno</td>
    <td>Informado</td>
    <td>Não-informado</td>
    <td>Qualquer</td>
    <td>Qualquer</td>
  </tr>
  <tr>
    <td>Dados do Aluno</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Atualizado</td>
    <td>O secretário busca pelo aluno em uma lista.<br>Atualizado. <br></td>
    <td>Erro: Dados inseridos são inválidos<br>Solicita correção.</td>
    <td>Erro: faltando dados<br>Solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

#### 2.2.3. Roteiro de Teste

##### 2.2.3.1. Cenário 01

1. Garantir que o aluno esteja cadastrado.

2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.

3. Executar o teste com dados do aluno válidos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se o aluno procurado está correto
    * Atualizar o aluno com os novos dados do aluno
    * Clicar em "Atualizar Dados"

4. Verificar se foi confirmado a atualização dos dados do Aluno.

##### 2.2.3.2. Cenário 02

1. Garantir que o aluno esteja cadastrado.

2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.

3. Executar o teste com dados do aluno válidos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos do aluno
    * Clicar no botão de "Buscar"
    * Verificar se o aluno procurado está na lista
    * Clicar no aluno procurado
    * Atualizar o aluno com os novos dados do aluno
    * Clicar em "Atualizar Dados"

4. Verificar se foi confirmado a atualização dos dados do Aluno.

##### 2.2.3.3. Cenário 03

1. Garantir que o aluno esteja cadastrado.

2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.

3. a) Executar o teste com dados do aluno inválidos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se o aluno procurado está correto
    * Atualizar o aluno com os novos dados do aluno
    * Clicar em "Atualizar Dados"

3. b) Executar o teste com dados do aluno inválidos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos do aluno
    * Clicar no botão de "Buscar"
    * Verificar se o aluno procurado está na lista
    * Clicar no aluno procurado
    * Atualizar o aluno com os novos dados do aluno
    * Clicar em "Atualizar Dados"

4. Verificar se foi retornado um erro solicitando dados válidos.

##### 2.2.3.4. Cenário 04

1. Garantir que o aluno esteja cadastrado.

2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.

3. a) Executar o teste com dados obrigatórios do aluno incompletos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se o aluno procurado está correto
    * Atualizar o aluno com os novos dados do aluno
    * Clicar em "Atualizar Dados"

3. b) Executar o teste com dados obrigatórios do aluno incompletos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos do aluno
    * Clicar no botão de "Buscar"
    * Verificar se o aluno procurado está na lista
    * Clicar no aluno procurado
    * Atualizar o aluno com os novos dados do aluno
    * Clicar em "Atualizar Dados"

4. Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

<br>

---

<br>

### 2.3. E4 - Buscar Aluno

#### 2.3.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
</tbody>
</table>

#### 2.3.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Dados informados</td>
    <td>Encontrados</td>
    <td>Não encontrados</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Recebe uma lista de alunos.</td>
    <td>Erro: Não foi encontrado nenhum aluno<br>O sistema retorna à tela de busca de alunos.</td>
  </tr>
</tbody>
</table>

#### 2.3.3. Roteiro de Teste

##### 2.3.3.1. Cenário 01

1. Garantir que o aluno esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do aluno válidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Buscar"
4. Verificar se foi retornado a lista dos possíveis alunos.

##### 2.3.3.2. Cenário 02

1. Garantir que o aluno não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do aluno não cadastrado:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Buscar"
4. Verificar se foi retornado uma mensagem de aluno não encontrado.

<br>

---

<br>

### 2.4. E5 - Adicionar Professor

#### 2.4.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</tbody>
</table>

#### 2.4.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Dados do Professor</td>
    <td>Válidos</td>
    <td>Inválidos</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Cadastrado</td>
    <td>Erro: Dados inseridos são inválidos<br>Solicita correção.</td>
    <td>Erro: faltando dados<br>Solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

#### 2.4.3. Roteiro de Teste

##### 2.4.3.1. Cenário 01

1. Garantir que o professor não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do professor válidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi confirmado a filiação do professor e se foi fornecido o número de filiado.

<h3>Valores</h3>
<table>
    <tr>
        <th>Nome</th>
        <th>CBJ</th>
        <th>CPF</th>
        <th>E-mail</th>
        <th>Data-nascimento</th>
        <th>RG</th>
        <th>Orgão</th>
        <th>Fone 1</th>
        <th>Fone 2</th>
    </tr>
    <tr>
        <td>Antonio</td>
        <td>111</td>
        <td>111.111.111-11</td>
        <td>toni@hotmail.com</td>
        <td>01/01/91</td>
        <td>22.111.111-6</td>
        <td>SSP</td>
        <td>(11)4002-8922</td>
        <td>94002-4002</td>
    </tr>
</table>

##### 2.4.3.2. Cenário 02

1. Garantir que o professor não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do professor inválidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi retornado um erro solicitando dados válidos.

<h3>Valores</h3>
<table>
    <tr>
        <th>Nome</th>
        <th>CBJ</th>
        <th>CPF</th>
        <th>E-mail</th>
        <th>Data-nascimento</th>
        <th>RG</th>
        <th>Orgão</th>
        <th>Fone 1</th>
        <th>Fone 2</th>
    </tr>
    <tr>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
    </tr>
</table>


##### 2.4.3.3. Cenário 03

1. Garantir que o professor não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados obrigatórios do professor incompletos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

<h3>Valores</h3>
<table>
    <tr>
        <th>Nome</th>
        <th>CBJ</th>
        <th>CPF</th>
        <th>E-mail</th>
        <th>Data-nascimento</th>
        <th>RG</th>
        <th>Orgão</th>
        <th>Fone 1</th>
        <th>Fone 2</th>
    </tr>
    <tr>
        <td>NULO</td>
        <td>NULO</td>
        <td>NULO</td>
        <td>toni@hotmail.com</td>
        <td>01/01/91</td>
        <td>22.111.111-6</td>
        <td>SSP</td>
        <td>(11)4002-8922</td>
        <td>94002-4002</td>
    </tr>
</table>


<br>

---

<br>

### 2.5. E6 - Atualizar Professor

#### 2.5.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>Cenário 04</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</tbody>
</table>

#### 2.5.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="5">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
  </tr>
  <tr>
    <td>N° de Registro do Professor</td>
    <td>Informado</td>
    <td>Não-informado</td>
    <td>Qualquer</td>
    <td>Qualquer</td>
  </tr>
  <tr>
    <td>Dados do Professor</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Atualizado</td>
    <td>O secretário busca pelo professor em uma lista.<br>Atualizado. <br></td>
    <td>Erro: Dados inseridos são inválidos<br>Solicita correção.</td>
    <td>Erro: faltando dados<br>Solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

#### 2.5.3. Roteiro de Teste

##### 2.5.3.1. Cenário 01

1. Garantir que o professor esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do professor válidos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado está correto
    * Atualizar o professor com os novos dados do professor
    * Clicar em "Atualizar Dados"
4. Verificar se foi confirmado a atualização dos dados do Professor.

##### 2.5.3.2. Cenário 02

1. Garantir que o professor esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do professor válidos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos do professor
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado está na lista
    * Clicar no professor procurado
    * Atualizar o professor com os novos dados do professor
    * Clicar em "Atualizar Dados"
4. Verificar se foi confirmado a atualização dos dados do Professor.

##### 2.5.3.3. Cenário 03

1. Garantir que o professor esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. a) Executar o teste com dados do professor inválidos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado está correto
    * Atualizar o professor com os novos dados do professor
    * Clicar em "Atualizar Dados"
3. b) Executar o teste com dados do professor inválidos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos do professor
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado está na lista
    * Clicar no professor procurado
    * Atualizar o professor com os novos dados do professor
    * Clicar em "Atualizar Dados"
4. Verificar se foi retornado um erro solicitando dados válidos.

##### 2.5.3.4. Cenário 04

1. Garantir que o professor esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. a) Executar o teste com dados obrigatórios do professor incompletos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado está correto
    * Atualizar o professor com os novos dados do professor
    * Clicar em "Atualizar Dados"
3. b) Executar o teste com dados obrigatórios do professor incompletos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos do aluno
    * Clicar no botão de "Buscar"
    * Verificar se o professor procurado está na lista
    * Clicar no professor procurado
    * Atualizar o professor com os novos dados do professor
    * Clicar em "Atualizar Dados"
4. Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

<br>

---

<br>

### 2.6. E8 - Buscar Professor

#### 2.6.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
</tbody>
</table>

#### 2.6.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Dados informados</td>
    <td>Encontrados</td>
    <td>Não encontrados</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Recebe uma lista de professores.</td>
    <td>Erro: Não foi encontrado nenhum aluno<br>O sistema retorna à tela de busca de professor.</td>
  </tr>
</tbody>
</table>

#### 2.6.3. Roteiro de Teste

##### 2.6.3.1. Cenário 01

1. Garantir que o professor esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do professor válidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Buscar"
4. Verificar se foi retornado a lista dos possíveis professores.

##### 2.6.3.2. Cenário 02

1. Garantir que o professor não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do professor não cadastrado:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Buscar"
4. Verificar se foi retornado uma mensagem de professor não encontrado.

<br>

---

<br>

### 2.7. E9 - Adicionar Entidade

#### 2.7.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 5.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 5.b</td>
  </tr>
</tbody>
</table>

#### 2.7.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="4">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
  </tr>
  <tr>
    <td>Dados da Entidade</td>
    <td>Válidos</td>
    <td>Inválidos</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Cadastrado</td>
    <td>Erro: Dados inseridos são inválidos<br>O sistema solicita correção.</td>
    <td>Erro: faltando dados<br>O sistema solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

#### 2.7.3. Roteiro de Teste

##### 2.7.3.1. Cenário 01

1. Garantir que a entidade não esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade válidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi confirmado o cadastro da Entidade.

<h3>Valores</h3>
        <table>
            <tr>
                <th>Nome</th>
                <th>CNPJ</th>
                <th>Fone 1</th>
                <th>Fone 2</th>
                <th>Endereço</th>
            </tr>
            <tr>
                <td>Calebe School</td>
                <td>11.111.111/0001</td>
                <td>(11)4002-8922</td>
                <td>(22)4002-8922</td>
                <td>Rua calebe o dono, 910, Centro, SP</td>
        </table>

##### 2.7.3.2. Cenário 02

1. Garantir que a entidade não esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade inválidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi retornado um erro solicitando dados válidos.

<h3>Valores</h3>
        <table>
            <tr>
                <th>Nome</th>
                <th>CNPJ</th>
                <th>Fone 1</th>
                <th>Fone 2</th>
                <th>Endereço</th>
            </tr>
            <tr>
                <td>Calebe Escolas</td>
                <td>NULO</td>
                <td>NULO</td>
                <td>NULO</td>
                <td>NULO</td>
        </table>

##### 2.7.3.3. Cenário 03

1. Garantir que a entidade não esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados obrigatórios da entidade incompletos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Confirmar cadastro"
4. Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios .

<h3>Valores</h3>
        <table>
            <tr>
                <th>Nome</th>
                <th>CNPJ</th>
                <th>Fone 1</th>
                <th>Fone 2</th>
                <th>Endereço</th>
            </tr>
            <tr>
                <td>NULO</td>
                <td>NULO</td>
                <td>NULO</td>
                <td>NULO</td>
                <td>NULO</td>
        </table>

<br>

---

<br>

### 2.8. E10 - Atualizar Entidade

#### 2.8.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 4.a</td>
  </tr>
</tbody>
</table>

#### 2.8.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="5">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
    <td>03</td>
    <td>04</td>
  </tr>
  <tr>
    <td>N° de Registro da Entidade</td>
    <td>Informado</td>
    <td>Não-informado</td>
    <td>Qualquer</td>
    <td>Qualquer</td>
  </tr>
  <tr>
    <td>Dados da Entidade</td>
    <td>Válido</td>
    <td>Válido</td>
    <td>Inválido</td>
    <td>Faltando</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Atualizada</td>
    <td>O secretário busca pela entidade em uma lista.<br>Atualizada. <br></td>
    <td>Erro: Dados inseridos são inválidos<br>O sistema solicita correção.</td>
    <td>Erro: faltando dados<br>O sistema solicita preenchimento dos campos obrigatórios.</td>
  </tr>
</tbody>
</table>

#### 2.8.3. Roteiro de Teste

##### 2.8.3.1. Cenário 01

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade válidos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se a entidade  procurada está correta
    * Atualizar a entidade com os novos dados da entidade 
    * Clicar em "Atualizar Dados"
4. Verificar se foi confirmado a atualização dos dados da Entidade .

##### 2.8.3.2. Cenário 02

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade válidos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos da entidade 
    * Clicar no botão de "Buscar"
    * Verificar se a entidade procurada está na lista
    * Clicar na entidade procurada
    * Atualizar a entidade com os novos dados da entidade 
    * Clicar em "Atualizar Dados"
4. Verificar se foi confirmado a atualização dos dados da Entidade.

##### 2.8.3.3. Cenário 03

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. a) Executar o teste com dados do professor inválidos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se a entidade  procurada está correta
    * Atualizar a entidade com os novos dados da entidade 
    * Clicar em "Atualizar Dados"
3. b) Executar o teste com dados do professor inválidos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos da entidade 
    * Clicar no botão de "Buscar"
    * Verificar se a entidade procurada está na lista
    * Clicar na entidade procurada
    * Atualizar a entidade com os novos dados da entidade 
    * Clicar em "Atualizar Dados"
4. Verificar se foi retornado um erro solicitando dados válidos.

##### 2.8.3.4. Cenário 04

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. a) Executar o teste com dados obrigatórios da entidade incompletos e N° de registro informado:
    * Verificar se o campo de N° de registro está vazio
    * Inserir o N° de registro
    * Clicar no botão de "Buscar"
    * Verificar se a entidade procurada está correta
    * Atualizar a entidade com os novos dados da entidade 
    * Clicar em "Atualizar Dados"
3. b) Executar o teste com dados obrigatórios da entidade incompletos e N° de registro não informado:
    * Verificar se o campo de N° de registro está vazio
    * Informar os dados conhecidos da entidade 
    * Clicar no botão de "Buscar"
    * Verificar se a entidade procurada está na lista
    * Clicar na entidade procurada
    * Atualizar a entidade com os novos dados da entidade 
    * Clicar em "Atualizar Dados"
4. Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

<br>

---

<br>

### 2.9. E12 - Buscar Entidade

#### 2.9.1. Tabela de Cenários

<table>
<thead>
  <tr>
    <th>Cenários</th>
    <th colspan="2">Sequência de Fluxos</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Cenário 01</td>
    <td>Fluxo principal</td>
    <td></td>
  </tr>
  <tr>
    <td>Cenário 02</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 3.a</td>
  </tr>
  <tr>
    <td>Cenário 03</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.a</td>
  </tr>
  <tr>
    <td>Cenário 04</td>
    <td>Fluxo principal</td>
    <td>Fluxo alternativo 6.b</td>
  </tr>
</tbody>
</table>

#### 2.9.2. Tabela de Decisão

<table>
<thead>
  <tr>
    <th colspan="3">Tabela de Decisão</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>Cenário</b></td>
    <td>01</td>
    <td>02</td>
  </tr>
  <tr>
    <td>Dados informados</td>
    <td>Encontrados</td>
    <td>Não encontrados</td>
  </tr>
  <tr>
    <td><b>Pós-condição</b></td>
    <td>Recebe uma lista de entidades.</td>
    <td>Erro: Não foi encontrada nenhuma entidade<br>O sistema retorna à tela de busca de entidades.</td>
  </tr>
</tbody>
</table>

#### 2.9.3. Roteiro de Teste

##### 2.9.3.1. Cenário 01

1. Garantir que a entidade esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade válidos:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Buscar"
4. Verificar se foi retornado a lista das possíveis entidades.

##### 2.9.3.2. Cenário 02

1. Garantir que a entidade não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidades não cadastrado:
    * Verificar se os campos estão vazios
    * Inserir os dados
    * Clicar no botão de "Buscar"
4. Verificar se foi retornado uma mensagem de entidade não encontrada.