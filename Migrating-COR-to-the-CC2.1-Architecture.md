#Migrating COR to the CC2.1 Architecture

## Overview

This document describes a plan for how to move the [cc-oci-runtime](https://github.com/01org/cc-oci-runtime) code from the CC 2.0 architecture to the CC 2.1 architecture.

## Github issues covered

This document covers the following github issues:

* [https://github.com/01org/cc-oci-runtime/issues/271](https://github.com/01org/cc-oci-runtime/issues/271)

	This is a high-level tracking issue that includes the issues below.

	* [https://github.com/01org/cc-oci-runtime/issues/299](https://github.com/01org/cc-oci-runtime/issues/299)

	* [https://github.com/01org/cc-oci-runtime/issues/300](https://github.com/01org/cc-oci-runtime/issues/300)

	* [https://github.com/01org/cc-oci-runtime/issues/301](https://github.com/01org/cc-oci-runtime/issues/301)

	* [https://github.com/01org/cc-oci-runtime/issues/302](https://github.com/01org/cc-oci-runtime/issues/302)

	* [https://github.com/01org/cc-oci-runtime/issues/303](https://github.com/01org/cc-oci-runtime/issues/303)

	* [https://github.com/01org/cc-oci-runtime/issues/18](https://github.com/01org/cc-oci-runtime/issues/18)

All these issues are related and most/all will need to be landed in the `wip/hyperstart` branch on github together to avoid breaking running under docker.

**What need to ensure we can test with / run "stand-alone" before landing.**

## Summary of Architectural Elements

### CC 2.0

* qemu-lite

* cc-oci-runtime

### CC 2.1

* qemu-lite

* cc-oci-runtime

* cc-proxy

* cc-shim

* hyperstart

## Implementing OCI commands 

### "create"

* Parent should create a pipe to handle parent/child hypervisor argument passing.

	Note that this isn’t essential and may incur a performance overhead, but would simplify the code (a good thing! :)

	The current branch essentially forks to create child-A, then forks cc-shim from child-A, then child-A exec’s the hypervisor. This is incorrect - the hypervisor needs to be forked first (see below).

	Further, it would be cleaner for the main thread to fork the hypervisor as child-A and fork  cc-shim as child-B from the main thread, not from child-A.

* Parent expands `hypervisor.args`

	This currently happens in the child (which calls `cc_oci_vm_args_get()` and  `cc_oci_vm_args_get(`)).

	(See commit [3ea8d9c7e874c79cf34fce39b18779c5bdacf942](https://github.com/01org/cc-oci-runtime/commit/3ea8d9c7e874c79cf34fce39b18779c5bdacf942) for how the network config used to be passed from the parent to the child via a pipe).

* Parent forks and spawn hypervisor (without ptrace) - **DONE** (@jodh-intel).

	Note: *without* `systemd.unit=container.target` so it boots normally.

* Parent forks and connects to `cc-proxy` with `"hello"` and wait until ready- **DONE** (@jodh-intel).

    * ~~This has to happen in the child, since only the child has the fully-expanded hypervisor options, and @AGENT_CTL_SOCKET@ and @AGENT_TTY_SOCKET@ need to be passed to the proxy.~~

    * The proxy connection must happen after the hypervisor has been launched.

The proxy gets passed the hyperstart ctl and I/O socket paths, but checks if those paths are valid. If the hypervisor hasn’t already been spawned, the paths won’t be valid since the hypervisor creates them.

* Spawn `"cc-shim $container_id $proxy_socket_path"` (**@amshinde says this API will change**)

    * Pass hyperstart-allocated I/O fds to cc-shim via its CLI? **TODO**

    * if `"process.consoleSize"` is set, call the following in the `cc-shim` process before the exec call to set the initial window size **TODO:** `**ioctl (STDIN_FILENO, TIOCSWINSZ, &ws);`

    * Exec `cc-shim`.
    
    	Note that `cc-shim` has to be spawned from the COR child process (just before the hypervisor gets exec’d) since only the child has full knowledge to be able to write the state file (and the state file needs to include the workload_pid (`cc-shim`). If the logic becomes to tortuous, we might need to re-introduce state passing between the parent and child (which was dropped when Manohar simplified the network handling).

* Configure the network interfaces. Send "hyper" payload to cc-proxy with SETUPINTERFACE hyperstart command for each network interface.

* Create state file

    * Write hypervisor pid to state file (as `"vm.pid"`) - **DONE** (@jodh-intel).

    * Write cc-shim pid to state file (as `"pid"`) - **DONE** (@jodh-intel).

    * Write "proxy.ctlSerial" and "proxy.ioSerial" to state file (as `"vm.proxy.ctlSerial"` and `"vm.proxy.ioSerial"`) - **DONE** (@jodh-intel).

### "start"

* Read state file.

* Connect to proxy.

* Create hyper POD JSON

    * Convert `"config.json"`'s "process" object into a hyper "process" object and squirt to hyperstart via `"vm.proxy.ctlSerial"` socket (**[@jcvenega has code to handle the hyperstart "process" JSON](https://github.com/01org/cc-oci-runtime/pull/317)). 

* call `STARTPOD` passing hyper POD JSON to run the workload.

Note that `cc-shim` will handle returning the exit code of the workload started by `STARTPOD` (which will be running inside the VM) by talking to hyperstart and exiting itself with the value the workload exited with.

### "Exec"

* Read state file ( **done** ) 

* Process exec command ( **done**)

* If created or running command state execute it exec command

* Connect to proxy	

* Spawn shim 

* Request a exec workload execution to hyperstart  

**NOTE:** the behaviour of `runc` (not `runv` :) Recall that `"exec"` is not part of the OCI spec, so we need to emulate `runc` behaviour ;-(

* it allows "exec" to run before “create”/”start” has been called* 

	
	* runc create + runc exec cmd

* When exec command is executed in attach mode and container state is paused it blocks until the containers is running again

**TODO**: After a workload execution is done, what will manage the io ?

## Questions

* Should we use `STARTPOD` in `"start"`, or should we look at a new `CREATEPOD` (to be called in `“create”`, followed by `EXECMD` in `“start”`?

    * Runc allows to exec a command even when a container is just created but initial workload is not running "running state", this mean that we need a POD created. 
    * The latter would require buy-in from Hyper, but would allow us to implement `“start”` and `“exec”` in the same way.

## TODO

* Networking
([https://github.com/01org/cc-oci-runtime/issues/301](https://github.com/01org/cc-oci-runtime/issues/301))

* Add details for how standard streams (stdin/stdout/stderr) are going to be setup for `cc-shim`.


# Branches

* [https://github.com/jodh-intel/cc-oci-runtime/tree/wip/hyperstart-launch-cc-shim-and-talk-to-hyperstart](https://github.com/jodh-intel/cc-oci-runtime/tree/wip/hyperstart-launch-cc-shim-and-talk-to-hyperstart)

# References

WIP