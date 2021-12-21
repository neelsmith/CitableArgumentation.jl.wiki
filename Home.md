# Planning for `CitableArgumentation`

- write prose in markdown
- use structured tags to identify claims and sources



## Project organization

A "project" is a single folder of plain-text files (and probably should allow arbitrary nesting of subfolders).  Markdown is supported, as is Obsidian's added syntax for internal links bracketed by `[[` and ``]]``. 

One subfolder named `topics` is special: all files in it identify a single topic ("subject" in the scheme discussed below), and may include tags introduced by `#` to annotate a formal proof claim.



## Models

The package is inspired by and draws on two apps:

1. [Evidentia](https://evidentiasoftware.com)'s formalization of arguments about genealogical research
2. [Obsidian](https://obsidian.md)'s network using simple links in markdown




## Taxonomy of argumentation

`CitableArgumentation` allows you to create a network of content in markdown that you can use with any markdown-aware application (include Obsidian).  It takes from Evidentia the scheme for formalizing claims consisting of:

- subjects
- sources
- claims 


### Subjects

Subjects are the entities you're making arguments about.  They could be people, places or events, for example.  In a `CA` project, each subject is represented by a file in the special `topics` folder.  File names are used as identifiers for linking (but `CA` will permit YAML configuration of a URN for the subject).  You can discuss the subject identified by the 


### Sources

Sources are scholarly resources identified by URNs.

### Claims

Claims have a fixed, limited vocabulary linking subject and source.  This works well for the requirements of genealogy where at least a core set of types of claims (birth or death date, place of birth or death, etc.) can be readily identified.

This implies that in formalizing a scholarly argument, you need to define a vocabulary (typology) of claims for the domain you're working in.  For the first application of `CA`, I will document and apply a vocabulary for arguments about chronology that was developed by students in successive offerings of my Holy Cross course "Archaeology and Time."

Claims are expressed using tags beginning with the pound sign `#`.  These are also recognized in Obsidian, and can be used in Obsidian both for automating searching your network of files, and for visual highlighting of graph visualizations (e.g., with [the Juggl plugin](https://juggl.io/Juggl) for Obsidian).

