# EGA en français : les *Éléments de géométrie algébrique* de Grothendieck, édition diplomatique et édition corrigée

**À lire en ligne :** EGA ([français](https://kokunoyumeto.github.io/ega-fga-sga/fr/ega/)). Sur le site, chaque énoncé et chaque paragraphe numéroté a sa propre adresse, les renvois sont des liens et le texte se cherche ; le site est construit à partir de ce dépôt.

Une transcription en LaTeX des *Éléments de géométrie algébrique* (EGA) d'Alexandre Grothendieck, rédigés avec la
collaboration de Jean Dieudonné et publiés dans les *Publications mathématiques de l'IHÉS* 4, 8, 11, 17, 20, 24, 28
et 32 (1960–1967) : EGA I, II, III (deux parties) et IV (quatre parties), chapitre 0 compris, en deux éditions. L'édition diplomatique reproduit le texte imprimé, coquilles comprises ; l'édition corrigée les
corrige.

## Réalisation

La transcription, les corrections, la composition et les notes mathématiques sont produites par des modèles
d'OpenAI Codex, d'après les fascicules originaux, librement consultables sur
[Numdam](https://www.numdam.org/journals/PMIHES/) ; les registres ne nomment pas le modèle de chaque partie. La
préparation des sources et l'assemblage des éditions sont documentés pour GPT-5.6 Sol (septembre 2026), puis pour
GPT-6 Astra (effort Ultra, depuis octobre 2026).

Du 1er au 5 novembre 2026, toute la transcription (EGA 0 à IV, pages liminaires et finales) a été vérifiée page par page
sur les numérisations Numdam des fascicules imprimés, par Claude Opus 5.5 (Anthropic, effort max) : 327 lots, 25 385
modifications ([registres](raw/scan_check_20261101/README.md)). Les
corrections de transcription sont entrées dans les deux éditions ; l'édition diplomatique garde les coquilles de
l'imprimé.

Les **Notes mathématiques**, un texte séparé de 58 notices, exposent les hypothèses, arguments et références utiles
à l'édition corrigée, y compris les errata publiés par les auteurs. Trois notices (IV, 16.1.2 ; IV, 19.5.6 (ii) ; Err. IV, 12 et 13),
ajoutées le 30 novembre 2026, sont de Claude Opus 5.5 (effort max), d'après nos articles
[hexagon:2611.01483](https://hexagonmath.org/2611.01483) et [hexagon:2611.01486](https://hexagonmath.org/2611.01486). Une notice (0, 19.6.5.1), ajoutée le 9 décembre 2026, est de Claude Opus 5.5
(effort max) ; la coquille qu'elle explique a été relevée par GPT-6 Astra (OpenAI, mode Pro de ChatGPT) lors
d'une relecture des sources, puis vérifiée sur la numérisation de l'imprimé.

## État

La transcription est complète et a été vérifiée page par page sur l'imprimé. Des erreurs peuvent subsister. Les PDF de la
publication du 15 novembre 2026 contiennent les corrections de novembre. Les Notes mathématiques ont été reconstruites le 9 décembre 2026 (58 notices) ; la version
du 15 novembre reste téléchargeable dans la même publication.

## Autres éditions d'EGA

- Anglais : [ega-en](https://github.com/KokunoYumeto/ega-en), traduction complète (introduction, chapitres 0 à IV).
- Espagnol : [ega-fga-es](https://github.com/KokunoYumeto/ega-fga-es), EGA II, EGA III et EGA IV, parties 3 et 4 ;
  de la partie 1 d'EGA IV, le chapitre 0 seulement ; EGA I et la partie 2 d'EGA IV n'y figurent pas.
- Portugais du Brésil : [ega-fga-sga-pt-br](https://github.com/KokunoYumeto/ega-fga-sga-pt-br), EGA II, la partie 1
  d'EGA III, la partie 3 d'EGA IV et le chapitre I d'EGA I ; d'autres parties en sections isolées.
- Vietnamien : [ega-fga-sga-vi](https://github.com/KokunoYumeto/ega-fga-sga-vi), EGA II, la partie 1 d'EGA III et le
  chapitre I d'EGA I ; d'autres parties en sections isolées.
- Coréen : [ega-ko](https://github.com/KokunoYumeto/ega-ko), EGA I à III ; de la partie 1 d'EGA IV, le chapitre 0,
  §§14–23, et le chapitre IV, §1.
- Chinois simplifié : [ega-zh-hans-cn](https://github.com/KokunoYumeto/ega-zh-hans-cn), EGA I à III ; de la partie 1
  d'EGA IV, le chapitre 0, §§14–23, et le chapitre IV, §1.

Toutes les éditions d'EGA, de FGA et de SGA de ce projet sont recensées dans
[ega-fga-sga](https://github.com/KokunoYumeto/ega-fga-sga).

## Contenu

Lecteurs PDF de la publication du [15 novembre 2026](https://github.com/KokunoYumeto/ega-fr/releases/tag/ega-fr-2026-11-15), construits à partir des sources du dépôt ; leurs sources LaTeX complètes sont dans [EGA_French_Editions_Sources.zip](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_French_Editions_Sources.zip). Les lecteurs de la version r20 (24 octobre 2026), avec leur LaTeX et leurs projets source, restent dans [leur publication](https://github.com/KokunoYumeto/ega-fr/releases/tag/ega-fr-2026-10-24-r20).

| Document | PDF (15 novembre 2026) | LaTeX (r20) | Projet source (r20) |
|---|---|---|---|
| EGA 0–IV, lecteur cumulatif, édition corrigée | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_French_Current_Cumulative_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_French_Current_Cumulative_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_French_Current_Cumulative_Reader_Source.zip) |
| EGA 0–IV, lecteur cumulatif, édition diplomatique | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_French_Diplomatic_Cumulative_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_French_Diplomatic_Cumulative_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_French_Diplomatic_Cumulative_Reader_Source.zip) |
| Notes mathématiques (58 notices, 9 décembre 2026) | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_French_Mathematical_Notes_20261209.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_French_Mathematical_Notes_20261209.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_French_Mathematical_Notes_Source_20261209.zip) |
| EGA IV, partie 1, édition corrigée | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_IV1_French_Current_Standalone_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV1_French_Current_Standalone_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV1_French_Current_Standalone_Reader_Source.zip) |
| EGA IV, partie 1, édition diplomatique | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_IV1_French_Diplomatic_Standalone_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV1_French_Diplomatic_Standalone_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV1_French_Diplomatic_Standalone_Reader_Source.zip) |
| EGA IV, partie 2, édition corrigée | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_IV2_French_Current_Standalone_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV2_French_Current_Standalone_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV2_French_Current_Standalone_Reader_Source.zip) |
| EGA IV, partie 2, édition diplomatique | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_IV2_French_Diplomatic_Standalone_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV2_French_Diplomatic_Standalone_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV2_French_Diplomatic_Standalone_Reader_Source.zip) |
| EGA IV, partie 3, édition corrigée | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_IV3_French_Current_Standalone_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV3_French_Current_Standalone_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV3_French_Current_Standalone_Reader_Source.zip) |
| EGA IV, partie 3, édition diplomatique | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_IV3_French_Diplomatic_Standalone_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV3_French_Diplomatic_Standalone_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV3_French_Diplomatic_Standalone_Reader_Source.zip) |
| EGA IV, partie 4, édition corrigée | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_IV4_French_Current_Standalone_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV4_French_Current_Standalone_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV4_French_Current_Standalone_Reader_Source.zip) |
| EGA IV, partie 4, édition diplomatique | [PDF](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-11-15/EGA_IV4_French_Diplomatic_Standalone_Reader.pdf) | [LaTeX](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV4_French_Diplomatic_Standalone_Reader.tex) | [ZIP](https://github.com/KokunoYumeto/ega-fr/releases/download/ega-fr-2026-10-24-r20/EGA_IV4_French_Diplomatic_Standalone_Reader_Source.zip) |

Les renvois du lecteur cumulatif sont internes. Pour les renvois entre volumes séparés, garder les noms des fichiers
et placer les volumes à côté du lecteur cumulatif de la même édition.

Dans le dépôt, `editions/2026-10-24-r20/` contient les sources LaTeX à jour : `current` (édition corrigée),
`diplomatic` (édition diplomatique), `mathematical-notes` et `standalone`. Chaque édition contient un dossier par
partie dans `packages/`, les scripts d'assemblage dans `reconstruction/` et un script de construction
(`BUILD_ALL.ps1`, décrit dans son `LISEZMOI.md`). Les versions antérieures sont dans les
[publications GitHub](https://github.com/KokunoYumeto/ega-fr/releases).

## Sources

- Les fascicules originaux : Alexandre Grothendieck, avec la collaboration de Jean Dieudonné, *Éléments de géométrie
  algébrique*, *Publications mathématiques de l'IHÉS* 4, 8, 11, 17, 20, 24, 28 et 32 (1960–1967), sur
  [Numdam](https://www.numdam.org/journals/PMIHES/).
- Les errata publiés par les auteurs, discutés dans les Notes mathématiques.

## Droits

Dans la mesure où l'éditeur détient des droits sur la transcription, les corrections, la composition et les notes
produites par IA, ces droits sont dédiés au domaine public sous
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.fr). Cette dédicace n'affecte pas les droits sur
l'œuvre originale et n'accorde aucune autorisation de l'utiliser. Mention complète : [LICENSE](LICENSE) ; but de
cette édition : [PURPOSE.md](PURPOSE.md).
