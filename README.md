<p>
  <img src="assets/pose-banner.svg" width="100%" alt="Mert Üstün, AI Engineer working in machine learning and computer vision. A pose estimator traces a sprinter’s joints.">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mert-ustun/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:mertustun033@gmail.com">Email</a> &nbsp;·&nbsp;
  Mersin, Türkiye
</p>

I work on **computer vision** and **multimodal machine learning**. I’m currently building an AI agent that inspects drone images of solar panels, identifies faults and suggests repairs.

## Can a model recognize emotion without seeing a face?

For my **TÜBİTAK 2209-A** research project, I masked faces and trained a model to classify seven emotions using body appearance, pose and scene context. It reached **90.06% accuracy** on the official CAER-S test set.

<p>
  <img src="assets/emotion.svg" width="100%" alt="A Transformer combines body, pose and scene features to predict one of seven emotion classes.">
</p>

<details>
<summary>How the model combines visual cues</summary>

ConvNeXt-Base and CLIP ViT-B/16 extract visual features. MediaPipe locates body landmarks. I trained a Transformer in PyTorch to combine these signals and predict the emotion label.

</details>

### More computer vision projects

- **[Image segmentation](https://github.com/MertUstun7/image_segmentation_methods)** compares classical and deep learning methods in a web app.
- **[Human action classification](https://github.com/MertUstun7/CNN-Human-Action-Classification)** uses Grad-CAM to show which parts of an image influenced a CNN’s prediction.

## Applied AI

### [RAG-MU](https://github.com/MertUstun7/RAG-MU) · Local document search

RAG-MU answers questions about documents and returns figures from the relevant pages. Both the language and vision models run locally.

<details>
<summary>How RAG-MU finds passages and figures</summary>

<p>
  <img src="assets/rag-mu.svg" width="100%" alt="Two searches return up to 20 passages each. A cross-encoder selects five, then the system retrieves the figures on those pages.">
</p>

[Hybrid search](https://github.com/MertUstun7/RAG-MU/tree/main/vector_database) combines BGE-M3 embeddings with BM25 keyword matches. A cross-encoder picks the five most relevant passages. Qwen2.5-VL [captions the figures](https://github.com/MertUstun7/RAG-MU/tree/main/image_captioning).

</details>

### [PupilAction](https://pupilaction.com.tr) · Interactive stories

Children choose what happens next in an illustrated, narrated story. I built the story generation engine, backend and database.

[App Store](https://apps.apple.com/tr/app/pupilaction/id6761028316) · [Google Play](https://play.google.com/store/apps/details?id=com.pupilaction.app)

<details>
<summary>How a choice becomes a new scene</summary>

<p>
  <img src="assets/pupilaction.svg" width="100%" alt="A branching story follows a child’s choices from a house through a forest to a boat and a castle.">
</p>

LangGraph keeps track of earlier choices and checks each scene for safety and continuity. FLUX generates the illustrations and Gemini TTS narrates the story.

</details>

### [Task tracking system](https://github.com/MertUstun7/Yapay-Zeka-Destekli-Gorev-Takip-Sistemi) · AI assistant

Teams assign tasks, track progress and ask follow-up questions about uploaded PDFs. The assistant remembers earlier messages in the conversation.

<details>
<summary>How the API and assistant work together</summary>

<p>
  <img src="assets/task-tracking.svg" width="100%" alt="Owners, managers and workers access a .NET 8 API connected to SQL Server and a Gemma 3n assistant.">
</p>

A C# and .NET 8 API manages tasks, reports and role-based access. A separate FastAPI service runs Gemma 3n and handles PDF questions.

</details>

## Tools I use

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="assets/computer-vision.svg" width="100%" alt="Object detection"><br>
      <strong>Vision</strong><br>
      <code>OpenCV</code> <code>CLIP</code>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="assets/machine-learning.svg" width="100%" alt="Gradient descent"><br>
      <strong>Training</strong><br>
      <code>Python</code> <code>PyTorch</code>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="assets/natural-language.svg" width="100%" alt="Attention between tokens"><br>
      <strong>LLMs</strong><br>
      <code>Ollama</code> <code>Gemma</code>
    </td>
  </tr>
</table>

I deploy models with **FastAPI** and **Docker**, store data in **PostgreSQL** and run tests with **GitHub Actions**.
