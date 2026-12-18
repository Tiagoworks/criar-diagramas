---
name: diagramas-visuais-html-svg
description: "Skill Agent Diagramas Visuais HTML+SVG: desenha diagramas técnicos e ilustrações vetoriais em HTML+SVG (ou WebGL) para explicar arquiteturas, fluxogramas, sequências, linhas do tempo, matrizes, infográficos e vistas explodidas. Otimizada para economia de janela de contexto (carregamento progressivo). Não use para interfaces (criar-sites-e-web-apps), prompts de imagem IA nem vídeos MP4."
license: MIT
metadata:
  author: Tiagoworks
  url: https://github.com/Tiagoworks
  group: diagramas
  version: 2.0.0
  sources:
    - "cathrynlavery/diagram-design (Cathryn Lavery, MIT)"
    - "wheresryan22/anatomy (wheresryan22, MIT)"
  contextual_resources:
    - path: references/diagramas-editoriais-svg.md
      triggers: ["diagrama", "fluxograma", "mapa de fluxo", "arquitetura em svg", "diagrama de arquitetura", "desenho de arquitetura", "diagrama de sequência", "diagrama timeline", "matriz 2x2", "matriz comparativa", "mapa conceitual", "mapa visual", "setas e blocos", "setas e conectores", "infográfico técnico", "infográfico", "diagrama em svg", "diagrama svg", "diagrama de fluxo", "diagrama de sistema", "diagrama de camadas", "diagrama editorial", "mapa mental", "gráfico vetorial"]
    - path: references/ilustracoes-isometricas-e-vistas-explodidas.md
      triggers: ["ilustração isométrica", "isométrico", "desenho isométrico", "projeção isométrica", "vista explodida", "esquema explodido", "anatomia de sistema", "anatomia visual", "camadas 3d", "webgl esquemático", "ilustração 3d", "desenho técnico", "anatomia", "corte técnico"]
---

# Diagramas e ilustrações técnicas

Crie diagramas editoriais planos em HTML+SVG e ilustrações técnicas axonométricas (isométricas ou dimétricas 2:1) ou vistas explodidas em SVG/WebGL.

## Roteamento por modo visual

- **Diagrama editorial 2D (HTML+SVG):** use para fluxos, pipelines, arquiteturas em camadas ou C4, protocolos de sequência, timelines, matrizes 2x2 e mapas conceituais. Carregue `references/diagramas-editoriais-svg.md`.
- **Ilustração isométrica ou vista explodida (SVG/WebGL):** use para camadas empilhadas em profundidade, anatomia física de hardware, infraestrutura em planos espaciais ou componentes separados no eixo vertical. Carregue `references/ilustracoes-isometricas-e-vistas-explodidas.md`.

## Execução agêntica adaptativa

Antes de desenhar, avalie os 3 pontos de análise objetivos abaixo. **Regra de decisão:** se **1 ou mais** critérios forem verdadeiros, execute no **Modo em Etapas**; só use **Modo Direto** se **TODOS** forem falsos.

1. O diagrama tem mais de 6 nós ou 2 ou mais camadas/grupos distintos.
2. Exige vista isométrica/explodida, matriz comparativa, linha do tempo densa ou cena WebGL.
3. Há risco de sobreposição de rótulos ou cruzamento de setas/conectores sem pré-cálculo de coordenadas.

- **Modo Direto (1 passada):** todos os critérios acima falsos (até 6 nós, camada única, fluxo linear curto ou ajuste pontual de rótulo/cor). Gere direto e faça checagem enxuta de `viewBox`, contraste e acessibilidade.
- **Modo em Etapas (gates `PASS`/`CORRIGIR`):** 1 ou mais critérios verdadeiros. Divida em etapas dinâmicas (seleção do modo visual, cálculo prévio de coordenadas/oclusão, geração do SVG/HTML e inspeção visual renderizada) com gates binários (`PASS`/`CORRIGIR`). Se um gate reprovar (ex.: colisão de rótulos, corte de margem ou contraste insuficiente), aplique loop cirúrgico apenas no componente ou camada em `CORRIGIR` até fechar `PASS`.

## Fluxo de execução

1. **Escolha o modo visual:** defina entre diagrama editorial 2D ou ilustração axonométrica/explodida conforme a relação principal dos dados.
2. **Carregue a referência correspondente:** aplique apenas o guia do modo escolhido para evitar mistura de regras.
3. **Calcule dimensões e coordenadas antes de desenhar:** dimensione caixas, margens, portas de conectores, projeção única e ordem de oclusão antes de emitir o SVG ou cena WebGL.
4. **Valide visualmente e entregue:** renderize o SVG para PNG (`resvg` ou Playwright) e inspecione colisões, cortes e contraste antes de concluir. Se `resvg` ou Playwright não estiver disponível no ambiente, declare a limitação explicitamente na entrega em vez de presumir aprovação visual.

## Regras globais essenciais

- **Acessibilidade e responsividade:** todo SVG deve declarar `viewBox`, `width="100%"`, `role="img"`, `<title>` e `<desc>`, com contraste WCAG AA e suporte a tema claro e escuro via variáveis CSS.
- **Legibilidade sem ruído:** mantenha rótulos curtos (2 a 5 palavras por nó), nunca cruze linhas sobre textos e respeite dupla codificação (cor + traço ou rótulo) com paleta segura para daltonismo.
- **Formato de entrega:** entregue o arquivo SVG ou HTML+SVG autocontido (ou o caminho do arquivo gerado) acompanhado do resultado da validação visual ou da limitação de renderização do ambiente.
