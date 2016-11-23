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
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L4"><b>&nbsp;&nbsp;&nbsp;&nbsp;Potential Energy</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L41"><b>&nbsp;&nbsp;&nbsp;&nbsp;Quadrupole approximation</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L5"><b>Data reduction</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L6"><b>&nbsp;&nbsp;&nbsp;&nbsp;KNN for selection of class-outliers</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L7"><b>&nbsp;&nbsp;&nbsp;&nbsp;CNN for data reduction</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L8"><b>Brief user guide</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L81"><b>&nbsp;&nbsp;&nbsp;&nbsp;Menu panel "Data set"</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L82"><b>&nbsp;&nbsp;&nbsp;&nbsp;Menu panel "Data reduce"</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L83"><b>&nbsp;&nbsp;&nbsp;&nbsp;Menu panel "Tests</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L84"><b>&nbsp;&nbsp;&nbsp;&nbsp;Menu panel "Save/Load"</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L85"><b>&nbsp;&nbsp;&nbsp;&nbsp;Button "Save figure"</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L9"><b>Auxiliary information</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L91"><b>&nbsp;&nbsp;&nbsp;&nbsp;Derivation of formulas for quadrupole approximation</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L910"><b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Common notation</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L911"><b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Coulomb's potential</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L912"><b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Yukawa potential</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L913"><b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Gaussian potential</a>
<a href="http://www.math.le.ac.uk/people/ag153/homepage/KNN/KNNexcercise.htm"><b>&nbsp;&nbsp;&nbsp;&nbsp;Exercises for students</a><br>
<b>&nbsp;&nbsp;&nbsp;&nbsp;Students' Homeworks:</b><br> <a href="http://www.math.le.ac.uk/people/ag153/homepage/KNN/OliverKNN_Talk.pdf"><b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Talk 1;</b></a><br>
<a href="http://www.math.le.ac.uk/people/ag153/homepage/KNN/OliverKNN_Presentation.pdf"><b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Presentation 1;</b></a><br>
<a href="http://www.math.le.ac.uk/people/ag153/homepage/KNN/knncnnnathanifill.pptx"><b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Presentation 2</b></a> <br>
<a href="http://arxiv.org/ftp/arxiv/papers/1211/1211.0879.pdf" yanshan="" shi=""><b>Yanshan Shi, Comparing K-Nearest Neighbors and Potential Energy Method in classification problem. A case study using KNN applet by E.M. Mirkes and real life benchmark data sets, arXiv:1211.0879 [stat.ML], 2012</b></a>
#<a name="L1">Algorithms</a>#
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L2"><b>Classification</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L3"><b>K-nearest neighbor algorithm (kNN)</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L4"><b>Potential Energy</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L41"><b>Quadrupole approximation</b></a><br>

##<a name="L2"></a><a href="http://en.wikipedia.org/wiki/Classification_in_machine_learning">Classification</a>##

Classification is a supervised procedure, i.e. a procedure that learns to classify new instances based on learning from a training set of instances that have been properly labeled by hand with the correct classes. The training examples are vectors in a multidimensional feature space, each with a class label. A <a href="http://en.wikipedia.org/wiki/Statistical_classification#Learning_classifiers._Problem_statement" "learning="" "=""><b>learning classifier</a> is able to learn based on a sample. The data-set used for training consists of information <i>x</i> and <i>y</i> for each data-point, where <i>x</i> denotes what is generally a vector of observed characteristics for the data-item and <i>y</i> denotes a group-label. The label <i>y</i> can take only a finite number of values. The classification problem can be stated as follows: given training data produce a rule (or "classifier") <i>h</i>, such that <i>h</i>(<i>x</i>) can be evaluated for any possible value of <i>x</i> (not just those included in the training data). In this software, two classification methods are presented.

##<a name="L3"></a><a href="http://en.wikipedia.org/wiki/KNN#Algorithm">K-nearest neighbor algorithm (kNN)</a>##

The training phase of the algorithm consists only of storing the feature vectors and class labels of the training samples.

In the classification phase, _k_ is a user-defined constant, and an unlabelled vector (a query or test point) is classified by assigning the label which is most frequent among the _k_ training samples nearest to that query point.

