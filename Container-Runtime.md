# Container Runtime

Runtime refers to the lifecycle phase of a program or the usage of a specific language to execute a program. A container runtime functions similarly to the latter- it's software that runs and manages the components required to run the containers. These tools make it easier to securely execute and efficiently deploy containers and a key component of container management. As containers themselves have evolved and changed, so have their runtimes.

## Types of Container Runtime
There are two main types of categories:
- Open Container Initiative (OCI) Runtimes
- Container Runtime Interface (CRI)

### Open Container Initiative (OCI) Runtimes
The Open Container Initiative is an open governance structure for the express purpose of creating open industry standards around container formats and runtimes. At a high level, an OCI implementation would download an OCI Image then unpack that image into an OCI Runtime filesystem bundle. The mission of the Open Container Initiative (OCI) is to promote a set of common, minimal, open standards and specifications around container technology.

### Container Runtime Interface (CRI)
The Container Runtime Interface (CRI) is a plugin interface that enables kubelet to use a wide variety of container runtimes, without the need to recompile. CRI consists of protocol buffers and gRPC API, and libraries, with additional specifications and tools under active development. CRI connects the kubelet to other runtimes. The kubelet is the main agent that runs on each worker node and ensures that containers are running in a pod. When it comes alive, the kubelet uses CRI to work with whatever runtime is present on that specific node.