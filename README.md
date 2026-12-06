# JIT Bank — curso Investidor Java

Código das aulas do **JIT Bank**, a plataforma de carteira de ações da B3 construída do zero no curso **Investidor Java**.

Este repositório é o **back-end principal** (`jit-stock-br`): a API que registra as compras e vendas de ações, monta a carteira do investidor e calcula as posições.

## Tecnologias

- **Java 25** (Eclipse Temurin)
- **Spring Boot 4** (Spring Framework 7)
- **Maven** (via Maven Wrapper, não precisa instalar)
- **MySQL 8.4 LTS**
- **Spring Data JPA / Hibernate**, **MapStruct** e **Lombok**
- Arquitetura **hexagonal** (portas e adaptadores)

## Como o repositório está organizado: um tag por aula

A branch `main` cresce aula a aula, e o fim de cada aula é marcado com um **tag** no formato `mXX-aYY`:

- `m01-a05` = Módulo 1, Aula 5.
- O tag é uma foto fixa do código no fim daquela aula: ele **nunca muda**.
- Aula que não altera o código não cria tag: use o último tag existente.

| Tag | Aula | O que tem |
|---|---|---|
| `m01-a05` | Módulo 1 · Aula 5: baixando e rodando o projeto | Projeto base com todas as dependências do curso; sobe sem o banco |

## Pré-requisitos

Instalados no **Módulo 1** do curso:

- JDK 25
- IntelliJ IDEA
- Git
- MySQL 8.4 (porta padrão **3306**)

## Começando

```bash
git clone https://github.com/investidorjava/jitbank.git
cd jitbank
git tag -l                              # lista os tags das aulas
git checkout -b minha-aula m01-a05      # cria a sua branch a partir do tag da aula
```

Abra a pasta `jitbank` no IntelliJ (**File → Open…**), espere o Maven baixar as dependências e rode a classe `JitStockBrApplication` (▶ ao lado do `main`).

Ou pelo terminal:

| Sistema | Comando |
|---|---|
| Linux / macOS | `./mvnw spring-boot:run` |
| Windows (PowerShell) | `.\mvnw.cmd spring-boot:run` |

No log, procure `Started JitStockBrApplication`. A aplicação roda em **http://localhost:8096**.

## Configuração do banco

A aplicação conecta no MySQL em `localhost:3306`, banco `JIT_BANK`. O banco é criado com os scripts do curso, no **Módulo 5**.

O usuário e a senha do banco ficam num arquivo **`.env.properties`**, que está no `.gitignore` e **nunca** vai para o Git:

```bash
cp .env.properties.example .env.properties
```

Depois, preencha com os dados do **seu** MySQL:

```properties
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=sua-senha
```

## Comandos úteis do Git no curso

| Objetivo | Comando |
|---|---|
| Começar uma aula a partir do tag dela | `git checkout -b minha-aula-XX mXX-aYY` |
| Ver o que mudou entre duas aulas | `git diff m01-a05 m06-a01` |
| Baixar os tags de aulas novas | `git fetch --tags` |
| Ver o histórico com os tags | `git log --oneline --decorate` |

> **Travou numa aula?** Faça o checkout do tag da aula anterior numa branch nova e siga dali. O código fica exatamente como estava no começo da aula.

## Comandos do Maven

| Objetivo | Linux / macOS | Windows |
|---|---|---|
| Rodar a aplicação | `./mvnw spring-boot:run` | `.\mvnw.cmd spring-boot:run` |
| Compilar | `./mvnw compile` | `.\mvnw.cmd compile` |
| Rodar os testes | `./mvnw test` | `.\mvnw.cmd test` |
| Gerar o `.jar` | `./mvnw clean package` | `.\mvnw.cmd clean package` |
