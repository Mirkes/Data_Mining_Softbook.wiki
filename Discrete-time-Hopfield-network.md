# Discrete time Hopfield network

This software is simple demonstration of Hopfield network. The main reason to create this application is problem with finding on Internet software to illustrate to students work of this network.

To use software download and start file <a href="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/Hopfield.jar"><b>Hopfield.jar.</a><br>
To use default image set download file <a href="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/DefaultImages10.dis"><b>DefaultImages10.dis.</a><br>
To get source codes download file <a href="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/source.zip"><b>source.zip</a>

<b>Please cite as: E.M. Mirkes, Discrete time Hopfield network, University of Leicester, 2016 </b>

## Content
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L1"><b>Theory</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L2">&nbsp;&nbsp;&nbsp;&nbsp;<b>Network structure</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L3">&nbsp;&nbsp;&nbsp;&nbsp;<b>Network training</b></a><br>


# <a name="L1">Theory</a>
A Hopfield network is well known. For example Wikipedia provide following description of <a href="https://en.wikipedia.org/wiki/Hopfield_network"><b>Hopfield network</b></a>:
"A Hopfield network is a form of recurrent artificial neural network popularized by John Hopfield in 1982, but described earlier by Little in 1974. Hopfield nets serve as content-addressable memory systems with binary threshold nodes. They are guaranteed to converge to a local minimum, but will sometimes converge to a false pattern (wrong local minimum) rather than the stored pattern (expected local minimum). Hopfield networks also provide a model for understanding human memory."

There are many specific implementation of <a href="https://en.wikipedia.org/wiki/Hopfield_network"><b>Hopfield network</b></a>. In this software we implement three types:
1. Classic network without diagonal elements with <a href="https://en.wikipedia.org/wiki/Hebbian_theory"><b>Hebbian rule</b></a>.
1. Classic complete network (with diagonal elements) with <a href="https://en.wikipedia.org/wiki/Hebbian_theory"><b>Hebbian rule</b></a>.
1. Orthogonal network (see original description <a href="http://scholarsmine.mst.edu/cgi/viewcontent.cgi?article=2657&context=ele_comeng_facwork"><b>here</b></a>).

## <a name="L2">Network structure</a>
We consider Hopfiled network for black/white image processing. Network contains number of neurons which is equal to number of pixels in image. Each neuron is connected with all other neurons and with it self. We consider binary image in <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_pm1.gif"/> notation: value -1 corresponds to the background (white) and value 1 corresponds to image (black).

Let us consider training set of _M_ images _x_<sup>i</sup>,(_i_=1,...,M) with _N_ pixels _x_<sup>i</sup><sub>j</sub>, (_i_=1,...,M, _j_=1,...,N). We can consider each image as vector with _N_ coordinates. It is evident that length of each image is <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_sqrt_N.gif"/>:

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_length_x.gif"/>

Our purpose to find the image from the training set which is most similar to input image _x_. The simplest way is to calculate measure of similarity of _x_ with each image in training set and then find maximum. Alternative approach which looks like more biological is to transform image to received image that is more similar to "closest" image in training set.

Let us use squared Euclidean distance as measure of dissimilarity. Since all images as vectors have the same length we can write

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_Eucledian.gif"/>

where (_a,b_) is dot product (inner product, scalar product) of vectors _a_ and _b_.
It means that usage of squared Euclidean distance as measure of dissimilarity is equivalent to usage of dot product of two images as measure of similarity.

Let us find updated image in form of linear combination of images from the training set with dot product of input image and training set image as weight of this combination:

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_usualUpdate.gif"/>

where sign(_x_) is signum function:

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_Sign.gif"/>

After simple algebra we have

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_usual-Deriving.gif"/>

where matrix of synaptic weights contains elements

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_usual-weights.gif"/>

This formula exactly corresponds to the  <a href="https://en.wikipedia.org/wiki/Hopfield_network#Hebbian_learning_rule_for_Hopfield_networks"><b>Hebbian rule</b></a> for a usual network.

This formula can be interpreted by several ways. Sometimes this formula is interpreted as <a href="https://en.wikipedia.org/wiki/Hopfield_network#Neurons_attract_or_repel_each_other"><b>neurons attraction and repulsion.</b></a> In this case looks like reasonable to remove diagonal of matrix _W_: _w<sub>ii</sub>=0_ for all _i_.


## <a name="L3">Network training</a>
To form matrix of synaptic weights it is necessary to calculate

![Synaptic Weights](http://chart.apis.google.com/chart?cht=tx&chl={map_{ij}=\sum_{k=0}^{N}{x^k_ix^k_j}})




The ratio of the momentum to the velocity is the relativistic mass, m.

![f1](http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{m_0}{\sqrt{1-{\frac{v^2}{c^2}}}})

And the relativistic mass and the relativistic kinetic energy are related by the formula:

![f2]

Einstein wanted to omit the unnatural second term on the right-hand side, whose only purpose is to make the energy at rest zero, and to declare that the particle has a total energy, which obeys: ![f3] which is a sum of the rest energy ![f4] and the kinetic energy.

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=E_k=mc^2-m_0c^2
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=E=mc^2
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=m_0c^2