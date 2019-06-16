# Coding-Challenge
I didn't fork the repository as that would make my code visible to everyone else, including people who wants to do the challenge. I cloned and uploaded to a new repository, but can create a fork if necessary.

## Implementation
1. Added unit tests: The classes BanksCacheBasedTest and BanksRemoveCallsTest perform unit testing on BanksCacheBased and BanksRemoveCalls. Both inherit from an abstract test class called BanksLookupTest. The reasoning behind this is that the content of V1 and V2 should be the same, it's only the source that's different. So instead of writing the same tests for both these tests are implemented in an abstract class.

2. Refactored existing code: The most significant refactoring were:
* Changed BanksCacheBased and BanksRemoveCalls from using static methods and using public static fields. I felt that public static didn't encapsulate the functionality, so I made init() and handle() non-static as well as the cache and config property. The classes now needs to be instantiated.
* Added SparkHandler interface, that is used both for BanksCacheBased and BanksRemoveCalls. The code for setting up handlers for a path was a bit repetitive so an interface makes it pretty clean.
* Added BanksLookup as an abstract class BanksCacheBased and BanksRemoveCalls. Since v1 and v2 API should be the same it made sense to create a common handle() function, and only use separate code for reading from the source (cache or remote). This enabled the filtering functionality I added to be also shared by both (see scope change).
* Use of generic for map and cache (String values) in BanksCacheBased.

3. Implementation of the BanksRemoteCalls.handle() function to complete v2 of the API. I used Apache Http client for connection and MockRemote for unit test of BanksRemoteCalls.

## Changes
I deliberately didn't want to do any changes to the API, as that would be a functional change, but I did make one change however:
* MockRemote did not return a bic for "Banco de espiritu santo", only the name. This might have been an intentional error in the test, but as the API for v1 and v2 should be the same according to the README file, not returning a bic would make v2 not be correct according to the documentation. I therefor changed MockRemote so that bic 9870 is returned. The code works with the original MockRemote (see Heroku deployment for description).
Normally I would have discussed this before making the change, but since it the the weekend and I wanted to complete it today I felt it was a reasonable change to do. Also it's a minor issue as I've verified that the code handles both versions.

## Scope Change
I would be very hesitant to add functionality (or do changes to scope) without discussion, but since I haven't used Spark previously I was curious to see how it handled parameters. So I added a simple filtering on id and name. It needs an exact match on id and a soft match on name (name uses 'contains' and ignore case). So http://localhost:8080/v1/banks/all?id=5678 returns "Credit Sweets", and http://localhost:8080/v2/banks/all?name=ban returns BES and RBB. If both id and name is used as parameters, both need to match.

## Deployment to Heroku
I deployed the main application at Heroku for fun, and easy testing:
* https://banklookup.herokuapp.com/v1/banks/all
* https://banklookup.herokuapp.com/v2/banks/all

V1 uses the cached file as normal, while v2 uses a remote instance:
* https://banklookupremote.herokuapp.com/rbb
* https://banklookupremote.herokuapp.com/cs
* https://banklookupremote.herokuapp.com/bes

V2 is just a copy of the original MockRemote (including 'null' as bic for "Banco de espiritu santo" to demonstrate that the code handles null values) in its own github repository and deployed as another app at Heroku. In order to connect the two, the v2 config file uses https://banklookupremote.herokuapp.com instead of localhost. In order to make the unit tests work I added the original v2 file as a test resource with the same name.

Since they are deployed as free apps it will take a few seconds to spin them up, if they have been inactive.