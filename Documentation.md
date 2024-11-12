# Naming Conventions

**Master semantic models:**
| Item                                  | Prefix    | Postfix
| -                                     | -         | -
| Origin Fact Tables                    | FCT -     |
| Origin Dimension Tables               | DIM -     |
| Origin Bridge Tables                  | BRI -     |
| Origin Calendar (Date) Tables         | CAL -     |
| Business Key Columns                  | _BK -     |
| Date Key Columns                      | _DK -     |
| Many-to-many relationship columns     | _MM -     |
| Origin Dimension Tables               | _MS -     |
| Final Fact Tables                     | $         |
| Final Final Bridge Tables             | ~ BRI -   |
| Test Tables                           | ~ TST -   |
| Reverse ETL Tables                    | ~ RTL -   |
| Final Dimension Tables                |           |
| Calculation Groups                    | #         |
| Field Parameters                      | @         |
| Hidden Tech Tables                    | ~         |
| RLS Tables                            | §         |
| Direct Query Tables                   |           | (DQ)

**Composite semantic models:**
| Item                                  | Prefix    | Postfix
| -                                     | -         | -
| Fact Tables                           | €         |
| Dimension Tables                      | *         |
| Writeback tables (e.g. for planning)  | !         |
