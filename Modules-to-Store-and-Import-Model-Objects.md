The Pandora-IsoMemo repositories contain several R Shiny apps. Many of the apps offer data modelling using different modelling approaches.
It became very useful be able 
- to store model results after modelling, and 
- to upload the model results at a later time in a new session

In order to add this functionality to different Shiny apps, we developed helper modules that can be applied across the apps.
The next sections will present the modules these helper modules: `downloadModel` and `importData`.

## Store model objects with the module `downloadModel`
This function is used e.g. in the [BMSC App](https://isomemoapp.com/app/bmsc-beta):

![image](https://github.com/Pandora-IsoMemo/data-tools/assets/16759098/6df89a3e-16d6-4b20-abf9-568ecee105e3)

### The UI function `downloadModelUI()`
The UI function can be called [with](https://github.com/Pandora-IsoMemo/bmsc-app/blob/06fc620c00c05231416331748dcae342dfee868d/R/03-modelEstimation.R#L15C27-L15C40):
```R
  downloadModelUI(id = ns("modelDownload"), label = "Download Model")
```
Following parameters are available:
```R
#' @param id id of module
#' @param title title of module
#' @param label button label
#' @param width width of inputs in percent
```
With default values:
```R
downloadModelUI(id, title = NULL, label = "Download", width = NULL)
```
### The server function `downloadModelServer()`

_... in progress ..._