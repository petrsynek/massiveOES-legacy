[← Documentation home](README.md)

# How massiveOES calculates emission spectra

In the [`data`](../massiveOES/data) subdirectory, databases with spectral information are stored -- one file for each electronic transition. Among others, rotational line positions and emission coefficients A (in s$`^{-1}`$). Also entries for the upper states are available. Here, mainly the potential energy of each state is important to calculate the Boltzmann fractions for given temperature. When you ask massiveOES to calculate a theoretical spectrum, it takes the ($`\lambda`$, A) pairs of interst (i.e. wavelength $`\lambda`$ of the line in the desired range), where $`\lambda`$ will be used as x-axis and A coefficents will be there for the y-axis. This is done in [spec_pandas.py](../massiveOES/spec_pandas.py), method `SpecDB.get_table_from_DB()`. Then, the Boltzman fractions $`f_B`$ are calculated in `SpecDB.get_spectrum()` as

```math
f_B (T_{rot}, T_{vib}, J', v', \alpha') = \frac{(2\,J'+1)\,\exp \left (-\frac{E_v}{k_B\,T_{vib}} - \frac{E_J}{k_B\,T_{rot}} \right)}{Q(T_{rot}, T_{vib})}
```

```math
Q(T_{rot}, T_{vib}) =\sum \limits _{J', v', \alpha'} (2\,J' + 1)\, \exp \left (-\frac{E_v}{k_B\,T_{vib}} - \frac{E_J}{k_B\,T_{rot}} \right),
```

where $`J'`$ is the quantum number describing the total molecular angular momentum apart from the electronic spin. Sometimes it is called simply 'rotational quantum number', as it varies with rotational states, but it should be made clear that *J'* contains also the electronic quantum number $`\Lambda`$. $`v'`$ is the vibrational quantum number, $`\alpha'`$ is the fine structure component that needs to be distinguished for multiplets. The Boltzmann fraction is divided by $`Q(T_{rot}, T_{vib})`$ to ensure that $`\sum f_B = 1`$. This is where the $`T_{rot}`$ and $`T_{vib}`$ from the GUI come in.
$`E_v`$ is the potential energy of the upper vibrational state that may include also the electronic energy (depends on the database, but we usually include it). $`E_J`$ is the total energy of the upper state without the vibrational and electronic component. In other words, $`E_J`$ is the energy of molecular rotation and all fine-structure splitting effects.

> [!WARNING]
> When $`Q(T_{rot}, T_{vib})`$ is calculated, only $`E_J, E_v`$ values that **are included in the database** are used for calculation. For some experiments with unusually high $`T_{vib}`$, this may be insufficient. For some molecular transitions affected by pre-dissociation, the energies of the upper states may not be known (e.g. N$`_2`$ (C, $`v'\geq 4`$)). If you care about the "intensity" parameter of the fit (i.e. the relative concentration of the radiative state), you should always make sure that the Boltzmann fraction of the states not included in the database is negligible!

The y-axis of the spectrum is then calculated as

```math
f_B(T_{rot}, T_{vib})\, A^{J', v', \alpha'} _{J'', v'', \alpha''}.
```

> [!NOTE]
> The above expression leads to *photon flux*, not to *intensity* in W/m$`^{2}`$. If you want the intensity, you should calculate it as $`f_B(T_{rot}, T_{vib})\, A^{J', v', \alpha'} _{J'', v'', \alpha''}\,h\,\nu^{J', v', \alpha'} _{J'', v'', \alpha''}`$. The GUI does not allow to calculate intensity, which should be taken into account when performing spectral sensitivity calibration of your measurements.  The massiveOES library partially supports intensity calculation, see `specDB.get_spectrum()` and the key-word argument `y` with possible values `photon_flux` (default) and `intensity`. In the latter case, the y axis is simply multiplied by the wavenumber in cm$`^{-1}`$, so it works relatively, but the units should be adjusted to get absolute results correctly.

The result of this is a `numpy` array with the wavelength values in the zeroth column (x-axis) and the "line height" values in the first column (y-axis).

Until now, the 'intensity' parameter from the GUI was not used. It appears at this moment, when the y-axis for each electronic transition is multiplied by it, see [spec_pandas.py](../massiveOES/spec_pandas.py), `puke_spectrum()` function at the very bottom of the file. This is performed iteratively for all loaded electronic transitions and all obtained lines are arranged into single `numpy` array.

Up to now, the *numpy* array with the spectrum is not equidistant because it contains points only at the spectral position where there are lines. This is changed by calling `refine_mesh()` method that pads the array with zeros and makes it equidistant with default spectral step of 1e-3 nm. If more lines fall into the same 'pixel', their heights are summed.

Further, the lines are blurred by `Spectrum.convolve_with_slit_function()` method, where Gaussian and Lorentzian HWHM's from the GUI are used. Here, a Voigt profile is calculated and the spectrum is simply convolved with it.

> [!NOTE]
> The function that is used for the Voigt profile calculation (`Voigt()` from [spectrum.py](../massiveOES/spectrum.py)) is super fast, but it may exaggerate the Voigt profile width in the extreme case when Voigt profile width should be smaller than the wavelength step.

Also we proces the spectrum to match the results which you will get when using real spectrometer. For start we assume you are using some sort of (I)CCD camera to measure spectral profile. Each pixel represent one point and distance between pixels corresponds to spectral distance (called 'wavelength step' in the GUI and $`\Delta \lambda`$ further in this text).
So each pixel 'bins' all the photons in spectral range $`\lambda_i`$ to $`\lambda_{i+1}`$ with width of $`\Delta \lambda`$. As this is done every time new spectra is calculated we needed really fast solution to this problem. The fastes method to solve this problem we found was to convolve profile obtained so far by rectangular profile of unit height and with width $`\Delta \lambda`$ and then use only the points located at $`\lambda_i + 1/2 \Delta \lambda`$.

> [!NOTE]
> Here we sacrificed another piece of precision to reach higher speed. To match the wavelength axes of the measurement with the simulations, we often need to use also quadratic correction. This is completely neglected here and the spectral step is considered uniform for the sake of binning.

> [!WARNING]
> If you use the combination of photomultiplier tube + wavelength scanning by non-uniform spectral steps to measure the spectra, the whole concept of wavelength matching and selection will probably collapse. In such case, do not use the GUI as is.

Anyway, massiveOES is open source, so you are encouraged to make the necessary changes yourself.

---

*Last updated on the original wiki: 2017-11-16.*
