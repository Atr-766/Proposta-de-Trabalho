# TechCare Cloud
Sistema web responsivo para gerenciamento de chamados de suporte técnico.

## Recursos
- Painel de indicadores, chamados recentes, busca e filtro por status.
- Cadastro de chamados e atualização de status.
- API REST Node.js/Express com banco PostgreSQL.
- Modo de demonstração visual quando o banco ainda não está configurado.

## Executar localmente
1. Instale Node.js 18+ e PostgreSQL.
2. Crie o banco `techcare`.
3. Execute `sql/schema.sql` e depois `sql/seed.sql` no banco.
4. Execute `npm install`.
5. Defina `DATABASE_URL=postgresql://usuario:senha@localhost:5432/techcare`.
6. Execute `npm start` e acesse http://localhost:3000.

## Publicar pelo Render
1. Envie todos os arquivos para um repositório GitHub.
2. No Render, escolha New + > Blueprint e conecte o repositório.
3. O `render.yaml` configura o serviço e o PostgreSQL.
4. Execute os arquivos SQL no banco criado pelo Render usando um cliente PostgreSQL.
5. Abra a URL pública e confira `/api/health`.

A autorização de contas GitHub/Render deve ser feita pelo proprietário. Nunca compartilhe senha ou código de autenticação.
