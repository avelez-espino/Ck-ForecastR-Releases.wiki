
**EARLY DRAFT FOR DISCUSSION**

## Basic Design Principles
* roll everything up into an R package
* identical functionality = 1 single function
* very similar functionality = 1 single function with a few options (e.g. type="a")
* all required pieces have to be inputs into the function
* store outputs from each function in a list object that can be used in the next step

## Why use a package structure?

*MF to include details*

* benefit of using "package-like structure"
* high-level overview of how things had to be rearranged
* summary of "removing environments" (why we decided to do this, how its being done)

## Package Illustration

### Do a Single Forecast
Source the code
> source("../R/3c_HelperFunctions_ModelSetup.R")

> source.modules("../R/")

Read in a data file and prepare the data for *ForecastR*
> samplefile.withage <- read.csv("../inst/extdata/SampleFile_WithAge.csv")

> sample.dat <-  prepData(samplefile.withage,out.labels="v2")

Fit a model and calculate a forecast

> sample.fit.arima <- fitModel(model= "TimeSeriesArima", data = sample.dat$data, settings = 
> list(BoxCox=FALSE),tracing=FALSE)

> fc.out <- calcFC(fit.obj= sample.fit.arima,data = sample.dat$data, fc.yr= 2018,  
>		 settings = list(BoxCox=FALSE), tracing=TRUE)	


### Run Multiple Forecasts and Compare their Performance
Read in the data
> data.use <- read.csv("../inst/extdata/SampleFile_WithAge.csv")  # read in raw data

> settings.use <- list(Naive1 = list(model.type="Naive",settings=list(avg.yrs=1)),
>				Naive3 = list(model.type="Naive",settings=list(avg.yrs=3)),
>				Naive5 = list(model.type="Naive",settings=list(avg.yrs=5)),
>				SibRegSimple = list(model.type="SibRegSimple",settings=NULL),
>				SibRegLogPower =  list(model.type="SibRegLogPower",settings=NULL),
>				SibRegKalman =  list(model.type="SibRegKalman",settings=NULL),
>				TimeSeriesArimaBC = list(model.type="TimeSeriesArima",settings=list(BoxCox=TRUE)),
>				TimeSeriesArimaNoBC = list(model.type="TimeSeriesArima",settings=list(BoxCox=FALSE)),
>				TimeSeriesExpSmoothBC = list(model.type="TimeSeriesExpSmooth",settings=list(BoxCox=TRUE)),
>				TimeSeriesExpSmoothNoBC = list(model.type="TimeSeriesExpSmooth",settings=list(BoxCox=FALSE))
>				)


Run all these forecasts and do retrospective test for each
> multiresults.retro <- multiFC(data.file=data.use,settings.list=settings.use,
>						do.retro=TRUE,do.boot=FALSE,out.type="short",
>						retro.min.yrs=15,tracing=FALSE)

Do the ranking (using the first of the alternative retrospective summaries)

> pm.array.use <- multiresults.retro$retro.pm[[1]]

> ranking.out <- rankModels(dat = pm.array.use,columnToRank=ranking.pm.use, relative.bol=TRUE)

## Key Functions


