ONNX quantization
Requirements:
1.	Interoperability MUST be ensured.
ONLY widely accepted quantization schema can be standardized in ONNX. In this design, 8 bits linear (scale/zero_point) quantization will be standardized.
2.	Customized quantization schema should be allowed.
ONNX should be able to represent customized quantization schemas (the schema hasn’t been standardized in ONNX yet) with a subgraph consisting of primitive operators.
3.	All ONNX operators must define a mathematical function of the following form: 
outputs = OP(inputs, attrs)
It means the data needed for mathematical calculation defined by an op must be either an input or an attribute.
4.	Enable both static and dynamic quantization.
Quantization parameters used in defining an op will be defined as inputs/outputs. Static quantization will be a special case of dynamic one, where the quantization parameter inputs are from either initializers or constant nodes.
NOTE: as a best practice, weights in an inference model should be statically quantized.
5.	Support model verification for static quantization models. The verification includes,
a.	Same tensor should have same real-value representation.
If they use same static quantization parameters, then this can be ensured.
b.	Any other kind of quantization parameters’ value check before sending a model to a hardware vendor.

Goals of this design:
1.	Add a small set of operators to standardize 8 bits linear (scale/zero_point) quantization.
2.	Add a small set of operators to further enable ONNX to represent other quantization schemas. 
3.	Add quantization information as model level annotation for easy model verification.

Solution:
1.	Standardize 8 bits linear (scale/zero_point) quantization
a.	Tensor element type: int8/uint8.
b.	Math:
Y_float32 = Scale_float32 * (Y_int8 – ZeroPoint_int8)
NOTE: the ‘Scale_float32’ multiplier may use approximation and not need to be bit exact. For example, it may use an integer multiplier plus a shift. The numeric compliance of the approximation will be defined/covered by test data (with acceptable error) for each quantized operator. ONNX compliance group may offer more thoughts here please.
c.	OPs
This series of ops’ definitions include the quantization math since each op covers the re-quantization for the output to make the output/input with same type (int8 or uint8).
•	QuantizeLinear
QuantizeLinear
The linear quantization operator. It consumes a high precision tensor, a scale, a zero point and computes the low precision / quantized tensor. The quantization formula is y = saturate ((x / y_scale) + y_zero_point). For saturation, it saturates to [0, 255] if it’s uint8, or [-128, 127] if it’s int8. For (x / y_scale), it’s rounding to the nearest integer value (in floating-point format) and rounding half to even. Refer to here for details. Scale and zero point must have same shape. They must be either scalar (per tensor) or 1-D tensor (per 'axis'). ‘y_zero_point’ and ‘y’ must have same type.
Version
This version of the operator has been available since version 10 of the default ONNX operator set.
Inputs (3)
X: T1
N-D high precision Input tensor to be quantized.
y_scale: tensor(float)
          Scale for input ‘x’. It’s a scalar, which means a per-tensor/layer quantization.
y_zero_point: T
          Zero point for output ‘y’. It’s a scalar, which means a per-tensor/layer quantization.
Outputs
Y: T2
N-D quantized output tensor. It has the same shape as input ‘x’.
Type Constraints
T1: tensor(float), tensor(int32)
Constrain “x” to be float or int32 tensor.

T2: tensor(int8), tensor(uint8)
Constrain ‘y_zero_point’ and ‘y’ to 8-bit integer tensors.


•	DequantizeLinear
DequantizeLinear
The linear dequantization operator. It consumes a quantized tensor, a scale, a zero point and computes the full precision tensor.
The dequantization formula is y = (x - x_zero_point) * x_scale.
 ‘x_scale’ and ‘x_zero_point’ must have same shape. They must be either scalar (per tensor) or 1-D tensor (per 'axis'). ‘x_zero_point’ and x must have same type. ‘x’ and ‘y’ must have same shape. In the case of dequantizing int32, there’s no zero point (zero point is supposed to be 0).
Version
This version of the operator has been available since version 10 of the default ONNX operator set.
Inputs (3)
X: T
N-D quantized Input tensor to be de-quantized.
x_scale: tensor(float)
          Scale for input ‘x’. It’s a scalar, which means a per-tensor/layer quantization.
