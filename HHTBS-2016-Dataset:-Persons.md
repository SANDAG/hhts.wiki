Person list

## Dataset Fields
| Field | Description | 
| --- | --- |
| `person_id` | unique identifier of person |
| `household_id` | unique identifier of household |
| `person_number` | unique identifier of person within household |
| `travel_date_start` | assigned travel date (online or rMove) |
| `rmove_participant` | used rMove for Part 2 |
| `relationship` | relationship to primary respondent |
| `gender` | gender |
| `age_category` | age category |
| `employment_status` | age 16+ employment status |
| `number_of_jobs` | number of jobs |
| `adult_student_status` | age 18+ student status |
| `educational_attainment` | age 18+ educational attainment |
| `drivers_license` | age 16+ has valid drivers license |
| `military_status` | employed/volunteer military affiliation |
| `ethnicity_americanindian_alaskanative` | age 16+ ethnicity american indian/alaska native |
| `ethnicity_asian` | age 16+ ethnicity asian |
| `ethnicity_black` | age 16+ ethnicity black/african american |
| `ethnicity_hispanic` | age 16+ ethnicity hispanic/latino |
| `ethnicity_hawaiian_pacific` | age 16+ ethnicity native hawaiian/pacific islander |
| `ethnicity_white` | age 16+ ethnicity white |
| `ethnicity_other` | age 16+ ethnicity other |
| `disability` | age 16+ disability or illness that affects ability to travel |
| `height` | age 18+ height in inches |
| `weight` | age 18+ weight in pounds |
| `physical_activity` | age 18+ how physically active are you in a typical week |
| `transit_frequency` | age 16+ use transit how often |
| `transit_pass` | uses transit 1+ days/week, uses a transit pass |
| `school_type` | student (child or adult) type of school attended |
| `school_frequency` | student (adult or child, not homeschooled) how often travel to school |
| `other_school` | student (adult or child, not homeschooled) travel to secondary/other school |
| `school_mode` | travels to school, typical travel mode |
| `daycare_open` | attends daycare, time daycare opens |
| `daycare_close` | attends daycare, time daycare closes |
| `work_location_type` | employed/volunteer (non-active duty or deployed military) workplace location type |
| `occupation` | employed/volunteer (non-active duty or deployed military) occupation |
| `industry` | employed/volunteer (non-active duty or deployed military) industry |
| `hours_worked` | employed/volunteer (non-active duty or deployed military) number of hours worked per week |
| `commute_frequency` | workplace is fixed/varied, typical commute frequency |
| `commute_mode` | commute frequency <> never, typical commute mode |
| `work_arrival_frequency` | commute frequency <> never, arrival time flexibility |
| `work_parking_payment` | commute mode is vehicle, work parking payment method |
| `work_parking_cost` | pays some/all work parking costs, monthly cost ($) |
| `work_parking_cost_dk` | pays some/all work parking costs, do not know cost |
| `work_parking_ease` | commute mode is vehicle, how easy to find parking spot at work |
| `telecommute_frequency` | if job type is not work at home only, typical telecommute frequency |
| `commute_subsidy_none` | commute, no commute subsidy |
| `commute_subsidy_parking` | commute, free/subsidized parking |
| `commute_subsidy_transit` | commute, free/subsidized transit fare |
| `commute_subsidy_vanpool` | commute, free/subsidized vanpool |
| `commute_subsidy_cash` | commute, cash incentives for carpooling/walking/biking |
| `commute_subsidy_other` | commute, other commute subsidy |
| `commute_subsidy_specify` | commute, specify other commute subsidy |
| `has_second_home` | person has a second or part-time home |
| `second_home_address` | secondary home address |
| `second_home_latitude` | secondary home latitude |
| `second_home_longitude` | secondary home longitude |
| `second_home_shape` | secondary home WKT geometry (EPSG:2230) |
| `school_address` | primary school address |
| `school_latitude` | primary school latitude |
| `school_longitude` | primary school longitude |
| `school_shape` | primary school WKT geometry (EPSG: 2230) |
| `second_school_address` | secondary school address |
| `second_school_latitude` | secondary school latitude |
| `second_school_longitude` | secondary school longitude |
| `second_school_shape` | secondary school WKT geometry (EPSG: 2230) |
| `work_address` | primary work address |
| `work_latitude` | primary work latitude |
| `work_longitude` | primary work longitude |
| `work_shape` | primary work WKT geometry (EPSG:2230) |
| `second_work_address` | secondary work address |
| `second_work_latitude` | secondary work latitude |
| `second_work_longitude` | secondary work longitude |
| `second_work_shape` | secondary work WKT geometry (EPSG:2230) |
| `smartphone_type` | age 16+ smartphone type owned |
| `smartphone_age` | qualified smartphone obtained in past four years |
| `smartphone_child` | age 16-17 with qualified smartphone, allowed to use rMove |
| `diary_callcenter` | travel diary completed by call center |
| `diary_mobile` | travel diary completed on mobile device |
| `rmove_activated` | rMove users when activated rMove/when proxy activated rMove |
| `completed_days` | number of days participant completed all surveys |
| `completed_day1` | participant completed all surveys on day 1 |
| `completed_day2` | participant completed all surveys on day 2 |
| `completed_day3` | participant completed all surveys on day 3 |
| `completed_day4` | participant completed all surveys on day 4 |
| `completed_day5` | participant completed all surveys on day 5 |
| `completed_day6` | participant completed all surveys on day 6 |
| `completed_day7` | participant completed all surveys on day 7 |


