# Planning

## Introduction
This body of work is motivated by a desire to combine the retention befits of spaced repetition with the dynamic language generation offered by LLMs. I have recently started learning French and wish to extend conventional flash card learning to be more dynamic and varried.

## Desired outcomes
- Spaced repetition of learnt/learning vocabulary, presented in dynamic, full sentances/phrases.
- The scope will be limited to reading and writting (at least for now).

### Pros of Anki style flash cards
- Spaced repetition optimizes recall and learning.
- The student can easily customize the study program to include vocabulary relevant to them.

### Cons of Anki style flash cards
- Flash cards of words in isolation does not improve broader communication/comprehension ability.
- Flash cards of words in sentances leads to recognising familiar full sentances, rather than meaning.

### Pros of reading open text
- The student is constantly exposed to new, dynamic sentances with context.

### Cons of reading open text
- No intentional spaced repetition; a student may learn a new word, only to not see it for another month, by which point the word is forgotten.
- The level of the text may be difficult to control, leading to too many known or unknown words for effective learning.

## Means of achieving outcomes
I would like the backbone of this tool to be a database of words in the foreign language, with 'compentency score' and 'date of last recall' fields associated with each word. I beleive that a database of lemmas (words roots) rather than distict words is the best way of achieving this. I breifly flirted with the idea of a more implict LLM style encoding of the known vs unknown parts of a language however this would ultimiately be too difficult to implement and maintain.

The 'compentency score' and 'date of last recall' would allow the tool to calculate some kind of 'probability of recall' score for each word, allowing words that are most likely to have been forgotten to be surfaced to the student.

### Evaluation of success
The easiest method of evaluation is of course **self-evaluation**. In a manner similar to Anki flashcards, after the correct answer is revealed the student is prompted to evaluate their response, potentially on a scale such as (incorrect, tough recall, normal recall, effortless recall). 

For longer bodies of text in reading exercises, a LingQ style self-evaluation could be used where the user highlights unfamiliar/forgotten vocabulary. 

Along with LLM tools for generating text, there are also tools for evaluating accuracy of a translation. This could potentially be used as a means of evaluating the retention/ability of the student. Accuracy of translation scores should also incorporate/be accompanied by a conventional grammar/spell-checker.

## Additional features
### LingQ style reading
Although I have not used LingQ extensively, I 