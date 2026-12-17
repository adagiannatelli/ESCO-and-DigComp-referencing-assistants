# LICENSE NOTICE
"ESCO referencing assistant" by Ada Giannatelli is licensed under CC BY 4.0. To view a copy of this license, visit https://creativecommons.org/licenses/by/4.0/ 

Testing: Francesca Concia

# ESCO referencing prompt (AI assistant)

## How to use this prompt
Upload ESCO files skills_en.csv; broaderRelationsSkillPillar_en.csv; skillGroups_en.csv; skillsHierarchy_en.csv available at (https://esco.ec.europa.eu/en/use-esco)

**Step 1** 
Enter in the AI text field:

> Calculate the frequency of every skillType in this column and sort descending

This is to check AI really opens the uploaded source file

**Step 2**
Enter in the AI text field the prompt and the following text:

> Using the same uploaded CSV, perform this prompt

**Step 3**
Provide upon AI request:

the Course Learning Outcomes - CLO to be referenced, verbatim (1 CLO per row, with possible acronyms spelled out)

the course topic, as comma-separated keywords describing the whole course 

source file name: skills_en.csv

**Step 4**
Confirm / Edit proposed knowledge-field anchors and skills-group anchors

**Step 5**
The AI unpacks the CLO into behavioural atoms. Confirm, edit, add or remove atoms; add keywords if needed. Atoms replace CLOs as operational wording

**Step 6**
AI finds candidate ESCO skills for the CLO. Atom content words become keywords. Any row containing any keyword, in any of its six searchable fields or teacher-provided keywords, becomes a candidate

AI ranks ESCO skills based on 3 criteria (ordering only; it decides nothing)
Evidence kind — a keyword match in preferredLabel and altLabels and in teacher-supplied keywords are graded as the strongest
Distinctiveness — how rare the keyword is across the loaded source (e.g. reputation appears in 2 skills; communication in 308)
Coverage — how many distinct atoms the candidate matches (weighed against distinctiveness: several common words vs one near-unique on-topic one). 
Course-field alignment (ISCED-F fields / skills groups) and skillType (skill-or-competence, then blank that is DigComp areas, then knowledge) feed the ranking; top ten form the skill shortlist

**Step 7**
Choose skills within the shortlist and ask for more if needed; extra keywords trigger a re-search. Zero to three skills are kept. AI checks that every candidate is real, before showing it: preferredLabel and conceptUri of each candidate skill  together in one real record, then shown as bonded pair.  Do the same for the following CLO.

**Step 8**
AI runs a consistency check, and then produces the table. After processing all the CLOs the AI checks across the whole validated ESCO skill set that every kept skill’s official name, description and URI appear exactly in the source.
