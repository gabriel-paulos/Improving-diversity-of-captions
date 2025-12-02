# Diversifying Captions for VLMs

WIP

Creating a pipeline to automate high-quality and diverse captions. In order to reduce the risk of model collapse in newer models and to improve their ability to reason we need to train these models on high-quality and diverse caption data. There is a great opportunity to take advantage of the density of visual media like images and videos in order to help these models reason well in an embodied environment. This is an attempt to cover the gap caused by unsatisfactory visual encoder training.

This was inspired by: [QUEST](https://arxiv.org/abs/2406.00049)

I will also be using [ProbVLM](https://github.com/ExplainableML/ProbVLM) in order to estimate probability distributions to create the captions.

The proposed pipeline will use two agents talking to themselves and potentially a random snipping that follows a Gibbs energy function in order to create these captions. 

Training on NExT-QA.