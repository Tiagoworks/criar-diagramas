# Diagramas editoriais em HTML e SVG

**Quando usar:** fluxogramas, pipelines, arquiteturas em camadas/C4, sequências, timelines, matrizes 2x2 e mapas conceituais em HTML+SVG plano.

## Seleção rápida de arquétipo

Escolha o arquétipo que corresponde à estrutura lógica do conteúdo antes de definir cores ou coordenadas:

- **Fluxo ou pipeline:** 3 a 7 estágios horizontais (esquerda para direita) com conectores `marker-end`, ramificações explícitas para caminhos alternativos e destaque visual para o estado inicial e o resultado final.
- **Arquitetura em camadas:** empilhamento vertical (cima para baixo) seguindo o trajeto real de requisição (Cliente -> Gateway/API -> Serviços -> Armazenamento), com retângulos de borda tracejada sutil para agrupar subsistemas.
- **Arquitetura C4 (Níveis 1 a 3):**
  - **Nível 1 (Contexto):** atores humanos e sistemas externos fora de uma fronteira de sistema tracejada, ligados ao sistema central por setas com verbo de ação.
  - **Nível 2 (Contêiner):** aplicativos, APIs, filas e bancos dentro da fronteira tracejada, cada caixa com nome, tecnologia (`[Node.js]`, `[PostgreSQL]`) e responsabilidade curta; setas informam o protocolo (`HTTPS/JSON`, `AMQP`).
  - **Nível 3 (Componente):** módulos internos de um único contêiner com contratos claros entre si. Pare no Nível 3; evite diagramas UML de classe (Nível 4) em diagramas editoriais.
- **Sequência ou protocolo:** colunas de atores no topo, linhas verticais tracejadas de ciclo de vida (lifelines) e setas horizontais numeradas na ordem cronológica. Diferencie chamadas síncronas (linha contínua) de retornos ou eventos assíncronos (linha tracejada).
- **Matriz 2x2 (comparação e trade-off):** dois eixos ortogonais com rótulos claros nos extremos (por exemplo, "Baixo esforço" vs. "Alto esforço") e no máximo 4 a 8 itens posicionados com margem segura das linhas centrais.
- **Timeline ou roadmap:** eixo principal horizontal ou vertical com marcos espaçados de forma legível, datas em tipografia tabular e descrições curtas alternadas acima e abaixo da linha para evitar colisões.
- **Ciclo fechado:** 3 a 6 etapas distribuídas em ângulos regulares ao redor de um centro comum, com setas curvas no sentido horário.

## Grade, proporção e tipografia

- **Grade de 8px:** alinhe posições (`x`, `y`), larguras, alturas e raios de borda a múltiplos de `8px` (`16`, `24`, `32`, `40`, `48`, `160`, `240`). Isso mantém simetria e nitidez em telas padrão e HiDPI.
- **Heurística de largura mínima de nó:** calcule a largura mínima de cada caixa antes de posicionar conectores com `largura_min = max_chars * font_size * 0.62 + 32` (arredondada para o próximo múltiplo de `8px`), onde `max_chars` é o comprimento da maior linha de texto no nó.
- **Respiro mínimo:** deixe pelo menos `24px` entre nós adjacentes e `32px` de margem interna entre o elemento mais externo e as bordas do `viewBox`.
- **Alinhamento vertical confiável:** use `dominant-baseline="central"` junto com `text-anchor="middle"` para centralizar rótulos dentro de retângulos sem desvio entre navegadores.
- **Três níveis tipográficos no máximo:**
  1. Título do diagrama ou grupo (`16px` a `18px`, semibold).
  2. Título do nó (`13px` a `14px`, medium/semibold, 2 a 5 palavras).
  3. Subtítulo de apoio ou rótulo de seta (`11px` a `12px`, regular, cor secundária).
- **Quebra explícita de linhas:** não dependa de quebra automática em `<text>` SVG; quebre linhas explicitamente com `<tspan x="..." dy="1.35em">` e mantenha folga horizontal mínima de `16px` de cada lado.

## Paleta segura para daltonismo (Okabe-Ito) e dupla codificação

