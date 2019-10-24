The Launcher App ([described in detail here](https://github.com/solid/authorization-and-access-control-panel/blob/master/Proposals/LauncherApp.md)) brings together a number of features needed by Solid. 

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

UI framework and prototype
Ontology decisions
Communication protocol decisisons
Implementation for OpenID Connect
Would require changes to the visibility of wACL rules published by servers
(open issue on that)

## 3. Working Prototype



## 4. Further Work

HTTP Signatures if needed

New protocols such as 

 



