The Rapid7 Nexpose API supports the use of the ISO8601 format for durations.  I have created the function `Convert-TimeSpan` that will allow users to enter a `[timespan]` object instead as this may be easier.  Integer values that represent seconds is also permitted.

## Examples
1. `Convert-TimeSpan -Duration 3600`   
Returns `'PT1H'`

2. `Convert-TimeSpan -Duration 'PT7200.0s'`   
Returns `'PT2H'`

3. `Convert-TimeSpan -Duration ([timespan]::New(3, 10, 30, 0, 0)) -Format DateTime`   
Returns `'P3DT10H30M'`