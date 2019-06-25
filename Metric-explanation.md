# Metrics
A prometheus metric is made out of 3 things, a metric name, a set of labels and a value. Example:
punctuality{vehicle_number="62"} = 5
Here "punctuality" is the metric name, "{vehicle_number="62"}" is the set of labels and "5" is the associated value.

When getting a metric result of a query, the format is different. The returning json has two keys, 'metric' and 'value'.
'metric' is a dict with the key the label name from prometheus and the value the label value for that time series.
'value' is a list of length 2, where the first value is the epoch time when the request was made (most of the time you can ignore it) and the second value is the value you want.

### Metric types
Depending on the nature of change of the value, the metric can either be a counter (value only increases), a gauge (value increases and decreases) or a histogram and summary (honestly don't know what these do. It is important to take note of this aspect, for some functions are only written with a specific metric type in mind. Example: the increase() function should only be used with counters, for it assumes that the beginning is the minimum and the end the maximum of the time range. Most functions DO WORK with other metric types than those intended, but should still be avoided.