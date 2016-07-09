# BigSemantics Roadmap

This document outlines roadmap for BigSemantics.

## Alpha 1 release

  - Features:
    - [Web service](#TODO) for getting meta-metadata and extracting metadata, on Node.js
    - PhantomJS based metadata extraction + unit test coverage
    - Capability of using a distributed downloader network to improve throughput
  - Documentation:
    - Design doc
    - Code style guide
    - Service API doc
  - Merge current ```dev``` branch into ```master```. Use ```master``` as the main branch for collaborative development. Use branches only for releases and bug fixes for previous releases.

## Alpha 2 release

  - Wrapper development support
  - Improve logging coverage
  - Web service + dashboard interface for viewing logs (by task / worker) and statistics
  - Cache integration
  - Distributed downloader network performance tuning
  - Improvement of documentation

## Alpha 3 release

  - Extractor pipeline integration, including microdata extractor
  - Potential PhantomJS fault tolerance issues
  - Meta-metadata repository hosting and inheritance as a web service
  - Improvement of documentation

## Beta release

TBD

## Future release

  - Migration BigSemantics core to TypeScript
