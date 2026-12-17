# Baixador: guia rápido da equipe

O Baixador baixa vídeo ou áudio de um link (YouTube, Instagram, TikTok e muitos outros) na maior qualidade possível.

## 1. Baixar o instalador

Abra **https://github.com/nicolasnovis/baixador-releases/releases/latest** e baixe o arquivo do seu computador:

| Computador | Arquivo |
|---|---|
| Windows | `Baixador_<versão>_x64-setup.exe` |
| Mac com chip Apple (M1, M2, M3, M4…) | `Baixador_<versão>_aarch64.dmg` |
| Mac com Intel | `Baixador_<versão>_x64.dmg` |

Não sabe qual é o seu Mac? Menu  → **Sobre Este Mac**. Se aparecer "Chip Apple M…", baixe o `aarch64`. Se aparecer "Processador Intel", baixe o `x64`.

## 2. Primeira abertura

O Baixador é uma ferramenta interna e não tem o certificado pago da Apple/Microsoft. Por isso o sistema pede uma confirmação **só na primeira vez**.

### Windows
1. Abra o `Baixador_..._x64-setup.exe`.
2. Se aparecer a tela azul "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo**.
3. A instalação termina sozinha. O Baixador fica no menu Iniciar.

### Mac
1. Abra o `.dmg` e arraste o **Baixador** para a pasta **Aplicativos**.
2. Na pasta Aplicativos, clique no Baixador com o **botão direito → Abrir**. Depois clique em **Abrir** de novo no aviso.
3. **macOS 15 (Sequoia) ou mais novo:** o aviso não tem o botão "Abrir". Faça assim:
   1. Clique em **OK**.
   2. Vá em **Ajustes do Sistema → Privacidade e Segurança**.
   3. Role até o fim, ache a linha sobre o "Baixador" e clique em **Abrir Mesmo Assim**.
   4. Confirme com a sua senha.
4. Ainda não abriu? Abra o Terminal e rode a linha abaixo. Depois abra o app normalmente.
   ```
   xattr -dr com.apple.quarantine /Applications/Baixador.app
   ```

Na primeira abertura, o app baixa um componente (cerca de 35 MB). Espere a barra "Preparando o Baixador" terminar.

## 3. Usar

1. Copie o link do vídeo. Ao abrir o Baixador, ele mostra **"Link copiado → Usar"**. Se não mostrar, cole no campo.
2. Confira a prévia: capa, título, duração e até que resolução o vídeo tem.
3. Escolha **Vídeo** (Máxima, 4K, 1440p, 1080p, 720p, 480p) ou **Só áudio** (MP3, M4A, WAV, FLAC, OPUS).
4. Quer só um pedaço? Ligue **Cortar um trecho** e preencha início e fim (ex.: `1:30` até `2:45`).
5. Clique em **Baixar** (ou aperte Enter).
   - Dá para colocar vários na fila; ele baixa até 2 de cada vez.
   - Cada um mostra %, velocidade e tempo que falta, e pode ser cancelado no **X**.
6. No fim, clique em **Mostrar na pasta**. Os arquivos ficam em `Downloads/Baixador`. Para trocar a pasta, use **Ajustes** (engrenagem) ou o link **Salvar em…**.

A aba **Histórico** guarda tudo o que foi baixado, com atalho para abrir o arquivo, mostrar na pasta ou copiar o link original.

## 4. Coisas boas de saber

- **Qualidade:** "Máxima" baixa no formato original, sem perder qualidade. Acima de 1080p o YouTube só entrega VP9/AV1. Se o seu editor não abrir o arquivo, baixe em 1080p.
- **Atualizações:** o app se atualiza sozinho. Quando sair versão nova, aparece **"Versão X disponível"** no topo: clique e ele reinicia já atualizado. O componente de download (yt-dlp) também se atualiza sozinho, uma vez por dia.
- **"O site bloqueou este acesso":** espere alguns minutos e tente de novo. Se continuar, troque de rede (por exemplo, o 4G do celular).
- **Site parou de baixar de repente:** **Ajustes → Componentes → Atualizar**.
- Baixe só vídeos que a gente tem direito de usar (do cliente ou com autorização).
