# ONNX Backend Interface: API Proposal

## Background

Leading hardware and systems vendors offer highly optimized software to run neural network graphs. These software can deliver order-of-magnitude speedups compared to generic implementations, but their integration with deep learning frameworks and applications is complicated by large variety in vendor-specific interfaces, and subtle incompatibilities with the software stack of high-level applications.

The problem of offline conversion of neural network models between different high-level frameworks and vendor-specific libraries is successfully solved by the ONNX format. In this proposal, we analyze how ONNX ecosystem could be enriched to enable runtime discovery and selection of high-performance graph execution backends, and online conversion of ONNX graph to internal representations of these implementations.

## Ultimate Goal

We should reach consensus on a library API to discover optimized backends and offload ONNX graphs to these high-performance hardware and software implementation. The API should enable wide interoperability between high-level deep learning frameworks, software implementations of optimized graph runtimes, and existing and upcoming neural network acceleration hardware.

## Proposed Interface

We propose a small C-based API, which includes the following functionality:

* Enumerate, query, initialize, and deinitialize high-performance backends
* Query if a backend supports an ONNX graph (which can consist of the only operator)
* Convert an ONNX graph to the internal representation of a backend
* Specify locations and metadata about graph inputs and outputs
* Run an ONNX graph, converted to internal representation
* Release the backend-specific internal representation of a graph

## Conclusion

We proposed to standardize a library API for discovering optimized backends and offloading neural network graphs to high-performance hardware and software implementations. The API would build upon standardized C ABI and serialized ONNX graphs, and is explicitly designed to maximize compatibility with operating systems, deep learning frameworks, programming languages, and neural network acceleration hardware.
