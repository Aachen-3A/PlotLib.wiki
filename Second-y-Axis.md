=== Get some dummy histograms

To just make a plot you need some dummy histograms, which can be created by this small function:

[source, python]
----
#!/bin/env python

from DukePlotALot import *
import style_class as sc

from rootpy.io import root_open


def main():

    TestFile = root_open('/user/esch/upgrade_studies/results_trigger.root')
    hist1 = TestFile.hMuonTrig.Clone(title='Trigger Rate')

    hist1.fillstyle = '0'
    hist1.fillcolor = 'red'
    hist1.linecolor = 'black'
    hist1.linewidth = 1
    hist1.xaxis.SetTitle('Mass (GeV)')

    TestFile2 = root_open('/user/esch/upgrade_studies/results_Efficiency.root')
    hist2 = TestFile2.hMuonEff.Clone(title='Efficiency')
    hist2.linecolor = 'red'
    hist2.yaxis.SetTitle('Efficiency (%)')

    hist_style = sc.style_container(style = 'CMS', useRoot = False)

    test = plotter(sig = [hist1], hist_axis = [hist2], style=hist_style)
    test.make_plot('bla_plt2.pdf')
    return 42
    
main()
----