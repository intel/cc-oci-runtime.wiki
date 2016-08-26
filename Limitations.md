.. contents::
.. sectnum::

This is still early code and the OCI standard has not yet reached version `1.0.0`, hence there are a few feature gaps.

The page documents those gaps, all of which are being worked on.

# Networking

Basic Networking within the Clear Container is available:

## Run a Clear Container using the default docker bridge network:

```
  $ sudo docker run -it --net=bridge $image
```

Or simply:

```
  $ sudo docker run -it $image
```

## Run a Clear Container with networking disabled (only localhost is available):

```
  $ sudo docker run -it --net=none $image
```

See:

- https://github.com/01org/cc-oci-runtime/issues/38
- https://github.com/01org/cc-oci-runtime/issues/81
- https://github.com/01org/cc-oci-runtime/issues/82

# `exec`

The ``exec`` command implemented by [runc](/opencontainers/runc) that allows a new process to run inside a container
is not fully implemented.

Note that `exec` is no longer part of the OCI standard.

- See https://github.com/01org/cc-oci-runtime/issues/18

# Running a workload as a non-`root` user/group

The runtime currently ignores the request to run the workload as a non-root user and/or group, defaulting to running as the `root` user (inside the Clear Container).

- See https://github.com/01org/cc-oci-runtime/issues/20

# Annotations

OCI Annotations are not currently exposed inside the Clear Container.

- See https://github.com/01org/cc-oci-runtime/issues/21

# No checkpoint and restore commands

Although the runtime provides stub implementations of these commands, this is currently purely to satisfy Docker - the commands do *NOT* save/restore the state of the Clear Container.

- See https://github.com/01org/cc-oci-runtime/issues/22
