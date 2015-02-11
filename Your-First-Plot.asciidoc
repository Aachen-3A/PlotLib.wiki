== Your first plot

To just make a plot you need some dummy histograms, which can be created by this small function:
[source, python]
----
#!/bin/env python

def create_test_histos():
    # set the random seed
    ROOT.gRandom.SetSeed(42)
    np.random.seed(42)

    # signal distribution
    signal = 126 + 10 * np.random.randn(1000)
    signal_obs = 126 + 10 * np.random.randn(1000)

    # create histograms
    h1 = Hist(30, 40, 200, title='Background', markersize=0)
    h2 = h1.Clone(title='Signal')
    h3 = h1.Clone(title='Data')
    h4 = h1.Clone(title='Systematics')

    # fill the histograms with our distributions
    h1.FillRandom('landau', 10000)
    h4.FillRandom('landau', 10000)
    h4.Scale(1.1)
    h4.Add(h1,-1)
    h4.Divide(h1)
    map(h2.Fill, signal)
    h3.FillRandom('landau', 10000)
    map(h3.Fill, signal_obs)

    return h1, h2, h3, h4
----