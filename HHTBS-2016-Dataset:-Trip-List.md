Person list

## Dataset Fields
| Field | Description | 
| --- | --- |
| `trip_id` | unique identifier of trip |
| `trip_id_linked` | linked trip identifier |
| `trip_id_location` | trip identifier for joining to location table |
| `person_id` | unique identifier of person |
| `household_id` | unique identifier of household |
| `travel_date` | date of travel |
| `travel_day_number` | travel day number for person (1-7) |
| `travel_day_of_week` | travel day of week |
| `data_source` | trip was recorded by rMove or online |
| `completed_trip_survey` | trip survey is complete |
| `completed_date` | rMove trip; date and time survey was completed |
| `completed_household_survey` | all household surveys completed on travel date of trip |
| `completed_person_survey` | all surveys completed by person on travel date of trip |
| `number_household_survey_weekdays` | number of complete weekdays for household |
| `revised_at` | rMove trip; Date and time survey was last revised |
| `revised_count` | rMove trip; Number of revisions to survey |
| `error` | rMove trip; user reported error on trip |
| `flag_teleport` | rMove trip; >=250m gap occurs after trip |
| `copied_trip` | trip copied from another household member |
| `analyst_merged_trip` | rMove trip; trip is result of 2 or more trips merged by analyst |
| `analyst_split_trip` | rMove trip; trip is result of trip split by analyst |
| `user_merged_trip` | rMove trip; trip is result of 2 or more trips merged by user |
| `user_split_trip` | rMove trip; trip is result of trip split by user |
| `added_trip` | rMove trip; trip was added by user |
| `nonproxy_derived_trip` | rMove trip; trip was derived from a non-proxy record for a non-participant |
| `proxy_added_trip` | rMove trip; trip was added by proxy respondent |
| `unlinked_transit_trip` | trip is part of an unlinked transit trip |
| `origin_name` | online trip; origin name |
| `origin_address` | online trip; origin address |
| `origin_latitude` | origin latitude |
| `origin_longitude` | origin longitude |
| `origin_shape` | origin point geometry (EPSG: 2230) |
| `destination_name` | online trip; destination name |
| `destination_address` | online trip; destination address |
| `destination_latitude` | destination latitude |
| `destination_longitude` | destination longitude |
| `destination_shape` | destination point geometry (EPSG:2230) |
| `origin_purpose` | derived origin purpose |
| `origin_purpose_other_specify` | derived other origin purpose |
| `origin_purpose_inferred` | inferred origin purpose based on home, work, and school locations |
| `destination_purpose` | derived destination purpose |
| `destination_purpose_other_specify` | derived other destination purpose |
| `destination_purpose_inferred` | inferred destination purpose based on home, work, and school locations |
| `departure_time` | departure time |
| `arrival_time` | arrival time |
| `travelers` | derived number of people on trip, including self |
| `travelers_household` | derived number of household members on trip, including self |
| `travelers_non_household` | number of non-household members on trip |
| `mode_1` | travel mode (up to four allowed on a trip) |
| `mode_2` | travel mode (up to four allowed on a trip) |
| `mode_3` | travel mode (up to four allowed on a trip) |
| `mode_4` | travel mode (up to four allowed on a trip) |
| `mode_transit_access` | online trip, bus or rail; access mode |
| `mode_transit_egress` | online trip, bus or rail; egress mode |
| `google_mode` | unlinked transit trip; google-suggested mode category for trip leg |
| `driver` | auto trip, non-taxi; Driver or passenger on trip |
| `toll_road` | online trip, auto trip; used toll road |
| `toll_road_express` | online trip, auto trip; used toll road with express lane |
| `parking_location` | auto trip, non-taxi; parking location |
| `parking_pay_type` | parked on street/lot; how paid for parking |
| `parking_cost` | paid for parking; cost of parking ($) |
| `parking_cost_dk` | paid for parking; does not know cost of parking |
| `parking_egress_duration` | rMove, parked on street/lot; walking duration from parking spot to destination (minutes) |
| `taxi_pay_type` | taxi trip; how paid for taxi |
| `taxi_cost` | taxi trip, paid or was reimbursed; cost of taxi fare ($) |
| `taxi_cost_dk` | taxi trip, paid or was reimbursed; does not know cost of taxi fare |
| `airplane_pay_type` | airplane trip; how paid for airfare |
| `airplane_cost` | airplane trip, paid; cost of airfare ($) |
| `airplane_cost_dk` | airplane trip, paid; does not know cost of airfare |
| `bus_pay_type` | bus trip; how paid for fare |
| `bus_cost` | bus trip, paid; cost of fare ($) |
| `bus_cost_dk` | bus trip, paid; does not know cost of fare |
| `rail_pay_type` | rail trip; how paid for fare |
| `rail_cost` | rail trip, paid; cost of fare ($) |
| `rail_cost_dk` | rail trip, paid; does not know cost of fare |
| `ferry_pay_type` | ferry trip; how paid for fare |
| `ferry_cost` | ferry trip, paid; cost of fare ($) |
| `ferry_cost_dk` | ferry trip, paid; does not know cost of fare |
| `parkride_lot` | online trip, parked in Park& Ride lot; which lot |
| `parkride_city` | online trip, parked in Park & Ride lot; city where lot is located |
| `distance` | derived trip path distance (miles) |
| `duration` | derived trip duration (minutes) |
| `duration_reported` | online trip: reported trip duration (minutes) |
| `speed` | rMove trip: derived trip speed (mph) |
| `weight_trip` | weight to use for non-weighted survey trip based metrics |
| `weight_person_trip` | weight to use for non-weighted survey person trip based metrics |
| `weight_household_multiday_factor` | household multi-day weight factor |
| `weight_person_multiday_456x` | factored person-day weight |


