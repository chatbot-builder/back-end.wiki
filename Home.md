
### BaseURL: 

**시나리오 탭 - 홈 화면** 
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| GET |  시나리오 리스트 전체 조회하기| /scenarios|
| POST |  시나리오 추가 |  /scenarios/:sidx|
| DELETE |  시나리오 삭제| /scenarios/:sidx|
| GET |  시나리오 리스트 하나 조회하기| /scenarios/:sidx|

**시나리오 탭 - 플로우차트 화면** 
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| PUT |  시나리오 수정 (플로우 차트에서 저장 클릭 시 - 이름 수정 포함)| /scenarios/:sidx|
| DELETE |  노드 삭제 | |


**시나리오 탭 - 시나리오 Start Node** 
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| GET |  Start Node 조회 (자동 생성된 Node 클릭 시) | /scenarios/:sidx/node/:nidx|
| POST |  Start Node 추가 (Start Node에서 저장 클릭 시)| /scenarios/:sidx/node/:nidx|
| PUT |  Start Node Phrase 수정 (Start Node - Phrase List 에서 수정 클릭 시)| /scenarios/:sidx/node_{nidx}/p_{pidx}|
| DELETE |  Start Node Phrase 삭제 (Start Node - Phrase List 에서 삭제 클릭 시)| /scenarios/:sidx/node_{nidx}/p_{pidx}|

**시나리오 탭 - 시나리오 Speak Node** 
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| GET |  Speak Node 조회 (자동 생성된 Node 클릭 시) | /scenarios/:sidx/node/:nidx|
| PUT |  Speak Node 수정 (Start Node - Phrase List 에서 수정 클릭 시)| /scenarios/:sidx/node/:nidx|
| DELETE |  Speak Node 삭제 (Start Node - Phrase List 에서 삭제 클릭 시)| /scenarios/:sidx/node/:nidx|
<br/>