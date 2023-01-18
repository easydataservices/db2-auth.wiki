# Welcome to the AUTH Service project blog

News and updates...

## 2023-01-18
The new code uploaded today contains design tweaks and extensions with a view to supporting Spring SessionRepository. Please note that this is still only a prototype.

## 2023-01-11
### New Year, New Code
Today I removed the old repository and started over.

Why? Because I erred by believing that arrays of LOBs over 32KB were not supported by the Db2 JDBC dirver. It turns out that this limitation was because I was using a byte array to manipulate the LOB within the array row. Using a java.sql.Blob instead, all is now well.

So, after complicating the design to cater for a non-issue, I have now been able to revert to the original, intended design. The new code is simpler and a better solution. I have tested it (informally) by saving and retrieving arrays of session attributes, using mixed sizes up to the 2MB limit (imposed by the schema definition). Save and retrieve operations are both now done by a single call to the database, instead of multiple calls.

### Future steps
Apart from formal testing and any bug fixing, the core of the AUTH Service is complete. There are 2 future development objectives:
1. The ADMIN module. This will provide batch functionality to initiate and complete partition switches, to allow housekeeping activities (e.g. reorg) to run against the inactive partition without contention.
2. Extending the core of the AUTH Service to support Spring [SessionRepository](https://docs.spring.io/spring-session/docs/current/api/org/springframework/session/SessionRepository.html). This would support a recognised standard; it feels like an obvious goal.