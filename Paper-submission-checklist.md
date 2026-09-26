This is a quick checklist in terms of content, writing, and formatting before submitting the paper for review. Details matter! 

## Content
- **Sections** 
  - Include all sections: Title, Abstract, Introduction, Related Work, Methodology, Theory, Experiments, Conclusion/Discussion
  - Use the right portion: Introduction/Related work (~20%), Methodology (~20%), Theory (~25%), Experiments (~25%), Conclusion and Discussion (~5%)
- **Summary** 
  - Summarize the main contributions in the introduction with ``\itemize`` 
  - Your contributions can include (1) new research areas, (2) novel algorithms or models, (3) insightful theory, and (4) impactful applications
  - Use numbers to highlight the significance of the contributions. For example, improve the state-of-the-art accuracy by 20%.
- **Citations**
  - Search [Google Scholar](https://scholar.google.com/) with *keywords* and *cited by* to find related papers
  - Include papers from relevant journals and conferences, as well as your (potential) reviewers
  - Reduce self-citation or violate anonymity in submissions
- **Math**
  - Define all the mathematical symbols used in the paper precisely
  - Specify the dimensions of the variables (scalar, vector, matrix or tensor), for example, $X\in \mathbb{R}^{N\times D}$.
  - Check the correctness of the proofs, ask your peers to double-check  
  - Simplify notations and avoid introducing unnecessary symbols/equations
- **Grammar**
  - Overleaf integrates [Writefull](https://www.overleaf.com/learn/how-to/Writefull_integration) to suggest possible error.
  - Use automatic tools such as [GPT](https://chatgpt.com/) or [Grammarly](https://www.grammarly.com/) to correct writing errors. 
- **Figures/Tables**
  - Refer to [Paper Visualization Code](https://colab.research.google.com/drive/1ZmIhLVfxbj6ATIBg97RBJhFNs-6QWrik#scrollTo=G9OXgSZTPBoQ) for examples of better figures
  - Use [Matplotlib Figure Guide](https://github.com/jbmouret/matplotlib_for_papers) for creating publication quality figures
  - Add a detailed caption for all figures and tables, summarize the content first with boldfaced text, followed by detailed description.  
  - Make sure all figures and tables are self-explanatory (readers can understand the figure without referring to the text)
- **Supplemental Material**
  - Make sure your submitted codebase is anonymized, containing no direct reference to nautilus, roselab or other servers, no names of authors and no credentials
  - Refer to [toolkit](https://gist.github.com/ZihaoZhou/6698b145d10c3c156490288eda33db7f) for automated checking of git repo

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
  - Explain the high-level idea first and then zoom-in to the details of each component
- **Theory**
  - Arrange theoretical results into Theorem, Lemma and Corollary
  - Defer the mathematical derivations to the appendix 
  - Provide an informal summary of the theorem before the actual theoretical statements
  - Sketch high-level ideas of the proof if the proof technique is novel
- **Experiment**
  - Specify the dataset details and experiment setup
  - List all the baselines with references
  - Write a separate paragraph for each table or figure to explain the findings

## Formatting
- **Length**
  - Put only one main idea per paragraph
  - Summarize the main idea in the openning sentence of the paragraph 
  - Keep your paragraph concise, aim for 3-5 sentences or 6-10 lines per paragraph
  - Use ``\paragraph`` command to highlight the keywords 
- **Text**
  - Use simple sentences with fewer compounds/clauses
  - Avoid long sentences with complex logic 
  - Remove orphans in a paragraph (a lone word/few words at the last line of a paragraph)
  - Improve your writing using [Notes for Writing](https://www.cs.ubc.ca/~schmidtm/Courses/Notes/writing.pdf)
- **Math**
  - Use ``amsthm`` package for defining theorem environments
  - Use macros to simplify the mathematical writing. Refer to [ICLR template](https://github.com/ICLR/Master-Template/tree/master/iclr2021) ``math_commands.tex`` for examples.
  - Differentiate between symbols with bold font, italic font, superscript, subscript, etc
- **Tables**
  - Use ``booktabs`` package to format the table 
  - Refer to [blog post](https://lazyscientist.wordpress.com/2021/07/23/make-better-tables-in-latex-using-booktabs/) for examples of making better tables in LaTex
  - Boldface the numbers with the best performance 
  - Use ``\uparrow`` or ``downarrow`` to indicate whether higher or lower indicates better performance
- **Figures**
  - Have clear legends, axis labels and units
  - Enlarge the font size of labels and legends to be at least the same as the text size
  - Use a consistent color palette and different line styles (readers can understand the figure when printing out in black/white)
  - Include figures as eps or pdf files for better resolution 

- **References**
  - Use [Google scholar](https://scholar.google.com/) citation export for BibTex file
  - If a paper is published in a peer-reviewed venue, cite the published version instead of the arxiv version
  - Use ``\label`` with ``\ref`` for cross-reference of figures/tables
  - Use ``\label`` with ``\eqref`` for cross-reference of equations 

## AI Assistance 
- **Usage**
  - Use of AI tools for editing and polishing is allowed 
  - You should still be the one writing the key messages 
  - Watch out for hallucinated references and facts
- **Disclosure**
  - Follow the conference policy for AI use disclosure
  - If there is no requirement, you should always disclose your AI use
  - Human creativity becomes especially precious in the AI era


