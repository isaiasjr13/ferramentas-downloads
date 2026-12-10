# Ferramentas de modelagem geológica: downloads

Este repositório reúne os instaladores para Windows de duas ferramentas desenvolvidas por Isaías Jr. Aqui ficam só os instaladores: o código-fonte não faz parte do repositório.

## Ferramentas

**Seções 2D (secoes-2d).** Gera seções geológicas 2D em DXF, no padrão de prancha do Civil 3D, a partir de três entradas: os traçados das seções, as malhas 3D do modelo geológico (sólidos ou superfícies de contato do Leapfrog, do Micromine e de outros programas) e a topografia. O DXF já sai com o grid, as estacas, as cotas, o título e as camadas em layers separados.

**Corretor de malhas.** Corrige e compatibiliza as malhas 3D do modelo geológico para os programas de cálculo (Slide3, RS3, FLAC3D, Plaxis 3D, FEFLOW e outros). Versão atual: [0.2.0](../../releases/tag/corretor-de-malhas-v0.2.0). Ela exporta também um DXF com as áreas que voltam ao modelador, para abrir no Leapfrog ou no Micromine e corrigir direto na malha.

## Como baixar e instalar

1. Abra a página [Releases](../../releases) e escolha a versão mais recente da ferramenta.
2. Em "Assets", clique no arquivo `.exe` para baixar.
3. Dê dois cliques no arquivo e siga o instalador.

O Windows pode mostrar o aviso "O Windows protegeu o computador", porque o instalador não tem assinatura digital. Para seguir, clique em "Mais informações" e depois em "Executar assim mesmo".

Ao abrir, o programa roda no navegador, no endereço `127.0.0.1`. O endereço é só do próprio computador, e nenhum arquivo sai dele.

## Recomendações de uso

- Para malhas do Micromine, use OMF ou DXF. O OBJ do Micromine arredonda as coordenadas e pode deslocar os vértices em até 0,5 m.
- Confira sempre o relatório de avisos gerado junto com o DXF.

Dúvidas e sugestões: fale com Isaías Jr.
