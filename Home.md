Unlike all previous benchmarks which are either micro benchmarks or benchmarks for very specific domains, BigFrame is actually a Benchmark Generator targeting next-generation big data analytics. Given BigFrame, a user now can generate her own benchmark tailored to her special needs, according to the Data variety, volume and velocity she specified. 

We thank the US National Science Foundation for supporting this project!

## User Documentation
There is a small corpus of helpful documents on BigFrame. The [bigframe-users](https://groups.google.com/forum/#!forum/bigframe-users) mailing list is a helpful resource for beginners

* [Slides for BigFrame](http://www4.comp.polyu.edu.hk/~cszahe/publications/hadoop_summit_2013.pptx) (A brief introduction about BigFrame is presented in Hadoop Submit 2013.)
* [Paper describes our main idea](http://www4.comp.polyu.edu.hk/~cszahe/publications/paper.pdf) 
* [[BigFrame User Guide]] A tutorial talks about how to use BigFrame.

### Workflows
BigFrame provides a variety of workflows involving different combinations of data types, which are characterized by specific application domains (in short, app domains). The current version has implemented a Business Intelligence app domain, which provides relational data, nested textual data, and graph data. We will implement more app domains in the future. Users can pick the workflows to benchmark their systems against as per their need. Listing below some of the possible workflows categorized based on data they process. This, by no means, is an exhaustive list and we will keep adding more workflows.

* [Relational data only](https://github.com/bigframeteam/BigFrame/wiki/Workflow:-Relational-only)
* [Text data only](https://github.com/bigframeteam/BigFrame/wiki/Workflow:-Text-only)
* [Mix of relational and text data](https://github.com/bigframeteam/BigFrame/wiki/Workflow:-Relational-and-Text)
* [[Mix of relational, text and graph data]]

## Developer Documentation
For people who are interested in contributing:

[[Developer Guide]]