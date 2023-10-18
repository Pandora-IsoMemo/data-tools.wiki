The Pandora-IsoMemo repositories contain several R Shiny apps. Many of the apps offer data modelling using different modelling approaches.
It became very useful be able 
- to store model results after modelling, and 
- to upload the model results at a later time in a new session

In order to add this functionality to different Shiny apps, we developed helper modules that can be applied across the apps.
The next sections will present the modules these helper modules: `downloadModel` and `importData` from our R package `DataTools`.

## Store model objects with the module `downloadModel`
This module (1) is used e.g. in the [BMSC App](https://isomemoapp.com/app/bmsc-beta):

![image](https://github.com/Pandora-IsoMemo/data-tools/assets/16759098/6df89a3e-16d6-4b20-abf9-568ecee105e3)

The user is able to add some notes that describe the model to be saved. Additionally, there is the option to save model inputs and data without any model results by using the checkbox. Clicking the _Download_ button triggers the download of a `.zip` file. However, dependent on the app in use, the file extension [differs](https://github.com/Pandora-IsoMemo/data-tools/issues/50#issue-1749613118), e.g. `.bmsc` for the BMSC app.

### The UI function `downloadModelUI()`
The UI function defines the design of the user input of this module. The UI function can be called [with](https://github.com/Pandora-IsoMemo/bmsc-app/blob/06fc620c00c05231416331748dcae342dfee868d/R/03-modelEstimation.R#L15C27-L15C40):
```R
  downloadModelUI(id = ns("modelDownload"), label = "Download Model")
```
Following parameters are [available](https://github.com/Pandora-IsoMemo/data-tools/blob/6cf0e9d186429674a64961034f813043285628cb/R/02-downAndUpload.R#L110):
```R
#' @param id id of module
#' @param title title of module
#' @param label button label
#' @param width width of inputs in percent
```
Following parameters do have default values and can be specified optionally:
```R
title = NULL, 
label = "Download", 
width = NULL
```
### The server function `downloadModelServer()`

The server function defines the logic to download a model object. It is called e.g. [with](https://github.com/Pandora-IsoMemo/bmsc-app/blob/06fc620c00c05231416331748dcae342dfee868d/R/03-modelEstimation.R#L134-L142):
```R
  modelNotes <- reactiveVal()
  downloadModelServer(id = "modelDownload",
                      dat = data,
                      inputs = input,
                      model = model,
                      rPackageName = "BMSCApp",
                      fileExtension = "bmsc",
                      helpHTML = getHelp(id = ""),
                      modelNotes = modelNotes,
                      triggerUpdate = reactive(TRUE))
```
Following parameters are [available](https://github.com/Pandora-IsoMemo/data-tools/blob/6cf0e9d186429674a64961034f813043285628cb/R/02-downAndUpload.R#L142):
```R
#' @param id namespace id
#' @param dat (reactive) user data
```
- `data` can be either 
  - a reactive expression defined with: `data <- reactive({ some expression })`, or
  - a reactive value defined with: `data <- reactiveVal()` and updated with new values at some point
```R
#' @param inputs (reactiveValues) reactiveValues list of user inputs, in most cases just the list of reactive values: "input"
#' @param model (reactive) model output object
```
- `model` can be either 
  - a reactive expression defined with: `model <- reactive({ some expression })`, or
  - a reactive value defined with: `model <- reactiveVal()` and updated with new values at some point
```R
#' @param rPackageName (character) name of the package (as in the description file) in which this
#'  module is applied, e.g. "BMSCApp"
```
- together with the `packageVersion` this value is stored inside the model object in order to identify the source of the download
```R
#' @param subFolder (character) (optional) subfolder containing loadable .zip files
#' @param fileExtension (character) (optional) app specific file extension, e.g. "resources",
#'  "bpred", "bmsc"
#' @param helpHTML content of help function
#' @param modelNotes (reactive) notes regarding the object to be saved and displayed when uploaded
```
- `modelNotes` is in most cases a reactive value defined with: `model <- reactiveVal()`, that can be updated with new values when a model was imported
```R
#' @param triggerUpdate (reactive) trigger the update of the "Notes" text input. Useful, when
#'  applying this module inside a modal window. (DEPRECATED, will be removed in the future)
#' @param onlySettings (logical) if TRUE allow only download of user inputs and user data. This makes sence if model output is in general to large for download.
#' @param compress a logical specifying whether saving to a named file is to use "gzip" compression,
#'  or one of "gzip", "bzip2" or "xz" to indicate the type of compression to be used. Ignored if
#'  file is a connection.
#' @param compressionLevel A number between 1 and 9. 9 compresses best, but it also takes the
#'  longest.
```
Following parameters do have default values and can be specified optionally:
```R
           subFolder = NULL,
           fileExtension = "zip",
           helpHTML = "",
           modelNotes = reactive(""),
           triggerUpdate = reactive(TRUE),
           onlySettings = FALSE,
           compress = TRUE,
           compressionLevel = 9
```

## Import model objects with the module `importData`
This module (1) is used e.g. in the [BMSC App](https://isomemoapp.com/app/bmsc-beta):

![image](https://github.com/Pandora-IsoMemo/data-tools/assets/16759098/aeaeef94-92c3-4e25-b975-e714c0f17764)

After clicking the button "Import Model" a pop-up window opens to select the source of the import (2). Possible sources are:
- _Pandora Platform_
- _File_
- _Url_
- _Online Model_

### The UI function `importDataUI()`
The UI function defines the design of the user input of this module. The UI function can be called [with](https://github.com/Pandora-IsoMemo/bmsc-app/blob/06fc620c00c05231416331748dcae342dfee868d/R/03-modelEstimation.R#L13C7-L13C62):
```R
importDataUI(id = ns("modelImport"), label = "Import Model")
```
Following parameters are [available](https://github.com/Pandora-IsoMemo/data-tools/blob/6cf0e9d186429674a64961034f813043285628cb/R/02-importData.R#L5-L7):
```R
#' @param id id of module
#' @param label label of button
#' @rdname importData
```
Following parameters do have default values and can be specified optionally:
```R
label = "Import Data"
```
### The server function `importDataServer()`

**Setup the import:**

The server function defines the logic to import a model object. It is called e.g. [with](https://github.com/Pandora-IsoMemo/bmsc-app/blob/06fc620c00c05231416331748dcae342dfee868d/R/03-modelEstimation.R#L144):
```R
  uploadedModel <- importDataServer(id = "modelImport",
                                    defaultSource = "file",
                                    ignoreWarnings = TRUE,
                                    importType = "model",
                                    fileExtension = "bmsc",
                                    rPackageName = "BMSCApp")
  
```

Following parameters are [available](https://github.com/Pandora-IsoMemo/data-tools/blob/6cf0e9d186429674a64961034f813043285628cb/R/02-importData.R#L18-L45):
```R
#' @param id namespace id
#' @param title title of data import module
#' @param defaultSource (character) default source for input "Source", e.g. "ckan", "file", or "url"
#' @param ignoreWarnings TRUE to enable imports in case of warnings
#' @param importType (character) type of import, either "data" or "model"
#' @param rowNames (reactive) use this for rownames of imported data. This parameter is ignored if importType == "model"
#' @param colNames (reactive) use this for colnames of imported data. This parameter is ignored if importType == "model"
#' @param customWarningChecks list of reactive(!) functions which will be executed after importing
#'  of data.
#'   functions need to return TRUE if check is successful or a character with a warning otherwise.
#'   This parameter is ignored if importType == "model"
#' @param customErrorChecks list of reactive(!) functions which will be executed after importing
#' of data.
#'   functions need to return TRUE if check is successful or a character with a warning otherwise.
#'   This parameter is ignored if importType == "model"
#' @param batch (logical) use batch import. This parameter is ignored if importType == "model"
#' @param outputAsMatrix (logical) TRUE if output must be a matrix,
#'  e.g. for batch = TRUE in Resources. This parameter is ignored if importType == "model"
#' @param fileExtension (character) (otional) app specific file extension, e.g. "resources", "bmsc",
#'  "bpred", or (app-unspecific) "zip". Only files with this extension are valid for import.
#' @param onlySettings (logical) if TRUE allow only upload of user inputs and user data.
#'  This parameter is ignored if importType == "data"
#' @param mainFolder (character) folder containing all loadable .zip files.
#'   This parameter is ignored if importType == "data"
#' @param subFolder (character) (optional) subfolder containing loadable .zip files.
#'  This parameter is ignored if importType == "data"
#' @param rPackageName (character) If not NULL, than the uploaded file must be a downloaded file
#'  from this R package. This parameter is ignored if importType == "data"
```

Following parameters do have default values and can be specified optionally:
```R
                             title = "",
                             defaultSource = "ckan",
                             ignoreWarnings = FALSE,
                             importType = "data",
                             # parameters for data upload
                             rowNames = reactiveVal(NULL),
                             colNames = reactiveVal(NULL),
                             customWarningChecks = list(),
                             customErrorChecks = list(),
                             batch = FALSE,
                             outputAsMatrix = FALSE,
                             # parameters for model upload
                             fileExtension = "zip",
                             mainFolder = "predefinedModels",
                             subFolder = NULL,
                             rPackageName = "",
                             onlySettings = FALSE
```

**Update of data and model notes:** It is a good idea to prioritize the upload, and first load the data and the notes.
```R
  observe(priority = 100, {
    req(length(uploadedModel()) > 0, uploadedModel()[[1]][["data"]])
    
    ## update data ----
    data(uploadedModel()[[1]][["data"]])
    ## reset and update notes
    modelNotes("")
    modelNotes(uploadedModel()[[1]][["notes"]])
  }) %>%
    bindEvent(uploadedModel())
```
**Update of inputs and model objects:** When data was loaded, there possibly are updates of some data-dependent default input choices or ranges. It is saver to upload input values separately and afterwards followed by the update of the model object. This can be achieved with a samller `priority` value than the value above.
```R  
  observe(priority = 50, {
    req(length(uploadedModel()) > 0, uploadedModel()[[1]][["inputs"]])
    
    ## update inputs ----
    uploadedInputs <- uploadedModel()[[1]][["inputs"]]
    inputIDs <- names(uploadedInputs)
    inputIDs <- inputIDs[inputIDs %in% names(input)]
    for (i in 1:length(inputIDs)) {
      session$sendInputMessage(inputIDs[i],  list(value = uploadedInputs[[inputIDs[i]]]) )
    }
    
    ## update model ----
    model(uploadedModel()[[1]][["model"]])
  }) %>%
    bindEvent(uploadedModel())
```