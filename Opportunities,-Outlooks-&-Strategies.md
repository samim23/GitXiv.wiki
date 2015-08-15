#GitXiv - Opportunities, Outlooks & Strategies

**GitXiv´s mission is to promote collaborative open (computer) science.**

The GitXiv vision and service has managed to relatively quickly capture significant attention from the scientific community and beyond. This points to underlying needs, issues and opportunities. In its current iteration, GitXiv is a useful community and tool but much work remains to be done - towards fully reproducible scientific experiments and collaborative open publishing models.

**This document aims to ignite a discussion about opportunities, outlooks and strategies.**

##Setting a standard
Deploying a GitXiv-like system in existing scientific publishing communities is likely to have a much greater impact than the current independent project/site. Having a respected scientific journals taking up such models, would set "Paper+Code+Data+Links+Discussion" as a de-facto standard. This is a key goal of GitXiv, that we would like to achieve in conjunction with existing institutions. In this context, GitXiv understands itself as a collaborator, consultant and creative outlet for _open science experiments_.

##Creating a Federation
GitXiv has received numerous inquiries from people in disciplines outside of Computer Science: Astronomy, Physics and Biology to name a few. Furthermore, requests have been made for deeper specialisation from within Computer Science. These request have mainly been exploring the option of launching sub-categories for the respective communities, enabling more fine-grained categorisation & discussions and setting custom community policies. While this outlook is very exciting, it does bring up a set of challenges that need to be addressed thoughtfully.

####Defining a model
We propose the notion of a federated/distributed community, as a productive path forward. At its core, this model aims at giving editorial and technological control over specialized GitXiv´s to stakeholders in existing communities. While the open-source nature of GitXiv lowers the barriers for forking the underlying technology, a set of guiding principles has to be defined in order to ensure effective cross-community information exchanges. Ideally, such principles can be equated in a pilot project together with an established scientific institution. 

####Aggregation
A federated system has the potential to yield significant network effects. For such dynamics to fully unfold, a carefully designed information distribution and aggregation scheme has to be baked in at the core of the system. Sensible data standardisation and pragmatic guidelines go along way towards achieving a functioning inter-server and inter-community dialog.

##Open-Direction
A key benefit of federated micro-communities is the ability of deploying "open direction" models, where inputs by community members can shape outcomes directly. This empowers participants and promotes voluntary participation. Balance between editorial oversight and bottom up participation can be set case by case, guided by overarching principles which are defined through openly shared experiences & experiments. Such models have been successfully deployed in communities like Wikipedia and Linux.

##Features & Needs
The GitXiv development has been driven by a "deploy first, extend later" philosophy. While this yields tangible results quickly, many important needs remain unaddressed. Here are some of the key features, that the community has suggested for future iterations of GitXiv:

####Unique Identifier
Using a digital object identifier (DOI) to uniquely identify submissions. Benefits are greater searchability and better signal to noise ratio. The DOIs would be linked to GitXiv URLs and shared across federated instances.

####Versioning
Defining a way to capture the richness of submissions and their iterations is key. It has be proposed to investigate a GIT-like model for this which seems like a possible path to success. Further investigation is required.

####Editorial Oversight
Currently any person can create an account on GitXiv and start posting their findings. This model has the advantage of low entry barriers and supports high-throughput of new research. We do envision scenarios though, where more editorial oversight is necessary. For this we propose a hybrid solution by introducing a "Pending" tab. The pending tab publicly shows submitted papers, that are not yet approved by the editors and lets the community vote.

####Open-Data
All data should be accessible via an open API. Using semantic web standards like RDF or Microformats, alongside lighter options like RSS is a pragmatic choice which is relatively easy implementable. Additionally, the data could regularly be dumped on GitHub.

####Analytics & Visualisation
Having the data available in the open, enables the community to consider the deployment of a range of interesting machine learning techniques for noise reduction, classification and analysis. Furthermore, it enables participants to come up with a variety of data visualisations methods. This is a highly fascinating area for further research.

####Community tools
A core design principle of GitXiv is not to replicate existing channels. Discussions happen at the edge of the network on third party services like github/twitter/facebook/forums/mailing lists. Direct integration of such channels via APIs has to be further investigated.

####Single Sign-in
In the spirit of not replicating existing channels, we propose using the existing infrastructure and enabling users to sign in with Twitter/GitHub IDs. This makes unique user IDs in a federated model achievable. Reliable unique user ID´s are important in the context of trust building.

####Beyond PDFs
PDFs are not a web native format and archaic in many ways. Replacing them with a more sensible format choice like HTML5 is a long term goal. Automatic conversation and partnerships with third party services like "Overleaf" are actively being investigated.

##The Data Problem
For many scientific disciplines, having access to the accompanying data-sets of a research paper and its code, is key to reproduce the scientific findings. While scientists do sporadically publish the data-sets, this is currently far from standard practice. Traditionally, this phenomenon has been primarily a function of data hosting prices. The rapidly falling cost for cloud storages and computational resources are changing the underlying technological fundamentals dramatically though. As an example, hosting 5000 TB of data on Amazon S3 can be as cheap as $0.0100 per GB/m. As such, the missing data problem is more of a cultural issue. Additionally, the following observation can be made:  

Once you have the paper, the code and the data, research is reproducible but not yet “reproduced”. Just as research articles are “reviewed” by an impartial third party, and more so in recent years, an impartial larger community of “kin” (openreview.net), research should be reproduced and thereby verified by an impartial third party, accountable to the larger research community.

---------------------------------------

#Project DeepOverflow
DeepOverflow is the project name for a pragmatic vision:  
**Fully reproducible, highly accessible, modular, collaborative open computer science.**

