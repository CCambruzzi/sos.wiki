# SOS Backend

Este projeto é uma API RESTful desenvolvida em Node.js com Express, estruturada com Clean Architecture simplificada. Ela permite o gerenciamento de usuários e alertas/tarefas. O projeto utiliza autenticação JWT e persistência de dados por meio de arquivos JSON.

---

## 🔧 Funcionalidades

### Usuários
- Registro (validação de e-mail e senha forte)
- Login (JWT)
- Listagem, atualização e remoção de perfis

### Alertas
- Criar alerta (categoria, localização, descrição)
- Listar por região (geolocalização)
- Atualizar alerta
- Remover alerta

---

## 🧪 Testes

Uma coleção do Postman está disponível com testes das principais rotas.

# Arquitetura do Projeto

O projeto segue a Clean Architecture simplificada com separação clara entre responsabilidades.

## 🧱 Estrutura de Pastas

sos-backend/
├── src/
│ ├── controllers/
│ ├── services/
│ ├── models/ ← Persistência via JSON
│ ├── routes/
│ ├── middlewares/
│ ├── utils/
│ └── config/
├── app.js
├── server.js
└── .env


## 🧩 C4 Diagrams

### 1. Diagrama de Contexto ![Contexto](images/Contexto.png)

### 2. Diagrama de Containers ![Containers](images/Container.png)

### 3. Diagrama de Componentes ![Componentes](images/Componente.png)

*Substitua os links acima pelos arquivos reais após adicioná-los à pasta `wiki/images/`.*

## 🔄 Camadas

- **Controllers**: lógica de entrada e saída da API
- **Services**: regras de negócio (pode ser expandido)
- **Models**: persistência usando arquivos JSON
- **Middlewares**: autenticação JWT

## 🧩 C4 Diagrams

### 1. Diagrama de Contexto ![Contexto](images/Contexto.png)

### 2. Diagrama de Containers ![Containers](images/Container.png)

### 3. Diagrama de Componentes ![Componentes](images/Componente.png)

*Substitua os links acima pelos arquivos reais após adicioná-los à pasta `wiki/images/`.*

## 🔄 Camadas

- **Controllers**: lógica de entrada e saída da API
- **Services**: regras de negócio (pode ser expandido)
- **Models**: persistência usando arquivos JSON
- **Middlewares**: autenticação JWT
