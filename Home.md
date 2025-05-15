# SOS Backend

📌 1. Objetivo do Projeto

“Esse projeto é um sistema de alertas inteligentes que utiliza dados da API da OpenWeatherMap para detectar eventos climáticos críticos e salvar alertas automaticamente, como: chuvas fortes, ventos, calor extremo, frio extremo e baixa umidade.”

🧱 2. Stack Utilizada (Tecnologias)
Backend em Node.js com Express.js

Integração com API externa (OpenWeatherMap)

Banco de dados baseado em JSON local (arquivo alertas.json)

Comunicação HTTP via padrão REST

🔍 3. Principais Funcionalidades

Consulta o clima em tempo real da cidade via API

Gera alertas automáticos com base em:

Condições como chuva ou tempestade

Temperatura muito alta ou baixa

Ventos fortes

Baixa umidade

Exibe os alertas ativos no navegador (GET /)

Salva todos os alertas em um arquivo JSON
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