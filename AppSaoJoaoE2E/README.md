# Automação E2E com Maestro - App "Farmácias São João - Delivery" - br.com.saojoaofarmacias.app (Play Store - 23/09/2025)

## Considerações do Autor
O Maestro é realmente incrível — Foi meu primeiro contato e depois de usá-lo, fica até difícil imaginar voltar ao Selenium. :)
A simplicidade dos comandos e a forma como os testes são estruturados tornam o desenvolvimento muito intuitivo e ágil.
A possibilidade de reexecutar em tempo real, sem precisar de breakpoints ou depuração manual, aumentam muito a produtividade.
Sobre os casos de teste:
Na minha proposta, defini três cenários de busca de produtos, cada um com suas particularidades. Cheguei a considerar a criação de um CT-03 específico apenas para a busca, mas optei por manter a organização atual, já que esse caso seria referenciado nos três subsequentes.
Uma abordagem mais sofisticada, que focaria no aproveitamento do código, seria utilizar o PageObjects com JavaScript, conforme demonstrado na documentação do Maestro. 
Isso exigiria um estudo mais aprofundado do framework em um segundo momento.
Agradeço a oportunidade!

## Objetivo
Automatizar o fluxo crítico E2E do app "Farmácias São João - Delivery", cobrindo:
1. Inicialização do App (limpando cache)
2. Login (email e senha)
3. Seleção e adição de produtos (diversificando componentes)
4. Checkout (adicionando cupom, definindo frete e forma de pagamento)
5. Limpeza do carrinho

---

## Jornada do Usuário (Caminho Feliz/Green Path) - .AppSaoJoaoE2E\flows\main_flow.yaml
1. Usuário abre o aplicativo.
2. Realiza login com e-mail e senha válidos.
3. Busca e adiciona ao carrinho os produtos:
   - Prednisolona 20mg cx
   - Cuia Stanley Green 236ml
   - Leite Ninho Zero Lactose
4. Aplica o cupom de desconto **BEMESTAR**.
5. Seleciona frete **Entrega Padrão - Em até 1 dia útil**.
6. Define pagamento via **PIX**.
7. Limpa o carrinho.

---

## Casos de Teste

### Caminho Feliz

#### CT-01 - Inicialização do App - .AppSaoJoaoE2E\flows\subflows\inicializaApp.yaml
- **Pré-condições**: Java SDK / Maestro no Windows / Android Studio e platform-tools/ Emulador Rodando/ App instalado / conta de teste pré configurada
- **Passos**:  
  1. Abrir aplicativo  
- **Resultado Esperado**: Tela inicial exibida corretamente.  

---

#### CT-02 - Login - .AppSaoJoaoE2E\flows\subflows\login.yaml
- **Pré-condições**: App iniciado.  
- **Dados de Entrada**:  
  - E-mail: `maestroautomation@proton.me`  
  - Senha: `K0b3@123`  
- **Passos**:  
  1. Inserir e-mail válido  
  2. Inserir senha válida  
  3. Clicar em "Entrar"  
- **Resultado Esperado**: Mensagem "Boas-vindas, João!" exibida.  

---

#### CT-03 - Adicionar Prednisolona 20mg - .AppSaoJoaoE2E\flows\subflows\addPredsim.yaml
- **Pré-condições**: Usuário logado.  
- **Passos**:  
  1. Buscar produto "Prednisolona" | "Prednisolona Genérico EMS 20mg 10 Comprimidos"
  2. Adicionar ao carrinho  	
  3. Adicionar CEP "92700010" 
- **Resultado Esperado**: Produto listado no carrinho.  

---

#### CT-04 - Adicionar Cuia Stanley Green - .AppSaoJoaoE2E\flows\subflows\addStanley.yaml
- **Pré-condições**: Usuário logado.  
- **Passos**:  
  1. Buscar "cuia stanley" | "Cuia Térmica Matte Stanley Green 236ml"
  2. Adicionar ao carrinho  
- **Resultado Esperado**: Produto listado no carrinho.  

---

#### CT-05 - Adicionar Leite Ninho Zero Lactose - .AppSaoJoaoE2E\flows\subflows\addNinho.yaml
- **Pré-condições**: Usuário logado.  
- **Passos**:  
  1. Buscar "ninho zero lactose" | "Composto Lácteo Infantil Ninho Zero Lactose"
  2. Adicionar ao carrinho  
- **Resultado Esperado**: Produto listado no carrinho.  

---

#### CT-06 - Checkout - .AppSaoJoaoE2E\flows\subflows\checkout.yaml
- **Pré-condições**: Carrinho com 3 produtos.  
- **Dados de Entrada**:  
  - Cupom: `BEMESTAR`  
  - Frete: `Entrega Padrão - Em até 1 dia útil`  
  - Pagamento: `PIX`  
