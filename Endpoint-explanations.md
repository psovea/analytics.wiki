# How to use Prometheus:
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
| line_number[] | ?line_number[]="22" | Specify the line number |
| return_filter[] | ?return_filter[]=district | Specify the return groups (see below) |
| top | ?top=10 | Get the top k entries (here 10) |
| start_time | ?start_time=1000 | Used when asking for specific periods, the start of the day segment in seconds after midnight |
| end_time | ?end_time=8000 | Used when asking for specific periods, the end of the day segment in seconds after midnight |
| past_days | ?past_days=7 | Used when asking for specific periods, amount of days in the past to consider |
| valid_days | ?valid_days=0&valid_days=1 | Used when asking for specific periods, the weekdays to considerm, with 0 monday and 1 tuesday |
| format | ?format=heatmap | Change format of data returned |
| heatmap_treshold | ?heatmap_treshold=0.1 | exclude the bottom percentage of values, where 100% is the value with the biggest value |
| avg_per | ?avg_per=vehicle_delay | calculate the average delay per delayed vehicle (example) or stops (?avg_per=stop) |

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
The heatmap now also just uses the get-delays endpoint (http://18.224.29.151:5000/get_delays). With the format keyword set to heatmap, a list with lists with [lat, lng, delay value (normalised)] is returned. So you can just use the get-delays endpoint with all its filters and set the format to heatmap.

### Example
To get normalised delay per stop of last 2 hours for all districts expect district None:

http://18.224.29.151:5000/get_delays?period=3600s&return_filter[]=stop_end&format=heatmap&district[]=Noord&district[]=Oost&district[]=Centrum&district[]=West&district[]=Westpoort&district[]=Nieuw-West&district[]=Zuidoost

```json
[["52.354347","4.95831",0.14285714285714285],["52.34583","4.9319763",0.0989010989010989],["52.29382","4.9744906",0.4065934065934066],["52.29277","4.9774027",0.2967032967032967],["52.41253","4.919239",0.2747252747252747],["52.362907","4.8036046",1.032967032967033],["52.38305","4.9137783",0.5934065934065934],["52.302208","4.964839",0.06593406593406594]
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