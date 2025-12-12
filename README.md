# ResumoLabAZ-900
Este repositório contém o resumo das lições aprendidas durante o desenvolvimento do lab na DIO
Resumo de Estudos: Microsoft Azure Fundamentals (AZ-900)

Meu objetivo é entender os conceitos básicos, a arquitetura e os serviços principais do Azure.

I. Descrever os Conceitos da Nuvem 

1. Conceitos Básicos de Computação em Nuvem
   
•	Definição: A nuvem é a entrega de serviços de computação (servidores, armazenamento, bancos de dados, rede, software, etc.) pela internet.
•	Modelo de Consumo: Uso o modelo Pay-as-you-go (pago pelo que uso). Não há investimento inicial.
•	Benefícios Principais:
  -	Elasticidade: Escalabilidade automática, para cima ou para baixo, conforme a demanda.
  -	Alta Disponibilidade: Tempo de atividade garantido (SLA).
  -	Tolerância a Falhas: Capacidade de se recuperar de falhas sem impacto.
  -	Agilidade/Velocidade: Posso provisionar recursos rapidamente.

3. Modelos de Custo: CAPEX vs. OPEX (Crucial!)
   
•	OPEX (Operational Expenditure):
  -	É o modelo do Azure.
  -	Dinheiro gasto conforme consumo (pagamento por uso).
  -	Sem investimento inicial (Upfront).
  -	Despesa imediata.

•	CAPEX (Capital Expenditure):
  -	Modelo tradicional (Data Center Próprio).
  -	Gasto inicial grande para compra de equipamentos (servidores, racks, etc.).
  -	Despesa que se deprecia ao longo do tempo.
    
5. Modelos de Implantação da Nuvem
   
Modelo	Onde está hospedado?	Quem gerencia?

Pública	Provedor de Nuvem (ex: Microsoft Azure).	Todos os recursos são da Microsoft.

Privada	Data center da minha empresa.	A empresa gerencia e possui tudo.

Híbrida	Combinação de Nuvem Pública + Data Center Privado.	Conexão entre os dois ambientes.

7. Tipos de Serviço de Nuvem
•	SaaS (Software as a Service): Uso o software pronto. A Microsoft gerencia TUDO (Ex: Microsoft 365, Outlook).
•	PaaS (Platform as a Service): Gerencio APENAS o código/aplicativo e os dados. A Microsoft gerencia o SO e a infraestrutura (Ex: Azure App Service, Azure SQL Database).
•	IaaS (Infrastructure as a Service): Gerencio o SO e o software/aplicativo. A Microsoft gerencia a infraestrutura física, rede e armazenamento (Ex: Máquinas Virtuais).

II. Descrever a Arquitetura e os Serviços do Azure 
1. Componentes Arquitetônicos
•	Geografias/Regiões: Uma Região é uma área geográfica com pelo menos um ou mais Data Centers (ex: East US, South Brazil). Oferece latência baixa.
•	Zonas de Disponibilidade (AZs): Data Centers fisicamente separados dentro de uma Região. Protegem contra falha de um único Data Center, oferecendo alta disponibilidade.
•	Pares de Regiões: Duas Regiões pareadas a centenas de quilômetros de distância. Usadas para Recuperação de Desastres (DR) e atualizações sequenciais.
•	Grupos de Recursos (Resource Groups): Contêineres lógicos para agrupar recursos relacionados.
2. Serviços Principais 
Categoria	Serviço Chave	Tipo/Função
Computação	Máquinas Virtuais (VMs)	IaaS principal.
	Azure App Service	PaaS para hospedar aplicações web.
	Azure Functions	Computação Serverless (sem servidor).
Rede	Rede Virtual (VNet)	Redes isoladas e privadas no Azure.
	Load Balancer	Distribui o tráfego de entrada.
Armazenamento	Blob Storage	Armazenamento de objetos para dados não estruturados (fotos, vídeos).
	Azure Files	Compartilhamentos de arquivos SMB na nuvem.
	Disk Storage	Discos persistentes para VMs.
Banco de Dados	Azure SQL Database	Banco de dados relacional (PaaS).
	Azure Cosmos DB	Banco de dados NoSQL globalmente distribuído.
III. Descrever Gerenciamento e Governança 
1. Identidade e Segurança
•	Microsoft Entra ID (Azure AD): Gerenciamento central de identidade, autenticação e acesso para o Azure.
•	RBAC (Role-Based Access Control): Mecanismo para dar permissões específicas (funções) a usuários/grupos em recursos.
•	Defesa em Profundidade: Estratégia de segurança em múltiplas camadas.
•	Azure Key Vault: Armazenamento seguro de senhas, chaves e certificados (segredos).
•	Microsoft Defender for Cloud: Gerenciamento de postura de segurança e proteção de workload.
2. Governança e Conformidade
•	Azure Policy: Aplica regras e padrões para garantir a conformidade (ex: "só permitir VMs da série B").
•	Bloqueios de Recursos (Resource Locks): Impede a exclusão acidental (CanNotDelete) ou modificação (ReadOnly).
•	Microsoft Purview: Governança de dados e conformidade.
•	Portal de Confiança do Serviço: Fonte oficial de relatórios de auditoria e conformidade da Microsoft.
3. Gerenciamento de Custos e Ferramentas
•	Azure Cost Management and Billing: Ferramenta para rastrear e otimizar meus gastos.
•	Calculadora de Preços: Ferramenta para estimar custos antes de provisionar.
•	Azure Advisor: Fornece recomendações personalizadas para:
o	Confiabilidade (Alta Disponibilidade)
o	Segurança
o	Desempenho
o	Custo (Redução de Gastos)
o	Excelência Operacional
•	Azure Monitor: Serviço central para coletar, analisar e atuar em logs e métricas dos meus recursos.
