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

### 1. Diagrama de Contexto 
![DiagramaContexto](https://github.com/user-attachments/assets/6c161b7d-2086-4a88-9c8e-2bbc68caeee6)

### 2. Diagrama de Containers 
![DiagramaContainer](https://github.com/user-attachments/assets/c78a1110-7cc5-47dc-8de9-29250ca4e7d6)

### 3. Diagrama de Componentes 
![DiagramaComponentes](https://github.com/user-attachments/assets/1d3ec978-2651-4927-aeae-ea10e2853edb)


## 🔄 Camadas

- **Controllers**: lógica de entrada e saída da API
- **Services**: regras de negócio (pode ser expandido)
- **Models**: persistência usando arquivos JSON
- **Middlewares**: autenticação JWT

# 🚀 Instalação

## Pré-requisitos

- Node.js 18+
- Git
- (Opcional) Conta no Render, Railway ou Heroku para deploy

## Passos

```bash
git clone https://github.com/usuario/sos-backend.git
cd sos-backend
npm install
