# ERP Backend — Lista de correções e melhorias pendentes

## 1. Correções críticas

### 1.1. Corrigir o controle de preço nas vendas
- Remover `preco_unitario` dos dados informados pelo cliente na criação de vendas.
- Buscar o preço de venda diretamente do cadastro do produto (`sale_price`).
- Calcular subtotal, total e lucro exclusivamente no backend.
- Caso sejam permitidos descontos, implementar regras específicas de validação e autorização.
- Criar testes para impedir que o cliente manipule os valores da venda.

Arquivos principais:
- `domain/Models/Sale/Requests/SaleRequest.php`
- `domain/Models/Sale/Actions/CreateAction.php`

### 1.2. Padronizar a precisão dos valores financeiros
- Evitar operações monetárias utilizando `float`.
- Adotar valores inteiros em centavos ou uma solução de precisão decimal.
- Revisar cálculos de subtotal, total, lucro e custo médio.
- Garantir consistência entre os valores calculados e os armazenados no banco.
- Padronizar o tratamento de arredondamentos.
- Criar testes para operações financeiras.

Arquivos principais:
- `domain/Models/Sale/Actions/CreateAction.php`
- `domain/Models/Shopping/Actions/CreateAction.php`
- `domain/Models/ShoppingItem/ShoppingItem.php`
- `domain/Models/Product/Product.php`

### 1.3. Corrigir o cancelamento de compras
- Não excluir compras que já foram efetivamente registradas.
- Implementar um estado de cancelamento.
- Preservar os itens e os valores originais da compra.
- Validar se existe estoque suficiente antes de reverter uma entrada.
- Impedir que o cancelamento gere estoque negativo.
- Registrar as movimentações inversas de estoque.
- Garantir que toda a operação aconteça dentro de uma transação.
- Registrar data, usuário e motivo do cancelamento.

Arquivo principal:
- `domain/Models/Shopping/Actions/CancelAction.php`

### 1.4. Implementar autorização com Gates e Policies
- Definir permissões por operação e recurso.
- Criar Gates ou Policies para os principais módulos.
- Diferenciar permissões de consulta, criação, edição e cancelamento.
- Aplicar as verificações nos endpoints protegidos.
- Impedir que qualquer usuário autenticado execute operações sem autorização.
- Criar testes para acessos permitidos e negados.

### 1.5. Implementar testes automatizados
- Criar testes Feature e Integration para os principais fluxos.
- Testar login com credenciais válidas e inválidas.
- Testar login de usuários bloqueados.
- Testar o bloqueio após cinco tentativas inválidas de OTP.
- Testar primeiro acesso com usuário inexistente.
- Testar cadastro, atualização e exclusão de produtos.
- Testar criação e cancelamento de compras.
- Testar criação e cancelamento de vendas.
- Testar atualização de estoque.
- Testar cálculos financeiros.
- Testar operações simultâneas sobre o mesmo produto.
- Testar permissões de acesso.
- Executar a suíte completa antes de integrar alterações.

## 2. Melhorias importantes

### 2.1. Implementar auditoria e movimentações de estoque
- Criar uma entidade `StockMovement`.
- Criar uma tabela para registrar movimentações de estoque.
- Registrar entradas por compras.
- Registrar saídas por vendas.
- Registrar devoluções por cancelamentos.
- Registrar ajustes manuais.
- Armazenar produto, quantidade, tipo de movimentação, origem, usuário responsável e data.
- Preservar o histórico das movimentações.
- Impedir alterações silenciosas no histórico.
- Garantir que a atualização do estoque e o registro da movimentação sejam atômicos.

### 2.2. Corrigir o cancelamento de vendas
- Preservar os valores originais de vendas canceladas.
- Não zerar `total` e `profit` durante o cancelamento.
- Manter os itens da venda para consulta histórica.
- Registrar data, usuário e motivo do cancelamento.
- Devolver o estoque por meio de movimentações registradas.
- Impedir o cancelamento duplicado.
- Garantir que a operação seja transacional.

Arquivo principal:
- `domain/Models/Sale/Actions/CancelAction.php`

### 2.3. Fortalecer a segurança do OTP
- Definir uma política de desbloqueio de usuários.
- Avaliar se a geração de um novo OTP deve zerar as tentativas anteriores.
- Implementar proteção contra envio excessivo de códigos.
- Garantir que códigos utilizados não possam ser reutilizados.
- Revisar a concorrência entre tentativas de validação.
- Garantir que o bloqueio seja persistido corretamente.

Arquivos principais:
- `domain/Auth/Actions/MakeFirstAccessAction.php`
- `domain/Auth/Actions/VerifyCodeAccessAction.php`

