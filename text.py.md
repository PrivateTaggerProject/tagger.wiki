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

Dictionary with tokens as keys and Biber tags as values. Any token that is a key will be assigned the biber tag that is its value if it does not already have a Biber tag. This is done in lexical_match().

### basic_features_dict

Dictionary with CLAWS7 tags as keys and Biber tags as values. Any CLAWS7 tag that is a key here will be assigned the biber tag that is its value. This is done in basic_features().

### claws_replacements_dict

Dictionary with CLAWS7 tags as keys and CLAWS7 tags as values. The CLAWS7 tag that is the key will be replaced by the CLAWS7 tag that is the value when parse() calls its replace_in_claws() method. 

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
### basic_features()

Assigns a biber tag based on CLAWS tag. Matches are based on keys and values in self.basic_features_dict.

### lexical_match()

Uses token_match_dict to assign biber tags to tokens. 

### be_aux_tag()
Returns biber tag corresponding to the token of `to be` as an auxiliary verb. Can only be used if it is already known that a verb is an aux verb. Therefore, within Text, this method should only be called by the methods tagging for passive voice, perfect aspect, and progressive aspect.

**Arguments**

_word_: a string representing a token that is already known to be auxilliary `be`

### passives()

Appends tags to main verbs in passive voice clauses. The gap allowed between auxiliary and main verb is determined by _parser_config['passive_range']_. Currently only catches agentless passives and by-passives. 

This method is meant to serve as an example and should be improved.


### phrasal_verbs()

Appends tags to phrasal verbs. The gap allowed between verb and particle determined by _parser_config['phrasal_verb_range']_. 

This method is meant to serve as an example and should be improved.

### proper_nouns()

Appends tags to proper nouns. This is an intentionally simple example so that you can use this
method as a template to add in your own code. Later, proper nouns will be handled by _basic_features()_.