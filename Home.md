KVV::Liveapi is a simple ruby gem to query stop data and timetables / departures as provided by the KVV Live Service (Karlsruhe Transport Agency).

The KVV services is unofficial and undocumented so I can make no claims of any kind for this adapter to work as intended now or at any time in the future.


The KVV::Liveapi provides these 5 methods to query KVV data.

* KVV::Liveapi.departures_bystop_name( name )

* KVV::Liveapi.departures_bystop( stop_id )

* KVV::Liveapi.departures_by_route( route: nil, stop_id: nil )

* KVV::Liveapi.stops_by_name name

* KVV::Liveapi.stops_by_latlon( lat: nil, lon: nil )
