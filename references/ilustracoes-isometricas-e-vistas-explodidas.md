# Ilustrações isométricas e vistas explodidas

**Quando usar:** camadas empilhadas em profundidade, anatomia técnica, projeções isométricas/dimétricas 2:1 ou vistas explodidas em SVG/WebGL.

## Projeção dimétrica 2:1 vs. isométrica clássica

Escolha **uma única projeção** para toda a cena e nunca misture os dois sistemas no mesmo desenho:

### Projeção dimétrica 2:1 em SVG (`±26,565°`, `atan(0.5)`)

Padrão preferido em SVG vetorial por gerar coordenadas inteiras limpas e diagonais nítidas em grade de pixels (`2px` na horizontal para cada `1px` na vertical):

```text
P(gx, gy, gz) = (
  ox + (gx - gy) * u,
  oy + (gx + gy) * (u / 2) - gz * u
)
```

### Projeção isométrica clássica (`±30°`)

Padrão de engenharia CAD e cenas 3D ortográficas, com os três eixos igualmente encurtados (`cos 30° ≈ 0,866025`, `sin 30° = 0,5`):

```text
P(gx, gy, gz) = (
  ox + (gx - gy) * u * 0.866025,
  oy + (gx + gy) * (u * 0.5) - gz * u
)
```

- **Eixo X lógico (`gx`):** avança para baixo e para a direita (`+26,565°` na dimétrica 2:1 ou `+30°` na isométrica clássica).
- **Eixo Y lógico (`gy`):** avança para baixo e para a esquerda (`-26,565°` na dimétrica 2:1 ou `-30°` na isométrica clássica).
- **Eixo Z lógico (`gz`):** sobe verticalmente (`90°`), usado para altura de blocos e separação de camadas em vistas explodidas.

## Fórmula de vértices para prisma de três faces

Para qualquer bloco alinhado aos eixos com origem `(x, y, z)` e dimensões `(w, d, h)` ao longo de `(gx, gy, gz)`, calcule os três polígonos visíveis diretamente a partir de `P(gx, gy, gz)`:

- **Face superior (topo, em `z + h`):**
  `[P(x, y, z + h), P(x + w, y, z + h), P(x + w, y + d, z + h), P(x, y + d, z + h)]`
- **Face lateral esquerda (em `y + d`, voltada para `+Y`):**
  `[P(x, y + d, z + h), P(x + w, y + d, z + h), P(x + w, y + d, z), P(x, y + d, z)]`
- **Face lateral direita (em `x + w`, voltada para `+X`):**
  `[P(x + w, y, z + h), P(x + w, y + d, z + h), P(x + w, y + d, z), P(x + w, y, z)]`

## Sistema tonal de três faces

Cada volume prismático expõe até três faces visíveis simultaneamente. Construa profundidade com três valores fixos da mesma família cromática, sem depender de sombras borradas:

- **Face superior (topo):** mais clara (referência: `+10%` a `+14%` de luminosidade sobre a cor base).
- **Face lateral esquerda:** tom intermediário (cor base).
- **Face lateral direita:** mais escura (referência: `-12%` a `-16%` de luminosidade sobre a cor base).
- **Junção sem frestas:** aplique `stroke-linejoin="round"` e um contorno fino (`0.75px` a `1px`) na mesma cor da face ou em tom ligeiramente mais escuro para eliminar frestas subpixel entre polígonos adjacentes.

## Ordenação de oclusão e vistas explodidas

Em SVG não existe z-buffer nativo; a sobreposição depende estritamente da ordem dos elementos no DOM:

1. **Cubos uniformes na grade:** quando todos os blocos têm a mesma base (`w = d = 1`), ordene os grupos `<g>` por `(gx + gy)` crescente (do fundo para a frente) e `gz` crescente (de baixo para cima).
2. **Ordenação topológica para bases (footprints) variadas:** quando a cena mistura blocos largos, compridos e altos com `(w, d, h)` distintos, a chave simples `gx + gy` falha. Monte um grafo dirigido de oclusão entre pares de blocos cujas caixas projetadas se sobrepõem na tela e crie uma aresta `A -> B` ("desenhe `A` antes de `B`") se qualquer uma das condições abaixo valer:
   - `A.x + A.w <= B.x` (`A` termina atrás de `B` no eixo X);
   - `A.y + A.d <= B.y` (`A` termina atrás de `B` no eixo Y);
   - `A.z + A.h <= B.z` (`A` termina abaixo de `B` no eixo Z).
   Execute ordenação topológica (algoritmo de Kahn) sobre esse grafo para obter a ordem exata dos `<g>`. Evite blocos que se interpenetram ou formam ciclos (divida peças em L em dois prismas disjuntos).
