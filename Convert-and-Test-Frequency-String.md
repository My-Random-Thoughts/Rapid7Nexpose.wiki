When defining a scan schedule there are a few possible options within the GUI and lots of options that can be done within the API.  I have created the functions `Convert-FrequencyString` and `Test-FrequencyString`.  The two functions work together to ensure that what the user has entered is correct for the API.  This allows users to enter human-readable duration strings.  Since this is a complicated option I have listed out a lot of the possible options below.

## Possible Options
* `Once`
* `Every [1] hour|day|week`  -  where 1 is optional
* `Every x hours|days|weeks`  -  where **x** is a value between 2 and 999
* `Every `
* `Every `
* `Every `
* `Every `
* `Every `
* `Every `
