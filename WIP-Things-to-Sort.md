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

`pgkyl vp_THREE_species_camp_quiet20_10V_unisource-elc_em_10.gkyl`

`interp`

The -1 here selects the last entry along the index (in this case, along the x-axis for position). This is more precise than actually hard-coding a value in meters. 
`select --z0 -1 --z1 32:64`

`pr > elc_em_right_wall_posv.txt`