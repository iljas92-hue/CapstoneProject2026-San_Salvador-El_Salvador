San Salvador: Spatial and Semantic Signatures of Urban Descriptions



1. Overview



This repository contains datasets and results from a capstone Project at the University of Vienna, winter Semester 2026.

The Project examines how large language models describe San Salvador, El Salvador, across different perspectives and Generation configurations. It compares These descriptions with human written narratives using place name distributions, named Entity overlap, and full text semantic similarity.



Author: Ilja Streit

Contact: via GitHub profile



The repository provides datasets, figures, and Underlying tables. Analysis Notebooks and the final Report are not yet included. The current Contents support inspection and reuse of the results, but do not yet provide a complete reproducible worflow.



2\. Data and File Description



LLM generated descriptions

The cleaned Notebook contains 1.440 descriptions, covering 16 perspectives, 18 model configurations, and five repetitions per combination and perspective.



Model label in dataset			configurations		descriptions

\----------------------------------------------------------------------------

gpt-5.5					8			640

\----------------------------------------------------------------------------

claude-opus-4.8				8			320

\----------------------------------------------------------------------------

gemini-3.5-flash			4			320

\----------------------------------------------------------------------------

Mistral-Large-3				1			80

\----------------------------------------------------------------------------

sonar-reasoning-pro			1			80	

\----------------------------------------------------------------------------



GPT configurations include four temperature Settings without reasoning and four reasoning effort Settings. Claude and Gemini each include four reasoning effort Settings.

The workbook records the perspectives, temperature, reasoning effort, Repetition, description, and reported token usage. Empty configuration fields mean that no value is recorded for that Parameter. 



Human written descriptions

The human dataset contains 16 Sources collected from travel Websites, Blogs, reference Websites, Reddit discussions, and Reuters. The text include English and Spanish material.

Source Information blocks appended to the text files were exclueded from the extraction using GPT.



Repository structure

data/

├── llm/

│   └── Cleaned descriptions, place frequencies,

│       normalization decisions, and reviewed geocoding

├── human/

│   ├── descriptions/

│   │   └── 16 source text files

│   └── Reviewed place mentions and coordinate-status table

└── named\_entities/

&#x20;   └── api\_named\_entities.csv



results/

├── spatial\_signature/

│   ├── llm/

│   └── human/

└── semantic\_signature/

&#x20;   ├── llm/

&#x20;   │   ├── cross\_perspective\_jaccard\_index/

&#x20;   │   ├── cross\_perspective\_cosine\_similarity/

&#x20;   │   └── cross\_configuration\_cosine\_similarity/

&#x20;   ├── human/

&#x20;   ├── llm\_human/

&#x20;   │   ├── jaccard\_index/

&#x20;   │   └── cosine\_similarity/

&#x20;   └── human\_human/



Important files and fields



city\_llm\_descriptions\_cleaned.xlsx: cleaned LLM descriptions and generation metadata.



san\_salvador\_normalization\_audit.csv: saved place name decisions and context specific corrections.



human\_place\_mentions\_normalized.csv: human place candidates, canonical names, review decisions, and text offsets. Rows marked excluded are retained for traceability and were not used as accepted places, for example if they were clearly out of City bounds.



human\_geocoding\_boundary\_check.csv: coordinates and district status for human places, including inside, outside, and unresolved.



api\_named\_entities.csv: API extracted non geographic names from both datasets. The dataset column distinguishes llm and human; entity\_raw preserves the extracted text and entity\_key provides the matching form.



KDE weight tables: place coordinates and mention frequencies used to calculate the density surfaces.



Similarity matrices and summary CSVs: numerical values underlying the heatmaps.



source\_id identifies a human source or an individual LLM description. LLM source IDs use the model-sheet name and Excel row number.



Figure-index CSVs connect figures to their perspectives or configurations.



3\. Methods and Procedures



Place extraction and normalization



Place candidates were extracted using spaCy and subsequently cleaned and normalized. Spelling variants and alternative labels were merged using canonical names, matching rules, fuzzy suggestions, and manual decisions.



