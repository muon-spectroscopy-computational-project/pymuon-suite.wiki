## Intro

`pymuon-suite` is a suite of command line tools designed to help with doing computational science for muon spectroscopy, specifically when involving positively charged muons. In particular, `pymuon-suite` is designed to help answer questions such as:

* what are the optimal stopping sites for a muon in a certain crystalline solid?  
* what are the effects of quantum delocalisation on the hyperfine coupling of the muon?

To this end, `pymuon-suite` has a number of scripts that will help you automate tasks that would otherwise be very long, difficult and/or error prone to carry out by hand. However it must be stressed that `pymuon-suite` is *not*:

* a quantum chemistry software. `pymuon-suite` does not provide any internal way of computing the energies or forces between atoms; instead, it relies on external tools such as [CASTEP](http://www.castep.org/) or [DFTB+](https://dftbplus.org/) to do that;
* a simulation tool for muon spin spectroscopy experiment. If that's what you're looking for, check out [muspinsim](https://github.com/stur86/muspinsim) or Mantid's [QUANTUM](https://www.isis.stfc.ac.uk/Pages/Muons-Downloads.aspx) instead;
* a tool to compute the energy levels or X-ray emissions for negatively charged muons. If that's what you need, check out [mudirac](https://github.com/muon-spectroscopy-computational-project/mudirac) instead;
* a Graphical User Interface tool (though one is in development).