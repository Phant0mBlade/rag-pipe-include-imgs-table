## RAG to include description of images and tables, along with tables

I have tried to create a pipeline to include description of tables and images store them in the vector database. I have also tried to include specific text which references these images and tables and included them in the vector dataset.

I did this as a proof of concept.

There may be more advanced technique( I could not find one at the time), which does the same.

### What does the pipeline do?

1. Converts the pdf to markdown.
2. Use regex to find images and tables description
3. Gets images and the aforementioned description. Feed the image to a vision LLM and ask it to describe it.
4. The complete description along with other text of the markdown is stored in the vector database.
