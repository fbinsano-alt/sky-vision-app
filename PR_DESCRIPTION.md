# feat: inicializa repositório Sky Vision (CLI, backend, Flutter, mockup)

## Resumo
Este PR adiciona a estrutura inicial do projeto Sky Vision, um kit para gerenciar e exibir capturas do céu usando Supabase Storage. Inclui:
- `sky_vision_app.py`: CLI em Python para upload, listagem, consulta e exclusão de imagens (requests).
- `backend/`: FastAPI backend com endpoints REST (`/upload`, `/list`, `/info/{file}`, `/delete/{file}`) usando `supabase-py`.
- `flutter/`: cliente Flutter mínimo que consome o backend e exibe uma galeria.
- `mockup_preview.html`: mockup visual (Home + Player).
- arquivos de apoio: `.env.example`, `requirements.txt`, `backend/requirements.txt`, `backend/Dockerfile`, `.gitignore`, `README.md`.

## Motivação
Fornecer um ponto de partida completo e funcional para:
- testar e administrar imagens no Supabase,
- expor um backend seguro para clientes móveis,
- ter um cliente Flutter pronto para prototipagem rápida.

## O que foi alterado
- Adicionados os arquivos iniciais do projeto (lista):
  - `sky_vision_app.py`
  - `requirements.txt`
  - `.env.example`
  - `backend/app/main.py`
  - `backend/requirements.txt`
  - `backend/Dockerfile`
  - `flutter/pubspec.yaml`
  - `flutter/lib/main.dart`
  - `flutter/lib/image_view_page.dart`
  - `mockup_preview.html`
  - `README.md`
  - `.gitignore`

## Como testar (rápido)
1. CLI:
   - Criar e ativar venv:
     - linux/mac: `python3 -m venv venv && source venv/bin/activate`
     - windows: `python -m venv venv` e ativar `.\venv\Scripts\Activate.ps1` (PowerShell)
   - `pip install -r requirements.txt`
   - Copiar `.env.example` → `.env` e preencher `SUPABASE_URL` e `SUPABASE_KEY` (NUNCA comitar).
   - `python sky_vision_app.py` e usar o menu (1: upload; 2: listar; 3: info; 4: delete).
2. Backend:
   - `cd backend`
   - criar/ativar venv e `pip install -r requirements.txt`
   - copiar `.env.example` → `.env` e preencher variáveis
   - `uvicorn app.main:app --reload --port 8000`
   - testar: `http://127.0.0.1:8000/list`
3. Flutter:
   - Abrir pasta `flutter/` no VS Code ou Android Studio
   - `flutter pub get`
   - Ajustar `backendBase` em `flutter/lib/main.dart` (usar `http://10.0.2.2:8000` para emulador Android)
   - `flutter run`

## Checklist (pré-merge)
- [ ] `.env.example` presente e `.env` ignorado no `.gitignore`
- [ ] Nenhuma chave sensível commiteda
- [ ] README com instruções básicas
- [ ] Backend responde `/list` e `/upload` localmente
- [ ] Cliente Flutter consegue carregar imagens (quando backend rodando)

## Notas de segurança
- Não commitar `SUPABASE_KEY` (service_role). Use variáveis de ambiente em produção.
- Em produção, mantenha `service_role` apenas no servidor e exponha endpoints autenticados.

## Observações e próximos passos recomendados
- Converter CLI para usar `supabase-py` completamente (opcional).
- Adicionar CI para testes básicos e lint.
- Se desejar, posso adicionar instruções de deploy (Heroku/Fly/Vercel/Docker) e pipeline de CI.
