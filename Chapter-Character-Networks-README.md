# Chapter Character Networks in XSLT → SVG

This explains how `XSLT-chapterNets-stage2.xsl` draws one network diagram per chapter. Each diagram shows:

- **a circle for each character** who speaks in the chapter, sized by how often they speak (`@who` appearances)
- **a line between two characters** who speak on the same page, thicker and darker when they share more pages

The circles sit on the corners of a regular polygon: a square for 4 characters, a pentagon for 5, a 14-sided shape for 14. The page shows each chapter's SVG next to its summary table.

## The pipeline

For each chapter document in `collection('chapter_xml?select=*.xml')`, the stylesheet:

1. **counts the characters**: `ebb:speakers()` groups `@who` values and sorts them by count
2. **lays them out**: `ebb:chapterNetwork()` places each character on a polygon corner
3. **finds the pairs**: for every pair of characters, `ebb:pagesTogether()` counts the pages they share
4. **draws**: lines first, then circles, then labels

Each step is a separate `xsl:function`, so you can test or change one step without touching the others.

## Step 1: Who counts as the same character?

Our encoding has spelling variants: `Sung Jin-Woo` / `Sung Jin-WOO`, `Ju-Hee` / `JU-HEE`. One function decides when two names match:

```xml
<xsl:function name="ebb:charKey" as="xs:string">
    <xsl:param name="who" as="xs:string"/>
    <xsl:sequence select="$who => normalize-space() => upper-case()"/>
</xsl:function>
```

Every grouping and comparison in the stylesheet goes through `ebb:charKey()`. To merge variants that upper-casing can't fix (for example `Song Chi-Yeol` vs `Song Chi-Yul`, or `Saleman` vs `Salesperson`), add a lookup here. Nothing else needs to change.

`ebb:speakers()` groups by that key and returns a small element for each character:

```xml
<speaker name="Sung Jin-Woo" key="SUNG JIN-WOO" count="40"/>
```

`@name` is the **most common spelling** in that chapter, so a typo that appears once doesn't become the label. The list is sorted by count, highest first, so the main character always lands at the top of the diagram. The table and the SVG both use this one list, so the counting runs only once.

## Step 2: Putting characters on a polygon

Every regular polygon fits on a circle. If the polygon is centred at (0, 0) with radius **R**, corner *i* (counting from 0) of an *n*-sided polygon sits at:

```
θ = −π/2 + 2π · i / n
x = R · cos θ
y = R · sin θ
```

- `2π · i / n` spaces the *n* corners evenly around the circle.
- The `−π/2` puts the first corner (our most frequent speaker) at 12 o'clock.
- SVG's y-axis points **down**, so as θ increases the corners run **clockwise**.

XSLT 3.0 has the trig functions we need in the namespace `xmlns:math="http://www.w3.org/2005/xpath-functions/math"`: `math:sin()`, `math:cos()`, `math:pi()`, `math:sqrt()`.

### How big should R be?

With a fixed R, a 14-character chapter would have overlapping circles. So R is calculated from *n*.

Two neighbouring corners are a distance of **2R · sin(π/n)** apart. That straight line between them is called a *chord*. We need that distance to be at least the width of two of the biggest circles plus a gap:

```
2R · sin(π/n) ≥ 2·maxR + gap
R = (2·maxR + gap) / (2 · sin(π/n))
```

Sanity check: as *n* grows, `sin(π/n)` shrinks, so R grows. More characters means a bigger ring. We also set a minimum (`$minRing`) so small chapters don't look cramped.

Edge cases fall out naturally:

- **n = 1**: R = 0. One circle in the middle, with its label underneath.
- **n = 2**: `sin(π/2) = 1`. Two circles straight up and down, joined by one line.

### Sizing the circles

```
r = maxR · √(count / maxCount)
```

Why the square root? People judge a circle by its **area**, and area grows with r². Taking the square root makes the area match the count, so a character who speaks 4× as often gets a circle with 4× the area. Without it, the circle would look 16× bigger. `$minR` keeps rare speakers visible.

## Step 3: Finding the lines (edges)

A line can connect any two characters. To check each pair exactly once, the inner loop only looks at characters *later* in the list:

```xml
<xsl:for-each select="$nodes">
    <xsl:variable name="a" select="."/>
    <xsl:variable name="aPos" select="position()"/>
    <xsl:for-each select="$nodes[position() gt $aPos]">
        <!-- pair ($a, current node) -->
```

That's *n(n−1)/2* pairs: 6 pairs for 4 characters, 91 for 14. For each pair, `ebb:pagesTogether()` counts the pages where both characters appear. We only keep pairs with a count above 0.

> **Adapt this to our encoding.** `ebb:pagesTogether()` assumes the page element is `<page>`. Change the XPath to match our markup, but keep comparing names through `ebb:charKey()`.

Line thickness and opacity are scaled relative to the strongest pair in *that chapter*:

```
stroke-width   = 1 + (maxStroke − 1) · weight / maxWeight
stroke-opacity = 0.25 + 0.6 · weight / maxWeight
```

This means line thickness can only be compared **within a chapter**, not between chapters.

## Step 4: Drawing order and labels

SVG paints in document order: later elements cover earlier ones. So:

1. **lines first**, because each line runs from centre to centre and the circles drawn on top hide its ends
2. **circles** next
3. **labels**, pushed outward from the centre past each circle's edge, at distance `R + r + 10`

