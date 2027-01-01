### Image generation :

```javascript
import OpenAI from "openai";
import fs from "fs";
import dotenv from "dotenv";
dotenv.config();

const client = new OpenAI({
  apiKey: process.env.GROQ_API_KEY,
  baseURL: "https://api.groq.com/openai/v1",
});

async function main() {
  const response = await client.images.generate({
    model: "qwen/qwen-7b-image",
    prompt: "Generate an image of a cat in a bus",
    size: "512x512",
    response_format: "base64_json",
    n: 1,
  });

  console.log(response);

  const rawImage = response.data[0].b64_json;
  const path = "./generated_image.png";
  const buffer = Buffer.from(rawImage, "base64");
  fs.writeFileSync(path, buffer);
}

main();
```

If you want to use gpt-image-1 model, change your code block a bit : 

```javascript
// Only this part
   model: "qwen/qwen-7b-image",
    prompt: "Generate an image of a cat in a bus",
    n: 1,

    // You dont need to define response_format and size property
```