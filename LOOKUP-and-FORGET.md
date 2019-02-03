Call chains for LOOKUP and FORGET

LOOKUP
------
* fuse/opcode.go: doLookup() [↗src](https://github.com/hanwen/go-fuse/blob/master/fuse/opcode.go#L330)
  * nodefs/fsops.go: Lookup() [↗src](https://github.com/hanwen/go-fuse/blob/master/fuse/nodefs/fsops.go#L97)
    * fsops.go: internalLookup() [↗src](https://github.com/hanwen/go-fuse/blob/master/fuse/nodefs/fsops.go#L77)
    * fsconnector.go: lookupUpdate() [↗src](https://github.com/hanwen/go-fuse/blob/master/fuse/nodefs/fsconnector.go#L117)
      * handle.go: Register() [↗src](https://github.com/hanwen/go-fuse/blob/master/fuse/nodefs/handle.go#L77)

FORGET
------
* fuse/opcode.go: doForget() [↗src]()
  * nodefs/fsops.go: Forget() [↗src]()
    * nodefs/fsconnector.go: forgetUpdate() [↗src]()