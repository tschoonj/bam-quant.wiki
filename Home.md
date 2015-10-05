# BAM-QUANT

## Introduction

The BAM-QUANT package consists of two programs that should help in quantification of X-ray fluorescence datasets: _app2_ and _app3_. I never managed to come up with cleverer names :-) There is also an _app1_, but you may ignore that one safely.

Both _app2_ and _app3_ have distinct goals. The former allows for the generation of a file containing relative X-ray intensities or RXIs (as in X-ray intensities of the unknown sample with respect to the X-ray intensities of the pure-element standards), while the latter is designed to turn these RXIs into the corresponding concentrations.

This will be explained in greater detail in the following sections

## Calculating the relative X-ray intensities (app2)

The workflow followed by _app2_ is represented in the following figure:

![BAM-QUANT flowchart part 1](wiki/images/bam-quant-flowchart-part1.png)

It assumes that raw X-ray fluorescence data was recorded off a number of samples (S) and pure element standards (P) and subsequently stored in so-called SPE files. These files would then be fitted using AXIL in order to obtain the net-line intensities that will be saved in so-called ASR files. It it important to realize that the quality of the fit will to a large extent determine the accuracy of the eventual quantification results: errors made during the fit will propagate into the concentrations!

The BAM-QUANT package supports the special case that the sample and (some of) the pure element standards are measured at different monochromatic energies. This allows for obtaining a set of net-line intensities (NLIs) of a particular line of a particular element of which the most intense one will be used.

