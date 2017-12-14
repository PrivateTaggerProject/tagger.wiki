# Overview

_Text()_ is a class in text.py that processes CLAWS tagged texts. When Text is instantiated, it reads a CLAWS file and converts it to a list of sentences. Each sentence is a tuple of token-tag pairs, which are represented as a two-item list. 
```
>>> from text import Text
>>> t = Text('/home/mike/corpora/Mini-CORE_tagd_H/1+HI+HT+HI-HI-HI-HI+HT-HT-HT-HT+NNNN+0151604.cls')
>>> print(t.sents[5])
(['If', 'CS'], ['you', 'PPY'], ['have', 'VH0'], ['any', 'DD'], ['credit', 'NN1'], ['cards', 'NN2'], ['that', 'CST'], ['are', 'VBR'], ['maxed', 'VVN'], ['out', 'RP'], [',', ','], ['cut', 'VV0'], ['them', 'PPHO2'], ['in', 'II'], ['half', 'DB'], ['.', '.'])
```
_Text()_'s _parse()_ method adds a third item in every sentence's lists of token-tag pairs. This third item is a list of Biber tags; each of the five items in this list is an empty string when _parse()_ is first called:
```
['', '', '', '', '']
```
parse() then iterates through every sentence in _self.sents_ and calls multiple tagging methods on each sentence. The tagging methods  add Biber tags into the Biber tag list. The list, _self.parsers_, determines which tagging methods are called.

_Corpus()_ is a class in corpus.py that makes every text in a corpus into a Text object. Corpus().convert() converts all CLAWS tagged texts in a directory (and its subdirectories) into a Biber tagged text. It makes a new directory in the process. This can be done using the following:

```
from corpus import Corpus
c = Corpus('/home/mike/corpora/Mini-CORE_tagd_H')
c.convert('/home/mike/corpora/Mini-CORE_tagd_H_BTT')
```

# How to Contribute by Making a Tagger

Biber tags are added in _text.py_ by the _Text()_ class. You can easily add new methods in this class to tag additional features.

Making your own tagging method is simple. _proper_nouns()_ was designed to serve as a basic template that you can easily insert your own code into:
```
def proper_nouns(self, sent):
    """Adds Biber tags for proper nouns."""
    for i, (word, tag, biber_tags) in enumerate(sent):

        if tag == 'NP' or tag == 'NP1':
            # Sets the first item in the biber tag to the singular proper noun tag
            sent[i][2][0] = 'nps'
        elif tag == 'NP2':
            sent[i][2][0] = 'np'

    return sent
```
But perhaps the example below will also help:
```
def your_tagging_method(self, sent):
    """Adds Biber tags for proper nouns."""
    for i, (word, tag, biber_tags) in enumerate(sent):
        # Insert your code here
    return sent
```
Just follow these basic guidelines:

* A tagging method must only tag one sentence, not whole texts. 

* A tagging method must return one sentence.

* The positional arguments of your tagging method must be _self_ and _sent_. 

* Use the same terms to name your variables that are already in use (e.g. _sent_, _word_, _tag_, _biber_tags_).

* When writing your code, take into account Biber tags that may have already been added to the sentence by other tagging methods.

