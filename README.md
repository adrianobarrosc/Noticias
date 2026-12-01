# Notícias

Resumo diário das newsletters de Notícias, Esportes e Cultura, com o podcast do dia — página que pode ser instalada como app (PWA).

- Página: https://adrianobarrosc.github.io/Noticias/
- Atualizada todo dia pela tarefa agendada "Resumo Diário de Newsletters" no Claude, que grava `data/hoje.json`, `data/dias/AAAA-MM-DD.json`, `data/indice.json` e o áudio em `audio/AAAA-MM-DD.mp3` (últimos 30 dias).

## Formato de `data/dias/AAAA-MM-DD.json`

```json
{
  "data": "AAAA-MM-DD",
  "data_extenso": "Terça-feira, 1 de dezembro de 2026",
  "total_emails": 9,
  "manchete": { "secao": "Notícias", "titulo": "…", "linha_fina": "…" },
  "secoes": [
    { "nome": "Notícias", "itens": [ { "newsletter": "…", "titulo": "…", "paragrafos": ["…"] } ], "por_que_importa": "…" },
    { "nome": "Esportes", "itens": [], "por_que_importa": "" },
    { "nome": "Cultura", "itens": [], "por_que_importa": "" }
  ],
  "radar": [ { "assunto": "…", "secao": "Notícias", "nota": "…" } ],
  "fontes": ["…"],
  "audio": "audio/AAAA-MM-DD.mp3",
  "audio_duracao": "4:12",
  "aviso": "",
  "gerado_em": "AAAA-MM-DDTHH:MM:SS-03:00"
}
```
