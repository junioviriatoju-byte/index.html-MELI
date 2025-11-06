# Portal Semanal (Firebase + GitHub Pages)

Portal semanal multiusuário (Operações SMG01/08/09/15) com:
- Metas x Realizado, GAP e Aderência (regra especial para **Multas = meta 0**)
- Ações com múltiplos responsáveis e e-mail via `mailto:`
- Histórico por semana e **histórico de ações concluídas** (em modal)
- Persistência em **Cloud Firestore** (tempo real) e **login anônimo**

## Como publicar no GitHub Pages (sem instalar nada)
1. Crie um repositório no GitHub (ex.: `portal-semanal`).
2. Faça upload destes arquivos:
   - `index.html` (este arquivo já contém o app inteiro)
3. Vá em **Settings → Pages → Build and deployment → Deploy from a branch**.
4. Selecione **Branch `main`** e **Folder `/ (root)`**, clique **Save**.
5. O GitHub gerará um link como: `https://SEU_USUARIO.github.io/portal-semanal/`

## Firebase (pré-requisitos)
- **Authentication → Anônimo: ON**
- **Firestore Database → criado (modo produção)**
- Regras mínimas:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /portal/state {
      allow read, write: if request.auth != null;
    }
  }
}
```

No `index.html` já está incluído seu `firebaseConfig`.
