![Follow it back. Sharan Preetham, AI and ML engineering. Amber light passes through three glass plates onto graph paper.](docs/follow-it-back.jpg)

## Hi, I’m Sharan.

I study computer science at Neil Gogte Institute of Technology in Hyderabad. My projects usually begin with a small question: *which line of code supports this answer, where did that gradient come from, or what exactly did this score measure?*

I’m looking for **AI/ML engineering and research engineering internships**, including remote roles.

**[Start with RepoLens](https://github.com/Sharanpreetham/repolens)** · **[Browse the projects](#open-the-model)**

## Follow the answer

**RepoLens** is a VS Code extension for finding your way through unfamiliar Python code. Its replay starts with a question about shipping, takes you to the line that answers it, then changes that line. Watch what happens to the citation when the file is saved.

[![RepoLens. A saved change moves a shipping threshold from 50.00 to 60.00.](docs/repolens-cover.png)](https://github.com/Sharanpreetham/repolens)

[Read the case study](https://github.com/Sharanpreetham/repolens/blob/main/docs/case-study.md) · [Download the interactive replay](https://github.com/Sharanpreetham/repolens/blob/main/docs/walkthrough.html) · [Inspect the retrieval evaluation](https://github.com/Sharanpreetham/repolens/blob/main/docs/evaluation.md)

<details>
<summary>Try asking one more question</summary>

In the replay, choose the question about warehouse refrigeration. This sample repository has no supporting source. Watch how the interface handles that missing evidence.

</details>

## Open the model

- **[Nothing to Network](https://github.com/Sharanpreetham/nothing-to-network)** builds a scalar autograd engine in plain Python. Follow the same variable down two paths and check where its gradients add up.
- **[Nano BPE](https://github.com/Sharanpreetham/Nano-BPE-Tokenizer)** follows text from UTF‑8 bytes through learned merges and back to the original string. Try a word with accents in the merge explorer.
- **[Character Bigrams](https://github.com/Sharanpreetham/Bigram-Language-Model)** starts with a transition table. Follow the learning trail through [wider context](https://github.com/Sharanpreetham/more-makemore), [manual backprop](https://github.com/Sharanpreetham/Scratch-Grad-LM), [hierarchical grouping](https://github.com/Sharanpreetham/Wave-Net) and [position embeddings](https://github.com/Sharanpreetham/TinyGPT-Foundations).

## Check the evidence

**[BraTS 3D segmentation](https://github.com/Sharanpreetham/BraTS-3D-Tumor-Segmentation)** brings four MRI channels into a 3D U-Net. Compare the saved predictions with their reference masks, then read how patch sampling shaped the reported result. The historical Dice score measures retained patches from the training cohort.

<details>
<summary>Lift the corner of the graph paper</summary>

Two of the three marks in the cover illustration point to small experiments you can repeat. In RepoLens, change `50.00` to `60.00` and follow what happens to the citation. In Nano BPE, try `banana`, take one merge and decode the result. In BraTS, the last mark sends you to the scoring protocol. Look for the step that skips patches with fewer than 50 foreground voxels.

[Follow the three traces](docs/field-note.md)

</details>
