
![alt text](<Workshop architecture.png>)


# EKS cluster info
kubectl version --client


![alt text](image.png)


How you reach it
You interact with the environment two ways:

The chat UI, served over HTTPS through Amazon CloudFront  and an AWS load balancer , gated by Amazon Cognito  sign-in (each persona carries its own group claim).
The cluster, via kubectl from the browser IDE. That is how you deploy and inspect the labs.
The model plane
The agents never talk to Amazon Bedrock directly and never hold AWS credentials. They send ordinary chat-completions requests to the Agent Router  (formerly Envoy AI Gateway), an in-cluster proxy that signs each one and forwards it to Amazon Bedrock  using an identity granted through EKS Pod Identity . The gateway accepts both the OpenAI and Anthropic request formats, so the choice is a client-library detail rather than a platform one. That single control point is what lets you swap models without touching agent code.


# Agentic addons
The in-cluster services the agents build on:

Agent Router  routes model traffic to Bedrock (the model plane above).

agentgateway  proxies the agent's tool calls over MCP and applies per-tool, per-persona authorization.

Langfuse  records every model call and tool invocation as a trace.

Milvus  is a vector database used for product search.

AWS Nitro Sandboxes  run untrusted, model-generated code in hardware-isolated microVMs. This is an Amazon EKS capability rather than a component you install: a pod opts in by setting runtimeClassName: isolated-sandbox, and the AWS Nitro hypervisor gives it its own kernel and a hardware trust boundary instead of the node's shared kernel. The analysis and coding-agent labs use it, and the Nitro Sandboxes on EKS lab explains it in full.

Agent capabilities by lab
The agent gains one new capability per lab. Each row builds on the previous, and later labs retain everything from earlier ones:

Lab	New capability	How it works
An AI gateway for the models	One endpoint for every model	Agent Router (formerly Envoy AI Gateway) signs and forwards chat completions to Bedrock, so no agent holds AWS credentials
Building your first agent	Core agent loop + lookup_order	LLM (Bedrock, via the Agent Router) decides when to call the tool
Observability with Langfuse	Tracing	Every LLM call, tool invocation, and gateway span is captured as an OTel span
Agent tools with MCP	Dynamic tools	An MCP server serves the order tools; agentgateway routes to it
Securing the agents	Per-tool authorization	agentgateway enforces which tools each persona can call
Nitro Sandboxes on EKS	Hardware isolation	A pod opts in with runtimeClassName: isolated-sandbox and gets its own guest kernel under the Nitro hypervisor
Agents using a sandbox	Isolated compute	Untrusted analysis runs in a per-conversation Nitro Sandbox microVM, not in the agent pod
Claude Code in an Agent Sandbox	Autonomous change	A labelled git issue sends a coding agent into a sandbox, which opens a pull request with no human token in the loop


![alt text](image-1.png)



![alt text](image-2.png)