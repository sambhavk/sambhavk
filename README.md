## Sambhav

Three things I keep coming back to.

### Human oversight is still a primitive

Every agent framework ships some version of a human-in-the-loop hook. LangGraph has interrupts. DSPy, Strands, the OpenAI, Google and Microsoft ADKs all have their own version. They're all the same shape: a way to stop and ask someone.

That's the primitive, not the solution. None of them answer what happens after you stop — who gets asked, what they need in front of them to decide in thirty seconds instead of ten minutes, what happens when the queue is a thousand deep, what you do when the reviewer is wrong, or how you prove afterwards why an action was approved.

Those questions only show up at scale, which is why the tooling for them barely exists yet. So I'm building [theved.ai](https://theved.ai) — a human oversight platform for agentic products. Cases arrive with context and reasoning already assembled, routed by who's actually equipped to decide, fully audited after the fact. The bet is that human review is a system to be engineered, not headcount to be added.

### My personal tinkering

[**distributed-inference-poc**](https://github.com/sambhavk/distributed-inference-poc) — one LLM split across two machines over llama.cpp's RPC backend, partitioning layers across Metal and CUDA. Started as an attempt to run a model locally for my openclaw setup.

[**inference-engineering**](https://github.com/sambhavk/inference-engineering) — collection of notebooks dedicated to learning inferencing from scratch.

[**nat-holepunching-poc**](https://github.com/sambhavk/nat-holepunching-poc) — a peer-to-peer VPN built from WireGuard and NAT hole punching: let two machines behind their own NATs find each other and then hand the connection to WireGuard, with no relay in the middle. Parked for now, picking it back up later. Getting two machines to talk directly through hostile networks is an older and stranger problem than it looks.

### Taking one topic and going to its origin

I run deep-dive sessions — pick a topic, start at where it was conceived and why, then work forward to what people actually use today. At spectatr I ran one weekly for the engineering team on the agentic ecosystem, which was the most fun I've had at work.

The format holds up because most of us learn tools from their documentation, which tells you how something behaves but never why it was shaped that way. The origin usually explains the design decisions the docs treat as arbitrary — and once you've seen why a thing exists, you stop being surprised by how it fails.

---

[theved.ai](https://theved.ai) · [LinkedIn](https://www.linkedin.com/in/sambhavkhajanchi/) · sam.khajanchi@gmail.com
