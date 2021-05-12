# Worker Jobs

A series of background tasks are processed via the Submissions API as worker jobs. These jobs are defined in the `src/Core/Jobs` project folder.

## Publications Job
The `Publication Job` is an aggregator that queries the [Europe PubMed Central API](https://europepmc.org/RestfulWebService) to find potential articles associated with organisations that are registered on the Directory. 

Due to the volume of articles hosted by EPMC, these articles and their relevant metadata are cached in the working database, so that it can be accessed in real-time by users using the Directory. 

The `Publication Job` is a scheduled job that runs daily (00:00 UTC). Individual organisations are able to opt-out of this feature via the ADAC panel on Directory.

### Configuration
| Key                       | Value                              | Description                                                              |
|---------------------------|------------------------------------|---------------------------------------------------------------------------|
| `Publications:EpmcApiUrl` | `https://www.ebi.ac.uk/europepmc/` | The base URL of the EMPC API, this should only change when the API updates|
