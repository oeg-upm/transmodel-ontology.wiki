
# Table of Contents

1.  [Siguiendo GTFS to Transmodel & UC-1](#org9d387ff)
2.  [UC-1 Accessible Stops](#org6807b59)
3.  [UC2 Accesible coaches](#orgcf3c364)
4.  [UC3 Public WC/Restrooms at Stops](#org8e4e9d9)
5.  [UC4 Transport Facilities](#org1073475)
6.  [UC5 Transport issues](#org1714387)
7.  [UC6 Public Bicycles](#orgc7769b6)
8.  [UC7 TP Businness/services inside the PT network](#org0df2002)
9.  [UC8 Transportation exchange](#orga96a4b9)
10. [UC9 Fares](#orgd234232)
11. [UC10 Garbage Collection System](#org2b86b1a)
12. [UC11 Carbon Print Awareness](#org52ce349)


<a id="org9d387ff"></a>

# Siguiendo GTFS to Transmodel & UC-1

1.  Facts

    <table id="org1cfb0ec" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Fact</th>
    <th scope="col" class="org-left">Comments</th>
    <th scope="col" class="org-left">Source (provenance)</th>
    </tr>
    </thead>
    
    <tbody>
    <tr>
    <td class="org-left">A `ROUTE`  is an ordered list of located =POINT=s</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` defines a single path</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ROUTE` may pass through the same `POINT`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Different `ROUTE=s may pass through the same =POINT`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `line` has a `Start` and an `End`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `line` has a `StartingPoint`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `line` has an `EndingPoint`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `line` goes from the `StartingPoint` to the `EndingPoint`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `line` goes back from the `EndingPoint` to the `StartingPoint`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">NT Route Model TM v6.0</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org667a6d8" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="org6807b59"></a>

# UC-1 Accessible Stops

1.  Facts

    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
    <colgroup>
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    
    <col  class="org-left" />
    </colgroup>
    <thead>
    <tr>
    <th scope="col" class="org-left">Facts</th>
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
    <td class="org-left">A `location` has a `location_type` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `location_type` can be a stop (0), station (1), entrance/exit (2), generic node (3) or boarding area (4)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` is a `location`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">location\_type=0</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `station` is a `location`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">location\_type=1</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `entrance/exit` is a `location`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">location\_type=2</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `generic node` is a `location`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">location\_type=3</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `boarding area` is a `location`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">location\_type=4</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_name`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">known name of the location. If the location is a boarding area, it should contain the name of the boarding area as displayed by the agency\_id</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_desc`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">description</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `station` has a `latitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` has a `latitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `entrance/exit` has a `latitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A generic node may have a `latitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A boarding area my have a `latitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` has a `longitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A station has a `latitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An entrance/exit has a `latitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A generic node may have a `longitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A boarding area may have a `longitude`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `longitude` or a `latitude` are expressed in WGS84</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` belongs to a `zone_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">required if fare information is provided</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_url`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `parent_station`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">the id of the `stop_id`</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `entrance` may have a `parent_station`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">the id of the `stop_id`</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `exit` may have a `parent_station`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">the id of the `stop_id`</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `boarding area` may have a `parent_station`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">in this case the field contains the ID of a platform/quay</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `station` has not `parent_station`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_timezone`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop_timezone` has a IANA TZ valid code</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt, mine</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have several wellknown names</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` must be accessible</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` has an ID `stop_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a code, `stop_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `stop_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may belong to more than one line</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may allow `transfer`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` has an Entrance</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An Entrance place can be an Exit place also</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `platform_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">It is a text for a platform stop (a stop belonging to a station)</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have several `level`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">does not indicate how many levels</td>
    <td class="org-left">gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level` must have a `level_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs levels.txt, gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level_id` is an `ID`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs levels.txt, gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level` must have a `level_index`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs levels.txt, gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level_index` is a `Float`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs levels.txt, gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Ground level is 0</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs levels.txt, gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level` may have a `level_name`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs levels.txt, gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `level_name` is a text</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1, gtfs levels.txt, gtfs stops.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">If `Stop` has levels there must be electric chairs</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">If a `Stop` have levels there must be elevators</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An Elevator/electric stair may work or not (state)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An Elevator/electric stair must update its state when it changes</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Elevators and electric stairs must interconnect Entrance with Mezannine</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Elevators and electric stairs must interconnect Mezannine with quays</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Wheel chairs or baby buggies are not allowed in electric chairs</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` must have information/s panel/s</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">One information panel must be at the Entrancy</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An information panel must be at the quay</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Information panels must show the state of services in the station, including PT</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Lift car dimmensions are sufficient for a wheelchair user and their companion</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">netex part1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The lift has audible announcements</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">netex part1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The lift has an emergency alarm button in easy reach for all users</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">netex part1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The steps must have handrails</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">netex part1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `PTS` has an `Access`</td>
    <td class="org-left">g</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Place` can be an `Access`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessEnd` is an `Access`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Point` can be an `AccessEnd`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">In `Access` people may access or leave PTS</td>
    <td class="org-left">g</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">In `PTS` there are `Trip`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has an `Origin`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has a `Destination`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PTTrip` is part of the `Trip`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PTTrip` has an `Origin`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `PTTrip` has a `Destination`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Origin` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Destination` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Origin` can be a `ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Destination can be a =ScheduledStopPoint`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have an `AccessLink`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessLink` has an `AccessEnd`</td>
    <td class="org-left">r</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessLink` connects the `Origin` of the `Trip` with the `Origin` of the `PTTrip`</td>
    <td class="org-left">g</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `AccessLink` connects the `Destination` of the `Trip` with the `Destination` of the `PTTrip`</td>
    <td class="org-left">g</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` is a `Place`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Place` may have one or more `Locations`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` may stop at a `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` may board at `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` may leave vehicle at `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` may prepare its trip at a `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` have one or more `WellKnownName`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have `StopPlaceComponent`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceComponent` describe parts of the structure of `Stop`</td>
    <td class="org-left">g</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceComponent` share common properties for data management, accessibility and other features</td>
    <td class="org-left">g</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have an `AccessSpace`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have a `StopPlaceEntrance`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceEntrance` is a physical entrance or exit to/from a `StopPlace`</td>
    <td class="org-left">r</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlaceEntrance` may be a door, barrier, gate or any other recognizable point of access</td>
    <td class="org-left">g</td>
    <td class="org-left">NT Stop Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `StopPlace` may have a `StopPlaceSpace`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency questions

    <table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">How many stops have elevators in the PT Network?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">How many stops have fully accessible elevators?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">From this starting point to this ending point, which stops have elevators?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">What lifts are working properly now (YYYY-MM-DD)?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">What stops have audio information panels?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">What's the state of the elecric stairs in the network now (YYYY-MM-DD)?</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>


<a id="orgcf3c364"></a>

# UC2 Accesible coaches

1.  Facts

    <table id="org4e919bb" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">A coach must be accessible</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach must have an Entrance accessible</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach must have an Exit accessible</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach has/have reserved seats for people with dissabilities or functionally diverse</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach must have reserved seats for people carrying a wheelchair or a baby buggy</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Every reserved seat must have a sensor with the states free/busy</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The sensor must be updated everytime it changes.</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The status of the sensor must be recorded</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a `trip` may have a `wheelchair_accessible`</td>
    <td class="org-left">Values for `wheelchair_accessible`: 0, no information available; 1, one seat at least; 2, not availabe</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org8fc19b7" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="org8e4e9d9"></a>

# UC3 Public WC/Restrooms at Stops

1.  Facts

    <table id="org14e4dad" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">A `Stop` may have a WC</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have a restroom</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WC` must have a changing table (baby changing facilities)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WC` must be unisex fully accessible</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have a lactation room</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `WC` may have a potty.</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A WC must have baby cnag</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The accessible WC doors are not automatic</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The toilets must have locks.</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The toilets must have an alarm key</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC3</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org54e6806" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="org1073475"></a>

# UC4 Transport Facilities

1.  Facts

    <table id="org0559911" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">A `passenger` plans a `trip`</td>
    <td class="org-left">passenger is named in gtfs stops.txt and gtfs pathways.txt; trip is named in the name of trips.txt</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` follows a `route`</td>
    <td class="org-left">route id in the name of gtfs routes.txt</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">`Means` have `VehicleJourneys`</td>
    <td class="org-left">Means is quoted in `VehicleMode`.</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` has a `StartPoint`</td>
    <td class="org-left">`StartPoint` is quoted in `VehicleJourney`</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has an `Origin`</td>
    <td class="org-left">A `Trip` is not defined in TMv6 but is quoted in `Access` as "origin of the trip"</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` has an `EndPoint`</td>
    <td class="org-left">`EndPoint` is quoted in `VehicleJourney`</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has an `Destination`</td>
    <td class="org-left">A `Trip` is not defined in TMv6 but is quoted in `Access` as "destination of the trip"</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger takes a mean of transport</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A trip has a begining</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A trip has an end</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger may exchanges means of transport in stops</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger gets into a coach</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger gets off the coach</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A sensor determines when a passenger takes off the coach</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach has a way to calc the amount of passengers travelling</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The number of passengers in the coach is updated every time it changes</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach may have a dedicated place to bring the bicycle</td>
    <td class="org-left">bicycleReservationsCompulsory</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `bikes_allowed` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `bikes_allowed` property have one value (0-2)</td>
    <td class="org-left">0, empty; 1, at least one bicycle; 2, no bicycles allowed</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A stop may have a place to park the bicycle</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A coach may have a WC</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The WC of the coach must have a location</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The WC of the coach have a state (free/busy)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The state of the WC is spread in the information system</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A Stop may have a security locker area</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a Stop may have a shop area</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A shop area has a location</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A shop area has a schedule</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The information of the shop area is in the public information service</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A shop has types of facilities (PassengerCommsFacilities)</td>
    <td class="org-left">NeTEx part 1</td>
    <td class="org-left">NeTEx part 1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A communication service as the post office belongs to a classification of communication services</td>
    <td class="org-left">NeTEx part 1 page 41</td>
    <td class="org-left">NeTEx part 1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A commercial service is classified as hire, money, retail, refreshments or communication services</td>
    <td class="org-left">NeTEx part 1 page 797</td>
    <td class="org-left">NeTEx part 1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A type of refreshment service is part of a local commercial Service</td>
    <td class="org-left">NeTEx part1 page 44</td>
    <td class="org-left">NeTEx part 1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A Stop may have a park&ride parking</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC4</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A park&ride parking is a type of ParkingTypeEnum</td>
    <td class="org-left">NeTEx part1 page 867</td>
    <td class="org-left">NeTEx part 1</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org815b01d" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="org1714387"></a>

# UC5 Transport issues

1.  Facts

    <table id="orgc3c975e" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">A `Passenger` makes a `Trip`</td>
    <td class="org-left">The journey made by the passenger</td>
    <td class="org-left">GTFSvsTM</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` makes a `VehicleJourney`</td>
    <td class="org-left">The journey made by the vehicle</td>
    <td class="org-left">TFSvsTM</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` follows one or more `Routes`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` has a `trip_id`</td>
    <td class="org-left">A `trip` is defined in the name of gtfs trips.txt and in several definitions of TMv6</td>
    <td class="org-left">gtfs trips.txt, TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` may have a `trip_headsign`</td>
    <td class="org-left">gtfs uses `trip_headsign` instead of `start-point` and it can change during a trip, overridden by specific values from `stop_id`</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` may have a `trip_short_name`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` may have a `direction_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `direction_id` indicates the direction of travel for a trip (`VehicleJourney`)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a `direction_id` can be 0 (one way trip)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">a `direction_id` can be 1 (round trip)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `block_id`</td>
    <td class="org-left">Looks like a `Line`</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `shape_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Several `Trips` may share the `block_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs trips.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` makes a `VehicleJourney`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">GTFSvsTM</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` can be a `DayType`, a `DatedVehicleJourney` or a `MonitoredVvehicleJourney`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">GTFSvsTM</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` is a sequence of two or more `Stops`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">GTFSvsTM</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Vehicle` has a `Route`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">GTFSvsTM</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` has a named service</td>
    <td class="org-left">identifies the route or vehicle journey</td>
    <td class="org-left">GTFSvsTM</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` has a `route_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may be operated by several `agency_id`</td>
    <td class="org-left">The inconsistency of route, trip and journey</td>
    <td class="org-left">gtfs agency.txt, routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have at least one `agency_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs agency.txt, routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` must have a `route_short_name`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` must have a `route_long_name`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have a `route_desc`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` must have a `route_type`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have a `route_url`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have a `route_color`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route_color` is expressed in hexadecimal</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A route may have a `route_text_color`</td>
    <td class="org-left">if ommited when `route_color` set, default value is `ffffff`</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route_text_color` is expressed in hexadecimal</td>
    <td class="org-left">it must provide sufficent contrast whith `route_color`</td>
    <td class="org-left">gtfs routes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `trip` may have a `shape_dist_traveled` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `shape_dist_traveled` property has a non-negative float</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `shape_dist_traveled` is a sum of the distance in between `stops` in a `route`</td>
    <td class="org-left">interperetation of `shapes_dist_traveled`</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` must have an `agency_id`</td>
    <td class="org-left">gtfs identifies agencies as transit brands or transit agencies, although agencies and brands are not the same.</td>
    <td class="org-left">gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` must have an `agency_id`</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit brand or transit agency</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` must have an `agency_name`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` must have an `agency_name`</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` may have a `brand`</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` must have an `agency_url`</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` must have an `agency_url`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency_url` is a URI</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` must have an `agency_timezone`</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` must have an `agency_timezone`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency_timezone` is a standard UTC timezone</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` may have a `agency_lang`</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `agency_lang` is a standard language code ISO 639</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` may have an `agency_lang`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` may have an `agency_phone`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency` may have an `agency_phone`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency_phone` is a string o numbers, spaces or symbols as `+`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `VehicleJourney` must have two or more stops</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5, TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `Operator` may have an `agency_fare_url`</td>
    <td class="org-left">interpretation of gtfs agency.txt. In gtfs is called transit agency</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `agency_fare_url` is an URI</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5, gtfs agency.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `pickup_type` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pickup_type` property can have values: 0 or empty for regularly scheduled pickup; 1 for no pickup available; 2 for agency arrangement; or 3 for driver arrangement</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `drop_off_type` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `drop_off_type` property can have values: 0 or empty for regularly scheduled pickup; 1 for no drop off available; 2 for agency arrangement; or 3 for driver arrangement</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stop\_times.txt</td>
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

    <table id="org1558dc3" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="orgc7769b6"></a>

# UC6 Public Bicycles

1.  Facts

    <table id="org723ffd6" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">A passenger can buy a ticket for a public bike</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Bicycles are hosted in BikeStops</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A bicycle can go through bicycle paths</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Bikestops are located near stops or stopStations</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competition Questions

    <table id="org7543e96" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="org0df2002"></a>

# UC7 TP Businness/services inside the PT network

1.  Facts

    <table id="org7790c37" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">A passenger may need to send a postcard</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger may need to make the passport</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger need to know what type of services</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org93d9f0f" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="orga96a4b9"></a>

# UC8 Transportation exchange

1.  Facts

    <table id="org7a03267" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">A `Trip` has an `arrival_time` in every `Stop`</td>
    <td class="org-left">intepretation of `arrival_time` in gtfs stop\_times.txt</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` has a `departure_time` in every `Stop`</td>
    <td class="org-left">intepretation of `departure_time` in gtfs stop\_times.txt</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `arrival_time` may have a `timepoint`</td>
    <td class="org-left">interpretation of `timepoint` of gtfs stop\_times.txt</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `departure_time` may have a `timepoint`</td>
    <td class="org-left">interpretation of `timepoint` of gtfs stop\_times.txt</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `timepoint` can be 0 for approximate of 1 for exact</td>
    <td class="org-left">interpretation of `timepoint` of gtfs stop\_times.txt</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` must have a `stop_sequence`</td>
    <td class="org-left">interpretation of `stop_sequence` in gtfs stop\_times.txt due to the fact it is calculated for stop\_times instead of trips</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop_sequence` is a non-negative integer</td>
    <td class="org-left">it doesn't need to be consecutive</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have a `stop_headsign`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop_headsign` substitutes to `trip_headsign` if its value is valid in every `Stop` of the `Trip`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs stop\_times.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have `Stops` at convenience</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC5</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` has a frequency value</td>
    <td class="org-left">Lines in TMv6 , Trips that operates on regular headways (time between trips) in gtfs frequencies.txt</td>
    <td class="org-left">TMv6, gtfs frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `frequency` value is 0 if service does not follow a fixed schedule throughout the day</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The `frequency` value is 1 if service follow a fixed schedule throughout the day</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` must have a `start_time` property</td>
    <td class="org-left">time at which the first vehicle departs from the first stop of the trip with the specified headway</td>
    <td class="org-left">gtfs frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `start_time` is UTC</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">mine</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` must\_have a `end_time` property</td>
    <td class="org-left">time at which service changes to a different headway (or ceases) at the first stop in the trip</td>
    <td class="org-left">gtfs frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `end_time` is UTC</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">mine</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Line` must have a `headway_secs` property</td>
    <td class="org-left">Time, in seconds, between departures from the same stop (headway) for the trip during the time interval specified by `start_time` and `end_time`</td>
    <td class="org-left">gtfs frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `headway_secs` is a non-negative integer</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs frequencies.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `from_trip_id` property</td>
    <td class="org-left">Interpretation of gtfs-extensions in order to associate it to `Trip`</td>
    <td class="org-left">gtfs extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `from_trip_id` is a `trip_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">If a `Trip` has a `from_trip_id` property, it also has a `to_trip_id`, and viceversa</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">Mine</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Trip` may have a `to_trip_id` property</td>
    <td class="org-left">Interpretation of gtfs extensions in order to associate it to `Trip`</td>
    <td class="org-left">gtfs extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `to_trip_id` is a `trip_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` may have a `from_route_id` property</td>
    <td class="org-left">Interpretation of gtfs extensions in order to associate it to `Route`</td>
    <td class="org-left">gtfs extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `from_route_id` is a `route_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Route` may have a `to_route_id` property</td>
    <td class="org-left">Interpretation of gtfs transfers.txt in order to associate it to `Route`</td>
    <td class="org-left">gtfs extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The value of `to_route_id` is a `route_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs extensions</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Transfer` connects at least two `Point`</td>
    <td class="org-left">CC Generic Place Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Connection` have at least two `ScheduledStopPoint`</td>
    <td class="org-left">NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `ScheduledStopPoint` is a class of `Point`</td>
    <td class="org-left">interpretation of `ScheduledStopPoint` of NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` can board from `Vehicle` in a `ScheduledStopPoint`</td>
    <td class="org-left">interpretation of `ScheduledStopPoint` of NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Passenger` can alight from `Vehicle` in a `ScheduledStopPoint`</td>
    <td class="org-left">interpretation of `ScheduledStopPoint` of NT Service Pattern Model</td>
    <td class="org-left">TMv6</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have several `from_stop_id` property</td>
    <td class="org-left">it connects one different stop with another one. This is the "different stop".</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `from_stop_id` is a `stop_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `Stop` may have several `to_stop_id` property</td>
    <td class="org-left">it connects one different stop with another one. This is the "another one"</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `to_stop_id` is a `stop_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `to_stop_id` inherits to every `stop_id` if `stop_id` is location=1 (station)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `from_stop_id` inherits to every `stop_id` if `stop_id` is location=1 (station)</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stop` may have a `transfer_type` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer_type` property with value 0 is undefined</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer_type` property with value 1 means the departing `vehicle` is expected to wait for the arriving one</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer_type` property with value 2 means the transfer requires `min_transfer_time`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer_type` property with value 3 means it is not possible to make transfers.</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `min_transfer_time` is the minimum amount of time to transfer</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `min_transfer_time` is represented in seconds as a non-negative integer</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `transfer` may have several `pathways`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `pathway_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `from_stop_id` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `to_stop_id` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `pathway_mode` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway_mode` is a enumeration of 1 or more Values</td>
    <td class="org-left">see below</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` must have a `is_bidirectional` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `is_bidirectional` value can be unidirectional</td>
    <td class="org-left">I wonder why a boolean was not chosen in this case</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `is_bidirectional` value can be bidirectional</td>
    <td class="org-left">but `pathway_mode=6` and `pathway_mode=7`</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `length` property</td>
    <td class="org-left">This field is recommended for walkways (pathway\_mode=1), fare gates (pathway\_mode=6) and exit gates (pathway\_mode=7).</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `length` is expressed in non-negative meters</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `traversal_time` property</td>
    <td class="org-left">This field is recommended for moving sidewalks (pathway\_mode=3), escalators (pathway\_mode=4) and elevator (pathway\_mode=5).</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `traversal_time` is expressed in a positive integer</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `stairs_count` property</td>
    <td class="org-left">This field is recommended for stairs (pathway\_mode=2).</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `stairs_count` property is a non-null integer</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathwaay` may have a `max_slope` property</td>
    <td class="org-left">This field is recommended for stairs (pathway\_mode=2).</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `max_slope` is a float</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `min_width` property</td>
    <td class="org-left">Minimum width of the pathway in meters. This field is highly recommended if the minimum width is less than 1 meter.</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `min_width` is a positive float</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `signposted_as` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `signposted_as` is a string</td>
    <td class="org-left">String of text from physical signage visible to transit riders</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `pathway` may have a `reverse_signposted_as` property</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs transfers.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `reverse_signposted_as` is a string</td>
    <td class="org-left">Same than the signposted\_as field, but when the pathways is used backward</td>
    <td class="org-left">gtfs transfers.txt</td>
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

    <table id="orgd03ac9d" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="orgd234232"></a>

# UC9 Fares

1.  Facts

    <table id="org6cea6b2" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">An user makes a journey</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A journey needs a ticket at least</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A ticket must be validated in the Entrance</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A ticket may be validated in the Exit</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A ticket is based in fares</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Fares dependes on age, rol, place of residence, seats to occupy, distance, areas, type of ticket</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Some users don't need tickets</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Users who don't need tickets have to go with someone who have it</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Babies under 3 year-old don't need a ticket</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A fare has a cost</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Some fares are free</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Children from 3 to 7 don't pay a fare</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Children from 3 to 7 must validate tickets</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">In some public transports a pet need a ticket</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An user with visual impairment brings a guideDog</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">People with impaired vision have special fares</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">guideDogs are allowed to travel for free</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An user may have a card</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A card is paid monthly or annually</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The card itself has a price</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A card has a fare</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The fare of the carnet is based on the zones</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The public transport service of a region is divided into zones</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A special service has a spacial fare</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC9</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` may have a `fare`</td>
    <td class="org-left">route is defined by the name of the file routes.txt</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` must have a `fare_id`</td>
    <td class="org-left">fare is defined by the name of the file fare\_rules.txt. Identifies a fare class</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` has an `origin_zone`</td>
    <td class="org-left">origin\_zone is named in origin\_id</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `route` has a `destination_zone`</td>
    <td class="org-left">destination\_zone is named in destintation\_id</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">An `origin_zone` has an `origin_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `destination_zone` has a `destination_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Fares have a `fare_id`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs fare\_atributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare_id` is an ID</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs fare\_atributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` can apply to multiple `origin_zones`</td>
    <td class="org-left">"If a fare class has multiple origin zones, create a record in fare\_rules.txt for each `origin_id`</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` can apply to multiple `destination_zones`</td>
    <td class="org-left">"If a fare class has multiple destination zones, create a record in fare\_rules.txt for each `destination_id`</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` must have a `price`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs fare\_attributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">Fares have a `currency_type`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs fare\_attributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `passenger` pays with a `payment_method`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs fare\_atributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">The fare allows to make `transfers`</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">gtfs fare\_atributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A `fare` may have an `expiration_date`</td>
    <td class="org-left">In gtfs fare\_atributes.txt identifies `transfer_duration` as a non-negative integer, optional, which value is the length of time in seconds before a transfer expires. When `transfers=0` this field can be used to indicate how long a ticket is valid for or it can be left empty.</td>
    <td class="org-left">gtfs fare\_atributes.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A fare may have a `route_id`</td>
    <td class="org-left">gtfs fare\_rules.txt identifies a route associated withe the fare class. If several routes withe the same fare attributes exist, create a record in `fare_rules.txt` for each route</td>
    <td class="org-left">gtfs fare\_rules.txt</td>
    </tr>
    
    
    <tr>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">&#xa0;</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org105a667" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="org2b86b1a"></a>

# UC10 Garbage Collection System

1.  Facts

    <table id="org2488b92" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    
    
    <tr>
    <th scope="col" class="org-left"><60></th>
    <th scope="col" class="org-left"><20></th>
    <th scope="col" class="org-left"><20>></th>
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

2.  Competency Questions

    <table id="org5015ecb" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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


<a id="org52ce349"></a>

# UC11 Carbon Print Awareness

1.  Facts

    <table id="org0ab0020" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    <td class="org-left">A passenger may need to send a postcard</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC11</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger may need to make the passport</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC11</td>
    </tr>
    
    
    <tr>
    <td class="org-left">A passenger need to know what type of services</td>
    <td class="org-left">&#xa0;</td>
    <td class="org-left">UC11</td>
    </tr>
    </tbody>
    </table>

2.  Competency Questions

    <table id="org8cb7904" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
    
    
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
    </tbody>
    </table>

