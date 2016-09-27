### Documentary Heritage Sample Queries
*** 
##REST Queries 

##SPARQL Queries

>   Find all Library records - show title and creator/

PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>  PREFIX dc:<http://purl.org/dc/elements/1.1/>  PREFIX ecrm:<http://erlangen-crm.org/current/>  
SELECT  * WHERE {
?object rdf:type ecrm:E84_Information_Carrier.
?object dc:creator ?creator.
?object dc:title ?title .
}
limit 100