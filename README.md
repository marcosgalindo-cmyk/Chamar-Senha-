[README.md](https://github.com/user-attachments/files/23808500/README.md)

# Sistema de Chamada de Senhas Online

Este projeto permite chamar senhas a partir de qualquer computador e exibi-las em tempo real em outros dispositivos conectados, usando Firebase como backend.

## 🧩 Funcionalidades
- Atualização em tempo real da senha exibida.
- Sincronização automática entre vários computadores.
- Interface simples: um painel de controle e um painel de visualização.
- Pronto para hospedagem gratuita (GitHub Pages, Netlify, Vercel etc.).

## 🚀 Como usar
1. Edite o arquivo `index.html`.
2. Insira suas credenciais Firebase:
   ```javascript
   const firebaseConfig = {
     apiKey: "SUA_API_KEY",
     authDomain: "SEU_DOMINIO.firebaseapp.com",
     databaseURL: "URL_DO_DATABASE",
     projectId: "SEU_PROJECT_ID",
     storageBucket: "SEU_BUCKET",
     messagingSenderId: "SENDER_ID",
     appId: "APP_ID"
   };
   ```
3. Faça upload do arquivo em qualquer hospedagem estática.
4. Abra o link em múltiplos computadores:
   - Um ou mais computadores chamam a senha.
   - Outros exibem o painel.

## 📦 Conteúdo do ZIP
- `index.html` – Página completa, com painel de chamada e painel de exibição.

## ☁️ Hospedagem recomendada
- **GitHub Pages** (grátis)
- **Netlify**
- **Vercel**

## 🔧 Melhorias possíveis
- Painel de TV
- Múltiplas filas (A/B/C…)
- Sons personalizados para a chamada
- Layout profissional

Se quiser, posso criar qualquer uma dessas melhorias.
