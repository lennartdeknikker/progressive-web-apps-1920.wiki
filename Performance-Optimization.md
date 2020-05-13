# Performance Optimization
what, why, and how much effect
## Approach
To improve performance and perceived performance, I applied multiple techniques. Using this techniques, the application can still be used on slow connections and with caching it's even possible to make part of the application load without the need of an internet connection. To test and observe the effects all these techniques accomplish, I used two different tools:
### [Webpagetest](https://www.webpagetest.org/)
This tool is used to run a speed test for any website. The website also provides more information on ways to achieve better results. [(1)](https://www.webpagetest.org/)

Below you can see the final performance results:
![webpagetest results](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/webpagetest-results.png)
![webpagetest results](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/webpagetest-waterfall.png)

### [Lighthouse](https://developers.google.com/web/tools/lighthouse)
> Lighthouse is an open-source, automated tool for improving the quality of web pages. You can run it against any web page, public or requiring authentication. It has audits for performance, accessibility, progressive web apps, SEO and more.

> You can run Lighthouse in Chrome DevTools, from the command line, or as a Node module. You give Lighthouse a URL to audit, it runs a series of audits against the page, and then it generates a report on how well the page did. From there, use the failing audits as indicators on how to improve the page. Each audit has a reference doc explaining why the audit is important, as well as how to fix it.

As stated in the documentation [(2)](https://developers.google.com/web/tools/lighthouse), this second tool does a lot of the same things, but can also run on sites served locally. This makes it easier to test out optimization steps during development and shows low hanging fruit to get better results before deployment.

For a better view on what improvements are necessary, I throttled down the connection during these lighthouse tests. That's necessary, because it's hard to see what can improve for small applications, since on most internet connections these are fast anyway.

Below you can see the current test results:
![lighthouse results](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/lighthouse.png)


## Application
Below I will explain all steps I took to improve the overall performance. I will explain what it is, why I did it and the results it achieved.

This image shows the overview from the network tab in dev tools. It shows image frames that show what's loaded when and the waterfall view for all resources.

![waterfall](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/performance.png)

### SSG
The step that achieved most results is writing a script that statically generates all pages. This improves the performance because there's no need to do any more API calls after the build scripts have run. For users of this application, it's only necessary to obtain the html pages from the server the application is hosted on. All content is already rendered within these pages.

![ssg results](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/ssg/document%20load%20time.png)

#### Static pages
The application as of now exists of two main pages, respectively showing upcoming as well as past launches. These two pages are first rendered when running the build scripts. The data for the launches is obtained from the SpaceX API and then distributed into tiles on both those pages. It checks what pages are in the pages folder. If there's any data necessary for a certain page, this can be defined in a script in the `data` folder.

```js
globP('**/[!_]*.ejs', { cwd: `${srcPath}/pages` })
    .then((files) => {
      console.log('generating static pages:', files)
      
      files.forEach(async (file) => {
        const config = await createDataObject(file.slice(0, -4))
        const fileData = path.parse(file)
        const destPath = path.join(distPath, fileData.dir)

        fs.mkdirs(destPath)
          .then(() => ejsRenderFile(`${srcPath}/pages/${file}`, { ...config }))
          .then((pageContents) => ejsRenderFile(`${srcPath}/layouts/index.ejs`, { ...config, body: pageContents }))
          .then((layoutContent) => {
            fs.writeFile(`${destPath}/pages/${fileData.name}.html`, layoutContent)
          })
          .catch((err) => { console.error(err) })
      })
    })
    .catch((err) => { console.error(err) })
```

#### Dynamic pages
```js
Api.get().then((allLaunches) => {
    console.log('obtained data for', allLaunches.length, 'launches')
    allLaunches.forEach(async (launch) => {      
      const config = await createDataObject(fileName, launch)
      fs.writeFile(`${flightDataPath}/${launch.flight_number}.js`, 'const data = ' + JSON.stringify(launch))
      
      ejsRenderFile(`${srcPath}/pages/${file}`, { ...config })
        .then((pageContents) => ejsRenderFile(`${srcPath}/layouts/details.ejs`, { ...config, body: pageContents }))
        .then((layoutContent) => {
          fs.writeFile(`${destPath}/${launch.flight_number}.html`, layoutContent)
        })
        .catch((err) => { console.error(err) })      
    })
  })
```
The part above renders the dynamic pages. One API call on the server obtains all launches first. Then, for each launch a page is rendered using the `.ejs` templating engine. These pages are then saved in the details folder and can be requested by any user without doing any more calls to the API the data comes from. 

### Minification
After rendering all the necessary pages, a second script in the build folder called `minify.js` will run to minify all the resources. This will not only be done for the `.html` files, but also for all `.js` and `.css` files in the `assets` folder. I do this using streams which optimizes the memory needed during the build process. 

As you can see below, after minification these css files are almost half the size and load almost twice as fast. For small css files like these, the results are so small that it won't be noticed, but it's nice to know it has an effect.
![results without minification](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/minification/without%20min.png)

![results after minification](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/minification/min.png)

### Caching
Another way, performance was improved is by caching all recurring elements of the application. Those are the header, footer and navigation for example. These will be part of all pages and will be loaded really fast after First View. When a launch is viewed, only the data for that specific launch is saved in cache storage, so on Repeat View it will show right away.

Below you see the difference when caching strategies are applied. As you can see this makes a huge difference in perceived load speed and it makes most of the content available offline as well.

![results without caching](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/caching/without%20caching.png)

![results with caching](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/caching/with%20caching.png)


### Compression
Lastly, I wanted to `gzip` all files before sending those to the client. After some experimenting, I found out Netlify, where this application is hosted, does all that for me. All static files served from their servers are gzipped automatically as you can see below.

![gzip](https://github.com/lennartdeknikker/progressive-web-apps-1920/blob/master/wiki-resources/audits/gzip.png)
 
## Conclusion
Not all optimizations had a huge effect, but it's nice to know what can be accomplished using these techniques. Rule of thumb for these optimizations is of course that the bigger your application gets, the bigger the results will be. That's what makes these experiments worth your while.

For this application, the resources are quite small though. Even when throttled down, except for caching, there's not that much change in performance after applying the other techniques. Using a service worker, I think much more can be accomplished than I did in this project. There's a lot of other strategies to try out, but even for this project, this small addition in code changed a lot for the perceived loading speed.

## Resources
1. https://www.webpagetest.org/
2. https://developers.google.com/web/tools/lighthouse