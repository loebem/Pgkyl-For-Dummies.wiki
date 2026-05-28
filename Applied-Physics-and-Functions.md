This is a collection of odds and ends from pgkyl commands that I have yet to fully write up in wiki-form, but also want to archive. I will eventually get around to properly explaining these.


***


# Species Energies at the Wall

Getting wall energy:
> 1. Interpolate.
> 2. Select for x-dir at wall.
> 3. Select for v-dir: middle-max for positive, right-going / 0-middle for negative, left-going.
> 4. Gives array of wall-adjacent xv pairs - # of particles in each velocity bucket.
> 5. Calculate contribution of particles in each velocity bucket to wall flux.
> 6. Fast electrons hit the wall more frequently, so goes as v x f.
> 7. Plug these v’s into kinetic energy in eV – flux rate with each electron contributing a kinetic energy to wall.
> 8. Now we have flux (# hitting wall) and power (energy hitting wall).
> 9. Average energy = power/flux in J, divide by e for eV.

### Bash Commands to Acquire the Wall Dataset

The following three lines of code should be all entered into the terminal together in one line, but I am breaking it up here for conceptual clarity.

First, call the file and interpolate it.

`pgkyl vp_THREE_species_camp_quiet20_10V_unisource-elc_em_10.gkyl interp`

Next, add wall-selection info. The -1 value for z0 selects the last entry along the index (in this case, along the x-axis for position). Same logic: 0 would be the first point. This is more precise than actually hard-coding a value in meters. The 32:64 range for z1 selects the positive half of the velocity space extent (values will change with your specific simulation parameters - set to Nvx). So this selects for right-going, positive velocities. Left-going, negative velocities would range from 0:32.

`select --z0 -1 --z1 32:64`

Finally, print the wall-data. `pr` prints the active dataset to the terminal, and the carrot (>) is bash syntax to redirect the printout to a file which you can then name immediately after. This file is useful for inserting into python or another math language so you can more easily process the dataset values.

`pr > elc_em_right_wall_posv.txt`