## Missings Report
| Field                                 |   Valid Count |   Missing Count |   Pct. Missing |
|---------------------------------------|---------------|-----------------|----------------|
| person_id                             |         12472 |               0 |            0   |
| household_id                          |         12472 |               0 |            0   |
| person_number                         |         12472 |               0 |            0   |
| travel_date_start                     |         12472 |               0 |            0   |
| rmove_participant                     |         12472 |               0 |            0   |
| relationship                          |         12472 |               0 |            0   |
| gender                                |         12472 |               0 |            0   |
| age_category                          |         12472 |               0 |            0   |
| employment_status                     |         10699 |            1773 |           14.2 |
| number_of_jobs                        |          6347 |            6125 |           49.1 |
| adult_student_status                  |         10519 |            1953 |           15.7 |
| educational_attainment                |         10519 |            1953 |           15.7 |
| drivers_license                       |         10699 |            1773 |           14.2 |
| military_status                       |          6636 |            5836 |           46.8 |
| ethnicity_americanindian_alaskanative |         10091 |            2381 |           19.1 |
| ethnicity_asian                       |         10091 |            2381 |           19.1 |
| ethnicity_black                       |         10091 |            2381 |           19.1 |
| ethnicity_hispanic                    |         10091 |            2381 |           19.1 |
| ethnicity_hawaiian_pacific            |         10091 |            2381 |           19.1 |
| ethnicity_white                       |         10091 |            2381 |           19.1 |
| ethnicity_other                       |         10091 |            2381 |           19.1 |
| disability                            |         10443 |            2029 |           16.3 |
| height                                |          9923 |            2549 |           20.4 |
| weight                                |          9632 |            2840 |           22.8 |
| physical_activity                     |         10086 |            2386 |           19.1 |
| transit_frequency                     |         10699 |            1773 |           14.2 |
| transit_pass                          |          1270 |           11202 |           89.8 |
| school_type                           |          2926 |            9546 |           76.5 |
| school_frequency                      |          2538 |            9934 |           79.7 |
| other_school                          |          2538 |            9934 |           79.7 |
| school_mode                           |          2386 |           10086 |           80.9 |
| daycare_open                          |           126 |           12346 |           99   |
| daycare_close                         |           126 |           12346 |           99   |
| work_location_type                    |          6531 |            5941 |           47.6 |
| occupation                            |          6531 |            5941 |           47.6 |
| industry                              |          6531 |            5941 |           47.6 |
| hours_worked                          |          6531 |            5941 |           47.6 |
| commute_frequency                     |          5877 |            6595 |           52.9 |
| commute_mode                          |          5877 |            6595 |           52.9 |
| work_arrival_frequency                |          5877 |            6595 |           52.9 |
| work_parking_payment                  |          5021 |            7451 |           59.7 |
| work_parking_cost                     |           320 |           12152 |           97.4 |
| work_parking_cost_dk                  |           376 |           12096 |           97   |
| work_parking_ease                     |          4947 |            7525 |           60.3 |
| telecommute_frequency                 |          5994 |            6478 |           51.9 |
| commute_subsidy_none                  |          5877 |            6595 |           52.9 |
| commute_subsidy_parking               |          5877 |            6595 |           52.9 |
| commute_subsidy_transit               |          5877 |            6595 |           52.9 |
| commute_subsidy_vanpool               |          5877 |            6595 |           52.9 |
| commute_subsidy_cash                  |          5877 |            6595 |           52.9 |
| commute_subsidy_other                 |          5877 |            6595 |           52.9 |
| commute_subsidy_specify               |         12472 |               0 |            0   |
| has_second_home                       |         12472 |               0 |            0   |
| second_home_address                   |         12472 |               0 |            0   |
| second_home_latitude                  |           356 |           12116 |           97.1 |
| second_home_longitude                 |           356 |           12116 |           97.1 |
| second_home_shape                     |           356 |           12116 |           97.1 |
| school_address                        |         12472 |               0 |            0   |
| school_latitude                       |          2386 |           10086 |           80.9 |
| school_longitude                      |          2386 |           10086 |           80.9 |
| school_shape                          |          2386 |           10086 |           80.9 |
| second_school_address                 |         12472 |               0 |            0   |
| second_school_latitude                |           247 |           12225 |           98   |
| second_school_longitude               |           247 |           12225 |           98   |
| second_school_shape                   |           247 |           12225 |           98   |
| work_address                          |         12472 |               0 |            0   |
| work_latitude                         |          4905 |            7567 |           60.7 |
| work_longitude                        |          4905 |            7567 |           60.7 |
| work_shape                            |          4905 |            7567 |           60.7 |
| second_work_address                   |         12472 |               0 |            0   |
| second_work_latitude                  |           606 |           11866 |           95.1 |
| second_work_longitude                 |           606 |           11866 |           95.1 |
| second_work_shape                     |           606 |           11866 |           95.1 |
| smartphone_type                       |         10482 |            1990 |           16   |
| smartphone_age                        |          7737 |            4735 |           38   |
| smartphone_child                      |           133 |           12339 |           98.9 |
| diary_callcenter                      |          4080 |            8392 |           67.3 |
| diary_mobile                          |          4080 |            8392 |           67.3 |
| rmove_activated                       |          8183 |            4289 |           34.4 |
| completed_days                        |         12320 |             152 |            1.2 |
| completed_day1                        |         12011 |             461 |            3.7 |
| completed_day2                        |          8392 |            4080 |           32.7 |
| completed_day3                        |          8397 |            4075 |           32.7 |
| completed_day4                        |          8240 |            4232 |           33.9 |
| completed_day5                        |          8240 |            4232 |           33.9 |
| completed_day6                        |          8240 |            4232 |           33.9 |
| completed_day7                        |          8240 |            4232 |           33.9 |