* Write a [docstring](https://www.python.org/dev/peps/pep-0257/) describing your method.

Here is what your method's input (the _sent_ positional argument) might look like:
```
(['Fee', 'NN1', ['', '', '', '', '']], ['which', 'DDQ', ['', '', '', '', '']], ['applies', 'VVZ', ['', '', '', '', '']], ['in', 'II', ['', '', '', '', '']], ['the', 'AT', ['', '', '', '', '']], ['event', 'NN1', ['', '', '', '', '']], ['that', 'CST', ['', '', '', '', '']], ['ANZ', 'NP1', ['', '', '', '', '']], ['issues', 'VVZ', ['', '', '', '', '']], ['a', 'AT1', ['', '', '', '', '']], ['customer', 'NN1', ['', '', '', '', '']], ['with', 'IW', ['', '', '', '', '']], ['a', 'AT1', ['', '', '', '', '']], ['temporary', 'JJ', ['', '', '', '', '']], [',', ',', ['', '', '', '', '']], ['single-use', 'JJ', ['', '', '', '', '']], ['Security', 'NN1', ['', '', '', '', '']], ['Device', 'NN1', ['', '', '', '', '']], ['Code(s)', 'NN2', ['', '', '', '', '']], ['to', 'TO', ['', '', '', '', '']], ['use', 'VVI', ['', '', '', '', '']], ['when', 'RRQ', ['', '', '', '', '']], ['the', 'AT', ['', '', '', '', '']], ['customer', 'NN1', ['', '', '', '', '']], ["'s", 'GE', ['', '', '', '', '']], ['Security', 'NN1', ['', '', '', '', '']], ['Device', 'NN1', ['', '', '', '', '']], ['has', 'VHZ', ['', '', '', '', '']], ['been', 'VBN', ['', '', '', '', '']], ['lost', 'VVN', ['', '', '', '', '']], [',', ',', ['', '', '', '', '']], ['stolen', 'VVN', ['', '', '', '', '']], ['or', 'CC', ['', '', '', '', '']], ['misplaced', 'JJ', ['', '', '', '', '']], ['.', '.', ['', '', '', '', '']])
```
And below is an example of the output of the example above after being passed as an argument to _passives()_. Scroll to the end to actually see the Biber tags.
```
(['Fee', 'NN1', ['', '', '', '', '']], ['which', 'DDQ', ['', '', '', '', '']], ['applies', 'VVZ', ['', '', '', '', '']], ['in', 'II', ['', '', '', '', '']], ['the', 'AT', ['', '', '', '', '']], ['event', 'NN1', ['', '', '', '', '']], ['that', 'CST', ['', '', '', '', '']], ['ANZ', 'NP1', ['', '', '', '', '']], ['issues', 'VVZ', ['', '', '', '', '']], ['a', 'AT1', ['', '', '', '', '']], ['customer', 'NN1', ['', '', '', '', '']], ['with', 'IW', ['', '', '', '', '']], ['a', 'AT1', ['', '', '', '', '']], ['temporary', 'JJ', ['', '', '', '', '']], [',', ',', ['', '', '', '', '']], ['single-use', 'JJ', ['', '', '', '', '']], ['Security', 'NN1', ['', '', '', '', '']], ['Device', 'NN1', ['', '', '', '', '']], ['Code(s)', 'NN2', ['', '', '', '', '']], ['to', 'TO', ['', '', '', '', '']], ['use', 'VVI', ['', '', '', '', '']], ['when', 'RRQ', ['', '', '', '', '']], ['the', 'AT', ['', '', '', '', '']], ['customer', 'NN1', ['', '', '', '', '']], ["'s", 'GE', ['', '', '', '', '']], ['Security', 'NN1', ['', '', '', '', '']], ['Device', 'NN1', ['', '', '', '', '']], ['has', 'VHZ', ['', '', '', '', '']], ['been', 'VBN', ['', '', '', '', '']], ['lost', 'VVN', ['vpsv', '', 'agls', 'xvbn', '']], [',', ',', ['', '', '', '', '']], ['stolen', 'VVN', ['vpsv', '', 'agls', 'xvbn', '']], ['or', 'CC', ['', '', '', '', '']], ['misplaced', 'JJ', ['', '', '', '', '']], ['.', '.', ['', '', '', '', '']])
``` 

To test out your method on a text, you must add it to the _self.parsers_ list. This list is found in the first line of the __init__ method:
```
def __init__(self, filepath, register='written', encoding='UTF-8', open_errors='ignore'):
    self.parsers = [self.replace_in_claws,
                        self.phrasal_verbs,
                        self.passives,
                        self.proper_nouns,
                        self.basic_features,
                        self.modal_nec,
                        self.lexical_match]
```

After adding your method to _self.parsers_, you can instantiate a Text() class on a file and call _parse()_, which will add a biber tag to every token-tag pair in the text:

```
from text import Text
t = Text('/home/mike/corpora/Mini-CORE_tagd_H/1+HI+HT+HI-HI-HI-HI+HT-HT-HT-HT+NNNN+0151604.cls')
biber_tagged_text = t.parse()
```

# When shouldn't you make a tagger?

With certain features, assigning a Biber tag is only a matter of matching a token, a tag, or a token-tag pair. The _basic_matcher()_ method can easily deal with these. If you are dealing with a feature that occurs only at the word level, especially if it is close-classed, then don't overlook the possibility of using this method.

__basic_matcher()_ works by looking up keys in three dictionaries. For _basic_matcher()_ to tag a new tag, all you have to do is add an entry into one of the dictionaries below:

1. _tag_match_ in _tag_match.py_, which has strings of CLAWS tags as keys and assigns a Biber tag based only on a CLAWS tag.
2. _token_match_ in _token_match.py_, which has strings of CLAWS tags as keys and assigns a Biber tag based only on the token.
3. _token_tag_match_ in _token_tag_match.py_, which has 2-item tuples consisting of a token string and a CLAWS tag string, and assigns a Biber tag based on the token and the CLAWS tag.
 
While the keys of each dictionary represent different types of information, the values in all three are Biber tags represented as a tuple of tuples. Item [0] in each sub-tuple must be a string representing the value of a Biber tag field (e.g. "md"), and item[1] in each sub-tuple must be an integer representing the index of the Biber tag field where the previous value occurs. Below are some examples:

md+pos+++

`(('md', 0), ('pos', 1))`


xnot++not++0

`(('xnot', 0), ('not', 2), ('0', 4))`


zz++++

`(('zz', 0),)`
