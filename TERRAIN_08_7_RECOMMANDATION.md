# DG-08.7 — Recommandation d'architecture Base+Delta (proposition)

| Champ | Valeur |
|---|---|
| Statut | **PROPOSITION — non validée.** `designGate.js` reste `À DÉFINIR`. Seule une validation humaine explicite peut passer 08.7 à VALIDÉ. |
| Date | 2026-12-22 |
| Portée | Recommandation documentaire. Aucun code, aucun contrat, aucun statut modifié. |
| Sources | `TERRAIN_FOUNDATION.md` (§B, §D, §E.2, §E.4, §G) · `designGate.js` (08.6, 08.7, 00.5.G5, 00.5.S4, 00.6.A2) · `CONTRATS/C-01` (D1, D3, D12, E5) · `ExternalTechnologyAudits/` (cité par TERRAIN_FOUNDATION, absent du dépôt) |

## 1. Ce qu'il faut satisfaire

- **D1 / 08.6** : le `RuntimeTerraformStore` est l'unique autorité de la hauteur après terraformation.
- **00.5.G5** : collision et navigation suivent le relief réellement modifié.
- **00.6.A2** : Landscape, M4, UDS et UDW restent de la représentation ; aucune règle gameplay ne lit l'apparence.
- **C-01 D3** : le relief modifié doit être visible en jeu compilé, sans imposer de technologie.
- **Critères séparés (08.6)** : données, visibilité, cohérence physique et persistance se prouvent séparément.

## 2. Options comparées

| Option | Principe | Pour | Contre |
|---|---|---|---|
| **A. Écriture différée Store → Landscape** | Le Store reste l'autorité. Chaque modification est reportée dans la heightmap du Landscape existant, qui reste la surface rendue et collisionnée. | Pas de seconde surface à synchroniser. M4, RVT et collision natives restent sur la même surface. Compatible avec la référence visuelle actuelle. | L'édition runtime du Landscape n'est pas prouvée en jeu compilé. Le coût sur une grille de 4033² est inconnu. Dépend de l'API Landscape d'UE 5.8. |
| **B. Géométrie runtime tuilée** | Des tuiles de maillage dynamique, générées depuis le Store, remplacent le relief visible. | Contrôle total du maillage et des LOD. | Deuxième représentation à synchroniser avec le Store, et une collision à rebâtir. AUDIT-03 a trouvé une incompatibilité M4 / DynamicMesh pour la version OSS 0.4 testée. |
| **C. WPO sur le Landscape M4** | Un matériau déplace les sommets à l'affichage. | Coût faible, aucune modification de maillage. | Ne modifie pas la collision (viole 00.5.G5). Le Store n'est pas la surface visible : risque de seconde vérité visuelle. |

## 3. Recommandation

**Retenir l'option A comme direction à prouver.** Ce n'est pas un choix validé.

Raisons principales :
1. Elle ne crée qu'une seule surface physique. La collision reste native, ce qui répond à 00.5.G5 sans proxy à synchroniser.
2. Elle garde M4 sur le Landscape, la surface déjà prouvée en F2 (rendu packaged).
3. Elle respecte D1 : le Store écrit la vérité, le Landscape la reflète. Le Landscape ne devient pas une seconde autorité.
4. Elle évite la dépendance à l'incompatibilité M4 / DynamicMesh constatée par AUDIT-03 pour OSS 0.4.

Limites honnêtes :
- **Aucune preuve packagée n'existe.** F8 n'a été validé qu'en PIE avec LandscapeEdit (session seulement). F1 est INVALIDÉ.
- Le coût d'écriture sur la heightmap à l'échelle de l'île est inconnu (point E.7).
- Si la preuve échoue, l'option B devient le repli, et il faudra alors traiter la synchronisation de collision séparément.

## 4. Preuve minimale à obtenir avant toute validation de 08.7

Test packagé, sans modifier le design :
1. Une modification de relief Store, appliquée au Landscape en jeu compilé, est visible.
2. La collision suit la modification (trace ou unité), sans relancer l'éditeur.
3. Le temps d'écriture par brush est mesuré sur la configuration cible.
4. La modification n'altère ni M4 ni RVT (F2 reste PASS).

Ce test couvre D3 et G5 pour l'option A. Il ne prouve pas la persistance (E6 / C-19), qui reste un critère séparé.

## 5. Ce que cette recommandation n'autorise pas

- Passer 08.7 à VALIDÉ.
- Autoriser E5 (présentation shipping) ou E6 (persistance).
- Intégrer TerraDyne, ou modifier le Store.
- Considérer F1 comme PASS.

## 6. Décision demandée

Valider ou refuser la direction A comme **chemin de preuve**, puis décider si le test packagé est autorisé. Ce choix relève de la personne qui pilote le projet.
