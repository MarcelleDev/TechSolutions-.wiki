### **# 🚀 TechSolutions – Encurtador de URLs**

## Backend desenvolvido em Java + Spring Boot que funciona como um encurtador de URLs (estilo Bitly).

### **# 📌 Objetivo do Projeto**

Criar uma API REST capaz de:

Receber uma URL longa

Gerar uma URL curta

Redirecionar o usuário da URL curta para a original

Armazenar e gerenciar URLs no banco de dados

Projeto focado em boas práticas de backend, organização em camadas e uso de Spring Boot.
***

### 🛠️ Tecnologias Utilizadas

Java 17+

Spring Boot

Spring Web

Spring Validation

Spring Data JPA

Maven

Banco de Dados

H2 (desenvolvimento) ou

MySQL (produção)

HTML / CSS / JavaScript (apoio simples) 


***

### 🧱 Arquitetura do Projeto

Estrutura em camadas:

<img width="770" height="388" alt="image" src="https://github.com/user-attachments/assets/722ac7d9-aa2c-49fb-b9e4-8436edd53140" />



Responsabilidades:

Controller: recebe requisições HTTP

Service: lógica de negócio

Repository: comunicação com o banco

DTO: entrada e saída de dados

Entity: mapeamento do banco


***

### 🔗 Endpoints Principais 

Criar URL curta

<img width="191" height="47" alt="image" src="https://github.com/user-attachments/assets/772e8d76-9024-44d5-83e8-6d209a07cf58" />

Request Body

<img width="545" height="117" alt="image" src="https://github.com/user-attachments/assets/61c0d442-1c75-40c6-ac60-3d480434f731" />

Response

<img width="590" height="167" alt="image" src="https://github.com/user-attachments/assets/9db26b5b-7e86-4422-88db-23c01906ab16" />


Redirecionar URL curta

<img width="235" height="70" alt="image" src="https://github.com/user-attachments/assets/62b1b156-88a1-4ac8-a983-3dac0c8a0390" />


***

### ⚙️ Como Rodar o Projeto
Pré-requisitos

Java 17+

Maven (ou usar o Maven Wrapper) 


***

### 🧪 Banco de Dados

Por padrão:

H2 em memória para desenvolvimento

Pode ser facilmente adaptado para MySQL alterando:

application.properties

Dependência no pom.xml 


***

### 👩‍💻 Autora

Marcelle Dev

GitHub: https://github.com/MarcelleDev