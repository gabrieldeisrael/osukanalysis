# Evidências

Artefatos coletados durante a análise do `OsukTune-beta-1.02.exe`. **O executável não é redistribuído** neste repositório.

## Estrutura

- `01-arquivo/` — SHA-256, `file`, `exiftool` e verificação de assinatura do binário.
- `02-binario/` — relatório PE (`pefile`), metadados .NET (`dnfile`) e strings relevantes.
- `03-sites/` — capturas textuais das páginas, API de preço, cabeçalhos de download, política de privacidade/termos, mapa de contradições e HTML bruto (com checksums em `html/SHA256.txt`).
- `04-runtime-wine/` — log completo da execução em Wine (prefix isolado) e resumo.

## Integridade da amostra

SHA-256 do arquivo analisado (idêntico ao servido pelo site oficial):

```
d0c90544ea148a3b9fd68b33e81304acadea2c644a298b68b5b0db4096339285
```

## Limites

Os artefatos documentam o que foi observado. Não constituem prova de intenção maliciosa nem de dano a terceiros. O teste em Wine parou antes das rotinas de otimização.
