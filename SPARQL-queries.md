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

4. For how many patients in the dataset(s) available in the FDP, who are diagnosed with COVID-19, do we have (omics) data available with IL-6 protein measurements ?

> `prefix ncit: <http://purl.obolibrary.org/obo/>`

> `prefix mondo: <http://purl.obolibrary.org/obo/mondo.owl/>`

> `select ( count(?subj) as ?number_of_samples_with_IL6 )`

> `where {`

> `?s ncit:NCIT_C41189 ?subj .`

> `?s ncit:NCIT_C173069 ?covid .`

> `?s ncit:NCIT_C74834 ?il6 .`

> `FILTER( ?covid = "YES" )`

> `FILTER( lcase(?il6) != "nan" && "none" )`

> `}`

The result of the query : 

> number_of_samples_with_IL6 = 127

***

5. What is the range and mean value of IL-6 protein for COVID-19 patients in the dataset(s) available in the FDP, split to patient subgroups with a mild (1-3), moderate (4-5) or severe (6+) COVID-19 infection based on a Disease Severity score according to the WHO ordinal scale definition ?

>`prefix ncit: <http://purl.obolibrary.org/obo/>`

>`select * `

>`where { `

>`{ select # MILD SAMPLES WHO SCORE 1-3`

>`(min(xsd:float(?il6)) as ?MILD_min)`

>`(max(xsd:float(?il6)) as ?MILD_max)`

>`(avg(xsd:float(?il6)) as ?MILD_avg)`

>`where {`

>`?s ncit:NCIT_C173069 ?covid .`

>`?s ncit:NCIT_C53511 ?icu .`

>`?s ncit:NCIT_C74834 ?il6 .`

>`?s ncit:NCIT_C178899 ?whoscore .`

>`FILTER( ?covid = "YES" )`

>`FILTER( lcase(?il6) != "nan" && "none" )`

>`FILTER( ?whoscore < "4" )`
>`}`
>`}`

>`UNION`

>`{ select # MODERATE SAMPLES WHO SCORE 4-5`

<details>
<summary>Click to expand code ..</summary>

>`(min(xsd:float(?il6)) as ?MODERATE_min)`

>`(max(xsd:float(?il6)) as ?MODERATE_max)`

>`(avg(xsd:float(?il6)) as ?MODERATE_avg)`

>`where {`

>`?s ncit:NCIT_C173069 ?covid .`

>`?s ncit:NCIT_C53511 ?icu .`

>`?s ncit:NCIT_C74834 ?il6 .`

>`?s ncit:NCIT_C178899 ?whoscore .`

>`FILTER( ?covid = "YES" )`

>`FILTER( lcase(?il6) != "nan" && "none" )`

>`FILTER( ?whoscore > "3" && ?whoscore < "6" )`
>`}`
>`}`

>`UNION`

>`{ select # SEVERE SAMPLES WHO SCORE 6+`

>`(min(xsd:float(?il6)) as ?SEVERE_min)`

>`(max(xsd:float(?il6)) as ?SEVERE_max)`

>`(avg(xsd:float(?il6)) as ?SEVERE_avg)`

>`where {`

>`?s ncit:NCIT_C173069 ?covid .`

>`?s ncit:NCIT_C53511 ?icu .`

>`?s ncit:NCIT_C74834 ?il6 .`

>`?s ncit:NCIT_C178899 ?whoscore .`

>`FILTER( ?covid = "YES" )`

>`FILTER( lcase(?il6) != "nan" && "none" )`

>`FILTER( ?whoscore > "5" )`

>`}`
>`}`
>`}`

</details>

The result of the query : 

<html><body>
<!--StartFragment-->

> MILD_min | MILD_max | MILD_avg | MODERATE_min | MODERATE_max | MODERATE_avg | SEVERE_min | SEVERE_max | SEVERE_avg
> --       | --       | --       | --           | --           | --           | --         | --         | --
> -0.793   | 1.423    | -0.045   |              |              |              |            |            |
>          |          |          | -0.309       | 2.767        | 0.709        |            |            |  
>          |          |          |              |              |              | 0.343      | 2.091      | 1.436

<!--EndFragment-->
</body></html>

***

.. depending on availability of data, one could also think about questions like :

6. What type of biological samples are these measurements derived from ?<br>
`( e.g. systemic, from blood; or local, from a nasal wash, etc. )`

***

.. or, to query other molecular features in other omics layers such as :

7. Which omics datasets contain (targeted) measurements about IL-6, CRP or ferritin ?<br>
`( e.g. on the level of Transcriptomics, Proteomics and/or Metabolomics, etc. )`

***

As a final demonstration, we would like to refer to the [FAIR Data Cube project](https://github.com/Xomics/FAIRDataCube/wiki),<br> 
where [we showcase](https://github.com/Xomics/FAIRDataCube/wiki/3.2-Trusted-World-of-Corona-(TWOC)#example-query) 
a number of other example queries as part of the TWOC demonstrator project.
