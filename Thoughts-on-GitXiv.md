# Initial Thoughts by [Samim](http://twitter.com/samim)
Feel free to edit this page and add your comments at the bottom.

##Goals
The goal of GitXiv is to promote **Collaborative Open Computer Science**.
- Motivate more researchers to share their code & data together with their articles, setting this as the de facto standard. This makes scientific findings replicable, strengthen objectivity, as well as increase the pace of discovery and innovation. 
- Embrace public education & participation to raise the general quality of debate and Promote trends that oppose tendencies towards patenting and privatisation.

##Direction
- GitXiv is Open-Source and invites anybody to participate in its development.
- Further more, the aim is to establish an “open direction” model, where direction decisions are made collaboratively. This model can work well in the limited context of a hyper niche community.
- We are not optimising for user-growth or data-mining users.

##Curation
- A trade off that user generated content sites have to make, is between "high entropy, dynamic information flow" VS "low entropy, static information store".
- GitXiv is not aiming at creating a flawless archive, it is closer to a dynamic flow.
- The down sides of this model are imperfect syntaxes, duplicates, low resolution categorisation.
- The benefits are support of high through-put, ease of use for users and greater public participation.
- Signal to noise issues can be addressed down the line with machine learning, collaborative filtering and *follower* approaches.
- One of the core ideas is not to create copies of channels which already work well, ie. github and arxiv.

##Namespace
- The namespace (categories) is directly shaped by the community. Request can be made via Github issues and peer-reviewed/discussed there.
- The primary namespace is based on widely agreed on terms for techniques used in open computer science.
- GitXiv opts for a relatively shallow, but manageable namespace convention. 
- GitXiv invites people to fork the project for further specialisation. As a GitXiv of GitXiv´s is a solvable aggregation problem.
 
##Design 
- GitXiv design is optimising for collaborative discovery and empathic communication.  
- *Knowing who to ask about a problem is more important then remembering where to find something.*

