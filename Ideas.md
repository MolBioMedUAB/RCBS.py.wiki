# IDEAS

File for saving various ideas

## For existing modules

### QM/MM Prep

- ChemShell coordinates format creator from AMBER files or pdb (maybe using the read_pdb function from chemsh)
- Comprovador que atoms al voltant de metall (si n'hi ha) estiguin seleccionats (preguntar a usuari)
- Comprovador que les topologies continguin els tipus d'àtoms correctes (per ChemShell)

### MD Prep

- Funció per crear mutants (seguint codi RESNUMRES): haurà de treure PDB i parametres i topoologia per AMBER.
- Funció per afegir paràmetres de VdW a H.
- Funció per afegir enllaços entre àtoms.

### MD frame selector

- Functions for different criteria have to accept different atom/res inputs: string w/ number, lists w/ numbers, mda selection...

## Programming updates

- ''.join() method should be used instead of "string1 + string2" -> it lets better performance using less code. More info [here](https://towardsdatascience.com/do-not-use-to-join-strings-in-python-f89908307273)