Ambiguous names were checked in context where necessary. Excluded labels and saved corrections remain documented in the review tables.



Geocoding and study area



Final place coordinates were obtained using Nominatim, followed by manual review and corrections. Existing reviewed coordinates were reused between datasets where appropriate.



Coordinates were checked against the Distrito de San Salvador polygon. District membership was used for the spatial analysis. The place name Jaccard analysis used retained normalized places before district filtering.



Latitude and longitude are recorded in decimal degrees, using WGS 84.



Spatial signature



The spatial analysis uses frequency weighted Gaussian kernel density estimation:



Projection: WGS 84 / UTM zone 16N, EPSG:32616.



Bandwidth: 500 metres.



Grid-cell size: 100 metres.



Weights: retained place mention frequencies.



Study area mask: Distrito de San Salvador.



Density unit: mentions per square kilometre.



LLM repetitions were pooled within each model/configuration/perspective group for KDE.



The results include 288 LLM KDE maps. Human sources without retained in district points have no KDE map; the source summary table records  their status.



The density values represent mention intensity. They are not normalized by source text length or total mention count, and no boundary edge correction was applied.



Non geographic named entities



The final shared named entity dataset was extracted using gpt-5.5 through the university API.



The extraction included named people, organizations, institutions mentioned as actors, religious figures, cultural works, named events, and traditions. Geographic places and physical destinations were excluded, together with generic unnamed references and forum usernames.



Earlier spaCy, Ollama, and GLiNER experiments were used in the method development, with less success. The shared api\_named\_entities.csv contains the final API extraction.



Jaccard similarity



Jaccard similarity compares sets of unique normalized names. Repeated occurrences of the same matching name within a description do not increase its Jaccard weight.



LLM repetition comparisons use the ten distinct pairs among five repetitions.



AI–human comparisons calculate one score for each LLM repetition against a human source, then average the five scores.



Human–human comparisons compare the unique-name sets of each source pair.



A comparison between one empty and one nonempty set has a score of zero. Two empty sets produce an undefined score. Undefined values are excluded from means, and the AI–human summary tables report the number of valid repetitions.



Cosine similarity



Full descriptions were embedded using OpenAI's text-embedding-3-large, producing 3,072-dimensional vectors. Long texts were divided into chunks, combined using token-weighted averaging, and normalized.



Cosine comparisons include:



Cross-perspective LLM comparisons within a configuration.



Cross-configuration LLM comparisons within a perspective.



AI–human comparisons.



Human–human comparisons.



Between two LLM groups, scores average the 25 cross-description pairs. Within one five-repetition group, scores average ten distinct pairs. AI–human scores average five comparisons.



Tools and limitations



The workflow used Python and Jupyter notebooks in VS Code, with libraries including pandas, NumPy, Matplotlib, spaCy, Shapely, and pyproj, alongside geocoding and language model services.



Important limitations include:



Human sources vary in topic, language, length, and genre.



Place-filtering decisions differed between datasets.



Automated entity extraction may omit names or misclassify references.



Spelling and alias differences can reduce measured name overlap.



Some places fall outside the district.



High semantic similarity does not establish factual accuracy or equivalent lived experience.



4\. License and Usage Conditions



No repository-wide reuse license has been assigned at this stage.



Human source texts remain subject to the rights and conditions of their original publishers and contributors. Their inclusion does not assign a new license to them. Consult the original sources before redistributing or reusing their content.



For academic use of the project results, please acknowledge Ilja Streit and link to this repository. Attribution does not replace any permission required for third party material.



5\. Related Sources and Documentation



Human sources



Source information is retained in the individual text files where available. The collection includes:



Britannica



El Salvador Perspectives



El Salvador Travel



Everything El Salvador



My Latin Life



Six Reddit discussions



Reuters



Visit Latin America



Wikipedia



Wikitravel



Wikivoyage



Examples of original source links:



Britannica: San Salvador



El Salvador Travel: San Salvador



Everything El Salvador



My Latin Life



Visit Latin America



Wikivoyage: San Salvador



