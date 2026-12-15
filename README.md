<p align="center"><img src="docs/logo.png" width="96" alt="Selrach Video Maker"></p>

<h1 align="center">Selrach Video Maker</h1>

<p align="center">
App Windows que gera, em lote, vídeos verticais de produtos para afiliados e vendedores de marketplace.<br>
Você cola links ou importa uma planilha, e o app coleta as imagens, monta os vídeos 1080×1920 e entrega tudo pronto.
</p>

<p align="center">
<img src="docs/demo.gif" width="240" alt="Vídeo gerado pelo app">
</p>

> **Vitrine do projeto.** O app é um produto comercial, então o código-fonte não é público. Este repositório mostra o que ele faz e como foi construído. Para comprar uma licença: [Gumroad](https://charlessdev.gumroad.com/l/gabhzc).

---

## O que ele faz

- **3 fontes de produtos:** feed por URL, planilha (`.xlsx` / `.csv`) ou links colados, incluindo links curtos de compartilhamento.
- **Coleta automática de imagens:** busca a galeria oficial do produto por várias rotas e, se as chamadas HTTP forem bloqueadas, faz uma última tentativa com navegador automatizado (Playwright), capturando só os dados do item certo e ignorando banners e recomendações.
- **Filtros antes de renderizar:** comissão mínima, preço válido, políticas de produto e verificação visual local com modelos ONNX (OpenCV).
- **Renderização em lote:** vídeos verticais 1080×1920 a 30 fps com FFmpeg, aceleração NVENC quando há GPU NVIDIA (com fallback para libx264), zoom/pan e fundo desfocado. A foto principal do anúncio sempre abre o vídeo.
- **Entrega:** "Caixa do app" com player, título, preço, comissão e link, e envio automático para um grupo de WhatsApp em segundo plano.
- **Retomada segura:** cada rodada e cada vídeo ficam registrados em SQLite. Se o app fechar no meio, ele retoma só o que ficou pendente.
- **Licenciamento:** chave por PC via Gumroad ou servidor próprio com assinatura Ed25519 e lease offline.
- **Instalador:** PyInstaller + Inno Setup, com FFmpeg, modelos e runtime do WhatsApp empacotados. O comprador não instala Python nem nada manualmente.

<p align="center"><img src="docs/exemplos.jpg" alt="Exemplos de quadros de vídeos gerados"></p>

## Números

- Mais de **1.100 vídeos** gerados em uso real.
- ~**9.700 linhas** de Python no app, com **38 arquivos de teste** (pytest).
- Mais de **25 versões** lançadas, com changelog de cada uma.

## Arquitetura

```mermaid
flowchart LR
    A[Feed / Planilha / Links] --> B[Normalização<br>de produtos]
    B --> C[Filtros<br>comissão · política · visão]
    C --> D[Coleta de mídia<br>HTTP → Playwright]
    D --> E[Render FFmpeg<br>1080×1920 · NVENC]
    E --> F[(SQLite<br>rodadas e jobs)]
    F --> G[Caixa do app]
    F --> H[WhatsApp<br>WPPConnect]
```

| Camada | Responsabilidade |
|---|---|
| Interface | PySide6 (Qt), com navegação lateral e tarefas em segundo plano sem travar a tela |
| Fontes | Leitor de feed, importador de planilhas (pandas/openpyxl) e resolvedor de links curtos |
| Seleção | Fila de produtos com prioridade por comissão e controle de itens já usados |
| Mídia | Cliente HTTP (httpx) com várias rotas de API e fallback com Playwright |
| Segurança visual | Detecção local com modelos ONNX via OpenCV, sem enviar imagens para a nuvem |
| Render | Motor próprio sobre FFmpeg: cenas, transições, música, validação do arquivo final |
| Entrega | Bridge Node.js (WPPConnect) para WhatsApp e caixa local de vídeos |
| Licença | Gumroad License API ou servidor próprio em FastAPI com chaves Ed25519 |
| Build | PyInstaller (onedir), Inno Setup, assinatura Authenticode e pacote MSIX para a Microsoft Store |

## Stack

Python 3.11 · PySide6 · FFmpeg · Playwright · httpx · pandas · OpenCV (ONNX) · SQLite · Node.js (WPPConnect) · PyInstaller · Inno Setup · pytest

## Telas

_Em breve._

## Autor

Charles Oliveira: desenvolvedor Python com foco em automação, bots e apps desktop.
Disponível para projetos freelance de automação, bots de WhatsApp com IA e aplicativos sob medida.

---

<sub>Projeto independente. Não é afiliado, patrocinado nem desenvolvido pela Shopee ou por qualquer marketplace.</sub>
