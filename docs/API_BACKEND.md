# Documentacao da API Backend

## Visao geral

- Base URL local: `http://localhost:3002`
- Formato padrao: `application/json`
- CORS permitido para frontend local: `http://localhost:5173`
- Upload de foto de aluno: `multipart/form-data`

Endpoint de teste:

- `GET /`
- Resposta:

```json
{
  "tudoCerto": true
}
```

## Autenticacao

Login:

- `POST /tokens`

Body:

```json
{
  "email": "admin@admin.com",
  "senha": "123456"
}
```

Resposta:

```json
{
  "token": "jwt",
  "user": {
    "id": 1,
    "nome": "Admin",
    "email": "admin@admin.com",
    "tipo": "gestor"
  }
}
```

Header para rotas protegidas:

```http
Authorization: Bearer SEU_TOKEN
```

Perfis usados pelo backend:

- `gestor`
- `professor`
- `aluno`
- `encarregado`

## Convencoes uteis para o frontend

- Erros geralmente retornam no formato `{ "error": "mensagem" }`
- JSON invalido retorna `400` com:

```json
{
  "error": "JSON invalido no corpo da requisicao"
}
```

- Alguns endpoints retornam listas diretamente, outros retornam `{ total, data }`
- Alguns relacionamentos usam o `id` da tabela especifica (`teacher.id`, `student.id`), nao o `user.id`

## Usuarios

### Criar usuario

- `POST /users`
- Publico apenas para criar `gestor`; para outros tipos o backend exige um gestor autenticado

Body:

```json
{
  "nome": "Nome Completo",
  "email": "user@email.com",
  "senha": "123456",
  "tipo": "aluno"
}
```

Resposta:

```json
{
  "id": 1,
  "nome": "Nome Completo",
  "email": "user@email.com",
  "tipo": "aluno",
  "ativo": true
}
```

### Perfil do utilizador autenticado

- `GET /users/me`

### Listar usuarios

- `GET /users`
- Permissao: `gestor`

### Buscar usuario

- `GET /users/:id`
- Permissao: `gestor`

### Atualizar usuario

- `PUT /users/:id`
- Permissao: `gestor`

Body parcial:

```json
{
  "nome": "Novo Nome",
  "email": "novo@email.com",
  "senha": "novaSenha",
  "tipo": "professor",
  "ativo": true
}
```

### Remover usuario

- `DELETE /users/:id`
- Permissao: `gestor`

## Recuperacao de senha

### Solicitar reset

- `POST /passwords/forgot`

Body:

```json
{
  "email": "user@email.com"
}
```

Resposta em desenvolvimento pode devolver o token:

```json
{
  "message": "Erro ao enviar email (modo dev)",
  "token": "token-gerado",
  "expires": "2026-04-27T10:00:00.000Z"
}
```

### Redefinir senha

- `POST /passwords/reset`

Body:

```json
{
  "token": "token-gerado",
  "password": "novaSenha123"
}
```

## Alunos

### Criar aluno

- `POST /students`
- Permissao: `gestor`

Body:

```json
{
  "user_id": 10,
  "matricula": "2026A001",
  "curso": "Informatica",
  "ano_ingresso": 2026
}
```

### Listar alunos

- `GET /students`
- Permissao: `gestor` ou `professor`

### Buscar aluno

- `GET /students/:id`
- Permissao: `gestor` ou `professor`

### Atualizar aluno

- `PUT /students/:id`
- Permissao: `gestor`

Body parcial:

```json
{
  "matricula": "2026A002",
  "curso": "Engenharia Informatica",
  "ano_ingresso": 2026,
  "ativo": true
}
```

### Upload de foto

- `POST /students/:id/photo`
- Permissao: `gestor`
- Content-Type: `multipart/form-data`
- Campo do ficheiro: `file`

Resposta:

```json
{
  "message": "Upload realizado com sucesso",
  "url": "http://localhost:3002/images/arquivo.jpg"
}
```

### Remover aluno

- `DELETE /students/:id`
- Permissao: `gestor`

### Notas do aluno

- `GET /students/:studentId/grades`
- Permissao: `aluno`, `professor`, `gestor`

### Boletim do aluno

- `GET /students/:studentId/report`
- Permissao: `aluno`, `professor`, `gestor`

### Submissoes do aluno

- `GET /students/:studentId/submissions`
- Permissao: `aluno`, `professor`, `gestor`

## Professores

### Criar professor

- `POST /teachers`
- Permissao: `gestor`

Body:

```json
{
  "user_id": 11,
  "departamento": "Ciencias",
  "disciplina": "Matematica"
}
```

### Listar professores