Usually <a href="http://en.wikipedia.org/wiki/Euclidean_distance" title="Euclidean distance"><b>Euclidean distance</a> is used as the distance metric; however this is only applicable to <a href="http://en.wikipedia.org/wiki/Continuous_variable" title="Continuous variable"><b>continuous variables</a>. In cases such as text classification, another metric such as the <b>overlap metric</b> (or <a href="http://en.wikipedia.org/wiki/Hamming_distance" title="Hamming distance"><b>Hamming distance</a>) can be used.

Often, the classification accuracy of kNN can be improved significantly if the distance metric is learned with specialized algorithms such as <a href="http://en.wikipedia.org/wiki/Large_Margin_Nearest_Neighbor" title="Large Margin Nearest Neighbor"><b>Large Margin Nearest Neighbor</a> or <a href="http://en.wikipedia.org/wiki/Neighbourhood_components_analysis" title="Neighbourhood components analysis"><b>Neighbourhood components analysis</a>.

A drawback to the basic "majority voting" classification is that the classes with the more frequent examples tend to dominate the prediction of the new vector, as they tend to come up in the <i>k</i> nearest neighbors when the neighbors are computed due to their large number. One way to overcome this problem is to weight the classification taking into account the distance from the test point to each of its _k_ nearest neighbors.

KNN can be considered as a special case of a <a href="http://en.wikipedia.org/wiki/Variable_kernel_density_estimation" title="Variable kernel density estimation"><b>variable-bandwidth, kernel density "balloon" estimator</a> with a uniform <a href="http://en.wikipedia.org/wiki/Kernel_(statistics)" title="Kernel (statistics)"><b>kernel</a>.

##<a name="L4"></a> Potential Energy##

Let the labelled training examples for all classes be given. For each (<i>i</i><sup>th</sup>) class we construct a function ("potential energy") <i>U<sub>i</sub></i>(<i>x</i>) in the data space. Point <i>x</i> belongs to the class with the highest energy <i>U<sub>i</sub></i>(<i>x</i>) at this point. The potential energy <i>U<sub>i</sub></i>(<i>x</i>) is a sum of the terms <i>f</i>(<i>x-y</i>) for all training examples <i>y</i> of the <i>i</i>,sup>th</sup> class: the training examples <i>y</i> "attract" point <i>x</i> with the interaction potential <i>f</i>. The possible choice of the potential function <i>f</i>(<i>x-y</i>) is very rich. For example, it might be the <a href="http://en.wikipedia.org/wiki/Normal_distribution" title="Normal distribution"><b>Normal distribution</a> <i>const&times;</i>exp(-||<i>x-y</i>||<sup>2</sup>/(2&sigma;<sup>2</sup>)), the generalized <a href="https://en.wikipedia.org/wiki/Electric_potential_energy"><b>Coulomb's potential</a> ||<i>x-y</i>||<i><sup>-d</sup></i> and many other functions. In our software we select three potentials: the <a href="http://en.wikipedia.org/wiki/Yukawa_potential" title="Yukawa potential"><b>Yukawa potential</a> <i>f</i>(<i>x-y</i>)=exp(-||<i>x-y</i>||/<i>r</i>)/||<i>x-y</i>||, the Gaussian potential with singularity <i>f</i>(<i>x-y</i>)=exp(-||<i>x-y</i>||<sup>2</sup>/<i>r</i><sup>2</sup>)/||<i>x-y</i>|| (or just the <i>Gaussian potential</i> for short), and the generalized Coulomb's potential <i>f</i>(<i>x-y</i>)=||<i>x-y</i>||<i><sup>-d</sup>. In these formulas, <i>r</i> is the <i>radius of interaction</i> and ||<i>x-y</i>|| is the Euclidean distance. These potentials produce usually very similar classification rules. </p>

##<a name="L41">Quadrupole approximation</a>##

