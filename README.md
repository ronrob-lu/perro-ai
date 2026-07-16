# 🐕 The Perro AI Project: Building a Minetest Dog with Google Gemini

Welcome to **Perro-AI**, an exciting 2026 AI testing project by
**ronrob-lu**! This project is a fascinating exploration into the capabilities
of Google Gemini in generating 3D models for virtual worlds. If you've ever
wondered how well modern AI can design assets for games like Minetest, you are
in the right place!

## 🌟 The Vision

It all started with a simple desire: I wanted a perro (dog) in Minetest,
but let's be honest, I was a bit too lazy to create one from scratch in
Blockbench. Why not leverage the power of Artificial Intelligence?

I generated an instruction prompt for Google Gemini, aiming to create a
majestic **Khala Grande**. Here is the initial input that kicked off the journey:

![Initial Prompt](screenshots/input.png)

## 🚀 The AI Journey: From Prompt to Pixels

### Step 1: The Monolithic Mesh

I gave Google's AI agent, Jules, its very first prompt. The AI went to work
and generated its first commit. The result? A dog, but modeled entirely as a
single, continuous mesh.

![First Output - Single Mesh](screenshots/output-1.png)

### Step 2: Refining the Model

While impressive, a single mesh doesn't quite cut it for proper animation in
Minetest. So, I asked Jules to split the model into individual body parts.

On the second commit, the AI successfully delivered a modular perro with distinct
single meshes for each body part—perfect for Minetest!

![Second Output - Individual Parts](screenshots/output-2.png)

### The Funny Twist 🐾

Here is the hilarious part: despite my specific request for a "Khala Grande",
the AI decided it knew better and created a **Terrier** instead! While it
wasn't exactly the dog I intended, I am genuinely impressed that it successfully
built a recognizable dog from scratch. It's an excellent start!

### Step 3: Documenting the Magic

The third step of our journey is the creation of this very README, documenting
the entire process of how an AI built our Terrier friend.

### Step 4: Animation!

Here Jules messed up and created a json for animation. He also created an mtl file so that he has a colour now... some things still have to be done manually but its a start to go on...

![Third Output - Blockbench](screenshots/output-3.png)

## 💡 Conclusion

*(Note: This conclusion reflects the state of the project after Step 3)*

I am more than a little impressed by the AI's performance. It successfully
navigated the complexities of 3D modeling for a specific engine. This serves
as a fantastic foundation to build upon and stands as a great piece of research
work in testing Google Gemini's 3D capabilities.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE.md).
Let's continue pushing the boundaries of what AI can create!
