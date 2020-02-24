lmdb is its own take on doing a db. as wrapper designer for lmdb in zio, we are faced with
- the hard limits forced by the upstream lmdb source code / binaries
- the upstream C api 
- the intermediate java api
- a newer take (the "design") on the api, designed using zio
- the resulting lmdbjava wrapper
- the user experience of using the wrapper