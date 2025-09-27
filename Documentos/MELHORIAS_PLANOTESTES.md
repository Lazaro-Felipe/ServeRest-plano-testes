# Melhorias aplicadas no Plano de Testes – ServeRest

## Base do feedback recebido
- Plano consistente e bugs bem registrados.
- Necessário reforçar testes de borda.
- Detalhar mensagens de erro.
- Ampliar cenários de carrinhos.

## Melhorias aplicadas

### 1. Cobertura
- Adicionados cenários de borda:
  - Usuário com nome >255 caracteres.
  - Produto com quantidade negativa.
  - Requisição com payload vazio.
- Expansão da cobertura do endpoint `/carrinhos` para contemplar criação, exclusão e validação de mensagens de erro.

### 2. Mensagens de erro
- Definidas mensagens esperadas para casos negativos, por exemplo:
  - "Email já cadastrado"
  - "Usuário não encontrado"
  - "Produto não pode ser excluído pois está em carrinho"
  - "Email e/ou senha inválidos"

### 3. Carrinhos
- Ampliados cenários de teste:
  - Criar carrinho válido → 201
  - Criar carrinho sem token → 401
  - Criar carrinho com produto inexistente → 400
  - Excluir carrinho válido → 200
  - Excluir carrinho sem token → 401
  - Excluir carrinho inexistente → 404
  - Listar carrinhos sem login → 200 (lista vazia)

### 4. Priorização
- **P0 (alta prioridade):** login, criação de usuário, criação de produto, criação de carrinho.
- **P1 (média prioridade):** CRUD completo de usuários e produtos, duplicidade.
- **P2 (baixa prioridade):** cenários negativos adicionais e de borda.

### 5. Automação
- **Ferramenta anterior:** Postman (mantido como histórico).
- **Nova ferramenta:** Robot Framework, para automação de APIs REST.
- **Planejamento técnico:**
  - Biblioteca: RequestsLibrary.
  - Estrutura planejada:
    ```
    suites/usuarios/
    suites/produtos/
    suites/carrinhos/
    resources/keywords.robot
    variables/variables.robot
    ```
  - Execução: `robot -d results suites/`
  - Relatórios: HTML e JUnit, com possibilidade de integração futura ao Jira/QAlity.

## Conclusão
O plano de testes da ServeRest foi reforçado com cenários mais robustos, mensagens de erro detalhadas e maior cobertura do recurso de carrinhos. 
Além disso, foi planejado o incremento do Robot Framework, garantindo repetibilidade, relatórios mais completos e integração futura com ferramentas de gestão de testes.
