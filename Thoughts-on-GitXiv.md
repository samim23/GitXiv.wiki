# Initial Thoughts by [Samim](http://twitter.com/samim)

##Goals
The goal of GitXiv is to promote **Collaborative Open Computer Science**.
- Motivate more researchers to share their code together with their articles, setting this as the de facto standard. This makes scientific findings replicable, strengthen scientific objectivity, as well as increase the pace of discovery and innovation. 
- Embrace public education & participation to raise the general quality of debate and Promote trends that oppose tendencies towards patenting and privatisation.

##Direction
- GitXiv is Open-Source and invites anybody to participate in its development.
- Further more, the aim is to establish an “open direction” model, where direction decisions are made collaboratively. This model can work well in the limited context of a hyper niche community.
- We are not optimising for user-growth or data-mining users.

##Curation
- A trade off that user generated content sites have to make, is between "high entropy, dynamic information flow" VS "low entropy, static information store".
- GitXiv is not aiming at creating a flawless archive, it is closer to a dynamic flow.
- The down sides of this model are in-perfect syntaxes, duplicates, low resolution categorisation.
- The benefits are support of high through-put, ease of use for users and greater public participation.
- Signal to noise issues can be addressed down the line with machine learning, collaborative filtering and *follower* approaches.

##Namespace
- The namespace (categories) is directly shaped by the community. Request can be made via Github issues and peer-reviewed/discussed there.
- The primary namespace is based on widely agreed on terms for techniques used in open computer science.
- GitXiv opts for a relatively shallow, but manageable namespace convention. 
- GitXiv invites people to fork the project for further specialisation. As a GitXiv of GitXiv´s is a solvable aggregation problem.
 
##Design 
- GitXiv design is optimising for collaborative discovery and empathic communication.  
- *Knowing who to ask about a problem is more important then remembering where to find something.*

`Real challenge: instead of seeing empathy as a personal virtue, design a medium that engenders empathy by default. Empathy results from seeing and understanding the larger system that you and others are embedded in, seeing WHY others act as they do. A medium can show context and connections. Without context, you assume ill intentions in others. With context, you can think systemically.` - [Bret Victor](http://worrydream.com/) - [source](https://twitter.com/worrydream/status/620006734757691392)

# On Curation and Provenance by [Neil Lawrence](http://inverseprobability.com)

Congrats on a great system! 

One worry I have is about the amount of material being generated. In machine learning as the community grows the volume of material on ArXiv is just not digestible. I also worry that a lot of the material is effectively 'noise'. However, it is quite clear that the current system of review has severe problems. Perhaps this split is what you are characterising as dynamic and high entropy and static and low entropy. However, I think that's a false dichotomy, there is a continuum of solutions and neither of those two extremes is appropriate. Further, what is appropriate for one person is not appropriate for another. When I first went to NIPS I got a lot out of every paper I read because it was all new to me. However, when I go now I learn much less from the papers, and a lot more from talking to people who's work I enjoy (often away from the poster session!). They tell me what the best bits are and where the innovation is. They also tell me about interesting ideas they've seen from others and what the cool bits were. This form of curation is fairly informal, it's a little like following people on twitter or reading their blog. It's also personal. And it involves getting interesting people to express their opinion. Unfortunately some of the most interesting people are also the busiest, so incentivising them is also important. 

# Reply to Neil by [Roelof (graphific)](http://twitter.com/graphific)

Thanks Neil for your thoughtful reply. The initial goal of GitXiv is (at least in part) to capture exactly that large amount of noise. The challenge here is of course to channel the noise towards a spot where it can be made digestible, collectively discussed and processed. We hope that's one thing GitXiv could be. Funny enough Machine Learning might help us here, with ideas as simply indexing the arxiv papers by LDA, or making them searchable and clusterable by indexing them through skip-gram paragraph vectors. 
In my humble opinion, real data will always be "noisy". Data = noise, and that's exactly the value of it -  something I repeatedly keep on telling my clients in my work as data-sci consultant. Making it more managable? yes. But what might be "noise" for one person, might be a real treasure for another.

Your experience of learning more from people at NIPS, instead of the papers presented, undoubtedly has much to do with the fact that most papers appear ahead of conferences or journals at arxiv, a really good thing if you ask me! We hope that GitXiv can also play a role in this: Interesting people to express their opinion, discussing the "cool bits" of particular papers, but also very important: lessening the distance between articles and code, which I believe is, together with releasing the underlying data (sets), fundamental to open science. Exciting times!

# Tools for Noise reduction. By [Samim](http://twitter.com/samim)
Neil´s post is great food for thought. While it processes, here is a list of useful noise reduction tools, which GitXiv currently offers:

##Subscribe to comments
![Subscribe to comments](https://i.imgur.com/7Bkl84m.jpg)

##User pages & feeds
![User page](https://i.imgur.com/bqoefKL.jpg)

##Category feeds
![Category](https://i.imgur.com/eyD5KFm.jpg)


