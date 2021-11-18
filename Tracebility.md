Welcome to the ServiceSite-Api-Testing wiki!

| test case id | test name | status |
|:----------:|:-------------|:--:|
| T1 | Test get all people status code | O |
| T2 | Should return 401 since data already in db | X |
| T3 | Should return 504 gov server failed | X |
| T4 | Test get people by invalid date format | O |
| T5 | Test get people by valid date format and data existed | O |
| T6 | Test get people by date with no date param should return 202 | X |
| T7 | Get people by date (no date in db) | O |
| T8 | Mock ./axiosConfig | O |
| T9 | Test getPeopleByDate | O |
| T10 | Test response structure | X |
| T11 | Should return status 200 and right structure | O |
| T12 | Should return status 200 and right structure | O |