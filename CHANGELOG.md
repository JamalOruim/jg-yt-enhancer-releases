# Histórico de versões

## v6.12 — JG nos Shorts (2026-12-16)

**Novo**
- Botão JG nos Shorts, no topo da barra lateral (acima do Gostei)
- Deslikes nos Shorts, logo abaixo do Gostei

**Alterado**
- Nome do canal correto no painel ao assistir Shorts

## v6.11 — Verificar atualização a qualquer hora (2026-12-16)

**Novo**
- Link "Verificar de novo" em Ajustes › Atualizações, sempre visível

**Corrigido**
- Com uma atualização já encontrada, não dava para procurar de novo e a extensão oferecia uma versão antiga (ex.: 6.9 quando a 6.10 já tinha saído)
- "Ver atualização" e "Atualizar agora" consultam a versão mais nova antes de instalar

## v6.10 — Log do bloqueador de anúncios (2026-12-16)

**Novo**
- Nova seção "Anúncios bloqueados" na aba Player: mostra o que foi removido em cada vídeo (anúncio antes, no meio ou no fim, banners, anúncios sobre o player)
- Contagem da aba inteira, incluindo anúncios tirados da busca, da página inicial e dos Shorts
- Aviso quando o bloqueador ainda não está ativo na aba (precisa recarregar a página)
- Anúncios que escapam do bloqueio aparecem em laranja no log

**Alterado**
- O aviso agora diz quantos anúncios foram bloqueados no vídeo

## v6.9 — Bloqueio de anúncios de verdade (2026-12-16)

**Novo**
- Bloqueador de anúncios: os anúncios são removidos antes de o vídeo carregar, em vez de serem pulados
- Também some com anúncios da busca, das sugestões ao lado do vídeo, da página inicial e dos Shorts
- Aviso "Anúncios bloqueados" quando um vídeo vinha com anúncio

**Alterado**
- "Pular anúncios" virou "Bloquear anúncios"; se algum anúncio escapar, ele ainda é pulado e acelerado sem som

## v6.8 — Correção na atualização manual (2026-12-14)

**Corrigido**
- "Atualizar manualmente" mostrava a palavra "null" no topo das instruções

## v6.7 — Host nativo mais confiável (2026-12-14)

**Novo**
- Aba Baixar: botão para desinstalar o host nativo direto pelo painel

**Alterado**
- O instalar_host.bat registra o host com o caminho exato do Python (não depende mais do PATH)
- Quando o host está registrado mas não abre, o painel explica o motivo e como resolver

**Corrigido**
- "Error when communicating with the native messaging host" em PCs onde o "python" do PATH é o atalho da Microsoft Store

## v6.6 — Solucionador JS sem complicação (2026-11-23)

**Novo**
- O instalar_host.bat instala o deno sozinho quando o PC não tem Node.js nem deno
- Se o pip falhar, o deno é baixado direto do site oficial e a integridade é conferida

**Alterado**
- "Instalar agora" mostra o andamento e avisa quando o solucionador JS ficou pronto
- O host encontra o Node.js e o deno mesmo quando foram instalados com o navegador aberto

**Corrigido**
- "Falta o solucionador JS" continuava aparecendo depois de instalar o deno pelo botão em alguns PCs

## v6.5 — Nightcore, Slowed + Reverb e estabilidade (2026-11-23)

**Novo**
- Áudio → Efeito de velocidade: Nightcore (mais rápido e agudo) e Slowed + Reverb (mais lento, grave e com ambiência)
- Ajuste de velocidade e de reverb em cada efeito, mostrando quantos semitons o tom mudou
- Atalho Shift+V alterna Normal → Nightcore → Slowed + Reverb
- Mini HUD mostra quando um efeito de velocidade está ligado

**Alterado**
- O efeito continua ligado ao ir para o próximo vídeo e depois de recarregar a página
- Trocar a velocidade pelo menu do YouTube, pelo painel ou pelo Turbo desliga o efeito, sem brigar com a sua escolha
- Ao desligar o efeito, a velocidade volta ao que estava antes

