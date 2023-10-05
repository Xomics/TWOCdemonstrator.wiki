### Example queries on the TWOC FDP (SPARQL)

As one goal of this project is to demonstrate (federated) SPARQL queries on the TWOC FAIR data points, we have defined a number of human readable questions which are to be translated to SPARQL queries.

***

1. How many patients in the dataset(s) available in the FDP are diagnosed with COVID-19 ?

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `select ( count(?covid) as ?number_of_COVID19_cases )`

> `where {`

> `?s mondo:C173069 ?covid .`

> `FILTER (?covid = true)`

> `}`

The result of the query : 

> number_of_COVID19_cases = 241

***

2. What is the distribution in hospitalization status for these COVID-19 patients ?

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `prefix ncit: <http://purl.obolibrary.org/obo/>`

> `select (count(?s) as ?count) ?status`

> `where {`

> `?s mondo:C173069 ?covid .`

> `?s ncit:NCIT_C166244 ?status .`

> `FILTER (?covid = true)`

> `}`

> `GROUP BY ?status`

The result of the query :

<html> <body>
<!--StartFragment-->

> count | status
>    -- | --
>   104 | Hospital
>    92 | ICU
>    45 | Home

<!--EndFragment-->
</body> </html>

***

3. What is the distribution of the COVID-19 Disease Severity scores for these COVID-19 patients ?

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `prefix ncit: <http://purl.obolibrary.org/obo/>`

> `select`

> `?status`

> `(count(?s) as ?counts_WHO) (?whoscore as ?WHO_score)`

> `(count(?s) as ?counts_CCI) (?cci as ?Charlson_Comorbidity_Index)`

> `where {`

> `?s mondo:C173069 ?covid .`

> `?s ncit:NCIT_C166244 ?status .`

> `{ ?s ncit:NCIT_C178899 ?whoscore } UNION { ?s ncit:NCIT_C176422 ?cci } .`

> `FILTER (?covid = true)`

> `}`

> `GROUP BY ?status ?whoscore ?cci`

The result of the query :


<html> <body>
<!--StartFragment-->

> status   | counts_WHO | WHO_score | counts_CCI | Charlson_Comorbidity_Index
> --       |--          |--         |--          |--
> Home     | 8          | 1         | 8          |  
> Home     | 37         | 2         | 37         |  
> Hospital | 3          | 2         | 3          |  
> Hospital | 20         | 3         | 20         |  
> ..       | ..         | ..        | ..         | .. 

<!--EndFragment-->
</body> </html>

<details>
<summary>Click to expand full table ..</summary>
<html> <body>
<!--StartFragment-->

> status   | counts_WHO | WHO_score | counts_CCI | Charlson_Comorbidity_Index
> --       |--          |--         |--          |--
> ..       | ..         | ..        | ..         | ..
> Hospital | 28         | 4         | 28         |  
> Hospital | 2          | 5         | 2          |  
> Hospital | 1          | 7         | 1          |  
> Hospital | 8          |           | 8          | 0
> Hospital | 9          |           | 9          | 1
> Hospital | 8          |           | 8          | 2
> Hospital | 3          |           | 3          | 3
> Hospital | 7          |           | 7          | 4
> Hospital | 4          |           | 4          | 5
> Hospital | 5          |           | 5          | 6
> Hospital | 4          |           | 4          | 7
> Hospital | 2          |           | 2          | 8
> ICU      | 2          | 3         | 2          |  
> ICU      | 13         | 4         | 13         |  
> ICU      | 11         | 5         | 11         |  
> ICU      | 6          | 6         | 6          |  
> ICU      | 9          | 7         | 9          |  
> ICU      | 1          | 8         | 1          |  
> ICU      | 1          |           | 1          | 0
> ICU      | 10         |           | 10         | 1
> ICU      | 12         |           | 12         | 2
> ICU      | 10         |           | 10         | 3
> ICU      | 4          |           | 4          | 4
> ICU      | 3          |           | 3          | 5
> ICU      | 1          |           | 1          | 6
> ICU      | 6          |           | 6          | 7
> ICU      | 2          |           | 2          | 9
> ICU      | 1          |           | 1          | 11

<!--EndFragment-->
</body> </html>
</details>

***

4. For how many patients in the dataset who are diagnosed with COVID-19 and who are ICU admitted do we have omics data available ?

> `PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>`

> `prefix ex: <http://example.com/>`

> `prefix obo: <http://purl.obolibrary.org/obo/>`

> `prefix edam: <http://edamontology.org/>`

> `prefix sio: <http://semanticscience.org/resource/>`

> `prefix xsd: <http://www.w3.org/2001/XMLSchema#>`

> `prefix ncit: <http://purl.obolibrary.org/obo/>`

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `prefix gecko: <http://purl.obolibrary.org/obo/gecko.owl/>`

