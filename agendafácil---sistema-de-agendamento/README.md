# AgendaFácil - Sistema de Agendamento

Este projeto é um sistema completo de agendamento com portais para Clientes, Profissionais e Administração.

## Como publicar na Vercel

Para publicar este site na Vercel, siga os passos abaixo:

1.  **Crie uma conta na Vercel** (se ainda não tiver uma).
2.  **Conecte seu repositório GitHub** ou use a [Vercel CLI](https://vercel.com/cli).
3.  **Configure as Variáveis de Ambiente**:
    No painel da Vercel, vá em *Settings* > *Environment Variables* e adicione as seguintes chaves (obtidas no seu projeto Supabase):
    - `VITE_SUPABASE_URL`: A URL do seu projeto Supabase.
    - `VITE_SUPABASE_ANON_KEY`: A chave anônima (anon key) do seu projeto Supabase.
4.  **Configurações de Build**:
    A Vercel deve detectar automaticamente que é um projeto Vite. Se não, use:
    - **Framework Preset**: `Vite`
    - **Build Command**: `npm run build`
    - **Output Directory**: `dist`
5.  **Deploy**: Clique em Deploy.

## Estrutura do Projeto

- `src/pages/CustomerPortal.tsx`: Portal para clientes agendarem e gerenciarem perfil.
- `src/pages/ProfessionalPage.tsx`: Painel para profissionais gerenciarem seus horários.
- `src/pages/AdminPage.tsx`: Painel administrativo completo.
- `src/services/api.ts`: Camada de integração com o Supabase.
- `supabase_full_setup.sql`: Script para criar todas as tabelas necessárias no Supabase.

## Banco de Dados (Supabase)

Certifique-se de executar o conteúdo do arquivo `supabase_full_setup.sql` no Editor SQL do seu projeto Supabase para que o sistema funcione corretamente.
