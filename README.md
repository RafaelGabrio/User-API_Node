[LICENSE__BADGE]: https://img.shields.io/github/license/Fernanda-Kipper/Readme-Templates?style=for-the-badge
[JAVASCRIPT__BADGE]: https://img.shields.io/badge/Javascript-000?style=for-the-badge&logo=javascript
[TYPESCRIPT__BADGE]: https://img.shields.io/badge/typescript-D4FAFF?style=for-the-badge&logo=typescript
[EXPRESS__BADGE]: https://img.shields.io/badge/express-005CFE?style=for-the-badge&logo=express
[VUE__BADGE]: https://img.shields.io/badge/VueJS-fff?style=for-the-badge&logo=vue
[NEST__BADGE]: https://img.shields.io/badge/nest-7026b9?style=for-the-badge&logo=nest
[GRAPHQL__BADGE]: https://img.shields.io/badge/GraphQL-e10098?style=for-the-badge&logo=graphql
[JAVA_BADGE]:https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white
[SPRING_BADGE]: https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white
[MONGO_BADGE]:https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white
[AWS_BADGE]:https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white
[PYTHON_BADGE]:https://img.shields.io/badge/Python-3.11.9-blue?style=for-the-badge&logo=python&logoColor=lightskyblue
[PRS_BADGE]:https://img.shields.io/badge/PRs-welcome-green?style=for-the-badge
[NODE_BADGE]:https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white
[PRISMA_BADGE]:https://img.shields.io/badge/Prisma-3982CE?style=for-the-badge&logo=Prisma&logoColor=white


<h1 align="center" style="font-weight: bold;">Users API 💻</h1>


![javascript][JAVASCRIPT__BADGE]
![mongo][MONGO_BADGE]
![node][NODE_BADGE]
![prisma][PRISMA_BADGE]

<details open="open">
<summary>Table of Contents</summary>
  
- [🚀 Getting started](#started)
  - [Prerequisites](#prerequisites)
  - [Cloning](#cloning)
  - [Starting](#starting)
- [📍 API Endpoints](#routes)
  - [GET /authenticate](#get-user-detail)
  - [POST /authenticate](#post-user-detail)
  - [PUT /authenticate](#put-user-detail)
  - [DELETE /authenticate](#del-user-detail)
- [📫 Contribute](#contribute)
  
</details>

<p align="center">
  <b>Projeto feito a partir da <a href="https://www.youtube.com/watch?v=k4Rsy8GbKE0">video aula </a>com intenção de aprender e melhorar a experiência NODE. A ideia é ir desenvolvendo mais funcionalidades para esse repositório. </b>
</p>

<h2 id="started">🚀 Getting started</h2>

How to run your project locally:

<h3 id="prerequisites">Prerequisites</h3>

Here you list all prerequisites necessary for running your project. For example:

- [NodeJS](https://nodejs.org/en/download)
- [Git 2](https://git-scm.com/install/)

<h3 id="cloning">Cloning</h3>

How to clone your project:

```bash
git clone https://github.com/RafaelGabrio/User-API_Node.git
```

<h3 id="starting">Starting</h3>


How to start your project:

- put your DATABASE_URL in .env file

```bash
cd API
npm i
node --watch server.js
``````


<h2 id="routes">📍 API Endpoints</h2>

| route               | description                                          
|----------------------|-----------------------------------------------------
| <kbd>GET /usuarios<?name=Anima&age=25></kbd>     | retrieves user info see [response details](#get-user-detail)
| <kbd>POST /usuarios</kbd>     | save user into the api see [request details](#post-user-detail)
| <kbd>PUT /usuarios/:id</kbd>     | edit user into the api see [request details](#put-user-detail)
| <kbd>DELETE /usuarios/:id</kbd>     | delete user into the api see [response details](#del-user-detail)

<h3 id="get-user-detail">GET /usuarios</h3>

**RESPONSE**
```json
{
  "id": "sdfhjdlifxc_d",
  "email": "anima.teste@exemplo.com",
  "name": "Anima",
  "age": "25"
}
```

<h3 id="post-user-detail">POST /usuarios</h3>

**REQUEST**
```json
{
  "email": "anima.teste@exemplo.com",
  "name": "Anima",
  "age": "25"
}
```

**RESPONSE**
```json
{
  "email": "anima.teste@exemplo.com",
  "name": "Anima",
  "age": "25"
}

```
<h3 id="put-user-detail">PUT /usuarios/sdfhjdlifxc_d</h3>

**REQUEST**
```json
{
  "email": "anima.teste1@exemplo.com",
  "name": "Anima",
  "age": "33"
}
```

**RESPONSE**
```json
{
  "email": "anima.teste1@exemplo.com",
  "name": "Anima",
  "age": "33"
}

```
<h3 id="del-user-detail">DELETE /usuarios/sdfhjdlifxc_d</h3>

**RESPONSE**
```json
{ message: "Usuário deletado com sucesso" }
```

<h2 id="contribute">📫 Contribute</h2>

Feel free to contribute to this project, whether by adding a new feature or fixing a bug. I'll be happy to follow up on every _Pull Request_!


1. `git clone https://github.com/RafaelGabrio/User-API_Node.git`
2. `git checkout -b feature/NAME`
3. Follow commit patterns
4. Open a Pull Request explaining the problem solved or feature made, if exists, append screenshot of visual modifications and wait for the review!

_or_

Use the _Issues_ menu to suggest adjustments, improvements, and report bugs. Thank you in advance. 🤝

<h3>Documentations that might help</h3>

[📝 How to create a Pull Request](https://www.atlassian.com/br/git/tutorials/making-a-pull-request)

[💾 Commit pattern](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)