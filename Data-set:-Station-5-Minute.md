PeMS Data Clearinghouse data-set:
* Type: Station 5-Minute
* District: 11
* SQL table: [pems].[station_five_minute]
* Aggregators: [pems].[sp_agg_station_five_minute_flow] and [pems].[sp_agg_station_five_minute_speed]
* Data Loaded: All available 2016, 2018-2020, and Jan-March 2022 data-sets

The Station 5-Minute data-set provides estimates of the total traffic flow ([total_flow]) and average speed ([average_speed]) within each 5-minute period within each day.

This data-set can be aggregated over year and month, removing weekends and holidays in the data-set, weighting the aggregations of flow/speed by the number of samples used to compute the flow/speed.