Each label's `text-anchor` depends on which side of the ring it's on:

- right side (`cos θ > 0.2`): `start`, so the text runs outward to the right
- left side (`cos θ < −0.2`): `end`, so the text runs outward to the left
- top and bottom: `middle`

Every `<circle>` and `<line>` has a `<title>` child, so hovering in a browser shows a tooltip such as "Sung Jin-Woo & Yoo Jin-Ho: 12 pages".

### Coordinate tricks

- The `viewBox` is **centred on (0, 0)**: `viewBox="-half -half 2half 2half"`. Because of this, no coordinate ever needs an offset added.
- `width="100%"` lets the CSS decide how big the SVG is on the page.
- Coordinates are rounded to 2 decimal places. Otherwise Saxon writes tiny numbers like `1.3E-14` (which should be 0).

## Working elements inside functions

`ebb:speakers()` and `ebb:chapterNetwork()` build temporary XML (`<speaker>`, `<node>`, `<edge>`). We then query that XML with ordinary XPath, such as `$nodes[position() gt $aPos]` or `max($edges/@weight)`. Calculating everything into small elements first, then drawing from them, keeps the math separate from the drawing.

The stylesheet has **no default namespace**, so these working elements stay in no namespace. Only the `<svg>` element declares `xmlns="http://www.w3.org/2000/svg"`. Its children are written inside it, so they inherit the SVG namespace.

## Page layout

`xsl:output` uses `method="html" html-version="5"` so the SVG is embedded correctly in the HTML page. For the side-by-side layout:

```css
.chapterData { display: flex; flex-wrap: wrap; gap: 2rem; align-items: flex-start; }
.summaryChart { flex: 0 1 20rem; }
figure.svg { flex: 1 1 28rem; max-width: 40rem; margin: 0; }
```

On narrow screens, `flex-wrap` stacks the diagram under the table.

## Settings you can change

These variables are at the top of the stylesheet:

| Variable | What it controls |
|---|---|
| `$maxR` | radius of the most frequent speaker's circle |
| `$minR` | smallest circle allowed |
| `$gap` | minimum space between neighbouring circles |
| `$minRing` | smallest polygon radius |
| `$labelRoom` | margin around the ring for labels |
| `$maxStroke` | thickest line |

## Known issues and ideas to try

- **The main characters bunch together.** Sorting by count puts the top 3–4 characters side by side at the top of the ring, so their heavy lines are short and crowded. Try dealing the sorted list out so the top characters land roughly opposite each other (for example, alternate placing them at positions 0, n/2, n/4, 3n/4 …).
- **Labels shrink in big chapters.** More characters means a bigger `viewBox`, so when every SVG is scaled to the same width, the text in large chapters draws smaller. Try making `font-size` proportional to `$half`.
- **Colour instead of size.** Keep `r` fixed and calculate the fill from `count div maxCount`.
- **More name clean-up.** Upper-casing doesn't fix `Song Chi-Yul` / `Song Chi-Yeol`, `otheres` / `others`, `Saleman` / `Salesperson`, or the find-and-replace accident `Kang Gang Tae-Shik-Shik`. Fix them in the encoding, or add a map to `ebb:charKey()`.
- **Group speakers.** Some `@who` values name several people (`Kim and Bak`, `Jun-Te, Suk-Min, Gyu-Hwan`). Decide whether to split them with `tokenize()` and count each person, or keep them as one group node.
- **Weight edges differently.** Instead of counting shared pages, try counting speeches that come one right after the other (`following-sibling::*[1]`). That measures who actually talks *to* whom.

## AI-use statement

**Tool:** Claude (Claude Opus 5.5, Anthropic), used through claude.ai in one chat session on 2026-12-01. Here is [the conversation](https://claude.ai/share/1a28d09e-6025-4994-a0c0-11c684e2723f). 

**What the humans did.** Elisa Beshero-Bondar (ebb) wrote the stage-1 stylesheet. It reads the chapter collection, counts each chapter's `@who` appearances, and outputs the HTML page with the summary tables. She came up with the visualization: nodes sized by appearances, placed on a polygon with one corner per character, joined by lines weighted by how often two characters share a page. She also decided to match names case-insensitively, and to build the SVG next to the table in the existing page.

**What the AI did.** In response to those requests, Claude:

- proposed the layout algorithm: polar coordinates for the polygon corners, the chord formula for spacing, and square-root circle sizing
- wrote the network-drawing code
- restructured it into the `ebb:` functions in `XSLT-chapterNets-stage2.xsl`
- spotted spelling variants in our character names
- drafted this documentation file

Claude tested the stylesheet with Saxon-HE on **mock chapter files it invented**. It checked the output by rendering the SVGs to images and fixed two problems it found: a variant spelling showing up as the display name, and coordinates written in scientific notation.

**What we have checked, and what we haven't.**

- [ ] Run against our real `chapter_xml` collection
- [ ] Changed the XPath in `ebb:pagesTogether()` to match our page markup (it assumes `<page>`)
- [ ] Hand-checked the co-occurrence counts for at least one chapter
- [ ] Each team member can explain the polygon and spacing math in their own words

**Responsibility.** We have read and revised the AI-written code, and we take responsibility for it like any code in this repository. Any errors in what we publish are ours.