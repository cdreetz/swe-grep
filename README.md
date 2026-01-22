# RL Codesign

The ménage à trois of RL:
- Reward Design 
- Tool Design
- Data Design

## Environment Design: Implicitness 
- Unhackable
  - One would have a much harder time hacking your thing if your system doesnt make your thing clear
- Your environment shouldnt be about math, it should be about reasoning (which results in better math)
- Your environment shouldnt be about code debugging, it should be about using code search tools (which makes code debugging easy through surfacing the needed information)

## Tool Design: Info Density vs Correctness
- Information Density, narrow, specialized tools with high ratio of signal to noise
- Correctness, do your tools do and return what you expect in all cases
- Pareto frontier

## Data Design: Diversity
- Diversity across tasks
  - Targeting skills
  - Foundational skills
  - Prerequisite skills
- Diversity within tasks
- Diversity of difficulty


RL is a mind game between you and the model.  The model doesnt care about the environment, about the tools, 
about the data, about what you want.  The objective of training is to max some reward and the model will chase
rewards simply through whatever you give it.  It will search the space for paths to the reward in ways you could
not have possibly thought of, you can try hard and think of 10 scenarios but the model will go and explore 10000 scenarios.
990 of which you had not thought of. It is a dance of exploration and restriction, of explicitness and implicitness,
of things near what you want but not always what you want, of structure and lack of structure.

If the model has no tools, the space the model can explore are the previous tokens it has seen, of which
it will output until some combination of those tokens result in a reward. Through tools, this space is infinitely larger.
The space is no longer the set of tokens it has seen, but now also the possible tokens that can be returned by the tools
it can use. If you give the model a single tool that accepts a name as input, and returns "Hello, {name}", the new space is 
minimally larger than it was before granted it has probably seen "Hello, {name}" for most names and the increase in space
is simply those names it has not seen before in that combination.  This environment is very unhackable because the tool(s)
are narrow and limiting. If you give the model a tool that is search_the_internet(), the new space is many magnitudes larger
than without tools. But for most tasks, this level of width and unspecialization in a tool, means there is a good chance
it can return a hack. If you give a model some quiz question and expect it to search for books or research to find the answer,
it could also find a previous posting of the quiz question and find the answer. While this hardly seems like a hack it is but a 
toy example. Point being the goal is often training the model to source these answers for questions based on information relevant,
but not the exact question, because the goal is always generalization.  If it can learn the process it can source any amount of answers.
Information itself is less of an interest and capability is vital, as information can be sourced through capability.

Lets say you dont care about hacking and a search_the_internet() tool is perfect.  Unfortunately models do have a limited context.
While they continue to grow, there is vast amount of signal but also noise in the real world.  Much more than the limits of 
a model context window.  Tool design is about balancing information density and correctness.  One approach to tools is that
of "bash is all you need" in which a single bash tool is all a model needs because bash has huge width in its use, and there
is no way to create an incorrect bash tool if you literally make the tool entirely bash with no limits. It can use bash for many different
things and you dont have to worry about ever if whether there is a disconnect between the args the model provides and the results
returned by the tool. No filtering. No limits. It is, a pure tool.  But with great breadth comes great noise. A model must ingest many many 
tokens from unspecialized tools before it finds the signal it needs. Sure we can continue training models to use general tools, but
they will continue to be limited by context. For a hard enough task, what are the odds the model will source the signal it needs in 128k
tokens?  Domain specific search can be increased through learned vocabulary but in my opinion general search ability is moreso a pretraining
problem, maybe mid training.  Being able to get better at searching medical terms, in order to source signal, is highly dependent on specialized
medical vocabulary.  This makes a model no better at searching codebases. Tuning a model to better search a large internal codebase based strictly
on vocabulary makes it no better at searching another codebase at another company in another language.

So you make "better" more specialized, narrow tools. A tool that is intuitive and has greater signal to noise returns for your use case,
for your domain, for your codebase. You filter the noise out, you limit the rows returned, you hardcode some flags. But the more you
specialize a tool, the more surface area you expose yourself to bugs and incorrectness.  If you give a model a grep tool, and you 
make it "better" by narrowing what it returns or truncating results, this gap in expected behavior of a tool by the model,
and what it actually does can be catastrophic.  Most models know grep does not have fixed limits, so when it makes a search for
something that exists, but the tool response doesnt surface it due to filtering or truncation, the model is being told what it 
searched for doesnt exist when it actually does. In applications this is maybe annoying or inconvenient, but in training this
will just break training entirely, or result in a model that has learned incorrectness, learned behavior that is not resembling of 
the real world. This will likely not have immediate consequences, but the moment you make even minor changes to the harness, the 
model will seemingly be far worse when you maybe fixed or improved the harness.

I love data tbh. But I also probably have an unbalanced ratio of data opinions to time spent proving my data opinions.  But anyways 
these are ways you should be thinking about data for post training.  Diversity, across tasks, within tasks, across difficulties.  
Big hard skills are not learned by simply learning the big hard skill. They are conquered by mastering the foundational and prerequisite
skills that enable one to progress toward big, hard, long horizon goals. You dont just learn to "do" AI research.  You learn foundational
knowledge, you learn how to search scholarly sources, you learn how to aggregate across sources, you learn to prove hypotheses by 
performing experiments, you learn to collect data, you learn how to separate large problems into small problems.

Say you want to train a Kernel Agent.  What does data for this look like? Input question, output perfect kernel? Do kernel engineers just 
sit there and spray 1000 kernels until one is fast and assumed to be correct? No, they are good at reading nvidia docs, they are good at using
nvidia benchmarking tools, they know where to look for updates during new versions. They can read and understand kernels and spot problems.
So what does this mean for data? QA problems, code execute/compile problems, docs search, github repo search, of which all of this data can
be paired with an environment and reward functions that reward for using search tools, bench tools, code execution tools, etc.


#### ================================

The bulk of impressive people have a combination of knowledge and capability.
The knowledge of some domain with the skills to do things with that knowledge.
If pretraining was developing knowledge, posttraining is developing capability.
Having both of these skills means in cases where one might lack some knowledge,
they can fill the gaps by having the capability to find missing knowledge. But 
just having the knowledge means you are at a point others have to perform action
to reach.

Researchers/scientists have the foundational knowledge and the capability to continue
or do things with the knowledge.
Knowledge work vs builders.
Academics vs practitioners.
The most impressive people often spend their time at the crossroads between these roles.

The most impressive models will also be at this crossroads.




