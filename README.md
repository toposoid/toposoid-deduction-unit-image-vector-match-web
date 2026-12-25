# toposoid-deduction-unit-image-vector-match-web
This is a WEB API that works as a microservice within the toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice makes inferences by matching images to a knowledge database.

[![Test And Build](https://github.com/toposoid/toposoid-deduction-unit-image-vector-match-web/actions/workflows/action.yml/badge.svg)](https://github.com/toposoid/toposoid-deduction-unit-image-vector-match-web/actions/workflows/action.yml)

* API Image
    * Input
    * <img width="1018" src="https://github.com/toposoid/toposoid-deduction-unit-image-vector-match-web/assets/82787843/9a84a768-b33b-4bcd-be79-352c7be28e58">
    * Output
    * <img width="1026" src="https://github.com/toposoid/toposoid-deduction-unit-image-vector-match-web/assets/82787843/cc2b3243-bba9-491e-a1cb-2e266c773141">

## Requirements
* Docker version 29.4.x, or late
* docker-compose version 5.1.x
* The following microservices must be running
    * scala-data-accessor-neo4j-web
    * toposoid-common-nlp-japanese-web
    * toposoid-common-nlp-english-web
    * toposoid-common-image-recognition-web
    * data-accessor-weaviate-web
    * data-accessor-redis-web
    * semitechnologies/weaviate
    * neo4j

## Recommended Environment For Standalone
* Required: at least 16GB of RAM
* Required: at least 40G of HDD(Total required Docker Image size)
* Please understand that since we are dealing with large models such as LLM, the Dockerfile size is large and the required machine SPEC is high.


## Setup For Standalone
```bssh
docker compose up
```
The first startup takes a long time until docker pull finishes.
## Usage
- Execute the following on the Docker host.
```bash
# Please refer to the following for information on registering data to try deduction.
# ref. https://github.com/toposoid/toposoid-knowledge-register-web
#for example
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-image-vector-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-image-vector-match-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
    "premiseList": [],
    "premiseLogicRelation": [],
    "claimList": [
        {
            "sentence": "猫が２匹います。",
            "lang": "ja_JP",
            "extentInfoJson": "{}",
            "isNegativeSentence": false,
            "knowledgeForImages":[{
                "id": "",
                "imageReference": {
                    "reference": {
                        "url": "'$URL'",
                        "surface": "猫が",
                        "surfaceIndex": 0,
                        "isWholeSentence": false,
                        "originalUrlOrReference": "http://images.cocodataset.org/val2017/000000039769.jpg"},
                    "x": 0,
                    "y": 0,
                    "width": -1,
                    "height": -1
                }
            }],
            "knowledgeForTables": [],
            "knowledgeForDocument": {
              "id": "",
              "filename": "",
              "url": "",
              "titleOfTopPage": ""
            },
            "documentPageReference": {
              "pageNo": -1,
              "references": [],
              "tableOfContents": [],
              "headlines": []                
            }
        }
    ],
    "claimLogicRelation": [
    ]
}' http://localhost:9002/registerForManual
```
```bash
# Deduction
cat <<'EOT' > template.sh
TARGET_JSON=$(cat <<EOF
 { "analyzedSentenceObjects": [
    {
      "nodeMap": {
        "4adf4814-455e-426c-a51a-92421559bc73-2": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "います。",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "います。",
            "normalizedNameYomi": "いる?居る",
            "parentId": -1,
            "isDenialWord": false,
            "normalizedName": "射る",
            "currentId": 2,
            "morphemes": [
              "動詞,*,母音動詞,基本連用形",
              "接尾辞,動詞性接尾辞,動詞性接尾辞ます型,基本形",
              "特殊,句点,*,*"
            ],
            "isMainSection": true,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "文末"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        },
        "4adf4814-455e-426c-a51a-92421559bc73-1": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "２": "数量"
            },
            "rangeExpressions": {
              "２": {
                "prefix": "",
                "quantity": "2",
                "unit": "匹",
                "range": "2"
              }
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "２匹",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "にひき",
            "normalizedNameYomi": "にひき",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "２",
            "currentId": 1,
            "morphemes": [
              "名詞,数詞,*,*",
              "接尾辞,名詞性名詞助数辞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "無格"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-1",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        },
        "4adf4814-455e-426c-a51a-92421559bc73-0": {
          "localContext": {
            "domains": {
              "ペット": "家庭・暮らし"
            },
            "categories": {
              "ペット": "動物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": [
              {
                "source": "http://images.cocodataset.org/val2017/000000039769.jpg",
                "url": "$URL",
                "featureInputType": 0,
                "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
                "featureExtendedFields": {},
                "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73",
                "featureId": "$FEATURE_ID",
                "featureType": 1
              }
            ]
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "ペットが",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "ぺっとが",
            "normalizedNameYomi": "ぺっと",
            "parentId": 2,
            "isDenialWord": false,
            "normalizedName": "ペット",
            "currentId": 0,
            "morphemes": [
              "名詞,普通名詞,*,*",
              "助詞,格助詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "ガ格"
          },
          "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
          "nodeId": "4adf4814-455e-426c-a51a-92421559bc73-0",
          "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73"
        }
      },
      "edgeList": [
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sourceId": "4adf4814-455e-426c-a51a-92421559bc73-1",
          "logicType": "-",
          "caseStr": "無格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "sourceId": "4adf4814-455e-426c-a51a-92421559bc73-0",
          "logicType": "-",
          "caseStr": "ガ格"
        }
      ],
      "knowledgeBaseSemiGlobalNode": {
        "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
        "localContextForFeature": {
          "lang": "ja_JP",
          "knowledgeFeatureReferences": []
        },
        "sentenceType": 1,
        "documentId": "4adf4814-455e-426c-a51a-92421559bc73",
        "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73",
        "sentence": "ペットが２匹います。"
      },
      "deductionResult": {
        "authenticityType": 0,
        "coveredPropositionEdges": $COVERED_EDGES,
        "evidenceKnowledgeList": [],
        "deductionPhaseType": 1
      }
    }
  ],
  "deductionConfiguration": {
    "actionModeType": 2,
    "llmModel": "",
    "llmModelHyperParameters": {},
    "maxTargetKnowledgeCount": 10
  }
}
EOF
)
EOT

TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-image-vector-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-image-vector-match-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && FEATURE_ID=$(basename "$URL" .jpg) && DEDUCTION_OUTPUT=$(COVERED_EDGES="[]" && source template.sh && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d "$TARGET_JSON" http://localhost:9101/execute) &&  COVERED_EDGES=$(echo $DEDUCTION_OUTPUT | jq '.. | .coveredPropositionEdges? // empty') && source template.sh && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' --data-binary @- <<< "$TARGET_JSON" http://localhost:9104/execute
```

## Output
```json
[
  {
    "propositionId": "00844155-4f2c-40ae-8935-3c45ea2ad260",
    "sentenceId": "4adf4814-455e-426c-a51a-92421559bc73",
    "coveredPropositionEdges": [
      {
        "sourceNode": {
          "terminalSurface": "ペットが",
          "terminalId": "4adf4814-455e-426c-a51a-92421559bc73-0",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2a813-d205-702d-a1bc-7e5129789c74",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2a813-d208-700c-a03e-4a0a5faf4ece",
                "featureType": 1,
                "similarity": 0.9506547
              },
              "nodeType": 1,
              "deductionUnit": "ClauseImageMatch",
              "nodeId": "01a2a813-d208-700c-a03e-4a0a5faf4ece",
              "sentenceId": "01a2a813-d206-7186-ab3e-4a5f94448021",
              "isDenialWord": false,
              "caseNameOnEdge": "ガ格"
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "います。",
          "terminalId": "4adf4814-455e-426c-a51a-92421559bc73-2",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2a813-d205-702d-a1bc-7e5129789c74",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "",
                "featureType": -1,
                "similarity": -1
              },
              "nodeType": 1,
              "deductionUnit": "ClauseImageMatch",
              "nodeId": "01a2a813-d206-7186-ab3e-4a5f94448021-2",
              "sentenceId": "01a2a813-d206-7186-ab3e-4a5f94448021",
              "isDenialWord": false,
              "caseNameOnEdge": "ガ格"
            }
          ]
        }
      }
    ]
  }
]
```

## For details on Input Json
see below.
* ref. https://github.com/toposoid/toposoid-deduction-admin-web?tab=readme-ov-file#json-details

# Note
* This microservice uses 9104 as the default port.
* If you want to run in a remote environment or a virtual environment, change PRIVATE_IP_ADDRESS in docker-compose.yml according to your environment.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.


## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!
