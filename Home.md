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

Calls <code>callback</code> when the implementation is ready for use.

Parameters of <code>callback</code>:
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
    * <code>result</code>: An object containing **both metadata and corresponding meta-metadata**, in two fields <code>metadata</code> and <code>mmd</code> respectively.

#### loadMmd(name, options, callback)

#### selectMmd(location, options, callback)

#### canonicalizeLocation(location, options, callback)




