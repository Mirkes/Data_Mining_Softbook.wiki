# Discrete time Hopfield network

This software is simple demonstration of Hopfield network. The main reason to create this application is problem with finding on Internet software to illustrate to students work of this network.

To use software download and start file <a href="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/Hopfield.jar"><b>Hopfield.jar.</a><br>
To use default image set download file <a href="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/DefaultImages10.dis"><b>DefaultImages10.dis.</a><br>
To get source codes download file <a href="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/source.zip"><b>source.zip</a><br>
Icons for buttons can be down loaded from folder <a href="https://github.com/Mirkes/Data_Mining_Softbook/tree/master/hopfield/icons"><b>icons</a>

<b>Please cite as: E.M. Mirkes, Discrete time Hopfield network, University of Leicester, 2016 </b>

Any suggestion for interface improvement and bug reports can be fixed in <a href="https://github.com/Mirkes/Data_Mining_Softbook/issues"><b>issues</b></a>

## Content
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L1"><b>Theory</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L2">&nbsp;&nbsp;&nbsp;&nbsp;<b>Network structure</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L3">&nbsp;&nbsp;&nbsp;&nbsp;<b>Training of complete usual network</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L4">&nbsp;&nbsp;&nbsp;&nbsp;<b>Training of usual network without self connection</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L5">&nbsp;&nbsp;&nbsp;&nbsp;<b>Network capacity</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L6">&nbsp;&nbsp;&nbsp;&nbsp;<b>Orthogonal network training</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#U1"><b>User guide</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#U11">&nbsp;&nbsp;&nbsp;&nbsp;<b>Main form</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#U12">&nbsp;&nbsp;&nbsp;&nbsp;<b>Task book</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UTED">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Task edit dialog</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UDIS">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Default image set
</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UTBF">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Task book file format</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#N1">&nbsp;&nbsp;&nbsp;&nbsp;<b>Network</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#NPV">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Prune network by value</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#NPR">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Prune network by radius</b></a><br>

<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#E"><b>Example of possible student works</b></a><br>

# <a name="L1">Theory</a>
A Hopfield network is well known. For example Wikipedia provide following description of <a href="https://en.wikipedia.org/wiki/Hopfield_network"><b>Hopfield network</b></a>:
"A Hopfield network is a form of recurrent artificial neural network popularized by John Hopfield in 1982, but described earlier by Little in 1974. Hopfield nets serve as content-addressable memory systems with binary threshold nodes. They are guaranteed to converge to a local minimum, but will sometimes converge to a false pattern (wrong local minimum) rather than the stored pattern (expected local minimum). Hopfield networks also provide a model for understanding human memory."

There are many specific implementation of <a href="https://en.wikipedia.org/wiki/Hopfield_network"><b>Hopfield network</b></a>. In this software we implement three types:
1. Classic network without self connections with <a href="https://en.wikipedia.org/wiki/Hebbian_theory"><b>Hebbian rule</b></a>.
1. Classic complete network (with self connections) with <a href="https://en.wikipedia.org/wiki/Hebbian_theory"><b>Hebbian rule</b></a>.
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

## <a name="L3">Training of complete usual network</a>

Let us find updated image in form of linear combination of images from the training set with dot product of input image and training set image as weight of this combination:

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_usualUpdate.gif"/>

where sign(_x_) is signum function:

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_Sign.gif"/>

After simple algebra we have

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_usual-Deriving.gif"/>

where matrix of synaptic weights contains elements

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_usual-weights.gif"/>

This formula exactly corresponds to the  <a href="https://en.wikipedia.org/wiki/Hopfield_network#Hebbian_learning_rule_for_Hopfield_networks"><b>Hebbian rule</b></a> for a usual network.

This formula can be interpreted by several ways. Sometimes this formula is interpreted as <a href="https://en.wikipedia.org/wiki/Hopfield_network#Neurons_attract_or_repel_each_other"><b>neurons attraction and repulsion.</b></a> 

The map for three images presented in  

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_UsualTB.gif"/>

is presented below. We can see that all images in training and test sets have wrong outputs.

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_UsualMAp.gif"/>

## <a name="L4">Training of usual network without self connection</a>

