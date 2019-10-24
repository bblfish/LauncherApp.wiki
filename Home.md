The Launcher App ([described here](https://github.com/solid/authorization-and-access-control-panel/blob/master/Proposals/LauncherApp.md)) brings together a number of features needed by Solid. 

* By maintaining an App registry it allows the user to have an oversight over the apps she likes to use. The App registry, controlled by the Launcher App, can contain or link to 
  * data about App provenance, creators, bug databases, etc...
  * how to launch the App (iframe, new tab, separate window, ...) on different platforms
  * user preferences such as
    * restrictions on where the App can authenticate to
    * authentication policies for the user to reduce the cognitive burden of having to make access control decisions (and so avoid pop-up fatigue)
  * A set of user identifiers, [Verifiable Claims](https://www.w3.org/2017/vc/WG/), OpenID Connect endpoints, the user can authenticate with, and which ones can be used by each App 
  * a log of authentication actions to allow the user to have some oversight over what an App is doing
* It can give each App instance an Identity (an AppId is a subset of WebIDs), and provide space for the App's working files
* Enable Access Control Requests for an App to a resource, 
  * by working out which Claims would best be suited for a successful authentication to a resource (WebID, Drivers Licence, Age Credential?....) given the wACL rules linked from a resource  as well as the user's preferences
  * provide authentication to resources for each Apps, by signing tokens or headers when needed and allowed by the user's preferences.

To explore the space in a pragmatic way so as to quickly be able to have an operational App and so be able to work out the viability of the idea, build an initial working implementation and receive user feedback the following steps would need to be taken.

## 1. Exploratory stage

This repository has already show that the [Windows.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) functionality allows communication between a launcher and the launched apps from remote origins.

One should build this out and verify that it works as per spec on browsers from different operating systems.

The storing of private keys using the Web Crypto API has already been tested in [rww-scala-js](https://github.com/read-write-web/rww-scala-js) repository for a server using [HTTP-Signature](https://github.com/solid/authentication-panel/blob/master/HttpSignature.md). One should explore how this would function with OpenID Connect as used by Solid.

The minimal implementation of the Launcher App would just sign tokens or HTTP headers for an App on request. It would be useful to see if the Launcher App could completely control the fetching of resources for Apps, as this would increase its control over authentication decisions. This could allow the Launcher App to provide further features such as a Quad Store to allow apps to search data more widely without different apps needing to refetch data. Exploring the limits of what is possible would allow one to make better decisions for the longer term evolution of the Launcher App.

## 2. Initial Prototype Implementation

Having an initial prototype done quickly is important to test out the idea, and make better estimates regarding further work. A prototype would need to have the following:

* A basic UI to 
  * add apps to the registry
    * create an AppID for an App
    * add some space for the apps to Solid
  * show apps in the registry
  * allow apps to be launched 
* Sign tokens or headers for access control to resources [See this comment by Jaxon Creed](https://github.com/solid/authorization-and-access-control-panel/issues/45#issuecomment-538449999).

This would require the following initial prototypes to be ready

* Ontology decisions
  * App registry ontology
  * AppID description
  * for communication between the apps

* Decision as to which OpenID Connect protocol for Solid to use 

Impact on existing servers could be none, though it would help to [consider the
many advantages of wACLs being readable by Apps](https://github.com/solid/web-access-control-spec/issues/75).

## 3. Working beta

At this point given the previous work an early beta would require taking decisions given the experience built up
to then. But it clearly would involve

* A reasonably aesthetic User Interface - and so require help from a designer
* well enough established ontologies for metadata
* Good test coverage
* ironing out of issues that remain
* some way of making it easy to add apps
* working with a list of apps to see how well they function together

## 4. Further Work

* [HTTP Signatures](https://github.com/solid/authentication-panel/blob/master/HttpSignature.md) or similar would make it possible to keep a functionality close to WebID-TLS but be HTTP2.0 compliant. 
* Consider what [Verifiable Claims WG at W3C](https://www.w3.org/2017/vc/WG/) can bring to improved access control decisions
* Develop reasoning to make Access Control much more flexible as described in [future work section of 2nd year report](http://co-operating.systems/2019/04/01/PhD_second_year_report.pdf) so as to make use cases of Verifiable Claims Group implementable.


 



