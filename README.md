# MeraKia • Frontend

Interface do marketplace de produtos personalizados. Usa React, TypeScript, Vite e Tailwind CSS.

## Execução local

1. Inicie o backend MeraKia em outro terminal. A interface usa http://localhost:8000/api/v1. Para mudar esse endereço, copie `.env.example` para `.env`, edite VITE_API_URL e reinicie o Vite. Não inclua segredos nas variáveis VITE_.
2. Com Node.js 20 e npm instalados, rode `npm ci` e depois `npm run dev` na raiz deste repositório. Também é possível usar `docker compose up --build` no lugar dos comandos npm.
3. Acesse http://localhost:5173 e confira o catálogo e o login.

Para compilar, execute `npm run build`. O resultado fica em `dist/`.

Origem da separação [MeraKia](https://github.com/Eduardafpires25/Merakia/tree/a2e85d4206c1fab0b21482d8e19ee142cb31db50/src/web).
