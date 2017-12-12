# Overview

_Text()_ is a class in text.py that processes CLAWS tagged texts. When Text is instantiated, it reads a CLAWS file and converts it to a list of sentences (_self.sents_). Each sentence is a tuple of token-tag pairs, which are represented as a two-item list. 

_Text()_'s _parse()_ method adds a third item in every sentence's lists of token-tag pairs. This third item is a list of Biber tags; each of the five items in this list is an empty string when _parse()_ is first called:
```
['', '', '', '', '']
```
parse() then iterates through every sentence in _self.sents_ and calls multiple tagging methods on each sentence. The tagging methods  add Biber tags into the Biber tag list. The list, _self.parsers_, determines which tagging methods are called.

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

After adding your method to _self.parsers_, you can instantiate a Text() class on a file and call _parse()_ like this:

```
from text import Text
t = Text('/filepath/goes/here')
biber_tagged_text = t.parse()
```

And that's it!

# Basic Use

### Loading a text file into the Text class

```
from text import Text
t = Text(your_filepath)
```

### Accessing the sentences in a text

```
t.sents
```

### Converting CLAWS Tags to Biber Tags

```
t.parse()
```

# text.py

## class Text

### Class variables

### sentence_delimiter	

String used in _re.split_ to split sentences in CLAWS tagged texts.

### word_tag_delimiter

Regular expression pattern used as first argument in _re.split_ to separate tokens from tags.

### parser_config

Dictionary that can be used by methods called in parse(). Stores the settings used when adding Biber Tags that we might want to adjust later or leave up to the user.

### lexicon_dict

Dictionary of word data imported from lexicon.py that is used for miscellaneous purposes in tagging methods.

### token_match_dict

Dictionary with tokens as keys and Biber tags as values. Any token that is a key will be assigned the biber tag that is its value if it does not already have a Biber tag. This is done in Text().lexical_match().

### basic_features_dict

Dictionary with CLAWS7 tags as keys and Biber tags as values. Any CLAWS7 tag that is a key here will be assigned the biber tag that is its value. This is done in Text().basic_features().

### claws_replacements_dict

Dictionary with CLAWS7 tags as keys and CLAWS7 tags as values. The CLAWS7 tag that is the key will be replaced by the CLAWS7 tag that is the value when Text().parse() calls its replace_in_claws() method. 

## Methods

### tokens()

Returns a list of tagged tokens without sentence boundaries. 

### freq_dist()

Returns a dictionary of word, tag frequencies, or word and tag. Returns tags by default.
        
**Keyword arguments:**

_element_i_: Index of the tag-token pair used in the frequency distribution. Set to 0 for tokens, 1 for tags, or None or False for (token, tag)

_formatting_func_: a function used on each item in the frequency distribution. Set to a non-true value if no function is wanted (e.g. None, False)
            
**Examples:**

Frequency distribution of lowercase tokens:
```
t = Text('example_texts/1+HI+HT+HI-HI-HI-HI+FH-HT-HT-HT+NNNN+0142743.cls')
t.freq_dist(0, str.lower)
```
Frequency distribution of (token, tag) tuples.
```
t = Text('example_texts/1+HI+HT+HI-HI-HI-HI+FH-HT-HT-HT+NNNN+0142743.cls')
t.freq_dist(None)
```

### parse()

Calls the items in _self.parsers_ on every sentence in self.sents. Returns a list of tuples (sentences)  of lists (CLAWS-tagged tokens with Biber-tags appended to them).

Items in a sentence (_tuple_) consist of a word (_str_), CLAWS tag (_str_), and a biber tag (_list_ of 5 _str_).

**Example input:**
```
(['Fee', 'NN1'], ['which', 'DDQ'], ['applies', 'VVZ'], ['in', 'II'], ['the', 'AT'], ['event', 'NN1'], ['that', 'CST'], ['ANZ', 'NP1'], ['issues', 'VVZ'], ['a', 'AT1'], ['customer', 'NN1'], ['with', 'IW'], ['a', 'AT1'], ['temporary', 'JJ'], [',', ','], ['single-use', 'JJ'], ['Security', 'NN1'], ['Device', 'NN1'], ['Code(s)', 'NN2'], ['to', 'TO'], ['use', 'VVI'], ['when', 'RRQ'], ['the', 'AT'], ['customer', 'NN1'], ["'s", 'GE'], ['Security', 'NN1'], ['Device', 'NN1'], ['has', 'VHZ'], ['been', 'VBN'], ['lost', 'VVN'], [',', ','], ['stolen', 'VVN'], ['or', 'CC'], ['misplaced', 'JJ'], ['.', '.'])
```