### 2.4. Definir expiração e gerenciamento de tokens Sanctum
- Definir o prazo de validade dos tokens.
- Implementar revogação adequada.
- Avaliar sessões simultâneas por dispositivo.
- Garantir a revogação no logout.
- Definir o comportamento após alteração de senha.
- Testar tokens expirados e revogados.

Observação: implementar quando o aplicativo mobile estiver próximo da produção.

### 2.5. Revisar a integridade dos dados
- Revisar as chaves estrangeiras e regras de exclusão.
- Garantir que operações críticas estejam dentro de transações.
- Revisar consultas que utilizam `first()` e dependem exclusivamente de validações HTTP.
- Garantir que as próprias Actions tratem registros inexistentes.
- Adicionar restrições no banco para impedir valores inválidos, como estoque negativo.
- Revisar as regras de exclusão de produtos, clientes e fornecedores.
- Testar operações concorrentes.

### 2.6. Revisar os casts e a tipagem dos Models
- Corrigir o cast de `ativo` para `active` em `Sale.php`.
- Revisar os casts de todos os Models.
- Padronizar booleanos, inteiros e datas.
- Evitar casts monetários para `float`.
- Garantir consistência entre os tipos definidos no banco e os utilizados pela aplicação.

## 3. Melhorias de manutenção e documentação

### 3.1. Corrigir e padronizar a documentação
- Corrigir a divergência entre `/api/sales/{uuid}` e `/api/sale/{uuid}` no README.
- Revisar os endpoints documentados.
- Conferir exemplos de requisições e respostas.
- Garantir que o Swagger corresponda ao comportamento real da API.
- Documentar os principais fluxos de negócio.
- Documentar as configurações necessárias para execução local.

### 3.2. Padronizar os Controllers
- Manter Controllers responsáveis pela entrada e saída HTTP.
- Concentrar regras de negócio nas Actions.
- Evitar duplicação de lógica.
- Padronizar respostas e códigos HTTP.
- Revisar os namespaces e dependências.
- Evitar refatorações arquiteturais desnecessárias.

### 3.3. Implementar integração contínua (CI)
- Configurar GitHub Actions.
- Instalar dependências automaticamente.
- Executar os testes automatizados.
- Executar análise estática, caso configurada.
- Verificar a integridade do código em cada Pull Request.
- Impedir a integração de alterações com verificações obrigatórias falhando.

### 3.4. Preparar as configurações de produção
- Revisar o `.env.example`.
- Remover a senha temporária antes da entrega final.
- Garantir `APP_DEBUG=false` em produção.
- Manter credenciais e segredos fora do repositório.
- Revisar permissões de arquivos e diretórios.
- Configurar logs e monitoramento.
- Configurar backups do banco de dados.
- Revisar workers, filas e serviços Docker.
- Validar as configurações de produção antes do deploy.

## 4. Ordem recomendada de execução

1. Corrigir o preço informado pelo cliente na criação de vendas.
2. Padronizar a precisão dos cálculos financeiros.
3. Corrigir o cancelamento de compras.
4. Corrigir o cancelamento de vendas.
5. Implementar testes automatizados dos fluxos financeiros e de estoque.
6. Implementar Gates e Policies.
7. Implementar auditoria e movimentações de estoque.
8. Revisar a integridade dos dados e relacionamentos.
9. Fortalecer a segurança do OTP.
10. Revisar os casts e a tipagem dos Models.
11. Configurar integração contínua.
12. Corrigir e padronizar a documentação.
13. Revisar a organização dos Controllers.
14. Preparar as configurações de produção.
15. Implementar expiração e gerenciamento de tokens quando o aplicativo mobile estiver próximo da produção.

## 5. Observações sobre itens já tratados

As seguintes correções foram realizadas na branch `hotfix/auth` e não precisam ser repetidas:

- Inclusão de `blocked` em `$fillable` e `$casts` do Model `User`.
- Bloqueio de login para usuários com `blocked = true`.
- Tratamento de usuário inexistente em `MakeFirstAccessAction`.
- Correção da contagem de tentativas inválidas de OTP, com bloqueio na quinta tentativa.
- Preservação do comportamento temporário de `verify_at` utilizado para facilitar os testes.

Também permanecem fora do escopo imediato:
- Refatoração de Gates e Policies já foi incluída como pendência futura, não como correção realizada.
- Expiração de tokens ainda não foi implementada.
- A senha temporária do `.env.example` será substituída antes da entrega final.

**Objetivo final:** garantir que o ERP tenha operações financeiras consistentes, estoque confiável, histórico auditável, autorização adequada, testes automatizados e configuração segura para produção.
