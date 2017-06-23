**Working group:** Gabriel Bodard, Paula Granados, Timothy Hill, Gethin Rees, Simona Stoyanova, Valeria Vitale, Polina Yordanova

**Problem**

Discussing the connections between domains of Linked Ancient World Data, such as places (Pelagios), people (SNAP:DRGN), etc.

**Discussion**

After some discussion of using dates (GB argued for numerical expression for simplicity and universality), but ontologies such as PeriodO and GODOT were also considered, we moved on to imagining an implementation of Recogito for identifying person references by querying the SNAP:DRGN sparql endpoint.

The main issue would be that a name search is both problematic (different spellings, alphabets, etc.) and inadequate (thousands of people are likely to exist for relatively common names), so we would need to implement search filtering by place, date, titles, and ideally also standard identifiers (PIR/PBW/Wikidata/etc.).

We considered a follow-up hackathon to actually try to implement this, perhaps based on the modified Recogito code created by the Tudor Letters project.