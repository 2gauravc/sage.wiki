| #  | Error Type                        | Resolution                              | Remarks                        |
|----|-----------------------------------|-----------------------------------------|--------------------------------|
| 1  | Column does not exist             | Query sanity check                      | Columns exist                  |
| 2` | Operator does not exist date      | Query sanity check                      | Operator matches col data type |
| 3  | Incorrect business logic          | Model training                          |                                |
| 4  | Incomplete query returned by Sage | Increase max_tokens  Query sanity check |                                |
| 5  | Invalid input syntax for integer  |                                         | Operator matches col data type |
