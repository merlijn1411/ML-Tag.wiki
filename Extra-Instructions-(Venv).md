### Extra Packages Installation.
### The extra packages you can install are:
- ``` pip install numpy```
- ``` pip install pandas```
- ``` pip install matplotlib```
- ``` pip install scikit-learn```
- ``` pip install tensorflow```
- ``` pip install torch```
- ``` pip install mlagents```
- ``` pip intstall onnx```

## Numpy
#### NumPy is a composite package for scientific computing in Python. It provides support for large, multi-dimensional arrays and matrices, and functions to perform practical keyboard operations. It is widely used in machine learning and data analysis to process numerical data and perform calculations such as linear algebra, statistics, and many more.


## Pandas
#### Pandas is a library for data analysis and manipulation. It provides data structures such as DataFrames (table-like structures) and Series (lists with labels), making it easy to work with large data sets. Pandas is often used to read tables (for example from CSV files), filter data, group data, and perform statistical analyses.

## Matplotlib
#### Matplotlib is a library for creating static, animated, and interactive visualizations in Python. It is often used to create graphs, charts, and other visualizations such as line charts, histograms, and scatter plots.

## Scikit-learn
#### Scikit-learn is a machine learning library in Python that contains commonly used algorithms and tools for data mining and data analysis. It is based on NumPy, SciPy, and Matplotlib. It provides simple and efficient tools for classification, regression, clustering, dimensional reduction, and more. This package is ideal for beginners in machine learning.
## Tensorflow
#### TensorFlow is an open-source machine learning framework developed by Google. It provides powerful tools for building deep neural networks and other AI applications. TensorFlow is widely used for building and training complex deep learning models, such as image recognition, natural language processing, and more. It also supports running models on CPUs, GPUs, and TPUs.
## Torch
#### PyTorch is an open-source machine learning framework developed by Facebook. It is designed for both deep neural networks and artificial intelligence research. PyTorch is popular for its user-friendliness and dynamic computer graphics, which is useful for creating neural networks. It is widely used in research, but also in industry.
## Mlagents
#### ML-Agents is a toolkit developed by Unity to train AI agents in 3D environments. It combines Unity's game engine with machine learning algorithms to teach agents through rewards and punishments (reinforcement learning). Mainly used in developing AI for games or simulations where agents in an environment have to make decisions. It supports training with reinforcement learning, imitation learning, and curriculum learning.
## Onnx
#### ONNX is an exchange format for machine learning models, allowing models to be exchanged between frameworks. Use ONNX when you want to export a model to a platform that uses a different framework or when you need fast inference.
#### After it reached the max steps or the interval it will automaticaly make a onnx file (the brain). If it the error message:
``` Module onnx is not installed! ```
#### You have to install the onnx package. You just type in:
``` pip install onnx==1.13  ``` 
#### After that it should work. 