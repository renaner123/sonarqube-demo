# Task Manager — SonarQube Demo

## Sobre o projeto

Projeto didático de gestão de tarefas criado para demonstrar o uso do SonarQube na análise de qualidade de código. Não é um sistema de produção, o objetivo é mostrar, na prática, como o Sonar detecta diferentes categorias de problemas em um projeto real.

O projeto contém problemas intencionais de qualidade distribuídos entre o backend (Java/Spring Boot) e o frontend (Vue 3). Cada trecho problemático está marcado com o comentário `// SONAR-DEMO` para facilitar a localização durante a demonstração.

## Pré-requisitos

- Docker e Docker Compose
- Java 17 e Maven (para rodar e analisar o backend localmente)
- Node.js 18+ (para rodar o frontend e gerar sua cobertura de testes)

> Para subir o SonarQube, basta Docker. O scanner do frontend roda em container, mas a geração da cobertura usa Node.js no host. A análise do backend usa Java e Maven no host.

## Como subir o ambiente

Execute os comandos na raiz do repositório. Escolha a opção conforme a demonstração que deseja seguir:

| Opção | Serviço | Interface | Uso neste projeto |
|---|---|---|---|
| Community sem plugin | `sonarqube` | [localhost:9000](http://localhost:9000) | Instalação básica e análise de qualidade |
| Community com plugin | `sonarqube-plugin` | [localhost:9001](http://localhost:9001) | Teste de análises separadas de branches e pull requests |

### Opção 1 — Community sem plugin

```bash
docker compose up -d mysql sonarqube
```

Sobe o MySQL da aplicação e o SonarQube sem plugin, disponível na porta `9000`.

### Opção 2 — Community com o Community Branch Plugin

Para seguir o vídeo de branches e pull requests, use:

```bash
docker compose up -d sonarqube-plugin
```

Abra [localhost:9001](http://localhost:9001). O Compose já usa a imagem `mc1arke/sonarqube-with-community-branch-plugin:26.6.0.123539-community`, que inclui o SonarQube, o plugin e a interface adaptada. Não é necessário baixar o JAR ou instalar o plugin manualmente nesse caminho.

A porta `9001` do computador encaminha para a porta `9000` do container. Os volumes `sonarqube_plugin_data`, `sonarqube_plugin_logs` e `sonarqube_plugin_extensions` mantêm os dados deste teste separados da instalação sem plugin. Isso também evita reutilizar o volume de extensões de uma instalação que não contém o plugin.

Para esta demonstração, analisamos somente o backend com Maven. Não é necessário iniciar a aplicação ou o MySQL para executar essa análise. Se quiser também rodar a aplicação, suba o banco com `docker compose up -d mysql`.

O plugin é não oficial e mantido pela comunidade. Antes de trocar a versão da imagem, confira a compatibilidade e as instruções no [README da versão utilizada do plugin](https://github.com/mc1arke/sonarqube-community-branch-plugin/blob/26.6.0/README.md).

### Primeiro acesso e token

Aguarde o SonarQube concluir a inicialização antes de analisar. Os serviços `sonarqube` e `sonarqube-plugin` são independentes; use a interface correspondente à opção escolhida.

Login inicial: `admin` / `admin`. Em um ambiente novo, o SonarQube pede a troca da senha; se os volumes já existirem, ele mantém os usuários e a senha configurados anteriormente. Na imagem com plugin, aceite também o aviso de uso de plugin de terceiros para continuar.

Crie um projeto local com a chave `taskmanager-backend` e a branch principal `main`, conforme o exemplo deste repositório. Gere um token **na mesma instância que receberá a análise**, em **My Account → Security → Generate Token** ou pelo assistente de análise local do projeto.

Defina o token no terminal onde executará a análise.

**PowerShell:**

```powershell
$env:SONAR_TOKEN = "seu_token_aqui"
```

**Bash:**

```bash
export SONAR_TOKEN=seu_token_aqui
```

O token não deve ser commitado. Um arquivo `.env` pode ser lido pelo Docker Compose, mas não cria automaticamente uma variável de ambiente na sessão do PowerShell ou Bash. Ao alternar entre backend e frontend, defina `SONAR_TOKEN` com um token autorizado para o projeto correspondente; não presuma que o token do backend também tem acesso ao frontend.

## Como rodar o backend

```bash
cd backend
mvn spring-boot:run
```

API disponível em `localhost:8080`.

## Como rodar o frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend disponível em `localhost:5173`.

## Como rodar a análise do SonarQube

O token nunca deve ser commitado. Use variável de ambiente (`SONAR_TOKEN`).

O scanner roda como container do próprio `docker-compose.yml` (serviço `sonar-scanner`, profile `scan`), no mesmo network do SonarQube. Por isso, o `SONAR_HOST_URL` interno é `http://sonarqube:9000` (não `localhost`).

### Frontend (via container, sem Node/Java no host)

Na instância sem plugin (`localhost:9000`), crie o projeto `taskmanager-frontend` e use um token com acesso a ele. Os dois projetos usam chaves diferentes para manter os resultados de frontend e backend separados.

Gerar cobertura antes (uma vez, no host — precisa Node) e disparar o scanner:

```bash
cd frontend
npm install
npm run test:coverage
cd ..

docker compose --profile scan run --rm sonar-scanner
```

O scanner lê `frontend/sonar-project.properties` e envia o resultado para o SonarQube na rede interna do compose.

### Backend (via Maven no host)

O comando abaixo compila, executa os testes, gera os relatórios e chama o scanner Maven para enviar a análise ao serviço sem plugin, na porta `9000`.

**PowerShell:**

```powershell
cd backend
mvn clean verify sonar:sonar "-Dsonar.token=$env:SONAR_TOKEN" "-Dsonar.host.url=http://localhost:9000"
```

**Bash:**

```bash
cd backend
mvn clean verify sonar:sonar "-Dsonar.token=$SONAR_TOKEN" "-Dsonar.host.url=http://localhost:9000"
```

> Se preferir não instalar Java/Maven no host, dá para usar a imagem `maven:3.9-eclipse-temurin-17` em um `docker run` apontando para o mesmo network do compose. Para a demo, manter o Maven local é mais simples.

## Como testar branches e pull requests com o plugin

Suba a **opção 2**, crie o projeto e defina o token da instância em `http://localhost:9001`, conforme as instruções acima. Os exemplos desta seção usam **PowerShell**, como no vídeo.

### 1. Analisar a main como referência

Com a branch `main` selecionada no Git, entre na pasta `backend` a partir da raiz do repositório e prepare os argumentos comuns:

```powershell
cd backend
$scanner = "org.sonarsource.scanner.maven:sonar-maven-plugin:sonar"
$sonarArgs = @(
    "-Dsonar.host.url=http://localhost:9001"
    "-Dsonar.projectKey=taskmanager-backend"
    "-Dsonar.token=$env:SONAR_TOKEN"
)

mvn clean verify $scanner @sonarArgs
```

O `projectName` e os relatórios de cobertura já estão definidos no `pom.xml`. Mantemos o mesmo `projectKey` em todas as análises para agrupar main, feature e PR no mesmo projeto. Os argumentos ficam em uma variável para evitar repetir o comando inteiro; execute os próximos passos na mesma sessão do terminal.

### 2. Analisar a feature separadamente

Crie e selecione uma branch chamada `feature/teste-plugin`. Faça uma alteração pequena, como adicionar `System.out.println("Buscando categorias");` ao método `findAllByUser` de `backend/src/main/java/com/demo/taskmanager/service/CategoryService.java`. Essa impressão deve ser apontada pela regra que recomenda usar um logger. Com o código da feature selecionado no Git, execute em `backend`:

```powershell
mvn clean verify $scanner @sonarArgs "-Dsonar.branch.name=feature/teste-plugin" "-Dsonar.newCode.referenceBranch=main"
```

O checkout seleciona o código que será analisado. `sonar.branch.name` identifica a branch no SonarQube; `sonar.newCode.referenceBranch` usa a main como referência para o código novo. Confira o resultado pelo seletor de branches no projeto.

### 3. Analisar o pull request

Faça commit da alteração, envie a feature ao GitHub e abra um PR de `feature/teste-plugin` para `main`. Anote o número dele e ajuste `$prNumero` abaixo; `2` é apenas o exemplo do vídeo. Permaneça no código da feature e execute em `backend`:

```powershell
$prNumero = 2
mvn clean verify $scanner @sonarArgs "-Dsonar.pullrequest.key=$prNumero" "-Dsonar.pullrequest.branch=feature/teste-plugin" "-Dsonar.pullrequest.base=main" "-Dsonar.scm.revision=$(git rev-parse HEAD)"
```

Os parâmetros identificam o PR, sua branch de origem e sua branch de destino. `git rev-parse HEAD` retorna o identificador do commit atual; o PowerShell executa a expressão `$()` e passa esse resultado para `sonar.scm.revision`. No comando de PR, não inclua `sonar.branch.name`: análise de branch e análise de PR são execuções distintas.

Para testar a correção, remova a linha de depuração, faça outro commit, envie ao GitHub e repita o comando do PR. Ao reanalisar apenas o PR, o resultado da feature continua sendo o da análise anterior, até que você execute novamente o comando de branch.

As análises deste teste são manuais: abrir o PR não executa o scanner automaticamente nem bloqueia o merge. Para automatizar, é preciso configurar o CI, garantir acesso ao SonarQube e, para bloquear o merge, exigir os checks apropriados nas regras do repositório.

### E se quiser analisar o frontend nesse container?

Depois de criar o projeto `taskmanager-frontend` na instância com plugin, gerar um token com acesso a ele e gerar a cobertura conforme a seção de frontend, execute na raiz do repositório:

```bash
docker compose --profile scan run --rm --no-deps -e SONAR_HOST_URL=http://sonarqube-plugin:9000 sonar-scanner
```

Dentro da rede Docker, o destino é `sonarqube-plugin:9000`; `localhost:9001` é o endereço usado a partir do computador. O `--no-deps` evita iniciar o serviço sem plugin que está em `depends_on` do scanner. Esse comando envia a análise padrão do frontend para a nova instância; os testes de branches e PRs do vídeo usam somente o backend.

## Derrubar o ambiente

```bash
docker compose down
```

Para apagar também os dados do Sonar e do MySQL:

```bash
docker compose down -v
```

## Problemas intencionais e o que cada um demonstra no Sonar

| Arquivo | Tipo de problema | O que o Sonar mostra | Tag SONAR-DEMO |
|---|---|---|---|
| `AuthService.java` | Log de senha em texto claro | Vulnerability / Security Hotspot | `log de senha` |
| `AuthService.java` | Comparação de String com `==` | Bug | `comparação com ==` |
| `UserService.java` | `Optional.get()` sem verificar presença | Bug | `Optional.get() sem verificar` |
| `TaskRepository.java` | Query com concatenação de String | Vulnerability | `concatenação em query` |
| `TaskService.java` | Método longo com muitas responsabilidades | Code Smell | `método longo` |
| `TaskService.java` | Número mágico sem constante nomeada | Code Smell | `número mágico` |
| `TaskService.java` | Lógica de prioridade duplicada | Code Smell / Duplication | `lógica duplicada` |
| `DashboardService.java` | Variáveis com nomes sem significado | Code Smell | `variáveis sem nome` |
| `TaskCommentService.java` | Bloco `catch` genérico ignorado silenciosamente | Code Smell / Bug | `catch genérico ignorado` |
| `DashboardService.java`, `TaskCommentService.java`, controllers | Classes sem nenhum teste | Coverage | `sem testes` |
| `TasksView.vue` | Componente com mais de 200 linhas | Code Smell | `múltiplas responsabilidades` |
| `TasksView.vue` | Função `formatDate` duplicada (já existe em `useDate.js`) | Duplication | `função de formatação duplicada` |
| `TasksView.vue`, `DashboardView.vue` | `console.log` esquecido | Code Smell | `console.log esquecido` |
| `TaskDetailView.vue` | Acesso a `task.category.name` sem verificar se `category` é null | Bug | `acesso sem verificação` |
| `authStore.js`, services Vue | Sem nenhum teste | Coverage | `store sem cobertura de testes` |
