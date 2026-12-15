# A Trilha do Tarot

Dashboard web em tempo real para noite de jogos usando React + Supabase.

## O que o projeto entrega

- Login interno sem cadastro publico.
- Usuario mestre (credenciais definidas localmente, fora do repositorio) com aba mestre para:
  - criar sessoes de jogo
  - cadastrar jogadores internos
  - adicionar/remover jogadores de uma sessao
- Jogadores cadastrados pelo mestre, sem cadastro publico.
- Acessos criados fora do repositorio, com senhas definidas localmente.
- Modo pronto: quando todos da sessao marcam pronto, a partida inicia automaticamente com ordem aleatoria.
- Turno em tempo real: quem joga agora e quem joga depois.
- Fluxo de mesa fisica: cada jogador inicia com 1 ponto e sem cartas; no turno, registra no dashboard a carta puxada no baralho real.
- A carta registrada entra na mao do jogador, tem efeito aplicado e, ao atingir 5 cartas na mao, o jogador descarta 1 para a pilha de descarte.
- Quando o deck acabar sem vencedor, o ciclo reinicia com novo embaralhamento.
- Cartas do tarot com visual mistico, efeito e leitura simbolica.
- Fichas atualizadas ao vivo para todos os celulares.
- Vitoria ao chegar em 10 fichas.
- Ao finalizar: opcao de iniciar nova partida ou voltar ao menu.

## Stack

- React + Vite + TypeScript
- Supabase (`@supabase/supabase-js`) com realtime via `postgres_changes`

## Configuracao do Supabase

1. Abra o SQL Editor do seu projeto Supabase.
2. Execute o script [supabase/schema.sql](./supabase/schema.sql).
3. Confirme que as tabelas foram criadas e crie os acessos (mestre/jogadores) fora do repositorio, com senhas fortes definidas localmente.

### Banco ja existente (migracao rapida)

Se o banco ja estava em uso antes das colunas de modo/estado, execute tambem:

- [supabase/20260403_add_mode_state_columns.sql](./supabase/20260403_add_mode_state_columns.sql)

Sem essa migracao, o app entra em modo de compatibilidade automaticamente.

## Variaveis de ambiente

Copie `.env.example` para `.env.local` e preencha com os dados do seu projeto Supabase. Nunca commite valores reais.

```bash
VITE_SUPABASE_URL=https://seu-projeto.supabase.co
VITE_SUPABASE_ANON_KEY=sua-anon-key
```

> Importante: a secret key do Supabase **nao** deve ser usada no frontend nem commitada no Git.

## Rodando localmente

```bash
npm install
npm run dev
```

## Build de producao

```bash
npm run build
```

## Deploy na Vercel

1. Suba o repositorio para o GitHub.
2. Importe o repositorio na Vercel.
3. Configure as variaveis:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
4. Deploy.

## Acesso

Sem cadastro publico: o mestre cadastra os jogadores. Credenciais iniciais devem ser definidas no seu banco/ambiente local e nao devem ser publicadas neste repositorio.
