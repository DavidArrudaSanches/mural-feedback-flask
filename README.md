# Mural de Feedback

Aplicação web em **Flask** e **MySQL** para publicar, curtir e apagar comentários, com cadastro e login de usuários.
Projeto feito no curso Técnico em Desenvolvimento de Sistemas do SENAI, em 2025, com contribuições de colegas de turma.

## Funcionalidades

- Cadastro e login de usuários, com a senha guardada como hash (SHA-256)
- Sessão do Flask: só quem está logado acessa o mural
- Publicar, apagar, curtir e descurtir comentários
- Rota `/api/get/mensagens`, que devolve os comentários em JSON
- Consultas SQL parametrizadas, que protegem contra SQL injection

## Tecnologias

Python · Flask · Jinja2 · MySQL (mysql-connector-python) · HTML · CSS

## Estrutura

```
app.py              rotas do Flask
data/conexao.py     conexão com o MySQL (lê os dados do arquivo .env)
model/              regras de usuários e de mensagens
migration/          script SQL que cria o banco
templates/          páginas HTML (Jinja2)
static/             estilos CSS
```

## Como rodar

1. Crie o banco rodando `migration/dbFeedback.sql` no MySQL.
2. Copie `.env.example` para `.env` e preencha com os dados do seu banco.
3. Instale as dependências:
   ```
   pip install -r requirements.txt
   ```
4. Inicie o servidor e abra http://localhost:8080
   ```
   python app.py
   ```

## Próximos passos

- Concluir a rota `/api/get/ultimamensagem`, iniciada para a integração com um ESP32
