Learn Python from scratch by building a message classifier. Start with a simple rule that flags messages as spam. Then train a model on labelled examples and investigate why it gets a prediction wrong.

Each lesson includes notes, Python examples, expected output, a practice exercise, and a worked solution.

## What you'll learn

| Lessons | Topics | What you'll build |
| --- | --- | --- |
| [01–03](https://sasank-456.github.io/python-for-ai-notes/#l1) | Variables, conditions, loops, and functions | A rule that classifies messages by score |
| [04–05](https://sasank-456.github.io/python-for-ai-notes/#l4) | Lists, dictionaries, tuples, sets, comprehensions, lambda, map, and filter | A text cleaner and word counter |
| [06–07](https://sasank-456.github.io/python-for-ai-notes/#l6) | Iterators, generators, decorators, classes, inheritance, and abstraction | A reusable keyword classifier |
| [08–11](https://sasank-456.github.io/python-for-ai-notes/#l8) | Virtual environments, error handling, files, modules, and packages | A workflow for reading and writing TXT, CSV, JSON, and PDF files |
| [12–14](https://sasank-456.github.io/python-for-ai-notes/#l12) | HTTP APIs, async programming, type hints, logging, debugging, and testing | An API client and tests for classification rules |
| [15](https://sasank-456.github.io/python-for-ai-notes/#l15) | Feature extraction, nearest-neighbour classification, and accuracy | A trained spam classifier compared with a simple baseline |

## How to practise

1. [Start with Lesson 1](https://sasank-456.github.io/python-for-ai-notes/#l1). You can read the entire workbook in your browser.
2. To run the first example, copy it into a file named `lesson_01.py`. Use Python 3.10 or newer.
3. Open a terminal in the folder where you saved the file and run `python lesson_01.py`.
4. Compare your output with the workbook. Change the score, predict the new result, and run it again.
5. Try the exercise before expanding **Show solution**.

## Final project

Why does the classifier flag “free lunch” as spam? In [Lesson 15](https://sasank-456.github.io/python-for-ai-notes/#l15), you'll trace how the model compares messages, discover what happens when two examples tie, and test whether changing their order changes the prediction.

The project uses four test messages to make every prediction easy to inspect. You'll need a larger, more varied test set to assess real-world performance.

## Repository contents

The [GitHub repository](https://github.com/sasank-456/python-for-ai-notes) hosts the workbook as [index.html](./index.html). The separate scripts, notebook, and support files mentioned in the workbook are not included here. Lesson 12 requires the local API helper. The first seven lessons and the final classifier use only Python's standard library.
