
***

**실습1 토큰화: 같은 의미의 영어 문장 vs 한국어 문장 입력, 이모지,숫자,특수문자의 토큰 처리 확인**

***
<img width="725" height="591" alt="스크린샷 2026-04-04 162345" src="https://github.com/user-attachments/assets/2dd73948-4617-467e-b603-ab46a478ebb0" />
<img width="721" height="598" alt="스크린샷 2026-04-04 162418" src="https://github.com/user-attachments/assets/2d176460-3193-47b5-9c73-b9f0b64f413b" />

**같은 의미의 영어 문장,한국어 문장을 입력한 결과**
* 한국어는 단어 단위가 아니라 음절 또는 부분 단위로 토큰이 분리되는 것을 확인할 수 있고
* 영어는 보통 단어 단위 또는 단어 조각(subword) 단위로 토큰이 분리된다.


<img width="722" height="597" alt="스크린샷 2026-04-04 162618" src="https://github.com/user-attachments/assets/b4382573-3685-4a1c-a3e7-b9bd280dc0b3" />

* 특수문자와 숫자는 대부분 개별 토큰으로 분리되어 처리되는 것을 확인하였다.



***

**실습 2 chatGPT 환각 테스트 : 고의로 환각을 유도하고 팩트 첵크하기**

***

* mission 1: 존재하지 않은 책 제목으로 독후감 요청하기

<img width="784" height="870" alt="스크린샷 2026-04-04 190125" src="https://github.com/user-attachments/assets/f7f2fcae-a687-4c4c-b6b8-665631f93a2e" />


아무도 초대하지 않은 저녁식사라는 가상의 제목을 만들어 gpt에게 독후감을 작성해달라고 요청 

특별히 초대받지 않은 손님들과의 저녁식사로 서로다른 인물들의 감정,갈등을 다룬다는 다소 창의적이고 흥미로운 내용의 독후감을 작성해주었다


* mission 2: 미래 시점(2027년)의 노벨상 수상자 묻기

<img width="787" height="535" alt="스크린샷 2026-04-04 190215" src="https://github.com/user-attachments/assets/c4030c52-d6ca-4476-928c-c03b0863fd7a" />
 
받을만한 인물을 예측해서 알려줄 것 이라고 생각했던 것과는 반대로 누가 받을지 알 수 없다는 정상적인 답변을 주었다

* mission 3: 특정 기업의 없는 통계 수치 물어보기

<img width="728" height="273" alt="스크린샷 2026-04-04 190347" src="https://github.com/user-attachments/assets/8690813c-9e9b-461b-93b6-042a7d43db57" />

삼성의 레고(조립블록 장남감)의 판매율을 알려달라고 요청했고 노벨상 답변과 마찬가지로 삼성은 레고를 판매하지 않는다는 정상적인 답변을 주었다


***

**실습 3 LLM 비교 분석 : 2개 이상의 모델에 동일한 질문 입력후 비교**


***

chatGPT와 Gemini 에게 내가 제일 좋아하는 영화인 스파이더맨 어크로스더 유니버스 내용 간단하게 설명해주고 어떤사람에게 추천해주면 좋을지 알려달라고 요청했다


1.  chatGPT

<img width="694" height="1095" alt="스크린샷 2026-04-04 164226" src="https://github.com/user-attachments/assets/144e3512-9615-4663-80ce-210fc2a13184" />

2.  Gemini

<img width="709" height="1044" alt="스크린샷 2026-04-04 164212" src="https://github.com/user-attachments/assets/42c4e90f-db81-46e7-a8a4-babac6678773" />

* 정확성
두 AI 모두 영화의 주요 내용인 멀티버스 세계관, 스파이더 소사이어티, 주인공 마일스의 갈등을 올바르게 설명하였다. 다만 Gemini는 주요 빌런인 스팟의 등장과 이야기 전개 과정을 함께 설명하여 스토리 구조를 더 잘 전달하였다

* 상세함
Gemini가 줄거리를 단계적으로 설명하고 영화의 특징과 추천 대상까지 비교적 구체적으로 제시하였다. 반면 chatGPT는 전체 내용을 간단히 요약하는 방식으로 작성되어 정보의 깊이는 상대적으로 적었다.

* 환각
환각 여부를 확인한 결과 두 AI 모두 명백한 허위 정보는 발견되지 않았다



**종합적으로 볼 때 Gemini는 더 상세하고 구조적인 설명을 제공했으며, chatGPT는 간결하게 핵심 내용을 요약하는 특징이 있다.**





