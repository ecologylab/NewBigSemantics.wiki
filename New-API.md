# New BigSemantics API, in JavaScript

Note: Currently, officially we only support Chrome.

## Table of Contents

  - [Basic Usage](#basic-usage)
  - [Interface <code>IBigSemantics</code>](#interface-codeibigsemanticscode)
      - [isReady()](#isready)
      - [onReady(callback)](#onreadycallback)
      - [loadMetadata(location, options, callback)](#loadmetadatalocation-options-callback)
      - [loadInitialMetadata(location, options, callback)](#loadinitialmetadatalocation-options-callback)
      - [loadMmd(name, options, callback)](#loadmmdname-options-callback)
      - [selectMmd(location, options, callback)](#selectmmdlocation-options-callback)
  - [Core Classes](#core-classes)
      - [RepoMan(repoSource, options)](#repomanreposource-options)
      - [RepoMan.loadMmd(name, options, callback)](#repomanloadmmdname-options-callback)
      - [RepoMan.selectMmd(location, options, callback)](#repomanselectmmdlocation-options-callback)
      - [RepoMan.getDomainIntervals()](#repomangetdomainintervals)
  - [Implementations](#implementations)
      - [BSService(serviceLocation, options)](#bsserviceservicelocation-options)
      - [BSExtension(extensionId, options)](#bsextensionextensionid-options)
      - [BSAutoSwitch(extensionId, serviceLocation, options)](#bsautoswitchextensionid-servicelocation-options)
  - [Utilities](#utilities)
      - [BSUtils.unwrap(target)](#bsutilsunwraptarget)

## Basic Usage

Assuming that your application wants to use the BigSemantics Web Service to extract semantic information:

```javascript
var bs = new BSService(); // can also be BSExtension or BSAutoSwitch
bs.onReady(function(err, bs) {
  if (err) {
    console.warn("Cannot initialize BigSemantics: ", err);
    return;
  }

  var url = "http://www.amazon.com/gp/product/B00I8BIBCW/";
  var options = {};
  bs.loadMetadata(url, options, function(err, result) {
    if (err) {
      console.warn("Failed to load metadata: ", err);
      return;
    }

    var metadata = result.metadata;
    var mmd = result.mmd;
    console.log("Metadata received: ", metadata);
    console.log("Accompanying meta-metadata: ", mmd);
  });
});
```

## Interface <code>IBigSemantics</code>

Clients interact with different implementations of the <code>IBigSemantics</code> interface to use the core functionalities of BigSemantics, including metadata extraction and meta-metadata lookup. There are different implementations of the <code>IBigSemantics</code> interface for different use cases.

The <code>IBigSemantics</code> interface contains the following methods:

#### isReady()

Returns a boolean value indicating if the implementation has done initialization (including repository loading) and is ready for use.

#### onReady(callback)

Calls <code>callback</code> when the implementation is ready for use. Parameters of <code>callback</code>:
* <code>err</code>: Error object if error happens during initialization. Otherwise <code>null</code>.
* <code>bigsemantics</code>: The <code>IBigSemantics</code> implementation ready for use. If error happened during initialization, <code>null</code>.

#### loadMetadata(location, options, callback)

Loads semantics information (or *metadata*) from document indicated by <code>location</code>, and calls <code>callback</code> with results. Parameters:
* <code>location</code>: The URL of the target document.
* <code>options</code>: An object containing additional options. Currently supported options:
    * <code>mmd</code>: An prepared meta-metadata object which will be used for extraction. This skips the normal meta-metadata lookup process.
    * <code>mmdName</code>: A meta-metadata name. The meta-metadata object with this name will be looked up in the repository, and used for extraction. This skips the normal meta-metadata lookup process.
    * <code>page</code>: The DOM of the target document. This will skip the normal document downloading process. **Note: this option will be ignored if you are using <code>BSService</code> (that is, delegating to the BigSemantics Web Service).**
* <code>callback</code>: Callback function to receive results. Parameters:
    * <code>err</code>: Error object. <code>null</code> if no errors happened.
    * <code>result</code>: An object containing **both metadata and corresponding meta-metadata**, in two fields <code>metadata</code> and <code>mmd</code> respectively. <code>null</code> if errors happened.

#### loadInitialMetadata(location, options, callback)

Loads the *initial* metadata from the document indicated by <code>location</code>.
**No actual network accesses will happen (thus no redirections will be handled).**
This operation only detects the type of the target location (using <code>selectMmd</code>) and applies location filters specified by the meta-metadata type, resulting in a *canonical URL* for the document.
This canonical URL aims to provide a unique identifier for a document by removing session tracking parameters, anchors, and other parts from the original URL.

Parameters:
* <code>location</code>: The URL to the target document.
* <code>options</code>: An object containing additional options. No particular options supported right now.
* <code>callback</code>: Callback function to receive results. Parameters:
    * <code>err</code>: Error object. <code>null</code> if no errors happened.
    * <code>initialMetadata</code>: The result initial metadata. Contains at least 2 fields: <code>mm_name</code> and <code>location</code>. <code>null</code> if errors happened.

#### loadMmd(name, options, callback)

Loads meta-metadata with specified <code>name</code> from repository, and calls <code>callback</code> with result. Parameters:
* <code>name</code>: The name of the meta-metadata type.
* <code>options</code>: An object containing additional options. No particular options supported right now.
* <code>callback</code>: Callback function to receive results. Parameters:
    * <code>err</code>: Error object. <code>null</code> if no errors happened.
    * <code>mmd</code>: The result meta-metadata. <code>null</code> if errors happened.

#### selectMmd(location, options, callback)

Looks up meta-metadata for specified <code>location</code> using the selector mechanism, and calls <code>callback</code> with result. Note that if there isn't a meta-metadata specifically authored for the target document, a generic meta-metadata (usually <code>rich_document</code>) will be used. Parameters:
* <code>location</code>: The URL of the target document.
* <code>options</code>: An object containing additional options. No particular options supported right now.
* <code>callback</code>: Callback function to receive results. Parameters:
    * <code>err</code>: Error object. <code>null</code> if no errors happened.
    * <code>mmd</code>: The result meta-metadata. <code>null</code> if errors happened.

## Implementations

There are three major implementations of <code>IBigSemantics</code> that clients can use:

#### BSService(serviceLocation, options)

Delegates to the BigSemantics Web Service. Constructor parameters:
* <code>serviceLocation</code>: An object indicating where to find the BigSemantics Web Service. Use <code>null</code> to indicate the default location. If not <code>null</code>, you need to specify the following fields:
    * <code>host</code>: The host name.
    * <code>port</code>: The normal HTTP port (e.g. 80).
    * <code>securePort</code>: The secure HTTP port (e.g. 443).
* <code>options</code>: An object containing additional options. No particular options supported now.

#### BSExtension(extensionId, options)

Delegates to a BigSemantics-powered Chrome Extension. Constructor parameters:
* <code>extensionId</code>: A string indicating which extension to use. Can be undefined or null when used in content script (in which case the extension containing this content script will be used).
* <code>options</code>: An object containing additional options. Currently supported options:
    * <code>extractor</code>: A function that will be used for extraction when necessary. The default extractor is a function named as <code>extractMetadata</code>. It is rare that you will need to implement your own extractor.

#### BSAutoSwitch(extensionId, serviceLocation, options)

Delegates to an extension if installed, otherwise delegates to an instance of the BigSemantics Web Service. Constructor parameters are the same as described in <code>BSService</code> and <code>BSExtension</code>.

Options:
* <code>timeoutForExtension</code>: maximum time (in millisecond) to wait for detecting extension. The reason we have this option is that there is currently no synchronous way of detecting if an extension is installed. Instead, we have to wait for a message from the extension. Default value: 1000 (that is, 1 second). Note: if the user has the extension installed, the initialization process should finish much faster than this maximum timeout.

## Core Classes

Here are some core classes that you may find useful:

#### RepoMan(repoSource, options)

Meta-metadata repository manager.

Constructor parameters:
* <code>repoSource</code>: specification of where to load the meta-metadata repository. It should contain one of the following properties:
    * <code>repo</code>: a JSON object representing the meta-metadata repository to load. This is the same JSON object resulted from deserializing the repository using SIMPL.
    * <code>file</code>: a path to the file that contains the serialized meta-metadata repository in JSON. This only works in Node.JS, since you can't access local files in browser.
    * <code>url</code>: a URL to the JSON document that contains the serialized meta-metadata repository, for example, <code>http://api.ecologylab.net/BigSemanticsService/mmdrepository.json</code>.
* <code>options</code>: Optional object that contains flags or configurations that can affect repository loading and/or serving. Currently the following options are supported:
    * <code>defaultDocumentType</code>: the default document type. By default, this is <code>rich_document</code>.

Instance methods:

#### RepoMan.loadMmd(name, options, callback)

Find meta-metadata by name.

#### RepoMan.selectMmd(location, options, callback)

Find meta-metadata by location, using selectors.

#### RepoMan.getDomainIntervals()

Return a table of minimum downloading intervals for domains, if specified in the repository.

## Utilities

There are some useful utilities in <code>BSUtils.js</code>.

#### BSUtils.unwrap(target)

Sometimes an metadata object can be wrapped in another object.

For example, an Amazon Product metadata object may take the form of

```json
{ "amazon_product": { "title": "...", "location": "...", ... } }
```

This form was used to convey type information along with metadata fields.
However it is not required any more, since now every metadata object contains a 'mm_name' field which indicates its type:

```json
{ "mm_name": "amazon_product", "title": "...", "location": "...", ... }
```

This function helps existing code using the wrapped form obtain the unwrapped metadata.
It inspects the input <code>target</code> in the following steps:
- If <code>target</code> looks like a metadata object (that is, containing <code>mm_name</code> field), returns <code>target</code> unchanged.
- Otherwise, goes through child fields of <code>target</code>, and returns the first child field that looks like a metadata object.
- If no child fields look like a metadata object, returns <code>target</code> unchanged.
