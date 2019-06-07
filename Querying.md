# Simple queries

### data

A query can be as simple as the metric name, e.g. "punctuality" will return a "instant-vector" of the punctuality of all currently tracked vehicles. An instant-vector is a list of all metrics returned by a query, with every element belonging to a different metric-label pair. 

### Time

You can ask for a time series using brackets, e.g. "punctuality[5m]" will give a "range-vector" of the punctuality of all currently tracked vehicles over the last 5 minutes. A range-vector is a vector with all elements belonging to the same metric-label pair, but with all elements at a different time.

Times used can be:
* s for seconds 
* m for minutes
* h for hours
* d for days
* w for weeks
* y for years

### Matrices

A matrix can also be returned when asking for a time series of multiple metric-label pairs. A matrix is then a combination of an instant-vector and a range-vector. WARNING: not all time series necessarily have the same times, be cautious when combining multiple range-vectors in a matrix.

### Labels

A metric can also be accessed by querying for the labels, e.g. "punctuality{vehicle_number='1403'}[5m]" will give the punctuality of all vehicles with vehicle_number 1403 (probably one) from the last 5 minutes.

### Offset

You can also ask about a metric or time series from the past. This can be achieved by using the "offset" keyword, e.g. 
"punctuality{vehicle_number='1403'}[5m] offset 1h" will give the punctuality of all vehicles with vehicle_number 1403 (probably one) from 1h + 5m ago until 1h ago. NOTE: when using functions, remember to notate the offset INSIDE the function brackets, e.g "sum( punctuality offset 1h )".
 
### Comparison binary operators
Simple comparison e.g. ==, !=, >, >=, <, <=. Makes booleans.

## Logical binary operators
There are three binary operators, namely "and", "or" and "unless". "and" is used for an intersection, and will only do so with true elements and matching metric-label pairs, e.g "punctuality and punctuality > 0" returns all punctualities above 0.

"or" will give all metric-label pairs of the left hand side, and all **not metric-label pairs present in the left hand side** elements of the right hand side. e.g. "punctuality or punctuality offset 1d" will give all currently tracked punctualities, and all punctualities from 1 day ago if they are currently not tracked.

"unless" is just left hand side - right hand side, or the left hand side without the intersection between the left and right hand side, e.g. "punctuality unless punctuality > 0" returns all punctualities except those above 0.

## functions
A list of prometheus functions can be found here: https://prometheus.io/docs/prometheus/latest/querying/functions/
When using functions, do read all the text to see if the function works for the metric type (counter or gauge) and for the data needed (instant vector, scalar or range-vector).

