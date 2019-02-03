Call chains for LOOKUP and FORGET

LOOKUP
------
* fuse/opcode.go: doLookup()
  [↗src](https://github.com/hanwen/go-fuse/blob/3342667fc815e37f119a4faaab23dab0ad120452/fuse/opcode.go#L330)
  * nodefs/fsops.go: Lookup()
    [↗src](https://github.com/hanwen/go-fuse/blob/3342667fc815e37f119a4faaab23dab0ad120452/fuse/nodefs/fsops.go#L97)
    * fsops.go: internalLookup()
      [↗src](https://github.com/hanwen/go-fuse/blob/3342667fc815e37f119a4faaab23dab0ad120452/fuse/nodefs/fsops.go#L77)
    * fsconnector.go: lookupUpdate() [↗src](https://github.com/hanwen/go-fuse/blob/3342667fc815e37f119a4faaab23dab0ad120452/fuse/nodefs/fsconnector.go#L117)
      * handle.go: Register() [↗src](https://github.com/hanwen/go-fuse/blob/3342667fc815e37f119a4faaab23dab0ad120452/fuse/nodefs/handle.go#L77)

FORGET
------
* fuse/opcode.go: doForget()
  [↗src](https://github.com/hanwen/go-fuse/blob/3342667fc815e37f119a4faaab23dab0ad120452/fuse/opcode.go#L291)
  * nodefs/fsops.go: Forget()
    [↗src](https://github.com/hanwen/go-fuse/blob/3342667fc815e37f119a4faaab23dab0ad120452/fuse/nodefs/fsops.go#L123)
    * nodefs/fsconnector.go: forgetUpdate()
      [↗src](https://github.com/hanwen/go-fuse/blob/3342667fc815e37f119a4faaab23dab0ad120452/fuse/nodefs/fsconnector.go#L125)