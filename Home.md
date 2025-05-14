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
