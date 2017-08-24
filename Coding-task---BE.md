## Overview

Create a small web service that performs the word finding task as described
below.

We would prefer your solution in Perl, however if you feel more comfortable in
Python, Ruby, Scala, or Javascript then that is also acceptable.

For the core word-finding algorithm, we'd like you to think up and create the
code yourself.

We don't expect you to spend hours on this. Feel free to look at documentation
for Docker and any middleware libraries you decide to use.

## Deliverables

A public github repository containing all source code required to run the
solution. 

AND

* If you are familiar with Docker (or would like the extra challenge) then
  supply your solution encapsulated in a Docker container publicly hosted at
  hub.docker.com. The Docker container, when run, will have an HTTP API
  listening on port 80.

OR

* If not familiar with Docker then add instructions in the readme for running it
  and any prerequisites required.

The API has two endpoints:

* `/ping` -- returns 200 OK

* `/wordfinder/:input`

  where :input is a collection of letters from a-z (letters
  may repeat) This endpoint shall returns a JSON array of all words that can be
  built from the given letters. Not all input letters have to be used. Input
  letters can only be used once each.

Note that a dictionary can usually be found at /usr/share/dict/words on most
Linux systems, if the appropriate package is installed.

If you have used docker we should be able to do this to test your solution:

```
$ docker build -t submission .
...
$ docker run -d -p 8080:80 submission
...
$ curl http://localhost:8080/ping
OK
```

```
$ curl http://localhost:8080/wordfinder/dgo
[ "do", "dog", "go", "god" ]
```

If you have chosen not to use docker them please ensure you include a readme
explaining how to run and test your solution.

## Thanks

Thanks for your time completing this task. If you have any questions you can email support@strategicdata.com.au.