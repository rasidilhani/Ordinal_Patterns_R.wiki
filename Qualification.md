@rasika: identify and list the previous steps with due date
Intended presentation: 25 March

Proposed structure:

* Introduction
  - Time series analysis
  - Approaches to time series analysis
  - The Bandt-Pompe approach: its success and its limitations
  - General and specific objectives of your work
* Literature review: which statistical results do we know about features from ordinal patterns? (This will be expanded in the final thesis)
   - Introduction and methodology
      - Data collection
      - Bibliometrix - the tool and basic concepts
      - Identifying topics for the literature review
   - Literature review
* Methodology
  - Definition of time series
  - Time series -> symbols -> histogram (estimator of a probability function) -> Entropy - Complexity
  - The Entropy-Complexity manifold, its boundaries and "areas" according to the literature
  - Asymptotic distribution of the Entropy: initially, focus on the Shannon entropy
    * First step: empirical approach
    * Second step: under the multinomial model for the histogram
    * Third step: incorporating dependence among patterns
    * Very brief summary (results) about other forms of entropy and the Fisher information measure
  - Asymptotic distribution of the complexity
* Survey and analysis of R packages for time series analysis with ordinal patterns (to be extended in the final thesis to other platforms, e.g., Python, Mathematica, and Matlab)
* Results
   * As requested in the other wiki page
* Conclusion

# Presentation structure

* Introduction
  - Approaches to time series analysis
  - The Bandt-Pompe approach: its success and its limitations
  - General and specific objectives of your work
* Literature review: which statistical results do we know about features from ordinal patterns? (This will be expanded in the final thesis)
* Methodology
  - Time series -> sequence of symbols -> histogram (estimator of a probability function) -> Entropy + Complexity
  - The Entropy-Complexity manifold, its boundaries and "areas" according to the literature
  - Asymptotic distribution of the Entropy
    * First step: empirical approach
    * Second step: under the multinomial model for the histogram
    * Third step: incorporating dependence among patterns
    * Very brief summary (results) about other forms of entropy and the Fisher information measure
  - Asymptotic distribution of the complexity
* The StatOrdHxC package; its contents and limitations
* Results
   * As requested in the other wiki page
* Future steps