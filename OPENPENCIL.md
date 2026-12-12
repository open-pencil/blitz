# Blitz for OpenPencil

Branch `openpencil/blitz` of open-pencil/blitz: Blitz as [OpenPencil](https://github.com/open-pencil/open-pencil) builds it into its HTML engine (`packages/html-engine`), which lays HTML out to import it as layers. It changes only through reviewed pull requests; the OpenPencil section of `AGENTS.md` has the rules.

- **Base:** Blitz main at `e01e5250` (Stylo 0.25, Parley 0.14, Taffy 0.16) merged into DioxusLabs/blitz#1370 at `494be313`, which lays CSS tables out with Taffy's table layout instead of a grid, so rows, row groups, and captions have boxes and columns are sized as browsers size them. #1370's table layout replaces the grid tables main changed since. Move the base when #1370 merges, to the upstream commit that holds it.
- **Taffy:** the workspace `[patch]` in `Cargo.toml` takes Taffy from open-pencil/taffy's `openpencil/taffy`, which is Taffy v0.16.1 with DioxusLabs/taffy#1380 (table layout) and DioxusLabs/taffy#1361 (requested baselines) that the pull requests here need. open-pencil/open-pencil patches Taffy to the same branch in its own workspace, so HTML import and auto layout share one Taffy; move both revs together.
- **skrifa 0.50:** the workspace takes skrifa 0.50 rather than main's 0.49, because skrifa 0.50 reads fonts with read-fonts 0.47, as Parley 0.14 does; OpenPencil's engine then carries one read-fonts. Vello and the anyrender backends still use 0.49, which only Blitz's own renderers build. Drop this when upstream moves to 0.50.
- **No releases:** OpenPencil depends on a commit of this branch as a Cargo git dependency, so nothing is built or published here.

## Upstream pull requests carried

Each is dropped here once upstream has it and the base includes it.

- DioxusLabs/blitz#1279: inline layout requests atomic-inline baselines from Taffy, so an inline-block or inline-flex box inside a flex or grid container sits on its line; without it such a box sits 6 px low and every row below it shifts. Applied by hand to the inline-box loop as Parley 0.14 (DioxusLabs/blitz#1843) left it, which no longer holds floated or out-of-flow boxes.
- DioxusLabs/blitz#1396: a table's `border` attribute draws the borders it asks for on the table and its cells. The default stylesheet's rules for it matched through Gecko's `:-moz-table-border-nonzero`, which Stylo's Servo parser drops, so neither drew and every box of a bordered table sat a pixel or two off. Cherry-picked unchanged.
- DioxusLabs/blitz#799, in part: `:focus-visible` matches the `FOCUSRING` element-state bit, which focus already sets, and the default stylesheet draws the focus outline on `:focus-visible` as browsers do. OpenPencil sets the bit on the elements a page shows focused. The rest of #799, which sets the bit only for keyboard focus, is left out: it is written against a Blitz from before the focus system it changes was reworked, and OpenPencil focuses no element through events. Test `focus_visible_matches_focused_element`.
- DioxusLabs/blitz#1941: the SVG presentation attributes Stylo parses behind `layout.css.svg-properties.enabled` (`stop-color`, `stop-opacity`, `clip-rule`, `text-anchor`, `marker-*`, and the rest) map to CSS. OpenPencil's engine turns that pref on, so without this `<stop stop-color>` computed to black and SVG gradients lost their colors. Test `gradient_stop_attributes_map_to_css_once_stylo_parses_them`.

## Fixes of our own

Each also goes upstream, following Blitz's CONTRIBUTING.MD, and is dropped here once the base includes it.

- `BaseDocument::lazy_pseudo_style` computes the style of a lazily cascaded pseudo-element, such as `::placeholder`, of an element: the rules that target it applied over what it inherits from the element. Blitz cascades only the eager `::before` and `::after`, so OpenPencil could not draw a field's placeholder text as a page styles it; test `lazy_pseudo_style_applies_the_rules_that_target_it_over_what_it_inherits`. Upstream: not yet proposed.
- A replaced element is never a scroll container: `overflow` `hidden`, `scroll`, or `auto` on an `<svg>`, `<img>`, or `<canvas>` is laid out as `clip` (`stylo_taffy` `overflow()`), so a flex or grid item keeps its automatic minimum size, as in browsers. DioxusLabs/blitz#1580's UA rule `svg|svg:not(:root) { overflow: hidden }` otherwise shrank an inline icon beside wrapping text to a few pixels; tests `replaced_overflow`. Upstream: DioxusLabs/blitz#1834.
