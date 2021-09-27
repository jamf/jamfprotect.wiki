## The Jamf Protect API
The Jamf Protect API is the primary resource for programmatically interacting with Jamf Protect. The Jamf Protect API uses GraphQL, an advanced query service and language that allows you to search and access your data from a single endpoint.

To learn more about GraphQL, see the **[Introduction to GraphQL](https://graphql.org/learn)** page on the GraphQL Foundation website.

For more information on the Jamf Protect API see [here](https://docs.jamf.com/jamf-protect/documentation/Jamf_Protect_API.html).

## Queries and Mutations
The Jamf Protect API (like most GraphQL APIs) uses the following query types as the entry point of the API:

* **Queries** — Search your Jamf Protect data and return a result in JSON format
* **Mutations**— Write changes to your Jamf Protect data and return optional results in JSON format

A full list of available queries and mutations for the Jamf Protect API can be found [here](https://docs.jamf.com/jamf-protect/documentation/Queries_and_Mutations.html).

## API Scripts
You can incorporate Jamf Protect API requests into scripts using common languages that can make HTTP requests, such as Python and Bash.  This repository contains [various scripts](https://github.com/jamf/jamfprotect/tree/main/API%20Queries%2C%20Mutations%20and%20Scripts/Scripts) that can be used to perform such actions as:
* Export all Alert data
* List and delete all computers that have not checked in within a specified timeframe

## Testing with the Jamf Protect API
You can interact with and test the Jamf Protect API by using Altair GraphQL Client, a debugging application specifically designed for GraphQL APIs. With Altair, you can easily test and develop queries and interact with the GraphQL schema documentation.

To learn more about the Altair GraphQL Client application, see the [Altair documentation website](https://altair.sirmuel.design/docs/).