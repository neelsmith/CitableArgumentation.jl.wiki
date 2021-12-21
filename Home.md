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

Subjects are the entities you're making arguments about.  They could be people, places or events, for example.  In a `CA` project, they are represented by files in a special `topics` folder.  These are just plain-text files; file names as identifiers for linking (but probably permit YAML configuration of a URN for the subject).  You can discuss the subject identified by the 


### Sources

### Claims

Claims have a fixed, limited vocabulary linking subject and source.  This works well for the requirements of genealogy where at least a core set of types of claims (birth or death date, place of birth or death, etc.) can be readily identified.

The

