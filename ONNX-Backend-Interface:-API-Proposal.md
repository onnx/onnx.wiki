# ONNX Backend Interface: API Proposal

## Background

Leading hardware and systems vendors offer highly optimized software to run neural network graphs. These software can deliver order-of-magnitude speedups compared to generic implementations, but their integration with deep learning frameworks and applications is complicated by large variety in vendor-specific interfaces, and subtle incompatibilities with the software stack of high-level applications.

So far, ONNX format targets the problem of offline conversion of neural network models between different high-level frameworks and vendor-specific libraries through offline translation. In this proposal, we analyze how ONNX ecosystem could be enriched to enable runtime discovery and selection of high-performance graph execution backends, and online conversion of ONNX graph to internal representations of these implementations.

## Ultimate Goal

We should strive for consensus on a library API to interface with optimized backends and offload parts of ONNX graphs to these high-performance hardware and software implementation. The API should enable wide interoperability between high-level deep learning frameworks, software implementations of optimized graph runtimes, and existing and upcoming neural network acceleration hardware.

Such API can be used for on-the-fly decision making of which optimized backends should be used on particular device. Standardizing the interface can make it easier to integrate new optimized backends in the future. In the future, such API can be also extended to provide performance information back and thus feed performance-guided backend selection.

## Proposed Interface

We propose a small C-based API, which includes the following functionality:

* Provide metadata about, initialize, and deinitialize high-performance backends
* Query if a backend supports an ONNX graph (which can consist of the only operator)
* Convert an ONNX graph to the internal representation of a backend and provide a handle
* Specify memory locations and metadata about graph inputs and outputs
* Run an ONNX graph, converted to internal representation via a handle
* Release the backend-specific internal representation of a graph

## Conclusion

We proposed to standardize a library API for discovering optimized backends and offloading neural network graphs to high-performance hardware and software implementations. The API would build upon standardized C ABI and serialized ONNX graphs, and is explicitly designed to maximize compatibility with operating systems, deep learning frameworks, programming languages, and neural network acceleration hardware.
