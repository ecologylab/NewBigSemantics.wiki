TypeScript type declaration:

```typescript
interface CachedDoc {
  id: string;            // id of this document. used in restful urls
  location: string;      // url of the original web page

  // the following 4 fields should be all null, or none of them is null
  meta_metadata_name?: string;  // the name of the meta-metadata used for extraction
  meta_metadata_hash?: string;  // hash, used to detect stale meta-metadata
  metadata?: Metadata;          // metadata object (wrapped), if extraction was done
  modified?: Date;              // when the metadata object is modified

  // resources associated with this document
  resources?: {
    relation: string;         // a description of how this resource relates to the main document
    location: string;         // url to the resource at its origin
    modified: Date;           // when the resource is modified *at its origin*, e.g. using the Last-Modified header
    accessed: Date;           // when the resource is accessed, including for detecting if it is modified
    cached: Date;             // when the resource is cached
    cached_location: string;  // where to look for the cached resource
  }[];
}
```

An example:

```javascript
var doc = {
  id: "abcdefg000",
  location: "http://dl.acm.org/somearticleid",

  meta_metadata_name: "acm_article",
  meta_metadata_hash: "abcdefghijklmn",
  metadata: {
    acm_article: {
      title: "some title",
      ...
    },
  },
  modified: "2016-09-01T10:10:10.0+05:00",

  resources: [
    {
      relation: "source",
      location: "http://dl.acm.org/somearticleid",
      modified: "2015-01-01T00:00:00.0+05:00",
      accessed: "2015-09-05T00:00:00.0+05:00",
      cached: "2015-09-01T10:10:05.0+05:00",
      cached_location: "http://api.ecologylab.net/bigsemantics/cache/r/1",
    },
    {
      relation: "fulltext",
      location: "http://dl.acm.org/somearticleid/pdf",
      modified: "2015-01-01T00:00:00.0+05:00",
      accessed: "2015-09-05T00:00:00.0+05:00",
      cached: "2015-09-01T10:10:05.0+05:00",
      cached_location: "http://api.ecologylab.net/bigsemantics/cache/r/2",
    },
    ...
  ]
}
```