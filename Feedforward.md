# Feedforward.

The feedforward class is a multilayer perceptron implementation with training, and currently 1 cost function (MSE).

## `new Feedforward(sizes: number[], inputSize: number, outputSize: number)`

The `sizes` parameter defines the layer sizes for the network. Secondly, the `inputSize` is the size of the tensor that is the input to 
the `run` method. Lastly, `outputSize` specifies how large the output tensor of the `run` method should be.