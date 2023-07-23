#  💻 `Code` as Action 

### Introduction
While research papers like [ReAct](https://openreview.net/forum?id=WE_vluYUL-X) provide innovative concepts, they do come with limitations. For instance, if we desire to extract information from Wikipedia, we would first have to create a '`Wikipedia environment.`' This process would involve linking numerous APIs and websites to the language learning model (LLM), which can be time-consuming and inefficient. 

---


### Seeking an Efficient Approach for Augmenting Language Models 📚

However, coding introduces a plethora of possibilities. It can 
enable internet access, extract information, draw intricate plots, solve matrix multiplications, and much more. The primary concept behind embedding these functionalities involves distinguishing between tasks 

* that can be controlled (like accessing the internet or performing iterative computations) 
* and tasks that cannot (those requiring reasoning or a strong language prior).

This approach aims to leverage the strengths of code as an action: it can carry out a wide range of tasks and provide a powerful tool for extending the capabilities of language models. This makes it an efficient and suitable method for augmenting language models.

---


### Project Goals 🎯

The primary objective of this project is to unlock the potential of a language learning model (LLM) to `generate`, `execute`, `debug` code, and `answer` relevant queries. The overarching goal is to create a system that records and reuses this process, enhancing the model's overall performance.

Consider a scenario where a user asks, "Give me the Amazon URL for the book that won the last Booker Prize." This task involves two main steps:

1. Accessing Wikipedia or a search engine to find the name of the most recent Booker Prize-winning book. 🔍
2. Searching for this book on Amazon. 🛍️

If our LLM has already performed numerous tasks similar to the first step and has an abstracted, reusable code for it, we can eliminate the need for recreating and debugging this process. We simply use the abstracted code to get the required information. 

As we accumulate more of these reusable, abstracted codes, we can combine them to perform more complex tasks. This not only boosts the LLM's performance but also expands its capabilities. 🚀

The ultimate vision for this project aligns with the web version of [Voyager](https://github.com/MineDojo/Voyager). 🌐

Here's a high-level overview of the project's workflow:

- **Step 1**: User makes a request. 🗣️
- **Step 2**: LLM generates code to execute the request. 💻
- **Step 3**: The code is executed, and any necessary debugging is performed. 🐞
- **Step 4**: LLM answers the user's query based on the results. 📚
- **Step 5**: The process is recorded and abstracted for future use. 🔄

Over time, the LLM becomes more efficient and versatile, able to handle a wider range of tasks and queries. This process of continual improvement and learning characterizes our project's goal. 📈

But, if we already **_experienced_** (1.acessing to wikipedia or search engine ) for so many times. and have abstracted code for reuse. Then, we don't need to create (1) and debug process. just (1) to get info. And if this kind of abstacted code are piled up then we can combine those codes to do more higher level task. 

**This will boost LLM performance**. 

So, What I want to do is exactly same with web version of `[Voyager](https://github.com/MineDojo/Voyager)`
