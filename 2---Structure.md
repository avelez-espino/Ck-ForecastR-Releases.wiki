## Basic Design Principles
* roll everything up into an R package
* identical functionality = 1 single function
* very similar functionality = 1 single function with a few options (e.g. type="a")
* all required pieces have to be inputs into the function
* store outputs from each function in a list object that can be used in the next step

## Why use a package structure?
Releasing forecastR as a package has several benefits:
* user has the option to generate forecasts and associated output with command line calls in R.
* guarantee that forecasts will be run using same code that the Shiny app utilizes.
* the functionality is documented with a regular structure.
* code is controlled in a manner that prevents accidental breakage by users.
* code updates are easily rolled out and the user will not have conflicting code versions (as may occur if relying on scripts).
* ease of integration with Shiny app.