Nunca transmita categoria ou estado apenas por cor. Combine sempre a cor com um segundo canal visual: `stroke-dasharray` (contínuo, tracejado, pontilhado), `<pattern>` de hachura ou rótulo textual explícito.

| Cor | Hex | Uso sugerido |
| :--- | :--- | :--- |
| Preto | `#000000` | Texto principal e contornos neutros |
| Laranja | `#E69F00` | Alerta moderado ou fila assíncrona |
| Azul claro | `#56B4E9` | Camada de entrada ou cliente externo |
| Verde azulado | `#009E73` | Fluxo saudável, sucesso ou persistência |
| Amarelo | `#F0E442` | Destaque de atenção (usar com texto escuro) |
| Azul escuro | `#0072B2` | Fluxo principal ou serviço central |
| Vermelho alaranjado | `#D55E00` | Erro, falha crítica ou bloqueio |
| Rosa púrpura | `#CC79A7` | Observabilidade, auditoria ou evento secundário |

## Anti-colisão, conectores e roteamento ortogonal

- **Marcadores reutilizáveis:** declare pontas de seta uma única vez em `<defs><marker id="arrow" markerUnits="userSpaceOnUse" refX="10" refY="5" markerWidth="10" markerHeight="10" orient="auto-start-reverse">` com `<path d="M 0 1 L 10 5 L 0 9 z" fill="context-stroke" />`. O atributo `markerUnits="userSpaceOnUse"` evita que a seta infle quando a espessura do traço muda, e `fill="context-stroke"` herda automaticamente a cor do conector.
- **Distribuição de portas nas faces:** quando um nó recebe ou envia múltiplos conectores pela mesma face, distribua os pontos de ancoragem em frações regulares da aresta (por exemplo, `1/3` e `2/3`) em vez de empilhar todas as setas no centro.
- **Canais ortogonais e checagem de bounding box:** prefira linhas ortogonais com cantos arredondados (`Q` ou `A`) em arquiteturas e fluxos técnicos, mantendo folga mínima de `>= 16px` entre canais paralelos e entre o canal e qualquer caixa. Antes de traçar cada conector, verifique se nenhum segmento intersecta a bounding box de nós intermediários ou rótulos.
- **Zero cruzamento sobre texto:** nunca passe uma linha por cima de um rótulo. Se duas linhas precisarem se cruzar, reordene nós primeiro; se o cruzamento for inevitável, interrompa ligeiramente a linha de fundo com contorno na cor do fundo (`paint-order` ou máscara simples).
- **Rótulos em setas:** coloque um retângulo opaco na cor do fundo (`fill="var(--diag-bg, #ffffff)"`) atrás do texto da aresta para manter leitura limpa sobre o traço.

## Higiene técnica, tema escuro e acessibilidade em SVG

- Defina sempre `viewBox="0 0 LARGURA ALTURA"` e `width="100%"` (com `max-width` no container HTML) para responsividade sem distorção.
- Inclua `role="img"`, `aria-labelledby="diag-title diag-desc"`, `<title id="diag-title">` e `<desc id="diag-desc">` resumindo a relação principal mostrada no diagrama.
- **Fundo responsivo a tema escuro:** adicione um retângulo de fundo `<rect width="100%" height="100%" fill="var(--diag-bg, #ffffff)" rx="12" />` como primeiro elemento visual do SVG e controle todas as cores por variáveis CSS (`--diag-bg`, `--diag-node-bg`, `--diag-node-border`, `--diag-text`, `--diag-muted`, `--diag-stroke`) com bloco `@media (prefers-color-scheme: dark)`.
- Garanta contraste mínimo de `4.5:1` para textos dentro dos nós e `3:1` para bordas estruturais e setas nos temas claro e escuro.

## Exportação nítida SVG para PNG e PDF (`@2x` e `@3x`)

Para evitar texto desfocado ou quebra de fonte fora do navegador:

- **Fontes previsíveis:** embuta a fonte via `@font-face` local (ou base64 WOFF2) no `<style>` do SVG ou restrinja a pilha a fontes de sistema disponíveis no ambiente de renderização (`DejaVu Sans`, `Liberation Sans`, `system-ui`).
- **Via `resvg` (rápido e fiel para PNG):**

