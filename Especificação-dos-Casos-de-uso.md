# Casos de uso


Caso de Uso | E1 - Adicionar Aluno
-- | --
Descrição | Registra dados do aluno no sistema
Ator(es) | Primário: SecretárioSecundário: Aluno, Professor
Prioridade | Alta
Risco | Baixo
Pre-condições / Suposições | 1. O secretário está com o sistema iniciado na tela principal.2. A taxa de filiação já foi paga;
Trigger | O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação;
Fluxo de Eventos | 1. O Aluno ou Professor solicita filiação de um aluno;2. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;3. O Sistema exibe a tela de cadastro de alunos;4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;5. O Secretário insere os dados do Aluno no sistema;6. O Secretário seleciona a opção “Confirmar Cadastro”;7. O Sistema confirma a filiação do Aluno e fornece o número de filiado;
Fluxo Alternativo | 6.a Dados inválidos foram fornecidos6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;6.a.2 Retorna para o passo 3.6.b Dados obrigatórios não foram fornecidos6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;6.b.2 Retorna para o passo 3.
Pós-condições | 1. O Sistema emitir carteira de filiado
Requisitos não-funcionais relacionados | E1-1. UsabilidadeE1-2. Confiabilidade

<br style="box-sizing: border-box; color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><hr style="box-sizing: content-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; background-color: var(--color-border-default); border: 0px; padding: 0px; color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><br class="Apple-interchange-newline">
