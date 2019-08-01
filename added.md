# Special procedures added

## Word clouds
```
pip install wordcloud 
pip install matplotlib

import numpy as np
import pandas as pd
from os import path
from PIL import Image
from wordcloud import WordCloud, STOPWORDS, ImageColorGenerator
import matplotlib.pyplot as plt
% matplotlib inline

new_stopwords1 = ['это', 'хотя', 'кого', 'кроме', 'таких', 'который','какой','тот','стать','дать','один','такой','самый']

words = clean_normal_forms[:] 
sr = new_stopwords1
for word in clean_normal_forms:
    if word in sr:
        words.remove(word)

words = str(words)
words = [i.replace("\\","").replace("\"","").replace("\'","").strip() 
   for i in words.split()]

wc = WordCloud(width = 800, height = 800, 
                background_color ='white', 
                min_font_size = 10,
               collocations = False).generate(str(words))

plt.figure()
plt.imshow(wc, interpolation="bilinear")
plt.axis("off")
plt.show()

wc.to_file("2018.png")
```

## Sorting

```
import collections
def tf(text):
    tf_text = collections.Counter(clean_normal_forms)
    for i in tf_text:
        tf_text[i] = tf_text[i]/float(len(clean_normal_forms))
    return tf_text

print(tf(text))

freq = nltk.FreqDist(tf(text)) 
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))

freq['вциома']

freq.most_common(30)
```

## Removing extra stop-words and characters
**Dasha's way:**    
`clean_tokens` 
```
from nltk.corpus import stopwords
stopwords.words('russian')

clean_tokens1 = tokens[:] # make clean tokens 1, which will be then changed again 
sr = stopwords.words('russian')
for token in tokens:
    if token in sr:
        clean_tokens1.remove(token)

freq = nltk.FreqDist(clean_tokens1) # for checking 
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))

get_ipython().run_line_magic('matplotlib', 'inline') # for cheking 
freq.plot(40, cumulative=False)

freq.most_common(40)
```
Here we still have: 
```
[('это', 552),
 ('–', 373),
 ('россии', 179),
 ('мнения', 175),
 ('опросов', 172),
```
We create new set of stopwords and run then on `clean_tokens1`: 
```
new_stopwords = ['это', '–']

clean_tokens = clean_tokens1[:] 
sr = new_stopwords
for token in tokens:
    if token in sr:
        clean_tokens.remove(token)

freq1.most_common(40)
```
The result is:   
```
[('россии', 179),
 ('мнения', 175),
 ('опросов', 172),
 ('люди', 169),
```

The same approach for `normal_forms`: 
```
nltk.download('wordnet')
from nltk.corpus import wordnet as wn
def get_lemma(word):
    lemma = wn.morphy(word)
    if lemma is None:
        return word
    else:
        return lemma

morph = pymorphy2.MorphAnalyzer()
dict = [morph.parse(word) for word in clean_tokens] 
normal_forms = [word[0].normal_form for word in dict]
print(normal_forms)

freq = nltk.FreqDist(normal_forms) 
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))

freq = FreqDist(normal_forms) 
freq.plot(40, cumulative=False)
```
Look at the distribution and create the list of stop words: 
```
new_stopwords1 = ['тот', 'который', 'такой']

clean_normal_forms = normal_forms[:] 
sr = new_stopwords1
for word in normal_forms:
    if word in sr:
        clean_normal_forms.remove(word)

freq2 = nltk.FreqDist(clean_normal_forms) 
for key, val in freq2.items(): 
    print (str(key) + ':' + str(val))

freq2.most_common(40)
```
The result is:
```
[('опрос', 643),
 ('человек', 404), # 2nd place was for "который" 
 ('мнение', 370),
 ('вопрос', 338),
```

**Katya's approach:**       
Character "-":        
```
import string
def tokenizer(text):
    for elem in set(string.punctuation + '«»…—-–'): ##use this to remove '-' character 
        if elem in text:
            text = text.replace(elem, ' ')
    return(''.join(word for word in text if not word.isdigit()).lower().split())
tokens = tokenizer(text)
print(tokens)
```
Extra words: 
```
from nltk.corpus import stopwords
sr1 = stopwords.words('russian')
sr1.append('это') # add extra words one by one 
print(sr1)

clean_tokens = tokens[:] 
sr = sr1
for token in tokens:
    if token in sr1:
        clean_tokens.remove(token)
```
For normal forms: 
```
from nltk.corpus import stopwords
sr1 = stopwords.words('russian')
sr1.append('это') 
print(sr1)

clean_normal_forms = normal_forms[:] 
sr = sr1
for word in normal_forms:
    if word in sr:
        clean_normal_forms.remove(word)
```


