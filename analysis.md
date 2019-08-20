# Analysis of texts 

[[Special add-ons|added]]


## Start 

Create .txt file and put it to the directory.     

In[1]: Packges that we need 
```
import nltk
import pymorphy2
import gensim
import pyLDAvis
```
In[2]: stopwords 
```
from nltk.corpus import stopwords
```
In[3]: open the file 
```
name = '"Sociology2019"'
f_in2 = open('Text2019.txt', 'r')
text = f_in2.read()
```
In[4]: show our text 
```
print (text)
```
## Tokens
In[5]: show tokens (text splitted into words) 
```
tokens = [t for t in text.split()] 
print (tokens)
```
In[6]: write the words in lower cases, delete numbers, etc. 
**What else?**: how to delete "-" character?    
```
import string
def tokenizer(text):
    for elem in set(string.punctuation + '«»…—'):
        if elem in text:
            text = text.replace(elem, ' ')
    return(''.join(word for word in text if not word.isdigit()).lower().split())
tokens = tokenizer(text)
print(tokens)
```
In[7]: count the numbers of time the tokens are met: 
```
freq = nltk.FreqDist(tokens) 
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))
```
In[8]: plot 40 most used tokens
```
get_ipython().run_line_magic('matplotlib', 'inline')
freq.plot(40, cumulative=False)
```
In[9]: stopwords - choose Russian 
```
from nltk.corpus import stopwords
stopwords.words('russian')
```
In[10]: create clean tokens without stopwords 
```
clean_tokens = tokens[:] 
sr = stopwords.words('russian')
for token in tokens:
    if token in sr:
        clean_tokens.remove(token)
```
In[11]: count the numbers of time the tokens without stopwords are met: 
```
freq = nltk.FreqDist(clean_tokens) 
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))
```
In[12]:  plot 40 most used tokens without stopwords 
```
get_ipython().run_line_magic('matplotlib', 'inline')
freq.plot(40, cumulative=False)
```
In[13]: TF (frequency of each token occurrence to all tokens in the text   
Here it is counted for all `tokens`, not cleaned. 
```
import collections
def tf(text):
    tf_text = collections.Counter(tokens)
    for i in tf_text:
        tf_text[i] = tf_text[i]/float(len(tokens))
    return tf_text

print(tf(text))
```

## Bag of words 
In[14]: 
```
def tokenizer(text):
    for elem in set(string.punctuation + '«»…—'):
        if elem in text:
            text = text.replace(elem, ' ')
    return(''.join(word for word in text if not word.isdigit()).lower().split())

bag_of_words = tokenizer(text)[1:] #why 1? We deleted the first word 
print(bag_of_words) #they are not clean_tokens
```
In[15]: Number of words 
```
word_us_numb = len(bag_of_words)
print('The number of total word usage in the book', name, ': ', word_us_numb)
```
In[16]: number of word with different forms 
```
set_of_words = set(bag_of_words)
word_form_numb = len(set_of_words)
print('The number of different word forms in the book', name, ': ', word_form_numb)
```
In[17]: Average word length
```
lens_of_words = [len(word) for word in bag_of_words]
print('Average word length in the book', name, ': ', round(sum(lens_of_words)/len(lens_of_words),2))
```
In[18]: Libraries for Plot 
```
import collections as cl #библиотека для подсчета в списке количества элементов
from matplotlib import pyplot as plt #библиотека для построения диаграммы
get_ipython().run_line_magic('matplotlib', 'inline')
dist_distr = cl.Counter(lens_of_words)
sorted_elems = sorted(dist_distr.items())
keys = [i[0] for i in sorted_elems]
values = [i[1] for i in sorted_elems]
```
In[19]: Plot 
```
plt.title('Length of words in a text')
plt.xlabel('Length of word', fontsize=14)
plt.ylabel('Number of words', fontsize=14)
plt.plot(keys, values, 'ro')
plt.plot(keys, values)
```
In[20]: Average length of sentence
```
bag_of_sentences = [sent for sent in text.split('.') if (sent != '') ]
list_of_bags = [tokenizer(sent) for sent in bag_of_sentences]
lens_of_sentences = [len(list) for list in list_of_bags]
average_len_of_sentence = round(sum(lens_of_sentences)/len(lens_of_sentences), 2)
print('Average length of sentence in the text', name, ': ', average_len_of_sentence)
```
In[22]: For plot of sentences 
```
dist_distr = cl.Counter(lens_of_sentences)
sorted_elems = sorted(dist_distr.items())
keys = [i[0] for i in sorted_elems]
values = [i[1] for i in sorted_elems]
```
In[23]: Plot 
```
plt.title('Length of sentences in a text')
plt.xlabel('Length of sentence', fontsize=14)
plt.ylabel('Number of sentences', fontsize=14)
#plt.plot(keys, values, 'ro')
plt.plot(keys, values)
```
## Back to clean tokens: Lemmas (initial forms of the words)  
In[24]: we again produce `clean tokens`
```
from nltk.corpus import stopwords
clean_tokens = bag_of_words[:]
for token in bag_of_words: 
    if token in stopwords.words('russian'): 
        clean_tokens.remove(token) 
```
In[27]: import packages for lemmas 
```
nltk.download('wordnet')
from nltk.corpus import wordnet as wn
def get_lemma(word):
    lemma = wn.morphy(word)
    if lemma is None:
        return word
    else:
        return lemma
```
In[32]: create set of lemmas (normal forms) 
```
morph = pymorphy2.MorphAnalyzer()
dict = [morph.parse(word) for word in bag_of_words] #обработанный с помощью парсера словарь слов с информацией о каждом слове (!) OR clean_tokens should be here, depending on the used names 
normal_forms = [word[0].normal_form for word in dict]
print(normal_forms)
```
In[33]: count frequencies 
```
freq = nltk.FreqDist(normal_forms) 
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))
```
In[34]: plot +40 top normal forms 
```
get_ipython().run_line_magic('matplotlib', 'inline')
freq.plot(40, cumulative=False)
```
In[35]: number of unique lemmas in general 
```
lemms = list(set(normal_forms))
print('The number of unique lemmas in', name, ': ', len(lemms)) #число лем - длина набора нормальных форм
```
In[36]: number of unique lemmas as nouns 
```
noun_lemms = [word[0].normal_form for word in dict if (word[0].tag.POS=='NOUN')] #существительные находятся по тегу NOUN
print('The number of unique lemmas in nouns: ', len(set(noun_lemms)))
```
In[39]: frequency of lemmas as nouns 
```
freq = nltk.FreqDist(noun_lemms) #количество существительных
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))
```
In[40]: plot for lemmas as nouns 
```
freq = FreqDist(noun_lemms) 
freq.plot(40, cumulative=False)
```
In[41]: install and use NumPy 
```
#!pip install NumPy
import numpy as np
```
In[43]: The 1-st place from the most frequent nouns 
```
set_noun_lemms = list(set(noun_lemms))
noun_occurs = [normal_forms.count(word) for word in set_noun_lemms] #встречаемость каждой леммы сущ в тексте
arr = np.array(noun_occurs)
top_noun_index = arr.argsort()[::-1]
top_noun = set_noun_lemms[top_noun_index[0]] #самое частотное существительное
print('The 1-st place from the most frequent nouns in the text', name, ' is taken by the word "', set_noun_lemms[top_noun_index[0]], '", that is used ', noun_occurs[top_noun_index[0]], ' times')
```
In[44]: Lemmas as adjectives 
```
adj_lemms = [word[0].normal_form for word in dict if (word[0].tag.POS=='ADJF' or word[0].tag.POS=='ADJS')] #прилагательные находятся по тегам ADJF и ADJS
print('The number of unique lemmas in adjectives', name, ': ', len(set(adj_lemms)))
```
In[45]:
```
set_adj_lemms = list(set(adj_lemms))
adj_occurs = [normal_forms.count(word) for word in set_adj_lemms] #встречаемость каждой леммы прил в тексте
arr = np.array(adj_occurs)
top_adj_index = arr.argsort()[::-1]
top_adj = set_adj_lemms[top_adj_index[0]] #самое частотное прилагательное
print('The 1-st place from the most frequent adjectives in the text', name, ' is taken by the word "', set_adj_lemms[top_adj_index[0]], '", that is used ', adj_occurs[top_adj_index[0]], ' times')
```
In[46]:
```
freq = nltk.FreqDist(adj_lemms) #количество прил
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))
```
In[47]: plot 
```
freq = FreqDist(adj_lemms) 
freq.plot(40, cumulative=False)
```
In[48]: Lemms as verbs 
```
verb_lemms = [word[0].normal_form for word in dict if (word[0].tag.POS=='VERB' or word[0].tag.POS=='INFN')] #глаголы находятся по тегам VERB и INF
print('The number of unique lemmas in verbs', name, ': ', len(set(verb_lemms)))
```
In[49]:
```
set_verb_lemms = list(set(verb_lemms))
verb_occurs = [normal_forms.count(word) for word in set_verb_lemms] #встречаемость каждой леммы глаг в тексте
arr = np.array(verb_occurs)
top_verb_index = arr.argsort()[::-1]
top_verb = set_verb_lemms[top_verb_index[0]] #самый частотный глагол
print('The 1-st place from the most frequent verbs in the text', name, ' is taken by the word "', set_verb_lemms[top_verb_index[0]], '", that is used ', verb_occurs[top_verb_index[0]], ' times')
```
In[50]:
```
freq = nltk.FreqDist(verb_lemms) #количество глаголов
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))
```
In[51]: Plot 
```
freq = FreqDist(verb_lemms) 
freq.plot(40, cumulative=False)
```
## Bigrams 
In[52]: The frequency of bigrams with the most frequent noun
```
print('The frequency of bigrams with the most frequent noun "', top_noun, '":')
tnb = [] #создается и заполняется список слов, образующих биграммы с частотным существительным
for i in range(len(normal_forms)):
    if normal_forms[i] == top_noun:
        tnb.append(normal_forms[i-1])
        tnb.append(normal_forms[i+1])
set_tn = list(set(tnb))
noun_occurs = [tnb.count(word) for word in set_tn] #встречаемость биграммы частотного сущ с каждым из слов, с которыми это частотное слово встречается в тексте
arr_noun = np.array(noun_occurs)
top_noun_index = arr_noun.argsort()[::-1]
s = 1
for i in top_noun_index:
    if noun_occurs[i] > 3:
        print(s,'. ', top_noun, ' + ', set_tn[i], ': ', noun_occurs[i], ' times')
        s += 1
```
In[55]: Choose your own noun
```
word = "вциома"
tnb = [] #создается и заполняется список слов, образующих биграммы с частотным существительным
for i in range(len(normal_forms)):
    if normal_forms[i] == word:
        tnb.append(normal_forms[i-1])
set_tn = list(set(tnb))
noun_occurs = [tnb.count(word) for word in set_tn] #встречаемость биграммы частотного сущ с каждым из слов, с которыми это частотное слово встречается в тексте
arr_noun = np.array(noun_occurs)
top_noun_index = arr_noun.argsort()[::-1]
s = 1
for i in top_noun_index:
    if noun_occurs[i] > 3:
        print(s,'. ', word, ' + ', set_tn[i], ': ', noun_occurs[i], ' times')
        s += 1
```
In[56]: The frequency of bigrams with the most frequent adjective
```
print('The frequency of bigrams with the most frequent adjective "', top_adj, '":')
tab = [] #создается и заполняется список слов, образующих биграммы с частотным прилагательным
for i in range(len(normal_forms)):
    if normal_forms[i] == top_adj:
        tab.append(normal_forms[i-1])
        tab.append(normal_forms[i+1])
set_ta = list(set(tab))
adj_occurs = [tab.count(word) for word in set_ta] #встречаемость биграммы частотного прил с каждым из слов, с которыми это частотное слово встречается в тексте
arr_adj = np.array(adj_occurs)
top_adj_index = arr_adj.argsort()[::-1]
s = 1
for i in top_adj_index:
    if adj_occurs[i] > 3:
        print(s, '. ', top_adj, ' + ', set_ta[i], ': ', adj_occurs[i], ' times')
        s += 1
```
In[57]: Choose your adjective
```
word = "социологический"
tnb = [] #создается и заполняется список слов, образующих биграммы с прилагательным 
for i in range(len(normal_forms)):
    if normal_forms[i] == word:
        tnb.append(normal_forms[i-1])
        tnb.append(normal_forms[i+1])
set_tn = list(set(tnb))
adj_occurs = [tnb.count(word) for word in set_tn] #встречаемость биграммы частотного сущ с каждым из слов, с которыми это частотное слово встречается в тексте
arr_adj = np.array(adj_occurs)
top_adj_index = arr_adj.argsort()[::-1]
s = 1
for i in top_adj_index:
    if adj_occurs[i] > 2:
        print(s,'. ', word, ' + ', set_tn[i], ': ', adj_occurs[i], ' times')
        s += 1
```
In[58]: The frequency of bigrams with the most frequent verb
```
print('The frequency of bigrams with the most frequent verb "', top_verb, '":')
tvb = [] #создается и заполняется список слов, образующих биграммы с частотным глаголом
for i in range(len(normal_forms)):
    if normal_forms[i] == top_verb:
        tvb.append(normal_forms[i - 1])
        tvb.append(normal_forms[i + 1])
set_tv = list(set(tvb))
verb_occurs = [tvb.count(word) for word in set_tv] #встречаемость биграммы частотного глагола с каждым из слов, с которыми это частотное слово встречается в тексте
arr_verb = np.array(verb_occurs)
top_verb_index = arr_verb.argsort()[::-1]
s = 1
for i in top_verb_index:
    if verb_occurs[i] > 3:
        print(s, '. ', top_verb, ' + ', set_tv[i], ': ', verb_occurs[i], ' times')
        s += 1
```
In[59]: Choose your verb 
```
word = "рассказать"
tnb = [] #создается и заполняется список слов, образующих биграммы с прилагательным 
for i in range(len(normal_forms)):
    if normal_forms[i] == word:
        tnb.append(normal_forms[i-1])
        tnb.append(normal_forms[i+1])
set_tn = list(set(tnb))
verb_occurs = [tnb.count(word) for word in set_tn] #встречаемость биграммы частотного сущ с каждым из слов, с которыми это частотное слово встречается в тексте
arr_verb = np.array(verb_occurs)
top_verb_index = arr_verb.argsort()[::-1]
s = 1
for i in top_verb_index:
    if verb_occurs[i] > 3:
        print(s,'. ', word, ' + ', set_tn[i], ': ', verb_occurs[i], ' times')
        s += 1
```

## Co-occurence matrix for networks 
In[61]: again, normal forms 
```
freq = nltk.FreqDist(normal_forms) 
for key, val in freq.items(): 
    print (str(key) + ':' + str(val))
```
In[62]: again plot - just to check   
```
freq = FreqDist(normal_forms) 
freq.plot(40, cumulative=False)
```
In[65]: clean normal forms 
```
def tokenizer(normal_forms):
    for elem in set(string.punctuation + '-'+'–'):
        if elem in text:
            text = text.replace(elem, ' ')
    return(''.join(word for word in text if not word.isdigit()).lower().split())
```
In[66]: bigrams 
```
bigrams = {word: [] for word in set(normal_forms)} 
```
In[67]: bigrams 
```
for i in range(len(normal_forms)-1): #проходимся по всему списку слов normal_forms (до последнего элемента)
    bigrams[normal_forms[i]].append(normal_forms[i+1]) #добавляем в список биграмм для i-го слова i+1-ое слово

print(bigrams)
```
In[69]: enumerate bigrams 
```
E = {}
for i,a in enumerate(bigrams):
    S = bigrams[a]; S.sort()
    T = {}; c = S[0]; n = 0
    for z in S:
        if z == c: n = n+1
        else: T[c] = n; c = z; n = 1
    T[c] = n
    print(str(i+1),a,T)
    E[a] = [i+1,T]
```
In[70]: Create Pajek file 
```
net = open("pajek.net", "w")
n = len(E)
net.write('{0}{1}\n'.format('*vertices ',n))
for i,a in enumerate(E):
    net.write('{0} "{1}"\n'.format(E[a][0], a))
net.write("*arcs\n")
for a in E:
    i = E[a][0]
    for b in E[a][1]:
        j = E[b][0]; k = E[a][1][b]
        net.write('{0} {1} {2}\n'.format(i,j,k))
net.close()
```
or Other way 
In[72]: the same as before 
```
bigrams = {word: [] for word in set(normal_forms)} 
```
In[73]: the same as before 
```
for i in range(len(normal_forms)-1): #проходимся по всему списку слов normal_forms (до последнего элемента)
    bigrams[normal_forms[i]].append(normal_forms[i+1]) #добавляем в список биграмм для i-го слова i+1-ое слово
 
print(bigrams)
```
In[75]: enumerate bigrams 
```
E = {}
for i,a in enumerate(bigrams):  
  S = sorted(bigrams[a]); T = {}
  if S:
    c = S[0]; n = 0
    for z in S:
      if z == c: n = n+1
      else: T[c] = n; c = z; n = 1
    T[c] = n;
  E[a] = [i+1,T]
print(i+1,a,T)
```
In[76]: Pajek file 
```
net = open("pajek.net", "w")
net.write('*vertices {0}\n'.format(len(E)))
for i,a in enumerate(E): net.write('{0} "{1}"\n'.format(E[a][0],a))
net.write("*arcs\n")
for a in E:
  for b in E[a][1]:
    net.write('{0} {1} {2}\n'.format(E[a][0],E[b][0],E[a][1][b]))
net.close()
```


# Analysis of networks 
Open network     
Delete loops    
Bidirected arcs to edges -- SUM    
Line cut     
Islands    

Network with deleted loops - Input degree - Extract according to partition (used for visualization)
