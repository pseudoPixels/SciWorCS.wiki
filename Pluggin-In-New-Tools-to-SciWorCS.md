SciWorCS architecture provides a plugin based framework for integrating new computational modules or tools to the toolbox. The integrated tools are independent and easily portable discrete unit of computation which can shared among collaborators and used in different steps towards composing the collaborative workflow as per the requirements. SciWorCS is currently implemented in Python, so any modular computational unit written in Python can be integrated as tool to it. Besides, any modular software packages that can be run from command line, can also be integrated to the SciWorCS toolbox making a Python wrapper for the corresponding software package. An abstract tool definition file \xdash[1em]comprising the reference variable for input and output binding with the modular source, allowed set of configurations for the execution tuning, and documentation are plugged in to the SciWorCS along with corresponding source code of the software package. SciWorCS automatically generates and renders a simple and intuitive interface from the tool definition. The abstract interface layers enable easier portability and serving the tools among collaborators of the group. In addition to tuning the tool from the abstract-level configurations, SciWorCS allow more granular tuning from the source as per the requirements of the specific data analysis task. However, such granular access to the tool source is controlled by the user role as discussed in Chapter \ref{chapter:role_based_access_control}.\\

```
1 ############################### Required Imports ###############################
2 #importing required data structures
3 import numpy as np
4 import pandas as pd
5 #importing Support vector machines from Scikit-Learn
6 from sklearn.svm import SVC
7 from sklearn.model_selection import cross_val_score
8
9
10 ########################## Reference Input Dataset ########################## 
11 #loading reference dataset
12 dataset = pd.read_csv(csv_dataset_path)
13 #feature set and corresponding target variable
14 X = dataset[featureSet]
15 y = dataset[target]
16
17
18 ########################## Classifier Configuration ########################## 
19 #configuring the classifier
20 classifier = SVC(kernel = kernel_type, random_state = 0)
21 # Applying n-Fold Cross Validation for the classifier
22 accuracies = cross_val_score(estimator = classifier, X=X , y=y , cv = n)
23
24
25 ########################## Write to Reference Dataset ########################## 
26 #writing out some classification statistics to the module reference output
27 with open(SVM_classification_stats, "w+") as thisModuleOutput:
28     thisModuleOutput.write("SVM:\n = = >\n")
29     thisModuleOutput.write("Classification Accuracy: " + str(round(accuracies.mean()*100,2)) +  " %" )
```


\indent Listing \ref{listing:module_xml_example} shows an example abstract tool definition for the corresponding modular source as shown in Listing \ref{listing:module_source_example}. The Listing \ref{listing:module_source_example} demonstrate a sample implementation of \textit{Support Vector Machine (SVM)} Classifier on top of Scikit-Learn \cite{pedregosa2011scikit}\xdash[1em]a python based machine learning library. Lines 1-7 imports required Python packages and modules for the tool, Lines 10-15 loads the input dataset, Lines 18-22 are responsible for setting up the classifier with set of configurations (i.e., process logic) and finally Lines 25-29 write outs the output (i.e., classification accuracy in this case) to the corresponding reference file. Note that, while this is a simple example representing a high-level template of a modular source, the implementation of SciWorCS modules can be often be far more complex as per the addressed task of the module, such as comprising multiple input/output data sources, supported configurations and so on. \\

```
1 <SciWorCS>
2    <toolInputs>
3        <toolInput>
4            <label>Dataset</label>
5            <referenceVariable>csv_dataset_path</referenceVariable>
6            <dataFormat>csv</dataFormat>
7        </toolInput>
8    </toolInputs>
9
10    <toolOutputs>
11        <toolOutput>
12            <label>Output Stats</label>
13            <referenceVariable>SVM_classification_stats</referenceVariable>
14            <dataFormat>txt</dataFormat>
15        </toolOutput>
16    </toolOutputs>
17
18    <toolConfigurations>
19         Feature Set for Training ('f_1','f_2','f_n'):
20        <input type="text" class="setting_param" value="featureSet=['f_1','f_2']"/>
21
22         Target Variable (e.g., class label variable):
23        <input type="text" class="setting_param" value="target='c_label'"/>
24
25        Kernel Type (e.g., to be used in the algorithm, such as 'rbf', 'sigmoid'):
26        <input type="text" class="setting_param" value="kernel_type='rbf'"/>
27
28        n-fold cross validation:
29        <input type="text" class="setting_param" value="n=10" />
30    </toolConfigurations>
31
32    <toolDocumentation>
33        Support vector machines (SVMs) are a set of supervised learning methods used for classification, regression and outliers detection. SVM is effective in high dimensional spaces. (Documentation Source:: http://scikit-learn.org/stable/modules/svm.html).
34    </toolDocumentation>
35 </SciWorCS>
```

\indent Listing \ref{listing:module_xml_example} demonstrates the corresponding abstract module definition file. The XML definition file is enclosed inside a root tag\xdash[1em]\textit{SciWorCS}. Lines 2-8 lists the set of input datasets for the tool inside the tag\xdash[1em]\textit{tooInputs}. Though for this particular example, the tool takes only a single input dataset, in cases\xdash[1em]there can  have multiple input dataset references in SciWorCS tools. The output references also maintains a similar structures as demonstrated in Lines 10-16. The corresponding reference variables (e.g., Line 5 and Line 13 in Listing \ref{listing:module_xml_example}) are linked with the tool source (e.g., Line 12 and Line 27 respectively in Listing \ref{listing:module_source_example}). The labels for the input and output dataset references are used for generating and rendering corresponding interfaces of the tools. The defined data formats are used for discovering the available data source from the repository and data link compatibility while connecting multiple tools composing SciWorCS workflows. The tool configuration as depicted in Lines 18-30 in the definition file is also referred and bound with the source codes of the tool. Finally, the tool documentation (e.g., Lines 32-34 in Listing \ref{listing:module_xml_example}) contains the information about the tool and its usage instructions for others in the collaborative group. Fig. \ref{fig:SciWorCS_arch_tool_plugin_interface} illustrates the SciWorCS interface for plugging-in the tool (e.g., comprising module source and definition file) to the toolbox. The integrated tools appear in the toolbox\xdash[1em]which can be used as discrete computational unit or as steps towards workflow composition (e.g., as presented in Section \ref{subsec:dag_formation}). 