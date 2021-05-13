A series of background tasks are processed via the Submissions API as worker jobs. These jobs are defined in the `src/Core/Jobs` project folder.

## Analytics Job
The `Analytics Job` generates reports using Google Analytics Data that is associated with a Directory instance. Reports can be ran for the entirety of the Directory, or for each registered organisation.

By default, the reports are generated quarterly.

### Google Analytics Authentication
For authentication with Google Analytics, a key file (JSON) is necessary in order to work with OAuth2. More details on that here: https://developers.google.com/analytics/devguides/reporting/core/v4/authorization

### Configuration
| Key                | Value                              | Description                                                                |
|--------------------|------------------------------------|----------------------------------------------------------------------------|
| `Analytics:ApiKey` | `JSON` | Json object in Google Analytics key file, see above  |
| `Analytics:ViewId` | `int` | ID of the Google Analytics view |
| `Analytics:StartDate` | `"yyyy-MM-dd"` |  Start date of the timeframe to download Google Analytics data (default: `2016-01-01`) |
| `Analytics:MetricThreshold` | `int` | Number of biobanks to include in the ranking for biobank reports (default: `10`)
| `Analytics:EventThreshold`  | `int` | Maximum number of event groups that cann originated from the same location per day (default: `30`) |

## Publications Job
The `Publication Job` is an aggregator that queries the [Europe PubMed Central API](https://europepmc.org/RestfulWebService) to find potential articles associated with organisations that are registered on the Directory. 

Due to the volume of articles hosted by EPMC, these articles and their relevant metadata are cached in the working database, so that it can be accessed in real-time by users using the Directory. 

The `Publication Job` is a scheduled job that runs daily (00:00 UTC). Individual organisations are able to opt-out of this feature via the ADAC panel on the Directory.

### Configuration
| Key                       | Value                              | Description                                                              |
|---------------------------|------------------------------------|---------------------------------------------------------------------------|
| `Publications:EpmcApiUrl` | `https://www.ebi.ac.uk/europepmc/` | The base URL of the EMPC API, this should only change when the API updates|
