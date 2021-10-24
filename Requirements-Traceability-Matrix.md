| User Story | Priority |   Status   | Test Case ID |              Test Case             |
|:----:|:--------:|:----------:|:------------:|:----------------------------------:|
| Return Response Status Code Correctly   |  Medium  |   Passed   |      TC1     | Test status code GET all people |
|     |     |   Passed   |      TC2     | Test status code GET people by date |
|     |     |   Failed   |      TC3     | Test status code GET people by date (no value) |
|     |     |   Passed   |      TC4     | Test status code GET people by date (invalid date param) |
|     |     |   Failed   |      TC5     | Test status code GET people by date (empty date param) |
|     |     |   Passed   |      TC6     | Test status code POST people by date |
|  Return Response Body Structure Correctly   |  High    |   Passed   |      TC7     | Test GET all people structure |
|     |     |   Passed   |      TC8     | Test GET people by date structure |
|     |     |   Failed   |      TC9     | Test GET people by date structure (no value) |
|     |     |   Passed   |      TC10     | Test GET a person in people by date structure |
|     |     |   Passed   |      TC11     | Test POST response message when post duplicate people to database |