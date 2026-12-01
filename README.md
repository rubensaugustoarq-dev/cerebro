# Cérebro

Leitor e editor de cofres Markdown (compatível com Obsidian): notas com links, grafo, canvas, anexos (PDF, imagens), tarefas, locais e planilhas.

**Privacidade:** este repositório tem só o código. O app roda no navegador e lê a pasta escolhida no próprio computador; nenhuma nota, imagem ou planilha é enviada para cá.

## Usar
1. Abra o site no Chrome ou Edge.
2. Clique em **Instalar** (ícone na barra de endereço) para usar como aplicativo.
3. Clique em **Abrir pasta do cofre** e escolha a pasta das notas.

## Configuração por cofre (opcional)
Crie `cerebro.config.json` na raiz do cofre:

```json
{
  "areas": [{ "id": "clientes", "nome": "Clientes", "cor": "#23824e", "corEscura": "#8dd8ab", "icone": "shield", "pastas": ["01_Projetos/Clientes"] }],
  "tarefas": "00_Entrada/Tarefas.md",
  "protegidas": ["Originais"],
  "atualizarSegundos": 30
}
```