The main drawback of potential energy approach is the huge time consumption in the case of many data points. There is well known approach to improve situation: <a href="https://en.wikipedia.org/wiki/Multipole_expansion"><b>Multipole_expansion</a>. In our software we consider quadrupole approximation of each of used potentials. The main idea is to approximate function <i>U<sub>i</sub></i>(<i>x</i>)=&Sigma;<sub><i>y&isin;<i>C<sub>i</sub></sub> f</i>(<i>x-y</i>) by the second order terms of Taylor series with respect to y in the neighbor of point <i>&mu;<sub>i</sub></i>, where <i>C<sub>i</sub></i> is the set of data points which are belong to class <i>i</i>, |<i>C<sub>i</sub></i>| is number of elements in set <i>C<sub>i</sub></i>, and <i>&mu;<sub>i</sub></i>=&Sigma;<sub><i>y&isin;<i>C<sub>i</sub></sub> y/|<i>C<sub>i</sub></i>|. Derivation of formulas for quadrupole approximation for three used potentials can be found at the <a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L91"><b>the end of this document</a>. The used formulas are presented below:

###Common notation###

<i>x</i> is points to test.<br>
<i>Y</i>={<i>y</i>} is set of training points.<br>
<i>C<sub>i</sub></i>={<i>y,y</i> is point of class <i>i</i>} is set of points of class <i>i</i>.<br>
|<i>C<sub>i</sub></i>| is number of elements in set <i>C<sub>i</sub></i>.<br>
The central point (centroid) of class <i>i</i> is <br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnMean.png"/>.<br>
<i>&Delta;<sub>y</sub>=y-&mu;<sub>i</sub></i> is deviation of data point y from the centroid of class <i>i</i>.<br>
<i>x<sub>p</sub>, y<sub>p</sub>, &mu;<sub>ip</sub>, and &Delta;<sub>yp</sub></i> are the <i>p</i> coordinate of corresponding points.<br>
<i>D<sup>i</sup></i> is a matrix with elements<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnMatrix.png"/>.<br>
The constant for membership function <i>U<sup>i</sup></i> calculation is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnConst.png"/> 

###Yukawa potential###
Membership function is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnYukawa.png"/>

Quadrupole approximation is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnYukawaLast.png"/>

###Gaussian potential###
Membership function is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnGaussian.png"/>

Quadrupole approximation is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnGaussianLast.png"/>

###Coulomb's potential###
Membership function is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnCoulomb.png"/>

Quadrupole approximation is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnCoulombLast.png"/>

#<a name="L5">Data reduction</a>#

<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L6"><b>KNN for selection of class-outliers</b></a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L7"><b>CNN for data reduction</b></a><br>

##<a name="L6" href="https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm#Selection_of_class-outliers"><b>KNN for selection of class-outliers</a>##

Some of the labelled training examples may be surrounded by the examples from the other classes. Such a situation may arise by plenty of reasons: (i) as a result of a random mistake, (ii) because of insufficient number of training examples of this class (an isolated example appears instead of a cluster), (iii) because of incomplete system of features (the classes are separated in other dimensions which we do not know), (iv) because there are too many training examples of other classes (unbalanced classes) that create too dense "hostile" background for the given small class and many other reasons

If a training example is surrounded by the examples from other classes it is called the <i>class-outlier</i>. The simplest approach to handle these class-outliers is to detect them and separate for the future analysis. In any case, for the kNN-based classificators they will produce just noise.

KNN approach allows us to detect the class-outliers. Let us select two natural numbers, <i>q&ge;r&gt;0 .</i> We call a labeled training example the (<i>q,r</i>)NN class-outlier if among its <i>q</i> nearest neighbors there are more than <i>r</i> examples from other classes. In this software, we always use <i>q=r+1</i> and consider an example as a qNN class outlier if it has <i>q</i> nearest neighbors from other classes.

##<a name="L7" href="https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm#CNN_for_data_reduction"><b>CNN for data reduction</a>##

Condensed Nearest Neighbor rule (CNN) was invented to reduce the databases for kNN classification. It selects from examples the set of prototypes <i>U</i> that allows us to classify the example with the 1NN rule "almost" as successful as the 1NN with the initial database does.