- **Passos**:  
  1. Acessar carrinho  
  2. Aplicar cupom válido  
  3. Selecionar frete  
  4. Selecionar pagamento PIX  
- **Resultado Esperado**: Desconto aplicado, frete confirmado, instruções PIX exibidas.  

---

#### CT-07 - Limpar Carrinho - .AppSaoJoaoE2E\flows\subflows\
- **Pré-condições**: Carrinho com produtos.  
- **Passos**:  
  1. Abrir carrinho  
  2. Clicar em "Limpar"  
- **Resultado Esperado**: Mensagem "Carrinho vazio".  

---

### Cenários de Falha

#### CT-08 - Cupom inválido - .AppSaoJoaoE2E\flows\subflows\falha_cupom.yaml  invocado por .AppSaoJoaoE2E\flows\falha_cupom_flow.yaml
- **Pré-condições**: Carrinho com pelo menos 1 item.  
- **Dados de Entrada**: Cupom `APP123OFF`.  
- **Passos**:  
  1. Abrir carrinho  
  2. Inserir cupom inválido `APP123OFF`  
  3. Clicar em "Aplicar"  
- **Resultado Esperado**: Mensagem *"Cupom inválido"* exibida.  

#### CT-09 - Tentativas de login inválidas (Email/Senha) - .AppSaoJoaoE2E\flows\subflows\falha_login.yaml  invocado por .AppSaoJoaoE2E\flows\falha_login_flow.yaml
- **Pré-condições**:  
  - Aplicativo instalado e aberto.  
  - Usuário cadastrado:  
    - E-mail: `maestroautomation@proton.me`  
    - Senha: `K0b3@123`.  
- **Dados de Entrada**:  
  - E-mail sem `@`: `maestroautomation.com`  
  - CPF como e-mail: `99999900100`  
  - Senha inválida: `K`  
  - Senha em branco  
  - Credenciais válidas:  
    - E-mail: `maestroautomation@proton.me`  
    - Senha: `K0b3@123`  
- **Passos**:  
  1. Acessar aba **Conta**  
  2. Inserir e-mail inválido (sem `@`) e tentar login  
  3. Inserir CPF no campo de e-mail e tentar login  
  4. Inserir e-mail válido e senha inválida (`K`)  
  5. Inserir e-mail válido e senha em branco  
  6. Inserir credenciais válidas   
- **Resultado Esperado**:  
  - Passo 2 e 3 → mensagem *"Insira um e-mail válido"*.
  - Passo 4 e 5 → mensagem *"Insira uma senha válida"*, screenshot salvo em `screenshots/login_falha_senhainvalida.png`.  
  - Passo 6 → Login realizado com sucesso.  

---

## Artefatos de Teste

A seguir está a listagem completa de diretórios e arquivos que compõem os artefatos de teste.

### Pasta raiz: `AppSaoJoaoE2E`
* `README.md`
* **Subpastas:** `.maestro`, `demo`, `flows`

---

### Pasta: `AppSaoJoaoE2E/.maestro`
* **Subpasta:** `screenshots`

#### Pasta: `AppSaoJoaoE2E/.maestro/screenshots`
* **Subpasta:** `screenshots`

##### Pasta: `AppSaoJoaoE2E/.maestro/screenshots/screenshots`
* `app_inicializado.png.png`
* `carrinho_limpo.png.png`
* `cupom_aplicado.png.png`
* `cupom_falha_inválido.png.png`
* `login_falha_cpfnoemail.png.png`
* `login_falha_emailinvalido.png.png`
* `login_falha_senhaembranco.png.png`
* `login_falha_senhainvalida.png.png`
* `login_sucesso.png.png`
* `ninho_adicionado.png.png`
* `pix_adicionado.png.png`
* `predsim_adicionado.png.png`
* `stanley_adicionado.png.png`

---

### Pasta: `AppSaoJoaoE2E/demo` - Pasta contendo os vídeos solicitados no teste
* `JornadaUsuário.mp4`
* `JornadaUsuárioAudioDescrição.mp4`

---

### Pasta: `AppSaoJoaoE2E/flows`
* `falha_cupom_flow.yaml`
* `falha_login_flow.yaml`
* `main_flow.yaml`
* **Subpasta:** `subflows`

#### Pasta: `AppSaoJoaoE2E/flows/subflows`
* `addNinho.yaml`
* `addPredsim.yaml`
* `addStanley.yaml`
* `checkout.yaml`
* `falha_cupom.yaml`
* `falha_login.yaml`
* `inicializaApp.yaml`
* `limpaCarrinho.yaml`
* `login.yaml`

---

## Observações
* A pasta `.maestro/screenshots` contém capturas de tela das execuções de teste.
* A pasta `demo` contém vídeos de demonstração da jornada do usuário.
* A pasta `flows` concentra os fluxos principais e subfluxos em formato YAML, descrevendo os cenários de teste automatizados.