```bash
resvg --zoom 2 diagrama.svg diagrama@2x.png
resvg --zoom 3 diagrama.svg diagrama@3x.png
```

- **Via Playwright (quando usar variáveis CSS, `@media` ou saída PDF):** abra o HTML/SVG em página headless com `deviceScaleFactor: 2` (ou `3` para impressão), aguarde `document.fonts.ready` e capture com `locator("svg").screenshot({ path: "diagrama@2x.png" })` ou `page.pdf({ printBackground: true })`.

## Esqueleto base reutilizável

```html
<svg viewBox="0 0 800 320" width="100%" role="img" aria-labelledby="diag-title diag-desc" xmlns="http://www.w3.org/2000/svg">
  <title id="diag-title">Fluxo de processamento de eventos</title>
  <desc id="diag-desc">Três etapas em sequência: Ingestão, Validação e Persistência.</desc>
  <style>
    svg {
      --diag-bg: #ffffff;
      --diag-node-bg: #f8fafc;
      --diag-node-border: #64748b;
      --diag-text: #0f172a;
      --diag-muted: #475569;
      --diag-stroke: #475569;
    }
    @media (prefers-color-scheme: dark) {
      svg {
        --diag-bg: #0f172a;
        --diag-node-bg: #1e293b;
        --diag-node-border: #94a3b8;
        --diag-text: #f8fafc;
        --diag-muted: #cbd5e1;
        --diag-stroke: #94a3b8;
      }
    }
  </style>
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="10" refY="5" markerWidth="10" markerHeight="10" markerUnits="userSpaceOnUse" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="context-stroke" />
    </marker>
  </defs>

  <rect width="100%" height="100%" fill="var(--diag-bg, #ffffff)" rx="12" />

  <g fill="var(--diag-node-bg)" stroke="var(--diag-node-border)" stroke-width="1.5">
    <rect x="40" y="112" width="192" height="96" rx="12" />
    <rect x="304" y="112" width="192" height="96" rx="12" />
    <rect x="568" y="112" width="192" height="96" rx="12" />
  </g>

  <g fill="none" stroke="var(--diag-stroke)" stroke-width="2" marker-end="url(#arrow)">
    <path d="M 232 160 L 304 160" />
    <path d="M 496 160 L 568 160" />
  </g>

  <g font-family="system-ui, -apple-system, sans-serif" text-anchor="middle" dominant-baseline="central">
    <text x="136" y="148" font-size="14" font-weight="600" fill="var(--diag-text)">Ingestão</text>
    <text x="136" y="172" font-size="12" fill="var(--diag-muted)">Webhook HTTP</text>

    <text x="400" y="148" font-size="14" font-weight="600" fill="var(--diag-text)">Validação</text>
    <text x="400" y="172" font-size="12" fill="var(--diag-muted)">Esquema e assinatura</text>

    <text x="664" y="148" font-size="14" font-weight="600" fill="var(--diag-text)">Persistência</text>
    <text x="664" y="172" font-size="12" fill="var(--diag-muted)">Banco relacional</text>
  </g>
</svg>
```

## Checklist pré-entrega

Antes de entregar, confirme e corrija se faltar:

1. Alinhe o arquétipo escolhido (incluindo C4 Níveis 1 a 3 quando aplicável) à relação real entre os elementos.
2. Garanta largura de cada nó >= `max_chars * font_size * 0.62 + 32`, espaçamento mínimo de `24px` e margem interna de `32px` dentro do `viewBox`.
3. Configure marcadores com `markerUnits="userSpaceOnUse"`, `refX="10"` e `fill="context-stroke"`, e centralize textos com `dominant-baseline="central"`.
4. Distribua portas nas faces, mantenha folga `>= 16px` nos canais ortogonais e elimine qualquer cruzamento de conector sobre bounding boxes de nós ou textos.
5. Aplique paleta segura (Okabe-Ito) com dupla codificação e contraste `>= 4.5:1` nos temas claro e escuro.
6. Declare `viewBox`, `role="img"`, `<title>`, `<desc>` e fontes previsíveis para exportação `@2x`/`@3x`.