The CNN rule (the Hart algorithm) works iteratively. Let us order the set <i>X</i> of the training examples and numerate them: <i>X</i>={<i>x</i><sub>1</sub>, <i>x</i><sub>2</sub>, ... <i>x<sub>n</sub></i>}. Starting with <i>U</i>={<i>x</i><sub>1</sub>}, CNN scans all elements of <i>X</i>. We add to <i>U</i> an example <i>x</i> from <i>X</i> if its nearest prototype from <i>U</i> does not match in label with <i>x</i>. If during the scan of <i>X</i> some new prototypes are added to <i>U</i> then we repeat the scan until no more prototypes are added. After that, we use <i>U</i> instead of <i>X</i> in the classification. The examples that were not included in the set of prototypes are called "absorbed" points. A trivial remark: if an example <i>x</i> is included in <i>U</i> as a prototype then we can exclude it from <i>X</i> and do not test in the following scans.

<table><tbody><tr><td width="200">
<img border="2pt" src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnCNN.png"/>
</td><td>
We use an <i>advanced procedure</i> to order the set of all examples <i>X</i> before application of the CNN algorithm. Let <i>x</i> be a labelled example. For them, the external examples are examples with different labels. Let us find a closest to <i>x</i> external example <i>y</i> and then the closest to <i>y</i> example <i>x'</i> with the same label as <i>x</i>. The distance ||<i>x'-y</i>|| never exceed ||<i>x-y</i>||, therefore the ratio <i>a</i>(<i>x</i>)=||<i>x'-y</i>||/||<i>x-y</i>|| belongs to [0,1]. We call it the <i>border ratio</i>.
</td></tr></tbody></table>
 The calculation of the border ration is illustrated by the picture on the left. The data points are labeled by colors. The initial point is <i>x</i>. Its label is red. External points are blue and green. The closest to <i>x</i> external point is <i>y</i>. The closest to <i>y</i> red pont (with the same label as <i>x</i>) is <i>x'</i>. The border ratio <i>a</i>(<i>x</i>)=||<i>x'-y</i>||/||<i>x-y</i>|| is the attribute of the initial point <i>x</i>.

Let us order examples <i>x</i> from <i>X</i> in accordance with the values of <i>a</i>(<i>x</i>), in the descending order (from the biggest to the smallest values with an arbitrary order of the elements with the same values of <i>a</i>) and then apply the CNN procedure. This ordering gives preferences to the borders of the classes for inclusion in the set of prototypes <i>U</i>.

#<a name="L8"><b>Brief user guide</a>#

<table border=0><tr><td width=50%><img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnMain.png" /></td> <td>
The software contains four menu panels (top left), University of Leicester label (top right), work desk (center), the label of the Attribution 3.0 Creative Commons publication license (bottom left) and button "Save figure" (bottom right).<br><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L81"><b>Menu panel "Data set"</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L82"><b>Menu panel "Data reduce"</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L83"><b>Menu panel "Tests</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L84"><b>Menu panel "Save/Load"</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L85"><b>Button "Save figure"</a>
</td></tr></table>

To visit the web-site of the University of Leicester click on the University of Leicester logo.

To read the Creative Commons publication license click on the bottom license panel.

##<a name="L81"></a>"Data set"##

<table><tbody><tr><td width=400>
<img border="0" src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/Dataset.png">
  </td><td>
The first menu panel allows you to create and edit the data set. Every data point is displayed as a small circle on the work desk.
</td>
 </tr>
</tbody></table>

The left part of the Data set panel contains one big colored rectangle and a pallet built from six small differently colored rectangles. To select one of the six colors click on a small rectangle. The big colored rectangle displays the currently selected color.

Different colors are needed to indicate different classes. The points with the same color are training examples for the same class. <b>To start classification, it is necessary to create the training examples of several classes (several colors).</b>


The right part of the Data set panel contains six buttons. The first three buttons change the type of cursor brush.

The button "One point" switches the brush to add single points. Every mouse click on the work desk will add a point to the data set.

The button "Scatter" allows you to add several points by one mouse click. You can choose the number of added points in the "Number of points" spinner in the middle part of the menu panel. Points are scattered randomly in a circle whose radius is determined by the slider "Caliber" in the middle part of the menu panel.

The button "Erase" switches the mouse cursor in the eraser. When you click the eraser mouse cursor on the work desk, all points, whose centres are covered by the cursor, are removed from the work desk.

The button "Select" is not used in this software

