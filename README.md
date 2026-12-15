# Rolo Editor

Editor de vídeo que roda no navegador e pode ser **instalado como app** no computador (Windows, macOS, Linux) e no celular (Android e iPhone). Nada é enviado para servidores: os vídeos ficam no seu aparelho.

**Abrir o app:** https://viniciusvolip.github.io/rolo-editor/

## Recursos

**Versão desktop (tela a partir de 1100 px)**
- Layout de editor profissional: biblioteca de mídia à esquerda, prévia no centro, painel de propriedades à direita e linha do tempo com faixas nomeadas embaixo
- Biblioteca com abas Mídia, Áudio, Texto, Filtros e Transições; arraste da biblioteca para a faixa Principal, uma Camada ou a faixa de Áudio
- Painel de propriedades com abas (Básico, Velocidade, Filtros, Ajustes, Transição, Volume) para o item selecionado
- Agulha móvel: clique ou arraste na régua para navegar, e a linha do tempo acompanha a reprodução
- Faixas no padrão profissional (V1, V2…, T1, A1) com botões de travar, ocultar e silenciar
- Ferramentas Seleção (V), Lâmina (C) para cortar clicando no item e Mão (H) para navegar
- Tempo no formato 00:00:00:00 (30 quadros por segundo) e medidor de áudio estéreo
- Temas Escuro, Mais escuro e Claro
- Atalhos: Ctrl+B divide, Ctrl+D duplica, Delete exclui, Espaço reproduz

**Montagem**
- Linha do tempo com vários clipes de vídeo e foto, agulha central e zoom
- Cortar (alças no início e no fim), dividir, excluir trechos, duplicar e reordenar
- Congelar quadro (insere 2 s do quadro atual)
- Desfazer e refazer ilimitados
- Formatos 9:16, 16:9, 1:1 e 4:5

**Sobreposição (várias camadas)**
- Arraste um vídeo da faixa principal para uma camada de sobreposição (e de volta), como no MAGIX e no CapCut; a camada de destino acende em laranja
- Botão **Sobrepor**: importa vídeos e fotos direto em uma camada, como picture-in-picture
- Arraste clipes na faixa principal para mudar a ordem
- Camadas ilimitadas na linha do tempo; a de cima aparece na frente (arraste o item para cima ou para baixo para trocar de camada)
- Na prévia: arraste para mover, puxe o quadrado laranja do canto para redimensionar (ou roda do mouse)
- Tamanho, opacidade, rotação, cantos arredondados, borda, espelhar, tela cheia e esmaecer entrada/saída
- Modos de mistura: Normal, Clarear, Multiplicar, Sobrepor, Luz suave e Diferença
- Filtros, ajustes de cor, volume, dividir, cortar e duplicar também valem para as sobreposições

**Imagem**
- Velocidade de 0,25x a 4x (câmera lenta e acelerado, com o tom do áudio preservado)
- 9 filtros: Vívido, Cinema, Quente, Frio, Retrô, Desbotado, P&B e Noir
- Ajustes de brilho, contraste, saturação, temperatura e vinheta
- 7 transições: esmaecer, flash, zoom, deslizar, subir, desfoque e giro
- Enquadrar: zoom, girar 90°, espelhar, preencher ou mostrar inteiro
- Movimento de câmera (efeito Ken Burns): aproximar, afastar e panorâmica

**Texto**
- 5 estilos (Clássico, Impacto, Legenda, Destaque, Manuscrito), cores e tamanho
- 6 animações de entrada: surgir, esmaecer, subir, quicar, digitar e nenhuma
- Arraste o texto direto na prévia, com guia de centro

**Áudio**
- Trilha de música com forma de onda, volume, fade de entrada e de saída
- Narração gravada pelo microfone na posição da agulha
- Volume e mudo por clipe

**Exportação e projeto**
- Exporta em 720p ou 1080p, a 24, 30 ou 60 fps (MP4 no Chrome/Edge/Safari, WebM no Firefox)
- O projeto é salvo sozinho no aparelho e volta ao reabrir o app
- Funciona offline depois da primeira abertura

## Como instalar

| Aparelho | Como fazer |
|---|---|
| Computador (Chrome ou Edge) | Abra o link e clique em **Instalar** no topo do app, ou no ícone de instalar na barra de endereço |
| Android (Chrome) | Abra o link, toque em **Instalar** ou no menu ⋮ › **Instalar app** |
| iPhone/iPad (Safari) | Abra o link, toque em **Compartilhar** › **Adicionar à Tela de Início** |

## Atalhos no computador

| Tecla | Ação |
|---|---|
| Espaço | Reproduzir / pausar |
| S | Dividir na agulha |
| Delete | Excluir item selecionado |
| Ctrl+Z / Ctrl+Shift+Z | Desfazer / refazer |
| Roda do mouse | Avançar ou voltar na linha do tempo |
| Ctrl + roda | Zoom da linha do tempo |

Também dá para arrastar vídeos, fotos e músicas direto para a janela.

## Rodar localmente

O app é um site estático, sem etapa de build:

```bash
git clone https://github.com/ViniciusVolip/rolo-editor.git
cd rolo-editor
python3 -m http.server 8000   # ou: npx serve
```

Abra http://localhost:8000.

## Limitações conhecidas

- A exportação acontece em tempo real: um vídeo de 1 minuto leva 1 minuto para exportar, com a tela aberta.
- Filtros, ajustes e desfoque usam o `filter` do canvas. Funcionam no Chrome, Edge, Firefox e Safari 18 ou mais recente; em versões antigas do Safari o vídeo sai sem filtro.
- No iPhone o volume por clipe pode ser ignorado pelo sistema.
- Ainda não há: legendas automáticas, chroma key (fundo verde), keyframes e reverso.

## Estrutura

```
index.html            app completo (HTML, CSS e JavaScript)
manifest.webmanifest  dados do app instalável
sw.js                 service worker (cache offline)
icons/                ícones do app
```

## Licença

MIT
