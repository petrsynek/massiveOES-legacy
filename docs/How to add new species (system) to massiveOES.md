[← Documentation home](README.md)

# Where massiveOES looks for data

All the spectral data are stored in [`massiveOES/data/*.db`](../massiveOES/data) files. These are SQLite databases and you can easily browse them e.g. with [SQLite Browser](https://sqlitebrowser.org/). When you want to add another species (or rather electronic transition), massiveOES checks the `data` directory for `*.db` files and offers you these as a list for selection.

# How to add a new spectral database to massiveOES

When you have a `*.db` file, just copy it into the `massiveOES/data/` directory. It's really that simple.

# How to create a new spectral database

This is the hard part. Bad news - there's no universal strategy. Even we had to use a different approach for each of the species that you have in this repository.

## How to organize the data in the .*db file

Let's start with the easier part. You need to provide a table for `upper_states` and another one for line positions and transition probabilities (`lines`). The Tables are linked via the upper state `id` - this is called a relational database.

In the `upper_states` table, massiveOES is looking for rotational quantum number `J`, rotational energy `E_J` and vibrational energy `E_v`. Both energies are in inverse centimeters. If you expected something more intuitive like eV, we are sorry. Blame the old spectroscopits.

In the `lines` table, you need to specify the `air_wavelength`, `vacuum_wavelength`, transition probability `A` and the `id` of the respective upper state in the field `upper_state`.

## How to find/calculate all the spectral data

Read papers, ask your more experienced colleagues, do careful experiments with expensive equipment and fit your observations using [PGOPHER](https://pgopher.chm.bris.ac.uk/)... This is the actual work and it's pretty hard. But who else could do it if not you?

## How to check if the newly created database is correct

Did you really think we had an answer? No, really, this is almost equally hard as the point above. Plan careful experiments with cross validation. Use your scientific brain, work hard and invite others to help you. Creating a new spectral database can be crucial for future research and you can gain some respect in the community for sharing it, so it's work the effort, right?

---

*Last updated on the original wiki: 2025-01-10.*
