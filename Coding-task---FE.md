## Overview

Using a front end framework of your choice (e.g. Angular or React), or pure Javascript/HTML/CSS create a single page application.

The application should present a single text input box and a submit button. The user is expected to enter some letters into the input box, for example “dgo”.

When the button is pressed, the page updates to show a list of English words that can be made using those letters. For example, “dog”, “god”.

For the core word-finding algorithm, we'd like you to think up and create the code yourself.

Here is a [list of english words](https://gist.githubusercontent.com/adamc00/a45beb8a0cb55593220f749838c534d0/raw/fd11dcce5df4098839e19f21c50cc2363b9b7863/words.txt) you can use. 

We don't expect you to spend hours on this. Feel free to look at documentation of the tools and languages you choose to use.

## Deliverables

Ensure your submission addresses _both_ of the following requirements.

### 1. A public github repository containing all source code required to run the solution. 

If you are familiar with Docker (or would like the extra challenge) then supply a Docker Compose file which will build and run your solution. The service, when run, will have a server listening on port 8080 (e.g. nginx).

We should be able to do this to test your solution:

```
docker-compose run
```

We would then expect the application to be accessible via http://localhost:8080/

**OR**

If you have chosen not to use Docker them please ensure you include in your readme an explanation of how to run and test your solution including any prerequisites required.

### 2. A "Features / Limitations" section in your readme file

Short dot point responses are fine. We're not after an essay, we want to gain an understanding of anything you considered when implementing your solution.

Note any features or limitations of your solution that may impact a user. If you have implemented any specific UI/UX features to ensure a good user experience then document those. If not, but you are aware of limitations of your solution from a UI/UX perspective, then document those. It's fine to do either of these things, or a combination. We aren't expecting a polished solution.

## Thanks

Thanks for your time completing this task. If you have any questions you can email support@strategicdata.com.au.