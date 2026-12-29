### Roles, Instruction, reasoning

Look at this code block :

```javascript
// openAi config
improt OpenAi from "openai";

const client = new OpenAi({ apiKey: Process.env.api_key });

const response = await client.responses.create({
  input: "Apple color is",
  model: "gpt-4o-mini",
});
```

```javascript
// groq config
import groq from "groq-sdk";

const client = new OpenAi({ apiKey: Process.env.api_key });

const response = await client.chat.completions.create({
  model: "openai/gpt-oss-120b",
  messages: [
    {
      role: "user",
      content: "What is the color of an apple?",
    },
  ],
});
```

Both config are quite same, but we are discussing about `role`, `instruction` and `reasoning` here.

#### Role :

Role is who or what asking the question to the model. Whats is the source? It can be a `system (setting rules to get answer)`, `user`, `developer`, `assistant`, `tool (vs code)`

| Role      | Who/What it represent 2              | When to use 3                    |
| :-------- | :----------------------------------- | :------------------------------- |
| System    | Global rules and persona             | Always at start                  |
| User      | End user input                       | Every query                      |
| Assistant | Models previsous reply               | To preserve chat history         |
| Developer | hidden instruction from the app dev  | To enforce style/rules invisibly |
| tool      | Output from an external too/function | When calling APIs or tools       |

When you choose `developer` option, you will get technical answer. When you choose `user` role, you will get simple answer. When you choose `assistant`, model will remember the previous history. `Tools` means suppose you request to the model from `vs code` or something.

You can also use multiple role to get the answer as you want :

```javascript
const response = await client.chat.completions.create({
  instructions: "Answer the question in shorter sentences.",
  model: "openai/gpt-oss-120b",
  messages: [
    {
      role: "system",
      content: "Answer should be in hindi",
    },
    {
      role: "developer",
      content: "Give basic example of JS example",
    },
    {
      role: "user",
      content: "What is coding",
    },
  ],
});
```

#### Instruction :

`Instruction` means, to instruct the model how precisely it will give answer. Like model can give you the answer in shorter sentece or like a big paragraph.

#### Instruction system is different is different company. In openai :

```javascript
// openAi config
improt OpenAi from "openai";

const client = new OpenAi({ apiKey: Process.env.api_key });

const response = await client.responses.create({
  instruction : "Response should be in shorter sentence",
  input: "Apple color is",
  model: "gpt-4o-mini",
});
```

#### In groq :

```javascript
// In grok,"instruction" property wont work for now. YOu have to user role "system" as instruction property like below.

const response = await client.chat.completions.create({
  model: "openai/gpt-oss-120b",
  messages: [
    {
      role: "system",
      content: "Answer should be in hindi",
    },
    {
      role: "developer",
      content: "Give basic example of JS example",
    },
    {
      role: "user",
      content: "What is coding",
    },
  ],
});
```

#### Reasoning :

`Reasoning` means, how details you answer would be. It can be in three ways. Low details take less time but the answer will be very basic and High details will take more time with researched answered.

#### What is token?

Token is `unit of data` that a model processes to give the answer. AI model calculates bills according to token. Request and response data calculated in token

#### Temperature

Temperature is how you want the shape of output. Its range between 0 and 2. If you set 0, you will get random and short answer and if you set maximum value 2, you will get long and may be unnecessary answer. you can set also like 0.4, 0.7, and 1.

```javascript
// groq config
import groq from "groq-sdk";

const client = new OpenAi({ apiKey: Process.env.api_key });

const response = await client.chat.completions.create({
  model: "openai/gpt-oss-120b",
  messages: [
    {
      role: "user",
      content: "What is the color of an apple?",
    },
  ],
  temperature: 0,
});
```

#### max_completion_tokens :

It means you output will cover including that maximum tokens.

```javascript
// groq config
import groq from "groq-sdk";

const client = new OpenAi({ apiKey: Process.env.api_key });

const response = await client.chat.completions.create({
  model: "openai/gpt-oss-120b",
  messages: [
    {
      role: "user",
      content: "What is the color of an apple?",
    },
  ],
  max_completion_tokens: 20,
});
```

#### store :

Store is, When you get any response from model, you will get a response id. If you ask ai same again twice, you will get the different result every times. However using that response id, you will get the exactly same previous answer.

`Note` :  `store` parameter does not support in groq. Its currently working on `openai config` only

```javascript
// openAi config
improt OpenAi from "openai";

const client = new OpenAi({ apiKey: Process.env.api_key });

const response = await client.responses.create({
  input: "Apple color is",
  model: "gpt-4o-mini",
  store: true
});

```
