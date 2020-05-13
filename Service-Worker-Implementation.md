# Service Worker Implementation
To provide offline functionality, I implemented a service worker. This feature for progressive web apps, makes it possible to apply certain strategies for caching parts of the application, so even when the internet connection is not stable or when a user is completely offline, the application can, although somewhat constrained, still serve the most important content or at least provide some feedback.

To decide on what strategy to apply, I created the job story below:

## Job Story
When a user has a bad or no internet connection, a user wants to get feedback on what features are still working and get his last viewed content served, **so he can** look up some launch when the user is online and still see it when he visits that application later on.

## Strategy
To make this possible, I want to cache the details on the launches a user last visited. I also want to cache some elements like the header and footer since that doesn't take in too much storage and is part of all pages. This also improves the perceived performance a lot, since these elements are already there on each repeat view. More details on performance are explained on [this wiki page]()