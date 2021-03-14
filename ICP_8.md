### ICP-8<br>
### Name: Gireesh Kumar Muppalla<br>
### Email: gmg3b@umkc.edu<br>

### Introduction:<br>

1. To take Three Text Abstract online (news articles, blogs, etc) <br>
2. Perform triplet extraction on the Abstracts by using python and have Triplets ready for ontology <S,P,O>.<br>

3. To create the ontologies from the triplet using Protégé tool and:<br>
• List the unique Predicates.<br>
• List the unique Subjects.<br>
• List the unique Objects. <br>

4. To display your ontologies using VOWL<br>
### Softwares Required:<br>
Python, Jupyter Notebook, CoreNLP ,Protege tool, WebVOWL application.<br>

### Task-1:<br>
1. Required required libraries like stanza and created the CoreNLP client.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/imported_libs_and_started_client.PNG)

2. Created the 3 Abstract's with names Abastact-1, Abstarct-2 and Abstract-3 copied from online novels and read them and collected them in a list.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/Red_the_files.PNG)

### Task-2:<br>

1. Extracted the Triplets using coreNLP Library.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/triplets_1.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/triplets_2.PNG)

### Task-3:<br>

1. Created the entity as person as below, similiarly created Things, Activities, Emotion as entities.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/entity_person.PNG)

2. Created the sub-entity as arrival under Activity entity and similarly have done for other entities.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/arrival_subcalss.PNG)

a. List of Subject<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/all_entities.PNG)<br>

b. List of Objects<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/entities_with_subclasses.PNG)

c. List of Predicates<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/predicates.PNG)

### Task-4:<br>
1. Saved the .owl file from the above task and visualized the same in WEBVOWL ontology.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_8/Documentation/Ontology_Visualization.PNG)

### Summary:

In this Lesson, I have understood how a traditional XML documents can be made to RDF format files. Understood the advantages of RDF over XML file, the purpose of XML file to express their classes and sub classes relationship and properties associated with them and enhanced searching capability of RDF schema.

Also Understood, How RDF Schema uses the RDF/XML design pattern to define classes and properties.
