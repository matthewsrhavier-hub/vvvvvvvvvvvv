# 🎥 V-HOST: Premium Video Hosting

Bem-vindo ao **V-HOST**, uma plataforma de hospedagem de vídeo moderna e elegante, desenvolvida para oferecer uma experiência "Premium" com design baseado em Glassmorphism e animações suaves.

## ✨ Principais Funcionalidades

1.  **Player Customizado**: Utiliza o `Plyr` integrado com controles modernos e suporte para alta definição.
2.  **Dashboard Glassmorphism**: Interface dark mode ultra-moderna com efeitos de desfoque e transparência.
3.  **Sistema de Upload**: Integração completa com **Supabase Storage** para arquivos de vídeo e **Supabase Database** para metadados (título, descrição, etc.).
4.  **Galeria Dinâmica**: Exposição dos vídeos com cards interativos e efeitos de hover.
5.  **Mock Mode**: Se as credenciais do banco não forem fornecidas, o app entra em modo de demonstração automaticamente para você ver o design em ação.

## 🛠️ Tecnologias Utilizadas

- **Vite + React + TS**: Para performance e tipagem.
- **Supabase**: Backend-as-a-Service (Banco de dados e Storage).
- **Framer Motion**: Para animações de entrada e interações fluidas.
- **Lucide Icons**: Conjunto de ícones minimalistas.
- **Plyr**: O player de vídeo mais bonito e leve da web.

## 🚀 Como Ativar o Banco de Dados

Siga estes passos para que seus uploads fiquem salvos de verdade:

1.  **Crie um Projeto no [Supabase](https://supabase.com)**.
2.  **Crie a Tabela `videos`**: No SQL Editor, rode o comando:
    ```sql
    create table videos (
      id uuid default gen_random_uuid() primary key,
      title text not null,
      description text,
      url text not null,
      thumbnail text,
      created_at timestamptz default now()
    );
    ```
3.  **Crie o Bucket de Storage**: Vá em "Storage", crie um bucket chamado `hosting` e marque-o como **Public**.
4.  **Configure o Arquivo `.env`**: Renomeie o arquivo `.env.example` para `.env` e coloque sua `URL` e `ANON_KEY` obtidas no dashboard do Supabase (Project Settings > API).

## 📁 Estrutura de Arquivos

- [App.tsx](file:///c:/Users/minwi/Downloads/script/src/App.tsx): Interface principal e lógica do player.
- [supabase.ts](file:///c:/Users/minwi/Downloads/script/src/lib/supabase.ts): Funções de comunicação com o banco.
- [index.css](file:///c:/Users/minwi/Downloads/script/src/index.css): Sistema de design (Glassmorphism, Cores, Layout).

---
**Dica**: Para rodar o projeto agora, basta usar `npm run dev` no terminal!
