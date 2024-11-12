# Naming Conventions

*Italic* = Replaced by actual object

**Master semantic models - user generated:**
| Item                                                                      | Convention                                        | Comment
| -                                                                         | -                                                 | -
| SQL File Fact Tables                                                      | FCT - *FactTableName*                             |
| SQL File Dimension Tables                                                 | DIM - *DimensionTableName*                        |
| SQL File Bridge Tables                                                    | BRI - *BridgeTableName*                           |
| SQL File Calendar (Date) Tables                                           | CAL - *CalendarTableName*                         |
| Business Key Columns in Dimensions                                        | _BK - *DimensionTableName*                        |
| Business Key Columns in Facts                                             | _BK - *DimensionTableName*                        |
| Business Key Columns in Facts (multiple w. use relationship calc group)   | _BK - *DimensionTableName* \| *RelationName*      | Postfix with a space and a "\*" to set the default active relationship.
| Business Key Columns in Facts (multiple w. role playing relations)        | _BK - *DimensionTableName* / *RelationName*       |
| Date Key Columns (w. use relationship calc group)                         | _DK - *CalendarTableName* \| *RelationName*       | Postfix with a space and a "\*" to set the default active relationship.
| Date Key Columns in Facts (w. role playing relations)                     | _DK - *CalendarTableName* / *RelationName*        | 
| Many-to-many relationship columns                                         | _MM - *ColumnName*                                |
| Measure Columns in Fact Tables                                            | _MS - *ColumnName*                                |
| Calculation Groups                                                        | # *TableName*                                     | A calc group for use relationships is auto generated w. prefix.
| Field Parameter Tables                                                    | @ *TableName*                                     |
| Hidden Tech Tables                                                        | ~ *TableTypeAbbr* - *TableName*                   | Any other technical tables not yet considered by DeltaTabular.
| RLS Tables                                                                | § *TableName*                                     |
| Direct Query Tables                                                       | *TableName* (DQ)                                  |
| Test Tables                                                               | ~ TST - *TableName*                               |
| Reverse ETL Tables                                                        | ~ RTL - *TableName*                               |

**Master semantic models - auto generated:**
| Item                          | Convention                                | Comment
| -                             | -                                         | -
| Final Fact Tables             | $ *FactTableName*                         |
| Final Bridge Tables           | ~ BRI - *BrideTableName*                  |
| Final Raw Dimension Table     | ~ DIM - *DimensionTableName*              |
| Final Dimension Tables        | *DimensionTableName*                      |
| Base Measures                 | *FactTableName* \| *MeasureColumnName*    | Is the name followed by the measure column prefix "_MS -" 


**Composite semantic models - user generated:**
| Item                                      | Prefix    | Postfix
| -                                         | -         | -
| Fact Tables                               | €         |
| Dimension Tables                          | *         |
| Writeback tables (e.g. for planning)      | !         |