- `GET /teachers`
- Requer autenticacao

### Buscar professor

- `GET /teachers/:id`
- Requer autenticacao

### Atualizar professor

- `PUT /teachers/:id`
- Permissao: `gestor`

### Remover professor

- `DELETE /teachers/:id`
- Permissao: `gestor`

### Submissoes pendentes de um professor

- `GET /teachers/:teacherId/submissions/pending`
- Permissao: `professor` ou `gestor`

### Submissoes avaliadas de um professor

- `GET /teachers/:teacherId/submissions/graded`
- Permissao: `professor` ou `gestor`

### Notas lancadas por um professor

- `GET /teachers/:teacherId/grades`
- Permissao: `professor` ou `gestor`

## Encarregados

### Criar encarregado

- `POST /guardians`
- Permissao: `gestor`

Body:

```json
{
  "nome": "Responsavel",
  "email": "resp@email.com",
  "senha": "123456",
  "telefone": "923000000",
  "students": [1, 3]
}
```

### Listar encarregados

- `GET /guardians`
- Permissao: `gestor`

### Buscar encarregado

- `GET /guardians/:id`
- Permissao: `encarregado` ou `gestor`

### Atualizar encarregado

- `PUT /guardians/:id`
- Permissao: `encarregado` ou `gestor`

Body parcial:

```json
{
  "telefone": "923111111",
  "ativo": true,
  "students": [1, 2]
}
```

### Desativar encarregado

- `DELETE /guardians/:id`
- Permissao: `gestor`

## Turmas

### Criar turma

- `POST /classes`
- Permissao: `gestor`

Body:

```json
{
  "nome": "10A",
  "ano_letivo": 2026,
  "curso": "Informatica",
  "teacher_id": 2
}
```

### Listar turmas

- `GET /classes`
- Permissao: `professor` ou `gestor`

### Buscar turma

- `GET /classes/:id`
- Permissao: `professor` ou `gestor`

### Atualizar turma

- `PUT /classes/:id`
- Permissao: `gestor`

### Matricular aluno na turma

- `POST /classes/:classId/enroll`
- Permissao: `gestor`

Body:

```json
{
  "student_id": 4
}
```

### Desativar turma

- `DELETE /classes/:id`
- Permissao: `gestor`

## Horarios

### Criar horario

- `POST /schedules`
- Permissao: `gestor`

Body:

```json
{
  "class_id": 1,
  "teacher_id": 2,
  "disciplina": "Matematica",
  "dia_semana": "segunda",
  "hora_inicio": "08:00:00",
  "hora_fim": "09:30:00",
  "sala": "B12"
}
```

### Listar horarios

- `GET /schedules`
- Requer autenticacao

### Buscar horario

- `GET /schedules/:id`
- Requer autenticacao

### Atualizar horario

- `PUT /schedules/:id`
- Permissao: `gestor`

### Desativar horario

- `DELETE /schedules/:id`
- Permissao: `gestor`

## Materiais

### Criar material

- `POST /materials`
- Permissao: `professor`

Body:

```json
{
  "teacher_id": 2,
  "title": "Ficha 1",
  "description": "Exercicios introdutorios",
  "file_url": "https://exemplo.com/ficha1.pdf"
}
```

### Listar materiais

- `GET /materials`
- Requer autenticacao

### Buscar material

- `GET /materials/:id`
- Requer autenticacao

### Atualizar material

- `PUT /materials/:id`
- Permissao: `professor`

### Remover material

- `DELETE /materials/:id`
- Permissao: `professor`

## Tarefas

### Criar tarefa

- `POST /tasks`
- Permissao: `professor`

Body:

```json
{
  "title": "Trabalho 1",
  "description": "Resolver os exercicios",
  "deadline": "2026-05-10T23:59:59.000Z",
  "teacher_id": 2
}
```

### Listar tarefas

- `GET /tasks`
- Requer autenticacao

### Buscar tarefa

- `GET /tasks/:id`
- Requer autenticacao

### Atualizar tarefa

- `PUT /tasks/:id`
- Permissao: `professor`

### Remover tarefa

- `DELETE /tasks/:id`
- Permissao: `professor`

### Consultar submissoes da tarefa

- `GET /tasks/:id/submissions`
- Permissao: `professor` ou `gestor`

## Submissoes

### Criar submissao

- `POST /submissions`
- Permissao: `aluno`

Body:

```json
{
  "task_id": 1,
  "student_id": 3,
  "content": "Resposta da tarefa",
  "file_url": "https://exemplo.com/resposta.pdf"
}
```

### Listar submissoes

- `GET /submissions`
- Permissao: `aluno`, `professor` ou `gestor`

