# Catch up with the theory

# Urgent

* Read the literature carefully
* Make a report with the following
   * Produce a sequence of 100 observations from any model
   * By hand:
      * Compute their OPs with *D=3*; use letters
      * Obtain the histogram
      * Compute the permutation entropy and statistical complexity
      * Obtain the confidence interval of *H* without and with temporal dependence
      * Obtain the confidence interval of *C*
      * Repeat with the same histogram, but assuming that you had 1000 and 10000 observations
      * Discuss

# For the end of January

   * Select two time series from the bearing fault data that appear quite different in the *H*x*C* plane
   * Draw their points with their confidence intervals
   * Subset each time series in "small" disjoint pieces and compute their points with confidence intervals
   * Overlap the results

# For the end of March

* Analyse the R packages that compute *H* and/or *C*. Include those that are not in CRAN. Check what they provide and any restrictions. Assess the quality of their documentation.
* Collect all the literature that has cited the paper by Bandt & Pompe (2002)
* Select those that make their data available, either directly or by reference that works
   * Are the data in the form of a time series? If yes,
   * Do the data require additional processing? If no,
* Download the data
* Check if their conclusions hold after adding confidence intervals for *H* and *C*

# For 11 February 2025

* The Introduction through Grammarly or any other spell/grammar checker
* Make it flow logically, and concatenate the ideas
* In the repo
* The tasks for the end of January

# General Original objective

* Define a database of time series for clustering, i.e., finding similar time series.
* Extract all the features we know from their Bandt & Pompe symbolization (Shannon, Tsallis and Renyi entropies, Fisher information measure, complexities, and the available confidence intervals)
* Use those features for time series clustering
* Study regression techniques because they might be useful for this task

# Meeting 14 July 2025

* The BibTeX file still has errors, e.g., "Sar" instead of "{SAR}", and a single dash between pages
* Why are you citing conference papers when there are more complete journal articles, e.g., Chagas2020a?
* Your references must be consistent. Either use full names or abbreviated forms (preferred).
* Review the Central Limit Theorem and the Law of Large Numbers (the two main theorems about asymptotic properties).

# Meeting 20 August 2025

* Create a benchmark for time series clustering using simulated data, e.g.,:
   * Different ARMA models (series lengths, parameters)
   * "Addition" of deterministic chaos
   * **For 27 August**, Rasika will propose the parametric space of the simulation study. Based on your previous experience, e.g., you know that very long time series are problematic; also, you have an idea of the length of the time series we want to analyse. 
   * Rasika must report details about the ECG datasets she has found. Are these data already clustered/classified in the literature?
   * Rasika must always bring validated quality references and citations.
   * Rasika will bring another possible dataset for clustering/classification
   * Rasika will browse carefully timeseriesclassification.com 

# Meeting on 22 October 2025

Rasika needs to bring these completed tasks on 29th October
 
* Ordinal Pattern Analysis
  * Select appropriate embedding dimension and time delay for computing ordinal patterns of each time series.
  * Compute the histogram of ordinal patterns.

* Entropy–Complexity Plane Analysis
  * Calculate the Shannon entropy and statistical complexity for each time series.
  * Plot all time series as individual points in the entropy–complexity plane.
  * Identify and highlight the median entropy and complexity point in the plane (median of each data set).

* Entropy Measure
  * compute:
    * Shannon entropy
    * Jensen–Shannon distance
    * Statistical complexity
  * Additionally, compute:
    * Other types of entropy (e.g., Rényi entropy, Tsallis entropy, Fisher information measure)
    * Other forms of disequilibrium and complexity

* Visualization and Clustering
  * Plot all computed entropy–complexity pairs for each time series in the entropy–complexity plane.
  * Analyze the distribution of points to identify clusters among time series.

# Meeting on the 4th November

Rasika needs to bring these completed tasks on 12th November

* Model Selection:
  * Select three representative ARMA model cases — two extreme cases located far apart and one central case — based on their positions in the previously         
    obtained entropy–complexity (H–C) plane.

* Time Series Simulation:
  * For each selected model, generate time series data with lengths of 5,000 and 10,000 observations. Perform 100 independent replications for each time   
    series length to ensure statistical reliability.

* Entropy and Complexity Computation:
  * Compute the Shannon entropy and corresponding statistical complexity for each simulated time series.
  * Repeat the process as was done in the previous week's task.
  
* Additional Task- Model Classification via Heat Map:
  * Generate a heat map representation of the computed entropy–complexity values (using Shannon entropy) to visualize and classify the ARMA models.
    The heat map should illustrate how different models cluster or diverge in the entropy–complexity plane, enabling the identification of distinct  
    dynamical regimes or model families.
    Regions of higher density in the heat map will correspond to areas where models exhibit similar complexity and randomness properties, facilitating    
    comparative interpretation of model behavior.