`Real challenge: instead of seeing empathy as a personal virtue, design a medium that engenders empathy by default. Empathy results from seeing and understanding the larger system that you and others are embedded in, seeing WHY others act as they do. A medium can show context and connections. Without context, you assume ill intentions in others. With context, you can think systemically.` - [Bret Victor](http://worrydream.com/) - [source](https://twitter.com/worrydream/status/620006734757691392)

# On Curation and Provenance. by [Neil Lawrence](http://inverseprobability.com)

Congrats on a great system! 

One worry I have is about the amount of material being generated. In machine learning as the community grows the volume of material on ArXiv is just not digestible. I also worry that a lot of the material is effectively 'noise'. However, it is quite clear that the current system of review has severe problems. Perhaps this split is what you are characterising as dynamic and high entropy and static and low entropy. However, I think that's a false dichotomy, there is a continuum of solutions and neither of those two extremes is appropriate. Further, what is appropriate for one person is not appropriate for another. When I first went to NIPS I got a lot out of every paper I read because it was all new to me. However, when I go now I learn much less from the papers, and a lot more from talking to people who's work I enjoy (often away from the poster session!). They tell me what the best bits are and where the innovation is. They also tell me about interesting ideas they've seen from others and what the cool bits were. This form of curation is fairly informal, it's a little like following people on twitter or reading their blog. It's also personal. And it involves getting interesting people to express their opinion. Unfortunately some of the most interesting people are also the busiest, so incentivising them is also important. 

# Reply to Neil. by [Roelof (graphific)](http://twitter.com/graphific)

Thanks Neil for your thoughtful reply. The initial goal of GitXiv is (at least in part) to capture exactly that large amount of noise. The challenge here is of course to channel the noise towards a spot where it can be made digestible, collectively discussed and processed. We hope that's one thing GitXiv could be. Funny enough Machine Learning might help us here, with ideas as simply indexing the arxiv papers by LDA, or making them searchable and clusterable by indexing them through skip-gram paragraph vectors. 
In my humble opinion, real data will always be "noisy". Data = noise, and that's exactly the value of it -  something I repeatedly keep on telling my clients in my work as data-sci consultant. Making it more managable? yes. But what might be "noise" for one person, might be a real treasure for another.

Your experience of learning more from people at NIPS, instead of the papers presented, undoubtedly has much to do with the fact that most papers appear ahead of conferences or journals at arxiv, a really good thing if you ask me! We hope that GitXiv can also play a role in this: Interesting people to express their opinion, discussing the "cool bits" of particular papers, but also very important: lessening the distance between articles and code, which I believe is, together with releasing the underlying data (sets), fundamental to open science. Exciting times!

# Noise reduction. by [Samim](http://twitter.com/samim)
Neil´s post is great food for thought. While it processes, here is a list of useful noise reduction tools, which GitXiv currently offers: [Link](https://github.com/samim23/GitXiv/wiki/Noise-Reduction)

# Further thoughts by [Neil](http://inverseprobability.com)

### Pre-publication

I think pre-publication has positives and negatives.

#### The Good

In the early days, I felt it was all good. Why? Because I feel there are problems with standard peer review processes. In particular reviewers seem to be more concerned by their role as gate-keepers than by their role as space-curators. The gate-keeper role is the role that ensures that work of lower technical quality doesn't enter (think door-man or bouncer in a night club). But the space-curator role is the one that ensures the space is filled with interesting and relevant pieces of work (think museum or art gallery curator). Both roles are important but it is easier to tell when you are doing the first one, so I think people focus more on that. This means that the technical bar becomes too high and the ideas bar too low. Pre-publication ensured that these really cool ideas get published and aren't delayed by 'bouncers', who don't have a broad understanding of the field and its objectives.

#### The Bad

However, now that the field has become a centre of media focus we are seeing results pre-published that are incorrect or misleading. [We are seeing attention drawn to these results by press releases from companies, and reports that claim major breakthroughs](http://inverseprobability.com/2015/06/12/ai-cheating-scandal/) (particularly in the media-friendly domain of vision ... and I mean media-friendly because pictures are nice to look at, so they work well in the news). These results are also being promoted in social media. They are distorting the scientific process by introducing a celebrity-culture. This is particularly damaging to a growing field because if incomers only focus on what the celebrities are saying, they are missing a large section of the picture. There would also seem to be an incentive to flood the system with more and more results because this makes your papers more likely to be read. 

### The Subjectivity of the Experience

Another major feature of review that emerged for me in the recent NIPS process was the extent to which reviewer opinion is subjective. In the [reviewer calibration model](http://inverseprobability.com/2014/08/02/reviewer-calibration-for-nips/) the dominant component of the model in explaining score variation was subjectivity of the reviewer. I've been meaning to analyse this further with Corinna as part of our write up, but haven't finalised it yet. Apologies, it's me that's delaying things here. I started by being horrified by the level of subjectivity in reviewing, but then realised that it's a natural thing. Different people want to read different things and the very terms 'originality' and 'significance' are subjective. In the night-club/museum analogy that's been developing above this reflects the fact that some people want different experiences depending on what their interests are. However, at the same time, I love the NIPS community because it's so diverse! It may be difficult to keep all these characteristics as the community grows, particularly with the success of deep learning, but great tools like GitXiv could be one way of doing it!

# On subjectivity & experience design. by [Samim](http://twitter.com/samim)
![models](https://i.imgur.com/cm3q8RO.jpg)

# Things to look at [from Titus](http://ivory.idyll.org/blog/)

* [Selected Papers network](https://selectedpapers.net/) (see [publication on basic idea](http://www.ncbi.nlm.nih.gov/pubmed/22291635))

# A virtuous cycle by [Samim](http://twitter.com/samim)
![models](https://i.imgur.com/gRCMLl2.jpg)

# Suggestions to fix the flaw of pre-publication model. By [Jianbo Ye](http://www.personal.psu.edu/jxy198/)
Pre-publication model (like arXiv or GitXiv) certainly can be very useful if (1) it can draw enough efforts from community (2) papers (as well as surrounding work including codes, etc.) are throughly discussed and reviewed openly. However, I find it contradicts the fact that existing publication models already consume a lot community resources. Researchers already have a lot papers to review (if not in each season), reviewers lack incentives to provide extra comments to pre-publication model.

One way that I think it deserves explorations is collaboration between conventional publication models (mainly CS conferences) and emerging pre-publication models (say, arXiv). For example, a double-blind conference like NIPS will accept submissions from open research at arXiv, subject to the condition that reviews, meta-reviews and rebuttals appear along with the manuscript at arXiv after the reviewing period (no matter the paper got accepted or rejected). In such way, the community resources that already sit in conventional publication models can be reused by pre-publication models. The manuscript that gets rejected from one conference will have to address the main concerns publicly available at arXiv before resending to a new conference. Unfair or unjustified reviews could be criticized thereafter openly if the work draws enough interests from community after being public, hence helping high quality or impactful work to be accepted in the future. 

Comparing to decentralized open model like ICLR, arXiv acts as a data center of research work and archives valuable discussions. It is like a commercial exhibition where new products get released firstly, comments are collected, while their qualities are throughly evaluated and certified by individual expert agents (CS conferences). Integrated with the inputs from academia, pre-publication models can avoid certain flaws that Neil has mentioned before. 


# Reply to Jianbo Ye. by [Samim](http://twitter.com/samim)
Have you had the chance to read Neils latest blog post on the topic?
http://inverseprobability.com/2015/08/03/Responding-to-Reviewer-Comments/

Generally speaking, i´m personally even more interested by the bigger picture. Questions like: how to raise global education levels dramatically, increase awareness of inter-connectedness, promote open knowledge exchange and oppose growing privatisation and patenting trends. I see the success of such ideas as key ingredient, to solve any number of pressing global problems. 

Our vision statement is informed by these big ideas. Realistically achieving these goals in one generation, forces us to think outside of the box quite a bit. True interdisciplinary thinking might get us a long way - respectfully including approaches from science & academia, industry, hacking, communication and social engineering.

As i posted on the wiki, empathic communities are a topic of great interest in this context. I arrive at this notion by first principles thinking.
Empathy defined as "the ability to see one self embedded in a greater system, and act accordingly". 
Designing systems where the objective function is increasing empathy in humans is a great cause, i wish more people would seek to solve.