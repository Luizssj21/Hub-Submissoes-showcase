# Hub de Submissões · Repositório de materiais acadêmicos

> Projeto em equipe no Laboratório de Educação Digital (LED) da Unimontes, onde atuo como bolsista de desenvolvimento.
>
> Este repositório é a vitrine pública do projeto. O código-fonte pertence ao laboratório e fica em um repositório privado.

![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat&logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

## Sobre

Sistema web para submissão, curadoria e publicação de produções e materiais acadêmicos. Autores enviam materiais por categoria, a equipe revisa e aprova, e o conteúdo publicado fica disponível para busca e download em um portal público.

## Funcionalidades

- **Portal público:** página inicial, busca, página de cada material e downloads por categoria.
- **Submissão de materiais:** formulário com campos configuráveis por categoria, limite de arquivos e de extensões, coautores e confirmação por código enviado ao e-mail.
- **Fluxo de curadoria:** fila de revisão com os status submetido, em revisão, aprovado, rejeitado e publicado, histórico de cada mudança e aviso por e-mail ao autor.
- **Gestão de categorias:** criação, reordenação por arrastar e soltar, ações em lote e configuração de mídia.
- **Gestão de usuários:** cadastro direto pelo administrador, permissões por usuário (Spatie Permission) e conclusão de cadastro por convite.
- **Autenticação:** login e recuperação de senha por e-mail.
- **Logs de auditoria** das ações administrativas.

## Arquitetura e stack

| Camada | Tecnologias |
| :--- | :--- |
| Back-end | PHP 8.2+, Laravel 12, Laravel Sanctum, Spatie Permission |
| Front-end | React 19, TypeScript, Inertia.js, Tailwind CSS 4, Lucide Icons |
| Dados | MariaDB ou MySQL (SQLite em desenvolvimento) |
| Qualidade | Pest |

O back-end separa as camadas de domínio (contratos de repositório), aplicação (casos de uso) e infraestrutura (repositórios Eloquent), além de uma API versionada (`/api/v1`) para usuários, categorias e conteúdos, com Events e Listeners para as notificações de status.

## Minha contribuição

Entre agosto e outubro de 2026 fui responsável pela reformulação da aplicação para Inertia.js com React: layout completo, autenticação, painel administrativo, fluxo de submissão com validações e confirmação por e-mail, gestão de categorias e usuários, nova identidade visual, endurecimento de segurança e modularização do controlador administrativo.

## Telas

_Em breve._

---

**Luiz Fernando** · [LinkedIn](https://www.linkedin.com/in/luiz-fernando-ssj16/) · [Portfólio](https://portfolio-luizssj21.vercel.app/)
