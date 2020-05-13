# Service Worker Implementation
To provide offline functionality, I implemented a service worker. This feature for progressive web apps, makes it possible to apply certain strategies for caching parts of the application, so even when the internet connection is not stable or when a user is completely offline, the application can, although somewhat constrained, still serve the most important content or at least provide some feedback.

To decide on what strategy to apply, I created the job story below:

## Job Story
When a user has a bad or no internet connection, a user wants to get feedback on what features are still working and get his last viewed content served, **so he can** look up some launch when the user is online and still see it when he visits that application later on.

## Strategy
### Caching
To make this possible, I want to cache the details on the launches a user last visited. I also want to cache some elements like the header and footer since that doesn't take in too much storage and is part of all pages. This also improves the perceived performance a lot, since these elements are already there on each repeat view. More details on performance are explained on [this wiki page](https://github.com/lennartdeknikker/progressive-web-apps-1920/wiki/Performance-Optimization).

I chose to cache on network response[(1)](https://developers.google.com/web/fundamentals/instant-and-offline/offline-cookbook) because that way, every time a user requests the page for a certain launch, this is added to the storage. New launches are added frequently. This way every time a new one is added and viewed this will just be added to the cache on top of earlier visited launch pages.[(2)](https://serviceworke.rs/strategy-network-or-cache.html)

Here you see the files that are stored for the main page. Most of these static assets are reused on all the other pages.
![cache storage](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/service%20worker/Screenshot_1.png)

When a user then clicks on a launch to view it's details, the data for that specific launch is saved in cache storage as well:
![cache storage](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/service%20worker/Screenshot_2.png)

### Feedback
When a user is not online, I want to remove or grey out the launches that are not in cache. 
I also want to show a message that tells the user he needs to go online to view all launches.

### Application
This part of my code below, makes sure that every time a fetch request is fired, the application first checks if the necessary elements are in storage. If that's the case, it immediately loads those elements from there. Otherwise, it will fetch those and add them to the storage for next time.
```js
self.addEventListener('fetch', function(event) {
  event.respondWith(
    caches.open('mysite-dynamic').then(function(cache) {
      return cache.match(event.request).then(function (response) {
        return response || fetch(event.request).then(function(response) {
          cache.put(event.request, response.clone())
          return response
        })
      })
    })
  )
})
```

### Resources
1. https://developers.google.com/web/fundamentals/instant-and-offline/offline-cookbook
2. https://serviceworke.rs/strategy-network-or-cache.html
