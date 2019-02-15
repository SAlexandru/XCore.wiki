### XCore - A Tool for Software Analysis Tool Development

**Repository structure**

* ro.lrg.xcore - the actual tool source code
* ro.lrg.insider - an Eclipse plugin that can be used by other XCore-based tools for user interaction purposes
* ro.lrg.exampletool - a demo tool developed using XCore

**Install**

* Requirements: Java 1.8, Eclipse Oxygen.3a Release (4.7.3a) 

* Procedure: simply copy ro.lrg.xcore_x.y.z.jar (from the _latest_ folder) and drop it into the _dropins_ folder corresponding to your Eclipse installation folder

**Why?** 

* [What does it do?](https://github.com/SAlexandru/XCore/wiki/Why)

**Tutorials**
* [Tutorial 1](https://github.com/SAlexandru/XCore/wiki/Tutorial-1-:-Basic-Usage) - learn the basic usage of XCore
* [Tutorial 2](https://youtu.be/hS__IvbJeQk) - a screencast for learning the basic usage of XCore (very similar but based on XCore 1.2 version)

Anti-Pattern|Semantically sound|Instances|TPs|TP Observations|Close TPs|Close TP Observations|FPs|FPs Observations|Discussion
---|---|---|---|---|---|---|---|---|---
fprintf/1/deref:init/~TRUE|yes|1|1|/Users/pepi/Documents/NotBackedUp/sow7/raw/u2/STAMP/srpm_sources/bltk.x86_64/bltk/tools/time/bltk_time.c:82:arg-1/deref:init/value-FALSE/fprintf|||||but the path looks unfeasible
g_once_init_enter/0/deref:init/~TRUE|yes|1|1|srpm_sources/vino.x86_64/vino-3.10.1/server/vino-server.c:299:arg-0/deref:init/value-FALSE/g_once_init_enter|||||
