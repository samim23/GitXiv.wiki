_Feel free to edit this page and add your comments at the bottom._

**The GitXiv experiment started with a few base assumptions:**  

1. Science is a team sport.  
2. Scientific results must be reproducible and publicly accessible for network effects to unfold fully.  
3. A open community of researchers, exchanging ideas is more valuable then a silo/blackbox culture.  

GitXiv is a platform to highlight both established and new work. A forum to share & discuss research, that tries to live up to the scientific standard of full reproducibility. What constitutes a definition of "fully reproducible research" is a matter of ongoing debate. GitXiv aims to proactively contribute to this discussion, towards a working definition, worthy of the name "collaborative open computer science".

A core principle of GitXiv is to only publish work where the academic article is freely available online (preferably arXiv, but mainly just not behind a pay wall), as well as the implementation/code (preferably GitHub, or other Git hosts) and accompanying data. We believe science is a team sport, where collaborators, but also competitors should work hand in hand.

Naturally, there are many unresolved issues and questions that GitXiv´s model raises. We invite the community to explore these collaboratively.

**Cases**<br/><br/>
**A. complementary papers where some code on GitHub refers to one of them, but the code could just as well (with some minor changes perhaps) be used to implement the other paper ?**<br/>
<br/>
Unsure yet what to do here. As of now "papers" are the primary starting point, all other pieces of information are connected to (links, code, comments, etc). We might find a workable way to have a higher level entity, ie with the [Autoencoding Variational Bayes-post](http://gitxiv.com/posts/HLWGLLZALt8ZCLp6m/auto-encoding-variational-bayes) which refers to the work by [Kingma & Welling 2014](http://arxiv.org/abs/1312.6114), there's another related implementation by [Rezende et al 2014](http://arxiv.org/abs/1401.4082).<br/>
Should we here include the Rezende paper only if their <i>exact</i> code is available online, or are the implementations on GitHub made by [Joost van Amersfoort](https://github.com/y0ast/Variational-Autoencoder) or [Ajay Talati](https://github.com/AjayTalati/VAE-Torch) enough? Even though they in turn specifically refer to the Kingma & Welling paper only, and also <i>are</i> different in some important regards to the Rezende et al Paper ?<br/>
<br/>
**B. papers which code is online, but the underlying data used for its evaluation might be "restricted access" (ie can be requested by accredited researchers only), "costly" (ie the dataset has to be bought), or in some cases just not available at all ?**<br/>
<br/>
One easy way to solve this on a technical level is just by having special tags or categories for such "partial" replicatable research, but of course this doesnt solve the underlying problem of the research still not being fully verifiable.