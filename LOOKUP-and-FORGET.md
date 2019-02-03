Call chains for LOOKUP and FORGET

LOOKUP
------
* fuse/opcode.go: doLookup()
  * nodefs/fsops.go: Lookup()
    * fsops.go: internalLookup()
    * fsconnector.go: Register()

FORGET
------
* fuse/opcode.go: doForget()
  * nodefs/fsops.go: Forget()
    * nodefs/fsconnector.go: forgetUpdate()