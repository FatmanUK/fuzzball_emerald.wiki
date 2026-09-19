~~Welcome to the fuzzball_emerald wiki!~~

That later. I have a need to write about LLMs first.

# What is a Large Language Model?

It's a super-complicated multi-dimensional Markov chain. It's a souped-up version of a spellchecker, or predictive text. Ever start a text message and just keep hitting the second suggested word? Same thing. but automatic. And mind-blowing.

## Models

You ask the model a question and it predicts the most likely correct answer.

The model is the "brain" or "CPU" of the AI. It has no internal state. All relevant data must be fed in fresh every time. This is why it's important to trim down chat conversations to reduce token cost.

More complicated models chew through more tokens (as they think more deeply), so it's also important to choose the right model for a particular job to limit token cost.

## Agents

The agent is the service wrapper around the model. You can deal with a model directly, but an agent makes it easier to manage. An agent stores "memories" (lessons learned) and "skills" (processes which are repeated but only inserted into the model when required).
