For this example, you need to ensure you have the following R packages installed:

- ResultModelManager (`remotes::install_github('ohdsi/ResultModelManager')`)
- OhdsiShinyModules (`remotes::install_github('ohdsi/OhdsiShinyModules', ref = 'shared_connection')`)
- shinyModuleViewer (`remotes::install_github('ohdsi/shinyModuleViewer', ref = 'develop' )`)
- dplyr (`install.packages('dplyr')`)

To create a shiny app containing one or more OhdsiShinyModules:

```{r eval = FALSE}
library(OhdsiShinyModules) # shared_connection branch
library(shinyModuleViewer) # develop branch
library(dplyr)

# create a config settings for the shiny that includes
# an about tab, a characterization tab, a prediction tab
# and an estimation tab
config <- initializeModuleConfig() %>%
  addModuleConfig(
    createDefaultAboutConfig(
    resultDatabaseDetails = list(
    ),
    useKeyring = T
    )
  )  %>%
  addModuleConfig(
    createDefaultCharacterizationConfig(
      resultDatabaseDetails = list(
        tablePrefix = 'c_',
        cohortTablePrefix = 'cg_',
        databaseTablePrefix = '',
        schema = 'epi1014',
        databaseTable = 'DATABASE_META_DATA',
        incidenceTablePrefix = 'ci_'
      ),
      useKeyring = T
    )
  ) %>%
  addModuleConfig(
    createDefaultPredictionConfig(
      resultDatabaseDetails = list(
        tablePrefix = 'plp_',
        cohortTablePrefix = 'cg_',
        databaseTablePrefix = '',
        schema = 'epi1014',
        databaseTable = 'DATABASE_META_DATA'
      ),
      useKeyring = T
    )
  ) %>%
  addModuleConfig(
    createDefaultEstimationConfig(
      resultDatabaseDetails = list(
        tablePrefix = 'cm_',
        cohortTablePrefix = 'cg_',
        databaseTablePrefix = '',
        schema = 'epi1014',
        databaseTable = 'DATABASE_META_DATA'
      ),
      useKeyring = T
    )
  )

# specify the connection to the results database
connectionDetails <- DatabaseConnector::createConnectionDetails(
  ...
)
# create a connection handler using the ResultModelManager package
connection <- ResultModelManager::ConnectionHandler$new(connectionDetails)

# now create the shiny app based on the config file and view the results
# based on the connection 
shinyModuleViewer::viewShiny(config = config, connection = connection)
``` 
