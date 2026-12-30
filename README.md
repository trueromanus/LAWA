# Local Web Application Specification for version 1.0
## Overview
This document contains the specification for a Local Web Application. A Local Web Application is a mechanism that allows any web application to run on a local machine and access certain local system capabilities (as example such as the file system etc) that are otherwise inaccessible through a standard web browser. This document serves as a guide for those wishing to build their own web application, explaining how your application can access an API to utilize various features of the local machine.

## Terminology
* **Local Web Application** is a standard web application consisting of HTML, CSS, and JS files, which may also include resource files such as images, fonts, etc. The shortened name **LAWA** can also be used.
* **LAWA Host Application** an application installed on the user's machine that will act as a backend for LAWA applications. The shortened name **LAWA Host** can also be used.
* **LAWA Manifest** a special JSON file that describes an application, including its name, download link, supported sharing types, and more. Every LAWA application must have such a file in they root. More details [here](#lawa-manifest).
* **LAWA JavaScript Application API** is a JavaScript file, or a collection of such files, containing a set of functions for accessing the capabilities of the local machine. More details [here](#lawa-javascript-application-api).

## LAWA Manifest

The LAWA Manifest includes a file containing a JSON object. A JSON object contains both mandatory and optional fields. For proper operation, a LAWA Manifest file must be present in LAWA application root directory, with all mandatory fields filled in. File must have name `webapp.json`. Manifest have follow required fields:
* `identifier` (string) must contains global unique identifier. Recommend using company domain plus application name (e.g. mycompany.com.myapplicationname) or other global identifier like GUID.
* `title` (object{"": string}) a JSON object where each key must be a language code—either as a pair (e.g., `zh-cn`) or as a single identifier (e.g., `en`). Each key must correspond to a specific language code, and the associated value must contain the translation of the application name for that language. If the appropriate language is not installed on the user's computer, the first translation option from this list will be used.
* `description` (object{"": string}) a JSON object where each key must be a language code—either as a pair (e.g., `zh-cn`) or as a single identifier (e.g., `en`). Each key must correspond to a specific language code, and the associated value must contain the translation of the application description for that language. If the appropriate language is not installed on the user's computer, the first translation option from this list will be used.
* `version` (string) contains the application version in the form of at least 3 numbers.
* `manifestUrl` (string) contains a URL from which these manifests can be downloaded. These URLs are used to check for the availability of a new version of the application.
* `startupPage` (string) contains the filename of the HTML page that will be opened after the application is launched.
* `appIcon` (string) contains embedded application icon encoded in base64. Must contains header before encoded data with define image format (like `data:image/svg+xml;base64,`).
* `downloadUrls` (array[{type: string, url: string},...]) A list of sources from which the application will be downloaded. `type` parameter can take the following values: `zip`, `file`. The `url` parameter represents the URL from which the file will be downloaded.
* `factors` (array[string,...]) list of factors which application support. Values can be: `mobile`, `tablet`, `notebook`, `desktop`, `tv`. Once the application has been launched, it is possible to determine the specific factor under which it is running via [JavaScript Application API](#lawa-javascript-application-api).
* `developers` (array[string,...]) a list of developers' names.

## LAWA JavaScript Application API
JavaScript Application API (or short AppApi) it declared 
### Platform APIs
**getApiVersion() = string** a method for obtaining a supported version of the LAWA JavaScript Application API in string format. Example result: '1.0'.  
**isSupportApi(string api) = Promise(boolean)** a method for checking whether a particular LAWA JavaScript Application API is supported or not. Parameter **api** can be one from possible values: filesystem, share, keyvalue, webmail, identity. Example: const isFileSystemSupported = await isSupportApi('filesystem'). isFileSystemSupported will be equal `true` if file system supported by `LAWA Host Application` or on current user account.  
**getMachineInfo(string detail) = string || number** a method for obtaining details on the user's machine. Parameter **detail** can be one from possible values: cpu, cpufrequency, memory, os, bitness, processorscount, video, videomemory, osversion.

