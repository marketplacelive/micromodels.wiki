**High-level architecture**

**Current POC**

![Dealstream-highlevel-poc](https://github.com/marketplacelive/micromodels/assets/11384869/34110a6f-d63e-49a0-bbf6-0a3415c28bd5)

**Integration of Salesforce**

![dealstream-highlevel](https://github.com/marketplacelive/micromodels/assets/11384869/ecfbfe91-91f9-4a1d-9d40-5a39ae0af0f6)

OpenAI function call work flow

![openai_function_call](https://github.com/marketplacelive/micromodels/assets/11384869/a4245c5f-8404-4760-93e7-6e9f1c5e971e)

The basic sequence of steps for function calling is as follows:

1. Call the model with the user query and a set of functions defined in the function's parameter.
2. The model can choose to call one or more functions; if so, the content will be a stringified JSON object adhering to your custom schema (note: the model may hallucinate parameters).
3. Parse the string into JSON in your code, and call your function with the provided arguments if they exist.
4. Call the model again by appending the function response as a new message, and let the model summarize the results back to the user.

**UI Tasks list**

https://docs.google.com/spreadsheets/d/1vBt3J4RZ7bgeKWVw4FW6trjsQKuWopsBYtV-Yar-RKg/edit#gid=0

**Prompt responses**

The following document contains prompt responses against various accounts and models

https://docs.google.com/spreadsheets/d/1ULjYzjIzLf_bVQXRHk9ytzeA7KACaFyLqy2FQVUvDhE/edit?pli=1#gid=728683579