## Missings Report
| Field                             |   Valid Count |   Missing Count |   Pct. Missing |
|-----------------------------------|---------------|-----------------|----------------|
| trip_id                           |        293587 |               0 |            0   |
| trip_id_linked                    |        293587 |               0 |            0   |
| trip_id_location                  |        293587 |               0 |            0   |
| person_id                         |        293587 |               0 |            0   |
| household_id                      |        293587 |               0 |            0   |
| travel_date                       |        293587 |               0 |            0   |
| travel_day_number                 |        293310 |             277 |            0.1 |
| travel_day_of_week                |        293587 |               0 |            0   |
| data_source                       |        293587 |               0 |            0   |
| completed_trip_survey             |        293587 |               0 |            0   |
| completed_date                    |        262506 |           31081 |           10.6 |
| completed_household_survey        |        285552 |            8035 |            2.7 |
| completed_person_survey           |        282145 |           11442 |            3.9 |
| number_household_survey_weekdays  |        282145 |           11442 |            3.9 |
| revised_at                        |         10779 |          282808 |           96.3 |
| revised_count                     |        293587 |               0 |            0   |
| error                             |        259530 |           34057 |           11.6 |
| flag_teleport                     |        273289 |           20298 |            6.9 |
| copied_trip                       |        278155 |           15432 |            5.3 |
| analyst_merged_trip               |        273289 |           20298 |            6.9 |
| analyst_split_trip                |        273289 |           20298 |            6.9 |
| user_merged_trip                  |        278155 |           15432 |            5.3 |
| user_split_trip                   |        278155 |           15432 |            5.3 |
| added_trip                        |        278155 |           15432 |            5.3 |
| nonproxy_derived_trip             |         34503 |          259084 |           88.2 |
| proxy_added_trip                  |         34366 |          259221 |           88.3 |
| unlinked_transit_trip             |        293587 |               0 |            0   |
| origin_name                       |        293587 |               0 |            0   |
| origin_address                    |        293587 |               0 |            0   |
| origin_latitude                   |        293587 |               0 |            0   |
| origin_longitude                  |        293587 |               0 |            0   |
| origin_shape                      |        293587 |               0 |            0   |
| destination_name                  |        293587 |               0 |            0   |
| destination_address               |        293587 |               0 |            0   |
| destination_latitude              |        293585 |               2 |            0   |
| destination_longitude             |        293585 |               2 |            0   |
| destination_shape                 |        293585 |               2 |            0   |
| origin_purpose                    |        271002 |           22585 |            7.7 |
| origin_purpose_other_specify      |        293587 |               0 |            0   |
| origin_purpose_inferred           |        274969 |           18618 |            6.3 |
| destination_purpose               |        278577 |           15010 |            5.1 |
| destination_purpose_other_specify |        293587 |               0 |            0   |
| destination_purpose_inferred      |        274969 |           18618 |            6.3 |
| departure_time                    |        293587 |               0 |            0   |
| arrival_time                      |        293587 |               0 |            0   |
| travelers                         |        293587 |               0 |            0   |
| travelers_household               |        293587 |               0 |            0   |
| travelers_non_household           |        293587 |               0 |            0   |
| mode_1                            |        278560 |           15027 |            5.1 |
| mode_2                            |          4051 |          289536 |           98.6 |
| mode_3                            |           502 |          293085 |           99.8 |
| mode_4                            |            76 |          293511 |          100   |
| mode_transit_access               |           857 |          292730 |           99.7 |
| mode_transit_egress               |           857 |          292730 |           99.7 |
| google_mode                       |         14887 |          278700 |           94.9 |
| driver                            |        118256 |          175331 |           59.7 |
| toll_road                         |         10332 |          283255 |           96.5 |
| toll_road_express                 |         10332 |          283255 |           96.5 |
| parking_location                  |        224299 |           69288 |           23.6 |
| parking_pay_type                  |        144465 |          149122 |           50.8 |
| parking_cost                      |          2507 |          291080 |           99.1 |
| parking_cost_dk                   |          3129 |          290458 |           98.9 |
| parking_egress_duration           |        115279 |          178308 |           60.7 |
| taxi_pay_type                     |          2043 |          291544 |           99.3 |
| taxi_cost                         |          1258 |          292329 |           99.6 |
| taxi_cost_dk                      |          1547 |          292040 |           99.5 |
| airplane_pay_type                 |           579 |          293008 |           99.8 |
| airplane_cost                     |           306 |          293281 |           99.9 |
| airplane_cost_dk                  |             0 |          293587 |          100   |
| bus_pay_type                      |          5959 |          287628 |           98   |
| bus_cost                          |           453 |          293134 |           99.8 |
| bus_cost_dk                       |           498 |          293089 |           99.8 |
| rail_pay_type                     |           275 |          293312 |           99.9 |
| rail_cost                         |           502 |          293085 |           99.8 |
| rail_cost_dk                      |             6 |          293581 |          100   |
| ferry_pay_type                    |           158 |          293429 |           99.9 |
| ferry_cost                        |            52 |          293535 |          100   |
| ferry_cost_dk                     |            69 |          293518 |          100   |
| parkride_lot                      |             2 |          293585 |          100   |
| parkride_city                     |             2 |          293585 |          100   |
| distance                          |        293571 |              16 |            0   |
| duration                          |        293571 |              16 |            0   |
| duration_reported                 |         15432 |          278155 |           94.7 |
| speed                             |        293571 |              16 |            0   |
| weight_trip                       |        277176 |           16411 |            5.6 |
| weight_person_trip                |        277176 |           16411 |            5.6 |
| weight_household_multiday_factor  |        282145 |           11442 |            3.9 |
| weight_person_multiday_456x       |        282145 |           11442 |            3.9 |