### Listar submissoes pendentes por query

- `GET /submissions/pending?teacher_id=2`
- Permissao: `professor` ou `gestor`

### Buscar submissao

- `GET /submissions/:id`
- Permissao: `aluno`, `professor` ou `gestor`

### Atualizar submissao

- `PUT /submissions/:id`
- Permissao: `professor` ou `gestor`

Body parcial:

```json
{
  "feedback": "Bom trabalho",
  "status": "graded"
}
```

### Remover submissao

- `DELETE /submissions/:id`
- Permissao: `gestor`

## Notas

### Criar nota

- `POST /grades`
- Permissao: `professor` ou `gestor`

Body:

```json
{
  "submission_id": 5,
  "score": 17,
  "feedback": "Bom desempenho"
}
```

### Listar notas

- `GET /grades`
- Permissao: `aluno`, `professor` ou `gestor`

### Buscar nota

- `GET /grades/:id`
- Permissao: `aluno`, `professor` ou `gestor`

### Atualizar nota

- `PUT /grades/:id`
- Permissao: `professor` ou `gestor`

### Remover nota

- `DELETE /grades/:id`
- Permissao: `professor` ou `gestor`

## Mensagens

### Enviar mensagem

- `POST /messages`
- Requer autenticacao

Body:

```json
{
  "sender_id": 1,
  "receiver_id": 2,
  "content": "Ola, tudo bem?"
}
```

### Inbox do utilizador

- `GET /messages/inbox/:userId`
- Requer autenticacao

### Marcar mensagem como lida

- `PUT /messages/:id/read`
- Requer autenticacao

### Chat encarregado-escola

- `GET /messages/chat/encarregado-escola/:userId?interlocutorId=2`
- Permissao: `encarregado`, `professor`, `gestor`

### Chat professor-aluno

- `GET /messages/chat/professor-aluno/:userId?interlocutorId=3`
- Permissao: `professor`, `aluno`

### Interlocutores do utilizador

- `GET /messages/interlocutors/:userId`
- Requer autenticacao

### Apagar mensagem

- `DELETE /messages/:id`
- Requer autenticacao

Body:

```json
{
  "userId": 1
}
```

## Presencas

### Criar presenca individual

- `POST /attendances`
- Permissao: `professor` ou `gestor`

Body:

```json
{
  "student_id": 3,
  "schedule_id": 1,
  "teacher_id": 2,
  "data_aula": "2026-04-27",
  "presente": true,
  "observacao": "Chegou a horas"
}
```

### Criar presencas em massa

- `POST /attendances/bulk`
- Permissao: `professor` ou `gestor`

Body:

```json
{
  "schedule_id": 1,
  "teacher_id": 2,
  "data_aula": "2026-04-27",
  "lista_presencas": [
    { "student_id": 3, "presente": true, "observacao": null },
    { "student_id": 4, "presente": false, "observacao": "Falta justificada" }
  ]
}
```

### Listar presencas

- `GET /attendances`
- Permissao: `gestor`

### Buscar presenca

- `GET /attendances/:id`
- Permissao: `professor` ou `gestor`

### Atualizar presenca

- `PUT /attendances/:id`
- Permissao: `professor` ou `gestor`

### Remover presenca

- `DELETE /attendances/:id`
- Permissao: `gestor`

## Observacoes importantes para integracao

- O backend trabalha com dois tipos de IDs em varios fluxos:
  - `user.id` para autenticacao e mensagens
  - `student.id`, `teacher.id`, `guardian.id` para entidades academicas
- Em materiais, tarefas, notas, horarios e presencas, confirme no frontend qual ID a tela possui antes de chamar a API
- `POST /materials` compara `teacher_id` com o utilizador autenticado; na pratica pode ser necessario mapear `user.id` e `teacher.id` com cuidado
- `GET /submissions/pending` espera `teacher_id` na query string
- `DELETE /messages/:id` espera `userId` no body para validar o remetente
- `POST /students/:id/photo` nao usa JSON; usa `multipart/form-data`
- As respostas nao estao 100% uniformes entre todos os endpoints, entao vale tratar no frontend:
  - lista simples: `[]`
  - lista com metadados: `{ total, data }`
  - lista vazia com mensagem: `{ message, data: [] }`

## Sugestao de fluxo para o frontend

1. Fazer login em `POST /tokens`
2. Guardar `token` e `user`
3. Enviar `Authorization: Bearer <token>` nas rotas protegidas
4. Guardar tambem os IDs especificos de `student`, `teacher` ou `guardian` quando necessarios
5. Centralizar tratamento de erro para ler:
   - `error`
   - `message`
   - `details`

