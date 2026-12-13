# Andrej Karpathy's Lectures as Notebooks

These notebooks are **not part of *Neural Networks by Example***. They are read-along
companions to two lectures by [Andrej Karpathy](https://karpathy.ai/): his spoken
explanations, transcribed, interleaved with the code and screens from his videos. All
credit for the material is his. Please watch the originals; the notebooks only make it
easier to read along, search, and run the code.

| Notebook | Original lecture | His materials |
|---|---|---|
| [micrograd.ipynb](micrograd.ipynb) (clean edition) · [micrograd_verbatim.ipynb](micrograd_verbatim.ipynb) | ▶ [The spelled-out intro to neural networks and backpropagation: building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (2h25m) | [micrograd](https://github.com/karpathy/micrograd) · [lecture notebooks](https://github.com/karpathy/nn-zero-to-hero/tree/master/lectures/micrograd) · [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) |
| [deep_dive_into_llms.ipynb](deep_dive_into_llms.ipynb) | ▶ [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) (3h31m) | [karpathy.ai](https://karpathy.ai/) |

How they relate to the course: micrograd builds by hand the backpropagation of
[Part 7](../07_backpropagation.ipynb) and the autograd that PyTorch provides in
[Part 9](../09_pytorch_xor.ipynb). The LLM deep dive picks up where the
[Afterword](../AFTERWORD.md) leaves off, following the full training stack of a language
model.

## How the notebooks were made

- **His words.** Each video was transcribed with Whisper (large-v3-turbo), checked word by
  word against YouTube's captions, and corrected only for recognition errors: names,
  terms, misheard and dropped words. Nothing was rephrased or shortened.
- **His code (micrograd).** Every code cell is what was on his screen at the moment he ran
  it, read from the video frames: each intermediate version of `Value`, the small
  experiments, the gradient checks. The result was checked against his published lecture
  notebooks and the values printed on screen.
- **His screens (LLM deep dive).** Text he shows (prompts and model replies, token ids,
  training logs, excerpts from papers and web pages) is reproduced verbatim and names its
  source; that material belongs to its authors. Diagrams and the paper plots he shows are
  redrawn in Python rather than pasted as screenshots, so they are our versions of his
  figures. Plots traced from published figures are approximate and say so.
- **Headings and notes.** Section headings are the videos' own chapter titles, each linking
  to that moment in the video. Short notes marked *Editor's note* are ours.

## micrograd: clean edition

[micrograd.ipynb](micrograd.ipynb) removes the mistakes he made on camera and then fixed,
together with the narration about them, as if they never happened. Errors he sets up on
purpose to teach something are kept: `a + b` before `__add__` exists, adding or
multiplying plain numbers before they are wrapped, `2 * a` before `__rmul__`, `a / b` and
`a - b` before those operations exist, and the whole chapter about a node used multiple
times. [micrograd_verbatim.ipynb](micrograd_verbatim.ipynb) keeps everything as recorded.

| Mistake in the video | In the clean edition |
|---|---|
| `__repr__` missing its closing `)` (0:19:44) | the corrected method from the start |
| `L` drawn before it had a label (0:28:38) | `L.label = 'L'` from the start |
| `out._backward = _backward()` calls the function instead of storing it, causing `'NoneType' object is not callable` (1:13:41) | `out._backward = _backward` from the start |
| `exp`'s backward uses `=` instead of `+=` (1:31:42, flagged in the video by an on-screen note) | `+=` |
| Python 2 style `print list(...)` (1:46:24) | removed |
| `sum(...)` generator not parenthesized (1:47:40) | the parenthesized version only |
| `.weights[0]` instead of `.w[0]` (1:55:36) | removed |
| `n.parameters()` called on a network built from the old classes (2:00:48) | removed |
| gradients never reset before `.backward()` in the manual steps and the training loop (2:10:24) | his zero-grad lines are in place from the first step; the bug discussion is removed |

Two consequences: in the clean edition the editor's random seed was re-chosen so the
correct descent still slows down, oversteps at the larger step size, and ends low, as he
narrates. And the near-zero loss he reaches with the buggy updates cannot be reached
with correct gradients, as he explains himself in the verbatim edition.

## Running the notebooks

The saved outputs make them readable without executing anything. To run them:

```bash
python3 -m pip install numpy matplotlib jupyter torch micrograd graphviz plotly
brew install graphviz          # or: sudo apt install graphviz (draws the micrograd graphs)
python3 -m jupyter lab
```

The two interactive figures in the LLM notebook need Jupyter or VS Code; static viewers
such as GitHub show them as blank.

## License

**Deep Dive into LLMs like ChatGPT.** The video's description carries this notice from
Karpathy:

> **Educational Use Licensing**
> This video is freely available for educational and internal training purposes.
> Educators, students, schools, universities, nonprofit institutions, businesses, and
> individual learners may use this content freely for lessons, courses, internal training,
> and learning activities, provided they do not engage in commercial resale,
> redistribution, external commercial use, or modify content to misrepresent its intent.

This notebook is shared on those terms: free of charge, for learning only, with no
commercial use. Its text is his, transcribed without rewording; everything that is ours
(the redrawn figures and the editor's notes) is marked as such.

**Building micrograd.** The code comes from Karpathy's
[micrograd](https://github.com/karpathy/micrograd) and
[nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) repositories,
© Andrej Karpathy, under the MIT License ([LICENSE-karpathy](LICENSE-karpathy)). The
lecture text is his, transcribed from his public video for non-commercial study, with links
to the original. The clean edition's changes are listed [above](#micrograd-clean-edition)
so it does not misrepresent the recording.

[← Back to the course overview](../README.md)
