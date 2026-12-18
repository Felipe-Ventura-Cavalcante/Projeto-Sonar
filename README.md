# Sonar

Rede social para quem gosta de música. No Sonar, a pessoa cria um perfil, publica fotos e vídeos, curte e comenta posts de outros usuários, compartilha partituras em PDF e acompanha o próprio engajamento numa dashboard. Tem ainda o **BOB IA**, um assistente que usa o Google Gemini para sugerir a descrição dos posts.

Projeto individual do 1º semestre do curso de **Análise e Desenvolvimento de Sistemas** na **SPTech** (São Paulo Tech School), desenvolvido em 2025.

## Funcionalidades

- **Cadastro e login**: o cadastro valida o formato do e-mail, exige senha com pelo menos 8 caracteres e um caractere especial, confere a confirmação de senha e não aceita nome ou e-mail já usados.
- **Perfil**: foto de perfil enviada pelo próprio usuário, descrição editável e a lista das suas publicações.
- **Visitar perfis**: clicando no autor de um post no Explorer, você abre o perfil dele com as publicações.
- **Publicações**: posts com descrição e imagem (PNG, JPG, GIF, WEBP ou SVG) ou vídeo MP4.
- **Curtidas e comentários** nas publicações.
- **Explorer**: feed com os posts de todos os usuários, do mais recente para o mais antigo.
- **Fórum de partituras**: envio de partituras em PDF com descrição, busca pelo nome e download dos arquivos.
- **Dashboard**: total de publicações feitas e de curtidas e comentários recebidos, com uma seta que compara a última semana com interações à semana anterior, e um gráfico semanal das curtidas e comentários (Chart.js).
- **BOB IA**: na tela de novo post, você descreve o contexto da publicação e o assistente gera um comentário com tema musical usando o Google Gemini (`gemini-2.0-flash`, via `@google/genai`). O texto pode ser copiado com um clique.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Back-end | Node.js, Express, `multer` (upload de imagens, vídeos e PDFs), `dotenv` |
| Banco de dados | MySQL, com o driver `mysql2` |
| Front-end | HTML, CSS, JavaScript, Chart.js |
| IA | Google Gemini via `@google/genai` |

## Estrutura do repositório

```
Banco de dados/       script SQL e modelagem lógica do banco
Minha API/            aplicação (servidor Express + front-end)
├── app.js            ponto de entrada do servidor
├── public/           home, login, cadastro, CSS e imagens
│   └── site/         telas internas: explorer, perfil, new post, fórum e dashboard
└── src/              rotas, controllers, models e configuração do banco e dos uploads
```

## Como rodar localmente

**Pré-requisitos:** Node.js, MySQL Server e, para usar o BOB IA, uma chave da API do Gemini gerada no [Google AI Studio](https://aistudio.google.com/).

1. Clone o repositório:

   ```bash
   git clone https://github.com/Felipe-Ventura-Cavalcante/Projeto-Sonar.git
   cd Projeto-Sonar
   ```

2. Crie o banco de dados executando o script [`Banco de dados/Banco de Dados.sql`](<Banco de dados/Banco de Dados.sql>) no MySQL. Ele cria o banco `sonar` e as tabelas.

3. Configure as variáveis de ambiente. Dentro de `Minha API`, copie o `.env.example` para `.env.dev` e preencha o usuário e a senha do MySQL (`DB_USER`, `DB_PASSWORD`) e a chave do Gemini (`MINHA_CHAVE`):

   ```bash
   cd "Minha API"
   cp .env.example .env.dev
   ```

   > O `app.js` vem configurado no modo `desenvolvimento`, que lê o `.env.dev`. Para usar o `.env`, troque o modo nas linhas 1 e 2 do `app.js` para `producao`.

4. Crie as pastas onde os uploads são salvos (elas não fazem parte do repositório):

   ```bash
   mkdir -p "public/assets/imagens dos posts" public/assets/arquivos_pdf
   ```

5. Instale as dependências e inicie o servidor:

   ```bash
   npm i
   npm start
   ```

6. Acesse `http://localhost:3033` (ou a porta definida em `APP_PORT`).

## Prints

<!--
Salve as capturas em docs/prints/ com os nomes abaixo, descomente a tabela e apague a linha "Em breve".

| Home | Explorer |
| --- | --- |
| ![Home](docs/prints/home.png) | ![Explorer](docs/prints/explorer.png) |

| Perfil | Novo post com o BOB IA |
| --- | --- |
| ![Perfil](docs/prints/perfil.png) | ![Novo post com o BOB IA](docs/prints/newpost-bob-ia.png) |

| Fórum de partituras | Dashboard |
| --- | --- |
| ![Fórum de partituras](docs/prints/forum.png) | ![Dashboard](docs/prints/dashboard.png) |
-->

_Em breve._

## Documentação

- [Apresentação em slides (PDF)](<Apresentação em slide - PROJETO SONAR.pdf>)
- [Documentação do projeto (Word)](<Documentação - Projeto pessoal.docx>)
- [Modelagem lógica do banco](<Banco de dados/Modelágem lógica.png>)
- [Product backlog (Excel)](<Product backlogs.xlsx>)

## Autor

**Felipe Ventura Cavalcante**

[LinkedIn](https://www.linkedin.com/in/felipe-ventura-cavalcante-987970341/) · [GitHub](https://github.com/Felipe-Ventura-Cavalcante)
