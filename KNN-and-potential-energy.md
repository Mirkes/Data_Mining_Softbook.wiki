#KNN and potential energy

This software is a new version of <a href="http://www.math.le.ac.uk/people/ag153/homepage/KNN/KNN3.html"><b>applet</a>. There are two main differences:

1. New version is not applet and does not have corresponding restriction. For example, new version can save figure in several graphic formats.

1. New version includes gravitation potential and quadrupole approximation of all three potentials: gravitation, Yukawa and Gaussian

To use software download and start file <a href="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/knn/knn.jar"><b>KMeansKMedoids.jar.</a><br>
To get source codes download file <a href="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/knn/source.zip"><b>source.zip</a>

<b>Please cite as: E.M. Mirkes, KNN and Potential Energy, University of Leicester, 2016 </b>

<b><i>To start, create training examples of several classes (several colors).</b>

##Content
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L1"><b>Algorithms</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L2"><b>&nbsp;&nbsp;&nbsp;&nbsp;Classification</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L3"><b>&nbsp;&nbsp;&nbsp;&nbsp;K-nearest neighbor algorithm (kNN)</b></a><br>


##<a name="L1">Algorithms</a>

##<a name="L2"></a><a href="http://en.wikipedia.org/wiki/Classification_in_machine_learning">Classification</a>##

Classification is a supervised procedure, i.e. a procedure that learns to classify new instances based on learning from a training set of instances that have been properly labeled by hand with the correct classes. The training examples are vectors in a multidimensional feature space, each with a class label. A <a href="http://en.wikipedia.org/wiki/Statistical_classification#Learning_classifiers._Problem_statement" "learning="" "=""><b>learning classifier</a> is able to learn based on a sample. The data-set used for training consists of information <i>x</i> and <i>y</i> for each data-point, where <i>x</i> denotes what is generally a vector of observed characteristics for the data-item and <i>y</i> denotes a group-label. The label <i>y</i> can take only a finite number of values. The classification problem can be stated as follows: given training data produce a rule (or "classifier") <i>h</i>, such that <i>h</i>(<i>x</i>) can be evaluated for any possible value of <i>x</i> (not just those included in the training data). In this applet, two classification methods are presented.

##<a name="L3"></a><a href="http://en.wikipedia.org/wiki/KNN#Algorithm">K-nearest neighbor algorithm (kNN)</a>##

The training phase of the algorithm consists only of storing the feature vectors and class labels of the training samples.

In the classification phase, _k_ is a user-defined constant, and an unlabelled vector (a query or test point) is classified by assigning the label which is most frequent among the _k_ training samples nearest to that query point.

Usually <a href="http://en.wikipedia.org/wiki/Euclidean_distance" title="Euclidean distance"><b>Euclidean distance</a> is used as the distance metric; however this is only applicable to <a href="http://en.wikipedia.org/wiki/Continuous_variable" title="Continuous variable"><b>continuous variables</a>. In cases such as text classification, another metric such as the <b>overlap metric</b> (or <a href="http://en.wikipedia.org/wiki/Hamming_distance" title="Hamming distance"><b>Hamming distance</a>) can be used.