if we interpret formula for weights of complete usual network as <a href="https://en.wikipedia.org/wiki/Hopfield_network#Neurons_attract_or_repel_each_other"><b>neurons attraction and repulsion</b></a> then it looks like reasonable to remove diagonal of matrix _W_: _w<sub>ii</sub>=0_ for all _i_. We call this network "usual without self connections". This network can be rewritten as

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_usual-Without.gif"/>.

Really in this network each neuron has more chances to change sign compared to usual complete network because for the positive signal we subtract big positive number and for negative signal we add big positive number. This network is included into most of text books and on-line tutorials.

Map for the images presented in 

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_UsualTB.gif"/>

is presented below. We can see that output of this network is the same as for complete network.

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_UsualWMAp.gif"/>

## <a name="L5">Network capacity</a>

Usual network has restricted <a href="https://en.wikipedia.org/wiki/Hopfield_network#Capacity"><b>capasity:</b></a> network can recall approximately 0.14_N_ low correlated images. Requirement of low correlation is very important because
t is easily demonstrate that for any big _N_ we can select three such images that at least one will be not recovered by usual and usual without self connection networks. The simplest examples are presented above but now we prove this for arbitrary big network.

Let us take _N_>10, _N_/2<_K_<_N_-2. 

1. Set _x_<sup>1</sup><sub>_i_</sub>=1 for _i_=1,...,_K_, _x_<sup>1</sup><sub>_i_</sub>=-1 for _i_=_K_+1,...,_N_.
1. Set _x_<sup>2</sup><sub>_i_</sub>=1 for _i_=1,...,_K_+1, _x_<sup>2</sup><sub>_i_</sub>=-1 for _i_=_K_+2,...,_N_.
1. Set _x_<sup>3</sup><sub>_i_</sub>=1 for _i_=1,...,_K_+2, _x_<sup>3</sup><sub>_i_</sub>=-1 for _i_=_K_+3,...,_N_.

Let us use _x_<sup>1</sup> as input vector _x_ for complete usual network. Let us calculate dot products
1. (_x_,_x_<sup>1</sup>)=(_x_<sup>1</sup>,_x_<sup>1</sup>)=_N_ (all coordinates are the same).
1. (_x_,_x_<sup>2</sup>)=(_x_<sup>1</sup>,_x_<sup>2</sup>)=_N_-2 (all coordinates are the same exclude _i_=_K_+1).
1. (_x_,_x_<sup>3</sup>)=(_x_<sup>1</sup>,_x_<sup>3</sup>)=_N_-4 (all coordinates are the same exclude _i_=_K_+1,_K_+2).

For _i_=1,...,_K_ we have _x_'<sub>_i_</sub>=sign((_x_,_x_<sup>1</sup>)_x_<sup>1</sup><sub>_i_</sub>+(_x_,_x_<sup>2</sup>)_x_<sup>2</sup><sub>_i_</sub>+(_x_,_x_<sup>3</sup>)_x_<sup>3</sup><sub>_i_</sub>)=sign(_N_+_N_-2+_N_-4)=sign(3_N_-6)=1.

For _i_=_K_+3,...,_N_ we have _x_'<sub>_i_</sub>=sign((_x_,_x_<sup>1</sup>)_x_<sup>1</sup><sub>_i_</sub>+(_x_,_x_<sup>2</sup>)_x_<sup>2</sup><sub>_i_</sub>+(_x_,_x_<sup>3</sup>)_x_<sup>3</sup><sub>_i_</sub>)=sign(-_N_-_N_+2-_N_+4)=sign(-3_N_+6)=-1.

For _i_=_K_+1 we have _x_'<sub>_i_</sub>=sign((_x_,_x_<sup>1</sup>)_x_<sup>1</sup><sub>_i_</sub>+(_x_,_x_<sup>2</sup>)_x_<sup>2</sup><sub>_i_</sub>+(_x_,_x_<sup>3</sup>)_x_<sup>3</sup><sub>_i_</sub>)=sign(-_N_+_N_-2+_N_-4)=sign(_N_-6)=1.

For _i_=_K_+2 we have _x_'<sub>_i_</sub>=sign((_x_,_x_<sup>1</sup>)_x_<sup>1</sup><sub>_i_</sub>+(_x_,_x_<sup>2</sup>)_x_<sup>2</sup><sub>_i_</sub>+(_x_,_x_<sup>3</sup>)_x_<sup>3</sup><sub>_i_</sub>)=sign(-_N_-_N_+2+_N_-4)=sign(-_N_-2)=-1.