zero_point: T (optional)
          Zero point for input ‘x’. It’s a scalar, which means a per-tensor/layer quantization. When it’s not provided, it means zero point is 0, in the case of dequantizing a int32 tensor.
Outputs
Y: tensor(float)
N-D full precision output tensor. It has same shape as input ‘x’.
Type Constraints
T: tensor(int8), tensor(uint8), tensor(int32)
            Constrain ‘x_zero_point’ and ‘x’ to 8-bit/32-bit integer tensors.	



•	QLinearMatMul
QLinearMatMul
Matrix product that behaves like numpy.matmul: https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.matmul.html.
It consumes two quantized input tensors, their scales and zero points, and output's scale and zero point, and computes the quantized output. The quantization formula is y = saturate((x / y_scale) + y_zero_point). For (x / y_scale), it’s rounding to nearest ties to even. Refer to here for details. Scale and zero point must have same shape. They must be either scalar (per tensor) or 1-D tensor (per row for ‘a’ and per column for ‘b’). If scale and zero point are 1-D tensor, the number of elements of scale and zero point tensor of input 'a' and output 'y' should be equal to the number of rows of input 'a', and the number of elements of scale and zero point tensor of input 'b' should be equal to the number of columns of input 'b'. Production must never overflow, and accumulation may overflow if and only if in 32 bits.
Version
This version of the operator has been available since version 10 of the default ONNX operator set.
Inputs (8)
a: T1
          N-dimensional quantized matrix a.
a_scale: tensor(float)
          scale of quantized input a
a_zero_point: T1
          zero point of quantized input a
b: T2
          N-dimensional quantized matrix b
b_scale: tensor(float)
          scale of quantized input b
b_zero_point: T2
          zero point of quantized input b
y_scale: tensor(float)
          scale of quantized output y
y_zero_point: T3
          zero point of quantized output y
Outputs
y: T3
Quantized matrix multiply results from a * b
Type Constraints
T1: tensor(int8), tensor(uint8)
Constrain input a and its zero-point data type to 8-bit integer tensor.
T2: tensor(int8), tensor(uint8)
Constrain input b and its zero-point data type to 8-bit integer tensor.
T3: tensor(int8), tensor(uint8)
            Constrain output y and its zero-point data type to 8-bit integer tensor.	




•	QLinearConv
QLinearConv
The convolution operator consumes a quantized input tensor, its scale and zero point, a quantized filter, its scale and zero point, and output’s scale and zero point, and computes the quantized output. Each scale and zero-point pair must have same shape. It means they must be either scalars (per tensor) or 1-D tensors (per output channel). Each input or output and its related zero point must have same type.
Version
This version of the operator has been available since version 10 of the default ONNX operator set.
Attributes
dilations: list of ints
dilation value along each axis of the filter. If not present, the dilation defaults to 1 along each axis.
group: int
number of groups input channels and output channels are divided into, default is 1.
kernel_shape : list of ints
The shape of the convolution kernel. If not present, should be inferred from input W.
pads: list of ints
Padding for the beginning and ending along each axis, it can take any value greater than or equal to 0. The value represents the number of pixels added to the beginning and end part of the corresponding axis. `pads` format should be as follow [x1_begin, x2_begin...x1_end, x2_end,...], where xi_begin the number of pixels added at the beginning of axis `i` and xi_end, the number of pixels added at the end of axis `i`. This attribute cannot be used simultaneously with auto_pad attribute. If not present, the padding defaults to 0 along start and end of each axis.
strides: list of ints
Stride along each axis. If not present, the stride defaults to 1 along each axis.
Inputs (8 - 9)
x: T1
Input data tensor from previous layer; has size (N x C x H x W), where N is the batch size, C is the number of channels, and H and W are the height and width. Note that this is for the 2D image. Otherwise the size is (N x C x D1 x D2 ... x Dn). Optionally, if dimension denotation is in effect, the operation expects input data tensor to arrive with the dimension denotation of [DATA_BATCH, DATA_CHANNEL, DATA_FEATURE, DATA_FEATURE ...].
x_scale: tensor(float)
          Scale tensor for input ‘x’. It’s a scalar, which means a per-tensor/layer quantization.
