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

## Using the Package to Streamline Workflow (*For R Users*)
The package contains code for fitting alternative models, calculating forecasts, and creating diagnostic plots. Users familiar with R can set up efficient custom scripts. For example, loop through a large number of input files (stocks), and  for each input file:
- apply a standard set of models,
- compare their performance,
- do the model ranking, and 
- present a forecast based on the best model. 

See sample code [here](https://github.com/avelez-espino/Ck-ForecastR-Releases/wiki/4-Using-the-ForecastR-Package))

## Using the App to Explore Model Settings (*For Everybody*)
The App is an interface to the functions in the package, letting users load in an input file, then:
- explore individual models and alternative assumptions (e.g. see how the forecast change when including/excluding the BoxCox transformation for time series models)
- Compare the retrospective performance of alternative models
- save individual result tables as *.csv files
- print diagnostic plots
- generate various reports (pdf or word)


For detailed instructions, see the [App Wiki Page](https://github.com/avelez-espino/Ck-ForecastR-Releases/wiki/3-Using-the-ForecastR-App)






