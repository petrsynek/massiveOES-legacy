[← Documentation home](README.md)

# Creating a MeasuredSpectra instance from your data

The most important unit of massiveOES is the `MeasuredSpectra` class.
First, let us shortly describe its structure, looking at the diagram below:

![MeasuredSpectra_diagram.png](images/MeasuredSpectra_diagram.png)

The `MeasuredSpectra` object contains some attributes relevant for those who want to keep track of important experimental information, such as the name of the source file (as saved by the spectrometer), time and date of the measurement, number of accumulations etc. Its most important attribute, however, is the orderedDict named `spectra` - here all the evaluated data and later also all the fit results are stored.

To create an instance, you can do the following:

```python
from collections import OrderedDict
import massiveOES

#create an empty OrderedDict for your spectra
my_spectra = OrderedDict()

#keys are here for your later reference. Here, you can store your 
#notes to the experiment, e.g. where this spectrum was measured
#or what was the timing. You must supply this yourself.
for key in keys:
    my_spectra[key] = {'spectrum': some_data_in_form_of_1D_numpy_array}
    #just make sure, the keys are correctly assigned to data

m = massiveOES.MeasuredSpectra(spectra = my_spectra)
```

And that's it, now you have the MeasuredSpectra instance and can use all its methods.

You may wish to specify some first estimates of the parameters. In that case, modify the last line above:

```python
m = massiveOES.MeasuredSpectra(spectra = my_spectra, wavelengths=[306, 0.03, 0], slitf_gauss = 0.02)
```

Here, we have specified also our first estimates of starting wavelength (306 nm), the wavelength step between pixels (0.03 nm/pixel) and the quadratic correction (0 nm/pixel**2) and the gaussian "broadening" of the observed spectral lines (instrumental broadening is, of course, included).

Afterwards, to access the data stored in MeasuredSpectra, do the following:

```python
spec = m.measured_Spectra_for_fit(key)
```

where `key` is one of the keys you have specified earlier.

---

*Last updated on the original wiki: 2019-11-11.*
