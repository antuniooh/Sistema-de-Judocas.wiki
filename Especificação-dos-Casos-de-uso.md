# Casos de uso
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">2.FORMULÁRIO DE CASOS DE USO</h2>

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

