This is a collection of odds and ends from pgkyl commands that I have yet to fully write up in wiki-form, but also want to archive. I will eventually get around to properly explaining these.


***


## Species Energies at the Wall

Getting wall energy:
> 1. Interpolate
> 2. Select for x-dir at wall (+/- 0.05)
> 3. Select for v-dir 32-64 for positive, right-going / 0-32 for negative, left-going.
> 4. Gives array of wall-adjacent xv pairs - # of particles in each velocity bucket.
> 5. Calculate contribution of particles in each velocity bucket to wall flux.
> 6. Fast electrons hit the wall more frequently, so goes as v x f.
> 7. Plug these v’s into kinetic energy in eV – flux rate with each electron contributing a kinetic energy to wall.
> 8. Now we have flux (# hitting wall) and power (energy hitting wall).
> 9. Average energy = power/flux in J, divide by e for eV.
