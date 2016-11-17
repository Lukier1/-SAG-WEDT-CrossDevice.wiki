#Platformy, technologie:

Najprawdopodobniej użyjemy aktorów z **Akka** (patrz: systemy agentowe), zatem skupiamy się tutaj na technologiach JVMowych...

**Java/Scala - ogólnie:**
---
- systemy agentowe: **Akka**, JADEX, JADE
- NLP i powiązane / uczenie maszynowe: OpenNLP, ScalaNLP, MLlib (część Apache Spark), Java-ML, xgboost, LingPipe, Stanford NLP, GATE, MALLET, jLDADMM, WordNet::Similarity, ws4j, JWI, JWNL, extJWNL
- inne: sqlite, mongodb, mysql, GraphX (część Apache Spark)

Akka: http://akka.io/

**NLP - bilbioteki, frameworki (JVM):**
---
1. bardziej ogólne, przeznaczone głównie do tokenizacji, stemmingu, etc. (prostszych, częstych operacji na tekście):
  1. OpenNLP: https://opennlp.apache.org/
  2. LingPipe: http://alias-i.com/lingpipe/
  3. Stanford CoreNLP: http://stanfordnlp.github.io/CoreNLP/
2. silniki/frameworki, bardziej rozbudowane i specjalizowane:
  1. biblioteki Stanford NLP: http://nlp.stanford.edu/software/index.shtml
  2. GATE: https://gate.ac.uk/
  3. MALLET: http://mallet.cs.umass.edu/
3. topic modeling (implementacje LDA, etc.):
  1. MALLET: http://mallet.cs.umass.edu/
  2. Stanford Topic Modeling Toolkit: http://nlp.stanford.edu/software/tmt/tmt-0.4/
  3. jLDADMM: https://sourceforge.net/projects/jldadmm/
4. named-entity recognition:
  1. Stanford NER: http://nlp.stanford.edu/software/CRF-NER.shtml
  2. OpenNLP: https://opennlp.apache.org/
  3. LingPipe: http://alias-i.com/lingpipe/
  4. GATE: https://gate.ac.uk/
  5. MALLET (?): http://mallet.cs.umass.edu/

**Stanford NLP libraries** - statistical NLP, deep learning NLP, and rule-based NLP tools for major computational linguistics problems, which can be incorporated into applications with human language technology needs (http://nlp.stanford.edu/software/index.shtml):
- CoreNLP - integrated suite of natural language processing tools for English, Spanish, and (mainland) Chinese in Java, including tokenization, part-of-speech tagging, named entity recognition, parsing, and coreference
- Parser - Implementations of probabilistic natural language parsers in Java: PCFG and dependency parsers, a lexicalized PCFG parser, a super-fast neural-network dependency parser, and a deep learning reranker
- POS tagger - A maximum-entropy (CMM) part-of-speech (POS) tagger for English, Arabic, Chinese, French, German, and Spanish, in Java
- NER (Named-entity recognizer) - A Conditional Random Field (CRF) sequence model, together with well-engineered features for Named Entity Recognition in English, Chinese, German, and Spanish
- RegexNER - Deterministically tag NER sequences with regular expressions.
- Coreference Resolution
- Classifier
- EnglishTokenizer
- TokensRegex
- ...

WordNet
--
**WordNet** - a large lexical database of English (versions: 1.6, 1.7, 2.0, 2.1, 3.0, 3.1 (database files only)): https://wordnet.princeton.edu/

**Dostęp do plików/danych WordNet z Javy:**
- *Java Libraries for Accessing the Princeton Wordnet: Comparison and Evaluation (Mark Finlayson, 2013)*:
https://ai2-s2-pdfs.s3.amazonaws.com/0043/0c80d58d7bcbfe723be49946e01f03e0de2e.pdf
- **JWI**: http://projects.csail.mit.edu/jwi/
- JWNL (stare, nierozwijane)
- extJWNL (kotynuacja JWNL): http://extjwnl.sourceforge.net/
- Javatools, Jawbone, ...

^ Po szybkim zapoznaniu się z artykułem i funkcjonalnościami powyższych, JWI zdaje się być najlepszym wyborem.

**Implementacje metryk [semantycznego] podobieństwa ([semantic] similarity measures):**
- JWordnetSim
- Rita.WordNet
- WNSim
- WordnetSim
- WordNet::Similarity / ws4j

**WordNet::Similarity** -  implements a variety of semantic similarity and relatedness measures based on information found in the lexical database WordNet. In particular, it supports the measures of Resnik, Lin, Jiang-Conrath, Leacock-Chodorow, Hirst-St.Onge, Wu-Palmer, Banerjee-Pedersen, and Patwardhan-Pedersen:
- oryginalny projekt perlowy: http://wn-similarity.sourceforge.net/
- wrapper/reimplementacja powyższego w Javie (**ws4j**): https://code.google.com/archive/p/ws4j/

*"JWI similarity metrics are available via the Java Wordnet::Similarity library (JWS)"*

**Żeby nie było, tutaj garść rzeczy do Pythona:**
---
- systemy agentowe: SPADE, Pykka, Pulsar
- NLP i powiązane / uczenie maszynowe: NLTK, numpy, scipy, scikit-learn, caffe, tensorflow, xgboost
- inne: sqlite, mongodb, mysql, sqlalchemy