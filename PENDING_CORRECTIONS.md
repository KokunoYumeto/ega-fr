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

## EGA IV, 7.8.4 (ii) : un renvoi changé à tort dans l'édition corrigée (sources corrigées)

- **L'imprimé.** EGA IV, deuxième partie (Publ. Math. IHÉS 24, 1965), p. 216 : « V est un anneau de valuation discrète, qui est par suite un
  anneau excellent si l'on prend le corps k₀ de caractéristique 0 (7.8.3, (iii)) ; par suite E est un anneau excellent (7.8.3, (ii)) ».
- **Nos textes.** L'édition corrigée portait deux fois (ii). Le premier renvoi est bien (iii) : c'est (7.8.3, (iii)) qui dit qu'un anneau de Dedekind dont le corps des fractions est de caractéristique 0 est excellent.
  Les deux sources (`current/packages/IV2/native/ega4/ega4-2-fr.tex`, `standalone/current/IV2/native/ega4/ega4-2-fr.tex`) sont corrigées depuis le 24 décembre 2026 ; les PDF suivront.

## EGA IV, 6.5.5 (ii) : les formules de la cubique à point double

- **L'imprimé.** EGA IV, deuxième partie, p. 144 : pour A = k[U, V]/(UV − (U+V)³) et t = (u−v)/(u+v), « qui vérifie l'équation t² = 1+u+v, d'où l'on tire u = ½(t³+t²−t), v = ½(−t³+t²+t) ». Lu sur le scan.
- **Nos textes.** La même lecture dans les deux éditions ; la traduction anglaise porte les formules justes, avec une note.
- **Ce qui ne va pas.** Avec s = u+v on a uv = s²(1−t²)/4 = s³, donc t² = 1 − 4(u+v), u = (1+t)(1−t²)/8, v = (1−t)(1−t²)/8. Les formules imprimées ne vérifient pas l'équation de la courbe et ne s'annulent pas au point double (t = ±1).
  La suite n'est pas affectée : C = k[t], et les deux idéaux maximaux au-dessus du point double sont engendrés par t−1 et t+1.
- **À porter.** Dans l'édition corrigée, les trois formules justes ; dans les Notes mathématiques, une notice qui dit ce que porte l'imprimé.
- **Vérifié.** Relevé par GPT-6.2 Sol (OpenAI) en traduisant le passage, calculé de nouveau par Claude Opus 5.6 (Anthropic), effort max, le 24 décembre 2026. Aucun expert humain ne l'a vérifié.

## EGA IV, trois lapsus de l'imprimé

- **7, introduction du paragraphe (p. 182) :** « les développements des §§ 1 et 2 sont sans intérêt » : lire « des n°ˢ 1 et 2 ».
- **7.5.4 (i) (p. 206) :** « Soient A et B deux anneaux noethériens complets » : lire « deux anneaux locaux noethériens complets » ; la phrase parle de leurs corps résiduels et d'un homomorphisme local.
- **19.1.8 (p. 189) :** « le complexe de l'algèbre extérieure K₀(f, M) (III, 1.1.3) » : lire K•(f, M).
- **À porter** dans l'édition corrigée ; l'édition diplomatique garde l'imprimé. Relevé et lu sur le scan le 24 décembre 2026.
