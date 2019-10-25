Currently every Solid App needs to build it's own logic for access control decisions. This limits the ability for access control to evolve quickly to address the many interesting use cases Solid is designed for, such as allowing access to friends of a friends of someone, age based verification, etc... Each App being on the same footing it is not easy or possible for App instances [to be distinguished by a Resource Server from their Origin](https://github.com/solid/authentication-panel/issues/18#issuecomment-534539775). Furthermore for an App to be able to get access to space on a Pod, it needs to follow publicly available information ([see App Discoverability](https://github.com/solid/solid/blob/master/proposals/app-discovery.md)) which the user may prefers to keep private. Finally the various identities a user may wish to use need to be available to each App, which can easily leak that information to their origin. 

What is missing is in short a most trusted app that the user can rely on to keep protected information secret (a flexible keychain), keep track of App preferences to limit their ability to authenticate to remote resources, reduce consent fatigue by automating authentication decisions as specified in user policy files, and simply to present the user with his preferred apps and their settings on different platforms. 

We first presenting the advantages of the Launcher App in greater detail, then detail how to get to a minimal working implementation in 3 steps with a 4th step for future work.

## Overview of App Launcher benefits

The Launcher App ([described here](https://github.com/solid/authorization-and-access-control-panel/blob/master/Proposals/LauncherApp.md)) brings together several features needed by Solid. 

* By maintaining an App registry, and presenting it visually, the Launcher App makes it easy to access one's apps, without the list of apps each person uses needing to be public. (The Registry may be visible only to the Launcher App).
The App registry (see [app config](https://github.com/solid/solid/blob/master/proposals/app-discovery.md) and [app discovery](https://github.com/solid/solid/blob/master/proposals/app-discovery.md)), controlled by the Launcher App, can contain or link to
  * an App Manifest, containing data about App provenance, creators, bug databases, ...
  * data describing how to launch the App (iframe, new tab, separate window, ...) on different platforms (e.g. mobile, laptop, home computer)
  * user preferences such as
    * restrictions on where the App can authenticate to
    * [authentication policies](https://github.com/solid/authorization-and-access-control-panel/issues/50) for the user to reduce the cognitive burden of having to make access control decisions in order to avoid consent fatigue.
  * a set of user identifiers (WebIDs, WebKeys, ...), [Verifiable Claims](https://www.w3.org/2017/vc/WG/), OpenID Connect endpoints with which Apps can authenticate.
  * a log of authentication events to make the authentication history transparent to the user
  * allow an App to delegate to another (unknown to it) App content that it does not know how to display
* It can give each App instance an Identity (an AppId), and provide space for the App's working files
* Enable Access Control Requests for an App to a resource, 
  * by working out which of the user's set of claims would best be suited for successful authentication to a resource (WebID, Drivers Licence, Age Credential? ...) given the published wACL for that resource ([see issue 75 of wACL spec](https://github.com/solid/web-access-control-spec/issues/75)),
  * provide authentication to resources for each App, by signing tokens or headers [when allowed by the user's policies](https://github.com/solid/authorization-and-access-control-panel/issues/50).


We want to be able to have an operational App as soon as possible. Such an App will allow us test the viability of the idea, learn from implementation experience, receive user feedback, and coordinate with other Solid panels. The building of the App can proceed in 4 rough stages listed below.

## 1. Exploratory stage

[This repository](https://github.com/bblfish/LauncherApp) has already shown that the [JavaScript Windows.postMessage method](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)  allows communication between a launcher and the launched apps from remote origins opened in IFrames, new Tabs or even new browser windows. We should test it with various browsers on different platforms.

I tested the creation and secure storing of public/private keys as well as the authentication of apps using the W3C standardised [Web Crypto API](https://github.com/scala-js/scala-js-dom/blob/master/src/main/scala/org/scalajs/dom/crypto/Crypto.scala) in [rww-scala-js](https://github.com/read-write-web/rww-scala-js) repository for a server using [HTTP-Signature](https://github.com/solid/authentication-panel/blob/master/HttpSignature.md). We should investigate how this would function with Solids adaptation of OpenID Connect, starting with [Jaxon Creed's comment on signing tokens](https://github.com/solid/authorization-and-access-control-panel/issues/45#issuecomment-538449999)).

It would help to also check out some further technical options beyond signing tokens or HTTP headers for an App. 
Would it be possible for the Launcher App to take further control of all data fetched on the web using  Web or Service Workers? 

## 2. Initial Prototype Implementation

A prototype would need to have the following:

* A basic UI to 
  * add apps to the registry
    * create an AppID for an App
    * add some space for the apps to Solid
  * show apps in the registry
  * allow launching of Apps
* Sign tokens or headers for access control to resources using OpenID Connect ([See Jaxon Creed's comment](https://github.com/solid/authorization-and-access-control-panel/issues/45#issuecomment-538449999)) and if servers implement [HTTP-Sig](https://github.com/solid/authentication-panel/blob/master/HttpSignature.md) with that too.

The above would require 
  * App registry ontology
  * AppID description
  * vocabulary for the communication between the apps
  * Decision as to which OpenID Connect protocol for Solid to use 

The first implementation should work with currently deployed Solid servers, though it would help [to consider the many advantages of wACLs being readable by Apps](https://github.com/solid/web-access-control-spec/issues/75).

## 3. Working Beta
 
An early beta would require

* a well designed and useable User Interface (requiring help from a designer) 
* established (basic) ontologies for App metadata for the Manifest, discovery, etc..
* good test coverage,
* resolve remaining issues, 
* a browser button to add apps to the App Launcher in one click,
* adapt a selected set of Solid apps to work with the App Launcher

## 4. Further Work

* [HTTP Signatures](https://github.com/solid/authentication-panel/blob/master/HttpSignature.md) or similar would make it possible to keep a functionality close to WebID-TLS whilst being HTTP2.0 compliant. This would require implementation of the server (as done 4 years ago in [rww-play](https://github.com/read-write-web/rww-play/blob/dev/app/rww/auth/HttpAuthentication.scala#L78))
* The [Verifiable Claims WG at W3C](https://www.w3.org/2017/vc/WG/) aims to build a standard for attribute based authentication (eg. age based claims). This will integration into the wACL rules, and server and client reasoning to be developed to follow proofs.
* Develop reasoning to make Access Control much more flexible as described in [future work section of 2nd-year report](http://co-operating.systems/2019/04/01/PhD_second_year_report.pdf). This would allow
  * wACLs to flexibly describe groups of agents that can be given access:
     * people who can prove they are over a certain age
     * people who can prove they have a drivers licence,
     * friends of someone's friends
     * extended family, ...
  * wACLs to describe relations of groups to sets of resources described by regular expressions or by attriubtes 
   (a group of users can access any resource that is part of a given project, or bird pictures, etc. This is also known as attibute based access control)
  * enable use cases from the Verifiable Claims WG 
* Prove the security of the implementation using formal methods that fit the architecture of the web,
* Develop similar frameworks for the Desktop, Android and iOS.


 



