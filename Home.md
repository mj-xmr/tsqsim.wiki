Welcome to the tsqsim wiki!

# Development plan
## Major
- plugin interface (R)
- self defined transforms and scripts
- allow various input formats and guess which one we're dealing with
- ACF & PACF plots
- time scale manipulation
- seasonal corrections (before the time scale manipulation!)
- optimization goal interface

## Done
- prediction: baseline and advanced
- optimization methods. Goal = prediction score
- walk forward validation

## Minor
- protect against look-ahead bias
- debugging methods (plot each transformation individually)
- QT app upgrade to QT6 and QCustomPlot 2
- QT app still hides weekend data
- Python plots (robust)
- speed up serialization

## Done minor
- select between `close / open / high / low` candle data source (currently only using `close`)

# Known bugs
- the "diff" transformation distorts the predictions
- prediction tests in base-lib are broken for now. Need OrderedSeries.
