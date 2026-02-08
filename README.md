# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS  

**Data:** 08/02/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Alfredo Baptista

---

## Introdução  

Este relatório apresenta o projeto de implementação de serviços da Amazon Web Services (AWS) com foco na **redução de custos operacionais em farmácias**.  

A iniciativa foi conduzida pela Abstergo Industries com o objetivo de modernizar a infraestrutura tecnológica das farmácias, reduzir desperdícios financeiros com servidores físicos, armazenamento e suporte técnico, além de aumentar a eficiência operacional e a segurança dos dados.

O desafio principal consistiu em identificar soluções em nuvem que proporcionassem **economia imediata**, sem comprometer o desempenho dos sistemas de vendas (PDV), controle de estoque e gestão administrativa.

---

## Descrição do Projeto  

O projeto foi dividido em três etapas estratégicas, cada uma voltada para um ponto crítico de custo na operação das farmácias.

---

### Etapa 1: Migração de Servidores Locais para Amazon EC2  

- **Nome da ferramenta:** Amazon EC2 (Elastic Compute Cloud)  
- **Foco da ferramenta:** Eliminação de custos com servidores físicos e manutenção local  
- **Descrição do caso de uso:**  

As farmácias utilizavam servidores físicos para hospedar sistemas de vendas (PDV), controle de estoque e gestão financeira. Esses servidores geravam altos custos com manutenção, energia elétrica, suporte técnico e substituição de hardware.  

Com a migração para instâncias EC2 na AWS, a infraestrutura passou a operar em nuvem, eliminando gastos com equipamentos físicos e reduzindo custos de suporte. A utilização de instâncias sob demanda e reservadas permitiu melhor previsibilidade financeira.

**Benefício direto:** Redução de custos com infraestrutura física e manutenção técnica.

---

### Etapa 2: Armazenamento Inteligente com Amazon S3  

- **Nome da ferramenta:** Amazon S3  
- **Foco da ferramenta:** Redução de custos com armazenamento e backups  
- **Descrição do caso de uso:**  

Documentos fiscais, registros de vendas e históricos de estoque eram armazenados localmente, exigindo investimentos constantes em dispositivos de armazenamento e backup.  

Com a implementação do Amazon S3 e configuração de políticas de ciclo de vida, os dados passaram a ser armazenados de forma segura e escalável. Arquivos antigos foram automaticamente transferidos para camadas de menor custo, como o S3 Glacier.

**Benefício direto:** Diminuição significativa de custos com armazenamento de longo prazo e aumento da segurança das informações.

---

### Etapa 3: Monitoramento Financeiro com AWS Cost Explorer e AWS Budgets  

- **Nome da ferramenta:** AWS Cost Explorer e AWS Budgets  
- **Foco da ferramenta:** Controle e otimização contínua dos gastos  
- **Descrição do caso de uso:**  

Para evitar gastos inesperados, foram implementadas ferramentas de monitoramento financeiro da AWS. O AWS Budgets passou a emitir alertas automáticos quando os custos se aproximam dos limites definidos pela gestão.  

Além disso, relatórios detalhados permitem identificar recursos subutilizados e oportunidades adicionais de economia.

**Benefício direto:** Maior controle financeiro, prevenção de desperdícios e tomada de decisão baseada em dados.

---

## Conclusão  

A implementação dos serviços AWS nas farmácias permitiu uma **redução expressiva de custos operacionais**, especialmente relacionados à infraestrutura física, armazenamento de dados e suporte técnico.  

A adoção do Amazon EC2, Amazon S3 e das ferramentas de monitoramento financeiro proporcionou maior eficiência, escalabilidade e segurança, além de garantir previsibilidade orçamentária.  

Recomenda-se a continuidade da estratégia de otimização em nuvem, bem como a avaliação de novos serviços AWS que possam contribuir ainda mais para a redução de custos e melhoria dos processos internos das farmácias.

---

## Anexos  

- Plano de migração para a nuvem  
- Relatório comparativo de custos (antes e depois da implementação)  
- Documentação técnica das configurações realizadas  
- Política de governança e controle de custos  
---

**Assinatura do Responsável pelo Projeto:**  

_________________________________________  
Alfredo Baptista  
