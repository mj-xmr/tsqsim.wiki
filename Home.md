Welcome to the tsqsim wiki!

# Development plan
## Major
- protect against look-ahead bias
- generate alternative scenarios
- plugin interface (R)
- self defined transforms and scripts
- allow various input formats and guess which one we're dealing with
- ACF & PACF plots
- time scale manipulation
- seasonal corrections (before the time scale manipulation!)
- optimization goal interface

## Done
- protect against look-ahead bias: done for IPredictor. Needs work for XForm.
- prediction: baseline and advanced
- optimization methods. Goal = prediction score
- walk forward validation
- R integration

## Minor
- debugging methods (plot each transformation individually)
- QT app upgrade to QT6 and QCustomPlot 2
- QT app still hides weekend data
- Python plots (robust)
- speed up serialization

## Done minor
- select between `close / open / high / low` candle data source (instead of only `close`)

# Known bugs
- the "diff" transformation distorts the predictions
