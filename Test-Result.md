## Total Test

Tests: 4 failed, 25 passed, 29 total

## API tested
|   | ID | Test Name  |
|---|---|---|
|- **GET** /people/all| U2TC1 |Test status code GET all people|
|- **GET & DELETE** /people/by_date/:date| U1TC2 | Test status code GET people by date |
||U1TC3|Test status code GET people by date (no value)|
||U1TC4|Test status code GET people by date (invalid date param)|
||U1TC5|Test status code GET people by date (empty date param)|
||U2TC1|Test GET all people structure|
||U2TC2|Test GET people by date structure|
||U2TC3|Test GET people by date structure (no value)|
||U2TC4|Test GET a person in people by date structure|
||U1TC20|Test status code DELETE people by date|
||U1TC21|Test status code duplicate DELETE people by date|
||U2TC7|Test DELETE response message when delete people people database|
||U2TC8|Test DELETE response message when duplicate delete people to database|
|- **GET** /people/by_reservationID/:reservationID| U1TC6 | Test status code GET people by reservationId|
||U1TC7|Test status code GET people by reservationId (no value)|
||U1TC8|Test status code GET people by reservationId (invalid date param)|
||U1TC9|Test status code GET people by reservationId (empty date param)|
|- **GET** /people/count/walkin/:date| U1TC10 | Test status code GET count total people by date |
||U1TC11|Test status code GET count total people by date (no value)|
||U1TC12|Test status code GET count total people by date (invalid date param)|
||U1TC13|Test status code GET count total people by date (empty date param)|
|- **GET** /people/count/total/:date| U1TC14 |Test status code GET count walk-in people by date |
|| U1TC15 |Test status code GET count walk-in people by date (no value)|
|| U1TC16 |Test status code GET count walk-in people by date (invalid date param)|
|| U1TC17 |Test status code GET count walk-in people by date (empty date param)|
|- **POST** /getDataFromGov/:date| U1TC18 | Test status code POST people by date |
|| U1TC19 | Test status code duplicate POST people by date |
|| U2TC5 | Test POST response message when post people to database |
|| U2TC6 | Test POST response message when duplicate post people to database |

more info
[see API documentation](https://suchonsite-server.herokuapp.com/api-docs)