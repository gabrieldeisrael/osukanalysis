# Análise técnica — OsukTune beta 1.02

## Objetivo

Examinar o executável `OsukTune-beta-1.02.exe` e as páginas associadas para determinar suas capacidades, sua origem e a coerência entre a divulgação e o código.

## Material

- Arquivo analisado: `OsukTune-beta-1.02.exe` (2.176.512 bytes)
- URL de distribuição: `https://osuk-tune.vercel.app/downloads/OsukTune-beta-1.02.exe`
- Páginas relacionadas: `osuk-tune.vercel.app` e `osuk-tune.ochrenook.chatgpt.site`

## Metodologia

Análise estática com `file`, `exiftool`, `osslsigncode`, `pefile`, `dnfile` e `strings`. Análise dinâmica limitada com Wine 10.0 em prefix isolado, .NET Framework 4.8, `WINEDEBUG=err+all`. Capturas das páginas com navegador e requisições HTTP diretas.

## Achados

### 1. Integridade da amostra

O arquivo recebido e o arquivo servido pelo site possuem o mesmo SHA-256:

```
d0c90544ea148a3b9fd68b33e81304acadea2c644a298b68b5b0db4096339285
```

A amostra analisada corresponde, portanto, ao binário distribuído na página oficial.

### 2. Formato e identificação

- PE32, subsystem Windows GUI, máquina Intel i386
- Assembly .NET Framework / WinForms, IL-only
- `osslsigncode verify`: `No signature found`
- Nomes divergentes entre camadas:
  - arquivo: `OsukTune-beta-1.02.exe`
  - `OriginalFilename` / `InternalName`: `BetaInfo.exe`
  - módulo .NET interno: `OsukTune-1.21.exe`
- Version info: `FileVersion 1.2.0.1`, `ProductVersion beta 1.02`, `CompanyName OsukTune`, `LegalCopyright` vazio

A ausência de assinatura impede a verificação do publicador por meio de certificado. Não constitui, isoladamente, evidência de código malicioso.

### 3. Estrutura e dependências

Três seções: `.text`, `.rsrc`, `.reloc`. Única importação nativa: `mscoree.dll` (`_CorExeMain`), típica de executáveis .NET.

AssemblyRefs relevantes:

- `System.Windows.Forms`, `System.Drawing`, `System`
- `System.Management` (WMI)
- `System.ServiceProcess`
- `System.Net` / `System.Core`
- `OsukDisplay31` (referência interna sem versão)

### 4. Capacidades observadas no código

Strings e metadados indicam:

- **Hardware:** `Win32_Processor`, `Win32_VideoController`, `Win32_BIOS`, `Win32_BaseBoard`, `HKEY_LOCAL_MACHINE\HARDWARE\DESCRIPTION\System\CentralProcessor\0`
- **Registry:** `Software\Microsoft\Windows\CurrentVersion\GameBar`, `GameDVR`, `Themes\Personalize`, `Explorer\Advanced`, `AdvertisingInfo`, `StartupApproved\Run`, `Software\OsukTune\*`
- **Rede:** `HttpWebRequest`, `WebClient`, `Socket`, `System.Net.NetworkInformation`, medição e aplicação de DNS, `ipconfig /flushdns`
- **Atualizações:** `Microsoft.Update.Session`, `CreateUpdateSearcher`, `CreateUpdateDownloader`, `CreateUpdateInstaller`, `winget.exe`
- **Arquivos:** limpeza de `.tmp`, caches de navegadores e launchers, diretórios temporários, `pro.license`
- **Interface:** abertura de `ms-settings:*`, `devmgmt.msc`, `ncpa.cpl`, `msinfo32.exe`, links para site/Discord

As funções são compatíveis com a descrição de "otimização" do produto. A maior parte corresponde a ajustes e utilitários já presentes no sistema operacional.

### 5. URLs incorporadas

- `https://osuk-tune.vercel.app/`
- `https://osuk-tune.vercel.app/planos.html?lang=pt`
- `https://osuk-tune.vercel.app/checkout.html?lang=pt`
- `https://osuk-tune.vercel.app/conta.html?lang=pt`
- `https://osuk-tune.vercel.app/api/price`
- `https://osuk-tune.ochrenook.chatgpt.site/#planos`
- `https://discord.gg/sg2b7gfcVM`, `https://discord.gg/X3Ap3CNPxs`
- `https://cdn.cloudflare.steamstatic.com/steam/apps/`