The project's key goals are:  

- Creating a platform for fully reproducible collaborative open computer science projects.
- Enabling the verification of scientific findings with great speed and convenience.
- Building a “Lego of Intelligent Systems”. Open, Modular, Collaborative and Playful.
- Enabling “remixing” of research and speeding up the pace of discovery & innovation.
- Opening up computer science processes to code illiterate people/disciplines.

While the deepoverflow vision sounds ambitious, our analysis suggest these goals are achievable within highly limited time and budget constraints. Primarily enabled by the power of the collaborative open computer science and declining prices of computational resources.

![deepoverflow](https://i.imgur.com/vfmG437.png "deepoverflow")

####Intelligent Blocks
At the core of DeepOverflow, there is the notion of “Intelligent Blocks”. These are “Lego” like atomic units, containing open computer science libraries and their accompanying data-sets / models. They are prepared to be ready for usage, at the click of a button or API call. Each block runs on a separate, on-demand virtual machine instance. Blocks are highly modular and can be recombined, edited, forked and inspected with great ease.

**Deepoverflow offers 3 standardized abstraction layers for all blocks:**  
1. Code  
2. API  
3. Interface  
![deepoverflow](https://i.imgur.com/1S7bPub.png "deepoverflow")


##1. CODE
The source for the code layer is provided by the collaborative open computer science community. GitXiv has effectively illustrate the wide scope and availability of high quality open research. The power of this continuous stream of open-source libraries lies somewhat dormant though, due to missing standards, missing data, missing processes and accessibility issues.

Deepoverflow established a baseline quality requirement for Code, Data, Documentation, Attributions and Hosting of Research. Every accepted research project is extended by an standardized dockerize/boot/install-script which is published open-source. Converting research papers into “Executable papers”.

##2. API
Deepoverflow provides a API-fication service for collaborative open computer science projects. It defines a standardized, lightweight and flexible API language that is able to capture the exposed inputs/parameters/outputs semantics of the encapsulated libraries. The DeepOverflow APIs are REST-full web-services, agnostic to the underlying libraries language, dependencies and hardware requirements. The API design takes cues from convolutional neural network design theory and aims at enabling inter-library, inter-machine computing and high level abstraction. Each “intelligent block” API exposes the following options to users:

* Hyper-Parameters
* Data (raw or vector space), Model (vector space), Features (vector space), Output (raw)
- Output of every “block”/API are always 3 different outputs, usable as final output, or as input by another block:
    1. block specific raw output, i.e class scores (imagenet object classifier: 1000 probability scores) - usable as final output, or as input by another block.
    2. block/parameter specific vector of final fully connected layer/embedding/vector space, with a dimension D, as given to the block as argument - usable as input by another block.
    3. block specific dimension-reduced/upscaled (pca/t-sne) vector of final fully connected layer/embedding/vector space with a standard DeepOverflow dimension (ie 300) - usable as input by another block.

##Implementation
Each “Intelligent Block” is encapsulated within a separate virtual machine container that can be booted up on-demand. The focus lies on strongly de-coupling processes. This is computationally wasteful but a tradeoff that can be made at the current stage of the Moore's law cost/power equation. We’re not interested in designing the best “production” oriented system, but rather in designing a system optimised for usability, accessibility, experimentation and “play”. There is a strong architectural focus on cloud agnostic solutions, making hosting possible on Amazon, Google, Public Clouds, or even at home.

####Open Intelligent Block Zoo
All “Intelligent Blocks” are browseable in a “open block zoo”. This is a searchable library of available blocks, accompanying metadata (documentation etc.). It is accessible from the web Interface and the API layer. Blocks can be selected/started from the API or the Interface layer.

####Massive open model zoo
The decline in cloud storage prices makes it viable, to create a Massive Open Model/Data Zoo (MOMZ). It utilizes a mix of decentralized and centralized strategies, coupled with strongly enforced standards. The system is open-source/open-data/open-access and supports versioning, in order to not break older code-bases.

##3. INTERFACE
A important piece of the DeepOverflow vision, is the Interface layer. This is a visual, web-based “Lego of Intelligent” System. Open, Modular, Collaborative and Playful. It enables users with or without a technical background to run/create collaborative open computer science projects and experiment. The thinking behind this is inspired by Google & co: Give people a highly useable, useful interfaces in exchange for data, reach and cultural relevance. Involving people from across the scientific spectrum (humanities, arts etc.), will accelerate open computer science, raise education levels and result in highly interesting interdisciplinary experiments.

The following core assumptions are made:

- Interdisciplinary inclusiveness and accessibility are important.
- Usability and Presentation are paramount, not an after-thought.
- There is a strong focus on reusability, sharing and collaboration.
- We will use open web-standards for visualization: HTML5, Web-GL, d3.js etc.
- We do not try to bridge the gap between code (full control & expressiveness) and visual (high level overview, playfulness). IPython notebooks & derivatives get this wrong.
- Instead the design focuses on enabling users to switch between code, API and interface layers easily. Letting each layer do what they do best, not mixing up abstractions.
- The interface layer uses a very clear, iconic visual language, not traditional programming languages paradigms.
- Trust is enforced with "offical" blocks (from universities etc.), diversity with open blocks (from general public).
- The designs focused on connectable layers instead of ipython like cells, strongly enforcing design coherency on a system level. Taking cues from Neural Network design.
- The system is usable for serious computation as well as play.
- Designing with inputs, parameters, outputs and outcomes.

**The following is a blueprint functionality mockup**

![deepoverflow](https://i.imgur.com/Bamg1TU.png "deepoverflow")
![deepoverflow](https://i.imgur.com/Cqc8dZP.png "deepoverflow")
