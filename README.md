# AERIS — Monitoramento aéreo com Gaussian Splatting

**Matheus Della Rosa (RA 113209) · Guilherme Marolla Tesch (RA 113800)**  
Computação Gráfica e Visualização Científica · Eixo 1

Estação interativa de inspeção ambiental com drone, com terreno 3D, focos de incêndio, mapa de navegação, instrumentos, alertas e telemetria. Compara a composição **monolítica** e a **multicamada** sobre a mesma cena, com um experimento reproduzível.

## Executar

Requer **Python 3.12 ou superior**, um ambiente gráfico e suporte a **OpenGL 3.3 Core**. As dependências estão fixadas em `requirements.txt`.

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python main.py
```

### Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Use `python main.py --demo` para iniciar a demonstração no cenário de incêndio, com quatro camadas e a carga sintética desligada. Use `python main.py --comparar --preset C1` para abrir a comparação lado a lado com a primeira configuração experimental.

## Controles

Os botões do painel também podem ser usados com o mouse. **H** abre a ajuda dentro da aplicação.

Pressione **B** ou use o botão **Comparar** para ver os modos lado a lado. As prévias mostram o mesmo quadro na mesma resolução. Os tempos médios incluem a preparação na CPU e a conclusão na GPU. A ordem de renderização se alterna e os modos compartilham o cache da cena. A diferença exibida subtrai o tempo monolítico do tempo multicamada. Use **1–4** para aplicar os presets e **B** para voltar à missão.

Pressione **M** para trocar a estratégia e abrir a inspeção. No modo monolítico, os grupos são desenhados diretamente no destino. No multicamada, cada grupo é desenhado em um framebuffer intermediário (FBO) antes da composição final. A inspeção exibe as texturas intermediárias no modo multicamada. Use **F1–F4** para controlar a visibilidade das camadas e **Tab** para voltar à missão.

| Controle | Ação |
|---|---|
| Arrastar o terreno / rolar | Orbitar a câmera / aproximar e afastar |
| M / Tab | Trocar estratégia e inspecionar / alternar entre inspeção e missão |
| B | Comparar monolítica e multicamada lado a lado |
| Espaço | Pausar ou continuar, inclusive a animação da fumaça |
| N | Alternar cenário normal, tráfego ou incêndio |
| G / I | Alternar Gaussianas 3D e horizonte / mostrar ou ocultar instrumentos |
| 1, 2, 3, 4 | Ativar a carga e aplicar C1, C2, C3 ou C4 |
| S / ↑ / ↓ | Ativar carga sintética / aumentar ou diminuir 5.000 retângulos |
| C | Alternar 2 e 4 camadas físicas |
| F1–F4 | Mostrar ou ocultar cada camada física (F1–F2 com duas camadas) |
| T | Alternar 0%, 50% e 80% de retângulos transparentes |
| V / R | Alternar V-Sync / resolução solicitada 720p e 1080p |
| Home | Reiniciar simulação e câmera com a mesma semente |
| P | Salvar imagem PNG e estado JSON em `capturas/` |
| Esc | Fechar a ajuda, a comparação ou a inspeção. Na missão, sair |

A apresentação inicia com a carga sintética desligada para facilitar a exploração da missão. Cada preset experimental ativa a carga. O número exibido no painel de carga se refere a **retângulos adicionais**, separado das **6.000 Gaussianas 3D** do terreno, fogo e fumaça.

Para salvar uma captura PNG e os metadados JSON com a janela invisível, use `python main.py --oculto --frames 30 --captura capturas/exemplo.png`.

## O que foi implementado

- Projeção perspectiva de centros 3D e covariâncias anisotrópicas, com Jacobiana: `Σ₂ᴅ = J R Σ₃ᴅ Rᵀ Jᵀ`.
- Descarte pelos planos próximo e distante e pelos limites visíveis da elipse, com ordenação estável do fundo para a frente.
- Rasterização de Gaussianas por quads instanciados e avaliação exponencial no fragment shader.
- Cache da projeção e dos autovetores de componentes estáticos. Apenas a fumaça precisa de nova projeção durante a animação; câmera e resolução invalidam o cache.
- Composição com alpha pré-multiplicado em todos os passes, preservando transparência e ordem de textos e formas.
- Recursos GPU persistentes, buffers com crescimento automático, atlas com acentos e liberação explícita.
- Simulação e geração de geometria com sementes locais, sem perturbar o gerador aleatório global.
- Controles de teclado e mouse, métricas reais, histórico do tempo por frame e capturas com metadados.

As Gaussianas são geradas proceduralmente para estudar projeção, ordenação, rasterização e composição. O cenário de inspeção de incêndios adapta a organização por subsistemas de sistemas de visualização aeronáutica a uma estação terrestre com dados sintéticos.

## Benchmark reproduzível

```text
python benchmark.py
```

O comando equivalente é `python main.py --benchmark`. Por padrão, são feitas três repetições por configuração e estratégia, com 60 quadros de aquecimento descartados e 300 quadros medidos por repetição. O cenário é incêndio, com 6.000 Gaussianas, semente 42 e 50% de retângulos transparentes. A ordem das estratégias se alterna entre repetições e configurações.

| Configuração | Retângulos adicionais | Camadas físicas | Resolução exata |
|---|---:|---:|---|
| C1 | 1.000 | 2 | 1280 × 720 |
| C2 | 10.000 | 2 | 1280 × 720 |
| C3 | 50.000 | 4 | 1280 × 720 |
| C4 | 100.000 | 4 | 1920 × 1080 |

Em duas camadas, terreno e navegação formam um grupo, e instrumentos e alertas formam o outro. As duas estratégias recebem a mesma sequência de estados da missão e desenham os grupos na mesma ordem.

Este comando faz uma coleta curta com C1.

```text
python benchmark.py --warmup 5 --frames 20 --repeticoes 1 --configs C1
```

Para repetir o protocolo do artigo, execute os três blocos na ordem abaixo. O artigo mediu 180 quadros por repetição, totalizando 12.960 quadros nas três proporções de transparência.

```text
python benchmark.py --frames 180 --transparencia 0.5
python benchmark.py --frames 180 --transparencia 0
python benchmark.py --frames 180 --transparencia 0.8
```

Cada execução grava os seguintes arquivos em uma pasta exclusiva dentro de `resultados/`.

- `resultados_benchmark.csv` registra uma linha por repetição.
- `resumo_agregado.csv` e `resumo.json` reúnem as estatísticas agregadas.
- `amostras_frames.csv` registra os tempos por configuração, estratégia, repetição e quadro.
- `amostras_recursos.csv` registra as amostras de CPU e memória RSS.
- `metadados.json` descreve o ambiente, os parâmetros e a ordem das execuções.
- `relatorio_experimental.md` resume os valores medidos.
- `graficos/` contém os comparativos de FPS, latência, distribuição e recursos.
- `capturas/` contém imagens dos dois modos para cada configuração.

O benchmark mede a preparação na CPU, a submissão dos comandos e a espera pela conclusão na GPU (`ctx.finish()`). Os dois modos usam framebuffers RGBA8 fora da tela com a resolução exata do preset. A simulação é pré-calculada com passo de 1/60 s, e a captura e a apresentação na janela ficam fora da medição. O FPS equivalente do benchmark é `1000 / tempo médio em ms`. O FPS da interface inclui a apresentação e pode ser limitado pelo V-Sync.

## Estrutura do projeto

| Arquivo | Responsabilidade |
|---|---|
| `simulador.py` | Dados determinísticos, cenários, tempo e alertas |
| `visual/gaussianas.py` | Cena procedural, projeção 3D, cache, ordenação e rasterização |
| `visual/representacao.py` | Painéis, instrumentos, navegação e carga de retângulos |
| `visual/renderizador.py` | Lotes de primitivas, shaders e atlas de fontes |
| `visual/compositor.py` | Texturas RGBA8 e composição ordenada de FBOs |
| `visual/pipeline.py` | Caminho comum das duas estratégias |
| `configuracoes.py` | Matriz única compartilhada por aplicação e experimentos |
| `main.py` | Janela, controles, telemetria e capturas |
| `benchmark.py` | Coleta, estatística, exportação e gráficos |

## Artigo e resultados

Na coleta com 50% de retângulos transparentes, a estratégia multicamada aumentou o tempo médio por quadro entre **8,02% e 16,16%** na Radeon Vega 8. Em C4, a taxa equivalente caiu de **34,88 para 30,02 FPS**. [Composição Gráfica Multicamadas em Sistemas de Visualização Aeronáutica (PDF)](Trabalho_Computacao_grafica%20%281%29.pdf)
