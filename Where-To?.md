## Overview of App Launcher benefits

The Launcher App ([described here](https://github.com/solid/authorization-and-access-control-panel/blob/master/Proposals/LauncherApp.md)) brings together several features needed by Solid. 

* By maintaining an App registry, and presenting it visually, the Launcher App makes it easy to access one's apps. The App registry, controlled by the Launcher App, can contain or link to
  * data about App provenance, creators, bug databases, ...
  * data describing how to launch the App (iframe, new tab, separate window, ...) on different platforms (e.g. mobile, laptop, home computer)
  * user preferences such as
    * restrictions on where the App can authenticate to
    * authentication policies for the user to reduce the cognitive burden of having to make access control decisions (and so avoid pop-up fatigue)
  * a set of user identifiers (WebIDs, WebKeys, ...), [Verifiable Claims](https://www.w3.org/2017/vc/WG/), OpenID Connect endpoints,  and which ones can be used by each App to authenticate
  * a log of authentication events to allow the user to have some oversight over what an App is doing
* It can give each App instance an Identity (an AppId is a subset of WebIDs), and provide space for the App's working files
* Enable Access Control Requests for an App to a resource, 
  * by working out which Claims would best be suited for successful authentication to a resource (WebID, Drivers Licence, Age Credential? ...) given the wACL rules linked from a resource  as well as the user's preferences
  * provide authentication to resources for each App, by signing tokens or headers when needed and allowed by the user's preferences.

We want to be able to have an operational App quickly. Such an App will allow us test the viability of the idea, learn from implementation experience, receive user feedback, and coordinate with other Solid efforts. The building of the App can proceed in 4 rough stages listed below.

## 1. Exploratory stage

[This repository](https://github.com/bblfish/LauncherApp) has already shown that the [Windows.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)  allows communication between a launcher and the launched apps from remote origins opened in IFrames, new Tabs or even new browswer windows. We should build this out and verify that it works as per spec on browsers from different operating systems.

I tested the creation and secure storing of public/private keys as well as the authentication of apps using the W3C standardised [Web Crypto API](https://github.com/scala-js/scala-js-dom/blob/master/src/main/scala/org/scalajs/dom/crypto/Crypto.scala) in [rww-scala-js](https://github.com/read-write-web/rww-scala-js) repository for a server using [HTTP-Signature](https://github.com/solid/authentication-panel/blob/master/HttpSignature.md). We should investigate how this would function with OpenID Connect as used by Solid, starting with [Jaxon Creed's comment on signing tokens](https://github.com/solid/authorization-and-access-control-panel/issues/45#issuecomment-538449999)).

It would help to also check out some further technical options beyond signing tokens or HTTP headers for an App. 
Would it be possible for the Launcher App to take further control of all data fetched on the web using  Web or Service Workers? 

## 2. Initial Prototype Implementation

Having an initial prototype is essential to test the idea,  make better estimates regarding further work and guide other processes in the Solid community. A prototype would need to have the following:

* A basic UI to 
  * add apps to the registry
    * create an AppID for an App
    * add some space for the apps to Solid
  * show apps in the registry
  * allow launching of Apps
* Sign tokens or headers for access control to resources using OpenID Connect [See this comment by Jaxon Creed](https://github.com/solid/authorization-and-access-control-panel/issues/45#issuecomment-538449999) and if servers implement HTTP-Sig with that too.

The above would require 
  * App registry ontology
  * AppID description
  * vocabulary for the communication between the apps
  * Decision as to which OpenID Connect protocol for Solid to use 

The first implementation should work with servers as deployed currently, though it would help [to consider the
many advantages of wACLs being readable by Apps](https://github.com/solid/web-access-control-spec/issues/75).

## 3. Working Beta

At this point, given the previous work, an early beta would require taking decisions given the experience built up
to then. But it clearly would involve

* A reasonably aesthetic User Interface - and so require help from a designer
* well enough established ontologies for metadata
* Good test coverage
* ironing out of issues that remain
* A Browser button to make it easy to add apps
* adapt a select set of solid apps to work with the App Launcher

## 4. Further Work

* [HTTP Signatures](https://github.com/solid/authentication-panel/blob/master/HttpSignature.md) or similar would make it possible to keep a functionality close to WebID-TLS but be HTTP2.0 compliant. 
* Consider what [Verifiable Claims WG at W3C](https://www.w3.org/2017/vc/WG/) can bring to improved access control decisions
* Develop reasoning to make Access Control much more flexible as described in [future work section of 2nd-year report](http://co-operating.systems/2019/04/01/PhD_second_year_report.pdf). This would allow
  * acls to flexibly describe groups of agents that can be given access
     * people who can prove they are over a certain age
     * people who can prove they have a drivers licence,
     * friends of someone's friends
     * extended family, ...
  * acls to describe relations of groups to sets of resources described by regular expressions or by attriubtes 
   (a group of users can access any resource that is part of a given project)
  * enable use cases from the Verifiable Claims WG 
* prove the security of the implementation
* Consider similar frameworks for the Desktop, Android, and iOS.


 



