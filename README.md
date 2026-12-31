Introduction to RDML
--------------------

The RDML file format is developed by the RDML-Consortium and can be used free of 
charge. The RDML file format was created to encourage the exchange, publication, 
revision and reanalysis of raw qPCR data. The core of an RDML file is an experiment, 
not a PCR run. Therefore all the information is collected which is required to 
understand an experiment. The structure of the file format was inspired by a 
database structure. In the file are several master elements, which are then referred 
to in other parts of the file. This structure allows to reduce the amount of 
redundant information and encourages the user to provide useful information.

The master elements are:
- experimenter (contact information of the experimenter)
- documentation (pieces of information to be used at many places)
- dye (dye type, used by targets)
- sample (description of one sample)
- targets (description of targets)
- thermal cycling conditions (description of the cycling conditions)
- experiment (a collection of several qPCR runs)

Each master element has a unique id attribute, by which it can be referenced by 
other elements of the file. This allows to describe the samples and targets only 
once in the file and then reference the reactions in a qPCR plate to this 
information using the respective ids. We suppose that a laboratory will research 
only some targets and therefore will be able to provide this information once. The 
software should allow to extract all the master elements (except the experiment 
element) from one other file when creating a new file and thereby does not require 
the user to fill in all this information by hand. 

In an RDML file the concept of a sample is an absolute identical solution at the 
moment of adding it to the qPCR reaction. Therefore almost all samples require 
different ids. The only exception would be technical replicates, which would be 
considered one sample because they are all made using the solution from one stock. 
Also different dilutions would require different ids, because the solutions are at 
the moment of adding to the qPCR reaction of different concentration. We suggest 
adding the concentration to the id and making it thereby unique.

The concept of a target is one defined PCR reaction: the combination of primers,
probe and dye which amplifies and detects one gene. In a multiplex reaction
several targets are measured in the same solution. The same gene detected with
different primers or a different dye is a different target and requires a
different target id. Targets need to refer to dyes.

Thermal cycling conditions allow to describe the steps a thermocycler goes through 
to amplify the DNA. It is a very flexible way to model all programs. It can also 
be used to describe a regular PCR or a cDNA program.

The experiment contains the data collected during a qPCR run. It can contain a 
number of runs and each run will have several qPCR reactions. Each reaction is made 
using one sample (which is referred to by its id) and several data elements, one for 
each target (also referred by its id). Also a reaction can have several data 
elements, this would be only more than one on multiplex machines recording in one 
run several colors / targets at once. If the reactions are on different plates the 
data should be stored as separate runs. The data elements should contain the 
fluorescence values as initially measured by the machine. They should only be 
corrected for so-called machine background, not normalized to a passive reference 
dye like ROX. The fluorescence values must not be baseline corrected (to allow 
reevaluation of the data) and should not have negative values.  

The documentation elements are the multi-purpose documentation system in an RDML 
file. It is basically a text which has a unique id. What makes it so versatile is 
that from many places in the RDML file a reference can be made to these ids, 
allowing to document almost everything. If for example some samples were treated 
differently, the difference can be described in a documentation element and in the 
samples the id of this element is referred. If other samples thawed by accident, 
a documentation element can be linked to these samples. Each sample can have an 
unlimited amount of these elements and because they are referenced by id, even a 
long description which is used for all samples does not make the file disproportionately 
big. The use of documentation elements is not only limited to 
samples, it can be used at many places in an RDML file. Some elements also have 
description strings. These strings are unique to the element and should be used if 
the description is only required to a few elements.

Please be aware that the strings in an RDML file must be in the unicode format 
utf-8. All elements belong to the XML namespace http://www.rdml.org (see
file_format_notes_v1_4_0_CR.txt).

RDML File Compression and File extensions
RDML files are zip archives with the extension .rdml (preferably) or .rdm. They 
contain the XML data in the file rdml_data.xml. The rules for the content of the 
archive, the compression and the encoding are given in the file format notes of the 
version, for the current version in file_format_notes_v1_4_0_CR.txt.

Digital PCR data are stored as counts in the partitions elements, the values of
the single partitions in table files in the folder partitions of the archive (see
the file format notes).

Files in this repository:
- RDML_v1_3_REC.xsd (latest recommendation)
- RDML_v1_4_CR.xsd (candidate recommendation, may still change)
- RDES_v1_0_REC.txt (simple spreadsheet format for raw data)
 
