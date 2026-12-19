Create a concise README.md for the rag-ferncastle repository, following Sections 3 and 7 of the homework instructions.
Read the two existing notebooks and document the actual implementation:

* The chatbot's purpose.
* The selected chat model.
* Policy chunking strategy, chunk size and overlap.
* Embedding model and vector store.
* Retrieval settings, including default and maximum k.
* Agent architecture and fixed policy context.
* How order facts are retrieved at question time using read-only database access.
* How the current customer is set by the application and how customer isolation is enforced.
* Where monetary and date calculations are performed.
* The fixed reference date.
* The notebook-based test interface.

Include the two working Open in Colab links and brief instructions for running the notebooks in the correct order from a fresh Colab session, including the required Colab Secret names without their values.
Refer to tests.md for the actual test results.
Document only what is implemented. Do not add new features, modify notebooks, rerun tests, or create additional documentation.
Save this prompt verbatim in prompts/11-create-readme.txt.
Commit and push only README.md and the saved prompt to GitHub.
Stop after completing this stage.
