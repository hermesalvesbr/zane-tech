# ZANE · Zane Tech — Identidade Visual (Fase 1)

Exploração de marca para a **Zane Tech** (`zane.tech.br`), entidade independente focada em desenvolvimento de software e hardware de inovação disruptiva.

**Apresentação interativa (GitHub Pages):** https://hermesalvesbr.github.io/zane-tech/

## Conceito central

Nenhum ícone "Z" redundante ao lado do nome: em todas as **6 propostas**, as próprias 4 letras **`Z A N E`** — desenhadas sob medida em geometria vetorial autoral — são simultaneamente **o logotipo e o símbolo**.

| # | Pasta / Codinome | Escultura Tipográfica `Z A N E` | Paleta Principal |
|---|---|---|---|
| **01** | `brand/01-continuum/` — **Continuum** | Traço contínuo *NASA Worm / Circuito* `Z—A—N` + `E` barramento 3 linhas com sinal Laranja | `#090A0D` · `#F4F4F0` · `#FF4D1A` |
| **02** | `brand/02-sine-logic/` — **Sine / Logic** | Mutação *Analógico (`ZA` onda fluida) → Digital (`NE` silício chanfrado)* | `#0C081C` · `#FAF8FF` · `#A78BFA` · `#0EE5A8` |
| **03** | `brand/03-phase-slice/` — **Phase Slice** | Monólito brutalista com corte fotolitográfico deslocado em *phase-shift* | `#092220` · `#F4F0E6` · `#CF8E3E` |
| **04** | `brand/04-tessera-lock/` — **Tessera Lock** | Bloco cristalográfico intertravado com núcleo delta Volt no coração do `A` | `#0C0D0B` · `#ECEEE8` · `#C8FF00` |
| **05** | `brand/05-signal-matrix/` — **Signal Matrix** | Matriz programável de micro-LEDs e barramentos com 3 nós Laser Carmim | `#12161D` · `#F3F5F8` · `#E11D48` |
| **06** | `brand/06-bauhaus-sculpture/` — **Bauhaus Sculpture** | Tipografia construtivista de galeria (`A` triângulo-lente ocre, pivô vermelhão, ponte ultramarino) | `#101010` · `#FAF7F1` · `#1E40FF` · `#E84A27` · `#F5B700` |

## Arquivos por proposta

Cada pasta em `brand/` entrega **11 SVGs vetoriais em curvas puras (`<path>`, zero dependência de fontes)** + **2 protótipos conceituais de engenharia de ponta**:

- `zane-dark.svg` / `zane-light.svg` — Logotype-símbolo **`ZANE`** puro (protagonista)
- `zane-tech-dark.svg` / `zane-tech-light.svg` — Variação **`ZANE TECH`** integrada
- `stamp-dark.svg` / `stamp-light.svg` — Selo quadrado 2×2 **`ZA / NE`**
- `mono-black.svg` / `mono-white.svg` / `mono-tech-black.svg` — Versões monocromáticas 1 cor (laser, PCB, carimbo)
- `construction-grid.svg` — Diagrama geométrico construtivo das 4 letras
- `favicon.svg` — Ícone de aba (16×16 a 512×512)
- `mockups/hardware-prototype.png` & `mockups/brand-showcase.png`

## Visualização local

```bash
python3 -m http.server 8080 -d /home/hermes/Projetos/zane-tech
# Abra: http://localhost:8080/
```