> `prefix exo: <http://purl.obolibrary.org/obo/exo.owl/>`

> `select (count(?s) as ?Number_of_Covid19_Diagnosed_ICU_admitted)`

> `where {`

> `?s mondo:C173069 ?covid .`

> `?s ncit:NCIT_C53511 ?icu .`

> `FILTER (?covid = true)`

> `FILTER (?icu = true)`

> `}`

> The result of the query : Number_of_Covid19_Diagnosed_ICU_admitted = 92

***

5. What type of biological samples are these measurements derived from ?
`( e.g. systemic, from blood; or local, from a nasal wash, etc. )`

***

6. Which omics datasets contain (targeted) measurements about IL6, CRP or ferritin ?
`( e.g. on the level of Transcriptomics, Proteomics and/or Metabolomics, etc. )`

***

7. What is the range, mean and median value of CRP for COVID-19 patients admitted at the ICU, split to patient subgroups with a mild, moderate or severe COVID-19 infection Disease Severity score according to the WHO ordinal scale definition ?

> `PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>`

> `prefix ex: <http://example.com/>`

> `prefix obo: <http://purl.obolibrary.org/obo/>`

> `prefix edam: <http://edamontology.org/>`

> `prefix sio: <http://semanticscience.org/resource/>`

> `prefix xsd: <http://www.w3.org/2001/XMLSchema#>`

> `prefix ncit: <http://purl.obolibrary.org/obo/>`

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `prefix gecko: <http://purl.obolibrary.org/obo/gecko.owl/>`

> `prefix exo: <http://purl.obolibrary.org/obo/exo.owl/>`

> `SELECT  (min(?crp) as ?min)`

> `(max(?crp) as ?max)`

> `WHERE { `

> `?s ncit:NCIT_C64548 ?crp .`

> `?s ncit:NCIT_C166244 ?o .`
 
> `?s ncit:NCIT_C178899 ?whoscore .`

> `}`

***

8. What is the range, mean and median value of IL6 for COVID-19 patients admitted at the ICU, split to patient subgroups with a mild, moderate or severe COVID-19 infection Disease Severity score according to the WHO ordinal scale definition ?

> `PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>`

> `prefix ex: <http://example.com/>`

> `prefix obo: <http://purl.obolibrary.org/obo/>`

> `prefix edam: <http://edamontology.org/>`

> `prefix sio: <http://semanticscience.org/resource/>`

> `prefix xsd: <http://www.w3.org/2001/XMLSchema#>`

> `prefix ncit: <http://purl.obolibrary.org/obo/>`

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `prefix gecko: <http://purl.obolibrary.org/obo/gecko.owl/>`

> `prefix exo: <http://purl.obolibrary.org/obo/exo.owl/>`

> `PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>`

> `prefix ex: <http://example.com/>`

> `prefix obo: <http://purl.obolibrary.org/obo/>`

> `prefix edam: <http://edamontology.org/>`

> `prefix sio: <http://semanticscience.org/resource/>`

> `prefix xsd: <http://www.w3.org/2001/XMLSchema#>`

> `prefix ncit: <http://purl.obolibrary.org/obo/>`

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `prefix gecko: <http://purl.obolibrary.org/obo/gecko.owl/>`

> `prefix exo: <http://purl.obolibrary.org/obo/exo.owl/>`

> `SELECT (MIN(?IL6) AS ?min) `

> `(MAX(?IL6) AS ?max) `

> `WHERE { `

> `?s ncit:NCIT_C74834 ?IL6 .`

> `?s ncit:NCIT_C166244 ?o .`

> `?s ncit:NCIT_C178899 ?whoscore .`

> `}`

***

9. What is the range, mean and median value of ferritin for COVID-19 patients admitted at the ICU, split to patient subgroups with a mild, moderate or severe COVID-19 infection Disease Severity score according to the WHO ordinal scale definition ?

> `PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>`

> `prefix ex: <http://example.com/>`

> `prefix obo: <http://purl.obolibrary.org/obo/>`

> `prefix edam: <http://edamontology.org/>`

> `prefix sio: <http://semanticscience.org/resource/>`

> `prefix xsd: <http://www.w3.org/2001/XMLSchema#>`

> `prefix ncit: <http://purl.obolibrary.org/obo/>`

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `prefix gecko: <http://purl.obolibrary.org/obo/gecko.owl/>`

> `prefix exo: <http://purl.obolibrary.org/obo/exo.owl/>`

> `SELECT (MIN(?ferritin) AS ?min)`

> `(MAX(?ferritin) AS ?max)`

> `WHERE {`

> `?s ncit:NCIT_C74737 ?ferritin .`

> `?s ncit:NCIT_C166244 ?o .`

> `?s ncit:NCIT_C178899 ?whoscore .`

> `}`

***