Motivation: 
1. To make it easier for hardware vendors to follow ONNX, we want to make it possible to define operators in terms of more primitive operators, reducing the number of kernels which must be directly implemented.  For example, FC should be declared to be a composition MatMul and Add; Convolution with bias should be declared as `Conv(x) + b`.
2.	To provide a mechanism of doing graph optimization, say, kernel fusion (merge a subgraph into one node with generated efficient kernel codes).
This will in turn help HW acceleration, since common-patterns of kernel fusion may be pre-defined as common functions in ONNX and no sub-graph (function) finding needed for kernel fusion anymore. For example, subgraph having "Add", "Sigmoid", "Tanh", "Mul" nodes could be merged into one fusion node with generated cuda kernel containing "+", "sigmoidf", "tanhf", "*".
3.	To do custom OP for experimentation.
Currently, operator with a customized domain is designed for experimentation/customization for partners. With function, OPs should be always strictly controlled by ONNX standard community. This does not introduce much technical differences, but it does split the standard and experimentation with two concepts, which may help to prevent the ONNX from diverging to some extent.
4.	To provide a flexible RNN implementation, by defining a library of RNN cells and allow the user to write a custom one.

GOALS:
1.	Have a fair stabilized core operator set in ONNX.
2.	Have “common functions” defined in ONNX domain as part of ONNX standard. 
Common function basically is a composite operator which consists of some existing ops.
3.	Have “customized function’ as the extension of ONNX “operator” for partners’ experimentation and customization. Remove to allow OPs customized with different domain name.

MAJOR CHANGES:
1.	Adding one field into GraphProto to carry customized functions a graph refers to.
https://github.com/linkerzhang/onnx/blob/kezhan/add_function/onnx/onnx.in.proto#L259
Note that this field is used to incorporate the definitions of user-defined functions into the model. Definitions of ONNX standard functions should not be included in the model.
2.	Adding one field into AttributeProto to represent an AttributeProto reference.
https://github.com/linkerzhang/onnx/blob/kezhan/add_function/onnx/onnx.in.proto#L105
3.	Function related protobuf design.
https://github.com/linkerzhang/onnx/blob/kezhan/add_function/onnx/onnx.in.proto#L500

OPEN QUESTIONS:
1.	Whether ValueInfoProto should be reused for function inputs/outputs or not?
https://github.com/linkerzhang/onnx/blob/kezhan/add_function_to_onnx/onnx/onnx.in.proto#L454 introduced a new message ParameterDeclProto which has same structure as ValueInfoProto. The benefit of having a new message is showing the different usage (it’s a function parameter here).
2.	Is “Function’ a good name? “CompositeOp”?
I personally didn’t change it to CompositeOp right now as it’s also targeting to do custom ops for experimentation. In this case, it may not be a “composite” op but a real primitive op.
