# Local Web Application (or short LAWA) Specification
## Overview
This document contains the specification for a Local Web Application. A Local Web Application is a mechanism that allows any web application to run on a local machine and access certain local system capabilities (as example such as the file system etc) that are otherwise inaccessible through a standard web browser. This document serves as a guide for those wishing to build their own web application, explaining how your application can access an API to utilize various features of the local machine.

## Terminology
* **Local Web Application** is a standard web application consisting of HTML, CSS, and JS files, which may also include resource files such as images, fonts, etc. The shortened name **LAWA** can also be used.
* **LAWA Host Application** an application installed on the user's machine that will act as a backend for LAWA applications. The shortened name **LAWA Host** can also be used.
* **LAWA Manifest** a special JSON file that describes an application, including its name, download link, supported sharing types, and more. Every LAWA application must have such a file in they root. More details [here](#lawa-manifest).
* **LAWA JavaScript Application API** is a JavaScript file, or a collection of such files, containing a set of functions for accessing the capabilities of the local machine. More details [here](#lawa-javascript-application-api).

## LAWA Manifest

## LAWA JavaScript Application API
JavaScript Application API (or short AppApi) it declared 
