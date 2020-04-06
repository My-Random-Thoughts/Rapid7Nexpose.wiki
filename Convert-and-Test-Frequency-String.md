When defining a scan schedule there are a few possible options within the GUI and lots of options that can be done within the API.  I have created the functions `Convert-FrequencyString` and `Test-FrequencyString`.  The two functions work together to ensure that what the user has entered is correct for the API.  This allows users to enter human-readable duration strings.  Since this is a complicated option I have listed out a lot of the possible options below.  The input strings are not case-sensitive.


## Examples
1. `Every 2nd Wednesday of the month`
2. `Every 31st of the month repeated every 3 months`
3. `Every 3rd of the month repeat every 2 months`

## Possible Options
### Single operations
* `Once`
* `Every [1] hour|day|week`  -  where 1 is optional
* `Every x hours|days|weeks`  -  where **x** is a value between 2 and 999
* `Every monday|tuesday|wednesday|thursday|friday|saturday|sunday`
* `Every 1st|2nd|3rd|4th|5th monday|...|sunday of the month`
* `Every 1st|2nd|...|30th|31st of the month`

* `Every 1st|2nd|3rd|4th|5th monday|...|sunday of the month repeated every x months`  -  where **x** is a value between 2 and 199
* `Every 1st|2nd|...|30th|31st of the month repeated every x months`  -  where **x** is a value between 2 and 199
