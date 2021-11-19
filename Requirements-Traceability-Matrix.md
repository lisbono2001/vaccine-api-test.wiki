| User Story | Priority |   Status   | Test Case ID |              Test Case             |
|:----:|:--------:|:----------:|:------------:|:----------------------------------:|
| 1. Return Response Status Code Correctly   |  Medium  |   Passed   |      TC1     | Test status code GET all people |
|     |     |   Passed   |      TC2     | Test status code GET people by date |
|     |     |   **Failed**   |      TC3     | Test status code GET people by date (no value) |
|     |     |   Passed   |      TC4     | Test status code GET people by date (invalid date param) |
|     |     |   Passed   |      TC5     | Test status code GET people by date (empty date param) |
|     |     |   Passed   |      TC6     | Test status code GET people by reservationId |
|     |     |   Passed   |      TC7     | Test status code GET people by reservationId (no value)|
|     |     |   Passed   |      TC8     | Test status code GET people by reservationId (invalid date param) |
|     |     |   Passed   |      TC9     | Test status code GET people by reservationId (empty date param) |
|     |     |   Passed   |      TC10     | Test status code GET count total people by date |
|     |     |   Passed   |      TC11     | Test status code GET count total people by date (no value) |
|     |     |   **Failed**   |      TC12     | Test status code GET count total people by date (invalid date param) |
|     |     |   Passed   |      TC13     | Test status code GET count total people by date (empty date param) |
|     |     |   Passed   |      TC14     | Test status code GET count walk-in people by date |
|     |     |   Passed   |      TC15     | Test status code GET count walk-in people by date (no value) |
|     |     |   **Failed**   |      TC16     | Test status code GET count walk-in people by date (invalid date param) |
|     |     |   Passed   |      TC17     | Test status code GET count walk-in people by date (empty date param) |
|     |     |   Passed   |      TC18     | Test status code POST people by date |
|     |     |   Passed   |      TC19     | Test status code duplicate POST people by date |
|     |     |   Passed   |      TC20     | Test status code DELETE people by date |
|     |     |   Passed   |      TC21     | Test status code duplicate DELETE people by date |
| 2. Return Response Body Structure Correctly   |  High    |   Passed   |      TC1     | Test GET all people structure |
|     |     |   Passed   |      TC2     | Test GET people by date structure |
|     |     |   **Failed**   |      TC3     | Test GET people by date structure (no value) |
|     |     |   Passed   |      TC4     | Test GET a person in people by date structure |
|     |     |   Passed   |      TC5     | Test POST response message when post people to database |
|     |     |   Passed   |      TC6     | Test POST response message when duplicate post people to database |
|     |     |   Passed   |      TC7     | Test DELETE response message when delete people people database |
|     |     |   Passed   |      TC8     | Test DELETE response message when duplicate delete people to database |