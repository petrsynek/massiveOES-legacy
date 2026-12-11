[← Documentation home](README.md)

# Plotting the fitted spectra for comparison with measurement without the GUI and saving the best fitting simulations

If you cannot use the GUI and need to check the fits you can do it,
for example, in the following way using `matplotlib`.

```python
import massiveOES
import matplotlib.pyplot as plt
import os
import numpy

if not os.path.exists('plots'):
    os.mkdir('plots')

#load previously fitted massiveOES project    
m = massiveOES.MeasuredSpectra.from_json('OH_310nm_surfatron_80Hz_mod_fitted.json')

fig, ax = plt.subplots(1,1)

save_simulated_spectra_as_csv = True

for specname in m.spectra:
    sim_spec = massiveOES.puke_spectrum(m.spectra[specname]['params'], sims = m.simulations)

    if save_simulated_spectra_as_csv:
        numpy.savetxt('plots/' + str(specname) + '.csv', 
                      numpy.array([sim_spec.x, sim_spec.y]).T, delimiter=',')       

    meas_spec = m.get_measured_spectrum(specname)

    ax.plot(meas_spec.x, meas_spec.y, lw=3, color='c')
    ax.plot(sim_spec.x, sim_spec.y, color='b')

    sim_spec_matched, meas_spec = massiveOES.spectrum.match_spectra(sim_spec, meas_spec)
    residuals = sim_spec_matched.y - meas_spec.y 

    offset = max(meas_spec.y) / 10 
    ax.plot(sim_spec_matched.x, residuals-offset, color='k') #shift the residuals line by offset for clarity

    ax.set_xlabel('wavelength [nm]')
    ax.set_ylabel('signal strength [CCD counts]')

    fig.savefig('plots/' + str(specname) + '.png')
    ax.clear()
plt.close(fig)
```

---

*Last updated on the original wiki: 2019-08-09.*
