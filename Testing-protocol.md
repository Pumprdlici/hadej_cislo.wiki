# Testing protocol

___
## Content

[1. Introduction](#1-introduction)

[2. Testing schema](#2-testing-schema)

[3. Default setting of application](#3-default-setting-of-application)

[4. Classification algorithms tests](#4-classification-algorithms-tests)

+ [4.1 Deep Belief Network](#41-deep-belief-network)

+ [4.2 Stacked Denoising Autoencoder](#42-stacked-denoising-autoencoder)

[5. Conclusion](#5-conclusion)
___

## 1. Introduction

This document serves as a **protocol of testing of new classification algorithms**, which have been implemented in our project. The goal is to find out **classification accuracy of the _Guess the Number_ application**, when we use new algorithms, and to decide which one is the most suitable for the task. Document is divided into several parts – first is **introduction**, second is **testing schema**, which includes description of testing, then is chapter with results of default method for classification, forth chapter contains accuracy results of our algorithms  and the last part is **conclusion**, where is verbal summary of the measurement results.

## 2. Testing schema

For feature extraction we used _Wavlet Transformation_, _Matching Pursuit_ and _Filter and Subsampling_. Those algorithms were already optimized by teams from previous years, so we use default parameters of extraction algorithm for testing classification algorithms and the measurement will be executed with **5 training of algorithm**, due to nondeterministic character.

We will be testing 2 new algorithms – _Deep Belief Network_ and _Stacked Denoising Autoencoder_.  It is necessary to try out various settings of tested algorithms. The specific values of parameters are dependent on tester and his knowledge about algorithms.

## 3. Default setting of application

This part will serve for **comparison of accuracy** between our algorithm and the most accurate combination of extraction and classification algorithm in this application – _MLPClassifier_ with _Wavlet Transformation_.

_MLP Classifier_ is nondeterministic classifier, so we will run the training 5 times with the same parameters. 
The optimal setting for combination of _MPL Classifier_ and _Wavlet Transformation_ is:

**MLP**: input neurons = **48**, middle neurons = **8**, output neurons = **1** and iterations = **4000**.

**Wavlet Transformation**: number of samples (EPOCH_SIZE) = **512**, FEATURE_SIZE = **16**, WAVELETNAME = **8**, number if samples, from the beginning of epoch, to be ignored (SKIP_SAMPLES) = **175**

Results:
EPOCH_SIZE: 512 FEATURE_SIZE: **16** WAVELETNAME: **8** SKIP_SAMPLES: **175**
<table>
<thead><td>Training number</td><td>Total points (of 2060)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>1456</td><td>127</td><td>61.6504854368932</td></tr>
<tr><td>2</td><td>1506</td><td>137</td><td>66.50485436893204</td></tr>
<tr><td>3</td><td>1573</td><td>147</td><td>71.35922330097088</td></tr>
<tr><td>4</td><td>1670</td><td>162</td><td>78.64077669902912</td></tr>
<tr><td>5</td><td>1553</td><td>143</td><td>69.41747572815534</td></tr>
</table>

## 4. Classification algorithms tests

### 4.1 Deep Belief Network
Due to a **nondeterministic character of classifier** we have to repeat training with the same parameters several times (5 times in this case).  Parameters we changed in this test are **number of iterations** and **number of neurons** in network.

**Network configuration:**

   The build of network is on following picture. These parameters are the same for every feature extraction configuration  numRows = **48**, outputNum = **2**, seed = **123**, listenerFreq = **(1/10 * iteration)**. And in every specific extraction algorithm are specified parameters iteration and neuronCount.
![DNB configuration](https://github.com/Pumprdlici/hadej_cislo/blob/finishing-classifying/images/DNB_SDA/DNB.png)
**Feature extraction algorithm:**

* _Matching Pursuit_

   We used this setting: EPOCH_SIZE = **512**, DOWN_SMPL_FACTOR = **8**, SKIP_SAMPLES = **175**

   This combination achieved the best results as we can see in the table below. The optimal parameters we found are **2766 iteration** and **24 neurons**.

<table>
<thead><td>Training number</td><td>Total points (of 2060)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>1209</td><td>105</td><td>50.970873786407765</td></tr>
<tr><td>2</td><td>1192</td><td>101</td><td>49.029126213592235</td></tr>
<tr><td>3</td><td>1379</td><td>124</td><td>60.19417475728155</td></tr>
<tr><td>4</td><td>1509</td><td>131</td><td>64.57118132628179</td></tr>
<tr><td>5</td><td>1170</td><td>99</td><td>48.78640776699029</td></tr>
</table>

* _Filter and Subsampling_

   We used this setting: EPOCH_SIZE = **512**, DOWN_SMPL_FACTOR = **8**, SKIP_SAMPLES = **175**

   This combination was not that accurate as a combination with Matching Pursuit. The best result we achieved is **53 % accuracy**, while parameters for DBN were **9418 iteration** and **42 neurons**.

* _Wavlet Transformation_

   We used this setting: EPOCH_SIZE: **512**, FEATURE_SIZE: **16**, WAVELETNAME: **8**, SKIP_SAMPLES: **175**

   This combination has almost the same results as a combination of DBN classifier and FaS feature extraction. We achieved **52 % accuracy**, while parameters were **8947 iteration** and **40 neurons**.

**Summary:**

After many test we find out, that the **DNB classifier** is most accurate, when **Matching Pursuit extraction algorithm** is used.  We tried to set different parameters for **DBN**, but the results were significantly worse. Some setting _did not even get above_ **11 %** and that is a probability of random choice.

### 4.2 Stacked Denoising Autoencoder
This classifier has also **nondeterministic character** so we must repeat the training with the same parameters **5 times** in order to get more accurate results.  Parameters we changed in this test are **number of iterations** and **number of neurons** in network.

**Network configuration:**

   The build of network is on following picture. These parameters are the same for every feature extraction configuration  numRows = **48**, outputNum = **2**, seed = **123**, listenerFreq = **(1/10 * iteration)**. And in every specific extraction algorithm are specified parameters iteration and neuronCount.
![SDA configuration](https://github.com/Pumprdlici/hadej_cislo/blob/finishing-classifying/images/DNB_SDA/SDA.png)
**Feature extraction algorithm:**

* _Matching Pursuit_

   We used this setting: EPOCH_SIZE = **512**, DOWN_SMPL_FACTOR = **8**, SKIP_SAMPLES = **175**

   This combination achieved the best results as we can see in the table below. The optimal parameters we found are **439    iteration** and **21 neurons**.

<table>
<thead><td>Training number</td><td>Total points (of 2050)</td><td>Perfect guess</td><td>Accuracy [%]</td></thead>
<tr><td>1</td><td>1386</td><td>121</td><td>59.02439024390244</td></tr>
<tr><td>2</td><td>1531</td><td>141</td><td>68.78048780487805</td></tr>
<tr><td>3</td><td>1701</td><td>154</td><td>75.64341464341464</td></tr>
<tr><td>4</td><td>1480</td><td>136</td><td>66.34146341463415</td></tr>
<tr><td>5</td><td>1558</td><td>143</td><td>69.7560975609756</td></tr>
</table>

* _Filter and Subsampling_

   We used this setting: EPOCH_SIZE = **512**, DOWN_SMPL_FACTOR = **8**, SKIP_SAMPLES = **175**

   This combination is _better, than every single combination of_ **DNB and specific extraction algorithm**, but 
   it is a little bit _less accurate than_ **SDA and MP algorithm**. The best result we achieved is **68 % accuracy**,    while parameters for SDA were **816 iteration** and **25 neurons**.

* _Wavlet Transformation_

   We used this setting: EPOCH_SIZE: **512**, FEATURE_SIZE: **16**, WAVELETNAME: **8**, SKIP_SAMPLES: **175**

   This combination is more accurate than the previous one, but still _less accurate than SDA with MP algorithm_. 
   We achieved **72 % accuracy**, while parameters were **959 iteration** and **39 neurons**.

**Summary:**

This algorithm _does not have big differences in accuracy_ between combinations of classifier and extraction algorithm, but at the end combination of **Matching Pursuit algorithm** and **Stacked Denoising Autoencoder** _achieved the highest accuracy_ and also its **average accuracy was 66 %**, so it is _above human average accuracy_.
## 5. Conclusion
According to results of tests we can say, that **Stacked Denoisning Autoencoder** in combination with **Matching Pursuit algorithm** is _the most suitable combination for this application_. Even though the average accuracy is not the same as the accuracy of default combination, it is _only 1 % lower_ so we would say it _is not significant difference_. 

Both of new classifying algorithms work with the **accuracy greater than 50 %**. Especially **SDA classifier** works really good with every extraction algorithm we tested and **the combination with MP algorithm is more successful than human**. The **DNB algorithm** work most properly with **MP algorithm**, but still its **average accuracy is lower than human accuracy**.

To sum up we are **satisfied with the accuracy of Stacked Denoisning Autoencoder**, but we thing that with more testing, better parameters could be found that will improve average accuracy.  But with the large number of various settings and their combination, it is almost impossible to test every single one in this project.