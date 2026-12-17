# ERP Multiempresa

Plataforma de gestão para pequenos negócios que reúne agenda, vendas, estoque e financeiro por empresa.

## Sobre

Uma oficina precisa organizar horários de atendimento. Um mercado precisa acompanhar o que vendeu e o que ainda tem em estoque. O ERP atende operações como essas na mesma plataforma, ajustando os menus e recursos ao segmento e ao plano de cada empresa.

## Principais funcionalidades

- **Agenda e atendimento.** A equipe consulta horários, cadastra serviços e profissionais e acompanha agendamentos e remarcações.
- **Vendas e estoque.** Os módulos comerciais reúnem cadastro de produtos, registro de vendas e acompanhamento de estoque.
- **Caixa e financeiro.** A gestão acompanha movimentações e consulta indicadores e relatórios conforme o plano.
- **WhatsApp.** O bot oferece fluxos de atendimento personalizáveis por empresa.

## Demonstração visual

Percurso ilustrativo de uma oficina que oferece revisão com hora marcada.

~~~mermaid
flowchart LR
 A["Consultar horários"] --> B["Agendar revisão"]
 B --> C["Consultar agenda da equipe"]
 C --> D["Remarcar se necessário"]
~~~

## Tecnologias

Interface em React e TypeScript com Vite. API em Java 21 e Spring Boot, com Spring Security para autenticação e PostgreSQL para persistência. Flyway versiona as alterações de banco.

## Mais detalhes

[Visão geral do produto](docs/PRODUCT_OVERVIEW.md)

## Desenvolvimento

Projeto de Milton Rafael de Souza Garcia. Este portfólio reúne documentação pública de apresentação.