### 6. Dados das páginas

`GET https://osuk-tune.vercel.app/api/price` retornou:

```json
{"price":3690,"offerEnds":null,"enabled":true}
```

A página de planos anuncia R$ 36,90 (desconto de 60% sobre R$ 92,25), pagamento único via Pix, ativação por código no aplicativo.

A página em `chatgpt.site` apresenta status diferente: "Aguardando lançamento", "Download indisponível", "Os planos e preços serão anunciados aqui". Também usa outro convite de Discord e descreve atendimento remoto via AnyDesk.

As duas páginas classificam explicitamente as comparações de desempenho como "Exemplo ilustrativo", "Valores de exemplo", "Simulação" ou "Interface conceitual".

A página de conta implementa login por e-mail/senha (`/api/login`, `/api/register`) e autenticação social via Google/Discord. A política de privacidade informa armazenamento de e-mail, nome, foto de perfil, método de login e histórico de pedidos. O executável contém a string "Licença online · indisponível nesta edição local".

### 7. Execução isolada

O binário foi executado em Wine com prefix dedicado. A interface iniciou e o programa consultou WMI para CPU, GPU, BIOS e serviços. O processo parou em uma limitação do componente `wbemprox` do Wine (`RtlpWaitForCriticalSection ... wait timed out`), antes das rotinas de otimização e ativação.

Durante essa janela não foram observadas conexões de rede ativas nem criação de chaves `Software\OsukTune` ou do arquivo `pro.license` no prefix. O resultado cobre apenas o trecho executado.

## Limitações

- Não foi possível executar as rotinas de otimização nem a validação de licença fora de um Windows real.
- Não houve acesso a contas, pagamentos ou sistemas internos do serviço.
- A identidade do registrante do domínio `chatgpt.site` não foi determinada.
- A análise não estabelece intenção maliciosa nem dano a terceiros.

## Conclusão técnica

O executável corresponde a um aplicativo .NET de painel de diagnóstico e ajustes do Windows. Suas capacidades confirmadas por strings e metadados incluem limpeza de arquivos, leitura de hardware, alteração de DNS, consulta de atualizações e modificação de configurações do sistema.

A divulgação associa o produto a ganhos de FPS que os próprios sites classificam como simulação. As páginas vinculadas apresentam status contraditório quanto ao lançamento e à disponibilidade de preços. O binário não possui assinatura digital e usa identificadores divergentes entre o arquivo distribuído, os metadados Win32 e o módulo .NET.

Não foram encontrados, no escopo analisado, indícios de keylogging, injeção de processos, persistência oculta ou exfiltração de dados. A execução em Wine não chegou às funções de otimização, portanto não permite concluir sobre o comportamento dessas funções em um Windows real.

## O aplicativo em execução

O executável foi aberto em uma VM Windows 10 isolada. A interface se apresenta como painel com pontuação de desempenho, perfil de pontuação e "ações rápidas" (liberar memória, limpeza, otimizar rede, diagnóstico do PC).

![Dashboard do aplicativo capturado na VM isolada](assets/osuk-dashboard.png)

Os menus do aplicativo agrupam ajustes que, na prática, alteram valores de registro e estados de serviços do Windows:

- **Telemetria e privacidade:** limitar telemetria ao obrigatório, desativar DiagTrack, histórico de atividades, coleta de digitação e escrita, reconhecimento de voz online, busca web no Iniciar, localização, pedidos de feedback, bloqueio de WPBT e confirmação antes de enviar amostras ao Defender.
- **Desempenho:** atraso de inicialização, atraso de menus, desativação de contadores de desempenho (marcada pelo próprio aplicativo como risco alto), menus clássicos sem transição, mover janelas pelo contorno e redução de transparência.
- **Serviços:** SysMain (Superfetch), Registro Remoto, Windows Search e WAP Push Routing.

Essas operações correspondem a funcionalidades nativas do Windows (Configurações, Gerenciador de Serviços, Editor do Registro). Alguns desligamentos podem piorar a experiência: sem o Windows Search a busca do Iniciar e do Explorer fica limitada, e desativar o SysMain em HD pode reduzir o ganho de carregamento de aplicativos.