**Example output:**
```
(['Fee', 'NN1', ['', '', '', '', '']], ['which', 'DDQ', ['', '', '', '', '']], ['applies', 'VVZ', ['', '', '', '', '']], ['in', 'II', ['', '', '', '', '']], ['the', 'AT', ['', '', '', '', '']], ['event', 'NN1', ['', '', '', '', '']], ['that', 'CST', ['', '', '', '', '']], ['ANZ', 'NP1', ['nps', '', '', '', '']], ['issues', 'VVZ', ['', '', '', '', '']], ['a', 'AT1', ['', '', '', '', '']], ['customer', 'NN1', ['', '', '', '', '']], ['with', 'IW', ['', '', '', '', '']], ['a', 'AT1', ['', '', '', '', '']], ['temporary', 'JJ', ['', '', '', '', '']], [',', ',', [',', '', '', '', '']], ['single-use', 'JJ', ['', '', '', '', '']], ['Security', 'NN1', ['', '', '', '', '']], ['Device', 'NN1', ['', '', '', '', '']], ['Code(s)', 'NN2', ['', '', '', '', '']], ['to', 'TO', ['', '', '', '', '']], ['use', 'VVI', ['', '', '', '', '']], ['when', 'RRQ', ['', '', '', '', '']], ['the', 'AT', ['', '', '', '', '']], ['customer', 'NN1', ['', '', '', '', '']], ["'s", 'GE', ['', '', '', '', '']], ['Security', 'NN1', ['', '', '', '', '']], ['Device', 'NN1', ['', '', '', '', '']], ['has', 'VHZ', ['', '', '', '', '']], ['been', 'VBN', ['', '', '', '', '']], ['lost', 'VVN', ['vpsv', '', 'agls', 'xvbn', '']], [',', ',', [',', '', '', '', '']], ['stolen', 'VVN', ['vpsv', '', 'agls', 'xvbn', '']], ['or', 'CC', ['', '', '', '', '']], ['misplaced', 'JJ', ['', '', '', '', '']], ['.', '.', ['.', 'clp', '', '', '']])
```
Note that Biber Tags that have not yet been implemented result in a list of empty strings. i.e.: 
```
['', '', '', '', '',]
```

### phrasal_verbs()

Appends tags to phrasal verbs. The gap allowed between verb and particle determined by _parser_config['phrasal_verb_range']_. 

This method is meant to serve as an example and should be improved.

### sent_tails()

Returns specified number of tokens after an index
        
**Arguments:**

_sent_: a sentence from self.sents

_start_: the index that the sentence tail starts at
        
**Keyword Arguments:**

_tail_length_: the length of the tail. Setting tail length to a negative index will return a tail up until that index in a sentence. For example, tail_length=-1 would the rest of a sentence.

_ind_: an integer representing the index of subitems in sent. _sent=0_ returns a list of words and _sent=1_ returns a list of tags

_entity_: a string that determines the value of ind. Value must be "tags" or "words" for it to do anything.

**Example:**
```
>>> s = (['Your', 'APPGE'], ['password', 'NN1'], ['should', 'VM'], ['have', 'VHI'], ['no', 'AT'], ['spaces', 'NN2'], ['or', 'CC'], ['symbols', 'NN2'], ['.', '.'])
>>> t.sent_tails(s, 3, tail_length=4, entity='tags')
['AT', 'NN2', 'CC', 'NN2']
>>> t.sent_tails(s, 3)
(['no', 'AT'], ['spaces', 'NN2'], ['or', 'CC'], ['symbols', 'NN2'])
```

### passives()

Appends tags to main verbs in passive voice clauses. The gap allowed between auxiliary and main verb is determined by _parser_config['passive_range']_. Currently only catches agentless passives and by-passives. 

This method is meant to serve as an example and should be improved.

### proper_nouns()

Appends tags to proper nouns. This is an intentionally simple example so that you can use this
method as a template to add in your own code. Later, proper nouns will be handled by _basic_features()_.