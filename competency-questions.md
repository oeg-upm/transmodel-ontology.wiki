
# Table of Contents

1.  [Siguiendo GTFS to Transmodel & UC-1](#org6f37674)
2.  [UC1 Accessible Stops](#org022f8bc)
3.  [UC2 Accesible coaches](#orgc5e4605)
4.  [UC3 Public WC/Restrooms at Stops](#org2be2f73)
5.  [UC4 Transport Facilities](#orge5337c8)
6.  [UC5 Transport issues](#org0cd2014)
7.  [UC6 Public Bicycles](#org71a3bac)
8.  [UC7 TP Businness/services inside the PT network](#orgf738dbe)
9.  [UC8 Transportation exchange](#org218c729)
10. [UC9 Fares](#org5c0ff26)
11. [UC10 Garbage Collection System](#org6bf824f)
12. [UC11 Carbon Print Awareness](#orgdf724a4)


<a id="org6f37674"></a>

# Siguiendo GTFS to Transmodel & UC-1

1.  Facts

    <table id="org192aa18" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Fact</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A `Route`  is an ordered list of located `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` defines a single path</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` may pass through the same `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Different `Route` may pass through the same `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` has a `Start` and an `End`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` has a `StartingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` has an `EndingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` goes from the `StartingPoint` to the `EndingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` goes back from the `EndingPoint` to the `StartingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org26c43db" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Competency Questions</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">How many `ROUTE` there are from one `point` to another</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">How many `line` start in the same `StartingPoint`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">How many `Route` pass through the same `point`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>


<a id="org022f8bc"></a>

# UC1 Accessible Stops

1.  Facts

    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Facts</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A `location` has a `location_type` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `location_type` can be a stop (0), station (1), entrance/exit (2), generic node (3) or boarding area (4)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` is a `location`</td>
    <td class="org-left">r</td>
    <td class="org-left">location\_type=0</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `station` is a `location`</td>
    <td class="org-left">r</td>
    <td class="org-left">location\_type=1</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `entrance/exit` is a `location`</td>
    <td class="org-left">r</td>
    <td class="org-left">location\_type=2</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `generic node` is a `location`</td>
    <td class="org-left">r</td>
    <td class="org-left">location\_type=3</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `boarding area` is a `location`</td>
    <td class="org-left">r</td>
    <td class="org-left">location\_type=4</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_name`</td>
    <td class="org-left">r</td>
    <td class="org-left">known name of the location. If the location is a boarding area, it should contain the name of the boarding area as displayed by the agency\_id</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_desc`</td>
    <td class="org-left">r</td>
    <td class="org-left">description</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `station` has a `latitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` has a `latitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `entrance/exit` has a `latitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A generic node may have a `latitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A boarding area my have a `latitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` has a `longitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A station has a `latitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An entrance/exit has a `latitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A generic node may have a `longitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A boarding area may have a `longitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `longitude` or a `latitude` are expressed in WGS84</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` belongs to a `zone_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">required if fare information is provided</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_url`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `parent_station`</td>
    <td class="org-left">r</td>
    <td class="org-left">the id of the `stop_id`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `entrance` may have a `parent_station`</td>
    <td class="org-left">r</td>
    <td class="org-left">the id of the `stop_id`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `exit` may have a `parent_station`</td>
    <td class="org-left">r</td>
    <td class="org-left">the id of the `stop_id`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `boarding area` may have a `parent_station`</td>
    <td class="org-left">r</td>
    <td class="org-left">in this case the field contains the ID of a platform/quay</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `station` has not `parent_station`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_timezone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop_timezone` has a IANA TZ valid code</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs, UC1</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have several wellknown names</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` must be accessible</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` has an ID `stop_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a code, `stop_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may belong to more than one line</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may allow `transfer`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` has an `Entrance`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Entrance` place can be an `Exit` place also</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `platform_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">It is a text for a platform stop (a stop belonging to a station)</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have several `level`</td>
    <td class="org-left">r</td>
    <td class="org-left">does not indicate how many levels</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level` must have a `level_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs</td>
    <td class="org-left">levels.txt, stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level_id` is an `ID`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs</td>
    <td class="org-left">levels.txt, stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level` must have a `level_index`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs</td>
    <td class="org-left">levels.txt, stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level_index` is a `Float`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs</td>
    <td class="org-left">levels.txt, stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Ground level is 0</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs</td>
    <td class="org-left">levels.txt, stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level` may have a `level_name`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs</td>
    <td class="org-left">levels.txt, stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level_name` is a text</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs</td>
    <td class="org-left">levels.txt, stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">If `Stop` has levels there must be electric chairs</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">If a `Stop` have levels there must be elevators</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An Elevator/electric stair may work or not (state)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An Elevator/electric stair must update its state when it changes</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Elevators and electric stairs must interconnect Entrance with Mezannine</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Elevators and electric stairs must interconnect Mezannine with quays</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Wheel chairs or baby buggies are not allowed in electric chairs</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` must have information/s panel/s</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">One information panel must be at the Entrancy</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An information panel must be at the quay</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Information panels must show the state of services in the station, including PT</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Lift car dimmensions are sufficient for a wheelchair user and their companion</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">netex part1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The lift has audible announcements</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">netex part1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The lift has an emergency alarm button in easy reach for all users</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">netex part1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The steps must have handrails</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">netex part1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `PTS` has an `Access`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Place` can be an `Access`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessEnd` is an `Access`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` can be an `AccessEnd`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceSign` is a sign withe the name of a `Place` on it</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Sign Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">In `Access` people may access or leave PTS</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">In `PTS` there are `Trip`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has an `Origin`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has a `Destination`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PTTrip` is part of the `Trip`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PTTrip` has an `Origin`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PTTrip` has a `Destination`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Origin` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Destination` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Origin` can be a `ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Destination can be a =ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have an `AccessLink`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessLink` has an `AccessEnd`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessLink` connects the `Origin` of the `Trip` with the `Origin` of the `PTTrip`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessLink` connects the `Destination` of the `Trip` with the `Destination` of the `PTTrip`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Place` may have one or more `Location`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceVehicleEntrance` is a physical entrance or exit to/from a `StopPlace` for a `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Location` is the position of a `Point` with a reference to a given `LocatingSystem` (e.g. coordinates)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` has a `Position`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Position` has a `Latitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Position` has a `Longitude`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LocatingSystem` is the system used as reference for `Location` and graphical representation of the network and other spatial objects</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LocatingSystem` is a `Location`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Layer` is an user-defined `GroupOfEntity` specified for a particular functional purpose, associating data referring to a particular `LocatingSystem`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Layer Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Layer` is a `GroupOfEntity`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Layer Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` may stop at a `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` may board at `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` may leave vehicle at `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` may prepare its trip at a `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` have one or more `WellKnownName`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have `StopPlaceComponent`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceComponent` describe parts of the structure of `Stop`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceComponent` share common properties for data management, accessibility and other features</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessSpace` is a passenger area within a `StopPlace` such as a concourse or booking hall, inmigration hall or security area that is accessible by passengers but without a direct access to vehicles.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessSpace=is a =PassengerArea`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have a `Concourse`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A  `Concourse` is a `PassengerArea`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have a `BookingHall`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BookingHall` is a `PassengerArea`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have an `InmigrationHall`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InmigrationHall` is a `PassengerArea`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have a `SecurityArea`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a `SecurityArea` is a `PassengerArea`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have a `StopPlaceEntrance`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceEntrance` is a physical entrance or exit to/from a `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceEntrance` may be a door, barrier, gate or any other recognizable point of access</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Door` is a `StopPlaceEntrance`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Barrier` is a `StopPlaceEntrance`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Gate` is a `StopPlaceEntrance`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have a `StopPlaceSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Quay` is a `StopPlaceSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Quay` may have a `BoardingPosition`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Quay` is a place such as a platform, stance, or quayside where a `Passenger` have access to a PT `Vehicle`, `Taxi`, `Car` or other mean of transportation. A `Quay` may serve one or more `VehicleStoppingPlace` and be associated with one or more `ScheduledStopPoint`. A `Quay` may contain other sub `Quay`. A child `Quay` must be phisically contained within its parent `Quay`.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Platform` is a `Quay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stance` is a `Quay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Quayside` is a `Quay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Quay` may serve one or more `VehicleStoppingPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Quay` may be associated with one or more `ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Quay` may have sub `Quay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BoardingPosition` is a `StopPlaceSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BoardingPosition` is a `Location` within a `Quay` from which a `Passenger` may directly board, or onto which may directly alight from a `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Access Space` is a `StopPlaceSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EquipmentPlace=is a =StopPlaceSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceVehicleEntrance` is an `Entrance`</td>
    <td class="org-left">r</td>
    <td class="org-left">Entrance refers to Entrance and Exit</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceVehicleEntrance` is an `Exit`</td>
    <td class="org-left">r</td>
    <td class="org-left">Entrance refers to Entrance and Exit</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` has an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Room` may be an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Hall` may be an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Concourse` may be an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Corridor` may be an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BoundedOpenSpace` may be an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessZone` is a `Zone` for which the duration to cover any `AccessLink` to a particular `ScheduledStopPoint` is the same</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessLink` is an `Access`</td>
    <td class="org-left">r</td>
    <td class="org-left">Described in `AccessZone`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AlternativeName` is and alternative name for an `Entity`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Alternative Name Model/</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Entity` is any data instance to be managed in an operational Version Management System. When Several `DataSource` coexist (multimodality and/or interoperability), an `Entity` has to be related to a given `DataSource` in which is defined</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Data Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DataInstance` is an `Entity`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Data Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VersionManagementSystem` has once or more `DataInstance`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Data Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DataSource` identifies the system which has produced the data. References to a `DataSource` are useful in an interoperated computer system</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Responsability Data Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DataInstance` belongs to a `DataSource`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Entity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Entity` is defined in a `DataSouce`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Entity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AlternativeName` is the alternative name of an `Entity`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Alternative Name Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Entity` may have an `AlternativeName`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Alternative Name Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Version` is a group of operational `DataInstances` which share the same `ValidityCondition`. A `Version` belongs to a unique `VersionFrame` and is characterised by a unique `TypeOfVersion`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Version` is a group of `DataInstance` instances</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DataInstance` may have a `ValidityCondition`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Version` belongs to a unique `VersionFrame`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Version` has a unique `TypeOfVersion`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ResourceFrame` is a set of resource data to which the same `ValidityCondition` have been assigned</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Resource Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trace` is a way to record the context of the changes ocurred in a given `Entity` instance, as regards the authors, the causes of the changes, etc., possibly accompanied by a descriptive text.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Data Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trace` has an `Author`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Data Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trace` has a `Description`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Data Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trace` has a `Commit`</td>
    <td class="org-left">r</td>
    <td class="org-left">Description</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Delta Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EntityInVersion` is the `Entity` associated to a given `Version`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Delta Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EntityInVersion` is an `Entity`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Delta Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Delta` is a record of the detailed changes of a given `EntityInVersion` from one version to the next one. A `Delta` contains pairs of attributes' old values - new values</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Delta Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfVersion` is a classification of `Version`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VersionFrame` is a set of `Version` referring to a same `DataSource` and belonging to the same `TypeOfFrame`. A `Frame` may be restricted by `ValidityCondition`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VersionFrame` is a set of `Version`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VersionFrame` refers to the same `DataSource`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VersionFrame` belongs to the same `TypeOfFrame`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfFrame` may be restricted by a `ValidityCondition`</td>
    <td class="org-left">r</td>
    <td class="org-left">In `VersionFrame` is stated that a `Frame` may be restricted by a `ValidityCondition` but I think it must say `TypeOfFrame` or at least to define `Frame`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfFrame` is a classification of `VersionFrame` according to a common purpose. E.g. line descriptions for line versions, vehicle schedules, operating costs. A type of frame is ruled by a unique `TypeOfValidity`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfFrame` is a classification of `VersionFrame`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfValidity` is a classification of the validity of `TypeOfFrame`. E.g. frames for schedules designed for `DayType` , for specific `OperatingDay`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfFrame` is ruled by `TypeOfValidity`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfValidity` is a classification of `TypeOfFrame`</td>
    <td class="org-left">r</td>
    <td class="org-left">A classification of the validity of `TypeOfFrame`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ClassInFrame` is a `ClassInRepository` which can be relevant for corresponding `VersionFrame`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ClassInFrame` is a `ClassInRepository`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteFrame` is a set of `Site` data to which the same `ValidityCondition` have been assigned.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">Site Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ClassInRepository` is any `Entity` name belonging to the `Repository`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Entity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ClassInRepository` is an `Entity`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Entity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Repository` is a `DataSource`</td>
    <td class="org-left">r</td>
    <td class="org-left">First time it is mentioned `Repository` and sounds pretty the same as `DataSource` Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Entity</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DayType` is a `ClassInRepository`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Entity Model Class in Repository</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DayType` is a type of day characterised by one or more properties which affect public transport operation. For example: weekday in school holidays.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DayType` is a type of `Day`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OrganisationDayType` is a `DayType` that is defined in terms of operation or not of a referenced `ServicedOrganisation`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Additional Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OrganisationDayType` is a `DayType`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Additional Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DayTypeAssignment` is the assignment of operational characteristics, expressed by `DayType` to particular `OperatingDay` within a `ServiceCalendar`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OperatingDay` is a day of public transport operation of which the characteristics are defined within in a specific ServiceCalendar. An Operating day may last more than 24 hours.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OperatingPeriod` is a continous interval of time between two `OperatingDay` which will be used to define validities</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceCalendar` is a collection of `DayTypeAssignment`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceCalendarFrame` is a coherent set of assignments of `OperatingDay` to `DayType`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PropertyOfDay` is a `ClassInRepository`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PropertyOfDay` is a property which a day may possess, such as school holiday, weekday, summer, winter, etc.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PropertyOfDay` is the property of a `DayType`</td>
    <td class="org-left">r</td>
    <td class="org-left">It says Day but I mean `DayType`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PropertyOfDay` is a `ClassInRepository`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Entity Model Class in Repository</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimeBand` is a `ClassInRepository`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimeBand` is a period in a day significant for some aspect of public transport, e.g. similar traffic conditions or fare category</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimeBand` is a `Period`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Period` is an `Interval`</td>
    <td class="org-left">r</td>
    <td class="org-left">Check whether there is an interval or not</td>
    <td class="org-left">W3C Time Ontology</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleType` is a `ClassInRepository`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Entity Model Class in Repository</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CrossingEquipment` is the specialisation of `PlaceAccessEquipment` for `CrossingEquipment` (zebra, pedestrian, lights, acoustic device sensor, tactile guide strip, etc.)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CrossingEquipment` is a `PlaceAccessEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceAccessEquipment` is the specialisation of `PlaceEquipment` dedicated to `Access` (e.g. lifts, entrances, stairs, ramps, etc.)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceAccessEquipment` is a `PlaceEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceAccessEquipment` is located in `Access`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceAccessEquipment` can be a lift, entrance, stair, ramp, etc.</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoughSurface` is the specialisation of `PlaceEquipment` for rough surfaces, giving properties of surface texture, mainly for impaired person information.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `QueuingEquipment` is the specialisation of `PlaceAccessEquipment` dedicated to queuing</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `QueuingEquipment` is a `PlaceAccessEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RampEquipment` is a specialisation of `PlaceAccessEquipment` for ramps</td>
    <td class="org-left">g</td>
    <td class="org-left">Provides ramp characteristics like length, gradient, etc.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RampEquipment` is a `PlaceAccessEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LiftEquipment` is the specialisation of `PlaceAccessEquipment` for `Lift`</td>
    <td class="org-left">g</td>
    <td class="org-left">Provides lift characteristics like depth, maximum load, etc.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LiftEquipment` is a `PlaceAccessEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Lift` is a `LiftEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Notice` is a text for informational purposes on exceptions in a `Line, =JourneyPattern`, etc. The information may be usable for `Passenger` or `Driver` information =</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Notice Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Notice` is a text</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Notice Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `NoticeAssignment` is the assignment of a `Notice` showing an exception in a `JourneyPattern`, a `CommonSection` or a `VehicleJourney`, possibly specifying at which `PointInJourneyPattern` the validity of the `Notice` starts and ends respectively.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Notice Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Notice` may have `NoticeAssignment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Notice Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DeliveryVariant` is a variant text of a `Notice` for use in a specific media or delivery channel (voice, printed, material, etc.)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Notice Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Notice` may have a `DeliveryVariant`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Notice Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointInJourneyPattern` is a `ScheduledStopPoint` or `TimingPoint` in a `JourneyPattern` with its order in that `JourneyPattern`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointInJourneyPattern` is a `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointInLinkSequence` is a `Point` in a `LinkSequence` indicating its order in that particular `LinkSequence`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Sequence Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointInLinkSequence` is a `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Sequence Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LinkSequence` has two or more `PointInLinkSequence`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Sequence Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterest` is a type of `Place` to or through which `Passenger` may wish to navigate as part of their `Journey` and which is modelled in detail by `Journey` planners</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterest` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterestClassification` is a classification of a `PointOfInterest` that may be used in a `PointOfInterestClassificationHierarchy` to categorise the `Point` by nature of interest using a systematic taxonomy</td>
    <td class="org-left">g</td>
    <td class="org-left">for example Museum, Football, Stadium</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterestClassificationHierarchy` is a logical hierarchy for organizing `PointOfInterestClassification`.</td>
    <td class="org-left">g</td>
    <td class="org-left">A `PointOfInterestClassification` can belong to more than one `PointOfInterestClassificationHierarchy`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterestClassificationMembership` is a `PointOfInterestClassification`</td>
    <td class="org-left">r</td>
    <td class="org-left">For example Educational Building, School, Primary School, Cultural</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterestComponent` is the specialisation of `SiteComponent` for a component of a `PointOfInterest`</td>
    <td class="org-left">g</td>
    <td class="org-left">Usually used for `PointOfInterestSpace`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterestEntrance` is the specialisation of `Entrance` to enter/exit a `PointOfInterest`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterestSpace` is a specialisation of `PointOfInterestComponent` for spaces.</td>
    <td class="org-left">g</td>
    <td class="org-left">A physical area within the `PointOfInterest`, such as a concourse. Check this `Space`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOfInterestVehicleEntrance` is a physical entrace or exit to/from a `PointOfInterest` for `PublicTransporService`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    </tbody>
    </table>

2.  Competency questions

    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Competency Questions</th>
    <th scope="col" class="org-left">&#xa0;</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    </tr>
    
    
    <tr>
    <th scope="col" class="org-left"><60></th>
    <th scope="col" class="org-left">&#xa0;</th>
    <th scope="col" class="org-left"><20></th>
    <th scope="col" class="org-left"><20>></th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">How many stops have elevators in the PT Network?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">How many stops have fully accessible elevators?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">From this starting point to this ending point, which stops have elevators?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">What lifts are working properly now (YYYY-MM-DD)?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">What stops have audio information panels?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">What's the state of the elecric stairs in the network now (YYYY-MM-DD)?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `AccessibilityAssessment` are the characteristics of an entity used by passengers such as a `StopPlace` or a `StopPlaceComponent`. Described by `AccessibilityLimitations` and/or a set of suitabilities.</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `AccessibilityLimitation` is a categorisation of the accessibility characteristics of a `Site` to indicate its usability by passengers with specific needs</td>
    <td class="org-left">g</td>
    <td class="org-left">for example, those needing wheelchair access, step-free access or wanting to avoid confined spaces such as lifts. \\\\ A small number of well-defined categories are used that are chosen to allow the consistent capture of data and the efficient computation of routes for different classes of user.</td>
    <td class="org-left">TMv6 CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WheelchairVehicleEquipment` is the specialisation for wheel chair accessibility on board a `Vehicle` providing information such as the number of wheel chair areas and the access dimmensions.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Vehicle Passenger Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WheelchairVehicleEquipment` is a `VehicleEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Vehicle Passenger Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WheelchairVehicleEquipment` has a number of wheel chair available</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Vehicle Passenger Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WheelchairVehicleEquipment` has an access dimmensions</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Vehicle Passenger Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `TypeOfAccessibilityTools` is a classification for `AccessibilityTool` used by or available from `AssistanceService`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. wheelchair, walking stick, audio navigator, visual navigator, etc.</td>
    <td class="org-left">TMv6 NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfActivation` is a classification of real-time processes that are activated when vehicles passes an `ActivationPoint` or an `ActivationLink`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfAssistanceService` is a classification of `AssistanceService`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. boarding assistance, onboard assistance, porterage,foreign language, sign language translation, etc.</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfBoardingPosition` is a classification of `BoardingPosition`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfCateringService` is a classification of `CateringService`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. beverage vending machine, buffet, food vending machine, restaurant, snacks, torlley service, no beverages available, no food available.</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfCheckConstraint` is a classification of `CheckConstraint`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. a ticket collection, ticket purchase, baggage check-in, incoming customs, outgoing customs, tax refunds, etc.</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfCommunicationService` is a classification of `CommunicationService`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. free wifi, public wifi, phone, movile coverage, internet, video entertainment, audio entertainment, post box, post office, business services</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfCongestion` is a typology of congestions resulting from `CheckConstraint`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. no waiting, queue, crowding, full</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfCoupling` is a classification for `Coupling` of `BlockPart`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfCycleStorageEquipment` is a classification of `CycleStorageEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. racks, bars, railings, etc.</td>
    <td class="org-left">NT Parking Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfDeliveryVariant` is a classification of a `DeliveryVariant`</td>
    <td class="org-left">g</td>
    <td class="org-left">The way of delivering a `Notice`: by vocal announcement, by visual display, issuing printed material</td>
    <td class="org-left">CC Notice Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfDirectionOfUse` is the direction in which `Equipment` can be used</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. up, down, level, one way, both way, etc.</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfEmergencyService` is a typology of emergency services</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. police, first aid, sos point, cctv</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfEntity` is a classification of `Entity`</td>
    <td class="org-left">g</td>
    <td class="org-left">for instance according to the domain in which they are defined or used.</td>
    <td class="org-left">CC Generic Entity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfFacility` is a classification of a `Facility` or a `FacilitySet`.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfFareClass` is a classification for fare classes</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. first class, second class, business class, etc.</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfFlexibleService` is a typology of flexibles `Service`.</td>
    <td class="org-left">g</td>
    <td class="org-left">The type of flexibiliity can be defined at `JourneyPattern` level or at `PointInJourneyPattern` level in case of mixed types of flexible service inside the same `JourneyPattern`. \\\\ - Virtual line service; \\\\ - flexible service with main route; \\\\ - corridor service; \\\\ - fixed stop area-wide flexible service; \\\\ mixed types of flexible service (not at `Point` level) ;</td>
    <td class="org-left">TI Flexible Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfFrame` is a classification of `VersionFrame` according to a common purpose.</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. line descriptions for line versions, vehicle schedules, operating costs; \\\\ A `TypeOfFrame` is ruled by a unique `TypeOfValidity`.</td>
    <td class="org-left">CC Generic Version Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfGenderLimitation` is a classification for `GenderLimitation`</td>
    <td class="org-left">g</td>
    <td class="org-left">Mainly for `SanitaryEquipment`, e.g. male only, female only, both.</td>
    <td class="org-left">NT Passenger Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfHandrail` is a classification of `Handrail`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. one side, both sides</td>
    <td class="org-left">NT Stair Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfHireService` is a classification of `HireService`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. car hire, motor cycle hire, cycle hire, recreational device hire</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfJourneyPattern` is a classification of `JourneyPattern` used to distinguish other categories of `JourneyPattern` than `ServiceJourneyPattern` and `DeadRunPattern`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfLine` is a classification of `Line`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfLink` is a classification of `Link` to express the different functional roles of `Link`.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfLinkSequence` is a classification of `LinkSequence` used to define the different functions a `LinkSequence` may be used for</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. `Route`, road, border line, etc.</td>
    <td class="org-left">CC Generic Point & Link Sequence Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfLocalService` is a generic abstract classification of `LocalService`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfLuggageLocker` is a classification for `LuggageLockerEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. left luggage, lockers, bike carriage, porterage, free trolleys, pais trolleys, etc.</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfMoneyService` is a classification of `MoneyService`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. cash machine, bank, insurance, bureau of change</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfNotice` is a classification for `Notice`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Notice Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfOperation` is a classification of `Operation` to express the different fuctional roles of a department</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfOrganisation` is a classification for `Organisation` according to their activity</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. public transport company, an IT company, etc.</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfPassage` is a classification for spaces to express how the space can be used as a passage</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. pathway, corridor, overpass, underpass, tunnel, etc.</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfPassengerInformationEquipment` is a classification for `PassengerInformationEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. next stop indicator, stop announcements, passenger information facility</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfPaymentMethod` is a classification for payment method</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. cash, credit card, debit card, travel card, contactless travel card, mobile phone, token, etc.</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfPlace` is a classification for `Place`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfPoint` is a classification of `Point` according to their functional purpose</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfPointOfInterestSpace` is a classification for `PointOfInterestSpace`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Point Of Interest Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfProductCategory` is a classification for `VehicleJourney` to express some common properties of journeys for marketing and fare products</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfQuay` is a classification for `Quay`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfRelationToVehicle` is a classification of the way a `VehicleStoppingPosition` is used</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. front left, front right, back left, driver left, driver right.</td>
    <td class="org-left">NT Vehicle Stopping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfResponsabilityRole` is a classification of `ResponsabilityRole`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. data ownership</td>
    <td class="org-left">CC Responsability Role Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfRetailService` is a classification of `RetailService`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. food, newspaper, tobacco, health hygiene, beauty, fashion accessories, bank finance insurance, tourism, photo booth</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfSanitaryFacility` is a classification for `SanitaryEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. a toilet, wheelchair access toilet, shower, baby change, wheelchair baby change</td>
    <td class="org-left">NT Passenger Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfSeatingEquipment` is the classification of `SeatingEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfServiceNature` is a classification for service available for a `CheckConstraint`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. serlf-service machine, counter service.</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfShelter` is a classification for `ShelterEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">It mentions `Shelter` instead of `ShelterEquipment`</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfStopPlace` is a classification for `StopPlace`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. simple, complex, multimodal</td>
    <td class="org-left">NT Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfStopPoint` is a classification of `ScheduledStopPoint` used for instance to characterize the equipment to be installed at `Stops`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. post, shelter, seats, etc.</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfSuitability` is a classification for `Suitability`</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e. assessments as regards a possible `Suitability` of `Access` acording `UserNeed`</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfSurface` is a classification for `RoughSurface` types</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfTicket` is a classification for tickets available at a `TicketingEquipment` g</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. standard, concession, promotion, group, season, travel card, etc.</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfTrafficControlPoint` is a classification of `TrafficControlPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfTrainElement` is a classification of `TrainElement`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfTransfer` is a classification of `Transfer`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfUserNeed` is a classification of `UserNeed`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfWaitingRoom` is a classification of `WaitingRoomEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    </tbody>
    </table>


<a id="orgc5e4605"></a>

# UC2 Accesible coaches

1.  Facts

    <table id="org2c8bd7e" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Fact/Competency Question</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A coach must be accessible</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC2</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach must have an Entrance accessible</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC2</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach must have an Exit accessible</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC2</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach has/have reserved seats for people with dissabilities or functionally diverse</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC2</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach must have reserved seats for people carrying a wheelchair or a baby buggy</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC2</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Every reserved seat must have a sensor with the states free/busy</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC2</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The sensor must be updated everytime it changes.</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC2</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The status of the sensor must be recorded</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC2</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a `trip` may have a `wheelchair_accessible`</td>
    <td class="org-left">r</td>
    <td class="org-left">Values for `wheelchair_accessible`: 0, no information available; 1, one seat at least; 2, not availabe</td>
    <td class="org-left">gtfs trips.txt</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EncumbranceNeed` is a specific `UserNeed`</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e. a requirement of a `Passenger` travelling with luggage, animal or any other object requiring special arrangements to access `PublicTransport`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EncumbranceNeed` is an `UserNeed`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `UserNeed` is a user's need for a particular `Suitability`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Suitability` is a statement of whether a particular `UserNeed` can be met. It can be used to state wheter a site can be accessed by a passenget with a particular `UserNeed`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` may have one or more `UserNeed`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MedicalNeed=is a specific =UserNeed`</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e. a requirement of a `Passenger` as regards medical constraint (e.g. allergy) to access `PublicTransport`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MedicalNeed` is a `UserNeed`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MobilityNeed` is a specific `UserNeed`</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e a constraint of a `Passenger` as regards his mobility, e.g. wheelchair, assisted wheelchair&#x2026;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MobilityNeed` is a `UserNeed`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PsychosensoryNeed` is a specific `UserNeed`</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e. a constraint of a passenger as regards his psycho-sensory impairments, such as visual impairment, auditory impairment, averse to confined spaces&#x2026;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Entrance` is the physical `Entrance` or `Exit` to/from a `Site`. May be a door, barrier, gate, revolving door or other recognizable `Point` of `Access`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Entrance` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EntranceEquipment` is a specialisation of `PlaceAccessEquipment` for `Entrance`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EntranceEquipment` is a `PlaceAccessEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EquipmentPlace` is a `SiteComponent` containing `Equipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Place Equipment Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EquipmentPlace` is an `SiteComponent`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Place Equipment Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteComponent` may have `EquipmentPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Place Equipment Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EquipmentPosition` is the location of the `EquipmentPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6, NeTEx Part 1 v29</td>
    <td class="org-left">NT Place Equipment Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EscalatorEquipment` of `StairEquipment` for `Escalator`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Place Equipment Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `EscalatorEquipment` is a `StairEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Place Equipment Location Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StairEquipment` is the specialisation of `PlaceAccessEquipment` for `Stairs`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stair Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stair` can be a stair, escalator, staircase, etc.</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stair Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StairEquipment=is a =PlaceAccessEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stair Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StairCaseEquipment` is the specialisation of `StairEquipment` for staircases.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stair Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StairCaseEquipment` is a `StairEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stair Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TravelatorEquipment` is a specialisation of `PlaceAccessEquipment` for travelators</td>
    <td class="org-left">g</td>
    <td class="org-left">Provides travelator properties like speed</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stair Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteFacilitySet` is a set of `Facility` available for a `SiteElement`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteFacilitySet` have two or more `Facility`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteElement` may have a `SiteFacilitySet`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Facility` is a named amenity availabe for the public at a `Site` or on a `Service`. A `Facility` has no further properties other than a name. An `Equipment` or `LocalService` is used to describe the further properties provided as part of a particular `Facility`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` can use a `Facility`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Equipment` must have a `Facility`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FacilityRequirement` is a classification of `PublicTransportVehicle` according to the facilities available on the `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FacilityRequirement` is a classification of `PublicTransportVehicle`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FacilitySet` is a set of `Facility` available for a `ServiceJourney` or a `JourneyPart`.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model. The set may be available only for a specific `VehicleType` within the `Service`</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourney` may have a `FacilitySet`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPart` may have a `FacilitySet`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceFacilitySet=is a set of =Facility` available for specific `VehicleType` possibly only for a `Service`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. carriage equipped with low floor\\\\ service as `ServiceJourney` or `Journey`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Journey` is a `Service` =</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourney` is a `Service`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceFacilitySet` is a set of `Facility`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceFrame` is a set of `Network` `Service` `Data` to which the same `ValidityCondition` has been assigned</td>
    <td class="org-left">g</td>
    <td class="org-left">and other data logically related to these</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">Service Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceFrame` is `Data`</td>
    <td class="org-left">c</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">Service Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  

3.  Competency Questions

    <table id="org336582a" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Fact/Competency Question</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>


<a id="org2be2f73"></a>

# UC3 Public WC/Restrooms at Stops

1.  Facts

    <table id="orge74294c" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Facts</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A `Stop` may have a WC</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have a restroom</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WC` must have a changing table (baby changing facilities)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WC` must be unisex fully accessible</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have a lactation room</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WC` may have a potty.</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A WC must have baby cnag</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The accessible WC doors are not automatic</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The toilets must have locks.</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The toilets must have an alarm key</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="orgf4c8fa6" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Facts</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>


<a id="orge5337c8"></a>

# UC4 Transport Facilities

1.  Facts

    <table id="org9b21816" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Facts</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A `passenger` plans a `trip`</td>
    <td class="org-left">r</td>
    <td class="org-left">passenger is named in gtfs stops.txt and gtfs pathways.txt; trip is named in the name of trips.txt</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` follows a `route`</td>
    <td class="org-left">r</td>
    <td class="org-left">route id in the name of gtfs routes.txt</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Mean` has one or more `VehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">A `Mean` is quoted in `VehicleMode`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleMode` is a characterisation of the public transport operation according to the means of transport (bus, tram, metro, train, ferry, ship)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleMode` is a characterisation of the `PublicTransportOperation`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PublicTransportOperator` is an `Operator`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` is a `Company` providing `PublicTransporService`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Bus` is a `MeanOfTransport`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Tram` a `MeanOfTransport`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Metro` is a `MeanOfTransport`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Train` is a `MeanOfTransport`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Ferry` is a `MeanOfTransport`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Ship` is a `MeanOfTransport`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Mode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` is the planned movement of a `PublicTransportVehicle` on a `DayType` from the `StartPoint` to the `EndPoint` of a `JourneyPattern` on a specified `Route`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PublicTransportVehicle` is a `Vehicle`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` has a `StartPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TemplateServiceJourney` is a `Passenger` carrying  `TemplateServiceJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">It may represent multiple `Journey`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TemplateServiceJourney` is ruled by a `Passenger`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Journey` may have a `TemplateServiceJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TemplateServiceJourney` can be shared by two or more `Journey`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TemplateVehicleJourney` is a repeating `VehicleJourney` for which a frequency has been specified, either as a `HeadwayJourneyGroup` or a `RhythmicalJourneyGroup`</td>
    <td class="org-left">g</td>
    <td class="org-left">It may thus represent multiple journeys</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` can have a `TemplateVehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HeadwayJourneyGroup` is a `TemplateVehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RhythmicalJourneyGroup` is a `TemplateVehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has an `Origin`</td>
    <td class="org-left">r</td>
    <td class="org-left">A `Trip` is not defined in TMv6 but is quoted in `Access` as "origin of the trip"</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` has an `EndPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">An `EndPoint` is quoted in `VehicleJourney`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has an `Destination`</td>
    <td class="org-left">r</td>
    <td class="org-left">A `Trip` is not defined in TMv6 but is quoted in `Access` as "destination of the trip"</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RhythmicalJourneyGroup` is a group of `VehicleJourney` following the same `JourneyPattern` having the same rhyth</td>
    <td class="org-left">g</td>
    <td class="org-left">Every hour between a specified start and end time</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger takes a mean of transport</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A trip has a begining</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A trip has an end</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger may exchanges means of transport in stops</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger gets into a coach</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger gets off the coach</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A sensor determines when a passenger takes off the coach</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach has a way to calc the amount of passengers travelling</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The number of passengers in the coach is updated every time it changes</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach may have a dedicated place to bring the bicycle</td>
    <td class="org-left">r</td>
    <td class="org-left">bicycleReservationsCompulsory</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `bikes_allowed` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `bikes_allowed` property have one value (0-2)</td>
    <td class="org-left">r</td>
    <td class="org-left">- 0, empty;\\\\ - 1, at least one bicycle;\\\\ - 2, no bicycles allowed</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A stop may have a place to park the bicycle</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach may have a WC</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The WC of the coach must have a location</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The WC of the coach have a state (free/busy)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The state of the WC is spread in the information system</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A Stop may have a security locker area</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a Stop may have a shop area</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A shop area has a location</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A shop area has a schedule</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The information of the shop area is in the public information service</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A shop has types of facilities (PassengerCommsFacilities)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NeTEx part 1</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A communication service as the post office belongs to a classification of communication services</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NeTEx part 1</td>
    <td class="org-left">page 41</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A commercial service is classified as hire, money, retail, refreshments or communication services</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NeTEx part 1</td>
    <td class="org-left">page 797</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A type of refreshment service is part of a local commercial Service</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NeTEx part 1</td>
    <td class="org-left">page 44</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A Stop may have a park&ride parking</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A park&ride parking is a type of ParkingTypeEnum</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NeTEx part 1</td>
    <td class="org-left">page 867</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Zone` is a two-dimensional (dimension 2) `Place` within the `ServiceArea` of a `PublicTransportOperator` (`AdministrativeZone`, `TariffZone`, `AccessZone`, etc.)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceArea` may have a `Zone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ComplexFeature` is an aggregate of `SimpleFeature` and other `ComplexFeature`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ComplexFeature` has two or more `SimpleFeature`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ComplexFeature` may have one or more `ComplexFeature`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ComplexFeatureProjection` is an oriented correspondence from one `ComplexFeature` in the source layer, onto an `Entity` in a target layer: e.g. `Point`, `ComplexFeature`, within a defined `TypeOfProjection`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfProjection` is a classification of the projections according to their functional purpose, the source and target layers</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfProjection` may have a functional purpose</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfProjection` may have a source</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfProjection` may have target layers</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointProjection` is an oreinted correspondence form one `Point` of a source layer onto a `Entity` in a target layer.</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. `Point`, `Link`, `LinkSequence`, `ComplexFeature`, within a defined `TypeOf`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SimpleFeature` is an abstract representation of `ElementaryObject` related to the spatial representation of the `Network`.</td>
    <td class="org-left">g</td>
    <td class="org-left">- A `Point` (0-dimensional object);\\\\ - `Link` (1-dimensional object); \\\\ - and `Zone` (2-dimensional object). CC Generic Zone and Feature Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SimpleFeature` is an `ElementaryObject`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` is an `ElementaryObject`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Link` is an `ElementaryObject`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Zone` is an `ElementaryObject`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Network` is a named grouping of `Line` under which a `TransportNetwork` is known.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Network` has 2 or more `Line`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TransportNetwork` is a `Network`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OvertakingPossibility` is a `NetworkRestriction` specifying a `Point` or a `Link` where `Vehicle` of specified `VehicleType` are or are not allowed to overtake each other</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` may have an `OvertakingPossibility`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleType` may have an `OvertakingPossibility`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Place` is a `GeographicPlace` of any type which may be specified as the `Origin` or `Destination` of a `Trip`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Place` may be represented as a `Point` (dimension 0), a `RoadSection` (dimension 1) or a `Zone` (dimension 2)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Site` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Site` is a well-known `Place` to which a `Passenger` may refer to indicate the `Origin` or a `Destination` of a `Trip`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceSite` is a sub-type of `Site` other than a `Operator` which is of specific interest for the `Operator`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Level` is an identified storey within an interchange building or `Site` on which `SiteComponent` reside</td>
    <td class="org-left">g</td>
    <td class="org-left">A `PathLink` may connect components on different `Level` \\\\ A storey can be: ground, first, basement, mezzanine, etc.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PathLink` is a link within a `Place` or between two `Place` that represents a step in a possible route for pedestrians, cyclists or other out-of-vehicle passengers</td>
    <td class="org-left">g</td>
    <td class="org-left">It is possible but not mandatory that a `PathLink` projects onto a more detailed set of infrastructure or mapping links that plot the spatial course, allowing it to be represented on maps and to tracking systems</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Path & Navigation Path Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PathLinkEnd` is the beginning or end `Site` for a `PathLink`</td>
    <td class="org-left">g</td>
    <td class="org-left">May be linked to a specific `Level` of the `Site`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Path & Navigation Path Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PathLinkInSequence` is a step of a `NavigationPath` indicating traversal of a particular `PathLink` as part of a recommended `Route`.</td>
    <td class="org-left">g</td>
    <td class="org-left">The same `PathLink` may ocurr in different sequences in different `NavigationPath`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Path & Navigation Path Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PathJunction` is a designated `Point`, inside or outside of a `StopPlace` or `PointOfInterest` at which to or more `PathLink` may connect or branch.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Path & Navigation Path Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `NavigationPath` is a designated `Path` between two `Place`</td>
    <td class="org-left">g</td>
    <td class="org-left">May include an ordered sequence of `PathLink`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Path & Navigation Path Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `NavigationPathAssignment` is the allocation of a `NavigationPath` to a specific `StopPointAssignment`</td>
    <td class="org-left">g</td>
    <td class="org-left">For example to indicate the path to be taken to make a `Connection`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Path Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceInSequence` is a `Point` traversed by a `NavigationPath` in sequence, connected by a `PathLink` to the next `Point`. May be a `Place`, `PathJunction` or `Point`.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Path Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceLigthing` is a specialisation of `PlaceEquipment` for `LightingEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. lamp post</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceLighting` is a `PlaceEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LightingEquipment` has a `PlaceLighting`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Access Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Site` may have one or more `Level`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Site` may have one or more `SiteComponent`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteComponent` reside on a `Site`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `Accomodation` is the set of characteristics available on a `Service`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `ActivatedEquipment` is a state of the `Equipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `ActivationPoint` is a `Point` where a control process is activated</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `ActivationLink` is a `Link` where a control process is activated</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Link` is an oriented spatial object of dimension 1 with view to the overall description of a network describing a connection between two points</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Link` has a `LinkSequence`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Sequence Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `ActualVehicleEquipment` is an `Item`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Actual Vehicle Equipment</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `ActualVehicleEquipment` is an `Item` of `Equipment` of a particular type in an individual `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Actual Vehicle Equipment</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` has an `ActualVehicleEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Actual Vehicle Equipment</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Equipment` has an `Item`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Actual Vehicle Equipment</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` carries `Passenger`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PurposeOfEquipmentProfile` is a functional purpose which requires a certain set of equipment of different types put together in a `VehicleEquipmentProfile`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleEquipmentProfile` is each instantiation of this entity which gives the number of items of one `TypeOfEquipment` a `VehicleModel` should contain for a given `PurposeOfEquipmentProfile`</td>
    <td class="org-left">g</td>
    <td class="org-left">The set of instantiations for one `VehicleModel` and one purpose gives one complete profile.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfEquipment` is a classification of `Equipment` to be installed at `StopPlace` or `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DestinationDisplay` is an advertised destination of a specific `JourneyPattern`, usually displayed on a `HeadingSign` or at other on-board locations</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPattern` may have a `DestinationDisplay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPattern` may have a `DestinationDisplayVariant`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DestinationDisplayVariant` is an advertised destination of a specific `JourneyPattern`, usually displayed on a `HeadingSign` or at other on-board locations</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DestinationDisplay` is usually displayed on a `HeadingSign`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DestinationDisplayVairant` is usually displayed on a `HeadingSign`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DisplayAssignment` is the assignment of one `ScheduledStopPoint` and one `JourneyPattern` to a `PassengerInformationEquipment` specifiying that information on the `ScheduledStopPoint` and the `JourneyPattern` wil be provided (e.g. displayed, printed)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerInformationEquipment` has a `DisplayAssignment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerInformationEquipment` is a public transport information piece of `Equipment`, as for instance terminals (on street, at information desks, telematic, etc.) or printed material (leaflets displayed at stops, booklets&#x2026;)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerInformationEquipment` is an `Equipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InformationDesk` is a `PassengerInformationEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StreetDesk` is a `PassengerInformationEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VirtualDesk` is a `PassengerInformationEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Leaflet` is a `PassengerInformationEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Booklet` is a `PassengerInformationEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LogicalDisplay` is a set of data than can be assembled for assignment to a physical `PassengerInformationEquipment` or to a logical channel such as web or media.</td>
    <td class="org-left">g</td>
    <td class="org-left">It is independent of any physical embodiment</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LogicalDisplay` is a set of data</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LogicalDisplay` may have a set of `DisplayAssignment`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LogicalDisplay` corresponds to a `SiriStopMonitoringPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerInformationEquipment` displays `LogicalDisplay`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Information Display Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DynamicStopAssignment` is the dynamic association of a `ScheduledStopPoint` with the next available `StopPlace`, `Quay` or `BoardingPosition` within a `StopPlace`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopAssignment` is the allocation of a `ScheduledStopPoint` to a specific `StopPlace` for either `ServiceJourney` or `VehicleService`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleService` is a `Workplan` for a `Vehicle` for a whole day planned for a specific `DayType`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Workplan` is a plan</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HeadingSign` is the specialisation of `SignEquipment` for headings providing information like `DirectionName`, `LineName`, etc.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Sign Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HeadingSign` is a `SignEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Sign Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SignEquipment` is the specialisation of `PlaceEquipment` for `Sign`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Sign Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceEquipment` is an item of equipment of a particular type actually available at a location within a `Place`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Sign Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceEquipment` is an `Equipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Equipment` is an item of `Equipment` installed either fixed (`PlaceEquipment`) or on-board vehicles (`VehicleEquipment`). A `Service` (`LocalService` such as `LeftLuggage`, `TicketingService` is considered as immaterial `Equipment` as well</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleEquipment` is an `Equipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SeatingEquipment` is a specialisation of `PlaceEquipment` describing the properties of seating</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SeatingEquipment` is a `PlaceEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TicketingService` is the specialization of `LocalService` for ticketing, providing ticket counter and online purchase information, also associated with payment method and `TypeOfTicket`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TicketingService` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LocalService` is a named service relating the use of the `Site` or transport services at a particular location, for example porterage, assistance for disabled users, booking offices, etc. The service may have a `ValidityCondition` associated with it. A `LocalService` is treated as a form of immaterial `Equipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LocalService` is a `Equipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Porterage` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ShelterEquipment` is the specialisation of `WaitingEquipment` for a shelter</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ShelterEquipment` is a `WaitingEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WaitingEquipment` is the specialisation of `StopPlaceEquipment` for `WaitingEquipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. shelter, waiting room, etc.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceEquipment` is the specialisation of `PlaceEquipment` for `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WaitingRoomEquipment` is the specialisation of `WaitingEquipment` for `WaitingRoom`</td>
    <td class="org-left">g</td>
    <td class="org-left">Classified by `TypeOfWaitingRoom`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WaitingRoomEquipment` is a `WaitingEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MoneyService=is the specialisation of =LocalService` dedidated to `MoneyService`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MoneyService` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AssistanceService` is the specialisation of `LocalService` for assistance providing information like language, accessibility trained staff, etc.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AssistanceService` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CateringService` is the specialisation of `LocalService` dedicated to catering service</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CateringService` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfCateringService` is a classification of `CateringService`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. beverage vending machine, buffet, food vending machine, restaurant, snacks, trolley service, no beverages available, no food available.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CateringService` has a `TypeOfCateringService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleChargingEquipment` is a specialisation of `PlaceEquipment` for `Vehicle` charging</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleChargingEquipment` is a `PlaceEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CycleOperatingEquipment` is a specialisation of `PlaceEquipment` describing cycle parking equipment</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CycleOperatingEquipment` is a `PlaceEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CycleOperatingEquipment` is for `Cycle`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LuggageLockerEquipment` is he specialisation of `StopPlaceEquipment` for `LuggageLocker`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LuggageLockerEquipment` is a `StopPlaceEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteEquipment` is the specialisation of `PlaceEquipment` for `Site`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrolleyStandEquipment` is the specialisation of `StopPlaceEquipment` for trolley stands</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrolleyStandEquipment` is a `StopPlaceEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceEquipment` is an item of a particular type actually available at a `Location` within a `Place`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PlaceEquipment` is an `Equipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteComponent` is an `Element` of a `Site` describing a part of its structure. `SiteComponent` share common properties for data management, accessibility and other features.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Site` may have `SiteComponent`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteElement` is a type of `AddressablePlace` specifying common properties of a `Site` or a `SiteComponent` to describe it</td>
    <td class="org-left">g</td>
    <td class="org-left">Including `Accessibility`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteElement` is an `AddressablePlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Site Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteComponent` is an `Equipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">According to NT Site Model, a `SiteComponent` is an "element" but there are not other elements than `Equipment` as defined in CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CheckConstraint` is a characteristic of a process that takes place at a `SiteComponent` such as check-in, security screening, ticket control or immigration, that may potentially incur a time penalty that should be allowed for when `JourneyPlanning`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Equipment` may have a `CheckConstraint`</td>
    <td class="org-left">r</td>
    <td class="org-left">According to NT Site Model, a `SiteComponent` is an "element" but there are not other elements than `Equipment` as defined in CC Generic Equipment Model, so and `Equipment` may have a `CheckConstraint`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfAccessFeature` is a classification of `AccessFeature` for `CheckConstraint`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. barrier, narrow entrance, confined psace, queue management, etc.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CheckConstraintDelay` is a `TimePenalty` associated with a `CheckConstraint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CheckConstraint` may have a `CheckConstraintDelay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CheckConstraintDelay` is a `TimePenalty`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimePenalty` is a `DurationDescription`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">W3C Time Ontology in OWL</td>
    <td class="org-left"><https://www.w3.org/2001/sw/BestPractices/OEP/Time-Ontology></td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CheckConstraintThroughput` is the number of `Passenger` who can pass through it in a specified interval</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CheckConstraintThroughput` has an integer number (of `Passenger`)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CheckConstraintThroughput` has a `DurationDescription`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Check Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfService` is a classification for `VehicleJourney` and `SpecialService` to express some common properties of `Journey` to be taken into account in the scheduling and/or operations control process.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfService` are a set of properties</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfService` is a classification</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org77708a3" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">CQ</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>


<a id="org0cd2014"></a>

# UC5 Transport issues

1.  Facts

    <table id="org4e95210" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Fact/Competency Question</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A `Passenger` makes a `Trip`</td>
    <td class="org-left">r</td>
    <td class="org-left">The journey made by the passenger</td>
    <td class="org-left">GTFSvsTM</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` makes a `VehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">The journey made by the vehicle</td>
    <td class="org-left">TFSvsTM</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleModel` is a classification of `PublicTransportVehicle` of the same `VehicleType`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. according to equipment specifications or model generation</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehiclePositionAlignment` is the alignment of a particular `BoardingPosition` with the entrance of a `Vehicle` as the result of positioning the `Vehicle` at a particular `VehicleStoppingPlace`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle Stopping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehiclePositionAlignment` is the position of the `Vehicle`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle Stopping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehiclePositionAlignment` happens in a `VehicleStoppingPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle Stopping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` has a `BoardingPosition`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle Stopping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BoardingPosition` happens in a `VehicleStoppingPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle Stopping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleScheduleFrame` is the set of all `Block` defined for a specific `DayType` to which the same `ValidityCondition` have been assigned.</td>
    <td class="org-left">g</td>
    <td class="org-left">Usually defined for a specific `GroupOfLine`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">Vehicle Schedule Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleServicePart` is a part of a `VehicleService` composed of one or more `Block` and limited to periods spent at the `Garage` managing the `Vehicle` in question.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleServicePart` is a part of a `VehicleService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleServicePart` is composed by two or more `Block`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleServicePart` does not happen in `Garage`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleStoppingPosition` is the stopping position of a `Vehicle` or one of its components</td>
    <td class="org-left">g</td>
    <td class="org-left">- May be specified as  a `Zone` corresponding to the bounding polygon of the vehicle; \\\\ Two or more `Point` corresponding to parts of the vehicle such as a door.\\\\ - If given as a single `Point`, indicates the position for the door relative to an indicated side of the `Vehicle`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle Stopping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleTypeAtPoint` is the number of `Vehicles` of a specified `VehicleType` which may wait at a specified `Point` at any one time.</td>
    <td class="org-left">g</td>
    <td class="org-left">If the capacity is 0, then that type of `Vehicle` may not stop there.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleTypeAtPoint` is a number</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` may have a `VehicleTypeAtPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleTypePreference` is the preference for the use of a particular `VehicleType` for a `ServiceJourneyPattern` depending on the `DayType` and `TimeDemandType`.</td>
    <td class="org-left">g</td>
    <td class="org-left">The rank of preferences must be recorded. \\\\ Different `VehicleType` may be given the same rank.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourneyPattern` may have a `VehicleTypePreference`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleTypeStopAssignment` is the allocation of a `VehicleStoppingPosition` of a `VehicleType` for a particular `VehicleJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Stopping Position Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Via` is a secondary `HeadingSign` relevant for a certain part of the `JourneyPattern` advertising and onward intermediate destination to suplement the advertised (final) `Destintation` of `DestintationDisplay`</td>
    <td class="org-left">g</td>
    <td class="org-left">They call it heading but I mean it's `HeadingSign`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Via` is a `SignEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` follows one or more `Routes`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` has a `trip_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">A `trip` is defined in the name of gtfs trips.txt and in several definitions of TMv6</td>
    <td class="org-left">gtfs, TMv6</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` may have a `trip_headsign`</td>
    <td class="org-left">r</td>
    <td class="org-left">gtfs uses `trip_headsign` instead of `start-point` and it can change during a trip, overridden by specific values from `stop_id`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` may have a `trip_short_name`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` may have a `direction_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `direction_id` indicates the direction of travel for a trip (`VehicleJourney`)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a `direction_id` can be 0 (one way trip)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a `direction_id` can be 1 (round trip)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `block_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">Looks like a `Line`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `shape_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Several `Trips` may share the `block_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` can be a `DayType`, a `DatedVehicleJourney` or a `MonitoredVvehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">GTFSvsTM</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` is a sequence of two or more `Stops`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">GTFSvsTM</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` has a `Route`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">GTFSvsTM</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` has a named service</td>
    <td class="org-left">r</td>
    <td class="org-left">identifies the route or vehicle journey</td>
    <td class="org-left">GTFSvsTM</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` has a `route_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may be operated by several `agency_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">The inconsistency of route, trip and journey</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt, routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have at least one `agency_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt, routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` must have a `route_short_name`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` must have a `route_long_name`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have a `route_desc`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` must have a `route_type`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have a `route_url`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have a `route_color`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route_color` is expressed in hexadecimal</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A route may have a `route_text_color`</td>
    <td class="org-left">r</td>
    <td class="org-left">if ommited when `route_color` set, default value is `ffffff`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route_text_color` is expressed in hexadecimal</td>
    <td class="org-left">r</td>
    <td class="org-left">it must provide sufficent contrast whith `route_color`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` may have a `shape_dist_traveled` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `shape_dist_traveled` property has a non-negative float</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `shape_dist_traveled` is a sum of the distance in between `stops` in a `route`</td>
    <td class="org-left">r</td>
    <td class="org-left">interperetation of `shapes_dist_traveled`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` must have an `agency_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">gtfs identifies agencies as transit brands or transit agencies, although agencies and brands are not the same.</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` must have an `agency_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit brand or transit agency</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` must have an `agency_name`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` must have an `agency_name`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` may have a `brand`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` must have an `agency_url`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` must have an `agency_url`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency_url` is a URI</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` must have an `agency_timezone`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` must have an `agency_timezone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency_timezone` is a standard UTC timezone</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` may have a `agency_lang`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `agency_lang` is a standard language code ISO 639</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` may have an `agency_lang`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` may have an `agency_phone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` may have an `agency_phone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency_phone` is a string o numbers, spaces or symbols as `+`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` must have two or more stops</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5, TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` may have an `agency_fare_url`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency_fare_url` is an URI</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5, gtfs</td>
    <td class="org-left">agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `pickup_type` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pickup_type` property can have values: 0 or empty for regularly scheduled pickup; 1 for no pickup available; 2 for agency arrangement; or 3 for driver arrangement</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `drop_off_type` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `drop_off_type` property can have values: 0 or empty for regularly scheduled pickup; 1 for no drop off available; 2 for agency arrangement; or 3 for driver arrangement</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AllowedLineDirection` is an allowed `Direction` that can be used on a given `Route`. This can be used to validate the selection of allowed values</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AllowedLineDirection` is a `Direction`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Direction` is a classification for the general orientation of a `Route`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` is and ordered list of located `Point` defining one single path through the road (or rail) network.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RouteLink` is an oriented link between two `RoutePoint` allowing the definition of a unique path through the network</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RouteLink` has two `RoutePoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoutePoint` may have a `RouteLink`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoutePoint` is a `Point` used to define the shape of a `Route` through the `TransportNetwork`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoutePoint` is a `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TurnStation` is a `Place` where a `Vehicle` can revers its `Direction`</td>
    <td class="org-left">g</td>
    <td class="org-left">Often the `Place` is a `Terminus`. \\\\ From a `Route` to another of opposite `Direction` The</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TurnStation` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TurnAroundTimeLimit` is the maximum and/or minimum  time for which a vehicle may be scheduled to wait at a particular `TimingPoint` (often included in a `TurnStation`) without being returned to a `ParkingPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">This may be superseded by a `DeadRun`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` can revers in a `TurnStation`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` has a `Direction`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Direction` has an opposite</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoutingConstraintZone` is a `Zone` defining a `RoutingConstraint`.</td>
    <td class="org-left">g</td>
    <td class="org-left">The `Zone` may be defined by its contained `ScheduledStopPoint` or by its boundary points. \\\\ Example: if you board on this `Zone` you can't alight on this `Zone`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Routing Constraint Zone</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoutingConstraintZone` is a `Zone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Routing Constraint Zone</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Zone` is a two-dimensional `Place` within the `ServiceArea` of a `PublicTransportOperator`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. an administrative zone, a `TariffZone`, an `AccessZone`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Zone` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfZone` is a classification of `Zone`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ZoneProjection` is an oriented correspondence: from one zone in a source layer onto a target `Entity`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. `Point`, `ComplexFeature`, within a defined `TypeOfProjection`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Zone and Feature Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TariffZone` is a `Zone` used to define a zonal fare structure in a zone-counting or `zone-matrix` system</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TariffZone` is a `Zone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` may pass through the same `Point` more than once</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` may have `TimingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Authority` is the organisation under which the responsability of organising the transport service in a certain area is placed</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Transport Organizations Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Authority` is an `Organisation`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Transport Organizations Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Organisation` is a legally incorporated body associated with any aspect of the transport service</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServicedOrganisation` is a public or private `Organisation` for which `PublicTransportService` are provided on specific days</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. a school, university or work.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServicedOrganisation` is an `Organisation`.</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PublicTransportService` is a set of `ServiceJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AvailabilityCondition` is a `ValidityCondition` expressed in terms of temporal parameters and referring to `Day`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Availability Condition Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CompositeFrame` is a set of `VersionFrame` to which the same `ValidityCondition` have been assigned</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Composite Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CompositeFrame` is a set of `VersionFrame`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Composite Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CompositeFrame` has an `AvailabilityCondition`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Composite Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Day` is approximately the period of time during which the Earth completes one rotation around its axis. A solar day is the length of time which elapses between the Sun reaching its highest point in the sky two consecutive times</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">Wikipedia</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Day` may have `AvailabilityCondition`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Availability Condition Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ValidityCondition` is the condition used in order to characterise a given `Version` of a `VersionFrame`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Validity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ValidityCondition` consists of a parameter (e.g. date, triggering event, etc.) and its type of application (e.g. for, from, until, etc.).</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Validity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ValidityCondition` may have a `ValidityRuleParameter`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Validity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ValidityRuleParameter` is a user defined `ValidityCondition` used by a rule for selecting versions. E.g. river level > 1,5m and bad weather.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Validity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ValidityTrigger` is an external `Event` defining a `ValidityCondition`. E.g. exceptional flow of a river, bad weather, road closure for works</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Validity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ValidityCondition` may have a `ValidityTrigger`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Validity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ValidityCondition` must have a `Parameter`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Validity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ValidityCondition` must have a `TypeOfApplication`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Validity Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrafficControlPoint` is a `Point` where the traffic flow can be influenced</td>
    <td class="org-left">g</td>
    <td class="org-left">Examples are traffice lights (lanterns), barriers</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrafficControlPoint` is a `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BeaconPoint` is a `Point` where a `Beacon` or similar device to support the automatic detection of vehicles passing by is located</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BeaconPoint` is a `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Activation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` is a 0-dimensional `Node` of the `Network` used for the spatial description of the network. `Point` may be located by a `Location`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` has dimension 0</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Network` is a named grouping of `Line` under which a `TransportNetwork` is known</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LineNetwork` is the topological structure of a `Network` as a graph of `LineSection`.</td>
    <td class="org-left">g</td>
    <td class="org-left">This allows the branches and loops of a `Line` to be described as a whole</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Line Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LineSection` is a part of a `Network` comprising and edge between two nodes. Not directional</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Line Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LineSection` is a `LineNetwork`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Line Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LineShape` is the graphical shape of a `Link` obtainied from a formula or other means, using the `Location` of its limiting `Point` and depending on the `LocatingSystem` used for the graphical representation</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LineShape` is the graphical shape of a `Link`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Link` may have a `LineShape`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Projection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOnLink` is a `Point` on a `Link` which is not needed for `LinkDefinition` but may be used for other purposes</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. for purposes of automatic `Vehicle` monitoring, `Passenger` information of for driver information</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LinkProjection` is an oriented correspondence from one `Link` of a source layer onto an `Entity` in a target layers</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LinkSequence` is an ordered sequence either of `Point` or of `Link` defining a `Path` through the `Network`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. `LinkSequence`, `ComplexFeature`, within a defined `TypeOfProjection`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Sequence Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TransportNetwork` is a `Network`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CompoundBlock` is the work of a `Vehicle` during the time it is coupled to another `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` can be coupled to another `Vehicle`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CompoundBlock` is the work of a `Vehicle`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CompoundTrain` is a `VehicleType` composed of a sequence of more than one `Vehicle` of type `Train`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CompoundTrain` is a `VehicleType`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CompoundTrain` has 2 or more `Train`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleType` is a classification of `PublicTransportVehicle` according to the `Vehicle` scheduling requirements in mode and capacity (e.g. standard bus, double-deck, &#x2026;)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` has scheduling requirements</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` has a `Mode`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Mode` is any `MeanOfTransport`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Submode` is a variant of a `Mode`</td>
    <td class="org-left">g</td>
    <td class="org-left">As for instance international or domestic rail, rail being the `Mode`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Submode Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Train` is a `VehicleType` composed of a set of `TrainElement` in a certain order, i.e. of wagons assembled together and propelled by a locomotive or one of the wagons</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrainElement` is an elementary component of a `Train` (e.g. wagon, locomotive)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Wagon` is a `TrainElement`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Locomotive` is a `TrainElement`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrainComponent` is a specification of the order of `TrainElement` in a `Train`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrainComponentLabelAssignment` is the allocation of and advertised designation for a `Vehicle` or `VehicleElement` for `Passenger`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Train Component Label Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrainInCompoundTrain` is the specification of the order of `TrainElement` in `Train`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Train Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrainNumber` is the specification of codes assigned to particular one or more `VehicleJourney` when operated by one or more `Train` in a `CompoundTrain` according to a functional purpose (passenger information, operation follow-up, etc.)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrainNumber` is a code</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Train` may have a `TrainNumber`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TrainStopAssignment` is the association of a `TrainComponent` at a `ScheduledStopPoint` with a specific `StopPlace` and also possibly a `Quay` and `BoardingPosition`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Train Stop Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Country` is a jurisdictional geographic boundary</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Country` normally has a two  character IANA identifier</td>
    <td class="org-left">r</td>
    <td class="org-left"><https://en.wikipedia.org/wiki/List_of_tz_database_time_zones></td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PostalAddress` is a specification of `Address` refining it by using the attributes used for conventional identification for mail.</td>
    <td class="org-left">g</td>
    <td class="org-left">Comprises variously a building identifier, Street Name, Post code and other descriptions</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CrewBase` is a `Place` where `OperatingEmployee` (e.g. `Driver`) report on and register their work</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle & Crew Point Model.</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CrewBase` is a  `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle & Crew Point Model.</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OperatingEmployee` is a `Worker`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle & Crew Point Model.</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OperatingEmployee` works in the `PublicTransportNetwork`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle & Crew Point Model.</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Worker` is a `Person`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle & Crew Point Model.</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Driver` is an `OperatingEmployee`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle & Crew Point Model.</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DeadRun` is a non-service `VehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DeadRun` is a `VehicleJourney`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` has a `ServiceStatus`</td>
    <td class="org-left">r</td>
    <td class="org-left">Service or Non-service</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DeadRunPattern` is a `JourneyPattern` to be used for `DeadRun`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DeadRunPattern` is a `JourneyPattern`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Department` is an `OrganisationPart` specific to a purpose and/or organisational structure</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Department` is an `OrganisationPart`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OperatingDepartment` is a specific `Department` which administers certain `Line`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transports Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OperatingDepartment` is a `Department`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transports Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OrganisationUnit` is an `OrganisationPart` to which a set of responsabilities in a `PublicTransportCompany` for planning and control is assigned</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OrganisationUnit` is an `OrganisationPart`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OperationalContext` is a characterization of a set of operational objects, such as timing or `Link` determined either by a `Department` or by an `OrganisationalUnit`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PublicTransportCompany` is an `Operator`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OtherOrganisation` is a generic `Organisation` being neither an `Authority` neither a `PublicTransportOperator` (`TravelAgent`, `ManagementAgent`, etc.)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OtherOrganisation` is an `Organisation`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TravelAgent` is a specialisation of `Organisation` for `TravelAgent`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Additional Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TravelAgent` is an `Organisation`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Additional Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ManagementAgent` is a specialisation of `Organisation` for `ManagementAgent`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Additional Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ManagementAgent=is an =Organisation`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Additional Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GeneralFrame` is a set of data containing information, to which the same `ValidityCondition` have been assigned</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC General Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GeneralSign` is a specialisation of `SignEquipment` which are not `HeadingSign` nor `PlaceSign`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Sign Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GeneralSign` is a `SignEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Sign Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfEntities` is a set of `Entity` grouped together according to a `PurposeOfGrouping`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. grouping of stops known to the public by a common name.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Grouping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfEntities` have two or more `Entity`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Grouping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfEntities` has a `PurposeOfGrouping`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Grouping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PurposeOfGrouping` is a functional purpose for which group of elements are defined. The `PurposeOfGrouping` may be restricted to one or more types of the given object.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Grouping Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfLines` is a grouping of `Line` which will be commonly referenced for a specific purpose.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfLines` has two or more `Lines`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfLinkSequences` is a grouping of two or more `LinkSequence`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfLinks` is a grouping of `Link`</td>
    <td class="org-left">g</td>
    <td class="org-left">E.g. Ones managed by the same `Authority`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfOperators` is a group of `Operator` having for instance common schemes for fare collection or passenger information</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Organisations Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfPoint` is a classification of `Point` according to their functional purpose</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Transport Organisations Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` may have a `TypeOfPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Point & Link Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfServices` is a group of `Service` often known to its users by a name or a number</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Service` may have one (or more?) `GroupOfServices`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyHeadway` is a `HeadwayInterval` that is available for all the `VehicleJourney` running on the `JourneyPattern` for a given `TimeDemandType` at a given `TimingPoint`.</td>
    <td class="org-left">g</td>
    <td class="org-left">This is default value that can be superseded by `VehicleJourneyHeadway`. \\\\ This information must be consistent with `HeadwayJourneyGroup` if available</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyHeadway` is a `HeadwayInterval`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` may have a `JourneyHeadway`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Service Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourneyHeadway` is a `HeadwayInterval` that is available for a `VehicleJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">The delay between the previous and the next `VehicleJourney`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourneyHeadway` is a  `HeadwayInterval`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` may have a `VehicleJourneyHeadway`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourneyLayover` is a time allowance at the end of a specified `VehicleJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">This time supersedes any global layover or `JourneyPatterLayover`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` may have a `VehicleJourneyLayover`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourneyRunTime` is the time taken to traverse a specified `TimingLinkInJourneyPattern` on a specified `VehicleJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">This gives the most detailed control for the `VehicleJourney`. \\\\ This oversedes `DefaultServiceJourneyRunTime`, `JourneyPatternRunTime` and `DefaultDeadRunRunTime`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourneyWaitTime` is the time for a `Vehicle` to wait at a particular `TimingPointInJourneyPattern` on a specified `VehicleJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">This wait time will override the `JourneyPatternWaitTime`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` may have a `VehicleJourneyWaitTime`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` may have a `VehicleJourneyRunTime`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyLayover` is the time allowance at the end of each `Journey` on a specified `JourneyPattern`, to allow for delays and for other purposes</td>
    <td class="org-left">g</td>
    <td class="org-left">This `JourneyLayover` supersedes any global layover and may be supersede by a specific `VehicleJourneyLayover`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPattern` may have a `JourneyLayover`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyMeeting` is a time constraint for one or several `ServiceJourney` fixing interchanges between them and/or an external event</td>
    <td class="org-left">g</td>
    <td class="org-left">(e.g. arrival or departure of a feeder line, opening time of the theatre, etc.)</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourney` may have a `JourneyMeeting`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPartCouple` are two `JourneyPart` of different `VehicleJourney` served simultaneously by a train set up by coupling their single `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPartCouple` has 2 `JourneyPart` of different `VehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PurposeOfJourneyPartition` is an operational purpose changing within a `JourneyPattern` and with this subdividing the `ServiceJourney` into `JourneyPart`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Parking` is a designated `Location` for leaving vehicles such as cars, motorcycles and bicycles</td>
    <td class="org-left">g</td>
    <td class="org-left">These vehicles are not `PublicTransportVehicle`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingEntranceForVehicle` is an `Entrance` for vehicles to the `Parking` from the road.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingArea` is a marked zone within a `Parking` containing `ParkingBay`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingBay` is a place to park an individual vehicle</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingArea` has one or more `ParkingBay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingCapacity` is a `ParkingProperty` providing information about its capacity</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingComponent=is a generic component of a =Parking`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. `ParkingArea` or `ParkingBay`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingArea` is a `ParkingComponent`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingBay` is a `ParkingComponent`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingPassengerEntrance` is an entrance to the `Parking` for `Passenger` on foot or other out-of-vehicle mode, such as wheelchair.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingProperty` is a `Parking` specific property other than its capacity</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Parking Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfAccessibilityLimitation` is a classification for `AccessibilityLimitation`</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. audio, visual, step free, etc.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerAccessibilityNeed` is a `Passenger` 's requirement for accessibility, comprising one or more `UserNeed`.</td>
    <td class="org-left">g</td>
    <td class="org-left">For example, that he is unable to navigate stairs, or lifts, or has visual or auditory impairments. \\\\ It can be used to derive an accessibility constraint for the `Passenger`, allowing the computation of paths for those with specifically constrained mobility. Example: wheelchair, no lifts, no stairs</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerAccessibilityNeed` may have one or more `UserNeed`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Accessibility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerCarryingRequirement` is a classification of requirements for a `PublicTransportVehicle` according to the `Passenger` carrying capabilities of the `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerEquipment` is an item of equipment of a particular type actually available at a location within a `Place` or a `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerSafetyEquipment` is the specialisation of `PassengerEquipment` for `Passenger` safety.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassengerStopAssignment` is the allocation of a `ScheduledStopPoint` to a specific `StopPlace=for a =ServiceJourney`, and also possibly a `Quay` and `BoardingPosition`</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e. a `ScheduledStopPoint` of a `ServicePattern` or `JourneyPattern`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Stop Assignment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>
    
    1.  route\_type
    
        -   **0:** Tram, Streetcar, Light rail. Any light rail or street level system within a metropolitan area.
        -   **1:** Subway, Metro. Any underground rail system within a metropolitan area.
        -   **2:** Rail. Used for intercity or long-distance travel.
        -   **3:** Bus. Used for short- and long-distance bus routes.
        -   **4:** Ferry. Used for short- and long-distance boat service.
        -   **5:** Cable car. Used for street-level cable cars where the cable runs beneath the car.
        -   **6:** Gondola, Suspended cable car. Typically used for aerial cable cars where the car is suspended from the cable.
        -   **7:** Funicular. Any rail system designed for steep inclines.

2.  Competency Questions

    <table id="org49284cc" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <tbody>
    <tr>
    <td class="org-left">CQ</td>
    <td class="org-left">Comments</td>
    <td class="org-left">Source (provenance)</td>
    </tr>
    </tbody>
    </table>


<a id="org71a3bac"></a>

# UC6 Public Bicycles

1.  Facts

    <table id="org6e1bf9f" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Facts</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A passenger can buy a ticket for a public bike</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Bicycles are hosted in BikeStops</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A bicycle can go through bicycle paths</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Bikestops are located near stops or stopStations</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competition Questions

    <table id="org65bc031" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <tbody>
    <tr>
    <td class="org-left">Facts</td>
    <td class="org-left">Comments</td>
    <td class="org-left">Source (provenance)</td>
    </tr>
    </tbody>
    </table>


<a id="orgf738dbe"></a>

# UC7 TP Businness/services inside the PT network

1.  Facts

    <table id="org6e8abdd" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Fact/Competency Question</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A passenger may need to send a postcard</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC7</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger may need to make the passport</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC7</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger need to know what type of services</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC7</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org313bcec" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <tbody>
    <tr>
    <td class="org-left">Fact/Competency Question</td>
    <td class="org-left">Comments</td>
    <td class="org-left">Source (provenance)</td>
    </tr>
    </tbody>
    </table>


<a id="org218c729"></a>

# UC8 Transportation exchange

1.  Facts

    <table id="orge7d16c3" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Fact/Competency Question</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A `Trip` has an `arrival_time` in every `Stop`</td>
    <td class="org-left">r</td>
    <td class="org-left">intepretation of `arrival_time` in gtfs stop\_times.txt</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has a `departure_time` in every `Stop`</td>
    <td class="org-left">r</td>
    <td class="org-left">intepretation of `departure_time` in gtfs stop\_times.txt</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `arrival_time` may have a `timepoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of `timepoint` of gtfs stop\_times.txt</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `departure_time` may have a `timepoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of `timepoint` of gtfs stop\_times.txt</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `timepoint` can be 0 for approximate of 1 for exact</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of `timepoint` of gtfs stop\_times.txt</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` must have a `stop_sequence`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of `stop_sequence` in gtfs stop\_times.txt due to the fact it is calculated for stop\_times instead of trips</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop_sequence` is a non-negative integer</td>
    <td class="org-left">r</td>
    <td class="org-left">it doesn't need to be consecutive</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have a `stop_headsign`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop_headsign` substitutes to `trip_headsign` if its value is valid in every `Stop` of the `Trip`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have `Stops` at convenience</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` has a frequency value</td>
    <td class="org-left">r</td>
    <td class="org-left">Lines in TMv6 , Trips that operates on regular headways (time between trips) in gtfs frequencies.txt</td>
    <td class="org-left">TMv6, gtfs</td>
    <td class="org-left">frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `frequency` value is 0 if service does not follow a fixed schedule throughout the day</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `frequency` value is 1 if service follow a fixed schedule throughout the day</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` must have a `start_time` property</td>
    <td class="org-left">r</td>
    <td class="org-left">time at which the first vehicle departs from the first stop of the trip with the specified headway</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `start_time` is UTC</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC8</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` must\_have a `end_time` property</td>
    <td class="org-left">r</td>
    <td class="org-left">time at which service changes to a different headway (or ceases) at the first stop in the trip</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `end_time` is UTC</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC8</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` must have a `headway_secs` property</td>
    <td class="org-left">r</td>
    <td class="org-left">Time, in seconds, between departures from the same stop (headway) for the trip during the time interval specified by `start_time` and `end_time`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `headway_secs` is a non-negative integer</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `from_trip_id` property</td>
    <td class="org-left">r</td>
    <td class="org-left">Interpretation of gtfs-extensions in order to associate it to `Trip`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `from_trip_id` is a `trip_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">If a `Trip` has a `from_trip_id` property, it also has a `to_trip_id`, and viceversa</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC8</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `to_trip_id` property</td>
    <td class="org-left">r</td>
    <td class="org-left">Interpretation of gtfs extensions in order to associate it to `Trip`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `to_trip_id` is a `trip_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` may have a `from_route_id` property</td>
    <td class="org-left">r</td>
    <td class="org-left">Interpretation of gtfs extensions in order to associate it to `Route`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `from_route_id` is a `route_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` may have a `to_route_id` property</td>
    <td class="org-left">r</td>
    <td class="org-left">Interpretation of gtfs transfers.txt in order to associate it to `Route`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `to_route_id` is a `route_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOnRoute` is a `Route` `Point` used to define a `Route` with its order on that `Route`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PointOnRoute` is a `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TransferRestriction` is a constraint that can be applied on a `Connection` or `Interchange` between two `ScheduledStopPoint` preventing or forbidding the passenger to use it</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Routing Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Connection` may have a `TransferRestriction`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Routing Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Interchange` may have a `TransferRestriction`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Routing Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Transfer` connects at least two `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Connection` have at least two `ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ScheduledStopPoint` is a class of `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of `ScheduledStopPoint` of NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopArea` is a group of `ScheduledStopPoint` close to each other</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPointInJourneyPattern` is a `Point` in a `JourneyPattern` which is `ScheduledStopPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPointInJourneyPattern` is a `ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPointInJourneyPattern` is a `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ScheduledStopPoint` is a `Point` where a `Passenger` can board or alight from a `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` can board from `Vehicle` in a `ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of `ScheduledStopPoint` of NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` can alight from `Vehicle` in a `ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">interpretation of `ScheduledStopPoint` of NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have several `from_stop_id` property</td>
    <td class="org-left">r</td>
    <td class="org-left">it connects one different stop with another one. This is the "different stop".</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `from_stop_id` is a `stop_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have several `to_stop_id` property</td>
    <td class="org-left">r</td>
    <td class="org-left">it connects one different stop with another one. This is the "another one"</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `to_stop_id` is a `stop_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `to_stop_id` inherits to every `stop_id` if `stop_id` is location=1 (station)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `from_stop_id` inherits to every `stop_id` if `stop_id` is location=1 (station)</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `transfer_type` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer_type` property with value 0 is undefined</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer_type` property with value 1 means the departing `vehicle` is expected to wait for the arriving one</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer_type` property with value 2 means the transfer requires `min_transfer_time`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer_type` property with value 3 means it is not possible to make transfers.</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `min_transfer_time` is the minimum amount of time to transfer</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `min_transfer_time` is represented in seconds as a non-negative integer</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer` may have several `pathways`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `pathway_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `from_stop_id` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `to_stop_id` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `pathway_mode` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway_mode` is a enumeration of 1 or more Values</td>
    <td class="org-left">r</td>
    <td class="org-left">see below</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `is_bidirectional` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `is_bidirectional` value can be unidirectional</td>
    <td class="org-left">r</td>
    <td class="org-left">I wonder why a boolean was not chosen in this case</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `is_bidirectional` value can be bidirectional</td>
    <td class="org-left">r</td>
    <td class="org-left">but `pathway_mode=6` and `pathway_mode=7`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `length` property</td>
    <td class="org-left">r</td>
    <td class="org-left">This field is recommended for walkways (pathway\_mode=1), fare gates (pathway\_mode=6) and exit gates (pathway\_mode=7).</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `length` is expressed in non-negative meters</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `traversal_time` property</td>
    <td class="org-left">r</td>
    <td class="org-left">This field is recommended for moving sidewalks (pathway\_mode=3), escalators (pathway\_mode=4) and elevator (pathway\_mode=5).</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `traversal_time` is expressed in a positive integer</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `stairs_count` property</td>
    <td class="org-left">r</td>
    <td class="org-left">This field is recommended for stairs (pathway\_mode=2).</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stairs_count` property is a non-null integer</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathwaay` may have a `max_slope` property</td>
    <td class="org-left">r</td>
    <td class="org-left">This field is recommended for stairs (pathway\_mode=2).</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `max_slope` is a float</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `min_width` property</td>
    <td class="org-left">r</td>
    <td class="org-left">Minimum width of the pathway in meters. This field is highly recommended if the minimum width is less than 1 meter.</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `min_width` is a positive float</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `signposted_as` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `signposted_as` is a string</td>
    <td class="org-left">r</td>
    <td class="org-left">String of text from physical signage visible to transit riders</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `reverse_signposted_as` property</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `reverse_signposted_as` is a string</td>
    <td class="org-left">r</td>
    <td class="org-left">Same than the signposted\_as field, but when the pathways is used backward</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Address` is descripted data associated with a `Place` that can be used to describe the unique geographical context of a `Place` for the purposes of identifying it.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoadAddress` is an `Address`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PostalAddress` is an `Address`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TopographicPlace` is a type of `Place` providing the topographical context when searching for or presenting travel information, for example as the `Origin` or `Destination` of a `Trip`. It may be of any size (e.g. County, City, Town, Village) and of different specificity (e.g. Greater London, London, West end, Westminster, St James s).</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TopographicPlace` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TopographicPlace` provides topographic information</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoadAddress` is the specialisation of `Address` refining it by using the characteristics such as road number and name used for conventional identification of along a road</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoadAddress` is an `Address`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SchematicMap` is a map representing schematically the layout of the topographic structure of `Place=or the =PublicTransportNetwork`.</td>
    <td class="org-left">g</td>
    <td class="org-left">It can include a pixel projection of a set of `Entity` onto a bitmap image so as to support hyperlinked interactions.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Schematic Map Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AdministrativeZone` is the area of a district, a region, a city, a municipality or other area with which an `Organization` has a `ResponsabilityRol`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AdministrativeZone` is an `Area`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `District` has an `Area`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Region` has an `Area`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `City` has an `Area`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Municipality` has an `Area`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Organisation` has a `ResponsabilityRol`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Organisation` has an `AdministrativeZone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Organisation` may have `ContactDetails`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ResponsabilityRole` is a particular role an `Organisation` or an `OrganisationPart` as regards the responsability it will have as regards specific data</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. data origination, data augmentation, data aggregation, data distribution, planning, operation, control, ownership, etc.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Responsability Role Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Organisation` may have `ResponsabilityRole`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Responsability Role Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OrganisationPart` may have `ResponsabilityRole`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Responsability Role Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ResponsabilityRoleAssignment` is the assignment of one or more `ResponsabilityRole` to an `Organisation` or an `OrganisationPart` as regards the responsability it will have as regards specific data (e.g. ownership,  planning, etc.) and the management of this data (e.g. distribution, update, etc.)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Responsability Role Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ResponsabilityRole` has a `ResponsabilityRoleAssignment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Responsability Role Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ResponsabilitySet` is a list of possible responsabilities over one or more `Entity` in `Version`, resulting from the porcess of the assignment of `ResponsabilityRole` (usch as data origination, ownership, etc,) on specific data (instances) to `Organisation` or `OrganisationPart`.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Responsability Role Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ControlCentre` is an `OrganisationPart` form an operational team who are responsible for issuing commands to control the services</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OrganisationPart` is a part of an `Organisation` to which specific responsabilities upon the data and data management may be assigned</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OrganisationPart` may have one or more `OrganisationPart`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OrganisationPart` manages data</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Organisation Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AddressablePlace` is a type of `Place` to which `Passenger` may refer to indicate the `Origin` or a `Destination` of a trip and that is so specific that it has an `Address`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AddressablePlace` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Origin` may have an `AddressablePlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Destination` may have an `AddressablePlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Topographic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Block` is the work of a `Vehicle` from the time it leaves a `ParkingPoint` after parking until its next return to park at a `ParkingPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">Start time of  BLOCK in principle this can be derived from the Start time of the first journey and the preparation duration. End time of  BLOCK in principle this can be derived from the Start time of the last journey and the finishing duration.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` has a `Block`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Block` has one or more `BlockPart`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BlockPart` is a `JourneyPart` of a `VehicleJourney` in a `Block`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPart` is a part of a `VehicleJourney` created according to a specific functional purpose, for instance in siturations when vehicle coupling on separating occurrs.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPart` belongs to a `VehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ParkingPoint` is a `TimingPoint` where a `Vehicle` may stay unattended for a long time.</td>
    <td class="org-left">g</td>
    <td class="org-left">A `Vehicle` 's return to a `ParkingPoint` marks the end of a `Block`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle and Crew Point Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingPoint` is a `Point` against which the timing information necessary to build schedules may be recorded</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingPoint` is a `Point`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Connection` is the physical (spatial) possibility for a `Passenger` to change from one `PublicTransportVehicle` to another `PublicTransportVehicle` to continue the `Trip` determined by to `ScheduledStopPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">Different times may be necessary to cover the link between these points, depending on the kind of `Passenger`. NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Connection` has two `PublicTransportVehicle`</td>
    <td class="org-left">r</td>
    <td class="org-left">Different times may be necessary to cover the link between these points, depending on the kind of `Passenger`. NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have one or more `Connection`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ConnectionEnd` is one end of a `Connection`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Connection` has an `ConnectionEnd`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedBlock` is the work of a `Vehicle` on a particular `OperatingDay` from the time it leaves a `ParkingPoint` after parking until its next return to park at a `ParkingPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedBlock` is the work of a `Vehicle`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedBlock` happens on a `OperatingDay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `NormalDatedBlock` is a `DatedBlock` identical to a long-terms planned `Block`</td>
    <td class="org-left">g</td>
    <td class="org-left">Possibly updated according to short-term modifications decided by the control staff</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `NormalDatedVehicleJourney` is a `DatedVehicleJourney` identical to a long-term planned `VehicleJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">Possibly updated according to short-term modifications of the `ProductionPlan` decided by the control staff</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Dated Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` leaves a `ParkingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` is parked in a `ParkingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` returns to a `ParkingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ReliefOpportunity` is a time in a `Block` where a `Vehicle` passes a `ReliefPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">This opportunity may or may not be actually used for a relief</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ReliefPoint` is a `TimingPoint` where a relief is possible.</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e. a driver may take on or hand over a `Vehicle`. \\\\ The `Vehicle` may sometimes be left unattended.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedPassingTime` is a `PassingTime` on a particular `OperatingDay`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Passing Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedPassingTime` is a `PassingTime`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Passing Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PassingTime` is a time data concerning `PublicTransportVehicle` passing a particular `Point`; e.g. arrival time, departure time, waiting time.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Passing Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TargetPassingTime` is time data about when a `PublicTransportVehicle` should pass a particular `PointInJourneyPattern` on a particular `DatedVehicleJourney` in order to match the latest valid plan</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Passing Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimetableFrame` is a set of `TimetableData` to which the same `ValidityCondition` has been assigned</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">Timetable Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimetabledPassingTime` is a long-term planned time data concerning `PublicTransportVehicle` passing a particular `PointInJourneyPattern` on a specified `VehcleJourney` for a certain `DayType`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passing Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedVehicleJourney` is a particular `Journey` of a `Vehicle` on a particular `OperatingDay` including all modifications possibly decided by the control staff a</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Dated Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedVehicleJourney` is a `Journey`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Dated Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedVehicleJourney` happens on a `OperatingDay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Dated Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DatedVehicleJourney` may have modifications</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Dated Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` may have a `DatedVehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Dated Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OnBoardStay` is the permission to board early before the `Journey` or stay on board after it</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Journey` may have one or two `OnBoardStay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Facility Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DayOfWeek` is a particular week day</td>
    <td class="org-left">r</td>
    <td class="org-left">From Monday to Sunday</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DefaultConnection` is the physical (spatial) possibility for a `Passenger` to change from one `PublicTransportVehicle` to another `PublicTransportVehicle` to continue the `Trip`. It specifies default times to be used to change from one mode of transport to another at an area or national level as specified by a `TopographicPlace, =StopArea or =SiteElement`. It may be restricted to a specific `Mode` or `Operator` or only apply in particular direction of transfer, e.g. bus to rail may have a different time for rail to bus.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Connection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DefaultConnectionEnd` is the end of a `DefaultConnection`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Connection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `DefaultConnection`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Connection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DefaultConnection` have two `PublicTransportVehicle`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Connection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DefaultDeadRunRunTime` is the time taken to traverse a `TimingLink` during a `DeadRun`, for a specified `TimeDemandType`. This time may be superseded by the `JourneyPatternRunTime` or =VehicleJourneyRunTime=if these exist.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Time Demand Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Transfer` is a couple of `Point` located sufficiently near that it may represent for a `Passenger` a possibility to reach one of these `Point` when starting at the other one in a timescale which is realistic when carrying out a trip, e.g. `Access`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Connection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TransferEnd` is an `EndPoint` of a `Transfer`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TransferRestriction` is a constraint that can be applied on a `Connection` or `Interchange` between two `ScheduledStopPoint`, preventing or forbidding the `Passenger` to use it.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Routing Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Interchange` is the scheduled possibility for `Transfer` of `Passenger` between two `ServiceJourney` at the same or different `ScheduledStopPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteConnection` is the physical (spatial) possibility for a `Passenger` to change from one `PublicTransportVehicle` to another to continue the `Trip`.</td>
    <td class="org-left">g</td>
    <td class="org-left">- Determined by physical locations such as `Site` and/or its componentes and/or `Entrance`, in particular `StopPlace` and/or its components \\\\ - Different times may be necessary to cover the resulting distance, depending on the kind of `Passenger`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Connection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SiteConnectionEnd` is one end of a `SiteConnection`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Connection Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingLink` is an ordered paired of `TimingPoint` for which run times may be recorded.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Timing Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingLink` has at least a pair of `TimingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingLinkInJourneyPattern` is the position of a `TimingLink` in a `JourneyPattern`. This entity is needed if a `TimingLink` is repeated in the same `JourneyPattern`, and separate information is to be stored about each iteration of the `TimingLink`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Timing Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingPattern` is the subset of a `JourneyPattern` made up only of `TimingPoint` in `JourneyPattern`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Timing Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingPattern` is a `JourneyPattern`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Timing Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingPattern` has `TimingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Timing Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingPointInJourneyPattern` is a `Point` in a `JourneyPattern` which is a `TimingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingPointInJourneyPattern` is a `TimingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPattern` may have `TimingPointInJourneyPattern`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DefaultInterchange` is a quality parameter fixing the acceptable duration (standard and maximum) for an `Interchange` to be planned between two `ScheduledStopPoint`. This parameter will be used to control whether any two `VehicleJourney` serving those points may be in connection.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Interchange` has a `DefaultInterchange`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `DefaultServiceJourneyRunTime` is the default time taken by a `Vehicle` to traverse a `TimingLink` during a `ServiceJourney` for a specified `TimeDemandType`. This time may be superseded by the `JourneyPatternRunTime` or `VehicleJourneyRunTime` if these exist.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Time Demand Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimeDemandType` is an indicator of traffic conditions or other factors which may affect vehicle run or wait times. It may be entered directly by the scheduler or defined byt the use of `TimeBand`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Time Demand Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimeDemandTypeAssignment` is the assignment of a `TimeDemandType` to a `TimeBand` depending on the `DayType` and `GroupOfTimingLink`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Time Demand Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfTimingLink` is a set of `TimingLink` grouped together according to the similarity of `TimeBand` which are relevant to them. There may be a `GroupOfTimingLink` which covers all `TimingLink`, for use when different `GroupOfTimingLink` are not needed.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Timing Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfTimeBand` is a grouping of `TimeBand`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GroupOfTimeBand` has two or more `TimeBand`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Calendar Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleArea` is the specialisation of a `FlexibleQuay` (which is abstract) to identify what is the catchment area for a flexible service (so that a stop finder can find the nearest available types of transport). It is a named zone visited by a particular mode of transport. It is part of the site dataset rather than the service dataset, since it can be defined and exist independently of an actual service.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexxibleArea` is a `FlexibleQuay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleQuay` is a physical zone such as a section of a road where a `FlexibleService` is available on demand. The existance of the `Zone` makes the services visible to `Journey` planners looking for available services for an area</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleQuay` is a `Zone`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleService` has a `FlexibleQuay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleRoute` is the specialisation of `Route` for a `FlexibleService`. May include both point and zonal areas and ordered and unordered sections.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleService` has a `FlexibleRoute`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleRoute` is a `Route`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleLine` is the specialisation of `Line` for `FlexibleService`. As all the service on a `Line` may not all be flexible, flexibility itself is described at `JourneyPattern` level (meaning that a separate `JourneyPattern` is needed for each type of flexibiliby available for the line.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleLine` is a `Line`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleLinkProperties` is a set of properties describing the flexible characteristics of a `Link`. A composition is used with `Link` in order to avoid multiple inheritance and a type explosion of link subtypes.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexiblePointProperty` is a set of characteristics describing the possible flexibility of `Point`. A composition is used with `Point` in order to avoid multiple inheritance</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` may have a `FlexiblePointProperty`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleRoute` is a specialisation of `Route` for flexible service. May include both point and zonal areas and ordered and unordered sections.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleRoute` is a `Route`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleServiceProperty` is an additional characteristic of `FlexibleService`. A service may be partly fixed, partly flexible.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleService` may have some `FlexibleServiceProperty`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleStopAssignment` is the allocation of a `ScheduledStopPoint` to a specific `FlexibleStopPlace` and also possibly a `FlexibleArea` or `HileAndRideArea`. May be subject to a `ValidityCondition`</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e. a `StopPoint` of a `ServicePattern` or `JourneyPattern`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HailAndRideArea` is the specialisation of a `FlexibleQuay` to identify the catchment zone for a hail and ride service (so that a stop finder can finde the neares available types of transport). It is a named zone visited by a particular mode of transport and may be designated by a start point and end point on the road. It is part of the Site dataset rather than the service dataset, since it can be defined and exists independently of an actual service.</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HailAndRideArea` is a `FlexibleQuay`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleStopPlace` is a specialisation of a `StopPlace` describing a stop of a `FlexibleService`. It may be composed of `FlexibleArea` or `HailAndRideArea` identifying the catchmetn areas for `FlexibleService` (when they use `Area` or `FlexibleQuay`. Some `FlexibleService` also use regular `StopPlace` for their `Stop`. When assigned to a `ScheduledStopPoint` the corresponding `ScheduledStopPoint` is supposed to be a `Zone` (the centroid point of the `Zone` being the `ScheduledStopPoint`)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Stop Place Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Garage` is a `Facility` used for parking and maintaining vehicles. `ParkingPoint` in a Garage are called `GaragePoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle & Crew Point Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Garage` is a `Facility`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Vehicle & Crew Point Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GaragePoint` is a subtype of `ParkingPoint` located in a `Garage`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `GaragePoint` is a `ParkingPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HeadwayInterval` is a time interval or a duration defining a headway period and characterizing `HeadwayJourneyGroup`</td>
    <td class="org-left">g</td>
    <td class="org-left">E.g. every 10 min, every 4-6 min.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HeadwayJourneyGroup` is a group of `VehicleJourney` following the same `JourneyPattern` having the same `HeadwayInterval` between specified start and end time</td>
    <td class="org-left">g</td>
    <td class="org-left">E.g. every 10 min</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HireService` is a specialisation of `LocalService` dedicated to hire services</td>
    <td class="org-left">g</td>
    <td class="org-left">e.g. cycle hire, car hire&#x2026;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `HireService` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ManoeuvringRequirement` is a classification of requirements for a `PublicTransportVehicle` according to the manoeuvring capabilities of the `Vehicle`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PublicTransportVehicle` may have a `ManoeuvringRequirement`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Vehicle Type Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `ImpossibleManoeuvre` is a specification of impossible move for a certain type of `Vehicle`                                                                                                                                                                                                                                                                                                                   . It specifies from which `InfrastructureLink` to which other `InfrastructureLink` a certain `VehicleType` cannot proceed due to physical restrictions</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InfrastructureLink` is a super-type including all `Link` of the physical network (e.g. `RailwayElement`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MeetingRestriction` is a pair of `InfrastructureLink` where `Vehicle` of specified `VehicleType` are note allowed to meet</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RailwayElement` is a type of `InfrastructureLink` used to describe a `RailwayNetwork`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RailwayElement` is an `InfraestructureLink`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RailwayNetwork` have two or more `RailwayElement`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RailwayJunction` is a type of `InfrastructurePoint` used to describe a `RailwayNetwork`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RailwayJunction=is a type of =InfrastructurePoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Network Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InfrastructureFrame` is a set of `InfrastructureNetworkData` (and other data logically related to these) to which the same `ValidityCondition` have been assigned</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">Infrastructure Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InfrastructureFrame` is a set of `InfrastructureNetworkData`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">Infrastructure Frame Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InfrastructureLink` is a super-type including all `Link` of the `PhysicalNetwork` (e.g. `RailwayElement`)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InfrastructurePoint` is a super-type including all `Point` of the `PhysicalNetwork` (e.g. `RailwayJunction`).</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WireElement` is a type of `InfrastructureLink` used to describe a wire `Network`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WireElement` is a type of `InfrastructureLink`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WireJunction` is a type of =InfrastructurePoint=used to describe a wire network</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoadElement` is a type of `InfrastructureLink` used to describe a Road Network</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoadElement` is an `InfrastructureLink`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoadJunction` is a type of `InfrastructurePoint` used to describe a road network</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RoadJunction` is a type of `InfrastructurePoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Infrastructure Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InstalledEquipment` is an `Item` of `Equipment` either fixed (`PlaceEquipment`) or on board i.e. associated with `Vehicle`. This `Equipment` is materialised as opposed to a service (`LocalService`) considered as an immaterial `Equipment`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Generic Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InterchangeRule` are conditions for considering `Journey` to meet or not to meet, specified indirectly: by a particular `Mode`, `Direction` or `Line`. Such conditions may alternatively be specified directly, indicating the corresponding services. In this case they are ither a `ServiceJourneyPatternInterchange` or a `ServiceJourneyInterchange`.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Rule Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InterchangeRuleParameter` is the assignment of parameters characterising an `InterchangeRule`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Rule Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `InterchangeRuleTiming` are  the timings for an `InterchangeRule` for a given `TimeDemandType` or `TimeBand`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Rule Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyAccounting` are the parameters characterizing `VehicleJourney` or `SpecialService` used</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Accounting Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyFrequencyGroup` is a group of `Journey` defined in order to describe special behaviour like frequency based services or rhythmical services.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyHeadway` is a `HeadwayInterval` information that is available for all the `VehicleJourney` running on the `JourneyPattern` for a given `TimeDemandType` at a given `TimingPoint`. This is a default value that can be superseded by `VehicleJourneyHeadway` if available (`HeadwayJourneyGroup` being a more detailed way of describing headway services</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Timing Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>
    
    1.  pathway\_mode:
    
        -   **1:** walkway
        -   **2:** stairs
        -   **3:** moving sidewalk/travelator
        -   **4:** escalator
        -   **5:** elevator
        -   **6:** fare gate (or payment gate)
        -   **7:** exit gate: Indicates a pathway exiting an area where proof-of-payment is required into an area where proof-of-payment is no longer required.

2.  Competency Questions

    <table id="orgb55ec9c" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <tbody>
    <tr>
    <td class="org-left">Fact/Competency Question</td>
    <td class="org-left">Comments</td>
    <td class="org-left">Source (provenance)</td>
    </tr>
    </tbody>
    </table>


<a id="org5c0ff26"></a>

# UC9 Fares

1.  Facts

    <table id="orgbc47d02" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Facts</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">An user makes a journey</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A journey needs a ticket at least</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A ticket must be validated in the Entrance</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A ticket may be validated in the Exit</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A ticket is based in fares</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Fares dependes on age, rol, place of residence, seats to occupy, distance, areas, type of ticket</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Some users don't need tickets</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Users who don't need tickets have to go with someone who have it</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Babies under 3 year-old don't need a ticket</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A fare has a cost</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Some fares are free</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Children from 3 to 7 don't pay a fare</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Children from 3 to 7 must validate tickets</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">In some public transports a pet need a ticket</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An user with visual impairment brings a guideDog</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">People with impaired vision have special fares</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">guideDogs are allowed to travel for free</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An user may have a card</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A card is paid monthly or annually</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The card itself has a price</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A card has a fare</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The fare of the carnet is based on the zones</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The public transport service of a region is divided into zones</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A special service has a spacial fare</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have a `fare`</td>
    <td class="org-left">r</td>
    <td class="org-left">route is defined by the name of the file routes.txt</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` must have a `fare_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">fare is defined by the name of the file fare\_rules.txt. Identifies a fare class</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` has an `origin_zone`</td>
    <td class="org-left">r</td>
    <td class="org-left">origin\_zone is named in origin\_id</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` has a `destination_zone`</td>
    <td class="org-left">r</td>
    <td class="org-left">destination\_zone is named in destintation\_id</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `origin_zone` has an `origin_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `destination_zone` has a `destination_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Fares have a `fare_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_atributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare_id` is an ID</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_atributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` can apply to multiple `origin_zones`</td>
    <td class="org-left">r</td>
    <td class="org-left">"If a fare class has multiple origin zones, create a record in fare\_rules.txt for each `origin_id`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` can apply to multiple `destination_zones`</td>
    <td class="org-left">r</td>
    <td class="org-left">"If a fare class has multiple destination zones, create a record in fare\_rules.txt for each `destination_id`</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` must have a `price`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_attributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Fares have a `currency_type`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_attributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `passenger` pays with a `payment_method`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_attributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The fare allows to make `transfers`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_attributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` may have an `expiration_date`</td>
    <td class="org-left">r</td>
    <td class="org-left">In gtfs fare\_atributes.txt identifies `transfer_duration` as a non-negative integer, optional, which value is the length of time in seconds before a transfer expires. When `transfers=0` this field can be used to indicate how long a ticket is valid for or it can be left empty.</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_attributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A fare may have a `route_id`</td>
    <td class="org-left">r</td>
    <td class="org-left">gtfs fare\_rules.txt identifies a route associated withe the fare class. If several routes withe the same fare attributes exist, create a record in `fare_rules.txt` for each route</td>
    <td class="org-left">gtfs</td>
    <td class="org-left">fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `BookingArrengement` is an `Arrangement` for `FlexibleLine`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `FlexibleLine` is the specialisation of `Line` for `FlexibleService`. As all the `Service` on a `Line` may not all be flexible, flexibility itself is described at `JourneyPattern` level (meaning that a separate `JourneyPattern` is needed for each type of flexibility available for the line).</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Flexible Network Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` is a group of `Route` which is generally known to the public by a similar name or number</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` has one or more `Route`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Route Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPattern` is an ordered list of `ScheduledStopPoint` and `TimingPoint` on a single `Route`, describing the pattern of working for `PublicTransportVehicle`.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPattern` have `ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPatternHeadway` is a `HeadwayInterval` information that is available for all the `VehicleJourney` running on the `JourneyPattern`</td>
    <td class="org-left">g</td>
    <td class="org-left">This is a default value that can be superseded by the `VehicleJourneyHeadway` on a specific `Journey`. This information must be consistent with `HeadwayJourneyGroup` if available</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPatternHeadway` is a `HeadwayInterval`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPattern` may have a `JourneyPatternHeadway`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPatternLayover` is the time allowance at the end of each `Journey` on a specified `JourneyPattern`</td>
    <td class="org-left">g</td>
    <td class="org-left">This layover supersedes any global layover and may be superseded by a specific `VehicleJourneyLayover`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPattern` may have a `JourneyPatternLayover`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPatternRunTime` is the time taken to traverse a `TimingLink` in a particular `JourneyPattern` for a specified `TimeDemandType`</td>
    <td class="org-left">g</td>
    <td class="org-left">If it exists it will override the `DefaultServiceJourneyRunTime` and `DefaultDeadRunRunTime`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimingLink` may have a `JourneyPatternRunTime`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyPatternWaitTime` is the time a `Vehicle` has to wait at a specific `TimingPointInJourneyPattern` for a specified `TimeDemandType`</td>
    <td class="org-left">g</td>
    <td class="org-left">This wait time can be superseded by a `VehicleJourney`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimeDemandTime` may have a `JourneyPatternWaitTime`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyRunTime` is the time taken to traverse a `TimingLink` in a particular `JourneyPattern` for a specified `TimeDemandType`</td>
    <td class="org-left">g</td>
    <td class="org-left">If exists, it will override the `DefaultServiceJourneyRunTime` and `DefaultDeadRunRunTime`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyTiming` is a time-related information referring to `Journey` timing whose value depends on the time of use and so can be associated with a `TimeDemandType`, `TimeBand` or `OperationalContext`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `OperationlContext` is a characterisation of a set of operational objects such as timing or links determined either by a `Department` or by an `OrganisationalUnit`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Pattern Times Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `JourneyWaitTime` is the time a `Vehicle` has to wait at a specific `TimingPointInJourneyPattern` for a specified `TimeDemandType`</td>
    <td class="org-left">g</td>
    <td class="org-left">This can be superseded by `VehicleJourney`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Timing Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TimeDemandTime` may have a `JourneyRunTime`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Journey Timing Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` may have `JourneyPattern`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Journey Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Journey` are the common properties of `VehicleJourney` and `SpecialService`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Journey` is a set of properties</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` has a `Journey`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SpacialService` has a `Journey`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SpecialService` is the work of a `Vehicle` that is not planned in a classical way</td>
    <td class="org-left">g</td>
    <td class="org-left">i.e. thai is generally not based on `VehicleJourney` using `JourneyPattern`. \\\\ It involves specific characteristics such as specific access rights and/or may be operated under specific circumstances</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` follows a `JourneyPattern`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ClassOfUse` is a classification of `ServiceClass`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Fare` is a `ServiceClass`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Service Restriction Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ClassOfUse` is a category of `ServiceClass`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Service Restriction Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TicketScope` is a scope of ticket</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TicketValidatorEquipment` is a specialisation of `PassengerEquipment` (`PlaceEquipment`) describing ticket validators</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Ticketing Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TicketValidatorEquipment` is a `PassengerEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Ticketing Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TicketValidatorEquipment` is a `PlaceEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Ticketing Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TicketingEquipment` is a specialisation of `PassengerEquipment` for ticketing</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Ticketing Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TicketingEquipment` is a `PassengerEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Ticketing Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CoupledJourney` is a complete `Journey` operated by a `CoupledTrain` composed of two or more `VehicleJourney` remaining coupled together all along a `JourneyPattern`. A `CoupledJourney` may be viewed as a single `VehicleJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CoupledJourney` can be a `VehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CoupledJourney` is a `Journey`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CoupledJourney` is operated by a `CoupleTrain`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CoupledJorney` is composed of two or more `VehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Coupled Journey Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CourseOfJourney` is a part of a `Block` composed of consecutive `VehicleJourney` defined for the same `DayType`, all operated in the same `Line`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CourseOfJourney` is part of a `Block`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CourseOfJourney` is composed of `VehicleJourney`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CourseOfJourney` is defined for the same `DayType`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CourseOfJourney` is operated in the same `Line`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CommonSection` is a part of the `PublicTransportNetwork` where the `Route` of several `JourneyPattern` are going in parallel and where the syncronisation of `ServiceJourney` may be planned and controlled with respect to commonly used `Link` and `ScheduledStopPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">A `CommonSection` is defined arbitrarily and need not cover the total lengths of topologically bundled sections</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Vehicle Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CommonSection` is a part of the `PublicTransportNetwork`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Common Section Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CommonSection` have more than one `Route`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Common Section Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourney` can be syncronised with another `ServiceJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Common Section Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The syncronization of a `ServiceJourney` can be planned</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Common Section Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The syncronization of a `ServiceJourney` can be controlled</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Common Section Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` can go in parallel with other `Route`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Common Section Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourney` is a `Passenger` carrying `VehicleJourney` for one specified `DayType`. The pattern of working is defined by a `ServiceJourneyPattern`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Common Section Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourneyPattern` is the `JourneyPattern` for a  (`Passenger` carrying) `ServiceJourney`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Common Section Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourneyInterchange` is the scheduled possibility for `Transfer` of `Passenger` between two `ServiceJourney` at the same or different `ScheduledStopPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceJourneyPatternInterchange` is a recognised/organised possibility for `Passenger` to change `PublicTransportVehicle` using two `ScheduledStopPoint` (which may be identical) on two particular `ServiceJourneyPattern`, including the maximum wait duration allowed and the standard to be aimed at.</td>
    <td class="org-left">g</td>
    <td class="org-left">These may supersede the times given for the `DefaultInterchange`. \\\\ Schedulers may use this entity for synchronisation of `Journey`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">TI Interchange Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceExclusion` is a constraint expressing the fact that the service, on a specific `JourneyPattern` cannot operate when another (regular) `Service` operates</td>
    <td class="org-left">g</td>
    <td class="org-left">The `JourneyPattern` is usually a flexible transport service `JourneyPattern`. \\\\ This may occur only on a subpart of the `JourneyPattern` or only on one or some specific `ScheduledStopPoint`</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Routing Constraint Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceLink` is a `Link` between an orderd pair of `ScheduledStopPoint`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceLink` is a `Link`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServicePattern` is the subset of a `JourneyPattern` made up only of `StopPoint` in `JourneyPattern`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Service Pattern Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ServiceRestriction` are the parameters describing the limitations as regards the use of `Equipment` or `Service`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Equipment` may have a `ServiceRestriction`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">CC Service Restriction Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CommunicationService` is the specialisation of `LocalService` dedicated to communication services</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ComplaintService` is the specialisation of `CustomerService` for complaints</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CommunicationService` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ComplaintService` is a `CustomerService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CustomerService` is a generic specialisation of `LocalService` for `CustomerService` (lost properties, meeting point, complaints&#x2026;)</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `CustomerService` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LostPropertyService` is a specialisation of `CustomerService` for lost properties</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LostPropertyService` is a `CustomerService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RetailService` is the specialisation of `LocalService` dedicated to `RetailService`</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RetailService` is a `LocalService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LugaggeService` is a specialisation of `CustomerService` for luggage services</td>
    <td class="org-left">g</td>
    <td class="org-left">Provides luggage service facilities and characteristics like luggage trolley, free to use, etc. NT Local Service Equipment Model</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Commercial Service Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LuggageService` is a `CustomerService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LeftLuggageService` is a specialisation of `CustomerService` for left luggage</td>
    <td class="org-left">g</td>
    <td class="org-left">Provides left luggage information like self service locker, locker free, etc.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `LeftLuggageService` is a `CustomerService`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MeetingPointService` is a specialisation of `CustomerService` for meeting points</td>
    <td class="org-left">g</td>
    <td class="org-left">Provides characteristics like description, label, etc</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `MeetingPointService` is a `CustomerService`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `TypeOfStaffing` is a classification for the availability of the `AssistanceStaff` associated with an `AssistanceService`</td>
    <td class="org-left">g</td>
    <td class="org-left">E.g. full time, part time.</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AssistanceService` has an `AssistanceStaff`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AssistanceStaff` has a `TypeOfStaffing`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Local Service Equipment Model</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org641e3c3" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Competency Questions</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">How many users</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>


<a id="org6bf824f"></a>

# UC10 Garbage Collection System

1.  Facts

    <table id="orga58508c" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Facts</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A `RubbishDisposal` is the specialization of `Equipment` for `RubbishDisposal`</td>
    <td class="org-left">g</td>
    <td class="org-left">describing rubbish types</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `RubbishDisposal` is an `Equipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SanitaryEquipment` is the specialization of `PassengerEquipment` for sanitary facilities.</td>
    <td class="org-left">g</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `SanitaryEquipment` is a `PassengerEquipment`</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    <td class="org-left">NT Passenger Service Equipment Model</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org6727973" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <tbody>
    <tr>
    <td class="org-left">Competency Questions</td>
    <td class="org-left">Comments</td>
    <td class="org-left">Source (provenance)</td>
    </tr>
    </tbody>
    </table>


<a id="orgdf724a4"></a>

# UC11 Carbon Print Awareness

1.  Facts

    <table id="org385e45e" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Fact/Competency Question</th>
    <th scope="col" class="org-left">Status</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    <th scope="col" class="org-left">SubSource</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A passenger may need to send a postcard</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC11</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger may need to make the passport</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC11</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger need to know what type of services</td>
    <td class="org-left">r</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC11</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org253a9d0" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Competency Questions</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

