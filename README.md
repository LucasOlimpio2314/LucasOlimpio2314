<h1 align="center">Lucas Barreto</h1>

<p align="center">
  <b>Desenvolvedor Back-end .NET · C# · SQL Server · APIs REST</b><br>
  Performance de banco de dados · Integração de sistemas · ISO 27001 e LGPD<br>
  <sub>Cassini Tecnologia · Ciência da Computação @ UNINOVE · São Paulo, SP</sub>
</p>

<p align="center">
  <a href="https://lucasolimpio2314.github.io"><img src="assets/badges/portfolio.svg" alt="Portfólio" /></a>
  <a href="https://br.linkedin.com/in/lucas-barreto-dev"><img src="assets/badges/linkedin.svg" alt="LinkedIn" /></a><br>
  <sub>🔗 <a href="https://lucasolimpio2314.github.io">lucasolimpio2314.github.io</a></sub>
</p>

## Sobre

Desenvolvedor back-end em **C#/.NET**, com foco em **APIs REST, integração entre sistemas corporativos e performance em SQL Server**. Gosto de pegar algo que já funciona e deixar mais rápido, mais simples e mais fácil de manter.

Como também administro o ambiente onde as aplicações rodam (IIS, Windows Server e Linux), consigo diagnosticar se o gargalo está no código, na consulta ou no servidor. Participo dos processos de **ISO/IEC 27001** e **LGPD**, então controle de acesso, rastreabilidade e retenção de logs entram no desenho da aplicação, não depois.

## No trabalho · Cassini Tecnologia

- **APIs REST em .NET** hospedadas em IIS para integração automatizada entre sistemas corporativos: autenticação, sincronismo e troca de documentos.
- **Tuning de SQL Server** em ambiente de grande porte: leitura de planos de execução, reescrita de stored procedures e ajuste de índices. Exemplo: consulta que travava uma tela caiu de **mais de 2 minutos para cerca de 1 segundo**.
- Desenho de uma **base de leitura dedicada a relatórios**, separando a carga analítica da transacional e eliminando contenção nas consultas operacionais.
- Infraestrutura das aplicações: IIS, Windows Server, Samba AD em Ubuntu e WireGuard, com monitoramento de volume, latência e taxa de erro pelos logs de acesso.

## Projetos em destaque

### [Gerenciador de Papelaria](https://github.com/LucasOlimpio2314/papelaria-gerenciador) · sistema desktop de vendas e estoque
Vendas, estoque, combos/kits, dashboard com gráficos, exportação PDF/Excel e auditoria de ações.
- **Stack:** C#, .NET 8, Windows Forms, MySQL, xUnit
- **Destaques:** camada DAO · SQL parametrizado · senhas com PBKDF2 + salt · log de auditoria · versionamento do banco · testes automatizados e CI no GitHub Actions

### [Conformia](https://github.com/LucasOlimpio2314/Conformia) · gestão de riscos ISO 27001
Plataforma web + app Android para inventário de ativos, registro de riscos (matriz 5×5), plano de ação e aceite formal do risco, com rastreabilidade para auditoria. Projeto em Java para aplicar a mesma arquitetura em outra stack.
- **Stack:** Java 21, Spring Boot, Spring Security, JPA, PostgreSQL, Flyway, Flutter
- **Destaques:** monólito modular por domínio · regra de negócio única para web e API · RBAC (Gerente / Analista / Auditor) · testes unitários e de integração · CI no GitHub Actions · Docker Compose

### [ubuntu-autoinstall](https://github.com/LucasOlimpio2314/ubuntu-autoinstall) · provisionamento de servidores
Instalação desassistida do Ubuntu Server com cloud-init/autoinstall: SSH só por chave, firewall, fail2ban, WireGuard e integração com Active Directory.

## Stack

**Principal**

<p>
  <img src="assets/badges/csharp.svg" alt="C#" />
  <img src="assets/badges/dotnet.svg" alt=".NET" />
  <img src="assets/badges/sql-server.svg" alt="SQL Server" />
  <img src="assets/badges/postgresql.svg" alt="PostgreSQL" />
  <img src="assets/badges/linux.svg" alt="Linux" />
</p>

**Também trabalho com**

<p>
  <img src="assets/badges/java.svg" alt="Java" />
  <img src="assets/badges/spring-boot.svg" alt="Spring Boot" />
  <img src="assets/badges/docker.svg" alt="Docker" />
  <img src="assets/badges/github-actions.svg" alt="GitHub Actions" />
  <img src="assets/badges/azure.svg" alt="Azure" />
</p>

<details>
<summary><b>English</b></summary>
<br>

**Back-end Developer · .NET · C# · SQL Server · REST APIs** — Database performance, systems integration, ISO 27001 & LGPD (Brazil's GDPR). São Paulo, Brazil.

Portfolio: [lucasolimpio2314.github.io](https://lucasolimpio2314.github.io/?lang=en)

I'm a back-end developer focused on **C#/.NET REST APIs, enterprise systems integration and SQL Server performance**. Because I also run the environment my applications live in (IIS, Windows Server, Linux), I can tell whether a bottleneck is in the code, the query or the server. I take part in ISO/IEC 27001 and LGPD compliance, so access control, traceability and log retention are part of the design from day one.

**At work (Cassini Tecnologia)**
- .NET REST APIs on IIS integrating enterprise systems (authentication, sync, document exchange).
- SQL Server tuning: execution plans, stored procedure rewrites, indexing — e.g. a query that froze a screen went from 2+ minutes to about 1 second.
- Designed a dedicated read database for reporting, separating analytical from transactional load.

**Featured projects**
- **[Stationery Store Manager](https://github.com/LucasOlimpio2314/papelaria-gerenciador)** — desktop sales & inventory system. C#, .NET 8, WinForms, MySQL, xUnit. PBKDF2 password hashing, audit log, CI.
- **[Conformia](https://github.com/LucasOlimpio2314/Conformia)** — ISO 27001 risk management platform (web + Android). Java 21, Spring Boot, PostgreSQL, Flutter. Modular monolith, RBAC, unit and integration tests, CI.
- **[ubuntu-autoinstall](https://github.com/LucasOlimpio2314/ubuntu-autoinstall)** — unattended Ubuntu Server provisioning with cloud-init.

</details>
