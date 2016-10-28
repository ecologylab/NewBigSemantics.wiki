The BigSemantics, TweetBubble, and LiveMÂCHÉ teams agreed on:

1. Adding an inheritable ```renderer``` field on meta-metadata, so that the application can pick specific renderer at runtime.

2. The renderer is responsible for rendering not only individual metadata instances, but also relationships among instances (such as the initial instance and expanded instances). In other words, the render controls the whole metadata rendering space.

3. Each renderer implementation must have a ```render()``` method, which takes the following arguments:

    - ```data``` (required)
        - ```metadata``` (required): the (wrapped) metadata instance
        - ```mmd``` (required): the corresponding meta-metadata
        - ```origin``` (optional): a string indicating the origin of the metadata
    - ```options``` (optional): for future extensibility
    - ```expandCallback``` (optional): See below on expansion callback

    The ```renderer()``` method returns a container Element (e.g. a ```<div>```) that contains the metadata rendering.

    **On the expansion callback**:

    ```expandCallback``` is a callback function that will be called when the user expands a linked metadata. If not provided, expansion will be disabled. It takes the following arguments:
        - ```linkedLocation``` (required)
        - ```options``` (optional): for future extensibility

    ```expandCallback``` should return a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) of the expanded metadata instance, along with meta-metadata and origin (if needed by further rendering). The application is responsible for requesting for the expanded metadata instance and returning this Promise. The renderer will use this Promise to update the rendering, once it is resolved.

    (If you are not familiar with Promise, just think of as a value in the future, and you get the value by calling its ```then()``` method which takes a callback to receive the value. I would like to use Promise because it makes error handling and reporting so much easier, and unlike async / await, it requires only minor changes to existing code)



4. At this moment different teams will work on their own Renderer implementation, e.g. TobbyCat, TweetBubble, and Mink. Yet each team should conform to the same interface. In practice, for each rendering, one renderer will be picked according to what's specified in the meta-metadata.



## In TypeScript

The ```Renderer``` interface in TypeScript (this is just to help understand, not meaning that you have to use TypeScript):

```typescript
interface Renderer {
    render(data: MetadataRecord,
           options?: any,  // question mark means optional
           expandCallback?: ExpandCallback): void;
}

interface MetadataRecord {
    metadata: TypedMetadata;
    mmd: MetaMetadata;
    origin?: string;
}

interface ExpandCallback {
    (linkedLocation: string, options?: any): Promise<MetadataRecord>;
}
```



## Integrating with the New BigSemantics API

Also, I'm considering providing a convenient method on the new BigSemantics API to load and render a metadata. This new method has to be async, because loading metadata can be async. An example:

```javascript
// creating and initializing bigsemantics instance
var bigsemantics = new BSWebApp();

var bsoptions = {
    serviceBase: 'https://api.ecologylab.net/BigSemanticsService',
};
var bscomponents = {
    renderers: { // renderer name => renderer instance
        base: new BaseRenderer(),
        twitter: new TwitterRenderer(),
        mink: new MinkRenderer(),
    },
    // you can also specify cache, downloaders, extractors, etc
};
bigsemantics.initialize(bsoptions, bscomponents);
```

```javascript
// render metadata without expansion support:
bigsemantics
    .loadAndRenderMetadata(location) // no expand callback provided
    .then(function(renderingContainer) {
        renderingSpace.appendChild(renderingContainer);
    });

// render metadata with expansion support:
var expandCallback = function(expandLocation) {
    return bigsemantics
               .loadMetadata(expandLocation, { includeMmdInResult: true })
               .then(function(result) {
                   cacheExtractionResult(result); // if you want to do your own caching
                   return result;                 // loadMetadata() returns an object that can contain metadata and mmd
               }); // return value is a Promise of result
}
bigsemantics
    .loadAndRenderMetadata(location, null, expandCallback) // load and render; null is for options
    .then(function(renderingContainer) {                   // when rendering is done
        renderingSpace.appendChild(renderingContainer);
    });
```