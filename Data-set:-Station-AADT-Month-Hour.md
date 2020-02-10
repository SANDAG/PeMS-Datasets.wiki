PeMS Data Clearinghouse data-set:
* Type: Station AADT
* File: Station AADT Month Hour
* District: 11
* SQL table: [pems].[station_aadt]
* Aggregator: [pems].[sp_agg_station_aadt]
* Data Loaded: All available 2015-2019 data-sets

The Station AADT Month Hour data-set provides estimates of the traffic flow ([mahw]) for a particular hour of the week, averaged over the current month. Multiple days are used to provide the estimate of traffic flow and each record in the data-set also provides the total number of days used to calculate the traffic flow. This data-set can be aggregated over each year to any time resolution at or above the hour level, removing holiday timestamps in the data-set, weighting the aggregations of traffic flow by the number of days used in computing their values.