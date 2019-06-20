# Jeroenetheus
We have only one endpoint, which is able to handle all the functionality. 

The endpoint is: http://18.224.29.151:5000/get_delays
The different filters that can be used are:

|Name| Usage | Info |
|----------|----------|----------|
| period | ?period=86400s| Filter delay on past period (h (hour), d (day), w (week) |
| district[] | ?district[]=Centrum | Filter the delay on district |
| transport_type[] | ?transport_type[]=METRO | Filter delay on transport type (BUS, METRO, TRAM) |
| operator[] | ?operator[]=GVB | Filter the delay per operator|
| stop_begin[] | ?stop_begin[]="30001234"| Specify the begin node |
| stop_end[] | ?stop_end[]="30001235"| Specify the stop node |
| return_filter[] | ?return_filter[]=district | Specify the return groups (see below) |
| top | ?top=10 | Get the top k entries (here 10) |
| start_time | ?start_time=1000 | Used when asking for specific periods, the start of the day segment in seconds after midnight |
| end_time | ?end_time=8000 | Used when asking for specific periods, the end of the day segment in seconds after midnight |
| past_days | ?past_days=7 | Used when asking for specific periods, amount of days in the past to consider |
| valid_days | ?valid_days=0&valid_days=1 | Used when asking for specific periods, the weekdays to considerm, with 0 monday and 1 tuesday |

## Return filter
Delays returned can be grouped and summed together using return filters. You can add return_filter[]=<label_name> multiple times to group by labels, e.g return_filter[]=district&return_filter[]=transport_type to group by district and transport_type.
The labels which can be filtered on is:
* district
* line_number
* operator
* stop_begin
* stop_end
* transport_type

## Usage for heatmap
For the heatmap a different endpoint is used: http://18.224.29.151:5000/get-heatmap-info. This is because the heatmap needs coordinates and so the static database is contacted. It can also be filtered on different labels. 

|Name| Usage | Info |
|----------|----------|----------|
| transport_type | ?transport_type=BUS | Filter delay on transport type (BUS, METRO, TRAM) |
| operator | ?operator=GVB | Filter delay on operator (GVB) |
| district | ?district=Westpoort | Filter delay on district |
| period | ?period=d | Filter delay on past period (h (hour), d (day), w (week) |

#### Return type
The heatmap endpoint returns a list with [lat, lng, weight] for every different point.

#### Usage for heatmap
To get delay of busses of last week:

http://18.224.29.151:5000/get-heatmap-info?transport_type=BUS&period=w

To get delay of district Noord of all GVB vehicles:

http://18.224.29.151:5000/get-heatmap-info?district=Noord&operator=GVB

#### Example output
http://18.224.29.151:5000/get-heatmap-info?district=Westpoort&period=h:

```json
[[52.360924,4.928915,0],[52.361576,4.9393463,0],[52.371193,4.870528,0],[52.360886,4.9325414,0],[52.37842,4.875217,0],[52.361176,4.933566,0],[52.36106,4.933685,0],[52.36013,4.9257374,0],[47.974766,3.3135424,0],[52.359062,4.91675,0],[52.357018,4.9180927,0],[52.34882,5.013914,0],[47.974766,3.3135424,0],[47.974766,3.3135424,0],[52.35833,4.913396,0]
```

## Usage for top 10
To get the top 10 delays, filtered on line numbers, the following endpoint can be used:

http://18.224.29.151:5000/get_delays?period=1h&return_filter[]=line_number&top=10
## Usage for donutchart (and other charts)

http://18.224.29.151:5000/get_delays?period=1d&return_filter[]= PUT YOUR RETURN FILTER HERE
## Examples
This is an example which returns the top 10 delays from all metro's from 1 hour ago until now, filtered on districts:

http://18.224.29.151:5000/get_delays?period=1h&transport_type[]=METRO&return_filter[]=district&top=10

## Output
http://18.224.29.151:5000/get_delays?period=1h&transport_type[]=METRO&return_filter[]=district&top=10

```json
[
    {"metric":{"district":"Westpoort"},"value":[1561027163.475,"176.72727272727272"]},
    {"metric":{"district":"Zuid"},"value":[1561027163.475,"51.272727272727266"]},
    {"metric":{"district":"Oost"},"value":[1561027163.475,"42.54545454545454"]},
    {"metric":{"district":"Centrum"},"value":[1561027163.475,"39.272727272727266"]},
    {"metric":{"district":"Nieuw-West"},"value":[1561027163.475,"17.454545454545453"]},
    {"metric":{"district":"Zuidoost"},"value":[1561027163.475,"0"]},
    {"metric":{"district":"None"},"value":[1561027163.475,"0"]},
    {"metric":{"district":"West"},"value":[1561027163.475,"0"]}
]
```
"value":[1561027163.475,"176.72727272727272"]}:

In this case the values of the values are: time and cumulative delay