# page-indexing-overview
We built a Tree-based RAG system that reads a PDF, splits it into chunks, and creates a hierarchical summary tree stored on disk. When a user asks a question, the system loads the tree, traverses relevant branches to find related text, and generates an answer using a GPT model via LlamaIndex.