**Removido**
- Nightcore como preset de EQ (virou um efeito próprio, que não é desligado pelo EQ automático)

**Corrigido**
- Nightcore deixava de funcionar ao passar para o próximo vídeo e precisava ser reaplicado
- A extensão podia sumir do navegador: o host agora limpa da pasta arquivos com "_" no nome, que o navegador recusa

## v6.4 — Correções de deslikes, letras e atualização (2026-11-20)

**Alterado**
- Deslikes e busca de letras agora passam pelo processo interno da extensão, sem depender da página do YouTube
- "Atualizar agora" avisa com clareza quando o host nativo está registrado em outra pasta e diz o que fazer

**Corrigido**
- Erro "Unsafe attempt to load URL" ao buscar os deslikes
- Busca de letras podendo ser bloqueada pelo YouTube

## v6.3 — SponsorBlock e biblioteca de letras (2026-11-20)

**Novo**
- SponsorBlock: pula sozinho patrocínios, autopromoção e pedidos de like/inscrição marcados pela comunidade
- Ao pular um trecho aparece um aviso — clique nele para voltar
- Trechos do SponsorBlock aparecem coloridos na barra de progresso
- Aba Player mostra os trechos do vídeo e quanto tempo você economizou
- Ajustes → SponsorBlock: escolha o que pular (intro, encerramento, enrolação e mais)
- Busca e contador na biblioteca de letras
- Botão para limpar a biblioteca de letras (pede confirmação)

**Corrigido**
- Biblioteca de letras com muitas músicas deixava os botões minúsculos e ilegíveis
- O mesmo problema nas listas de momentos e de downloads
- Avisos que reapareciam rápido podiam sumir antes da hora

## v6.2 — Atualizações automáticas (2026-11-20)

**Novo**
- Aviso de nova versão no painel e no botão JG, com a lista do que mudou
- Botão "Atualizar agora": o host baixa a versão nova, confere a integridade e a extensão recarrega sozinha
- Histórico de versões em Ajustes → Atualizações
- Tela de novidades depois de cada atualização
- O instalar_host.bat baixa o FFmpeg automaticamente se ele não estiver na pasta

**Alterado**
- O ID da extensão agora é fixo: o host nativo continua funcionando mesmo se a pasta mudar de lugar
- O instalar_host.bat não pede mais o ID da extensão

**Removido**
- Pergunta do ID da extensão no instalador

## v6.1 — Playlists e erro 403 (2026-11-19)

**Novo**
- Pergunta "Só este vídeo" ou "Playlist inteira" ao baixar um vídeo aberto numa playlist ou Mix
- Downloads de playlist em subpasta, com arquivos numerados e progresso por item
- Ajustes → Vídeo em playlist (Perguntar / Só o vídeo / Playlist toda)
- Aviso "Falta o solucionador JS" com botão para instalar

**Alterado**
- "Atualizar yt-dlp" agora instala o yt-dlp com o solucionador do desafio JavaScript do YouTube
- Nomes de arquivo se ajustam ao limite de caminho do Windows

**Corrigido**
- Downloads falhando com "HTTP Error 403: Forbidden"
- Download de playlist em MP3 falhava ao salvar a capa da própria playlist

## v6.0 — Painel novo (2026-11-18)

**Novo**
- Painel redesenhado com 7 cores de destaque, arrastável e funcionando em tela cheia
- EQ gráfico interativo com espectro ao vivo e limiter
- Fila de downloads com cancelar, tentar de novo, resolução até 4K, bitrate e trecho A–B
- Letras sincronizadas com overlay karaokê, ajuste de sincronia e biblioteca
- Loop A–B e momentos marcados na barra de progresso
- Backup e restauração das configurações

**Alterado**
- Filtros de vídeo com presets, matiz e inverter
- Contador de deslikes com barra de aprovação

**Removido**
- Botões de texto antigos do painel (substituídos por ícones)

**Corrigido**
- Vídeo ficava mudo depois de pular anúncios
- Títulos e nomes com caracteres especiais quebravam a interface
- Formato OGG sempre falhava
- Status "Online" aparecia mesmo com o host desligado
