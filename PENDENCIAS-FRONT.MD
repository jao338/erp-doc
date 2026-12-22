# ERP Frontend — Lista de correções e melhorias pendentes: 

# ERP Frontend — Lista de correções e melhorias

## 1. Organização e responsabilidades

### 1.1. Refatorar o composable `useHelpers.ts`
- Dividir o arquivo em módulos menores, agrupando funções por responsabilidade.
- Manter nos composables apenas funcionalidades que dependem de reatividade ou do ciclo de vida do Vue.
- Mover funções puras e genéricas para arquivos de utilitários (`utils`).
- Evitar que `useHelpers.ts` continue concentrando funcionalidades sem relação entre si.

### 1.2. Remover UUIDs de entidades das Stores
- Remover das Stores os UUIDs de entidades que já estão disponíveis nos parâmetros da rota.
- Utilizar `useRoute()` para obter o UUID diretamente da URL.
- Considerar a rota como fonte de verdade para a entidade atualmente selecionada.
- Garantir que o acesso direto a uma página e a atualização do navegador continuem funcionando corretamente.

### 1.3. Revisar a responsabilidade dos Services
- Revisar os Services que apenas repassam chamadas para o `useApi`, sem adicionar uma responsabilidade própria.
- Manter Services quando centralizarem endpoints de um domínio ou concentrarem operações que façam sentido pertencer àquela entidade.
- Evitar abstrações vazias criadas apenas para intermediar chamadas HTTP.

## 2. Autenticação e gerenciamento de sessão

### 2.1. Validar a sessão ao inicializar a aplicação
- Implementar a validação da sessão do usuário por meio do endpoint `/api/me`.
- Executar essa validação durante a inicialização da aplicação.
- Adicionar um estado `initialized` na Store de autenticação para distinguir uma sessão ainda não verificada de uma sessão não autenticada.
- Manter os dados do usuário em memória, evitando tratar informações persistidas no `localStorage` como prova de autenticação.
- Considerar o backend como autoridade sobre a autenticação e autorização do usuário.

### 2.2. Melhorar o tratamento de respostas HTTP no interceptor
- Diferenciar os tratamentos de respostas `401`, `403` e `419`.
- Não redirecionar para o login indiscriminadamente diante de qualquer uma dessas respostas.
- Evitar múltiplos redirecionamentos ou execuções duplicadas do fluxo de encerramento de sessão quando várias requisições falharem simultaneamente.
- Preservar a propagação dos erros com `Promise.reject(error)`, permitindo que os componentes e as chamadas que originaram a requisição tratem suas próprias falhas.
- Avaliar uma recuperação controlada do token CSRF quando aplicável, evitando tentativas infinitas ou repetidas.

## 3. Configuração e ambiente

### 3.1. Centralizar a configuração da API
- Manter a URL base da API configurada por meio de variáveis de ambiente (`.env`).
- Garantir que os endpoints utilizados pelo Axios e a configuração necessária para o Laravel Sanctum respeitem essa configuração.
- Verificar se os valores utilizados no build correspondem corretamente ao ambiente de execução.

## 4. Critérios de conclusão

- [ ] As responsabilidades dos composables e utilitários estão separadas e organizadas.
- [ ] As Stores não mantêm dados de rota que podem ser obtidos diretamente pela URL.
- [ ] Os Services possuem responsabilidades claras e não atuam apenas como intermediários vazios.
- [ ] A sessão é validada pelo backend durante a inicialização da aplicação.
- [ ] O estado de inicialização da autenticação é tratado corretamente.
- [ ] O interceptor diferencia adequadamente respostas `401`, `403` e `419`.
- [ ] Falhas de requisição não provocam redirecionamentos ou encerramentos de sessão duplicados.
- [ ] Os erros continuam sendo propagados para quem realizou a chamada.
- [ ] A configuração da API funciona por variáveis de ambiente nos diferentes ambientes.
