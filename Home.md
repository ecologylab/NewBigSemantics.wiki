# BigSemantics 2.0 in JavaScript

Note: Currently, officially we only support Chrome.

## Basic Usage

Assuming that your application wants to use the BigSemantics Web Service to extract semantic information:

```javascript
var bs = new BSService();
bs.onReady(function(err, bs) {
  if (err) {
    console.warn("Cannot initialize BigSemantics: %O", err);
    return;
  }

  var url = "http://www.amazon.com/gp/product/B00I8BIBCW/";
  var options = {};
  bs.loadMetadata(url, options, function(err, result) {
    if (err) {
      console.warn("Failed to load metadata: %O", err);
      return;
    }

    var metadata = result.metadata;
    var mmd = result.mmd;
    console.log("Metadata received: %O", metadata);
    console.log("Accompanying meta-metadata: %O", mmd);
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

Loads semantics information (or ''metadata'') from document indicated by <code>location</code>, and calls <code>callback</code> with results. Parameters:
* <code>location</code>: The URL of the target document.
* <code>options</code>: An object containing additional options. Currently supported options:
    * <code>mmd</code>: An prepared meta-metadata object which will be used for extraction. This skips the normal meta-metadata lookup process.
    * <code>mmdName</code>: A meta-metadata name. The meta-metadata object with this name will be looked up in the repository, and used for extraction. This skips the normal meta-metadata lookup process.
* <code>callback</code>: Callback function to receive results. Parameters:
    * <code>err</code>: Error object. <code>null</code> if no errors happened.
    * <code>result</code>: An object containing **both metadata and corresponding meta-metadata**, in two fields <code>metadata</code> and <code>mmd</code> respectively. <code>null</code> if errors happened.

#### loadMmd(name, options, callback)

Loads meta-metadata with specified <code>name</code> from repository, and calls <code>callback</code> with result. Parameters:
* <code>name</code>: The name of the meta-metadata type.
* <code>options</code>: An object containing additional options. No specific options supported right now.
* <code>callback</code>: Callback function to receive results. Parameters:
    * <code>err</code>: Error object. <code>null</code> if no errors happened.
    * <code>mmd</code>: The result meta-metadata. <code>null</code> if errors happened.

#### selectMmd(location, options, callback)

Looks up meta-metadata for specified <code>location</code> using the selector mechanism, and calls <code>callback</code> with result. Note that if there isn't a meta-metadata specifically authored for the target document, a generic meta-metadata (usually <code>rich_document</code>) will be used. Parameters:
* <code>location</code>: The URL of the target document.
* <code>options</code>: An object containing additional options. No specific options supported right now.
* <code>callback</code>: Callback function to receive results. Parameters:
    * <code>err</code>: Error object. <code>null</code> if no errors happened.
    * <code>mmd</code>: The result meta-metadata. <code>null</code> if errors happened.

#### canonicalizeLocation(location, options, callback)

Reports the ''canonical'' form of the specified <code>location</code> using the location filter mechanism, through <code>callback</code>. The canonical form aims to provide a unique identifier for a document by removing session tracking parameters, anchors, and other parts from the original URL.

Note: by default, this method does not actually connect to the target document, thus does not handle redirections. The result is supposed to be an initial guess, usually used for hinting the type of many outlinks.

Parameters:
* <code>location</code>: The URL to be canonicalized
* <code>options</code>: An object containing additional options. No specific options supported right now.
* <code>callback</code>: Callback function to receive results. Parameters:
    * <code>err</code>: Error object. <code>null</code> if no errors happened.
    * <code>canonicalLocation</code>: The result canonical location. <code>null</code> if errors happened.





