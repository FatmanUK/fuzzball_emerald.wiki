~~Welcome to the fuzzball_emerald wiki!~~

That later. I have a need to write about LLMs first.

# What is a Large Language Model?

It's a super-complicated multi-dimensional Markov chain. It's a souped-up version of a spellchecker, or predictive text. Ever start a text message and just keep hitting the second suggested word? Same thing. but automatic. And mind-blowing.

## Models

You ask the model a question and it predicts the most likely correct answer.

The model is the "thinking-brain" or "CPU" of the AI. It has no internal state. All relevant data must be fed in fresh every time. This is why it's important to trim down chat conversations to reduce token cost.

More complicated models chew through more tokens (as they think more deeply), so it's also important to choose the right model for a particular job to limit token cost.

## Agents

The agent is the service wrapper around the model. It's the "memory-brain" or storage layer. You can deal with a model directly, but an agent makes it easier to manage. An agent stores "memories" (lessons learned) and "skills" (processes which are repeated but only inserted into the model when required) and feeds them into the model along with the prompt.

### Context Window

The context window is a variable-sized data block with a maximum size. This is what the agent gives to the model. It contains skills, memories, files and prompts.

The agent maintains the context window during the conversation. It can grow and shrink. Smaller is better (from a token cost perspective).

### Plan

Agents have a planning mode. This allows the model to sketch out a plan for work without doing any real thinking. It saves tokens because it reduces the amount of interaction with the model. Every interaction with the model loads the context window, which needlessly wastes tokens. Also, it's less annoying if it doesn't have to ask what to do every five minutes. You'll get more think per click.

# Token-Saving Tips

- Always be working off a plan. If the LLM is asking for guidance every five minutes, you need a new plan. If it can work by itself for an hour, that'll cut down token usage from feeding the context window into the model.

- If you can't use a plan, at least merge all your prompts into one. Don't peck at the project with tiny changes. Remember, the context window is loaded *every time*.

- Don't "keyhole" the LLM. This might seem obvious, but the LLM will make better predictions if it can see the whole project and its long-term goals, rather than just "fix the bug in this code".

- Use complex models (eg. Opus) to make plans, then drop to simpler models (eg. Sonnet) for actual work. Make use of the agent Plan mode to gate this.

- Edit the past rather than course-correcting. If you get an incorrect response, don't say "no, I meant..." or "nope, try again". Instead, edit your past prompt to reframe the problem and regenerate. You don't get tokens refunded, but you don't needlessly extend the chat history either.

- When the conversation gets long --- more than 10 messages --- summarise the chat and copy into a new chat session. It's all about keeping the chat history short in the name of saving tokens.

- Use /compact while the cache is still hot, ideally after completing a phase in the plan.

- Don't use /compact if the cache is cold. Start a new chat instead. The compact skill will chew up half your token usage limit on a cold cache.

# Quirks

## Claude Desktop/Code

### Subtle Tab Prompt Scope Issue

Even when using a plan, Claude will occasionally stop to ask you something, for instance if it wants to do a signed commit and needs you to enter your GPG key --- which is fair enough. Claude will have said something like: `Next up in phase N of the plan is feature X.`

However, there is a subtle issue. The default prompt, which you activate with the 'Tab' key, will say: `Continue with feature X.` That's fine by itself, but if you enter that *it will stop after feature X*. This causes that undesirable 'pecking' behaviour mentioned in 'Token-Saving Tips'.

Do use the tab prompt, but be sure to append `and continue to the end of the phase`.
