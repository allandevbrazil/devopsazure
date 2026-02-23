# ☁️ Configuração de Ambiente Azure e Integração com Azure DevOps

Este repositório documenta o passo a passo da configuração de uma infraestrutura base no Microsoft Azure, visando a integração segura com o Azure DevOps para automação de esteiras (CI/CD). O processo abrange desde a criação de identidades de serviço até a organização de recursos e armazenamento.

---

## 📖 A Jornada de Configuração

### 1. Autenticação e Identidade (Service Principal)
Para que o Azure DevOps possa criar e gerenciar recursos no Azure de forma automatizada e segura, o primeiro passo foi criar uma identidade para ele dentro do **Microsoft Entra ID**.

Criamos um **Registro de Aplicativo** chamado `service-principal`. Esta é a "conta de usuário" que nossa esteira de DevOps usará.
![Registro de Aplicativo](01.png)

Na visão geral do aplicativo, garantimos os identificadores únicos (Client ID, Tenant ID) necessários para apontar nossa automação para o diretório correto.
![Visão Geral do App](02.png)

Para garantir que a comunicação seja segura e sem a necessidade de expor senhas em texto plano, configuramos um **Certificado Digital** (chave pública) vinculado a este *Service Principal*.
![Certificados e Segredos](03.png)

### 2. Estruturação da Assinatura (Subscription)
Com a identidade criada, precisamos de um "guarda-chuva" lógico e financeiro para alocar nossos recursos. Iniciamos o processo de criação de uma nova **Assinatura** chamada `Devs`.
![Criação de Assinatura](04.png)

Após a configuração, validamos que a assinatura principal (neste caso, `Azure subscription 1`) está ativa e pronta para receber nossos grupos de recursos.
![Assinatura Ativa](05.png)

### 3. Integração com Azure DevOps (Service Connection)
Com o Azure preparado, fomos ao portal do **Azure DevOps** para estabelecer a ponte entre as duas plataformas. Criamos uma **Service Connection** (conexão de serviço) chamada `mydevops`.
Utilizamos o método moderno e seguro de **Workload Identity federation** (baseado em OpenID Connect), que elimina a necessidade de gerenciar segredos rotativos, confiando diretamente no *Issuer* do Entra ID configurado nos passos anteriores.
![Service Connection no DevOps](06.png)

### 4. Provisionamento de Infraestrutura (Storage e Resource Group)
O próximo objetivo foi provisionar infraestrutura real. Iniciamos a criação de uma conta de armazenamento (**Storage Account**) chamada `testestorage` na região `East US`.
Aqui, visualizamos o resumo da configuração básica antes da validação.
![Resumo do Storage Account](07.png)

Durante a criação, esbarramos em uma validação importante da arquitetura do Azure: **todo recurso precisa obrigatoriamente viver dentro de um Grupo de Recursos (Resource Group)**. O erro indicou que o campo do grupo de recursos estava vazio. Este é o momento onde criamos um novo *Resource Group* para agrupar logicamente nossa conta de armazenamento e futuros recursos desse projeto.
![Erro de Validação - Falta do Resource Group](08.png)

### 5. Governança e Organização (Tags)
Para manter o ambiente organizado, facilitar a rastreabilidade e a futura divisão de custos, aplicamos marcações lógicas.
Neste passo, aplicamos uma **Tag** com o Nome `Teste` e Valor `Teste` na nossa assinatura. Essa prática garante que possamos filtrar recursos em relatórios de faturamento e painéis de gerenciamento.
![Aplicação de Tags](09.png)

---
**Status:** Ambiente configurado, identidades federadas com sucesso e infraestrutura base pronta para receber deployments via Azure DevOps.