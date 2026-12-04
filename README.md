**Tanner Fred** 

**CSBP 3112: Professional Development**

**Building an LLM From Scratch**

## Introduction

**Project Vision:**
While thinking about my initial plan for what I wanted this project to be, I was having a bit of a hard time conceptualizing what I wanted to gain from this class. While being free to choose my own project was a wonderful opportunity, the complete freedom of choice and pressure to choose something I was passionate about, but also the right amount of challenging, was intimidating. When Professor Guinn recommended the Raschka’s Build and LLM (From Scratch) book, it was the perfect project for me to pursue. My vision for the final model was to have a GPT-like model that was capable of instruction following.

**Project Goals:**
•	Improve upon my current knowledge of LLMs and neural networks
•	Learn new methods for creating and optimizing LLMs
•	Create a completed model, capable of instruction following with coherent output

## Background
This point of this project for me was to have the real, hands-on experience of building an LLM from nothing to a completed working model, even if just a small one. My goal after this degree is to pursue a career in AI Engineering, and this was a step forward towards achieving that goal. My goal with my career is to create more efficient and useful AI that people can use as an aid, rather than having replaced their learning or thinking. While I am obviously still a handful of steps away from that goal, having an intimate understanding of what goes on behind the scenes with LLMs: how they’re trained, how they are optimized, what things the model optimizes for, and more, is one step forward.

## Methodology, Materials and Method 
My main resource for this project was the Sabastian Raschka “Build a Large Language Model (From Scratch)” book. This gives a detailed guide, with step-by-step instructions in each chapter, as to how to build your own model. That is where most of the learning for this project came from, but the rest of my time was spent using both Claude and Gemini public AI models to better understand the material. The book overall did a really excellent job of explaining each of the topics, but there was always room for additional learning, which is where the AI models came in to help solidify my understanding and could be used as a sounding board to certify that I had grasped each topic.

## Results

**What I Learned:**

This project opened my eyes to two different things: I did not understand some of the topics covered as much as I thought I did, AI isn’t as complicated as a lot of people think, it is a collection of relatively simple math, put together in complex and creative ways. I think going chapter by chapter to briefly touch on what I learned from each topic would be the most effective:
- **Chapter 2 – Token Embeddings:**  The focus of this chapter was to work with text data and prepare it to be used by the model. It focused heavily on tokenization, data sampling, and positional embeddings. My biggest learning takeaway from this chapter was exactly how the tokens are split and why the size matters. I improved my understanding of the output dimension of the input embedding and how that relates to the cosine similarity of words/tokens
- **Chapter 3 – Attention:** This chapter was critical in understanding how modern LLMs determine context and dependency. It focused on how we use the query, key, and value vectors and how that relates to a single-head attention block. From there, those blocks are stacked to create a multi-head attention block, with the chapter wrapping up by explaining how to run those blocks in parallel to increase computational speed and efficiency.
- **Chapter 4 – Transformer Architecture:** This is where we started putting it all together. We focused on building out the overall architecture for the GPT Model and how each of the pieces inside fit together. I took my time going through each one and implementing it one at a time, ensuring I was accurate and fully understanding what each part did. The import learning portion for this chapter (besides just seeing how all the pieces become one whole) was in the sections about normalization, GELU, and adding shortcuts. Normalization is critical to the success of model training as it allows effective weights to be converged upon faster. GELU is a smoother activation function than ReLU as it is not as punishing to negative numbers, by having a non-zero gradient for negative values. We add shortcuts, which are essentially skips, to help combat the problem of vanishing gradients at early layers.
- **Chapter 5 – Pretraining:** Once we have our architecture fully setup, it was time to get some data into it. We initialize our GPT Model from last chapter and have it start generating some text, which turns out to be jumbled nonsense. Cross-entropy loss and perplexity are used to track the progress of the model and monitor how our optimization is going (lower is better here, like golf). We train the model on the data and can get coherent output that reflects the content and style of the text we input. To control randomness and move away from a model that selects the next word greedily, we implement top_k and temperature scaling. These strategies work to give the other words that might fit but aren’t determined to be the best fit by the model, the chance to be in the output instead. We load and save our weights, but for this specific project, since model training is expensive (time, computation, money), we load the OpenAI GPT-2 publicly available weights.
- **Chapter 7 – Instruction Model:** This chapter finalizes the project, and we specify our model to be tuned to follow a specific set of instructions, rather than classification (Chapter 6). We start by organizing the data into batches and create a set of instructions that we want the model to follow. For this project the style is Instruction-Input-Response, which we want the model to output the response section of this. Our model is trained on data batches and instructions, and we generate output. For example: 
  - Instruction: Rewrite the sentence with a simile
  - Input: The car is very fast
  - Correct Response: The car is as fast as lightning
  - Response: The car is as fast as a cheetah

As you can see this is a pretty good response from the model, although it doesn’t match our correct response, it does give us something fast to compare the car to. We save these responses, but we want them to be evaluated, and we don’t want to have to do them all by hand. For this we import Llama 3 by Meta AI and run it locally with ollama and have it do scoring for each output from the model, then average them together. My average score only ended up being around 43.54 but this is still a huge success. I spent some time on my own doing some more research and was able to implement LoRA into the model and that did push the score up slightly to 46.50.

At this point I had successfully achieved my project goals, my instruction model was created and working successfully (regardless of the score, we were getting good output). But more importantly I gained a much deeper understanding of each step in the LLM process and how each piece works in the overall architecture.

## Discussion / Reflection

I think I managed to do well with this project and achieved the milestones that I had set for myself. The biggest challenges outside of the learning were just time management and scheduling. Taking two other project heavy classes on top of this one gave me some hectic weeks, but proper planning, allocation of time, and discipline allowed me to hit basically every deadline I had set for myself (excluding the week I got Covid).
I am very pleased with the results of the project. Even though the score was low, the model creates consistent and coherent output, even if the result is wrong sometimes. There is always room to improve, and this project is no different, so I still view this as an overwhelming success. 

## Conclusion

When I do a self-post-mortem for this project, I look back on what drove me to pursue this topic in the first place and whether this newer understanding has driven me further in my pursuit or shown me that this is not my passion as I thought it was. Reflecting on the past 4 months, I can assure you that this has deepened my resolve to pursue a career in the AI Engineering field and further, and perhaps think about a Masters or PhD one day if the situation is right.
Looking forward, I do not want to put this project to bed now that the class is over. I want to do additional research to see how I can continue to push that evaluation score even higher, maybe even taking the time to go through and score some of the results by hand to see if Llama 3 is doing some funky things. The book also lists an abundance of other resources to continue pursuing down this path and I want to look at Axolotl (a more powerful LLM with real-world applications) and LitGPT (which Sabastian is part of developing). I truly view this as the first step in this project, not the ending, as I hope to push this as far as I can take it, continuing to learn and grow with each iteration.

## References / Bibliography

- Raschka book: Build a Large Language Model (From Scratch) | Sebastian Raschka, PhD
- OpenAI weights: openaipublic.blob.core.windows.net/gpt-2/models
- Gemini: Google Gemini
- Claude: Claude
- Ollama: https://ollama.com
 
