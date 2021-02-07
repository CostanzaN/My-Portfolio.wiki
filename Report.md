## Predicting Credit Card default
The aim of this project is to test the predictive power of the logistic regression model applied to a dataset containing variables related to credit card default.

### Introduction

Credit Card default is a phenomenon which has been for a while under the spotlight. Especially in US, where consumer debt still plays a relevant percentage of the average American household. 
Even though according to FED at the end of 2019 the Delinquency rate for Credit Card was only 2.61%, after having reached its peak in 2009 (6.77%), it started to slowly but steady increasing again since 2014.
The effort from the research to determine a model to assess the probability of credit card default, relies on the economic concepts of information asymmetry and its financial consequences in terms of risk assessment and the related provisions needed.  Especially after the financial crisis, credit institutions had to put in place every tool available to assess, as close as possible, all the potential risks, with special focus on credit risk.
In this context the application of algorithms based on predictive models such as logistic regression, decision trees and artificial neural networks used for machine learning have found their way in supporting decision making and risk assessment process.

### Dataset

The dataset has been retrieved from [UCI – Machine learning repository website](https://archive.ics.uci.edu/ml/datasets/default+of+credit+card+clients#)
It consists of 30.000 records and 24 attributes (+1 row ID). There are no missing values. Data have been collected for the period between April(n-5) and September (n) 2005.
Looking at the structure of the dataset and at the variables, it is possible to observe some inconsistencies between the variable definitions provided by the website and the actual data observed.
The variable MARRIAGE, according to the definition above, should be equal to either 1,2 or 3. While looking at the data it can be seen that also observation with 0 are present.
Same occurred for the variable PAY_0, for which the value -2 is not defined 

As these values cannot be defined and considering the sample size, it is decided to remove these rows.
After sub-setting, the final sample size is 27241 obs.
We can see than in the dataset, the number of observations which defaulted are 6636, while 23364 did not default.

We can also observe than the gender of the majority is female
Moreover, as previously stated, the data type is integer for every variable, however there are some categorical variables for which the datatype needs to be modified from integer to factor.

The dataset has been divided in two subsets: 80% of the observations have been included in the train data, while the rest on the test data.
The idea behind this is that the model is going to be run with the train dataset and then its “goodness of fit” is going to be tested on the test dataset.

##Methodology

Logistic regression, also known as logit model, is a statistical tool which is able to model binary dependent variable. Once the parameters have been estimated this model gives as output the probability that event 1 occurs over the probability that event 0 occurs, this is known as log odds. 
The model is defined as follow:

Y*= ln(p/(1-p))= B0+B1X1(t-y)+B2X2(t-y)+…+BKXK(t-y)+ e

In this context, the dependent variable is default.payment.next.month while other selected attributes are going to be used as independent variables, in order to identify which of them is actually significant.

After some attempts, from the summary table we can see that the variables which proved to be significant in predicting the probability of default are the following:

-	LIMIT_BAL, significant at >99%, the coefficient is negative meaning that as Limit balance increase, the Log Odds of the probability of default decrease.
-	SEX. Significant at 99%, coefficient is quite large and negative. This as well suggests that being female, the log odds of the probability of defaulting decrease compared to be a male. 
-	MARRIAGE: Married status is the baseline, hence being single (MARRIAGE=2) compared to being married has a decreasing effect in the log odds of the probability of default. 
-	PAY_0: baseline is “paid on time”, as the number of payment’s month increase, increase also the log odds of the probability of default. PAY_00 is considered to be as there is not data available about previous month as that is the first month, hence in this case, the log odds of the probability of default decreases
-	BILL_AMT1, significant at 95%, as the bill statement for the first month increases, the log odds of the probability of default decreases.
-	BILL_AMT2, significant at >99%, as the bill statement for the second month increases, the log odds of the probability of default increases.
-	PAY_AMT1, significant at >99%, as the bill statement for the second month increases, the log odds of the probability of default decreases.
-	PAY_AMT2, significant at >99%, as the bill statement for the second month increases, the log odds of the probability of default decreases.

The model accuracy obtained is equal to 81.5%; this has been determined applying the model to the test data, to see whether the model could correctly predict default of not.
##Findings

According to our findings it is possible to identify some variables that can predict the impact in likelihood of default for the next month. 
In particular, it is interesting to see that for 1 unit increase in amount of credit granted, it is  expected a decrease of -2.76  in the expected log odds of default for the next month, given that all the other variables in the model are held constant. It is also interesting to notice that, according to these results, the log odds of default increases for being male compared to female, and for single compared to married people. The model’s accuracy scored is at 81,5%, which is considered to be a good result.

## Bibliography
     
A, A., Venkatesh, A. and Gracia, S. (2016) ‘Prediction of Credit-Card Defaulters: A Comparative Study on Performance of Classifiers’, International Journal of Computer Applications, 145(7), pp. 36–41. doi: 10.5120/ijca2016910702.
Ma, Y. (2020) ‘Prediction of Default Probability of Credit-Card Bills’, Open Journal of Business and Management, 08, pp. 231–244. doi: 10.4236/ojbm.2020.81014.
Yeh, I. C., & Lien, C. H. (2009). ‘The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients’. Expert Systems with Applications, 36(2), 2473-2480.
Sharma, S. and Mehra, V. (2018) Default Payment Analysis of Credit Card Clients. doi: 10.13140/RG.2.2.31307.28967.