It means that _x_'<sub>_K_+1</sub>=-_x_<sub>_K_+1</sub>, _x_'<sub>_i_</sub>=_x_<sub>_i_</sub> for _i_=1,...,_K_,_K_+2,...,_N_.

Let us consider next iteration.

1. (_x'_,_x_<sup>1</sup>)=_N_-2 (all coordinates are the same exclude _i_=_K_+1).
1. (_x'_,_x_<sup>2</sup>)=_N_ (all coordinates are the same).
1. (_x'_,_x_<sup>3</sup>)=_N_-2 (all coordinates are the same exclude _i_=_K_+2).

Now we can calculate next update

For _i_=1,...,_K_ we have _x_'<sub>_i_</sub>=sign((_x_,_x_<sup>1</sup>)_x_<sup>1</sup><sub>_i_</sub>+(_x_,_x_<sup>2</sup>)_x_<sup>2</sup><sub>_i_</sub>+(_x_,_x_<sup>3</sup>)_x_<sup>3</sup><sub>_i_</sub>)=sign(_N_-2+_N_+_N_-2)=sign(3_N_-4)=1.

For _i_=_K_+3,...,_N_ we have _x_''<sub>_i_</sub>=sign((_x_',_x_<sup>1</sup>)_x_<sup>1</sup><sub>_i_</sub>+(_x'_,_x_<sup>2</sup>)_x_<sup>2</sup><sub>_i_</sub>+(_x'_,_x_<sup>3</sup>)_x_<sup>3</sup><sub>_i_</sub>)=sign(-_N_+2-_N_-_N_+2)=sign(-3_N_+4)=-1.

For _i_=_K_+1 we have _x_''<sub>_i_</sub>=sign((_x_',_x_<sup>1</sup>)_x_<sup>1</sup><sub>_i_</sub>+(_x_',_x_<sup>2</sup>)_x_<sup>2</sup><sub>_i_</sub>+(_x_',_x_<sup>3</sup>)_x_<sup>3</sup><sub>_i_</sub>)=sign(-_N_-2+_N_+_N_-2)=sign(_N_)=1.

For _i_=_K_+2 we have _x_''<sub>_i_</sub>=sign((_x_',_x_<sup>1</sup>)_x_<sup>1</sup><sub>_i_</sub>+(_x_',_x_<sup>2</sup>)_x_<sup>2</sup><sub>_i_</sub>+(_x_',_x_<sup>3</sup>)_x_<sup>3</sup><sub>_i_</sub>)=sign(-_N_+2-_N_+_N_-2)=sign(-_N_)=-1.

It means that _x_''<sub>_K_+1</sub>=_x'_<sub>_i_</sub> for _i_=1,...,_N_. Since nothing changes the work stops.

Really we have _x_<sup>2</sup> as output for this network for all three images.

For network without self connection result is the same because we have to add/subtract correction 3. Since _N_>10 this correction change nothing.

It means that for highly correlated images capacity of Hopfield's network is less than declared 0.138. 

## <a name="L6">Orthogonal network training</a>

To resolve problem with correlated images we can apply <a href="http://scholarsmine.mst.edu/cgi/viewcontent.cgi?article=2657&context=ele_comeng_facwork"><b>orthogonal network</b></a>. The main idea of this network is very simple: let us find orthonormal set of vectors _y_<sup>_j_</sup> (_j_=1,...,_K_) such that

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_orthonorm.gif"/>,

where 

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_Kronecker.gif"/>

is Kronecker’s delta. To achieve this we can use <a href="https://en.wikipedia.org/wiki/Gram%E2%80%93Schmidt_process"><b>Gram-Schmidt procedure</b></a>.

The first step is simple re-normalisation of the first vector _x_<sup>1</sup>:
 
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_renorm1.gif"/>.

Let us have the first _k_ orthonormalised vectors _y_<sup>1</sup>,..., _y_<sup>_k_</sup>.
To find the _k_+1 vector we must subtract from the _x_<sup>_k_+1</sup> projections onto all previously found vectors:
 
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_renorm2.gif"/>.

where _W_<sup>_k_</sup> is matrix of synaptic weights for the first _k_ vectors. If _z_ is not equal to zero then _y_<sup>_k_+1</sup>=z/||z|| we have to select the next vector _x_<sup>_k_+2</sup> otherwise. In the last case we have _K_<_M_.

This set of vectors holds all specified conditions. Moreover, 

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_renorm3.gif"/>.

Let us check the work of developed network and use _x_<sup>_i_</sup> as input:

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_renorm_test.gif"/>.

We can see that orthogonal network can restore any image from training set. To illustrate it we use the same three images as for two other networks:

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_OrthTB.gif"/>.

Synaptic map of this network is presented below. If we compare this network with two other networks we can note huge difference.

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_OrthMAp.gif"/>.

# <a name="U1">User guide</a>

<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#U11"><b>Main form</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#U12"><b>Task book</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UTED">&nbsp;&nbsp;&nbsp;&nbsp;<b>Task edit dialog</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UDIS">&nbsp;&nbsp;&nbsp;&nbsp;<b>Default image set
</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UTBF">&nbsp;&nbsp;&nbsp;&nbsp;<b>Task book file format</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#N1"><b>Network</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#NPV">&nbsp;&nbsp;&nbsp;&nbsp;<b>Prune network by value</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#NPR">&nbsp;&nbsp;&nbsp;&nbsp;<b>Prune network by radius</b></a><br>

## <a name="U11">Main form</a>

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_Main.gif"/>
Main form consists of menu, tool bar and two tabs: 'Task book' and 'network'. The left figure shows main form with tab 'Task book'.

## <a name="U12">Task book</a>

Task book consists of two sets of images: 'Training set' and 'Test set'. Training set contains images to train network and test set contains images to test network. Images from test set never used in network training.

In the figure above we can see three tasks with images A, B, and C in training set and with three images D, E, and F in the test set.

Each task contains two images in black border and one number.The left image is input image. The right image is result of network processing, and the number is equal to number of different pixels in the left and right images. At the beginning software generate random matrix of weights. As a result images in the right part of each task looks like strange.

Task in blue frame is current task. In the figure above it is task with image F.

To create and modify task book you can use menu 'Task book', the nine left buttons in toolbox or hot keys. All this possibilities are presented in the table below.
<table border="1">
<tr><td align="center">Tool bar icon</td><td>Menu item</td><td>Hot key</td><td width=60%>Description</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Open32.png"/></td><td>Open task book</td><td>Alt+O</td><td>Open and load previously saved task book. Saved task book contains both training set and test set. File structure for saved task book is described in <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UTBF"><b>Task book file format</b></a></td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Save32.png"/></td><td>Save task book</td><td>Alt+S</td><td>Save current task book to file.Saved task book contains both training set and test set. File structure for saved task book is described in <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UTBF"><b>Task book file format</b></a></td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Add32.png"/></td><td>Add task</td><td>Alt+A</td><td>Open <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UTED"><b>task edit dialog</b></a> with empty image. In this case buttons 'Save' and 'Save as' perform the same action.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Edit32.png"/></td><td>Edit task</td><td>Enter</td><td>Open <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UTED"><b>task edit dialog</b></a> to edit current image. In this case buttons 'Save' replace current tusk by result of editting but button 'Save as' save result of editting as separate image.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/UpB32.png"/></td><td>Move current task up</td><td>Alt+Up</td><td>This button can be used to change order of tasks. If you shift up the top task then this task become bottom one.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/DownB32.png"/></td><td>Move current task down</td><td>Alt+Down</td><td>This button can be used to change order of tasks. If you shift down the bottom task then this task become top one.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Swap32.png"/></td><td>Move current task to another set</td><td>Alt+Right</td><td>This command transfer current task to opposit set:
 If current task in training set then it is transferred to test set and vise versa.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Remove26.png"/></td><td>Remove current task</td><td>Delete</td><td>Remove current task.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Remove32.png"/></td><td>Remove all tasks</td><td>Alt+Delete</td><td>remove all tasks from the current task set (task set which contains current task).</td></tr>
<tr><td align="center"></td><td>Exit</td><td>Alt+F4</td><td>Close application</td></tr>
</table>

## <a name="UTED">Task edit dialog</a>

Edit dialog serves to edit images. The simplest way is to click bu left mouse button to switch 'pixel' (real size of pixel is 10 by 10 physical pixels).
There are several other ways to edit image. It can be done by menus 'Edit', 'Random noise', and 'Image shift', by three tool bars with the same names and by hot keys. Complete list of functions is presented in table below.

<table border=0><tr><td width=250><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_Edit.gif"/></td><td>
There are three buttons to end editing process:

1. Save is default button and has hot key Enter. In mode of adding new task this button cause adding new task with current image from editor to active task set. In mode of editing of existent image this button cause substitution of original image by current image in editor.
1. Save as cause end of editing process. In mode of adding new task this button cause adding new task with current image from editor to active task set. In mode of editing of existent image this button cause adding of current image in editor as separate task.
1. Cancel cause end of editing process without saving. All changes will be lost.
</td></tr></table>

<table border="1">
<tr><td align="center">Tool bar icon</td><td>Menu item</td><td>Hot key</td><td width=60%>Description</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Documents32.png"/></td><td>Select image from collection</td><td>Alt+S</td><td>Select image from <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UDIS"><b>default image set</b></a>. Current state of editor will be lost.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Undo32.png"/></td><td>Undo</td><td>Ctrl+Z</td><td>Remove all changes and restore original image</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Clear32.png"/></td><td>Clear image</td><td>Alt+C</td><td>Clear image. Empty image (completely white) is result.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Invert32.png"/></td><td>Invert image</td><td>Alt+I</td><td>Invert image by changing white points by black ones and black points by white ones.</td></tr>
<tr><td align="center"></td><td>Cancel editing</td><td>Escape</td><td>This menu item is the same as button 'Cancel': cause end of editing process without saving. All changes will be lost.</td></tr>
<tr><td align="center"></td><td>Set noise level (0.1)</td><td>Alt+L</td><td>Set noise level to user selected value between 0 and 1. Current noise level is displayed in the menu item name instead of initial '0.1'. </td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Plus32.png"/></td><td>Apply additive noise</td><td>Alt+A</td><td>For each item in image a random number with value between 0 and 1 is generated. If the value of a random number is less than the noise level, then the value of this pixel becomes 1. Otherwise, the value remains unchanged.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Minus32.png"/></td><td>Apply removing noise</td><td>Alt+R</td><td>For each item in image a random number with value between 0 and 1 is generated. If the value of a random number is less than the noise level, then the value of this pixel becomes -1. Otherwise, the value remains unchanged.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/PlusMinus32.png"/></td><td>Apply inverting noise</td><td>Alt+N</td><td>For each item in image a random number with value between 0 and 1 is generated. If the value of a random number is less than the noise level, then the value of this pixel change sign (1 transforms to -1 and -1 transforms to 1). Otherwise, the value remains unchanged.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Up32.png"/></td><td>Shift up</td><td>Alt+Up</td><td>Cyclically shift image up</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Down32.png"/></td><td>Shift down</td><td>Alt+Down</td><td>Cyclically shift image down</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Left32.png"/></td><td>Shift left</td><td>Alt+Left</td><td>Cyclically shift image left</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Right32.png"/></td><td>Shift right</td><td>Alt+right</td><td>Cyclically shift image right</td></tr>
</table>

## <a name="UDIS">Default image set</a>
Default image set is not a part of application and can be changed by any text editor.
Each image is square matrix with 10 rows and 10 columns. In files the vector representation of image is used. You can see number of each pixel in the table below.

<table>
<tr><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td></tr>
<tr><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>16</td><td>17</td><td>18</td><td>19</td><td>20</td></tr>
<tr><td>21</td><td>22</td><td>23</td><td>24</td><td>25</td><td>26</td><td>27</td><td>28</td><td>29</td><td>30</td></tr>
<tr><td>31</td><td>32</td><td>33</td><td>34</td><td>35</td><td>36</td><td>37</td><td>38</td><td>39</td><td>40</td></tr>
<tr><td>41</td><td>42</td><td>43</td><td>44</td><td>45</td><td>46</td><td>47</td><td>48</td><td>49</td><td>50</td></tr>
<tr><td>51</td><td>52</td><td>53</td><td>54</td><td>55</td><td>56</td><td>57</td><td>58</td><td>59</td><td>60</td></tr>
<tr><td>61</td><td>62</td><td>63</td><td>64</td><td>65</td><td>66</td><td>67</td><td>68</td><td>69</td><td>70</td></tr>
<tr><td>71</td><td>72</td><td>73</td><td>74</td><td>75</td><td>76</td><td>77</td><td>78</td><td>79</td><td>80</td></tr>
<tr><td>81</td><td>82</td><td>83</td><td>84</td><td>85</td><td>86</td><td>87</td><td>88</td><td>89</td><td>90</td></tr>
<tr><td>91</td><td>92</td><td>93</td><td>94</td><td>95</td><td>96</td><td>97</td><td>98</td><td>99</td><td>100</td></tr>
</table>

In a file each pixel is coded by 0 or 1. As a result text representation of image is string of 100 zeros and ones. After this string and at least one space can be written commentary. In the example below letter is used as commentary.

    0000000000000001100000001010000001001000000100100000011110000001001000000100100000010010000000000000 A<br>
    0000000000000111000000010010000001001000000111000000010010000001001000000100100000011100000000000000 B<br>
    0000000000000011000000010010000001000000000100000000010000000001000000000100100000001100000000000000 C<br>

Standard set of default images is depicted below

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_Collection.gif"/>

You can select any image by double click of left mouse button or by tabulator key to choose image and then enter to select.

## <a name="UTBF">Task book file format</a>

Task book file is created by command 'Save' in task book menu. Usually these files have extension '.tbk'. This file can be used for two purposes: to provide quick download of previously prepared sets of images or to simply copy one or several images to <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UDIS"><b>default image set</b>.</a> because text representation of images in these two files are the same.

Structure of task book file is slightly more complicated:

The first row contains number of pixels in each row (column).

Two blocks of images can be written in arbitrary order. Each block contains name in the first row. There are two possible names: Train and Test. After this block header can be written one or greater rows with text representation of images (this representation is described in <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#UDIS"><b>default image set</b>.</a>). Example of file for task book presented in () is presented below:

    10
    Train
    0000000000000001100000001010000001001000000100100000011110000001001000000100100000010010000000000000
    0000000000000111000000010010000001001000000111000000010010000001001000000100100000011100000000000000
    0000000000000011000000010010000001000000000100000000010000000001000000000100100000001100000000000000
    Test
    0000000000000111000000010010000001001000000100100000010010000001001000000100100000011100000000000000
    0000000000000111100000010000000001000000000111100000010000000001000000000100000000011110000000000000
    0000000000000111100000010000000001000000000111100000010000000001000000000100000000010000000000000000

## <a name="N1">Network</a>

This software represents network as a figure (see figure below). Positive weights are depicted by green colour and negative values are presented by blue colour (greater value corresponds to more intensive colour). If you move mouse to one of the weight and weit 2-3 second the label appear near the mouse with information about this weight: number of column, number of row, and value of weight)

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_Network.gif"/>


Initially software generate random matrix of weights. It is a reason why map in figure above has so strange shape. Trained network usually has significantly more regular shape (see examples at the end of document).

It is very important to remember that

1. Procedure of training network immediately remove any effects of pruning.
1. Changing of network type cause immediate training.
1. Any changing of network immediately cause test of all images in training and testing sets.
1. Changing in task book do not cause any changing in network. To use new training set it is necessary to start network training.

There are tree button in tool bar, six menu items in the menu 'Network', and several hot keys to work with network. Description of this tools is presented in table below.
<table border="1">
<tr><td align="center">Tool bar icon</td><td>Menu item</td><td>Hot key</td><td width=60%>Description</td></tr>

<tr><td align="center"></td><td>Usual network without self connection</td><td></td><td>Train <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L4"><b>usual network without self connection</b></a> and test all images</td></tr>
<tr><td align="center"></td><td>Usual complete network</td><td></td><td>Train <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L3"><b>complete usual network</b></a> and test all images</td></tr>
<tr><td align="center"></td><td>Orthogonal network</td><td></td><td>Train <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#L6"><b>orthogonal network</b></a> and test all images</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Training32.png"/></td><td>Train network</td><td>Alt+T</td><td>Train network which is selected by one of the three previous menu items. Remove all effects of pruning.</td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Prune32.png"/></td><td>Prune network by value</td><td>Alt+V</td><td>Perform <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#NPV"><b>Prune network by value</b></a></td></tr>
<tr><td align="center"><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/hopfield/icons/Scalpel32.png"/></td><td>Prune network by radius</td><td>Alt+R</td><td>Perform <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/Discrete-time-Hopfield-network#NPR"><b>pruning network by radius</b></a></td></tr>
</table>

## <a name="NPV">Prune network by value</a>

Pruning network by value assume the substitution zero for all weights with absolute value which is less than specified threshold. To illustrate results of work of this procedure let us compare usual complete network before pruning (left column) and after pruning with threshold 0.4 (right column). We can see that pruned network produce better results.
<table><tr><td width=50%>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneVBeforeTB.gif"/>
</td><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneVAfterTB.gif"/>
</td></tr>
<tr><td width=50%>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneVBeforeMap.gif"/>
</td><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneVAfterMap.gif"/>
</td></tr></table>

## <a name="NPR">Prune network by radius</a>

This type of pruning allow us produce networks with local connections. This procedure substitute zero for weights of all connections if Manhattan distance between connected neurons is greater than specified threshold.
To illustrate results of this procedure we present complete network for three images (top row) and results of pruning with several thresholds: 3 in the second row, 2 in the third row and 1 in the bottom row. We can see that all networks with threshold greater than 2 are the same as network before pruning but contains essentially less number of nonzero weights. Network with very local connections produce better result and the most local network is near perfect. This observation is correct for this set of images!
<table><tr><td width=50%>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneVBeforeTB.gif"/>
</td><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneVBeforeMap.gif"/>
</td></tr>
<tr><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneVBeforeTB.gif"/>
</td><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneR3Map.gif"/>
</td></tr>
<tr><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneR2TB.gif"/>
</td><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneR2Map.gif"/>
</td></tr>
<tr><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneR1TB.gif"/>
</td><td>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_PruneR1Map.gif"/>
</td></tr></table>

# <a name="E">Examples of possible student works</a>
In this section example of possible students mini project is described.
It is well known that usual network has <a href="https://en.wikipedia.org/wiki/Hopfield_network#Capacity"><b>capasity:</b></a> ~0.138_N_ weakly correlated images. In this software _N_=100. It means that network can recall 13 images.

1. Found 10 more or less meaningful images which correctly recalled by all three version of network.
2. Estimate level of inverting noise which do not destroy recalling for orthogonal network.
3. Check performance of each network for pruning by value with thresholds 0.25, 0.5, 0.75.

Possible solution.
It is easy to find random set which is satisfied conditions.

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_E1.gif"/>

It is essentially more difficult to find set of meaningful images but it is possible. Example of different geometric ornaments is presented below.

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_E2.gif"/>

To estimate level of invert noise which is not destroy image we copy each image to test set. To do this we double click image, add inverting noise and press 'Save as' button. If result of image processing is wrong then we have to reduce noise level, remove result of previous experiment, and repeat procedure. Example of such test is presented below.

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_E3.gif"/>

We can see that for all images exclude second the higher level of noise (0.2) is acceptable but for the second image noise level 0.1 is acceptable only. Total answer is "For orthogonal network and selected set of images the noise level 0.1 is accepted (do not destroy correct recall).

Number of wrong results of training images recalling is presented in the table below. We can see that for orthogonal network removing of 'low' weights is more destructive than for usual network. This observation can be easily explained if we compare synaptic maps of orthogonal network (left in the figure below) with complete usual network (right in the figure below). Both networks are pruned for level 0.75. We can see that orthogonal network has essentially less number of positive connections and does not have any negative connections. We can say that it is obvious case: more sophisticated model is more sensitive to damages and simpler model is usually more robust.

<table><tr><td>Network</td><td>0.25</td><td>0.5</td><td>0.75</td></tr>
<tr><td>Usual without self connection</td><td>0</td><td>6</td><td>4</td></tr>
<tr><td>Usual complete</td><td>0</td><td>2</td><td>3</td></tr>
<tr><td>Orthogonal</td><td>0</td><td>6</td><td>10</td></tr></table>

<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/H_E4.gif"/>