3. **Separação em vista explodida:** desloque camadas empilhadas somando um espaçamento vertical constante em `gz` (por exemplo, `dz = 1.4` a `2.0` unidades) para revelar componentes internos sem perder o alinhamento.
4. **Linhas guia de montagem:** conecte os cantos correspondentes de camadas explodidas com linhas verticais tracejadas finas (`stroke-dasharray="4 4"`, opacidade `0.35` a `0.5`).

## Câmera isométrica em WebGL

Mantenha SVG puro para cenas com até 8 módulos principais e geometria ortogonal limpa. Migre para WebGL quando precisar de rotação interativa, iluminação dinâmica ou dezenas de peças curvas.

Em WebGL (por exemplo, Three.js), configure uma `OrthographicCamera` posicionada em `(d, d, d)` apontando para a origem:

```js
const d = 10;
const aspect = width / height;
const frustum = 6;
const camera = new THREE.OrthographicCamera(
  -frustum * aspect,
  frustum * aspect,
  frustum,
  -frustum,
  0.1,
  1000
);
camera.position.set(d, d, d); // Elevação isométrica exata de 35,264° (atan(1 / sqrt(2))) e azimute de 45°
camera.lookAt(0, 0, 0);
```

## Fluxos de dados e linhas de chamada (callouts)

- **Trilhas paralelas aos eixos:** conduza cabos, barramentos e fluxos de dados sempre paralelamente a `gx`, `gy` ou `gz`. Evite diagonais livres que quebram a leitura espacial.
- **Texto sempre horizontal fora do volume:** rótulos principais ficam na margem esquerda ou direita da cena em leitura horizontal normal. Evite inclinar parágrafos sobre as faces projetadas (use texto inclinado apenas para siglas curtas de 1 a 3 caracteres, quando necessário).
- **Anatomia do callout:** ponto circular de ancoragem (`r="3"`) sobre a peça + linha fina em cotovelo (máximo 1 dobra em `45°` ou `90°`) + rótulo objetivo fora da área ocupada pelos volumes.

## Exemplo mínimo de bloco dimétrico 2:1 em SVG

```html
<svg viewBox="0 0 480 320" width="100%" role="img" aria-labelledby="iso-title iso-desc" xmlns="http://www.w3.org/2000/svg">
  <title id="iso-title">Bloco dimétrico 2:1 em três faces</title>
  <desc id="iso-desc">Prisma técnico com topo claro, lateral esquerda média, lateral direita escura e chamada lateral.</desc>

  <!-- Projeção dimétrica 2:1: origem (220, 104), u = 72, w = 1, d = 1, altura 56px -->
  <g stroke="#1e293b" stroke-width="1" stroke-linejoin="round">
    <!-- Topo -->
    <polygon points="220,104 292,140 220,176 148,140" fill="#dbeafe" />
    <!-- Lateral esquerda -->
    <polygon points="148,140 220,176 220,232 148,196" fill="#93c5fd" />
    <!-- Lateral direita -->
    <polygon points="292,140 220,176 220,232 292,196" fill="#3b82f6" />
  </g>

  <!-- Linha de chamada -->
  <g stroke="#475569" stroke-width="1.25" fill="none">
    <circle cx="256" cy="140" r="3" fill="#0f172a" stroke="none" />
    <polyline points="256,140 320,108 356,108" />
  </g>
  <text x="364" y="108" dominant-baseline="central" font-family="system-ui, sans-serif" font-size="13" font-weight="600" fill="#0f172a">Núcleo API</text>
</svg>
```

## Checklist de verificação geométrica

Antes de entregar, confirme e corrija se faltar:

1. Aplique uma única projeção em toda a cena (dimétrica 2:1 em `±26,565°` ou isométrica clássica em `±30°`), sem misturar ângulos.
2. Calcule todas as faces de cada prisma com `P(gx, gy, gz)` compartilhando vértices exatos e aplique `stroke-linejoin="round"` para zerar frestas de `1px`.
3. Em cenas com footprints variados, ordene os `<g>` por ordenação topológica de oclusão, garantindo que nenhuma peça traseira sobreponha a frontal.
4. Em WebGL, posicione `OrthographicCamera` em `(d, d, d)` (`35,264°` de elevação) apontando para a origem.
5. Em vistas explodidas, conecte os eixos reais de encaixe com guias verticais tracejadas.
6. Limite a cena a no máximo 6 a 8 módulos principais e elimine qualquer cruzamento de callout sobre outros textos.
