# BAM-QUANT

## Introduction

The BAM-QUANT package consists of two programs that should help in quantification of X-ray fluorescence datasets: _app2_ and _app3_. I never managed to come up with cleverer names :-) There is also an _app1_, but you may ignore that one safely.

Both _app2_ and _app3_ have distinct goals. The former allows for the generation of a file containing relative X-ray intensities or RXIs (as in X-ray intensities of the unknown sample with respect to the X-ray intensities of the pure-element standards), while the latter is designed to turn these RXIs into the corresponding concentrations.

This will be explained in greater detail in the following sections

## Calculating the relative X-ray intensities (app2)

The workflow followed by _app2_ is represented in the following figure:

![BAM-QUANT flowchart part 1](../wiki/images/bam-quant-flowchart-part1.png)

It assumes that raw X-ray fluorescence data was recorded off a number of samples (S) and pure element standards (P) and subsequently stored in so-called SPE files. These files would then be fitted using AXIL in order to obtain the net-line intensities that will be saved in so-called ASR files. It it important to realize that the quality of the fit will to a large extent determine the accuracy of the eventual quantification results: errors made during the fit will propagate into the concentrations!

The BAM-QUANT package supports the special case that the sample and (some of) the pure element standards are measured at different monochromatic energies. This allows for obtaining a set of net-line intensities (NLIs) of a particular line of a particular element of which the most intense one will be used.

The next step is the preparation of XMI-MSIM input-file(s) that correspond to each used excitation energy. For instructions on how to accomplish this, the reader is kindly referred to the [XMI-MSIM manual](https://github.com/tschoonj/xmimsim/wiki). Important here is that the actual beam intensity does not need to be known (use any value greater than zero) and that otherwise the geometry and detector description including absorbers needs to be as accurate as possible. The composition does not matter, just define any layer as this is required to save the input-file.

Next it is time to launch _app2_ from the command-line. You should get a window similar to the one in the next screenshot:

![app2 introduction page](../wiki/images/app2-page-intro.png)

This is pretty boring so click the _Next_ button...

You should get something like the following screenshot:

![app2 select XMI-MSIM input-files](../wiki/images/app2-select-xmi-msim.png)

This page is used to select the XMI-MSIM input-file(s) you created to describe the experimental conditions. Clicking the small button in the center of the page will fire up a file chooser dialog to do exactly that.

Adding files through the file chooser leads to the filenames being added to the list, along with their excitation energy. You will also notice that the number of pages in the wizard will increase, as pages will be added for the pure element data as well as for the the samples with unknown composition, and this for each excitation energy. In this example I am adding two files, which leads to the following situation:

![app2 select XMI-MSIM input-files after](../wiki/images/app2-select-xmi-msim-after.png)

Excitation files can be delete easily by selecting them in the list and clicking the Backspace button.

When at least one excitation file has been added the _Next_ button becomes sensitive. Clicking it brings you to the _Pure elements_ page for the lowest selected excitation energy (possibly the only one).


