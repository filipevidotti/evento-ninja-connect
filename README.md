# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/187638c2-a0f9-4db6-b775-f0578bcca2b5

## Como funciona o consumo de dados?

A partir da versão atual, o projeto **não utiliza mais dados mockados**. Todas as operações de eventos e autenticação agora são realizadas via chamadas REST para uma API externa, utilizando a biblioteca [axios](https://axios-http.com/).

- O contexto de eventos (`EventContext`) e autenticação (`AuthContext`) foram adaptados para consumir endpoints REST.
- Os dados são carregados, criados, atualizados e removidos diretamente na API, garantindo maior integração e escalabilidade.

## Como instalar e rodar o projeto?

O projeto depende do Node.js, npm e agora também do axios para requisições HTTP.

## Principais tecnologias utilizadas

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS
- **Axios** (requisições HTTP para API REST)

## Arquitetura Técnica
- Frontend: React com TypeScript
- Estilização: TailwindCSS
- Estado: TanStack Query
- Roteamento: React Router DOM
- Validação: Zod
- UI Components: Radix UI
- Formulários: React Hook Form

## Como configurar a API

No código, altere a constante `API_URL` para o endereço da sua API REST. Exemplo:

## Como funciona a integração com a API?

- O projeto faz chamadas HTTP para os endpoints REST definidos na sua API.
- Exemplos de endpoints utilizados:
  - `GET /events` para listar eventos
  - `POST /events` para criar eventos
  - `GET /applications?userId=...` para listar candidaturas
  - `POST /applications` para se candidatar a uma função
  - `PUT /applications/:id` para atualizar o status de uma candidatura

Adapte os endpoints conforme a estrutura da sua API.

## Como posso contribuir?

Siga o fluxo padrão de GitHub, Lovable ou Codespaces para editar e enviar suas alterações.

## Como posso publicar ou conectar domínio?

Acesse [Lovable](https://lovable.dev/projects/187638c2-a0f9-4db6-b775-f0578bcca2b5), clique em Share -> Publish ou siga as instruções para conectar um domínio personalizado.

---

**Observação:**  
Se você estiver migrando de uma versão anterior, remova os dados mockados dos contextos e garanta que todos os métodos estejam utilizando axios para comunicação com a API.
