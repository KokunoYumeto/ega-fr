# Corrections en attente

Ce que la prochaine construction de l'édition doit porter. Rien n'est construit ni publié pour ces seules entrées. Pour
chacune : ce que porte l'imprimé (lu sur le scan), ce que portent nos textes, ce qu'il faut porter et où.

## EGA IV, 15.6.4 : la fibre réduite dans la dernière étape de la démonstration

- **L'imprimé.** EGA IV, troisième partie (Publ. Math. IHÉS 28, 1966), p. 238, dernier alinéa de la démonstration de
  15.6.4, celui qui commence par « En d'autres termes, on est ramené au cas où Y est spectre d'un anneau de valuation
  discrète, y son point fermé, y' son point générique » : « mais f⁻¹(y') est géométriquement réduit sur k(y'), et a
  fortiori réduit ; comme en outre f est ouvert aux points de f⁻¹(y), on peut appliquer le lemme (15.5.6) ». Lu sur le
  scan à 600 dpi.
- **Nos textes.** La même lecture : `ega4-15-fr.tex`, couches `current` et `diplomatic` de l'édition 2026-10-24-r20, et
  la traduction anglaise (ega-en, `tex/source_aligned/ega4-15.tex`).
- **Ce qui ne va pas.** Après la réduction, l'hypothèse de 15.6.4 est que X_y⁰ = f⁻¹(y) est géométriquement réduit sur
  k(y) ; rien n'est supposé de la fibre générique, et le lemme 15.5.6 (p. 233) demande que la fibre au point fermé soit
  réduite. Il faut lire f⁻¹(y) et k(y) ; la conclusion n'est pas affectée. La liste 3 des errata des auteurs (EGA IV,
  quatrième partie, Err_IV 44 à 47) corrige 15.5.6.1, 15.6.1, 15.6.3 et 15.6.7, mais non cette ligne.
- **À porter.** Une notice des Notes mathématiques, dans les notes de IV, troisième partie :
  `editions/2026-10-24-r20/mathematical-notes/native/iv3_notes.tex` et, avec le même texte,
  `editions/2026-10-24-r20/mathematical-notes/direct/EGA_French_Mathematical_Notes.tex`, dans la sous-section
  « IV, troisième partie : calculs locaux et dimensions », après la phrase sur 15.4.3 :

  ```latex
  Dans la dernière étape de la démonstration de 15.6.4 (p.~238), $Y$ est
  le spectre d'un anneau de valuation discrète, $y$ son point fermé, $y'$
  son point générique, et l'on a supposé $X_y^0=f^{-1}(y)$. La fibre
  géométriquement réduite, donc réduite, est $f^{-1}(y)$ : c'est
  l'hypothèse de 15.6.4, et c'est celle que demande le lemme 15.5.6. Le
  texte imprimé écrit $f^{-1}(y')$ et $\boldsymbol{k}(y')$. La fibre
  générique n'a pas à être réduite : sur un anneau de valuation discrète
  $A$ d'uniformisante $t$, $A[x,z]/(z^2,(tx-1)z)$ est plat de
  présentation finie, de fibre spéciale réduite et de fibre générique
  non réduite. La conclusion n'est pas affectée.
  ```

  Les comptes de notices de `README.md` et de `LISEZMOI.md` sont à mettre à jour à la construction.
- **Vérifié.** Relevé par GPT-6 Astra (OpenAI), mode Pro de ChatGPT, en écrivant le tome I.A de la série Grothendieck
  (décembre 2026). Vérifié le 16 décembre 2026 par Claude Opus 5.5 (Anthropic), effort max : l'imprimé sur le scan, le
  lemme 15.5.6, la liste 3 des errata et l'exemple. Aucun expert humain ne l'a vérifié.
