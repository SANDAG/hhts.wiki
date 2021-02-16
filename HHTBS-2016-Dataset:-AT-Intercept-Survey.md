Active Transportation Bicycle Intercept Survey


## Dataset Fields
| Field | Description | 
| --- | --- |
| `household_id` | unique identifier of household |
| `survey_status` | survey completion status |
| `survey_start` | survey start time (PST) |
| `survey_end` | survey end time (PST) |
| `survey_date` | survey_date (PST) |
| `pilot_study` | survey administered during pilot study |
| `origin_purpose` | primary purpose at trip origin |
| `employment_status` | employment status |
| `student_status` | student status |
| `origin_address` | trip origin address |
| `origin_latitude` | trip origin latitude |
| `origin_longitude` | trip origin longitude |
| `destination_purpose` | primary purpose at trip destination |
| `destination_address` | trip destination address |
| `destination_latitude` | trip destination latitude |
| `destination_longitude` | trip destination longitude |
| `distance_beeline` | o-d beeline distance (miles) |
| `distance_beeline_bin` | o-d beeline distance category |
| `visit_work` | employed or volunteer/intern; if trip o/d is not work, will visit work before returning home |
| `visit_school` | student; if trip o/d is not school, will visit school before returning home |
| `number_household_vehicles` | number of household vehicles |
| `number_children_0_15` | number of children age <=15 in household |
| `number_children_16_17` | number of children age 16-17 in household |
| `number_adults` | number of adults 18+ in household |
| `age` | respondent age |
| `smartphone` | smartphone ownership |
| `resident` | resident of San Diego County |
| `bike_party` | number of members in bike party (not including self) |
| `bike_share` | respondent or members of bike party using bike share |
| `gender` | respondent gender |
| `intercept_site` | intercept site/location |
| `intercept_direction` | direction participant was traveling when intercepted |
| `language` | language in which survey was conducted |
| `rmove_qualify` | respondent qualified to participate in part two (rMove diary) |
| `opt_out` | opted to not participate in part two (rMove diary) |
| `rmove_participate` | respondent qualified and agreed to participate in part two (rMove diary) |
| `rmove_complete` | respondent completed part two (rMove diary), 90% of trip surveys complete and 5+ daily surveys complete |
| `recruit_complete` | respondent completed the recruit survey |
| `survey_time_peak` | survey was completed during peak hours |
| `expansion_site` | site/location used to determine expansion factor |
| `expansion_factor` | final expansion factor |


## Missings Report
| Field                     |   Valid Count |   Missing Count |   Pct. Missing |
|---------------------------|:-------------:|:---------------:|:--------------:|
| household_id              |           902 |               0 |            0   |
| survey_status             |           902 |               0 |            0   |
| survey_start              |           902 |               0 |            0   |
| survey_end                |           902 |               0 |            0   |
| survey_date               |           902 |               0 |            0   |
| pilot_study               |           902 |               0 |            0   |
| origin_purpose            |           902 |               0 |            0   |
| employment_status         |           902 |               0 |            0   |
| student_status            |           902 |               0 |            0   |
| origin_address            |           902 |               0 |            0   |
| origin_latitude           |           902 |               0 |            0   |
| origin_longitude          |           902 |               0 |            0   |
| destination_purpose       |           900 |               2 |            0.2 |
| destination_address       |           902 |               0 |            0   |
| destination_latitude      |           902 |               0 |            0   |
| destination_longitude     |           902 |               0 |            0   |
| distance_beeline          |           902 |               0 |            0   |
| distance_beeline_bin      |           902 |               0 |            0   |
| visit_work                |           902 |               0 |            0   |
| visit_school              |           902 |               0 |            0   |
| number_household_vehicles |           902 |               0 |            0   |
| number_children_0_15      |           902 |               0 |            0   |
| number_children_16_17     |           902 |               0 |            0   |
| number_adults             |           902 |               0 |            0   |
| age                       |           902 |               0 |            0   |
| smartphone                |           902 |               0 |            0   |
| resident                  |           902 |               0 |            0   |
| bike_party                |           902 |               0 |            0   |
| bike_share                |           902 |               0 |            0   |
| gender                    |           902 |               0 |            0   |
| intercept_site            |           902 |               0 |            0   |
| intercept_direction       |           846 |              56 |            6.2 |
| language                  |           902 |               0 |            0   |
| rmove_qualify             |           902 |               0 |            0   |
| opt_out                   |           728 |             174 |           19.3 |
| rmove_participate         |           902 |               0 |            0   |
| rmove_complete            |           506 |             396 |           43.9 |
| recruit_complete          |           113 |             789 |           87.5 |
| survey_time_peak          |           902 |               0 |            0   |
| expansion_site            |           902 |               0 |            0   |
| expansion_factor          |           901 |               1 |            0.1 |