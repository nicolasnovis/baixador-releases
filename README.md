# Baixador: versões

Este repositório guarda só as **versões publicadas** do Baixador (instaladores do app e binários do comando `baixador`).
O código fica num repositório privado.

## Comando `baixador` (CLI)

| Arquivo | Sistema |
|---|---|
| `baixador-macos-arm64.tar.gz` | Mac com Apple Silicon |
| `baixador-macos-x64.tar.gz` | Mac com Intel |
| `baixador-windows-x64.zip` | Windows |
| `baixador-linux-arm64.tar.gz` | Linux ARM64 (binário estático) |

Link fixo da última versão: `https://github.com/nicolasnovis/baixador-releases/releases/latest/download/<arquivo>`.

Confira sempre com o `SHA256SUMS` da mesma versão.

## App de desktop (equipe)

**Como instalar e abrir na primeira vez: [GUIA.md](GUIA.md).**

| Arquivo | Computador |
|---|---|
| `Baixador_<versão>_x64-setup.exe` | Windows |
| `Baixador_<versão>_aarch64.dmg` | Mac com chip Apple (M1, M2…) |
| `Baixador_<versão>_x64.dmg` | Mac com Intel |

`latest.json`, `*.app.tar.gz` e `*.sig` são usados pela atualização automática do app; não precisa baixar.

A release `ffmpeg-bins` guarda o ffmpeg que vai embutido no instalador (GPL; fonte em https://ffmpeg.org).