The next step is the preparation of XMI-MSIM input-file(s) that correspond to each used excitation energy. For instructions on how to accomplish this, the reader is kindly referred to the [XMI-MSIM manual](https://github.com/tschoonj/xmimsim/wiki). Important here is that the actual beam intensity does not need to be known (use any value greater than zero) and that otherwise the geometry and detector description including absorbers needs to be as accurate as possible. The composition does not matter, just define any layer as this is required to save the input-file.

Next it is time to launch _app2_ from the command-line. You should get a window similar to the one in the next screenshot:

![app2 introduction page](wiki/images/app2-page-intro.png)

This is pretty boring so click the _Next_ button...

You should get something like the following screenshot:

![app2 select XMI-MSIM input-files](wiki/images/app2-select-xmi-msim.png)

This page is used to select the XMI-MSIM input-file(s) you created to describe the experimental conditions. Clicking the small button in the center of the page will fire up a file chooser dialog to do exactly that.

Adding files through the file chooser leads to the filenames being added to the list, along with their excitation energy. You will also notice that the number of pages in the wizard will increase, as pages will be added for the pure element data as well as for the the samples with unknown composition, and this for each excitation energy. In this example I am adding two files, which leads to the following situation:

![app2 select XMI-MSIM input-files after](wiki/images/app2-select-xmi-msim-after.png)

Excitation files can be delete easily by selecting them in the list and clicking the Backspace button.

When at least one excitation file has been added the _Next_ button becomes sensitive. Clicking it brings you to the _Pure elements_ page for the lowest selected excitation energy (possibly the only one).

Using the open button in the center of the screen, select the ASR files corresponding to the excitation energy.
The software will check if the files contain data for a single XRF line: if they do not an error message will be shown per unacceptable file. In case the pure element standards were measured with either an additional absorber or one less absorber in the beampath beyond the ionization chamber, compared to the samples with unknown composition, the normalization factor will need scaling based on the Lambert-Beer equation. If this is not necessary (preferably it is not in order not to introduce an additional source of error...), leave it to 1. 

You should obtain a situation similar to the following screenshot:

![app2 select ASR files pure elements](wiki/images/app2-select-pure-asr.png)

If you selected multiple XMI-MSIM input-files on the previous page, clicking _Next_ will then take you the pure element pages where you will be requested to repeat the same task: select the ASR files corresponding to the pure element measurements at the currently selected excitation energy.

Afterwards, click the _Next_ button and proceed to the next page where you will be selecting the ASR files of the samples with unknown composition. Similar as before, click the open button in the center of the window to launch the file chooser dialog that will allow you to select the ASR files of the samples with unknown composition at the lowest excitation energy. You will get something similar to:

![app2 select ASR files samples](wiki/images/app2-select-sample-asr.png)

The list will show you the index of each file, the elements present in the ASR file, and the filename.

In case there are multiple excitation energies, the following pages will ask you to repeat this action for each energy. Important here is to ensure that the file order matches everywhere: the same sample should have the same index everywhere! If necessary, drag and drop a line in the list to reorder. Deleting lines is possible using the backspace.

When all ASR files have been selected for all excitation energies, clicking _Next_ will take you to the _Samples summary_ page.

Here you will be kindly asked to provide additional information about the samples with unknown composition. The first column contains again the sample index, matching those from the previous page(s) where you were requested to select the ASR files of the samples. The other columns contain the density, thickness and a matrix as well as column used to determine whether or not the product of density and thickness will be considered fixed or not.
Make your changes by either clicking on a value of the density or thickness, toggling or double-clicking the matrix contents.
The latter will pop a dialog up, allowing you to type in a chemical formula, select a compound from the NIST database or choose no matrix. When using either of the first two options, the matrix is not allowed to contain elements that are also present in the sample ASR files. If no matrix is selected (the default), the quantification later on will assume that the sum of all concentrations of all elements in the ASR files of the sample is 100 %.

If you would like to set the same value for several samples at once, select a number of rows and use one the 4 buttons below to set the options for all at once.

The _Next_ button will become sensitive only when valid values were found for the density and thickness, which means values greater than 0.

So you may end up with something in the summary like the following screenshot:

![app2 samples summary](wiki/images/app2-samples-summary.png)

The next page has been designed to allow for the simulation of RXIs for elements that were not among the pure element standards. So in case all elements in the samples ASR files have their counterparts among the pure elements, you will be able to click _Next_ and proceed.

However in most cases, some work will need to be done here. You will notice three states among the checkboxes: empty meaning that element is not present among the samples with unknown composition so there is not need to produce a simulated RXI. Checked but unsensitive means that the element has no corresponding pure element measurement and therefore needs to be simulated. Checked and sensitive means that the element is present in both pure elements and samples. In this last case the element, if checked will be used to approximate the RXI of elements that are not among the pure element list.

I recommend that you check only a few elements as close as possible to the element(s) that need a simulated RXI. Also keep in mind that there may be both K&alpha; and L&alpha; lines among the list: hover your mouse over a checkbox to see what you are dealing with. For a given excitation energy, the K&alpha; and L&alpha; RXIs will be interpolated separately in order to minimize the errors associated with this. So if for example there is no need to calculate L&alpha; RXI's just disable them all.

This needs to be repeated for each column, meaning each different excitation energy.

Afterwards click the _Play_ button to start the Monte Carlo simulations.

During the simulations, expect a state as shown in this screenshot:

![app2 simulate](wiki/images/app2-simulate.png)

Afterwards, assuming the simulations ran fine, the _Next_ button should become sensitive again, allowing you to proceed to the next page where you will be able to select the name of the file in which your results will be stored. Just click the button with the arrow to launch a filechooser dialog. Afterwards you should get a screenshot like the following one:

![app2 save the RXI data](wiki/images/app2-save-rxi.png)

Last thing to do here is click _Next_ to go to the last page of the wizard where you will need to click _Apply_ to write to the RXI file and close the wizard.

## Getting the concentrations (app3)

The conversion of the RXIs into concentrations is done using the command-line program _app3_. 
This is shown in the following figure:

![BAM-QUANT flowchart part 2](wiki/images/bam-quant-flowchart-part2.png)

It has the same options as the _xmimsim_ program has to offer, and one of its own: _--convergence-threshold=VAL_, which sets the convergence criterium for the relative difference between simulated and experimental RXIs. The default value is 1%.

Useful options from XMI-MSIM here are _--verbose_ for verbose output, _--enable-opencl_ for activating the OpenCL plug-in during the solid angle grid calculations.

So in order to run _app3_, you will need to type in something like:

````
app3 --verbose --enable-opencl my-rxi-file.rxi my-results.results
````

The _my-results.results_ file will contain a concatenation of all the XMI-MSIM output-files of all samples you quantified. This is probably a lot more information that you will need. In order to extract the concentrations, use the utility called `xmso-all2csv`:

````
xmso-all2csv my-results.results my-results.csv
````

which will produce a CSV file with the information that you need.

That's it!
