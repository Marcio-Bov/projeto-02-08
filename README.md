# Olá Mundão - Node.js para Azure

Este é um app Node.js simples que exibe "Olá Mundão" em uma rota HTTP. Pronto para deploy no Microsoft Azure.

## Como rodar localmente

```sh
npm install
npm start
```

Acesse: http://localhost:3000

## Deploy no Azure

- Faça o deploy deste diretório em um Azure App Service.
- O arquivo `Procfile` e `azure.json` já estão configurados para Azure.

## Arquivos principais
- `server.js`: Código principal do servidor
- `package.json`: Dependências e scripts
- `Procfile`: Comando de inicialização para Azure
- `azure.json`: Configuração para Azure
