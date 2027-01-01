## A simple chat application using groq api key with openai compatibility using command line interface.

```javascript
import OpenaAI from "openai";
import dotenv from "dotenv";

dotenv.config();

const client = new OpenaAI({
  apiKey: process.env.GROQ_API_KEY,
  baseURL: "https://api.groq.com/openai/v1",
});

async function aiAnswer(question) {
  const response = await client.responses.create({
    model: "openai/gpt-oss-20b",
    input: question,
  });
  console.log(response.output_text);
}

// aiAnswer()

process.stdout.write("Ask you question : ");
process.stdin.on("data", (data) => {
  const question = data.toString().trim();
  if (question === "exit") {
    process.exit();
  } else {
    aiAnswer(question);
  }
});
```

### Maintain chat context.

Maintaining context is to remember the past conversation. You can achieve this functionality using below code block :

```javascript
import OpenaAI from "openai";
import dotenv from "dotenv";

dotenv.config();

const client = new OpenaAI({
  apiKey: process.env.GROQ_API_KEY,
  baseURL: "https://api.groq.com/openai/v1",
});

const context = [{ role: "system", content: "Keep it short and simple." }];

async function aiAnswer(question) {
  context.push({ role: "user", content: question });
  const response = await client.responses.create({
    model: "openai/gpt-oss-20b",
    input: context,
  });
  context.push({ role: "assistant", content: response.output_text });
  console.log(context);
  console.log(response.output_text);
}

// aiAnswer()

process.stdout.write("Ask you question : ");
process.stdin.on("data", (data) => {
  const question = data.toString().trim();
  if (question === "exit") {
    process.exit();
  } else {
    aiAnswer(question);
  }
});
```
