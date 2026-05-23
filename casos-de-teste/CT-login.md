# Casos de Teste — Login
**Site testado:** ParaBank (parabank.parasoft.com)
**Data:** 23/05/2026
**Testadora:** Letícia Miranda

| ID | Cenário | Passos | Resultado Esperado | Status |
|----|---------|--------|--------------------|--------|
| CT01 | Login com dados válidos | 1. Acessar o site 2. Inserir usuário correto 3. Inserir senha correta 4. Clicar em LOG IN | Entrar no sistema com sucesso e ver a mensagem de boas-vindas | 🔴 A testar |
| CT02 | Login com senha incorreta | 1. Acessar o site 2. Inserir usuário correto 3. Inserir senha errada 4. Clicar em LOG IN | Exibir mensagem de erro | 🔴 A testar |
| CT03 | Login com usuário incorreto | 1. Acessar o site 2. Inserir usuário errado 3. Inserir senha correta 4. Clicar em LOG IN | Exibir mensagem de erro | 🔴 A testar |
| CT04 | Login com campos vazios | 1. Acessar o site 2. Não preencher nada 3. Clicar em LOG IN | Exibir mensagem de campo obrigatório | 🔴 A testar |
| CT05 | Login com usuário em branco | 1. Acessar o site 2. Deixar usuário vazio 3. Inserir senha correta 4. Clicar em LOG IN | Exibir mensagem de erro | 🔴 A testar |
| CT06 | Login com senha em branco | 1. Acessar o site 2. Inserir usuário correto 3. Deixar senha vazia 4. Clicar em LOG IN | Exibir mensagem de erro | 🔴 A testar |
