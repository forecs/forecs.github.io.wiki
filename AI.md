## OnYourData

To utilize Azure OpenAI on Your Data, simply follow three essential steps:

- ingest/connect: This step involves connecting your data source to Azure OpenAI, whether it is stored in Azure Cognitive Search, Azure Blob Storage, SharePoint, Devops Wiki or your local file system. You can also upload your data directly from the Azure OpenAI portal.
- ground/chunk/tune/tone: This step involves preparing your data for the Azure OpenAI models, by grounding it to the relevant context, chunking it into manageable pieces, tuning it to the desired accuracy and performance, and setting the tone and style of the output.
- share/use: This step involves sharing your Azure OpenAI on Your Data applications with your customers and organization, by using simple APIs, SDKs, or customized web apps. You can also integrate your applications with other Azure services, such as Azure Bot Framework, Azure Cognitive Services, Azure Machine Learning, etc.

Supported file types:
- Supported text file types include: .txt, .md, .html, .docx, .pptx and .pdf.
- Supported image file types include: .jpg, .png, .gif, .bmp, .tiff

Hands-on
[Learning Module-Develop a RAG-based solution with your own data using Azure AI Foundry](https://learn.microsoft.com/en-us/training/modules/build-copilot-ai-studio/)

[Tutorial: Deploy an enterprise chat web app](https://learn.microsoft.com/en-us/azure/ai-foundry/tutorials/deploy-chat-web-app#add-your-data-and-try-the-chat-model-again)

[Quickstart: Chat with Azure OpenAI models using your own data](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/use-your-data-quickstart?tabs=keyless%2Ctypescript-keyless%2Cpython-new&pivots=ai-foundry-portal)

https://github.com/Azure-Samples/chat-with-your-data-solution-accelerator



## AI Search

[search index](https://learn.microsoft.com/en-us/azure/search/search-indexer-overview)
An indexer is a crawler that extracts data and populates a search index using field-to-field mappings.
stages of indexing: document cracking, field mappings(optional), skill execution(optional), output field mappings.

When creating an indexer for text-based indexing, the required properties are name (unique identifier for the indexer), dataSourceName (the connection to the external data source, such as Blob Storage), and targetIndexName (the name of the search index that will store the indexed data).
skillsetName and outputFieldMappings are only required for AI enrichment (skills-based indexing).


To use vector search to search your data, embeddings is needed when creating search index. 
vector-based index: contains embeddings that represent the text tokens in data source.
an embedding: a vector of floating-point numbers, you can use embeddings to determine if two text chunks are semantically related (cosine similarity), and provide a score to assess similarity.

By representing words and their meanings with vectors, you can extract relevant context from your data source even when your data is stored in different formats and languages.

Keyword search: Identifies relevant documents or passages based on specific keywords.
Semantic search: Retrieves documents or passages by matching it with semantically related content.
Vector search: Uses mathematical representations of text (vectors) to find similar documents or passages based on their semantic meaning or context.
Hybrid search: Combines keyword search and vector search.

The key to using the RAG pattern in a prompt flow is to use an Index Lookup tool to retrieve data from an index so that subsequent tools in the flow can use the results to augment the prompt used to generate output from an LLM.

custom skill: e.g. count the words in documents.

**SAG** (search-augmented generation) ensures that the most relevant information is retrieved and integrated with the model's responses.


Price for AI search:
Unlike virtual machines or other resources that can be “paused” to avoid charges, an Azure AI Search service is always available on dedicated hardware for your exclusive use. As such, the creation of a service is a billable event that begins when you create the service and ends when you delete it.


Relevance-based ordering is also implemented through scoring profiles. https://docs.microsoft.com/en-us/azure/search/index-add-scoring-profiles



## Azure AI Vision

The Read OCR model is available in Azure AI Vision and Document Intelligence. The following list summarizes the common features:
- Printed and handwritten text extraction in supported languages
- Pages, text lines, and words with location and confidence scores

Azure’s Read API does not automatically differentiate between printed and handwritten in one call; the recognitionMode must be explicitly set.

OCR use cases:
Azure AI Vision 适合需要通用视觉分析和实时处理，对精度要求不极高的场景。例如，识别街景、手写文字、标志等。

Azure Custom Vision 适合需要根据特定需求训练视觉模型的场景，提供了高度的定制能力。

Azure Document Intelligence 则专注于文档的自动化分析，尤其适用于需要提取结构化数据的复杂文档处理场景。例如发票、收据、表单、合同等，它不仅能识别文本，还能理解文档结构，并提取关键信息，非常适合文档自动化处理和数据提取的任务。

tags give high-level labels, which helps category classification, objects helps detect individual items.


## Document translation
Document translation is a cloud-based machine translation feature of the Azure AI Translator service. Translate documents supports custom glossaries.
The Document translation API supports two translation processes:
- Asynchronous batch translation supports the processing of multiple documents and large files.
- Synchronous single file supports the processing of single file translations.


How to build app to support multi-language feature with custom knowledge bases?
By creating separate knowledge bases for each language, you ensure that each knowledge base is accurately tailored to the language, including proper phrasing and cultural nuances. 
Language detection can then route user queries to the appropriate knowledge base, ensuring that responses are provided in the correct language.



## AI Speech 
Speech Synthesis Markup Language (SSML) is an XML-based markup language that you can use to fine-tune your text to speech output attributes such as pitch, pronunciation, speaking rate, volume, and more. It gives you more control and flexibility than plain text input.
Example to add break :
```code
<speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis" xml:lang="en-US">
    <voice name="en-US-AvaNeural">
        Welcome <break /> to text to speech.
        Welcome <break strength="medium" /> to text to speech.
        Welcome <break time="750ms" /> to text to speech.
    </voice>
</speak>
```

neural vs standard voice
Speech Translation with neural voice customization allows for translations that preserve tone and intonation, enhancing the natural feel of the conversation. 
Standard speech-to-text provides basic translation.

## Code Interpreter
The Code Interpreter tool allows models to write and run Python code in a sandboxed container that the model can run Python code in, with files you upload. 
Assistants API can specific tool by setting tool_choice in the run request.


## prompt skills  
- sequential prompt flow with one step to check missing details, one conditional step to ask for them, and a step to general response.
- Prompt templates keeps a reusable structure and filling in variables dynamically. https://learn.microsoft.com/en-us/azure/machine-learning/prompt-flow/tools-reference/prompt-tool?view=azureml-api-2
- Lowering the max_tokens parameter limits the number of tokens the model can generate, which effectively restricts the length of the response, making it more concise while maintaining relevance.

## why agents?
agents is good at multi-step reasoning, external tool/API to call, connect external data source, and stateful context management for complex goals.
How to implement agentic solution: Azure OpenAI serves as the default reasoning engine, the Azure Functions API can be integrated as a tool, Cognitive Search can be connected as a data source for retrieval-augmented responses, and persistent memory allows multi-turn context retention.

Tools can be attached at agent, thread, or run scope; narrower scopes override broader ones. You can force its use with tool_choice. This enforces hard governance (capability isolation) rather than “polite suggestions” in prompts.

## Training attributes
precision: the percentage of correct category.

recall: the percentage of finding all in the dataset.

temperature: more creative and diverse answers.

top-p: limit possible choices

intents: 对用户意图的分类

utterances:Utterance（话语）是用户实际说的话，每个 utterance 都可以映射到一个或多个 intent。
