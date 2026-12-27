# À compléter — CRM de Mohamed

> **27/12/2026.** Copie du CRM de Tobias, en local seulement, charte Loseless. Entrée gratuite
> (`ENTREE_PAYANTE = false`), source des leads `'mohamed'`. Clés Supabase et `ESPACE_URL` vides.
> Tests de la base passés en local le 27/12 (`bash docs/tests/lancer.sh`).

La liste complète est dans `../A-COMPLETER.md`. Propre au CRM :

- [ ] Projet Supabase à créer (accord de Martin), puis `supabase/INSTALLATION.sql`
- [ ] `SUPABASE_URL`, `SUPABASE_ANON` (index.html, rapport.html) et `ESPACE_URL` (index.html)
- [ ] Prix des formules et commissions des sales : ceux de Tobias / Chris par défaut, à confirmer
- [ ] Répartition des modules par formule (`plans.dernier_module`) : provisoire, 4 / 8 / 11 côté espace
- [ ] Comptes : `scripts/equipe.exemple.json` → `scripts/equipe.json` (hors git), puis `scripts/creer-comptes.mjs`
- [ ] Le prompt du jour 0 affiché aux sales vient de la base (`workshop_reglages.prompt_j0`) : vide tant que le workshop n'est pas fourni
