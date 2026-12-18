# Teste dinâmico em Wine (isolado)

Executado em 2026-12-18. Log completo: `run4.log`.

## Ambiente

- Wine 10.0 (Debian), prefix isolado em `/tmp/opencode/osuk-test/prefix64`
- .NET Framework 4.8 instalado via `winetricks dotnet48`
- Comando: `wine OsukTune-beta-1.02.exe --self-test`
- `WINEDEBUG=err+all`
- Tentativa prévia com `bwrap --unshare-all --share-net` falhou com `wine: could not load ntdll.so: (null)` (limitação do loader/multiarch no sandbox, não do EXE)

## O que foi observado

- O assembly .NET carregou e a interface iniciou (`GdipCreateHalftonePalette`, fontes, WinForms).
- O app passou a consultar hardware e serviços: `Win32_Processor`, `Win32_VideoController`, `Win32_BIOS`, `Win32_BaseBoard`, services.
- Muitos avisos `wbemprox ... QueryInterface not implemented` (limitação do Wine).
- O processo travou em `RtlpWaitForCriticalSection section ... "dlls/wbemprox/builtin.c: table.cs" wait timed out`.
- Foi encerrado com SIGTERM (`exit=143`).

## O que NÃO foi observado

- Nenhuma conexão de rede ativa (`ss`/`lsof` sem sockets relacionados ao processo).
- Nenhuma chave `Software\OsukTune` criada no registry do prefix.
- Nenhum arquivo `pro.license` criado.
- Nenhum indicador de keylogger, injeção ou persistência nos logs.

## Interpretação segura

O teste confirma que o programa inicia e lê hardware local, coerente com a proposta de "otimização". Ele **não prova** ausência de comportamento malicioso, pois parou antes das ações de otimização/ativação. Use apenas como evidência de comportamento observado, não como absolvição.