x_zero_point: T1
          Zero-point tensor for input ‘x’. It’s a scalar, which means a per-tensor/layer quantization.
w: T2
The weight tensor that will be used in the convolutions; has size (M x C x kH x kW), where C is the number of channels, and kH and kW are the height and width of the kernel, and M is the number of feature maps. For more than 2 dimensions, the kernel shape will be (M x C x k1 x k2 x ... x kn), where (k1 x k2 x ... kn) is the dimension of the kernel. Optionally, if dimension denotation is in effect, the operation expects the weight tensor to arrive with the dimension denotation of [FILTER_IN_CHANNEL, FILTER_OUT_CHANNEL, FILTER_SPATIAL, FILTER_SPATIAL ...].
w_scale: tensor(float)
          Scale tensor for input ‘w’. It could be a scalar or a 1-D tensor, which means a per-tensor/layer or per output channel quantization. If it’s a 1-D tensor, its number of elements should be equal to the number of output channels (M).
w_zero_point: T2
          Zero-point tensor for input ‘w’. It could be a scalar or a 1-D tensor, which means a per-tensor/layer or per output channel quantization. If it’s a 1-D tensor, its number of elements should be equal to the number of output channels (M).
y_scale: tensor(float)
          Scale tensor for output ‘y’. It’s a scalar, which means a per-tensor/layer quantization.
y_zero_point: T3
          Zero-point tensor for output ‘y’. It’s a scalar, which means a per-tensor/layer quantization.
B (optional): T4
Optional 1-D bias to be added to the convolution, has size of M.
Outputs
y: T3
Output data tensor that contains the result of the convolution. The output dimensions are functions of the kernel size, stride size, and pad lengths.
Type Constraints
T1: tensor(int8), tensor(uint8)
            Constrain activation and its zero point to be 8-bit integer tensors.
T2: tensor(int8), tensor(uint8)
Constrain filter and its zero point to be 8-bit integer tensors.
T3: tensor(int8), tensor(uint8)
Constrain output and its zero point to be 8-bit integer tensors.
T4: tensor(int32), tensor(uint32)
Constrain bias type to 32-bit integer tensor.


i.	QLinearConvTranspose
QLinearConvTranspose
The convolution transpose operator consumes a quantized input tensor, its scale and zero point, a filter, its scale and zero-point, output’s scale and zero point, and computes the quantized output. Each scale and zero-point pair must have same shape. It means they must be either scalars (per tensor) or 1-D tensors (per channel).
If the pads parameter is provided the shape of the output is calculated via the following equation:
output_shape[i] = stride[i] * (input_size[i] - 1) + output_padding[i] + kernel_shape[i] - pads[start_i] - pads[end_i]
output_shape can also be explicitly specified in which case pads values are auto generated using these equations:
total_padding[i] = stride[i] * (input_size[i] - 1) + output_padding[i] + kernel_shape[i] - output_shape[i]
If (auto_pads != SAME_UPPER): pads[start_i] = total_padding[i]/2; pads[end_i] = total_padding[i] - (total_padding[i]/2)
Else: pads[start_i] = total_padding[i] - (total_padding[i]/2); pads[end_i] = (total_padding[i]/2).
Version
This version of the operator has been available since version 10 of the default ONNX operator set.
Attributes
dilations: list of ints
dilation value along each axis of the filter.
group: int (default is 1)
number of groups input channels and output channels are divided into.
kernel_shape : list of ints
The shape of the convolution kernel. If not present, should be inferred from input W.
output_padding : list of ints
The zero-padding added to one side of the output. This is also called adjs/adjustment in some frameworks.
output_shape : list of ints
The shape of the output can be explicitly set which will cause pads values to be auto generated. If output_shape is specified pads values are ignored. See doc for details for equations to generate pads
pads: list of ints
Padding for the beginning and ending along each axis, it can take any value greater than or equal to 0. The value represents the number of pixels added to the beginning and end part of the corresponding axis. `pads` format should be as follow [x1_begin, x2_begin...x1_end, x2_end,...], where xi_begin the number of pixels added at the beginning of axis `i` and xi_end, the number of pixels added at the end of axis `i`. This attribute cannot be used simultaneously with auto_pad attribute. If not present, the padding defaults to 0 along start and end of each axis.
strides: list of ints
Stride along each axis.
Inputs (2 - 3)
X: T1
Quantized input tensor from previous layer; has size (N x C x H x W), where N is the batch size, C is the number of channels, and H and W are the height and width. Note that this is for the 2D image. Otherwise the size is (N x C x D1 x D2 ... x Dn)
x_scale: tensor(float)
          Scale tensor for input ‘x’. It’s a scalar, which means a per-tensor/layer quantization.
