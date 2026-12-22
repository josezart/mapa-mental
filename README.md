# Mapa Mental

App de mapas mentais que roda no navegador. É um único arquivo HTML, sem instalação, sem servidor e sem dependências.

## Como usar

Abra `index.html` no navegador.

Para usar pela internet, ative o GitHub Pages: **Settings › Pages › Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`.

## Recursos

- Vários mapas, organizados em pastas, com gravação automática
- Notas com textos longos em qualquer ideia
- Organização automática dos ramos à esquerda e à direita
- Arrastar um ramo para outro lugar, trocar a cor, recolher e expandir
- Desfazer e refazer
- Exportação em PNG, Markdown e JSON
- Importação de JSON, Markdown e TXT com recuo
- Uso com mouse, teclado ou toque, com tema claro e escuro

## Atalhos

| Tecla | Ação |
| --- | --- |
| Tab | Nova subideia |
| Enter | Nova ideia ao lado |
| F2 ou digitar | Editar o texto |
| Shift+Enter (durante a edição) | Quebrar linha |
| Shift+Enter (fora da edição) | Abrir a nota da ideia |
| Setas | Navegar |
| Alt+↑ / Alt+↓ | Mudar a ordem |
| Espaço | Recolher ou expandir |
| Delete | Excluir |
| Ctrl+Z / Ctrl+Y | Desfazer / refazer |
| Ctrl+0 | Enquadrar o mapa |
| Ctrl+S | Salvar cópia em JSON |

## Onde ficam os dados

Cada mudança é gravada em dois lugares:

1. **No navegador**, sempre.
2. **Em uma pasta do seu computador**, depois de clicar em **Sem backup › Escolher pasta de backup** (Chrome ou Edge no computador). O arquivo `mapas.json` tem o estado atual e `mapas-AAAA-MM-DD.json` guarda uma cópia por dia.

Se a pasta for sincronizada (Google Drive, OneDrive), os mapas também ficam na nuvem e podem ser abertos em outro computador ligado à mesma pasta. Se um mapa mudar nos dois, as duas versões são mantidas.

Em outros navegadores e no celular, use **Baixar todos os mapas (JSON)**. Para restaurar, use **Recuperar de um arquivo**.

Os mapas nunca são enviados a este repositório.
