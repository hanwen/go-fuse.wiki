Call chains for LOOKUP and FORGET

LOOKUP
------
* fuse/opcode.go: doLookup() [↗src](https://github.com/hanwen/go-fuse/blob/master/fuse/opcode.go#L330)
  * nodefs/fsops.go: Lookup() [↗src](https://github.com/hanwen/go-fuse/blob/master/fuse/nodefs/fsops.go#L97)
    * fsops.go: internalLookup()
    * fsconnector.go: Register()

FORGET
------
* fuse/opcode.go: doForget()
  * nodefs/fsops.go: Forget()
    * nodefs/fsconnector.go: forgetUpdate()