zero_point_x: T1
          Zero-point tensor for input ‘x’. It’s a scalar, which means a per-tensor/layer quantization.
W: T2
The quantized weight tensor that will be used in the transposed convolutions; has size (C x M/group x kH x kW), where C is the number of channels, and kH and kW are the height and width of the kernel, and M is the number of feature maps. For more than 2 dimensions, the weight shape will be (C x M/group x k1 x k2 x ... x kn), where (k1 x k2 x ... x kn) is the dimension of the kernel. The number of channels in the output should be equal to W.shape[1] * group (assuming zero based indices of the shape array)
w_scale: tensor(float)
          Scale tensor for input ‘w’. It could be a scalar or a 1-D tensor, which means a per-tensor/layer or per input channel quantization. If it’s a 1-D tensor, its number of elements should be equal to the number of channels of input ‘x’ (C).
w_zero_point: T2
          Zero-point tensor for input ‘w’. It could be a scalar or a 1-D tensor, which means a per-tensor/layer or per input channel quantization. If it’s a 1-D tensor, its number of elements should be equal to the number of channels of input ‘x’ (C).
y_scale: tensor(float)
          Scale tensor for output ‘y’. It’s a scalar, which means a per-tensor/layer quantization.
y_zero_point: T3
          Zero-point tensor for output ‘y’. It’s a scalar, which means a per-tensor/layer quantization.
B (optional): T4
Optional 1-D bias to be added to the transposed convolution,
has size of C.
Outputs
Y: T3
Quantized output tensor that contains the result of the transposed convolution. The output dimensions are functions of the kernel size, stride size, pad lengths and group count. The number of channels in the output should be equal to W.shape[1] * group (assuming zero based indices of the shape array)
Type Constraints
T1: tensor(int8), tensor(uint8)
Constrain input and its zero point to 8-bit integer tensors.
T2: tensor(int8), tensor(uint8)
Constrain filter and its zero point to 8-bit integer tensors.
T3: tensor(int8), tensor(uint8)
Constrain output and its zero point to 8-bit integer tensors.
T4: tensor(int32), tensor(uint32)
Constrain bias type to 32-bit integer tensor.

 
2.	Enable ONNX flexibility of representing other quantization schemas
a.	Tensor element type: int8 | uint8
b.	OPs
This series of ops do not contain any quantization math. They’re more primitive ops for composing customized quantization models. It means (re)quantization math is represented as a sub-graph consisting of these primitive ops.
•	ConvInteger
ConvInteger
The integer convolution operator consumes an input tensor, its zero-point, a filter, and its zero-point, and computes the output. The production MUST never overflow. The accumulation may overflow if and only if in 32 bits.
Version
This version of the operator has been available since version 10 of the default ONNX operator set.
Attributes
dilations: list of ints
dilation value along each axis of the filter. If not present, the dilation defaults to 1 along each axis.
group: int
number of groups input channels and output channels are divided into, default is 1.
kernel_shape: list of ints
The shape of the convolution kernel. If not present, should be inferred from input W.
pads: list of ints
Padding for the beginning and ending along each axis, it can take any value greater than or equal to 0. The value represents the number of pixels added to the beginning and end part of the corresponding axis. `pads` format should be as follow [x1_begin, x2_begin...x1_end, x2_end,...], where xi_begin the number of pixels added at the beginning of axis `i` and xi_end, the number of pixels added at the end of axis `i`. This attribute cannot be used simultaneously with auto_pad attribute. If not present, the padding defaults to 0 along start and end of each axis.
strides: list of ints
Stride along each axis. If not present, the stride defaults to 1 along each axis.
Inputs (2 - 3)
x: T1
Input data tensor from previous layer; has size (N x C x H x W), where N is the batch size, C is the number of channels, and H and W are the height and width. Note that this is for the 2D image. Otherwise the size is (N x C x D1 x D2 ... x Dn)
w: T2
The weight tensor that will be used in the convolutions; has size (M x C x kH x kW), where C is the number of channels, and kH and kW are the height and width of the kernel, and M is the number of feature maps. For more than 2 dimensions, the kernel shape will be (M x C x k1 x k2 x ... x kn), where is the dimension of the kernel
x_zero_point (optional): T1
Zero-point tensor for input ‘x’. It’s optional and default value is 0. It’s a scalar, which means a per-tensor/layer quantization.
w_zero_point (optional): T2
          Zero-point tensor for input ‘w’. It’s optional and default value is 0.  It could be a scalar or a 1-D tensor, which means a per-tensor/layer or per output channel quantization. If it’s a 1-D tensor, its number of elements should be equal to the number of output channels (M).