When you press the "Random" button several points are added on the work desk. The number of points is defined by the "Number of points" spinner. The locations of new points are generated randomly on whole work desk.

The button "Erase all" fully clears the work desk. It removes all kinds of object: data points, centroids, test results, maps and so on.

##<a name="L82"></a>"Data reduce"##

<table><tbody><tr><td width=400>
<img border="0" src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnDataReduction.png">
</td><td>
The menu panel "Data reduce" gives you the possibility for data reduction. The data reduction here includes two operations: selection of the class-outliers and concentration of data (we implemented here the CNN algorithm with advanced preordering of data according to the border ratio). The class-outliers here are the training examples whose <i>q</i> nearest neighbors belong to the other classes. You can choose this number of NNs for outlier detection. Its default value is <i>q</i>=3.
</td></tr></tbody></table>
<table><tbody><tr><td width=150>
<img border="0" src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnOutlier.png">
</td><td>
"<b>Implement reduction</b>". When you press this button, each data point transforms into a sample of one of three different types. It can become a prototype (they are displayed as squares). It can be transformed into an outlier (a cross) or an absorbed point (an empty circle).
</td></tr></tbody></table>
After data reduction, the absorbed data points and the outliers do not participate in the classification tasks, testing and mapping. In the left bottom corner of the work desk the percents of prototypes, outliers and absorbed elements are displayed for each class.

<i>Warning</i>. After the CNN procedure the best result in testing and validation gives the 1NN classification algorithm (or the method of protential energy). The kNN method with <i>k</i>&gt;1 does not work properly after this type of data reduction. The cross - validation will demonstrate you that it is almost impossible to delete any prototype from reduced data.

The "<b>Unselect</b>" button cancels the data reduction results and returns the previous picture.

##<a name="L83"></a>"Tests"##

<table><tbody><tr><td width=400>
<img border="0" src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnTest.png">
</td><td>
The menu panel "Tests" allows you to test classifier. There are three types of tests in this software. To start testing select one of the classifiers in the combo box "Method to use". You can change parameters of selected method by click "Option" button. 
</td></tr></tbody></table>

<table><tbody><tr><td width=300>
<img border="0" src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnParamKnn.png">
</td><td>
The parameter "Number of nearest neighbours" is the number of neighbours <i>k</i> for KNN.
</td></tr><tr><td width=300>
<img border="0" src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnParamPot.png">
</td><td>
The parameter "Effective radius of interaction" is the radius of interaction <i>r</i> in the Yukawa, Gaussian and  Coulomb's potential used for calculation of the potential energy (this radius can be selected between 1 and 200 because the height of the work desk is 400. The tick box "Apply quadrupole approximation" serves to alternate potential and quadrupole approximation.
</td></tr></tbody></table>

###Manual test###

The manual test allows you to predict the class of one test point. For this purpose click mouse on work desk at the point of interest. For kNN the <i>k</i> nearest neighbors will be displayed on screen as 9-ray stars and result of the classification will be demonstrated as a big circle. If classification was successful and unambiguous then the circle will have the same color as the predicted class. If classification was not successful, answered circle will have more than one color. For the method of potential energy, the ambiguous classification is improbable and the circle should always be in one color. To remove result of manual test press button "Remove results".

###Cross-validation###

The middle part of menu panel provides you a tool for <a href="http://en.wikipedia.org/wiki/Cross-validation_(statistics)#Leave-one-out_cross-validation"><b>leave-one-out cross-validation</a> test. This test uses a single observation from the original sample as the validation data, and the remaining observations as the training data. This is repeated such that each observation in the sample is used once as the validation data. Radio buttons allow you to choose the method for test. If a data point is tested successful then it is displayed as a data points. Else it displayed as a big circle (an answer points - see above): the big circles show the data points that change their class (color) in cross-validation. They are colored in the predicted color which is different from the original one.

Press button "Remove" results of cross-validation.

###Map###

The right part of menu panel allows you to prepare the full classification map for the chosen method. Each point of the work desk will be colored in the color of the correspondent class or in white. White color on the map corresponds to the unsuccessfully classified points: ambiguous classification in kNN of indistinguishable values of potential energies.

