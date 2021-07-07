**Carbon Calculator** is a kit to compute the carbon budget in cropland at field level, developed in the framework of IT-HR GECO2 project.

## Installation
- Windows: [carbonCalculator_WIN64.zip](https://github.com/ARPA-SIMC/carbonCalculator/releases/download/V1.2.0/carbonCalculator_WIN64.zip)
- MacOS: (not updated) [carbonCalculator_MACOS.zip](https://github.com/ARPA-SIMC/carbonCalculator/releases/download/V1.1.0/carbonCalculator_MACOS.zip)
- unzip files on your local path, for example in `C:\carbonCalculator`

## Prepare the data (credits)
- data for credits computation can be entered in this [TEST form](https://docs.google.com/forms/d/e/1FAIpQLSdPeljPTG7-rAJoVaoI9UGrLJ1fZrdbeGLa2-uXL5fRfnnqag/viewform?usp=sf_link)
- you can find information about how to fill out the form at the following links:
    1) [Vademecum_English](https://drive.google.com/file/d/1-z-mXps9UX0MlJQT8Ivg3SxELGgdPFot/view?usp=sharing);
    2) [Vademecum_Italian](https://drive.google.com/file/d/1kUP7NaqbFrDOrCa0xvNuDNPKFO9jBLtb/view?usp=sharing);  
- when the form is complete you can save the data as csv file at this link:
>  [download data](https://docs.google.com/forms/d/132qHIIpIknaFmNRBzoKHlSzlhD9iE5DAnwsMqOrewrE/edit?usp=sharing) 
risposte --> visualizza risposte in fogli --> file --> scarica --> valori separati da virgole (.csv)
- put your csv files in the directory `carbonCalculator\data`
- in the distribution you can find the test input file (testInputCredits.csv)

## Prepare the data (debts)
- data for credits computation can be entered in this [TEST form](https://docs.google.com/forms/d/e/1FAIpQLSdPeljPTG7-rAJoVaoI9UGrLJ1fZrdbeGLa2-uXL5fRfnnqag/viewform?usp=sf_link)
- you can find information about how to fill out the form at the following links:
    1) [Vademecum_English](https://drive.google.com/file/d/1-z-mXps9UX0MlJQT8Ivg3SxELGgdPFot/view?usp=sharing);
    2) [Vademecum_Italian](https://drive.google.com/file/d/1kUP7NaqbFrDOrCa0xvNuDNPKFO9jBLtb/view?usp=sharing);  
- when the form is complete you can save the data as csv file at this link:
>  [download data](https://docs.google.com/forms/d/132qHIIpIknaFmNRBzoKHlSzlhD9iE5DAnwsMqOrewrE/edit?usp=sharing) 
risposte --> visualizza risposte in fogli --> file --> scarica --> valori separati da virgole (.csv)
- put your csv files in the directory `carbonCalculator\data`
- in the distribution you can find two test input files (testInputCredits.csv and testInputDebts.csv)


## Run calculator
- run `carbonCalculator\bin\carbonCalculator.exe` (`carbonCalculator.app` on Mac)
- only on Mac: select the path of file `DATA\carbonCalculatorParameters.db`
- load credits or debts csv files with the `File` menu
- compute credits or debts with the `Run` menu
- please insert a name for the output db that identify your area (for example: GECO2_ER.db)
- warning and error messages warn you if any data is wrong
- for each field a synthetic summary is provided: the carbon budget in CO2eq and if the credits satisfy the GECO2 specifications

![](https://github.com/ARPA-SIMC/carbonCalculator/blob/master/img/GUI.png)

## Output
- the output will be saved in the directory `carbonCalculator\data`
- output file is a SQLite database, download https://sqlitebrowser.org/ to manage data
- see the table `carbon_dynamics` in order to assess the detailed calculation of carbon sequestration and emission based on the implemented conservative practices.
- see the table `carbon_budget`  in order to get the field credits and in order to assess the budget at both,hectare and field scale. Budget of aboveground biomass is computed separately and then aggregated to get the carbon credits. 

## Authors
- Antonio Volta avolta@arpae.it
- Fausto Tomei ftomei@arpae.it

## License
`CarbonCalculator` has been developed in the framework of IT-HR GECO2 project
under contract issued by [ARPAE Hydro-Meteo-Climate Service](https://github.com/ARPA-SIMC), Emilia-Romagna, Italy

The code is released under the GNU GPL-3.0 License

***