Outputs
Y: T3
          Output data tensor that contains the result of the convolution. The output dimensions are functions of the kernel size, stride size, and pad lengths.
Type Constraints
T1: tensor(int8), tensor(uint8)
Constrain input ‘x’ and its zero-point data types as 8-bit integer tensors.
T1: tensor(int8), tensor(uint8)
Constrain input ‘w’ and its zero-point data types as 8-bit integer tensors.
T2: tensor(int32)
Constrain output Y data types as 32-bit integer tensors.


•	MatMulInteger
MatMulInteger
Matrix product that behaves like numpy.matmul: https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.matmul.html. The production MUST never overflow. The accumulation may overflow if and only if in 32 bits.
Version
This version of the operator has been available since version 10 of the default ONNX operator set.
Inputs
a: T1
N-dimensional matrix A
b: T2
N-dimensional matrix B
a_zero_point (optional): T1
          Zero-point tensor for input ‘a’. It’s optional and its default value is 0. It could be a scalar or a 1-D tensor, which means a per-tensor or per-row quantization. If it’s a 1-D tensor, its number of elements should be equal to the number of rows of input ‘a’.
b_zero_point (optional): T2
          Zero-point tensor for input ‘B’. It’s optional and its default value is 0. It could be a scalar or a 1-D tensor, which means a per-tensor or per-column quantization. If it’s a 1-D tensor, its number of elements should be equal to the number of channels of input ‘B’.
Outputs
y: T3
Matrix multiply results from A * B
Type Constraints
T1: tensor(int8), tensor(uint8)
Constrain input A data type to 8-bit integer tensors.
T2: tensor(int8), tensor(uint8)
Constrain input B data type to 8-bit integer tensors.
T3: tensor(int32)
Constrain output Y data type to 32-bit integer tensors.

•	Other ops to be added driven by model requirements。

3.	Add quantization information in model
message GraphProto {
  repeated NodeProto node = 1;
  optional string name = 2;
  repeated TensorProto initializer = 5;
  optional string doc_string = 10;
  repeated ValueInfoProto input = 11;
  repeated ValueInfoProto output = 12;
  repeated ValueInfoProto value_info = 13;
  // This field carries information to indicate the mapping among a tensor and its  
  // quantization parameter tensors. For example:
  // A tensor “a” and its quantization parameter tensor are “scale_a” and 
  // “zero_point_a” (in linear case).
  repeated QuantInfo quantization_annotation = 14;
 }

message QuantInfo {
                optional string tensor_name = 1;
                // The keys used in the mapping below will be pre-defined in ONNX spec.
                // For example, for linear case, “SCALE”, “ZERO_POINT” will be pre-defined as           
                // quantization parameter keys.
                repeated StringStringEntryProto quant_parameter_tensor_names = 2;
}


Reference: ONNX proto as https://github.com/onnx/onnx/blob/master/onnx/onnx-ml.proto.
