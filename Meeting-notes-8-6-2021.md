# What we Did
* Event specific movies populating the Ranking page
* Lambdas add Ranking info to the DynamoDB Event Table
* Email is able to be sent with Ranking page link (link is not correctly pulling in the movies yet)

# Discussion
* How to show the Current Rankings/Final Rankings?
* Adding Ranking to DynamoDB
  * Automatically erase the Events after the Event date?
  * Race conditions? [Atomic Counters](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.AtomicCounters)
* Form Field for HostID instead of hard coded.
* Security for not allowing Rankings? (cut-off time? invitees only? unique emails?)

# Next Steps
* Merge PRs
* Remove extra things, make look pretty
* DEMO!!!
* Start filling out the CodeDay Labs Showcase page
* Fix the Event information that is shown after clicking on an invite URL in the invite email
