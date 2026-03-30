# 🎻 Arco & Nota — Alfabetização Musical para Violoncelo

App de aprendizado musical focado em violoncelo, com design inspirado em concertos clássicos e cordas.

---

## 🚀 Deploy: GitHub + Vercel

### 1. Crie um repositório no GitHub

```bash
git init
git add .
git commit -m "feat: Arco & Nota — versão inicial"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/arco-e-nota.git
git push -u origin main
```

### 2. Deploy na Vercel

1. Acesse [vercel.com](https://vercel.com) e faça login com sua conta GitHub
2. Clique em **"Add New Project"**
3. Importe o repositório `arco-e-nota`
4. Configurações:
   - **Framework Preset:** Other
   - **Root Directory:** `./`
   - **Build Command:** (deixe vazio — é HTML estático)
   - **Output Directory:** `./`
5. Clique em **Deploy** ✅

O app estará disponível em `arco-e-nota.vercel.app` em menos de 1 minuto.

---

## 🗄️ Integração com Supabase (opcional — para salvar progresso na nuvem)

Por padrão, o app salva o progresso no `localStorage` do navegador. Para sincronizar entre dispositivos, integre com Supabase:

### 1. Crie um projeto no Supabase

Acesse [supabase.com](https://supabase.com) → New Project.

### 2. Crie a tabela de progresso

No **SQL Editor** do Supabase, execute:

```sql
create table user_progress (
  id uuid primary key default gen_random_uuid(),
  user_id text not null unique,
  days integer default 0,
  minutes integer default 0,
  exercises integer default 0,
  dotzauer_completed integer default 0,
  streak integer default 0,
  current_study integer default 1,
  trophies jsonb default '{}',
  weekly_log jsonb default '[]',
  interval_score jsonb default '{}',
  updated_at timestamptz default now()
);

-- Habilitar acesso público (anônimo) para usuários sem login
alter table user_progress enable row level security;
create policy "Allow all" on user_progress for all using (true);
```

### 3. Adicione suas credenciais Supabase ao index.html

Localize o comentário `// SUPABASE INTEGRATION` no final do script e adicione:

```javascript
const SUPABASE_URL = 'https://SEU_PROJETO.supabase.co';
const SUPABASE_KEY = 'sua_anon_key_aqui';
```

### 4. Variáveis de ambiente na Vercel (recomendado)

Em vez de hardcodar as chaves, configure variáveis de ambiente:

1. No painel da Vercel → seu projeto → **Settings → Environment Variables**
2. Adicione:
   - `VITE_SUPABASE_URL` = sua URL do Supabase
   - `VITE_SUPABASE_ANON_KEY` = sua anon key

---

## 📦 Estrutura de Arquivos

```
arco-e-nota/
├── index.html          # App completo (single-file)
├── vercel.json         # Configuração de deploy
├── README.md           # Este arquivo
└── .gitignore          # Arquivos a ignorar
```

---

## 🎵 Funcionalidades

| Módulo | Descrição |
|--------|-----------|
| **Painel** | Sessão diária cronometrada, estatísticas e fases de progressão |
| **Notas & Escalas** | Piano interativo, escalas maior/menor com diagrama de cordas |
| **Tonalidade & Tônica** | Conceito de nota "casa" + jogo de identificação Maior/Menor |
| **Ritmo** | Pad de percussão com detecção de BPM e figuras rítmicas |
| **Arco & Sonoridade** | Os 3 fatores do som + checklist de aquecimento |
| **Afinador Cromático** | Afinador via microfone com agulha e detecção de cents |
| **Escalas + Metrônomo** | Escalas em ordem de dificuldade com metrônomo integrado |
| **Gravação & Análise** | Gravação via microfone + comparação com escala de referência |
| **Ear Training** | Intervalos, Maior/Menor, Tônicas e Ditado Melódico |
| **Método Dotzauer** | 10 estudos com checklist, foco e marcação de conclusão |
| **Conquistas** | Sistema de troféus e registro semanal de sessões |

---

## 🛠️ Tecnologias

- **HTML/CSS/JS puro** — sem dependências, carrega instantaneamente
- **Web Audio API** — síntese de áudio, metrônomo, afinador e ear training
- **MediaRecorder API** — gravação de áudio
- **localStorage** — persistência de dados local
- **Google Fonts** — Playfair Display + Cormorant Garamond + EB Garamond

---

## 📱 Compatibilidade

| Navegador | Suporte |
|-----------|---------|
| Chrome 90+ | ✅ Completo |
| Firefox 88+ | ✅ Completo |
| Safari 14+ | ✅ (microfone requer HTTPS) |
| Edge 90+ | ✅ Completo |
| Mobile (iOS/Android) | ✅ (recomendado Chrome) |

> ⚠️ **Importante:** O afinador e a gravação requerem HTTPS. A Vercel serve automaticamente com HTTPS — não há configuração adicional necessária.

---

## 🎻 Créditos

Desenvolvido com base na apostila *Arco & Nota — Pré-Alfabetização e Alfabetização Musical para Violoncelo*, com repertório da Igreja Cristã Maranata (ICM).
