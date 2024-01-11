This is a quick checklist in terms of content, writing, and formatting before submitting the paper for review. Details matter! 

## Content
- **Sections** 
  - Include all sections: Title, Abstract, Introduction, Related work, Methodology, Theory, Experiments, Conclusion/Discussion
  - Use the right portion: Introduction/Related work (~20%), Methodology (~20%), Theory (~25%), Experiments (~25%), Conclusion (~5%)
- **Summary** 
  - Summarize the main contributions in the introduction with ``\itemize`` 
  - Touch upon contribution to (1) research area, (2) techniques, (3) theory, and (4)applications
  - Use numbers to highlight the significance of the contributions
- **Citations**
  - Search [Google Scholar](https://scholar.google.com/) with *keywords* and *cited by* to find related papers
  - Include papers from your (potential) reviewers
  - Reduce self-citation
- **Math**
  - Define all the mathematical symbols
  - Specify the dimensions of the variables (scalar, vector, matrix or tensor)
  - Check the correctness of the proofs
  - Simplify notations and avoid introducing unnecessary symbols/equations
## Writing
- **Introduction**
  - Motivate the problem (Why is your research important)
  - Explain the problem (What is your research problem)
  - Discuss the state of the art with citations (What has been done prior to your work)
  - Specify the fundamental challenges (Why prior work still does not solve the problem)
  - Summarize your solution (How does your solution address the challenges)
- **Related Work**
  - Group the related work by topics with ``\paragraph``
  - Highlight the connection between your work and the citation
  - Specify how your work is different/novel from the citation
- **Methodology**
  - Define the problem rigorously
  - Specify what is the input and output
  - Include a figure to explain the high-level idea  
  - Explain the high-level idea and zoom-in in on each component
- **Theory**
  - Arrange theoretical results into Theorem, Lemma and Corollary
  - Use ``amsthm`` package for defining theorem environments
  - Provide an informal summary of the theorem before the actual math
  - Sketch high-level ideas of the proof
- **Experiment**
  - Specify the dataset details and experiment setup
  - List all the baselines with references
  - Write a paragraph for each table or figure to explain the findings
## Formatting
- **Length**
  - Put only one main idea per paragraph
  - Summarize the main idea in the beginning sentence of the paragraph 
  - Aim for 3-5 sentences per paragraph
  - Use ``\paragraph`` command to highlight the key words 
- **Text**
  - Use simple sentences with fewer compounds/clauses. 
  - Remove orphans (a lone word/few words at the last line of a paragraph)
- **Tables**
  - Use ``booktabs`` package to format the table 
  - Refer to [blog post](https://lazyscientist.wordpress.com/2021/07/23/make-better-tables-in-latex-using-booktabs/) for examples of making better tables in LaTex
  - Boldface the numbers with the best performance 
- **Figures**
  - Have clear legends, axis labels and units
  - Add a detailed caption, explain the content and the conclusion of the figure  
  - Make sure the figures are self-explanatory (readers can understand the figure without referring to the text)
  - Use a consistent color palette and different line styles (readers can understand the figure when printing out in black/white)
  - Enlarge the label/legend font size to be similar to the text size
  - Include figures as eps or pdf files for better resolution 

- **References**
  - Use [Google scholar](https://scholar.google.com/) citation export for BibTex file
  - If a paper is published in a peer-reviewed venue, cite the published version instead of the arxiv version
  - Use ``\label`` with ``\ref`` for cross-reference of figures/tables
  - Use ``\label`` with ``\eqref`` for cross-reference of equations 



