# Relatório de Implementação de Medidas de Segurança AWS

**Data:** 02 de junho de 2026
**Empresa:** Abstergo Industries 
**Responsável:** Santiago Peixoto de Moais
**Escopo:** Fortalecimento da Postura de Segurança e Mitigação de Riscos na Nuvem

## 📌 Introdução
Este relatório documenta o planejamento e a execução da implementação de diretrizes de segurança na infraestrutura em nuvem da Abstergo Industries. O objetivo principal deste projeto foi elevar o nível de proteção dos dados corporativos e sistemas críticos, selecionando e configurando três serviços de segurança nativos da Amazon Web Services (AWS) para garantir conformidade, controle de acessos e defesa proativa contra ciberataques.

## 🛡️ Descrição do Projeto
A estratégia de segurança foi dividida em três camadas fundamentais: controle de identidade, monitoramento contínuo e proteção de rede. A seguir, detalham-se as etapas implementadas:

### Etapa 1: Controle Rigoroso de Acessos e Identidades
- **Medida de Segurança (Serviço AWS):** AWS IAM (Identity and Access Management)
- **Foco da Ferramenta:** Gerenciamento seguro de identidades, autenticação e autorização.
- **Caso de Uso:** Realizamos uma auditoria completa nos usuários e funções da empresa. Implementamos a exigência obrigatória de **MFA (Autenticação de Múltiplos Fatores)** para todas as contas com acesso ao console da AWS. Além disso, reestruturamos as permissões baseando-se no princípio do **Privilégio Mínimo** (Least Privilege), garantindo que desenvolvedores, analistas e sistemas tenham acesso estrita e unicamente aos recursos necessários para suas funções, bloqueando acessos indevidos a dados sensíveis.

### Etapa 2: Monitoramento e Detecção Inteligente de Ameaças
- **Medida de Segurança (Serviço AWS):** Amazon GuardDuty
- **Foco da Ferramenta:** Serviço de detecção de ameaças inteligente que monitora continuamente atividades maliciosas e comportamentos anômalos.
- **Caso de Uso:** Ativamos o GuardDuty para operar como um "vigia" 24/7 integrado ao nosso fluxo de operações de segurança. A ferramenta analisa continuamente dezenas de bilhões de eventos provenientes de logs da rede (VPC Flow Logs) e de auditoria (AWS CloudTrail). Com isso, a equipe passou a receber alertas automáticos sobre tentativas de acessos não autorizados, instâncias EC2 possivelmente comprometidas por malwares ou comunicação com IPs maliciosos conhecidos, permitindo uma resposta imediata a incidentes.

### Etapa 3: Defesa de Aplicações Web (Proteção de Borda)
- **Medida de Segurança (Serviço AWS):** AWS WAF (Web Application Firewall)
- **Foco da Ferramenta:** Firewall de aplicação web que ajuda a proteger contra exploits web comuns e bots.
- **Caso de Uso:** Para proteger as aplicações voltadas para o cliente da Abstergo Industries contra ataques na camada de aplicação, implementamos o AWS WAF acoplado ao Amazon CloudFront (CDN). Configuramos regras específicas para bloquear padrões de ataques frequentes, como *SQL Injection* e *Cross-Site Scripting (XSS)*. Isso mitigou vulnerabilidades críticas antes que o tráfego malicioso pudesse alcançar nossos servidores internos, garantindo a disponibilidade e integridade dos serviços web.

## 🎯 Conclusão
A implantação do AWS IAM, Amazon GuardDuty e AWS WAF estabeleceu uma arquitetura de "Defesa em Profundidade" (Defense in Depth) na Abstergo Industries. O ambiente agora conta com identidades blindadas, monitoramento ativo orientado a inteligência artificial e um escudo robusto contra ameaças externas. Essa nova postura de segurança reduz drasticamente a superfície de ataque da empresa, garante a conformidade com as melhores práticas de cibersegurança e protege a confiança e os dados dos nossos clientes. Recomenda-se a realização de testes de penetração periódicos e a revisão trimestral das políticas de acesso para manter o ambiente sempre otimizado.

## 📂 Anexos
* [Matriz de Responsabilidade Compartilhada AWS - Documento de Revisão]
* [Políticas JSON do IAM aplicadas aos Grupos de Usuários]
* [Dashboard de Alertas do GuardDuty (Capturas de Tela e Logs de Auditoria)]
