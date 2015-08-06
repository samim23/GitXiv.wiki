_This is an open debate. Feel free to edit this page and add your comments at the bottom._

**The GitXiv experiment started with a few base assumptions:**  

1. Science is a team sport. Collaborators & competitors should work hand in hand.
2. Scientific results must be reproducible and publicly accessible to be sure of a research its scientific merit.
3. Scientific results must be reproducible and publicly accessible for network effects to fully unfold.   
4. A open community of researchers exchanging ideas accelerates the innovation/knowledge cycle.

GitXiv is a platform to highlight both established and new work. A forum to share & discuss research, that tries to live up to the scientific standard of full reproducibility. What constitutes a definition of "fully reproducible research" is a matter of ongoing debate. GitXiv aims to proactively contribute to this discussion, towards a working definition.

A core principle of GitXiv is to only publish work where the academic article is freely available online (preferably arXiv, but mainly just not behind a pay wall), as well as the implementation/code (preferably GitHub, or other Git hosts) and accompanying data.

Naturally, there are many unresolved issues and questions that GitXiv´s model raises. We invite the community to explore these collaboratively.

##Cases

**1. Open-Source code refers to one research paper only, but could be used (with minor changes) to implement a related paper as well.**  

This is part of an ongoing discussion. As of now "papers" are the primary starting point, where all other pieces of information are connected to (links, code, comments, etc). We might find a workable way to have a higher level entity, ie with the [Autoencoding Variational Bayes-post](http://gitxiv.com/posts/HLWGLLZALt8ZCLp6m/auto-encoding-variational-bayes) which refers to the work by [Kingma & Welling 2014](http://arxiv.org/abs/1312.6114), but where there another related implementation by [Rezende et al 2014](http://arxiv.org/abs/1401.4082) as well.  

Should we here include the Rezende paper only if their <i>exact</i> code is available online, or are the implementations on GitHub made by [Joost van Amersfoort](https://github.com/y0ast/Variational-Autoencoder) or [Ajay Talati](https://github.com/AjayTalati/VAE-Torch) enough? Even though they in turn specifically refer to the Kingma & Welling paper only, and also <i>are</i> different in some important regards to the Rezende et al Paper ?

**2. Paper & Code are online, but underlying data used for its evaluation is "restricted access" (ie can be requested by accredited researchers only), "costly" (ie the dataset has to be bought), or in some cases just not available at all**  

One way to solve this on a technical level could be by having special tags or categories for such "partial" replicatable research, but of course this does not solve the underlying problem of the research in question still not being fully verifiable.