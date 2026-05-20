# _**WIP**_

## Initializing pgkyl

Plotting .gkyl output files can be done directly in the terminal.

First, ensure you are in the gkeyll library.

1. Type `cd gkeyll`

Next, activate the pgkyl framework.

2. Type `conda activate pgkyl`


***


## Selecting a File

Here, the plotting command begins. Always start a pgkyl command with `pgkyl`, then insert the name of the simulation output file that you wish to plot. Your files can be found by typing `ls -lhtr` into the terminal, which lists everything by date and time. These output files will be of the form `name_of_simulation-plottablevalue_frame#.gkyl`. 

The `name_of_simulation` component is set in the `.name =` line in the C code, e.g. `rt_vlasov_poisson_sheath`. 

The `plottablevalue` component is the output that you wish to plot. When using `ls -lhtr`, the list will contain numerous outputs from a _single_ simulation, all starting with the same `name_of_simulation` followed by differing `plottablevalues`. Depending on your simulation setup and computational basis, these plottables can be separated by species (i.e. electron and ion) and can further consist of distributions, fields, moments, etc. For example, selecting the 0th moment (density) of the electron population could look like: `rt_vlasov_poisson_sheath-elc_M0`.

The `frame#` component allows you to select the output frame you wish to analyze. The number of output frames can be set in the C code in the `num_frames` line. Frames are snapshots of the simulation solutions in time. If you define 10 frames, the code will output 10 versions of the simulation solutions at 10 equally spaced points in time (plus a 0th frame - the initial condition). As such, plotting at the 1st frame may show early evolution of the plasma, while plotting at the 10th (final) frame will show the final state of the plasma. Plotting the final frame of the aforementioned example code may look like: `rt_vlasov_poisson_sheath-elc_M0_10.gkyl`.

Once you've selected a file, type it after `pgkyl`. Next, select the actions you wish to enact on that .gkyl output file. These actions can be stacked, but some nuances pertaining to order will be explained shortly.


***

## Plot Commands

The most basic and critical plotting actions are `interpolate` (often shortened to `interp`) and `plot` (shortened to `pl`). Gkeyll uses a discontinuous Galerkin (DG) scheme to quantitatively solve plasma physics problems by solving for numerous modal coefficients. Each mode order contains different groups of information: 

c0 = lowest order / average-like mode

c1 = first higher-order / slope-like mode

c2 = next higher-order / curvature-like mode

and so on. For a 1x1v case (1-dimension in physical space, 1-dimension in velocity space) using the Vlasov-Poisson solver, each .gkyl file has 8 modes: c0 through c7. This means that each computational cell contains 8 components, all stored separately. If you were to plot a .gkyl file without first interpolating the modes, you would see numerous separate plots each labelled with their respective c0, c1, c2, etc. component number. To reintegrate these separate components, the `interp` command is used, which interpolates them into one plot. Ordering requires inserting `interp` before `plot`, because pgkyl reads plot-like commands as the final execution command, and everything after is ignored (more to be explained later).

Typing directly into the terminal, interpolation and plotting can be written as:

3. Type `pgkyl your_file_name.gkyl interp plot`

Adding `-m` to the end after `plot` acts as a modifier to the `plot` command and plots multiple files onto the same plot.


***


## More `plot` Modifiers:
For a full list of plotting commands, type `pgkyl plot -h` directly into the terminal. A list will pop up consisting of two columns: the left column shows the pgkyl commands in the format `--command` or `-command`, while the right column briefly explains the function. These pgkyl plotting commands can be used by inserting them after `plot`.

e.g. `pgkyl __.gkyl interp pl -m`

I believe `-f0` sets both multiple plotted distributions to the same colorbar.

## Evaluating:

`pgkyl __.gkyl __.gkyl ev 'f[0] f[1] +' interp pl` with the sign changing within the quotes for different functions.

Add `ev 'f grad -1 *'` after `interp` but before `pl` to turn -field.gkyl from potential to field strength (V/m).

`pgkyl  __1.gkyl  __2.gkyl  ev 'f[0] f[1] +' interp  plot  write  -m  gkyl  -f  sum.gkyl` writes a new file for the evaluated files. This may be a deprecated format.
 

***


## Selecting sections:

`pgkyl __.gkyl select --z0 0.009 interp pl --zmax 3.5` selects the slice on z0 right at 0.009 (on x-axis). `--zmax` limits the ...colorbar?

These commands can be stacked with max, min, select on all axes (z, y, z).


***


## Animation:

`pgkyl __{1..n}.gkyl interp anim` where n is end frame of animation. This syntax allows for animation beyond integer 9.  

