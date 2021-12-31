Welcome to the tsqsim wiki!

# Development plan
## Major
- prediction: baseline and advanced
- optimization methods (already coded - just introduce into the project)
- optimization goal interface
- time scale manipulation
- seasonal corrections (before the time scale manipulation!)
- plugin interface
- self defined transforms and scripts
- allow various input formats and guess which one we're dealing with

## Minor
- protect against look-ahead bias
- debugging methods (plot each transformation individually)
- QT app upgrade to QT6 and QCustomPlot 2
- Python plots (robust)
- speed up serialization

# Known bugs
- the "diff" transformation distorts the predictions
