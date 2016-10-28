The BigSemantics, TweetBubble, and LiveMÂCHÉ teams agreed on:

1. Adding an inheritable ```renderer``` field on meta-metadata, so that the application can pick specific renderer at runtime.

2. The renderer is responsible for rendering not only individual metadata instances, but also relationships among instances (such as the initial instance and expanded instances). In other words, the render controls the whole metadata rendering space.

3. Each renderer implementation must have a ```render()``` method, which takes the following arguments:

    - ```metadataRecord``` (required)
        - ```metadata``` (required): the (wrapped) metadata instance
        - ```mmd``` (required): the corresponding meta-metadata
        - ```origin``` (optional): a string indicating the origin of the metadata
    - ```options``` (optional): for future extensibility
    - ```expandCallback``` (optional): a callback function that will be called when the user expands a linked metadata. If not provided, expansion It takes the following arguments:
        - ```linkedLocation``` (required)
        - ```options``` (optional): for future extensibility
        - should return a Promise of the expanded metadata instance. The application is responsible for requesting for the expanded metadata instance and returning this Promise. The renderer will use this Promise to update the rendering, once it is resolved

(If you are not familiar with Promise, just think of as a value in the future, and you get the value by calling its ```then()``` method which takes a callback to receive the value. I would like to use Promise because it makes error handling and reporting so much easier, and unlike async / await, it requires only minor changes to existing code)

The ```Renderer``` interface in TypeScript (this is just to help understand, not meaning that you have to use TypeScript):

```typescript
interface Renderer {
    render(metadataRecord: MetadataRecord,
           options?: any,
           expandCallback?: ExpandCallback): void;
}

interface MetadataRecord {
    metadata: TypedMetadata;
    mmd: MetaMetadata;
    origin?: string;
}

interface ExpandCallback {
    (linkedLocation: string, options?: any): Promise<TypedMetadata>;
}
```