##<a name="L84"></a>"Save/Load"##

<table><tbody><tr><td width=400>
<img border="0" src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/kmeansSaveLoad.png">
  </td><td>The last menu panel "Save/Load" provide a capability to save formed figures into text files and load a previously saved text files into software.
</td>
 </tr>
</tbody></table>

##<a name="L85"></a>Button "Save figures"##

This button allow saving of current state of work desk into graphic file. There are four formats to save figure:

jpg - Joint Photographic Experts Group<br>
png - Portable Network Graphics<br>
gif - Graphics Interchange Format<br>
eps - Encapsulated PostScript

#<a name="L9"></a>Auxiliary information#

##<a name="L91"></a>Derivation of formulas for quadrupole approximation##
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L910"><b>Common notation</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L911"><b>Coulomb's potential</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L912"><b>Yukawa potential</a><br>
<a href="https://github.com/Mirkes/Data_Mining_Softbook/wiki/KNN-and-potential-energy#L913"><b>Gaussian potential</a>

###<a name="L910"></a>Common notation###

<i>x</i> is points to test.<br>
<i>Y</i>={<i>y</i>} is set of training points.<br>
<i>C<sub>i</sub></i>={<i>y,y</i> is point of class <i>i</i>} is set of points of class <i>i</i>.<br>
|<i>C<sub>i</sub></i>| is number of elements in set <i>C<sub>i</sub></i>.<br>
The central point (centroid) of class <i>i</i> is <br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnMean.png"/>.<br>
<i>&Delta;<sub>y</sub>=y-&mu;<sub>i</sub></i> is deviation of data point y from the centroid of class <i>i</i>. This deviation holds equality:<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm1.png"/>.<br>
<i>x<sub>p</sub>, y<sub>p</sub>, &mu;<sub>ip</sub>, and &Delta;<sub>yp</sub></i> are the <i>p</i> coordinate of corresponding points.<br>
<i>D<sup>i</sup></i> is a matrix with elements<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnMatrix.png"/>.<br>
The constant for membership function <i>U<sup>i</sup></i> calculation is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnConst.png"/><br>
[<i>h(<i>x</i>)</i>]<i><sub>z</sub></i>=<i>h</i>(<i>z</i>) is the value of function into the square brackets which is calculated at the point <i>x=z</i>.

###<a name="L911"></a>Coulomb's potential###

Function for one point is <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm2.png"/>.

Membership function is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnYukawa.png"/>

Zero term of Taylor series for one summand is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm3.png"/>

The total zero term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm4.png"/>

The first term of Taylor series is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm5.png"/>

The total first term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm6.png"/>

The second term on Taylor series for <i>p</i>&ne;<i>q</i> is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm7.png"/>

The second term on Taylor series for <i>p</i>=<i>q</i> is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm8.png"/>

The total second term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm9.png"/>

Quadrupole approximation is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnYukawaLast.png"/>


###<a name="L912"></a>Yukawa potential###

Function for one point is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm11.png"/>.

Membership function is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnYukawa.png"/>

Zero term of Taylor series for one summand is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm13.png"/>

The total zero term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm14.png"/>

The first term of Taylor series is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm15.png"/>

The total first term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm16.png"/>

The second term on Taylor series for <i>p</i>&ne;<i>q</i> is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm17.png"/>

The second term on Taylor series for <i>p</i>=<i>q</i> is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm18.png"/>

The total second term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm19.png"/>

Quadrupole approximation is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnYukawaLast.png"/>

###<a name="L913"></a>Gaussian potential###


Function for one point is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm21.png"/>.

Membership function is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnGaussian.png"/>

Zero term of Taylor series for one summand is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm23.png"/>

The total zero term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm24.png"/>

The first term of Taylor series is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm25.png"/>

The total first term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm26.png"/>

The second term on Taylor series for <i>p</i>&ne;<i>q</i> is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm27.png"/>

The second term on Taylor series for <i>p</i>=<i>q</i> is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm28.png"/>

The total second term is<br>
<img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnForm29.png"/>

Quadrupole approximation is<br> <img src="https://github.com/Mirkes/Data_Mining_Softbook/blob/master/Figures/knnGaussianLast.png"/>

