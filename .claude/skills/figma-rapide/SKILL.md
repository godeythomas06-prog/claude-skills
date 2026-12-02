---
name: figma-rapide
description: Aide-mémoire condensé pour travailler dans Figma via le MCP Figma (use_figma, get_screenshot, get_metadata). À charger dès que l'utilisateur veut lire, modifier, dupliquer ou adapter une maquette Figma. Complète les guides officiels figma-use / figma-generate-design sans les remplacer.
---

# Figma rapide

Version courte des règles qui comptent. En cas d'erreur inattendue, relire le guide officiel
(`get_figma_skill` → `skill://figma/figma-use/SKILL.md`, puis `references/gotchas.md`).

## Démarrage (dans l'ordre)
1. URL `figma.com/design/<fileKey>/...?node-id=1-2` → `fileKey`, `nodeId = "1:2"`.
2. `create_session(fileKey, description)` → garder le `sessionId` et le passer à TOUS les appels.
3. Charger les outils en un seul `ToolSearch` : `select:mcp__Figma__use_figma,mcp__Figma__get_screenshot,mcp__Figma__get_metadata`.
4. Le serveur exige la lecture du guide officiel `figma-use` (et `figma-generate-design` pour un changement visible) avant le premier `use_figma` : le faire, puis s'appuyer sur ce fichier pour le reste.
5. `skillNames: "resource:figma-use,resource:figma-generate-design"` dans chaque `use_figma` qui modifie.

## Lire sans exploser le contexte
- `get_metadata` sans `nodeId` = liste des pages (léger). Sur une page entière = énorme → préférer un `use_figma` en lecture qui renvoie seulement id/nom/type/taille/layout jusqu'à une profondeur 3-4, sans descendre dans les INSTANCE ni les GROUP décoratifs.
- `get_screenshot` avec `enableBase64Response: true` pour voir l'image ; `maxDimension` 1600-2400 pour une page longue.
- Une capture après la construction, une seule après correction. Pas plus.

## Règles du script `use_figma`
- JS avec `await` et `return` au niveau racine. Pas d'IIFE, pas de `figma.closePlugin()`, pas de `figma.notify()`, `console.log` invisible.
- Toujours `return { ids créés/modifiés, tailles }`. Aucun état ne survit entre deux appels : réutiliser les IDs en dur.
- Page : `await figma.setCurrentPageAsync(page)` (jamais `figma.currentPage = ...`), une seule fois par appel.
- Couleurs en 0-1 : `{r,g,b}` sans `a` ; l'opacité va sur la paint. `fills`/`strokes` : cloner puis réassigner.
- Texte : charger les polices AVANT toute modif :
  ```js
  const fonts = new Set();
  for (const t of frame.findAllWithCriteria({types:["TEXT"]}))
    for (const f of t.getRangeAllFontNames(0, t.characters.length)) fonts.add(JSON.stringify(f));
  await Promise.all([...fonts].map(f => figma.loadFontAsync(JSON.parse(f))));
  ```
  Inter : "Semi Bold", "Extra Bold" (avec espace). `lineHeight = {unit:"PERCENT", value:150}`.
- Texte qui passe à la ligne : `textAutoResize = "HEIGHT"` puis `resize(largeur, t.height)`.
- Auto layout : `layoutSizing*` ∈ FIXED/HUG/FILL ; `*AxisSizingMode` ∈ FIXED/AUTO. `resize()` remet en FIXED → l'appeler AVANT de régler HUG/FILL. FILL seulement après `appendChild` dans un parent en auto layout.
- Nouveau cadre au niveau de la page : le placer à droite du contenu existant (calculer le max de `x + width`), jamais en (0,0).
- Conteneurs d'éléments liés → `figma.createAutoLayout("VERTICAL", {...})`, pas de positions x/y.
- Recherche : `node.query('FRAME[name="Navbar"] TEXT')`, modif en lot : `.set({...})`.
- Icônes : `figma.createNodeFromSvg(svg)` avec width/height/viewBox. Jamais de traits tournés.
- Erreur : si `safeToRetryWithoutCanvasRead` est vrai → corriger et relancer ; sinon relire le canevas d'abord.
- Un appel peut passer en tâche de fond : attendre la notification, ne pas relancer.

## Recette : version mobile d'une page desktop
1. `const m = desktop.clone()` ; nom « <Page> – Mobile » ; placer à droite ; `m.resize(390, m.height)`.
2. Cadre racine : padding gauche/droite 0, `counterAxisAlignItems = "CENTER"`, `itemSpacing` 192 → 80.
3. Contenu : 350 px de large (marges de 20). Navbar 390 px, padding 24/20, `SPACE_BETWEEN`.
4. Typo : titres 44 → 32, gros textes 23 → 18, corps 18 → 16, interligne 150 %.
5. Lignes en 2 colonnes : `layoutMode = "VERTICAL"`, visuel en premier (`row.insertChild(0, visuel)`), gap 32.
6. Visuels non auto-layout (mockups, groupes) : `visuel.rescale(350 / visuel.width)` (met tout à l'échelle, sans rogner).
7. Grosses marges intérieures (192) → 40/24.
8. Une capture pour vérifier : texte coupé, chevauchements, débordements.

## Fichier connu
- « Hayden Bleasel – Team (Copy) » : `fileKey = DIzwbrYb8lkGJr6vRhJCQp`, page `0:1` « 💪 Designs ».
  Desktop 1440 px : Home `1:53`, Blog `262:110`, Single `263:579`, Contact `272:1549`.
  Mobile 390 px : Home – Mobile `6406:2`.
  Chartes masquées : Typo `158:140`, Couleurs `159:141`. Police : Inter.
