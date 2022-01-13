Welcome to the tsqsim wiki!

# Development plan
## Major
- optimization methods (already coded - just introduce into the project)
- optimization goal interface
- plugin interface
- self defined transforms and scripts
- allow various input formats and guess which one we're dealing with
- ACF & PACF plots
- time scale manipulation
- seasonal corrections (before the time scale manipulation!)

## Done:
- prediction: baseline and advanced

## Minor
- protect against look-ahead bias
- select between `close / open / high / low` candle data source (currently only using `close`)
- debugging methods (plot each transformation individually)
- QT app upgrade to QT6 and QCustomPlot 2
- QT app still hides weekend data
- Python plots (robust)
- speed up serialization


# Known bugs
- the "diff" transformation distorts the predictions
- prediction tests in base-lib are broken for now. Need OrderedSeries.
