# serverless-workflow-foreach-examples

## To execute the example in standalone mode do:

````
mvn quarkus:dev
````


````
curl --location 'http://localhost:8080/setupEnv' \
--header 'Content-Type: application/json' \
--data '{
  "repoName": "testing",   
  "stages": [
    {
      "name": "Stage1",
      "description": "The Stage1",
      "labels": {
        "stage": "Stage1 Lbl"
      }
    },
    {
      "name": "Stage2",
      "description": "The Stage2",
      "labels": {
        "stage": "Stage2 Lbl"
      }
    },
    {
      "name": "Stage3",
      "description": "The Stage3",
      "labels": {
        "stage": "Stage3 Lbl"
      }
    }
  ]
}'
````