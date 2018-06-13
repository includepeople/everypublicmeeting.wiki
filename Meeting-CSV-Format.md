Here's the format to [submit a csv or spreadsheet](http://everypublicmeeting.com/node/add/calendar_import) for the quickest addition to the calendar.

id | venue | schedule | start | end | title | body
-- | -- | -- | -- | -- | -- | --
1 | City Hall Chambers | Audit Committee, San Diego City Council | 2018-01-08T17:00:00 | 2018-01-08T18:00:00 | Audit Meeting on 1/8 | This meeting happens about once a month all year round.
2 | City Hall Chambers | Regular Council Meetings | 2018-01-08T22:00:00 | 2018-01-08T23:00:00 | City Council Meeting on 1/8 | This meeting happens about twice per week all year round.
3 | City Hall Chambers | Regular Council Meetings | 2018-01-09T18:00:00 | 2018-01-09T19:00:00 | City Council Meeting on 1/9 | This meeting happens about twice per week all year round.

#### Columns

They *must* be in the order shown above.

- **id**: must increment, starting from 1
- **venue**: The popular/common name of the room the meeting is held in.
- **schedule**: See example above; one body may have multiple committees or calendars
- **start**: Time in the format above, in UTC
- **end**: Time in the format above, in UTC
- **title**: Try to use the simplest, shortest descriptive title. Example: "Smart Growth and Land Use Committee Meeting" might be better called "Planning and Land Use Meeting". Stay consistent, whatever you choose.
- **body**: Optional. Suggested description of meeting frequency.